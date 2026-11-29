# Modelo de visión

El equipo usa **YOLOv8n** (el modelo más pequeño de la familia YOLOv8) entrenado para 9 clases de EPP y convertido a **TensorRT FP16** con entrada 480×640. En la Jetson Nano corre a 17,8–19,6 cuadros/s, con unos 43 ms por inferencia.

Lo entrenaron Sebastián Rodríguez López y Rafael Ricardo Choperena en Google Colab.

## Dataset

- **[Construction-PPE de Ultralytics](https://docs.ultralytics.com/datasets/detect/construction-ppe)**, imágenes y anotaciones bajo **CC BY 4.0**.
- Reetiquetado **por nombre** a las 9 clases del proyecto: `person`, `helmet`, `no_helmet`, `vest`, `no_vest`, `goggles`, `no_goggle`, `gloves`, `no_gloves` ([`epp.yaml`](epp.yaml)).
- Particiones: entrenamiento y validación. **No hay partición de prueba.**
- El dataset no se sube al repositorio: el notebook de entrenamiento lo descarga y lo arma en Colab.

## Entrenamiento

| Parámetro | Valor |
|---|---|
| Modelo base | `yolov8n.pt` (preentrenado en COCO) |
| Épocas | 100 (`best.pt` = época 90) |
| Tamaño de imagen | 640 |
| Carpeta en Drive | `epp/runs/base_yolov8n_640/` |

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

AP50 sale de la curva precisión-recall de cada clase; "detectada correctamente" es la diagonal de la matriz de confusión normalizada. Los valores están en [`resultados/`](resultados/).

**Lectura:**
- Las cifras son de **validación**, el mismo conjunto con el que se eligió `best.pt`: son algo optimistas. La prueba con EPP real en el equipo es la evaluación con datos que el modelo nunca vio.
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
| `epp_entrenamiento_colab.ipynb` | Notebook de entrenamiento |
| [`resultados/`](resultados/) | Métricas en CSV |

No se suben pesos (`.pt`, `.onnx`) ni motores TensorRT (`.engine`): los modelos entrenados con Ultralytics quedan bajo AGPL-3.0 (ver [`../docs/licencias.md`](../docs/licencias.md)) y el motor depende de la versión de TensorRT de cada Jetson.
