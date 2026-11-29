# Biblioteca del protocolo UART

Biblioteca en C99, sin dependencias, que arma y lee las tramas entre la Jetson y el ESP32-C6. **La usan los dos lados**: el firmware la incluye como componente de ESP-IDF y el daemon la enlaza como biblioteca estática. Así no puede haber dos interpretaciones distintas del formato.

```
AA │ tipo │ secuencia │ longitud │ datos (0–48 B) │ CRC16 (little-endian)
```

La especificación completa (tipos de mensaje, estados, tiempos y ejemplos de tramas) está en [`../../docs/protocolo_uart.md`](../../docs/protocolo_uart.md).

| Archivo | Qué es |
|---|---|
| `include/protocolo.h` | Tipos de mensaje, estados y funciones públicas |
| `src/protocolo.c` | Armado de tramas, parser byte a byte y CRC16 |
| `test/test_protocolo.c` | 19 pruebas Unity: CRC de referencia, tramas truncadas o corruptas, resincronización |
| `test/unity/` | Framework Unity (licencia MIT, ver `LICENSE.txt`) |

## Probar en un PC

```bash
cmake -S common/protocolo -B build-proto
cmake --build build-proto
ctest --test-dir build-proto --output-on-failure
```

Si se cambia el formato, hay que cambiar a la vez esta biblioteca, `docs/protocolo_uart.md` y sus pruebas.
