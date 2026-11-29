# Matriz de verificación

41 pruebas: **36 pasan**, 2 pendientes y 3 no aplican. Incluye las pruebas de bring-up (V13–V19) y de factory reset (V20–V22).

La versión editable, con el procedimiento detallado, la evidencia y la fecha de cada prueba, es la hoja de cálculo del equipo. Las evidencias de Valgrind y strace están en [`../evidencias/`](../evidencias/). Cada prueba se relaciona con un requisito en [`requerimientos.md`](requerimientos.md).

**Tipos:** unitaria (una pieza de software aislada, en un PC), integración (el sistema o parte de él en el hardware real), aceptación (el criterio de uso o de desempeño).

| ID | Requisito | Prueba | Tipo | Resultado esperado | Resultado obtenido | Herramienta | Implementa | Verifica | Estado |
|---|---|---|---|---|---|---|---|---|---|
| V01 | Comunicación SBC–MCU | Codificación y decodificación de tramas con CRC16 | Unitaria | Tramas válidas aceptadas; CRC o longitud erróneos rechazados | Pruebas de test_protocolo pasan | GoogleTest + Valgrind |   |   | Pasa |
| V02 | Comunicación SBC–MCU | Enlace: latido, ACK, reintentos y NACK | Unitaria | Órdenes confirmadas con ACK; reintento sin ACK; enlace caído tras 800 ms sin respuesta | Pruebas de test_enlace pasan | GoogleTest + Valgrind |   |   | Pasa |
| V03 | Comunicación SBC–MCU | Puerto serie sobre pseudoterminal | Unitaria | Bytes enviados y recibidos sin pérdida | Pruebas de test_puerto_serie pasan | GoogleTest + Valgrind |   |   | Pasa |
| V04 | Comunicación SBC–MCU | Latido real de la Jetson al ESP32 | Integración | Un latido cada 200 ms | 50 escrituras a /dev/ttyTHS1 en 10 s (5 por segundo) | strace 4.21 |   | Sebastián Rodríguez López | Pasa |
| V05 | Comunicación SBC–MCU | Formato de trama en el cable | Integración | AA│tipo│seq│len│datos│CRC16 con secuencia creciente | AA 01 BB 00 5B 39 (LATIDO, seq 187) y luego seq 188; AA 85 … (EVENTO_DISTANCIA 1598 mm) | strace 4.21 |   | Sebastián Rodríguez López | Pasa |
| V06 | Comunicación SBC–MCU | Enlace estable en operación prolongada | Integración | 0 errores de CRC | Más de 1 h: 22 951 tramas ok, 0 errores de CRC, 1 reintento, 1 NACK | journalctl |   | Sebastián Rodríguez López | Pasa |
| V07 | Comunicación SBC–MCU | Fail-safe por pérdida de enlace | Integración | ESP32 en estado seguro en menos de 1 s | Rojo con apagón corto cada segundo al detener el daemon | systemctl + inspección visual |   | Sebastián Rodríguez López | Pasa |
| V08 | Comunicación SBC–MCU | Recuperación del enlace | Integración | El semáforo vuelve a reposo al reanudar los latidos | Reposo unos 10 s después de arrancar el daemon | systemctl + inspección visual |   | Sebastián Rodríguez López | Pasa |
| V09 | Variable física | Divisor de nivel del ECHO del HC-SR04 | Integración | ECHO por debajo de 3,3 V en el GPIO | VCC 4,667 V; punto medio 3,1 V | Multímetro |   | Sebastián Rodríguez López | Pasa |
| V10 | Variable física | La distancia medida llega al daemon | Integración | Distancia en mm con indicador de validez | EVENTO_DISTANCIA con 1598 mm y lectura válida | strace + dashboard |   | Sebastián Rodríguez López | Pasa |
| V11 | Variable física | La mano frente al sensor inicia la verificación | Integración | Presencia a 5–40 cm confirmada en 200 ms | La mano a menos de 40 cm inicia la cuenta regresiva | Dashboard + inspección visual |   | Sebastián Rodríguez López | Pasa |
| V12 | Variable física | Cuenta regresiva de 10 s y paso a verificación | Unitaria | 10 s sin exigir encuadre; luego VERIFICANDO; sin sensor no hay cuenta | 5 pruebas de la máquina de estados pasan | GoogleTest + Valgrind |   |   | Pasa |
| V13 | Bring-up | Instalación técnica en la Jetson | Integración | El instalador deja el equipo listo y se puede repetir | Pasos 1–7 en OK, 0 avisos; 5 servicios activos | Bash + systemctl |   | Sebastián Rodríguez López | Pasa |
| V14 | Bring-up | Asistente de puesta en marcha | Integración | Sin confirmar no se controla el acceso; la mano 3 s lo habilita | Lista de comprobaciones; la mano 3 s completa y empieza la operación | Dashboard + inspección visual |   | Sebastián Rodríguez López | Pasa |
| V15 | Bring-up | Lógica de la puesta en marcha | Unitaria | Confirmar, retirar la mano, sin enlace, sin cámara, la hora no bloquea | 7 de 7 casos | GoogleTest + Valgrind |   |   | Pasa |
| V16 | Bring-up | Prueba de lámparas al encender el ESP32 | Integración | Los tres LEDs prenden en orden | Rojo, amarillo y verde en secuencia; queda en rojo | Inspección visual |   | Sebastián Rodríguez López | Pasa |
| V17 | Bring-up | Arranque automático tras reiniciar | Integración | El sistema arranca solo y se relanza si falla | epp-daemon activo después de reiniciar | systemctl |   | Sebastián Rodríguez López | Pasa |
| V18 | Bring-up | Hora correcta tras reiniciar sin RTC | Integración | Reloj restaurado al arrancar y sincronizado por HTTP | Llevado a la última hora guardada; sin red al inicio, reintentó y sincronizó; 5 servicios activos | timedatectl + journalctl |   | Sebastián Rodríguez López | Pasa |
| V19 | Bring-up | Manual seguido por alguien no experto | Aceptación | Una persona ajena instala y usa el equipo solo con el manual |   | Observación |   |   | Pendiente |
| V20 | Factory reset | Botón 5 s devuelve el equipo a la puesta en marcha | Integración | Borra eventos, evidencias y marca; restaura epp.conf; reinicia en bring-up | Restaurando… y luego Puesta en marcha; eventos y fotos borrados | Cable + journalctl |   | Sebastián Rodríguez López | Pasa |
| V21 | Factory reset | Script epp-fabrica | Unitaria | Solo borra eventos, fotos y marca | Borra solo lo previsto, restaura la configuración, cancela si no se escribe SI | sh + carpeta de prueba |   |   | Pasa |
| V22 | Factory reset | Lectura y validación de la configuración | Unitaria | Valores válidos aplicados; inválidos conservan el de fábrica y avisan | Pruebas de test_config pasan | GoogleTest + Valgrind |   |   | Pasa |
| V23 | Interfaz (LEDs + web) | Semáforo comandado por la Jetson | Integración | Cada estado prende su LED | Amarillo parpadeando en la cuenta, amarillo al verificar, rojo sin EPP | Inspección visual |   | Sebastián Rodríguez López | Pasa |
| V24 | Interfaz (LEDs + web) | Verde con casco y chaleco reales | Integración | Persona con casco y chaleco obtiene verde |   | Inspección visual + dashboard |   |   | Pendiente |
| V25 | Interfaz (LEDs + web) | Panel: estado, cámara en vivo y cronómetro | Integración | Cámara y cronómetro desde que hay presencia | Cámara visible al detectar la mano; número de 10 a 1 con la indicación | Navegador |   | Sebastián Rodríguez López | Pasa |
| V26 | Interfaz (LEDs + web) | Panel tolerante a campos faltantes | Unitaria | Ningún campo faltante deja el panel en Sin datos | Con un estado incompleto muestra — y no Sin datos | Node.js |   |   | Pasa |
| V27 | Interfaz (LEDs + web) | API JSON del daemon | Unitaria | Estado, eventos y sistema en JSON válido | Pruebas de test_api pasan | GoogleTest + Valgrind |   |   | Pasa |
| V28 | Interfaz (LEDs + web) | Servidor HTTP propio | Unitaria | Responde rutas válidas y rechaza peticiones mal formadas | Pruebas de test_servidor_http pasan | GoogleTest + Valgrind |   |   | Pasa |
| V29 | Actuadores | Relé del torniquete | Integración | — | Mejora futura: la autorización la indica el LED verde; el firmware ya controla el relé (GPIO19) | — |   |   | No aplica |
| V30 | Actuadores | Buzzer | Integración | — | Mejora futura: el aviso lo dan los LEDs; el firmware ya maneja el buzzer (GPIO20) | — |   |   | No aplica |
| V31 | Instrumentación soft | CPU, memoria, temperatura y red | Unitaria | Valores correctos a partir de /proc y /sys | Pruebas de test_instrumentacion pasan | GoogleTest + Valgrind |   |   | Pasa |
| V32 | Instrumentación soft | Acceso a periféricos por dispositivo | Integración | Cámara, UART y GPU identificables | En 3 s: 10 606 ioctl a la GPU, 285 a nvmap, 114 a /dev/video0 (19 cuadros/s), 57 a nvhost-ctrl | strace 4.21 |   | Sebastián Rodríguez López | Pasa |
| V33 | Instrumentación soft | Uso del canal de red | Integración | Peticiones del panel atendidas y medidas | 54 accept4, recvfrom y sendto en 10 s; tabla de red en el panel | strace + dashboard |   | Sebastián Rodríguez López | Pasa |
| V34 | Instrumentación soft | Memoria sin errores ni fugas | Unitaria | 0 errores y 0 fugas | 123 pruebas; ERROR SUMMARY: 0 errors; All heap blocks were freed | Valgrind 3.27.1 |   | Sebastián Rodríguez López | Pasa |
| V35 | Instrumentación soft | Sondeo del kernel con SystemTap | — | — | Kernel 4.9.253-tegra sin CONFIG_KPROBES ni CONFIG_UPROBES | /proc/config.gz |   | Sebastián Rodríguez López | No aplica |
| V36 | Visión | Rendimiento de la inferencia en la Jetson | Integración | Más de 10 cuadros/s | 17,8–19,6 cuadros/s; unos 43 ms por inferencia | journalctl + dashboard |   | Sebastián Rodríguez López | Pasa |
| V37 | Visión | Preprocesamiento, posprocesamiento y NMS | Unitaria | Escalado, decodificación y supresión de solapes correctos | Pruebas de pre y posprocesamiento pasan | GoogleTest + Valgrind |   |   | Pasa |
| V38 | Visión | Decisión sobre varios cuadros | Unitaria | Un cuadro aislado no aprueba; ventana de 1,5 s | Pruebas de test_decidir_multicuadro pasan | GoogleTest + Valgrind |   |   | Pasa |
| V39 | Visión | Registro SQLite y codificador JPEG | Unitaria | Eventos guardados; JPEG válido; poda a 200 fotos | Pruebas de test_registro y test_jpeg pasan | GoogleTest + Valgrind |   |   | Pasa |
| V40 | Visión | Evaluación del modelo | Aceptación | Métricas por clase y matriz de confusión | Validación: P 0,871, R 0,731, mAP50 0,782; AP50 casco 0,862, chaleco 0,932 | Colab + Ultralytics |   | Sebastián Rodríguez López | Pasa |
| V41 | Caja prototipo | Montaje en la caja | Integración | Nada a menos de 40 cm del sensor; luces visibles | Se repitieron con todo montado las pruebas de integración | Inspección visual |   | Sebastián Rodríguez López | Pasa |

Las pruebas unitarias se ejecutan con `ctest` (daemon y protocolo) y con Valgrind; las de integración, en la Jetson con el ESP32 conectado. La columna **Implementa** la completa el grupo; quien verifica una prueba no debe ser quien implementó esa parte.
