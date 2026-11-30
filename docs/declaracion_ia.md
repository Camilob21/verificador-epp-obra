# Declaración de uso de inteligencia artificial

El grupo usó asistentes de IA de forma intensiva para diseñar, programar, depurar y documentar. Nada generado por IA se tomó como correcto sin comprobarlo: todo código pasó por pruebas automáticas y por pruebas en el equipo real, y las decisiones (umbrales, alcance, qué montar) las tomó el grupo.

## Herramientas y mecanismo

- **Claude (Anthropic), en claude.ai**, con un espacio de trabajo Linux donde el asistente compilaba y probaba el código antes de entregarlo. El código llegó al repositorio como parches que el estudiante revisó y aplicó con `git am`; esos commits llevan la línea `Co-Authored-By: Claude`.
- **ChatGPT (OpenAI)** generó la estructura inicial del repositorio el 20-nov-2026 (ver [`desarrollo/pasos_publicacion_inicial.md`](desarrollo/pasos_publicacion_inicial.md)).
- El firmware tiene su propio registro en [`../firmware/esp32c6/docs/registro_ia.md`](../firmware/esp32c6/docs/registro_ia.md).
- Los cuatro integrantes usaron Claude para consultas, explicación de conceptos y revisión de su parte del trabajo.
- Los chats no se anexan; el uso queda documentado en esta declaración, en los commits marcados con `Co-Authored-By: Claude` y en el registro de IA del firmware.

## En qué momentos y para qué

| Momento | Uso de la IA | Cómo se verificó |
|---|---|---|
| Diseño | Arquitectura Jetson + ESP32, protocolo UART, máquina de estados, flujo con la mano y la cuenta regresiva | Discusión con el grupo; prueba del flujo en el equipo |
| Daemon en C++ | Código de captura, pre y posprocesamiento, decisión, API, registro, instrumentación, puesta en marcha | 123 pruebas GoogleTest; ASan/UBSan; Valgrind; compilación en la Jetson (GCC 7.5) y en CI (GCC 11) |
| Scripts y servicios | Instalador, factory reset, reloj sin RTC, unidades systemd | Prueba del script de reset en carpeta aislada; instalación real con 0 avisos; prueba de reinicio |
| Panel web | HTML, CSS y JavaScript | Simulación con Node y respuestas de prueba; uso en el navegador con la Jetson |
| Depuración | Diagnóstico de la cámara, del enlace UART, del reloj | Registros del kernel (`dmesg`), `journalctl`, strace |
| Electrónica | Cálculo del divisor del ECHO y conexiones | Medición con multímetro antes de conectar (3,1 V) |
| Modelo | Notebook de evaluación en Colab e interpretación de métricas | Ejecución sobre los resultados reales del entrenamiento |
| Documentación | Manual de usuario, matriz, informe, README | Revisión del grupo contra lo medido; cada cifra sale de una prueba registrada |

## Errores de la IA que se detectaron y corrigieron

- Atribuyó el error de la cámara a la suspensión automática del USB. `dmesg` mostró `Failed to set UVC probe control: -75`; la causa real se corrigió con el ajuste `uvcvideo quirks=0x04`.
- Indicó comandos de CMake (`-S` y `-B`) que no existen en la versión 3.10 de la Jetson.
- Faltó un `#include <cstddef>`: lo detectó la integración continua con GCC 11.
- Una comparación de tiempos en punto flotante podía saltarse un latido; se corrigió con un margen.
- Usó variables atómicas de 64 bits en una interrupción del ESP32-C6 (RISC-V de 32 bits); se cambiaron a 32 bits.
- Propuso detectar a la persona con el ultrasónico a 1,5 m; la prueba mostró que no detecta la ropa a esa distancia y el sensor pasó a usarse como botón sin contacto.
- Al desplegar la cuenta regresiva indicó copiar los archivos con `rsync -a`, que conserva las fechas y hacía que `make` no recompilara; se cambió a `rsync -rl`.
- Dio un valor esperado equivocado en una verificación ("3 o más" coincidencias, eran 2); se detectó al comparar con el archivo real.
- El primer notebook de evaluación buscaba un `data.yaml` y una partición de prueba que no existían; se corrigió con la estructura real del dataset.

## Límites que se respetaron

La IA nunca recibió ni guardó contraseñas ni claves de API; los umbrales de decisión no los cambió la IA, se fijan con pruebas con EPP real; las pruebas de hardware las hizo una persona.
