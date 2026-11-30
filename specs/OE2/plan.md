# Plan OE2

## Archivos y responsabilidades
- `evento2/sesion_03_6_integrador_eurosat.ipynb`: copia del original; solo se editan las celdas de estudiante (RF-9).
- `evento2/parte_a_respuestas.md`: respuestas de la Parte A (RF-8).

## Decisiones por TODO
- TODO 1: train_test_split(idx_all, test_size=0.3, stratify) y luego 0.5; augment = flip horizontal aleatorio + rot90 k∈{0..3} por imagen.
- TODO 2: fine-tuning: resnet18(weights=IMAGENET1K_V1); fc = Linear(512, C).
- TODO 3: AdamW([{backbone, 1e-4}, {fc, 1e-3}], wd=0.05) + LambdaLR warmup/coseno con spe = ceil(len(y_train)/BATCH); before_epoch=None.
- Corrida 3: probe_model = misma red con requires_grad=False fuera de fc.
- TODO 4: validate_image por imagen → stack → (x/255−mean)/std → modelo eval en device → softmax → DataFrame(clase, confianza).

## Ejecución
- local (GPU GTX 1650); `jupyter nbconvert --to notebook --execute --inplace`.
- Las respuestas se escriben en el markdown después de ejecutar (no hace falta volver a ejecutar).

## Decisión justificada
- Se ejecuta el notebook original sin adaptarlo al entorno. Alternativa descartada: parches locales, porque romperían la compatibilidad con Kaggle/Colab.
