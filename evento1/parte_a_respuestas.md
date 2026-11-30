# Evento 1 · Parte A — Respuestas

**1. Dos corridas**
- (a) **A sobreajusta.** La pérdida de entrenamiento baja hasta ≈0.02 en la época 30. La de validación toca su mínimo (≈0.45) hacia la época 5–6 y después sube hasta ≈0.81. **B subajusta o va lenta.** Las dos curvas van juntas, sin brecha, y siguen bajando en la época 30 (≈0.72).
- (b) A: early stopping en la época ≈6, o más weight decay/Dropout. Funcionó si la validación deja de subir y la brecha se cierra, con un mínimo de validación ≤0.45. B: subir η (o el tamaño del modelo o las épocas). Funcionó si las curvas caen más rápido y llegan bastante por debajo de 0.72.

**2. Un cálculo de varianza**
- (a) Factor = n_in·σ²·½ = 400·0.0025·0.5 = **0.5**.
- (b) Var(a₁₀) = 0.5¹⁰·Var(a₀), así que std(a₁₀) = 0.5⁵ ≈ **0.031** veces la inicial (≈3 %).
- (c) σ = √(2/n_in) = √(2/400) ≈ **0.071**: es la inicialización **He (Kaiming)**.

**3. Tres inicializaciones**
- (a) **I = He**: std(a_l) ≈1 estable en las 15 capas y ‖∇W‖ ≈5 parejo. **III = Xavier**: std cae ≈×0.71 (=1/√2) por capa, de 0.72 a ≈0.006. **II = PyTorch por defecto**: cae más rápido (0.33 → 0.12 → 0.06, ≈×0.4 por capa) hasta que los sesgos la sostienen en ≈0.02, y el gradiente de las primeras capas es ≈10⁻⁵.
- (b) Entrenaría **I (He)**. Con II, las primeras capas reciben gradientes ≈10⁻⁵ (1000× menos que las últimas) y casi no aprenden. Con III la señal se desvanece hacia adelante (≈0.006) y el aprendizaje es lento.

**4. La pérdida inicial (C = 7, ln 7 ≈ 1.95)**
- (a) 1.95 ≈ ln 7: **está bien**, predicciones casi uniformes como se espera al inicio.
- (b) 38.2: **mal**. Los logits son enormes y el modelo se equivoca con mucha confianza. Sospecho una inicialización con escala muy grande o entradas sin estandarizar (p. ej. la elevación en metros).
- (c) 0.03: **sospechoso**. Antes de entrenar no se puede acertar con tanta confianza. Sospecho una fuga (la etiqueta está entre las entradas) o un error (evaluar un modelo ya entrenado, o una pérdida mal calculada).

**5. Tamaño del lote**
- (a) **Q usa lotes de 16.** (1) Su curva tiene muchísimos pasos por época y es muy ruidosa: un lote pequeño da un gradiente con más varianza. P tiene pocos puntos (≈20 por época) y es suave. (2) Q tarda 0.82 s/época frente a 0.14 s: más pasos pequeños aprovechan peor el hardware.
- (b) Con 64× más ejemplos por lote hay 64× menos pasos, así que hay que **escalar η** (regla lineal: η ≈ 0.05·64; o ×√64 = ×8 si es más conservador). El **warmup** sube η gradualmente al inicio para no divergir mientras los pesos y las estadísticas siguen en su estado inicial y los gradientes son grandes.

**6. Profundidad y weight decay**
- (a) **No estoy de acuerdo.** En la red de 40 capas, entrenamiento (≈0.53) y validación (≈0.58) van juntos, sin brecha, y quedan muy por encima de la de 6 capas (entrenamiento ≈0.24). Además hay un pico inestable en la época 3 (validación ≈1.3). Eso es un problema de **optimización/subajuste**, no sobreajuste, y Dropout lo empeoraría. Cambiaría a bloques **residuales con normalización** (LayerNorm/BatchNorm), inicialización He y warmup, o usaría menos capas.
- (b) `Adam(weight_decay=λ)` suma λθ al gradiente, y luego eso se divide por √v̂: la penalización queda acoplada y es desigual, débil en los pesos con gradientes grandes. `AdamW` la **desacopla**: θ ← θ − η(m̂/√v̂ + λθ), así que todos los pesos decaen por igual. Se prefiere AdamW porque la regularización es predecible e independiente de la escala del gradiente, y en la práctica generaliza mejor.
