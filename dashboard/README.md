# Panel web

Página de seguimiento del verificador: HTML, CSS y JavaScript sin frameworks ni dependencias. nginx la sirve en el puerto 80 y reenvía `/api/` al daemon, que solo escucha en `127.0.0.1:8081`.

Es **de solo lectura**: desde la red no se puede autorizar el paso, borrar datos ni cambiar la configuración. Si la API deja de responder, la página lo dice y nunca muestra un verde viejo.

## Qué muestra

| Sección | Contenido |
|---|---|
| Puesta en marcha | Solo en un equipo nuevo o restaurado: comprobaciones (cámara, ESP32, sensor, hora) y barra de confirmación con la mano |
| Estado | Luz del semáforo, estado, mensaje, enlace con el ESP32, presencia, distancia y hora del equipo |
| Cámara en vivo | Aparece al detectar la mano: imagen con las detecciones, cuenta regresiva de 10 s, aviso de verificación y resultado |
| Resumen | Verdes, rojos, cuadros por segundo y tiempo de inferencia |
| Últimos eventos | Fecha, resultado, prenda que faltó y fracción de cuadros con casco y chaleco |
| Sistema | CPU, GPU, memoria, temperaturas, tráfico por interfaz, puertos en escucha, enlace UART y telemetría del ESP32 |

## Archivos

| Archivo | Para qué |
|---|---|
| `index.html` | Estructura de la página |
| `app.js` | Consulta la API (estado cada 300 ms, imagen cada 200 ms solo mientras el panel de cámara está visible) y actualiza la página |
| `styles.css` | Estilos, semáforo y superposición del cronómetro |
| `nginx-epp.conf` | Sitio de nginx (va en `/etc/nginx/sites-available/epp`) |

## Instalar

Lo hace `sistema/scripts/instalar_jetson.sh`. Para actualizar solo la página en la Jetson:
```bash
sudo install -m 644 dashboard/index.html dashboard/app.js dashboard/styles.css /opt/epp/dashboard/
```
En el navegador: `http://epp-jetson.local/` (o la IP del equipo), y recargar con Ctrl+Shift+R.
