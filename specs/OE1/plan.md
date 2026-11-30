# Plan OE1

## Archivos y responsabilidades
- `evento1/sesion_02_6_integrador_covertype.ipynb`: copia del original; solo se editan las celdas de estudiante (RF-9).
- `evento1/parte_a_respuestas.md`: respuestas de la Parte A (RF-8).

## Decisiones por TODO
- TODO 1: train_test_split(stratify) dos veces (0.4 y 0.5) + una tercera para la submuestra; scaler.fit(X_train[:, :N_NUM]).
- TODO 2: 4 × [Linear(256) → BatchNorm1d → ReLU → Dropout(0.1)] → Linear(7); kaiming_normal_(fan_in, relu) en las ocultas.
- TODO 3: AdamW(lr=3e-3, wd=1e-2); λ(s) = (s+1)/spe si s < spe, si no 0.5(1+cos(π(s−spe)/(T−spe))); clip=1.0.
- Corrida 3: nobn_model idéntico sin BatchNorm1d, misma my_opt.
- TODO 4: validate_rows → (x−mean)/scale en numéricas → BUILDERS[...]().load_state_dict().eval() → softmax → DataFrame.

## Ejecución
- local (GPU GTX 1650); `jupyter nbconvert --to notebook --execute --inplace`.
- Las respuestas se escriben en el markdown después de ejecutar (no hace falta volver a ejecutar).

## Decisión justificada
- Se ejecuta el notebook original sin adaptarlo al entorno. Alternativa descartada: parches locales, porque romperían la compatibilidad con Kaggle/Colab.
