# Evidencias

Salidas de las herramientas de inspección citadas en la [matriz de verificación](../docs/matriz_verificacion.md). No contienen imágenes de personas.

| Archivo | Prueba | Qué demuestra |
|---|---|---|
| `valgrind_pruebas.txt` | V34 | 123 pruebas del daemon con Valgrind memcheck: 0 errores, todos los bloques de memoria liberados |
| `strace_resumen.txt` | V04, V33 | Llamadas al sistema del daemon en 10 s: latido de 200 ms (50 escrituras a la UART), peticiones HTTP, lecturas de `/proc` |
| `strace_perifericos.txt` | V05, V10 | Acceso a la cámara (V4L2 con buffers MMAP) y a la UART, con las tramas del protocolo |
| `strace_ioctl_por_dispositivo.txt` | V32 | Llamadas ioctl por dispositivo en 3 s: GPU, memoria compartida, cámara (19 cuadros/s) |
| `kernel_systemtap.txt` | V35 | El kernel de JetPack no tiene `CONFIG_KPROBES` ni `CONFIG_UPROBES`: SystemTap no se puede usar |

Cómo se generaron:
```bash
# En un PC, desde daemon/build compilado en modo Debug
valgrind --leak-check=full --show-leak-kinds=definite,indirect --error-exitcode=1 ./epp_tests > valgrind_pruebas.txt 2>&1
# En la Jetson, con el servicio corriendo
sudo timeout -s INT 10 strace -f -c -p $(pidof epp-daemon) -o strace_resumen.txt
sudo timeout -s INT 3 strace -f -y -e trace=ioctl,read,write -p $(pidof epp-daemon) 2>&1 | grep -E "video0|ttyTHS1" | head -20 > strace_perifericos.txt
zcat /proc/config.gz | grep -E "KPROBES|UPROBES" > kernel_systemtap.txt
```
