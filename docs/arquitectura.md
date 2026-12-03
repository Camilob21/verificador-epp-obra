# Arquitectura del sistema

Cómo está construido el verificador de EPP: qué piezas lo forman, cómo se comunican, qué hilos y tareas corren en cada placa, cómo se comporta ante fallas y por qué se tomó cada decisión. Todo lo que se describe aquí sale del código del repositorio, y cada sección indica los archivos donde verificarlo.

GitHub dibuja automáticamente los diagramas de este documento (bloques `mermaid`). Para verlos fuera de GitHub se puede usar <https://mermaid.live>.

**Contenido**

1. [Estilo arquitectónico y principios](#1-estilo-arquitectónico-y-principios)
2. [Vista física: hardware y conexiones](#2-vista-física-hardware-y-conexiones)
3. [Vista lógica: componentes de software](#3-vista-lógica-componentes-de-software)
4. [Vista de concurrencia: hilos y tareas](#4-vista-de-concurrencia-hilos-y-tareas)
5. [Diagrama de interacción en la Jetson](#5-diagrama-de-interacción-en-la-jetson)
6. [Diagrama de interacción en el ESP32-C6](#6-diagrama-de-interacción-en-el-esp32-c6)
7. [Máquinas de estados](#7-máquinas-de-estados)
8. [Escenarios de falla y de producto](#8-escenarios-de-falla-y-de-producto)
9. [Decisiones de diseño](#9-decisiones-de-diseño)
10. [Limitaciones conocidas de la arquitectura](#10-limitaciones-conocidas-de-la-arquitectura)
11. [Dónde está cada cosa](#11-dónde-está-cada-cosa)

---

## 1. Estilo arquitectónico y principios

El sistema es **distribuido en dos nodos con un supervisor de seguridad** (patrón *watchdog externo*):

- **Jetson Nano: el nodo que decide.** Linux completo con un daemon en C++17: captura, inferencia con YOLOv8n en TensorRT, decisión, registro y panel web. Es potente pero complejo, y por eso puede colgarse.
- **ESP32-C6: el nodo de seguridad.** Firmware en C sobre FreeRTOS: semáforo, sensor de distancia, botón de reset. Es simple y predecible, y vigila a la Jetson con un **latido**.

Principios que guían todo el diseño:

| Principio | Cómo se aplica |
|---|---|
| **Ante la duda, rojo** | Si falta el latido, si el modelo no ve a la persona, si una orden llega sin enlace o si un valor no se reconoce, el resultado es rojo. Las funciones `luzDe()` y `estadoDeLuz()` terminan literalmente en `return ...ROJO`. |
| **La seguridad no depende de la parte compleja** | El fail-safe lo decide el ESP32 solo, sin esperar a la Jetson. |
| **Mínimo privilegio** | El daemon atiende la red y corre como usuario `epp` sin privilegios; el borrado del factory reset lo hace un servicio aparte como root. |
| **Lógica separada del hardware** | El núcleo del daemon y la biblioteca del protocolo no tocan hardware: se prueban en un PC (123 pruebas GoogleTest + 19 Unity). |
| **Un solo código para el protocolo** | `common/protocolo/` (C99) se compila igual en el firmware y en el daemon: los dos lados no pueden quedar desalineados. |

---

## 2. Vista física: hardware y conexiones

```mermaid
flowchart LR
    CAM["Cámara USB<br/>YUYV 640x480"] -->|USB, V4L2| JET
    subgraph JET["Jetson Nano 4 GB · JetPack 4.6.1"]
        D["epp-daemon<br/>C++17, usuario epp"]
        N["nginx :80"]
        S["systemd"]
    end
    NAV["Navegador<br/>panel web"] <-->|HTTP| N
    N <-->|"/api/ → 127.0.0.1:8081"| D
    S -.->|arranca y relanza| D
    JET <-->|"UART 115200 8N1<br/>/dev/ttyTHS1 ↔ GPIO10/GPIO4"| ESP
    subgraph ESP["ESP32-C6 · ESP-IDF 5.5.6 + FreeRTOS"]
        F["firmware en C"]
    end
    F -->|"GPIO21, 22, 23 + 330 Ω"| LED["Semáforo<br/>rojo, amarillo, verde"]
    US["HC-SR04"] -->|"ECHO por divisor 5 V → 3,1 V<br/>GPIO18"| F
    F -->|"TRIG GPIO2"| US
    BOT["Botón factory reset"] -->|GPIO3, activo en bajo| F
```

| Componente | Modelo | Función |
|---|---|---|
| Computador | NVIDIA Jetson Nano 4 GB, JetPack 4.6.1 (Ubuntu 18.04, TensorRT 8.2) | Cámara, inferencia, decisión, registro, API y panel |
| Cámara | Webcam USB, YUYV 640 × 480 | Imagen de la persona |
| Microcontrolador | ESP32-C6-DevKitC-1 (RISC-V 32 bits) | Semáforo, sensor, botón y fail-safe |
| Sensor | HC-SR04 con divisor en ECHO | Detecta la mano a 5–40 cm (botón sin contacto) |
| Semáforo | LEDs con 330 Ω | Indicación al usuario |
| Botón | Pulsador a GND | Factory reset (5 s) |

Notas de conexión:

- **Tierras unidas** entre Jetson y ESP32: sin GND común el UART no funciona.
- **RX del ESP32 en GPIO4** porque GPIO11 estaba sin soldar. GPIO4 es pin de arranque (*strapping*); funciona porque la TX de la Jetson está en alto en reposo, y además el firmware activa la resistencia *pull-up* interna en RX, de modo que con el cable suelto la línea no flota.
- **ECHO** sale a 5 V y el ESP32 tolera 3,3 V: se baja con un divisor (1 kΩ arriba; 1,5 kΩ + 390 Ω abajo). **TRIG** no necesita divisor porque el HC-SR04 reconoce 3,3 V como nivel alto.
- El relé (GPIO19) y el buzzer (GPIO20) están implementados en el firmware pero no se montaron (ver [mejoras futuras](descripcion.md#limitaciones-y-mejoras-futuras)).

---

## 3. Vista lógica: componentes de software

### 3.1 Daemon de la Jetson en tres capas

```mermaid
flowchart TB
    subgraph APP["epp-daemon · solo compila en la Jetson"]
        MAIN["main.cpp<br/>une todo, hilos y modos"]
        TRT["inferencia_tensorrt.cpp<br/>CUDA + TensorRT"]
    end
    subgraph PLAT["epp_plataforma · cualquier Linux"]
        V4L["captura_v4l2"]
        UART["puerto_serie"]
        SQL["registro_sqlite"]
        HTTP["servidor_http"]
        SYS["sistema_linux<br/>/proc y /sys"]
    end
    subgraph CORE["epp_core · C++17 puro, cualquier PC"]
        PRE["preprocesamiento"]
        POST["posprocesamiento + NMS"]
        DEC["decidir_multicuadro"]
        ME["maquina_estados"]
        ENL["enlace"]
        PEM["puesta_en_marcha"]
        CFG["config"]
        API["api + http + jpeg"]
        INS["instrumentacion"]
    end
    PROTO["common/protocolo<br/>C99, compartida con el firmware"]
    APP --> PLAT --> CORE
    APP --> CORE
    ENL --> PROTO
```

| Capa | Qué contiene | Dónde compila | Por qué así |
|---|---|---|---|
| `epp_core` | Lógica pura: pre y posprocesamiento, decisión, máquina de estados, enlace UART, puesta en marcha, configuración, JSON/HTTP, JPEG, análisis de `/proc` | Cualquier PC | Se prueba sin hardware. Ejemplo: `EnlaceEsp32` recibe bytes y el tiempo, y devuelve bytes; las pruebas le pasan tiempos inventados sin esperar de verdad. |
| `epp_plataforma` | Llamadas al sistema: V4L2, `termios`, SQLite, sockets POSIX, lectura de archivos | Cualquier Linux | Solo depende del kernel y de SQLite; se prueba con un pseudo-terminal y sockets locales. |
| `epp-daemon` | `main.cpp` y el motor TensorRT | Solo la Jetson | Es lo único que necesita CUDA. |

El *pipeline* de cada cuadro es: captura YUYV → RGB → tensor NCHW 480 × 640 normalizado → TensorRT FP16 → decodificación de la salida 13 × 6300 → NMS por clase (IoU 0,45) → asignación de prendas a la persona → máquina de estados.

### 3.2 Firmware del ESP32-C6

| Módulo | Tarea | Responsabilidad |
|---|---|---|
| `main.c` | — | Arranque seguro, creación de tareas, `EVENTO_ARRANQUE` con el motivo del reinicio |
| `enlace.c` | `enlace`, `rx` | Monitor del latido (fail-safe) · recepción, parser y atención de comandos con ACK/NACK |
| `salidas.c` | `salidas` | Único dueño de LEDs, buzzer y relé; los demás le envían comandos por una cola |
| `entradas.c` | `entradas` | HC-SR04 (mediana + histéresis) y botón (antirrebote, factory reset) |
| `telemetria.c` | `telemetria` | Uptime, memoria, pila libre por tarea, errores de CRC y fallos de enlace |

### 3.3 Protocolo UART

Trama `AA │ tipo │ secuencia │ longitud │ datos │ CRC16` (CRC-16/CCITT-FALSE; `"123456789"` → `0x29B1`). Latido cada 200 ms, órdenes con ACK/NACK y reintentos. La especificación completa está en [`protocolo_uart.md`](protocolo_uart.md).

---

## 4. Vista de concurrencia: hilos y tareas

### 4.1 Jetson: tres hilos

| Hilo | Qué hace | Ritmo |
|---|---|---|
| **Principal** | Cámara → inferencia → decisión; procesa los eventos del ESP32; registra eventos; actualiza la instantánea de la API | ~19 cuadros/s |
| **UART** (`hiloEnlace`) | Lee el puerto con `poll` (20 ms), alimenta el parser y llama a `EnlaceEsp32::tick()`, que manda el latido, las órdenes pendientes y la petición de telemetría | Cada ~20 ms; latido cada 200 ms |
| **API** | Servidor HTTP propio en `127.0.0.1:8081`; responde con una copia del estado | Bajo demanda |

Datos compartidos, cada uno con su propio candado (`std::mutex` + `std::lock_guard`):

| Candado | Protege | Lo usan |
|---|---|---|
| `comp->m` | Objeto `EnlaceEsp32` y cola de eventos del ESP32 | UART + principal |
| `api.m` | Instantánea del estado para la API | Principal (escribe) + API (copia) |
| `reg.m` | Base SQLite de eventos | Principal (inserta) + API (consulta) |
| `vista.m`, `vista.m_jpeg` | Último cuadro y su JPEG en caché | Principal + API |

Reglas para no frenar el latido: los candados se sostienen el mínimo tiempo posible, la cola de eventos se vacía con `swap` y se procesa fuera del candado, los archivos de `/proc` se leen fuera del candado y la API trabaja sobre una copia del estado. La salida ordenada usa un `std::atomic<bool> g_salir` que activan `SIGINT` y `SIGTERM` (`systemctl stop`).

### 4.2 ESP32: cinco tareas de FreeRTOS

| Tarea | Prioridad | Pila | Ritmo | Watchdog |
|---|---|---|---|---|
| `enlace` | **6** | 3072 B | Cada 50 ms revisa el último latido | Sí |
| `rx` | 5 | 4096 B | Lectura del UART con espera de 20 ms | Sí |
| `salidas` | 4 | 3072 B | Ciclo de 10 ms | Sí |
| `entradas` | 3 | 3072 B | Muestreo de 10 ms; disparo del HC-SR04 cada 60 ms | No |
| `telemetria` | 1 | 4096 B | Cada 1 s o a pedido (`xTaskNotifyGive`) | No |

- `enlace` tiene más prioridad que `rx` y es una tarea aparte: si la recepción se bloquea, el monitor igual detecta la falta de latido.
- Comunicación entre tareas: cola de comandos hacia `salidas`, variables `_Atomic` (último latido, estado del enlace, presencia) y notificación de tarea hacia `telemetria`.
- Todas las tramas salen por `enlace_enviar()`, protegida por el mutex `s_tx_mutex`, porque transmiten varias tareas y dos tramas no pueden mezclarse en el cable.
- Única interrupción propia: la de ECHO (ambos flancos), que guarda marcas de tiempo de 32 bits; las de 64 bits no son atómicas en el RISC-V de 32 bits del C6.

---

## 5. Diagrama de interacción en la Jetson

Un ciclo completo de verificación, desde que la persona pone la mano hasta que el panel muestra el resultado.

```mermaid
sequenceDiagram
    participant ESP as ESP32-C6
    participant UART as Hilo UART (EnlaceEsp32)
    participant MAIN as Hilo principal
    participant CAM as Cámara V4L2
    participant TRT as TensorRT (GPU)
    participant ME as Máquina de estados
    participant DB as SQLite
    participant API as Hilo API
    participant NAV as Navegador (nginx)

    loop Cada 200 ms, en paralelo a todo
        UART->>ESP: LATIDO
    end

    ESP->>UART: EVENTO_PIR (mano a menos de 40 cm)
    UART-->>MAIN: evento en cola (mutex comp.m)

    loop Cada cuadro, unos 19 por segundo
        MAIN->>CAM: capturar() con select, DQBUF y QBUF
        CAM-->>MAIN: cuadro YUYV 640x480
        MAIN->>MAIN: yuyvARgb y rgbATensor
        MAIN->>TRT: inferir() con executeV2
        TRT-->>MAIN: salida 13 x 6300
        MAIN->>MAIN: decodificar y NMS
        MAIN->>ME: actualizar(t, presencia, detecciones)
    end

    ME-->>MAIN: REPOSO a ESPERANDO_PERSONA
    MAIN->>UART: ordenarEstado(AMARILLO_PARPADEO)
    UART->>ESP: ESTADO (seq n)
    ESP-->>UART: ACK (seq n)
    Note over ME: Cuenta regresiva de 10 s

    ME-->>MAIN: VERIFICANDO
    MAIN->>UART: ordenarEstado(AMARILLO_FIJO) y BUZZER
    UART->>ESP: ESTADO y BUZZER
    ESP-->>UART: ACK
    Note over ME: 1,5 s acumulando cuadros en el Decisor

    alt Casco y chaleco en al menos 60 % de los cuadros
        ME-->>MAIN: RESULTADO_VERDE
        MAIN->>UART: ordenarEstado(VERDE)
    else Falta una prenda o no se pudo verificar
        ME-->>MAIN: RESULTADO_ROJO
        MAIN->>UART: ordenarEstado(ROJO)
    end
    UART->>ESP: ESTADO
    ESP-->>UART: ACK

    MAIN->>DB: registrar(evento) con mutex reg.m
    MAIN->>MAIN: guardarJpeg y podarArchivos (máximo 200 fotos)

    NAV->>API: GET /api/estado
    API->>MAIN: copia de la instantánea (mutex api.m)
    API-->>NAV: JSON con estado y métricas

    Note over ME: 5 s después vuelve a REPOSO

    opt Sin ACK en 100 ms
        UART->>ESP: reintento con seq nuevo, hasta 10
    end
    opt systemctl stop o cuelgue con excepción
        Note over UART,ESP: Sin latido 800 ms, el ESP32 pone ROJO solo
    end
```

Puntos clave:

- El latido lo produce `EnlaceEsp32::tick()` en el hilo UART y **no depende de la velocidad de la inferencia**.
- En cada `tick()` el orden es: latido → ACK pendientes (del `EVENTO_BOTON`) → órdenes que esperan ACK → petición de telemetría. El latido va primero porque el ESP32 rechaza con `NACK SIN_ENLACE` cualquier `ESTADO` que llegue antes del primer latido.
- Cada reintento usa un **número de secuencia nuevo**, para que un ACK atrasado no confirme un envío posterior.
- Una orden nueva del mismo tipo reemplaza a la que esperaba ACK.
- Si el ESP32 avisa `EVENTO_ARRANQUE` o `EVENTO_ENLACE(1)`, el daemon reinicia su máquina de estados: **nunca retoma un verde viejo**.

Código: `daemon/src/main.cpp`, `daemon/src/core/enlace.cpp`, `daemon/src/core/maquina_estados.cpp`, `daemon/src/core/decidir_multicuadro.cpp`.

---

## 6. Diagrama de interacción en el ESP32-C6

Arranque seguro, latido, presencia, órdenes, botón y fail-safe.

```mermaid
sequenceDiagram
    participant J as Jetson (daemon)
    participant RX as Tarea rx (prio 5)
    participant EN as Tarea enlace (prio 6)
    participant SA as Tarea salidas (prio 4)
    participant ENT as Tarea entradas (prio 3)
    participant TEL as Tarea telemetria (prio 1)
    participant HW as LEDs, HC-SR04 y botón

    Note over SA,HW: app_main llama primero a salidas_init_seguro()
    SA->>HW: relé apagado y LED rojo encendido
    Note over RX,TEL: Se crean las tareas de la más crítica a la menos
    SA->>HW: prueba de lámparas (rojo, amarillo, verde)
    Note over RX,J: app_main envía EVENTO_ARRANQUE (motivo del reinicio y versión)

    loop Cada 200 ms
        J->>RX: LATIDO
        RX->>RX: guarda s_ultimo_latido_ms (atómico)
    end
    EN->>EN: revisa el latido cada 50 ms
    EN->>SA: salidas_set_enlace(true) por la cola
    EN->>J: EVENTO_ENLACE(1)

    loop Cada 60 ms
        ENT->>HW: pulso TRIG de 10 us
        HW-->>ENT: ECHO, la ISR mide el ancho (32 bits)
        ENT->>ENT: mediana de las últimas 10 y histéresis
    end
    ENT->>J: EVENTO_PIR (presencia)
    ENT->>J: EVENTO_DISTANCIA (periódico)

    J->>RX: ESTADO (seq n)
    alt Hay enlace y el valor es válido
        RX->>SA: salidas_ordenar_estado() por la cola
        RX->>J: ACK (seq n)
    else Sin latido todavía
        RX->>J: NACK SIN_ENLACE (la Jetson reintenta)
    end
    loop Cada 10 ms
        SA->>HW: pinta LEDs, buzzer y relé
    end
    Note over SA: Si el verde dura más de 8 s, pasa a ROJO solo

    J->>RX: PEDIR_TELEMETRIA
    RX->>TEL: xTaskNotifyGive
    TEL->>J: TELEMETRIA (memoria, pila libre, errores de CRC)

    HW-->>ENT: botón presionado (antirrebote)
    ENT->>SA: aviso_boton(1) a 1 s, rojo y amarillo alternan
    ENT->>SA: aviso_boton(2) a 5 s, parpadean los tres
    ENT->>J: EVENTO_BOTON
    J->>RX: ACK de EVENTO_BOTON
    RX->>ENT: entradas_boton_confirmado()
    Note over ENT,J: Sin ACK se repite cada 500 ms, hasta 10 veces

    opt La Jetson deja de mandar latido 800 ms
        EN->>SA: salidas_rele_apagar_ya() y CMD_ENLACE(0)
        SA->>HW: rojo con apagón de 100 ms cada segundo
        EN->>J: EVENTO_ENLACE(0)
    end
    Note over RX,SA: Watchdog de tareas de 2 s sobre rx, enlace y salidas
    Note over RX,TEL: Toda trama sale por enlace_enviar() con el mutex s_tx_mutex
```

Puntos clave:

- **Lo primero que ejecuta el firmware es poner el rojo y apagar el relé** (`salidas_init_seguro()`), antes de crear cualquier tarea.
- **Sin latido no se obedece ningún `ESTADO`**: así un verde "suelto" nunca activa el relé sin supervisión.
- **Regla del relé**, evaluada cada 10 ms: encendido solo si hay enlace **y** el estado es VERDE **y** lleva menos de 8 s en verde.
- `salidas_rele_apagar_ya()` es la única excepción al "un solo dueño por GPIO": cualquier tarea puede apagar el relé, porque apagar siempre es seguro.
- Tiempo de reacción del fail-safe: 800 ms sin latido más hasta 50 ms del periodo de revisión, es decir, **≤ ~850 ms** (requisito: < 1 s). Con latidos cada 200 ms, el umbral tolera 3 latidos perdidos.

Código: `firmware/esp32c6/main/main.c`, `enlace.c`, `salidas.c`, `entradas.c`, `telemetria.c`.

---

## 7. Máquinas de estados

### 7.1 Decisión en la Jetson (`MaquinaEstados`)

```mermaid
stateDiagram-v2
    [*] --> REPOSO
    REPOSO --> ESPERANDO_PERSONA: presencia en el sensor
    ESPERANDO_PERSONA --> VERIFICANDO: fin de la cuenta regresiva (10 s)
    VERIFICANDO --> RESULTADO_VERDE: decidido y cumple
    VERIFICANDO --> RESULTADO_ROJO: decidido y falta una prenda
    VERIFICANDO --> RESULTADO_ROJO: sin decidir a los 4 s (no_verificado)
    RESULTADO_VERDE --> REPOSO: 5 s
    RESULTADO_ROJO --> REPOSO: 5 s
    note right of VERIFICANDO
        Ventana mínima de 1,5 s.
        Decide con al menos 8 cuadros con persona.
        Cada prenda debe aparecer en el 60 % de ellos
        y en su zona del cuerpo.
    end note
```

| Estado | Luz | Relé |
|---|---|---|
| `REPOSO` | Apagado | No |
| `ESPERANDO_PERSONA` | Amarillo parpadeando | No |
| `VERIFICANDO` | Amarillo fijo | No |
| `RESULTADO_VERDE` | Verde | Sí |
| `RESULTADO_ROJO` | Rojo | No |

Regla de decisión (`decidir_multicuadro.cpp`, valores por defecto configurables en `epp.conf`):

- **Persona principal:** la caja `person` de mayor área con confianza ≥ 0,40.
- **Casco:** confianza ≥ 0,50, centro dentro del ancho de la persona y entre el 10 % por encima de su caja y el 35 % superior de ella.
- **Chaleco:** confianza ≥ 0,50, centro entre el 15 % y el 90 % de la altura de la persona.
- **Resultado:** hacen falta al menos 8 cuadros con persona; cada prenda exigida debe aparecer en al menos el 60 % de ellos.

Además existe el modo **puesta en marcha**: mientras no exista `/var/lib/epp/puesta_en_marcha.ok`, la máquina de estados no corre, el semáforo queda en amarillo fijo y el equipo nunca da verde.

### 7.2 Semáforo en el ESP32 (`salidas.c`)

```mermaid
stateDiagram-v2
    [*] --> ARRANQUE: rojo fijo, relé apagado
    ARRANQUE --> CON_ENLACE: primer latido
    CON_ENLACE --> SIN_ENLACE: 800 ms sin latido
    SIN_ENLACE --> CON_ENLACE: vuelve el latido (queda en rojo hasta nueva orden)
    state CON_ENLACE {
        [*] --> ROJO
        ROJO --> MUESTRA_ORDEN: ESTADO válido de la Jetson
        MUESTRA_ORDEN --> MUESTRA_ORDEN: nuevo ESTADO
        MUESTRA_ORDEN --> ROJO: más de 8 s en VERDE
    }
    note right of CON_ENLACE
        MUESTRA_ORDEN es la luz pedida por la Jetson:
        reposo, amarillo parpadeando, amarillo fijo, verde o rojo.
    end note
    note right of SIN_ENLACE
        Rojo con un apagón de 100 ms cada segundo.
        Relé apagado de inmediato.
    end note
```

Indicaciones visuales: rojo fijo = arranque o resultado rojo · rojo con apagón cada segundo = enlace perdido · rojo y amarillo alternando = botón mantenido · los tres parpadeando = factory reset confirmado.

---

## 8. Escenarios de falla y de producto

### 8.1 Fail-safe: la Jetson deja de responder

```mermaid
sequenceDiagram
    participant SD as systemd
    participant D as epp-daemon
    participant E as ESP32-C6
    participant L as Semáforo
    D->>E: LATIDO cada 200 ms
    Note over D: systemctl stop, caída o timeout de la cámara (2 s)
    D-xE: deja de salir el latido
    Note over E: tarea enlace: más de 800 ms sin latido
    E->>L: rojo de enlace perdido, relé apagado
    E-->>D: EVENTO_ENLACE(0) por si la Jetson aún escucha
    SD->>D: Restart=always (RestartSec=2)
    D->>E: LATIDO
    E-->>D: EVENTO_ENLACE(1), sigue en rojo
    D->>D: reinicia la máquina de estados
    D->>E: ESTADO(REPOSO)
```

| Falla | Qué la detecta | Resultado |
|---|---|---|
| El daemon se detiene o se cae | Tarea `enlace` del ESP32 (800 ms sin latido) | Rojo de enlace perdido; systemd relanza el daemon |
| Se corta el cable UART | Igual que la anterior; el *pull-up* evita basura en RX | Rojo en menos de 1 s |
| La cámara deja de entregar cuadros | `select()` vence a los 2 s → excepción → el daemon termina | Sin latido → rojo; systemd relanza |
| Una tarea del ESP32 se cuelga | Watchdog de tareas (2 s) | Reinicio del chip → arranca en rojo → `EVENTO_ARRANQUE` con el motivo |
| El ESP32 se reinicia | Daemon: `EVENTO_ARRANQUE` | Reinicia la verificación; nunca un verde viejo |
| Trama corrupta | CRC16 en el parser | Se descarta y el parser se resincroniza; la orden se reintenta por falta de ACK |
| Orden sin respuesta | Daemon: 100 ms sin ACK | Hasta 10 reintentos con secuencia nueva; luego evento `SIN_ACK` en el registro |

### 8.2 Factory reset con separación de privilegios

```mermaid
sequenceDiagram
    actor U as Instalador
    participant E as ESP32-C6
    participant D as epp-daemon (usuario epp)
    participant P as epp-fabrica.path
    participant F as epp-fabrica.service (root)
    U->>E: mantiene el botón 5 s
    E->>D: EVENTO_BOTON (cada 500 ms hasta el ACK, máximo 10)
    D->>E: ACK
    D->>D: escribe solicitud_fabrica.tmp, fsync y rename
    Note over D: deja de decidir, el relé sigue apagado
    P->>F: PathExists=/var/lib/epp/solicitud_fabrica
    F->>D: systemctl stop epp-daemon
    F->>F: borra eventos.db, fotos y puesta_en_marcha.ok
    F->>F: restaura /etc/epp/epp.conf de fábrica
    F->>D: systemctl start epp-daemon
    Note over D: arranca en modo puesta en marcha
```

- El daemon **solo crea un archivo**; nunca borra nada. Si alguien lo comprometiera por la red, no tendría permisos de root.
- La escritura es **atómica** (temporal + `fsync` + `rename`): la unidad `.path` nunca ve un archivo a medio escribir.
- No se tocan el sistema operativo, el programa, el modelo ni la red.

### 8.3 Puesta en marcha (bring-up)

1. `sistema/scripts/instalar_jetson.sh` deja una Jetson nueva lista con un comando (idempotente: se puede repetir sin romper nada).
2. Al arrancar sin `puesta_en_marcha.ok`, el daemon muestra en el panel las comprobaciones: cámara, enlace con el ESP32, sensor y hora.
3. Con la cámara y el ESP32 listos, el instalador mantiene la mano frente al sensor **3 s**.
4. El daemon crea la marca (escritura atómica) y empieza el control de acceso. La mano de la confirmación no inicia una verificación: se espera a que la retire.

---

## 9. Decisiones de diseño

| Decisión | Alternativa descartada | Por qué |
|---|---|---|
| Dos placas: Jetson + ESP32 | Todo en la Jetson | La Jetson puede colgarse; el ESP32 garantiza el rojo de forma independiente. |
| Latido en un hilo propio | Latido en el bucle principal | Una inferencia lenta retrasaría el latido y provocaría rojos falsos. |
| Monitor del latido en una tarea aparte y de mayor prioridad que `rx` | Revisar el latido dentro de `rx` | Si `rx` se bloquea, el monitor igual detecta la falla. |
| Un solo dueño por GPIO, con cola de comandos | Varias tareas escribiendo los LEDs | Evita estados imprevisibles y condiciones de carrera sobre un pin. |
| Protocolo binario propio con CRC16, secuencia y ACK | Texto plano o JSON por UART | Tramas cortas y verificables; detecta corrupción, pérdidas y duplicados. |
| Biblioteca del protocolo compartida (C99) | Una implementación por lado | Imposible que los dos lados interpreten distinto una trama. |
| Decisión sobre varios cuadros (1,5 s) | Decidir con un solo cuadro | El modelo confunde "sin chaleco" con "chaleco" el 8 % de las veces por cuadro. |
| Sensor como botón sin contacto | Detectar la llegada de la persona | El HC-SR04 no detecta la ropa a 1,5 m y la cámara obliga a estar a 2 m. |
| C++17 y C | Python | El curso pide lenguajes compilados y bajo consumo; sin intérprete se alcanzan ~19 cuadros/s. |
| TensorRT FP16 | ONNX Runtime o PyTorch | Optimiza para la GPU de la Jetson: ~43 ms por inferencia. |
| Daemon sin privilegios + servicio root para el borrado | Daemon como root | El daemon atiende la red: mínimo privilegio. |
| API solo en `127.0.0.1`, publicada por nginx | Daemon escuchando en la red | El daemon no queda expuesto; nginx sirve el panel. La API es de solo lectura (cualquier método distinto de GET responde 405). |
| SQLite en modo WAL | Archivos de texto | La API puede leer mientras el hilo principal escribe. |
| Servidor HTTP y codificador JPEG propios | Bibliotecas externas | Menos dependencias en la Jetson; todo probado con GoogleTest. |
| Configuración en `epp.conf` tolerante a errores | Detener el arranque ante un valor inválido | Un error de tipeo nunca deja el equipo sin decidir: se usa el valor de fábrica y se registra un aviso. |

---

## 10. Limitaciones conocidas de la arquitectura

Se documentan con honestidad para que sean evaluables y para orientar las mejoras.

1. **El latido no comprueba que el hilo principal avance.** El hilo UART lo envía aunque el principal esté detenido. Si la inferencia se trabara sin lanzar excepción (por ejemplo, dentro de `executeV2`), el semáforo conservaría el último estado. Mitigaciones actuales: el ESP32 limita el verde a 8 s y el relé solo se activa en verde. **Mejora propuesta:** que `tick()` solo envíe el latido si el contador de cuadros avanzó en el último segundo.
2. **La captura hace una copia en espacio de usuario.** Los buffers del driver se mapean con `mmap` (sin copia del kernel al programa), pero luego se copia cada fila a un `std::vector` para devolver el buffer al driver de inmediato y quitar el relleno de fila. Son ~600 KB por cuadro, poco frente a los 43 ms de inferencia.
3. **Nombres heredados.** El evento de presencia se llama `EVENTO_PIR` y la opción `usar_pir` porque el diseño inicial usaba un sensor PIR; hoy lo genera el HC-SR04. Se conservaron para no cambiar el protocolo.
4. **El servidor HTTP atiende un cliente a la vez.** Suficiente para un panel local; un cliente lento puede demorar a los demás hasta 1 s (límite de lectura de cabeceras).
5. **RX en un pin de arranque (GPIO4).** Funciona por el reposo en alto del UART y el *pull-up*; en una placa de producto se usaría un pin sin función de arranque.
6. **Sin relé ni buzzer montados**, aunque el firmware y el protocolo ya los manejan.

---

## 11. Dónde está cada cosa

| Tema | Archivos | Pruebas |
|---|---|---|
| Hilos, señales y apagado ordenado | `daemon/src/main.cpp` | Integración en la Jetson (matriz) |
| Enlace del lado Jetson | `daemon/src/core/enlace.cpp`, `include/epp/enlace.hpp` | `daemon/tests/test_enlace.cpp` (13) |
| Puerto serie (`termios`) | `daemon/src/platform/puerto_serie.cpp` | `test_puerto_serie.cpp` (pseudo-terminal) |
| Cámara V4L2 | `daemon/src/platform/captura_v4l2.cpp` | Integración en la Jetson |
| Pre y posprocesamiento | `daemon/src/core/preprocesamiento.cpp`, `posprocesamiento.cpp` | `test_preprocesamiento.cpp`, `test_posprocesamiento.cpp` |
| Decisión y máquina de estados | `decidir_multicuadro.cpp`, `maquina_estados.cpp` | `test_decidir_multicuadro.cpp` (15), `test_maquina_estados.cpp` (17) |
| Puesta en marcha | `daemon/src/core/puesta_en_marcha.cpp` | `test_puesta_en_marcha.cpp` |
| API, HTTP, SQLite | `api.cpp`, `servidor_http.cpp`, `registro_sqlite.cpp` | `test_api.cpp`, `test_servidor_http.cpp`, `test_registro.cpp` |
| Instrumentación | `instrumentacion.cpp`, `sistema_linux.cpp` | `test_instrumentacion.cpp` |
| Protocolo compartido | `common/protocolo/` | 19 pruebas Unity |
| Firmware: tareas y fail-safe | `firmware/esp32c6/main/` | [`firmware/esp32c6/docs/`](../firmware/esp32c6/docs/), simulador `tools/sim_jetson.py` |
| Servicios y factory reset | `sistema/systemd/`, `sistema/scripts/epp-fabrica.sh` | V20–V22 en la [matriz](matriz_verificacion.md) |
| Bring-up | `sistema/scripts/instalar_jetson.sh` | V13–V19 en la [matriz](matriz_verificacion.md) |

Documentos relacionados: [descripción del sistema](descripcion.md) · [protocolo UART](protocolo_uart.md) · [requerimientos](requerimientos.md) · [matriz de verificación](matriz_verificacion.md) · [README del daemon](../daemon/README.md) · [README del firmware](../firmware/esp32c6/README.md) · [README de sistema](../sistema/README.md).
