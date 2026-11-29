# epp-daemon — programa principal de la Jetson

Programa en C++17 que corre en la Jetson Nano como servicio systemd. Toma la imagen de la cámara, detecta casco y chaleco con YOLOv8n en TensorRT, decide verde o rojo, le ordena el semáforo al ESP32 por UART, guarda cada decisión con su foto y publica una API local de solo lectura para el panel web.

## Cómo está organizado

| Parte | Carpeta | Qué hace | Dónde compila |
|---|---|---|---|
| `epp_core` | `src/core/`, `include/epp/` | Lógica pura, sin hardware: pre y posprocesamiento, decisión, máquina de estados, puesta en marcha, enlace UART, configuración, API, HTTP, JPEG, instrumentación | Cualquier PC |
| `epp_plataforma` | `src/platform/` | Acceso al sistema: cámara V4L2, puerto serie, SQLite, servidor HTTP, lectura de `/proc` y `/sys` | Cualquier Linux |
| `epp-daemon` | `src/main.cpp`, `src/platform/inferencia_tensorrt.cpp` | Une todo y corre la inferencia | Solo la Jetson (CUDA y TensorRT) |
| Pruebas | `tests/` | 123 pruebas GoogleTest de `epp_core` y `epp_plataforma` | Cualquier PC |

Separar la lógica pura del hardware permite probar casi todo el programa en un PC, sin Jetson ni ESP32.

**Hilos:** el principal hace cámara, inferencia y decisión; uno atiende la UART (latido cada 200 ms aunque la inferencia tarde) y otro la API HTTP. Comparten datos solo bajo candado.

### Módulos principales

| Archivo (`include/epp/`) | Responsabilidad |
|---|---|
| `preprocesamiento.hpp` | YUYV de la cámara → RGB → tensor 480×640 para TensorRT |
| `posprocesamiento.hpp` | Decodifica la salida de YOLOv8 y aplica NMS |
| `decidir_multicuadro.hpp` | Decide por prenda sobre una ventana de 1,5 s: un cuadro aislado nunca aprueba |
| `maquina_estados.hpp` | Reposo → cuenta regresiva (10 s) → verificando → verde / rojo → reposo |
| `puesta_en_marcha.hpp` | Asistente de bring-up: sin confirmar, el equipo no controla el acceso |
| `enlace.hpp` | Lado Jetson del protocolo: latido, órdenes con ACK y reintentos, eventos del ESP32 |
| `config.hpp` | Lectura de `epp.conf` (clave = valor); un valor inválido conserva el de fábrica y avisa |
| `api.hpp`, `http.hpp` | JSON de la API y lo mínimo de HTTP/1.1 |
| `instrumentacion.hpp` | CPU, GPU, memoria, temperaturas, red y puertos desde `/proc` y `/sys` |
| `jpeg.hpp`, `imagen_ppm.hpp` | Codificador JPEG propio y dibujo de las detecciones |

## Compilar y probar en un PC (sin GPU)

Requisitos: compilador C++17, CMake 3.10 o superior, GoogleTest y SQLite.
- Fedora: `sudo dnf install gcc-c++ cmake gtest-devel sqlite-devel`
- Ubuntu/Debian: `sudo apt install build-essential cmake libgtest-dev libsqlite3-dev`

```bash
mkdir -p daemon/build && cd daemon/build
cmake ..
make -j$(nproc)
ctest --output-on-failure
```

Es normal el mensaje `TensorRT/CUDA no encontrados: epp-daemon se omite`: en un PC se compilan el núcleo, la plataforma y las pruebas.

Revisión de memoria con Valgrind (compilación sin optimizar para ver las líneas):
```bash
cmake -DCMAKE_BUILD_TYPE=Debug .. && make -j$(nproc)
valgrind --leak-check=full --error-exitcode=1 ./epp_tests
```

## Compilar en la Jetson Nano (JetPack 4.6.1)

Lo hace el instalador (`sistema/scripts/instalar_jetson.sh`). A mano: CMake 3.10 de Ubuntu 18.04 **no acepta `-S` ni `-B`**, se configura desde la carpeta `build`.

```bash
mkdir -p daemon/build && cd daemon/build
cmake -DBUILD_TESTING=OFF ..
make -j4
```

Debe aparecer `TensorRT y CUDA encontrados: se compila epp-daemon`.

El motor TensorRT se genera **en la Jetson** a partir del ONNX (entrada 480×640) y no se sube al repositorio, porque depende de la versión de TensorRT:
```bash
trtexec --onnx=best.onnx --saveEngine=yolov8n_480x640_fp16.engine --fp16
```

## Ejecutar

En la Jetson corre como servicio (`systemctl status epp-daemon`). Para probarlo a mano, primero `sudo systemctl stop epp-daemon`, porque la cámara solo la puede usar un programa a la vez.

```bash
./epp-daemon -c /etc/epp/epp.conf            # cámara + ESP32; Ctrl+C para terminar
./epp-daemon -c /etc/epp/epp.conf -n 600     # termina tras 600 cuadros
./epp-daemon -c /etc/epp/epp.conf -i foto.ppm  # una imagen PPM 640×480, sin cámara
```

La configuración (umbrales, tiempos, dispositivos, rutas) está comentada en [`../sistema/epp.conf.example`](../sistema/epp.conf.example) y se cambia sin recompilar.

## API local (solo lectura)

Escucha en `127.0.0.1:8081`; nginx la publica en el puerto 80 bajo `/api/`.

| Ruta | Contenido |
|---|---|
| `GET /api/estado` | Estado, luz, mensaje, cuenta regresiva, puesta en marcha, enlace con el ESP32, presencia y distancia, hora, rendimiento |
| `GET /api/eventos?limite=N` | Últimas decisiones registradas (máximo 500) |
| `GET /api/sistema` | Instrumentación: CPU, GPU, memoria, temperaturas, red por interfaz, puertos, enlace UART y telemetría del ESP32 |
| `GET /api/config` | Configuración efectiva |
| `GET /api/camara.jpg` | Último cuadro con las detecciones dibujadas (si `camara_en_vivo = si`) |
