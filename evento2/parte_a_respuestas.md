# Evento 2 · Parte A — Respuestas

**1. Permutar los píxeles**
- (a) **X = MLP**: 1 707 274 parámetros, y la permutación casi no lo afecta (0.441 → 0.438). **Y = CNN**: solo 66 570 parámetros, y cae de 0.604 a 0.405 al permutar.
- (b) El MLP no tiene noción de orden: una permutación fija solo reordena sus pesos y puede aprender lo mismo. La CNN supone **localidad** (los píxeles vecinos están relacionados y los patrones son locales y se repiten en el espacio). Al barajar se rompe la estructura espacial que explotan sus filtros 3×3.

**2. Formas, parámetros y campo receptivo**
- (a) Conv1: **32×64×64** · Conv2 (stride 2): **64×32×32** · MaxPool: **64×16×16**.
- (b) Conv2: 32·64·3·3 + 64 = **18 496** parámetros. Una densa de 32·64·64 = 131 072 entradas a 64·32·32 = 65 536 salidas tendría 131 072·65 536 + 65 536 ≈ **8.6·10⁹**. La diferencia la explican la **conectividad local** y los **pesos compartidos**.
- (c) Tras la conv2, cada posición ve **5×5** píxeles de la entrada. Tras el MaxPool ve **7×7**.

**3. BatchNorm y data augmentation**
- (a) **B = sin BatchNorm**: aprende lo menos en 12 épocas (0.502 entrenamiento / 0.501 validación). **C = con BatchNorm**: entrena rápido pero sobreajusta (0.800 / 0.611). **A = BatchNorm + augmentation**: 0.688 / 0.656, la mejor validación.
- (b) A tiene menos accuracy de entrenamiento que C pero más de validación porque la augmentation hace más difícil memorizar el entrenamiento (cada época ve versiones distintas) y lo regulariza. Calcularía la **brecha entrenamiento − validación**: A = 0.032 frente a C = 0.189.

**4. Profundidad y atajos**
- (a) **No.** P tiene poca brecha (0.565 entrenamiento frente a 0.529 validación) y una pérdida de entrenamiento alta (1.189 frente a 0.992 de Q). No logra ajustar ni el entrenamiento: es un problema de **optimización** (subajuste), no sobreajuste.
- (b) **Q** tiene atajos. a_{l+1} = ReLU(a_l + F(a_l)). El gradiente tiene un camino directo (∂a_{l+1}/∂a_l = I + ∂F/∂a_l), así que no se desvanece al atravesar 20 capas, y a cada bloque le basta aprender la identidad (F ≈ 0) si no aporta.
- (c) Salen de los atajos de **proyección** (conv 1×1 + BatchNorm) donde cambian los canales o hay stride: 16→32 (512 + 64) y 32→64 (2 048 + 128) = **2 752**.

**5. Tres estrategias de transfer learning**
- (a) **II = desde cero**: muy bajo con pocos datos (0.086 con 5 por raza, 0.305 con todas). **III = linear probe**: el mejor con pocos datos (0.762 con 5) pero se estanca (0.849). **I = fine-tuning**: arranca más bajo (0.588) y es el mejor con todas (0.872).
- (b) Con 5 imágenes por raza (185 en total), ajustar ~11 M parámetros sobreajusta y deforma las buenas características de ImageNet. El probe solo entrena la cabeza (~19 k parámetros) y es estable. Con todos los datos hay suficiente señal para que el fine-tuning adapte el backbone a los detalles de las razas y supere a las características congeladas.
- (c) El backbone ya trae características buenas: un η grande las destruiría (olvido catastrófico). La cabeza nueva es aleatoria y necesita aprender rápido. Por eso conviene un η pequeño en el backbone (10⁻⁴) y uno mayor en la cabeza (10⁻³).

**6. CNN frente a ViT**
- (a) El ViT no tiene los sesgos inductivos de la CNN (localidad y equivarianza a traslaciones) y debe aprenderlos de los datos. Con 50 000 imágenes no alcanza: 0.603 frente a 0.693, aun con 811 k parámetros frente a 73 k. El ViT-B/16 preentrenado aprendió esas estructuras de un corpus enorme, y con esa escala sus características generales superan a la CNN (0.943 solo con linear probe).
- (b) Pierde **dónde** está cada patch (la disposición espacial) y la imagen se vuelve una "bolsa de patches". Aun así llega a 0.551, muy por encima de 0.10, porque el contenido de cada patch (colores, texturas, bordes locales) ya informa mucho sobre la clase.
- (c) 32/4 = 8 → 8·8 = 64 patches + [CLS] = **65 tokens**. Con 64×64: 16·16 = 256 + 1 = **257 tokens**. La atención es N×N, así que crece ≈ (257/65)² ≈ **15.6×** (≈16×).
