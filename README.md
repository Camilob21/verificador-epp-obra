# Verificador de EPP para control de acceso a obra

Prototipo que revisa con una cámara que la persona que va a entrar a una obra lleve **casco y chaleco reflectivo**, y lo indica con un semáforo de LEDs: **verde** si cumple, **rojo** si no. Funciona solo, sin computador externo, y se supervisa desde un panel web.

Proyecto académico de Ingeniería Electrónica, Universidad Nacional de Colombia, sede Manizales, para los cursos **Linux Embebido** y **Tópicos Avanzados de Visión Artificial** (entrega: 1 de diciembre de 2026). No es un sistema de seguridad certificado ni reemplaza la revisión de un supervisor: ante cualquier duda o falla, da rojo.

## Cómo funciona

1. La persona acerca la **mano al sensor ultrasónico** (a menos de 40 cm).
2. Durante **10 s** el amarillo parpadea y el panel muestra la cámara con una cuenta regresiva, mientras la persona se ubica a unos 2 m con la cabeza y el torso a la vista.
3. El equipo **verifica** (amarillo fijo) y decide con varios cuadros, no con uno solo.
4. Muestra **verde o rojo** durante 5 s, guarda el evento con su foto y vuelve a reposo.

Además: asistente de **puesta en marcha** (un equipo nuevo no controla el acceso hasta que el instalador lo confirma), **factory reset** con un botón sostenido 5 s, **fail-safe** (sin latido de la Jetson durante 800 ms, el microcontrolador se pone en rojo solo) y **arranque autónomo** con recuperación del reloj sin pila de RTC.

```text
Cámara USB ──► Jetson Nano ─────────────────────────────── UART (latido 200 ms, CRC16) ──► ESP32-C6
               epp-daemon (C++17)                                                         firmware (C, ESP-IDF)
               captura V4L2 → YOLOv8n TensorRT FP16 → decisión → SQLite + API             enlace y fail-safe
               nginx ──► panel web (solo lectura)                                         semáforo LED ◄─ sensor HC-SR04 + botón
```

## Estado

| | |
|---|---|
| Rendimiento | 17,8–19,6 cuadros/s en la Jetson Nano, unos 43 ms por inferencia |
| Modelo | YOLOv8n, AP50 casco 0,862 y chaleco 0,932 (validación) |
| Pruebas | 123 pruebas automáticas del daemon (GoogleTest), 19 del protocolo (Unity), Valgrind sin errores ni fugas |
| Verificación | 41 pruebas en la [matriz](docs/matriz_verificacion.md): 38 pasan y 3 no aplican (relé, buzzer y SystemTap) |
| Prueba real | Con casco y chaleco reales: 4 de 4 verdes con ambas prendas en el 100 % de los cuadros; ningún verde con una prenda dudosa |

## Estructura del repositorio

| Carpeta | Qué hay | Lenguaje |
|---|---|---|
| [`daemon/`](daemon/) | Programa principal de la Jetson: cámara, inferencia, decisión, registro, API e instrumentación | C++17 |
| [`firmware/esp32c6/`](firmware/esp32c6/) | Firmware del microcontrolador: semáforo, sensor, botón, enlace y fail-safe | C (ESP-IDF) |
| [`common/protocolo/`](common/protocolo/) | Biblioteca de tramas UART compartida por la Jetson y el ESP32 | C99 |
| [`dashboard/`](dashboard/) | Panel web servido por nginx | HTML, CSS, JavaScript |
| [`sistema/`](sistema/) | Instalador (bring-up), factory reset, reloj, servicios systemd y configuración | Bash, systemd |
| [`modelo/`](modelo/) | Dataset, entrenamiento y resultados del modelo de visión | Python (Colab) |
| [`docs/`](docs/) | Descripción, requerimientos, matriz de verificación, manual de usuario, roles y declaración de IA | Markdown |
| [`evidencias/`](evidencias/) | Salidas de Valgrind, strace y otras pruebas | Texto |

## Empezar

- **Usar el equipo:** [manual de usuario](docs/manual_usuario.md).
- **Instalar en una Jetson nueva (bring-up):** [`sistema/README.md`](sistema/README.md), un solo comando: `sudo bash sistema/scripts/instalar_jetson.sh`.
- **Compilar y probar en un PC:** [`daemon/README.md`](daemon/README.md).
- **Flashear el ESP32-C6:** [`firmware/esp32c6/README.md`](firmware/esp32c6/README.md).
- **Entender el protocolo:** [`docs/protocolo_uart.md`](docs/protocolo_uart.md).

## Documentos de entrega

| Entregable | Documento |
|---|---|
| **Informe completo (PDF)** | [`docs/informe.pdf`](docs/informe.pdf) |
| **Matriz de verificación (Excel)** | [`docs/matriz_verificacion.xlsx`](docs/matriz_verificacion.xlsx) |
| **Video de demostración** | [Ver en Google Drive](https://drive.google.com/file/d/1UN6L1oW5h1z1YRvME4_Swf4qBZ7Dr5hf/view?usp=sharing): panel web y tres accesos (sin EPP, solo casco, con casco y chaleco) |
| Descripción del sistema | [`docs/descripcion.md`](docs/descripcion.md) |
| **Arquitectura y diagramas de interacción** | [`docs/arquitectura.md`](docs/arquitectura.md) |
| Análisis de requerimientos | [`docs/requerimientos.md`](docs/requerimientos.md) |
| Matriz de verificación | [`docs/matriz_verificacion.md`](docs/matriz_verificacion.md) |
| Roles, actividades y aportes | [`docs/roles.md`](docs/roles.md) |
| Declaración de uso de IA | [`docs/declaracion_ia.md`](docs/declaracion_ia.md) |
| Resultados del modelo | [`modelo/README.md`](modelo/README.md) |
| Manual de usuario | [`docs/manual_usuario.md`](docs/manual_usuario.md) |

## Equipo

Sebastián Rodríguez López · Rafael Ricardo Choperena · William Camilo Obando · Mateo Duque Gaviria. Ver [roles](docs/roles.md).

## Licencias

Dataset [Construction-PPE de Ultralytics](https://docs.ultralytics.com/datasets/detect/construction-ppe) (CC BY 4.0). El entrenamiento usa Ultralytics (AGPL-3.0). La licencia del código está pendiente de acuerdo del equipo: ver [`docs/licencias.md`](docs/licencias.md). No se suben al repositorio el dataset, imágenes de personas, pesos ni motores TensorRT.
