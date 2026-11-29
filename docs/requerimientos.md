# Análisis de requerimientos

Cada requisito tiene un criterio medible y las pruebas de la [matriz de verificación](matriz_verificacion.md) que lo comprueban. Los requisitos mínimos del curso de Linux Embebido son RF-01 a RF-07; los demás salen del uso como control de acceso.

## Requisitos funcionales

| ID | Requisito | Criterio de aceptación | Pruebas | Estado |
|---|---|---|---|---|
| RF-01 | Comunicación SBC–microcontrolador | Tramas con CRC16 y secuencia; latido cada 200 ms; órdenes con ACK; 0 errores de CRC en operación prolongada | V01–V06 | Cumple |
| RF-02 | Sensado de una variable física | La distancia del HC-SR04 llega al daemon en mm con indicador de validez; la mano a 5–40 cm inicia la verificación | V09–V12 | Cumple |
| RF-03 | Bring-up con manual de usuario | Un equipo nuevo no controla el acceso hasta confirmar cámara, enlace y sensor; el manual permite usarlo sin conocer el sistema | V13–V19 | Cumple; falta V19 (manual seguido por alguien ajeno) |
| RF-04 | Factory reset que vuelve al bring-up | Botón 5 s borra eventos, fotos y configuración y deja el equipo en puesta en marcha | V20–V22 | Cumple |
| RF-05 | Interfaz con LEDs y seguimiento web | Cada estado prende su LED; el panel muestra estado, cámara, cuenta regresiva y eventos | V23–V28 | Cumple; falta V24 (verde con EPP real) |
| RF-06 | Caja prototipo | Todo montado; nada a menos de 40 cm del sensor; luces visibles | V41 | Cumple |
| RF-07 | Instrumentación soft | CPU, GPU, memoria, temperaturas, tráfico por interfaz, puertos en uso y acceso a periféricos visibles y medidos | V31–V35 | Cumple |
| RF-08 | Detectar casco y chaleco | Con casco y chaleco: verde; sin alguno: rojo; decisión sobre una ventana de 1,5 s, nunca con un cuadro aislado | V24, V36–V38, V40 | En prueba (V24 pendiente) |
| RF-09 | Estado seguro ante fallas | Sin latido 800 ms: rojo en menos de 1 s; cualquier duda o error da rojo, nunca verde | V07, V08 | Cumple |
| RF-10 | Registro con evidencia | Cada decisión se guarda con fecha, resultado y foto; máximo 200 fotos | V39 | Cumple |

## Requisitos no funcionales

| ID | Requisito | Criterio de aceptación | Pruebas | Estado |
|---|---|---|---|---|
| RNF-01 | Tiempo real en el borde | Más de 10 cuadros/s en la Jetson Nano | V36 (17,8–19,6 cuadros/s) | Cumple |
| RNF-02 | Funcionamiento autónomo | Arranca solo tras encender; se relanza si falla; hora correcta sin pila de RTC | V17, V18 | Cumple |
| RNF-03 | Bajo uso de recursos | Lenguajes compilados (C++17 y C); sin intérpretes en el equipo; captura sin copias (MMAP) | V32 | Cumple |
| RNF-04 | Memoria sin errores ni fugas | Valgrind sin errores ni fugas sobre las pruebas | V34 | Cumple |
| RNF-05 | Seguridad básica | Panel de solo lectura; el daemon corre sin privilegios; el factory reset corre aparte como root; sin contraseñas en el código ni en el repositorio | Revisión de código | Cumple |
| RNF-06 | Compatibilidad con JetPack 4.6.1 | Compila con GCC 7.5 y CMake 3.10 en la Jetson | V13 | Cumple |
| RNF-07 | Usable por no expertos | Asistente de puesta en marcha, significado de cada luz en el manual, mensajes en español | V14, V19 | Cumple; falta V19 |
