# Roles, actividades y aportes

El grupo trabajó reunido en las sesiones del proyecto; dentro de ellas, cada integrante se encargó de una parte.

| Integrante | Rol | Actividades y aportes | Pruebas que verificó |
|---|---|---|---|
| Sebastián Rodríguez López | Integración del sistema en la Jetson, entrenamiento del modelo y pruebas de hardware | Entrenó el modelo en Colab (con Rafael Ricardo Choperena); puesta a punto de la Jetson (cámara, servicio, red); montaje y medición del sensor y su divisor; semáforo de LEDs; flasheo del firmware; despliegue de cada versión; pruebas de integración; Valgrind y strace; caja | V04–V11, V13, V14, V16–V20, V23–V25, V32–V36, V40, V41 |
| Rafael Ricardo Choperena | Visión artificial (Tópicos) | Entrenamiento y revisión del modelo junto con Sebastián Rodríguez López; evaluación del modelo | V24 (prueba con EPP real), V40 |
| William Camilo Obando | Repositorio, documentación y verificación | Organización del repositorio en GitHub (ramas, revisiones, integración continua); apoyo en la documentación y en la verificación | Revisión del sistema completo; V24 (prueba con EPP real) |
| Mateo Duque Gaviria | Firmware del ESP32-C6 | Firmware en C con ESP-IDF: semáforo, sensor, botón de reset, enlace con latido, fail-safe y telemetría; pruebas del protocolo | Revisión del firmware y del sistema; V24 (prueba con EPP real) |

La [matriz](matriz_verificacion.md) indica en cada prueba quién implementó y quién verificó. Las pruebas de integración en la Jetson las ejecutó quien integró el sistema; los otros tres integrantes revisaron el sistema y repitieron la prueba de acceso con casco y chaleco reales (V24).
