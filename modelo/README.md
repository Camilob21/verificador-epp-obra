# Modelo de visión

El equipo usa **YOLOv8n** (el modelo más pequeño de la familia YOLOv8) entrenado para 9 clases de EPP y convertido a **TensorRT FP16** con entrada 480×640. En la Jetson Nano corre a 17,8–19,6 cuadros/s, con unos 43 ms por inferencia.

Lo entrenaron Sebastián Rodríguez López y Rafael Ricardo Choperena en Google Colab.

## Dataset

- **[Construction-PPE de Ultralytics](https://docs.ultralytics.com/datasets/detect/construction-ppe)**, imágenes y anotaciones bajo **CC BY 4.0**.
- Reetiquetado **por nombre** a las 9 clases del proyecto: `person`, `helmet`, `no_helmet`, `vest`, `no_vest`, `goggles`, `no_goggle`, `gloves`, `no_gloves` ([`epp.yaml`](epp.yaml)).
- Particiones: **800 imágenes de entrenamiento y 200 de validación**. **No hay partición de prueba.**
- Se descartan las clases que no se verifican (`boots`, `no_boots`, `forklift`); las imágenes que quedan sin cajas se conservan como fondo.

| Clase | Cajas en entrenamiento | Cajas en validación |
|---|---|---|
| person | 1962 | 481 |
| helmet | 1282 | 294 |
| no_helmet | 634 | 179 |
| vest | 1476 | 340 |
| no_vest | 437 | 130 |
| goggles | 612 | 139 |
| no_goggle | 265 | 82 |
| gloves | 1548 | 381 |
| no_gloves | 839 | 203 |

Las clases "sin prenda" tienen menos ejemplos que las de la prenda (por ejemplo, 437 cajas de `no_vest` frente a 1476 de `vest`), y `no_goggle` es la más escasa: coincide con que sean las que peor se detectan.
- El dataset no se sube al repositorio: el notebook de entrenamiento lo descarga y lo arma en Colab.

## Entrenamiento

| Parámetro | Valor |
|---|---|
| Modelo base | `yolov8n.pt` (preentrenado en COCO) |
| Épocas | 100 (`best.pt` = época 90) |
| Tamaño de imagen | 640 |
| Carpeta en Drive | `epp/runs/base_yolov8n_640/` |
| Entorno | Google Colab, GPU NVIDIA L4, Ultralytics 8.4.215, PyTorch 2.14 |
| Tiempo | 8,0 min (4,8 s por época) |
| Tamaño del modelo | 3,13 millones de parámetros, 8,6 GFLOPs |
| Exportación | ONNX (opset 12) para convertirlo a TensorRT en la Jetson |

También se entrenó un **YOLO26n** con los mismos datos ([`resultados/metricas_resumen_reportado.csv`](resultados/metricas_resumen_reportado.csv)): mAP50 0,767 frente a 0,782 del YOLOv8n, mAP50-95 0,542 frente a 0,545, y 12,8 min de entrenamiento frente a 8,0. Se desplegó el **YOLOv8n**: rinde igual o algo mejor y entrena más rápido.

## Resultados en validación

| Métrica (`best.pt`) | Valor |
|---|---|
| Precisión | 0,871 |
| Recall | 0,731 |
| mAP50 | 0,782 |
| mAP50-95 | 0,545 |

| Clase | AP50 | Detectada correctamente | Error principal |
|---|---|---|---|
| person | 0,942 | 95 % | — |
| helmet (casco) | 0,862 | 85 % | 12 % no detectado |
| no_helmet (sin casco) | 0,655 | 66 % | **7 % confundido con casco**; 24 % no detectado |
| vest (chaleco) | 0,932 | 92 % | 5 % no detectado |
| no_vest (sin chaleco) | 0,715 | 67 % | **8 % confundido con chaleco**; 18 % no detectado |
| goggles (gafas) | 0,947 | 96 % | — |
| no_goggle (sin gafas) | 0,467 | 61 % | 32 % no detectado |
| gloves (guantes) | 0,830 | 86 % | 12 % no detectado |
| no_gloves (sin guantes) | 0,677 | 68 % | 24 % no detectado |

**Precisión y recall por clase** (validación final de `best.pt` al terminar el entrenamiento; global P 0,885, R 0,727, mAP50 0,781, mAP50-95 0,545):

| Clase | Precisión | Recall | mAP50-95 |
|---|---|---|---|
| person | 0,909 | 0,896 | 0,778 |
| helmet | 0,916 | 0,820 | 0,667 |
| no_helmet | 0,888 | 0,574 | 0,408 |
| vest | 0,951 | 0,903 | 0,733 |
| no_vest | 0,890 | 0,638 | 0,482 |
| goggles | 0,888 | 0,942 | 0,650 |
| no_goggle | 0,709 | 0,402 | 0,141 |
| gloves | 0,894 | 0,772 | 0,630 |
| no_gloves | 0,916 | 0,593 | 0,412 |

Las cifras globales de esta validación final difieren un poco de las del registro por época (P 0,871, R 0,731) porque Ultralytics vuelve a evaluar `best.pt` ya optimizado para inferencia.

AP50 sale de la curva precisión-recall de cada clase; "detectada correctamente" es la diagonal de la matriz de confusión normalizada. Los valores están en [`resultados/`](resultados/).

**Lectura:**
- Las cifras son de **validación**, el mismo conjunto con el que se eligió `best.pt`: son algo optimistas. La prueba con EPP real en el equipo (30-nov-2026) es la evaluación con datos que el modelo nunca vio: en 15 intentos con luz controlada, los 4 verdes llegaron con casco y chaleco detectados en el 100 % de los cuadros y los 11 rojos tuvieron la prenda faltante por debajo del 60 % exigido.
- Casco y chaleco se detectan bien. Lo débil es detectar la **ausencia** de una prenda, que es menos distintiva que la prenda.
- El error peligroso para un control de acceso es el **falso verde** (ver la prenda donde no está): 7–8 %. Por eso el daemon no decide con un cuadro, sino con una ventana de 1,5 s, y ante la duda da rojo.
- Las gafas se detectan bien (0,947) pero su ausencia no (0,467): por eso no se exigen.
- La curva F1 de todas las clases tiene su máximo (0,79) con confianza 0,349.
- El mAP se estabiliza desde la época 60; la pérdida de cajas en validación deja de bajar mientras la de entrenamiento sigue cayendo (sobreajuste leve, sin que empeore la validación). Más datos ayudarían más que más épocas.

## Archivos

| Archivo | Qué es |
|---|---|
| [`epp.yaml`](epp.yaml) | Clases y particiones del dataset reetiquetado |
| [`evaluacion_modelo_V40.ipynb`](evaluacion_modelo_V40.ipynb) | Notebook de evaluación (Colab): métricas, evolución del entrenamiento, matriz de confusión y curvas |
| [`epp_entrenamiento_colab.ipynb`](epp_entrenamiento_colab.ipynb) | Notebook de entrenamiento (Colab): descarga y reetiquetado del dataset, entrenamiento de YOLO26n y YOLOv8n, validación por clase y exportación a ONNX. Se le quitaron las imágenes de ejemplo del dataset y el registro época por época |
| [`resultados/`](resultados/) | Métricas en CSV |

No se suben pesos (`.pt`, `.onnx`) ni motores TensorRT (`.engine`): los modelos entrenados con Ultralytics quedan bajo AGPL-3.0 (ver [`../docs/licencias.md`](../docs/licencias.md)) y el motor depende de la versión de TensorRT de cada Jetson.
