# Documentación

## Entregables

| Documento | Contenido |
|---|---|
| [`informe.pdf`](informe.pdf) | **Informe completo** en un solo archivo: descripción, arquitectura, requerimientos, verificación, resultados del modelo, roles, declaración de IA y mejoras futuras |
| [`matriz_verificacion.xlsx`](matriz_verificacion.xlsx) | Matriz de verificación en hoja de cálculo: las 41 pruebas con procedimiento, evidencia, quién implementó, quién verificó y fecha |
| [Video de demostración](https://drive.google.com/file/d/1UN6L1oW5h1z1YRvME4_Swf4qBZ7Dr5hf/view?usp=sharing) | Panel web y tres accesos: sin EPP (rojo), solo casco (rojo) y con casco y chaleco (verde) |
| [`descripcion.md`](descripcion.md) | Qué es el sistema, cómo se usa, arquitectura de hardware y software, limitaciones y mejoras futuras |
| [`requerimientos.md`](requerimientos.md) | Requisitos funcionales y no funcionales, con criterio de aceptación y las pruebas que los verifican |
| [`matriz_verificacion.md`](matriz_verificacion.md) | 41 pruebas unitarias, de integración y de aceptación, incluidas bring-up y factory reset |
| [`roles.md`](roles.md) | Roles, actividades y aportes de cada integrante |
| [`declaracion_ia.md`](declaracion_ia.md) | Uso de inteligencia artificial: momentos, mecanismos, propósitos y cómo se verificó |
| [`manual_usuario.md`](manual_usuario.md) | Manual para usuarios no expertos: instalación, puesta en marcha, luces y factory reset |

## Referencia técnica

| Documento | Contenido |
|---|---|
| [`arquitectura.md`](arquitectura.md) | **Arquitectura**: vistas física, lógica y de concurrencia, diagramas de interacción de la Jetson y del ESP32, máquinas de estados, escenarios de falla y decisiones de diseño |
| [`protocolo_uart.md`](protocolo_uart.md) | Protocolo entre la Jetson y el ESP32: tramas, mensajes, tiempos y fail-safe |
| [`licencias.md`](licencias.md) | Licencias del dataset, de Ultralytics y del código |
| [`../modelo/README.md`](../modelo/README.md) | Dataset, entrenamiento y resultados del modelo |
| [`../sistema/README.md`](../sistema/README.md) | Bring-up técnico, factory reset, reloj y servicios |
| [`../firmware/esp32c6/docs/`](../firmware/esp32c6/docs/) | Guía paso a paso del firmware, su matriz de pruebas y su registro de IA |

## Histórico

[`desarrollo/`](desarrollo/) guarda cómo se creó el repositorio al inicio del proyecto. Ya no describe el estado actual.
