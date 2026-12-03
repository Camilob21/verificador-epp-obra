# Descripción del sistema

El verificador revisa con una cámara que la persona que va a entrar a una obra lleve **casco y chaleco reflectivo**, y lo indica con un semáforo de LEDs: verde si cumple, rojo si no. Funciona solo, sin computador externo, y se configura y supervisa desde un panel web.

Es un prototipo académico de apoyo para dos cursos de Ingeniería Electrónica de la Universidad Nacional de Colombia, sede Manizales: Linux Embebido y Tópicos Avanzados de Visión Artificial. No es un sistema de seguridad certificado ni reemplaza la revisión de un supervisor; ante cualquier duda o falla da rojo.

## Cómo se usa

1. La persona acerca la mano al sensor ultrasónico (a menos de 40 cm). El sensor funciona como un botón sin contacto.
2. Durante 10 s el amarillo parpadea y el panel muestra la cámara con una cuenta regresiva, mientras la persona se ubica a unos 2 m con la cabeza y el torso a la vista.
3. El equipo verifica durante unos segundos (amarillo fijo) y decide con varios cuadros, no con uno solo.
4. Muestra el resultado (verde o rojo) durante 5 s, guarda el evento con su foto y vuelve a reposo.

## Funcionamiento como producto

- **Puesta en marcha (bring-up):** un equipo nuevo no controla el acceso hasta que el instalador revisa en el panel la cámara, el enlace con el microcontrolador y el sensor, y lo confirma con la mano 3 s.
- **Factory reset:** un botón sostenido 5 s borra eventos, fotos y configuración y devuelve el equipo a la puesta en marcha.
- **Fail-safe:** si el microcontrolador deja de recibir el latido de la Jetson durante 800 ms, se pone en rojo por su cuenta.
- **Arranque autónomo:** al encender, todo arranca solo y el reloj se recupera sin pila de RTC.

El [manual de usuario](manual_usuario.md) explica la instalación, el significado de cada luz y los problemas comunes para alguien sin conocimientos de sistemas embebidos.

## Arquitectura

> La arquitectura detallada, con diagramas de interacción, máquinas de estados y escenarios de falla, está en [`arquitectura.md`](arquitectura.md).

La Jetson Nano ve y decide; el ESP32-C6 maneja el sensor y las luces y garantiza el estado seguro aunque la Jetson falle. Se comunican por UART con un protocolo propio. El latido viaja cada 200 ms; si falta 800 ms, el ESP32 pasa a rojo sin esperar a la Jetson.

```text
               ┌──────────────── Jetson Nano · epp-daemon (C++17) ─────────────────┐        ┌──── ESP32-C6 · firmware en C ────┐
Cámara USB ──► │ Captura V4L2 ──► YOLOv8n TensorRT FP16 ──► Decisión               │◄─UART─►│ Enlace y fail-safe (800 ms)      │
               │                                              │                    │        │        │                         │
               │                         nginx ──────────► SQLite + API            │        │ Semáforo y entradas              │
               └──────────────────────────┬─────────────────────────────────────────┘        └───┬──────────────────┬───────────┘
                                          │ Ethernet · HTTP                                      ▼                  ▲
                                      Panel web                                           Semáforo LED     Sensor HC-SR04 + botón
```

| Componente | Modelo | Función |
|---|---|---|
| Computador (SBC) | NVIDIA Jetson Nano 4 GB, JetPack 4.6.1 (Ubuntu 18.04, kernel 4.9.253-tegra, TensorRT 8.2) | Cámara, inferencia, decisión, registro, API y panel web |
| Cámara | Webcam USB NGS XPRESSCAM300, YUYV 640 × 480 | Imagen de la persona |
| Microcontrolador | ESP32-C6-DevKitC-1 (ESP-IDF v5.5.6) | Semáforo, sensor, botón de reset y fail-safe |
| Sensor | HC-SR04 con divisor de voltaje en ECHO (5 V → 3,1 V) | Detecta la mano a 5–40 cm |
| Semáforo | LEDs rojo, amarillo y verde con 330 Ω (GPIO21, 22, 23) | Indicación al usuario |
| Botón | Pulsador a GND en GPIO3 | Factory reset (5 s) |

**Software**, todo en lenguajes compilados, como pide el curso:

- **`epp-daemon` (C++17, Jetson)** — [`daemon/`](../daemon/): captura V4L2 con 4 buffers mapeados en memoria, YOLOv8n en TensorRT FP16 (17,8–19,6 cuadros/s, unos 43 ms por inferencia), decisión sobre varios cuadros, máquina de estados, registro en SQLite con fotos de evidencia, instrumentación desde `/proc` y `/sys`, y una API HTTP local de solo lectura. Tiene su propio servidor HTTP y su propio codificador JPEG para no depender de bibliotecas pesadas.
- **Firmware (C, ESP-IDF, FreeRTOS)** — [`firmware/esp32c6/`](../firmware/esp32c6/): tareas separadas para el enlace, la recepción y las salidas; watchdog de tareas de 2 s; fail-safe a los 800 ms sin latido.
- **Biblioteca de protocolo (C99)** — [`common/protocolo/`](../common/protocolo/): la misma en los dos lados. Trama `AA │ tipo │ secuencia │ longitud │ datos │ CRC16`, latido cada 200 ms y órdenes confirmadas con ACK ([especificación](protocolo_uart.md)).
- **Panel web** — [`dashboard/`](../dashboard/): HTML, CSS y JavaScript sin frameworks, servido por nginx. Estado, cámara en vivo con cuenta regresiva, eventos, asistente de puesta en marcha y métricas del sistema. De solo lectura.
- **Servicios systemd** — [`sistema/`](../sistema/): el daemon (se relanza si falla), el reloj sin RTC y el factory reset, que corre como root separado del daemon (usuario sin privilegios).

## Limitaciones y mejoras futuras

- **Cámara mejor y más cerca.** El paso de poner la mano en el sensor existe por la calidad de la cámara y porque la persona debe pararse a unos 2 m. Con una cámara de mayor resolución y más cerca, la detección de la persona podría iniciar la verificación sola.
- **Relé para un torniquete o una cerradura.** En el prototipo la autorización se indica con el LED verde. El firmware ya controla el relé (GPIO19, apagado al encender y ante cualquier falla, máximo 8 s en verde) y el daemon ya envía la orden: solo falta conectar el módulo.
- **Aviso sonoro.** El firmware ya maneja un buzzer (GPIO20) con un sonido distinto por resultado, y el daemon ya envía las órdenes.
- **Gafas y guantes.** El modelo ya detecta las dos prendas, pero a 2 m y con 640 × 480 ocupan pocos píxeles y la detección de su ausencia no es confiable para exigirlas.
- **Robustez ante la luz.** Con sobreexposición y brazos cruzados hubo falsos positivos. Se mitiga con luz controlada en el punto de control; un producto necesitaría más datos de entrenamiento en esas condiciones.
- **Reloj sin internet.** Sin pila de RTC y sin internet, la hora queda cerca de la última guardada pero no es exacta. Un módulo RTC con pila lo resuelve.
- **SystemTap.** Requiere recompilar el kernel con `CONFIG_KPROBES` y `CONFIG_UPROBES`.
