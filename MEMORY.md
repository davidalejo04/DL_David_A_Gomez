# MEMORY.md — Estado del taller

Última actualización: 2026-11-30

## Estado por OE
| OE | Evento | Spec | Plan/Tareas | Notebook | Parte A | Push |
|---|---|---|---|---|---|---|
| OE1 | Covertype (S02) | implementada | completas | ejecutado local (CPU) | hecha | ✓ |
| OE2 | EuroSAT (S03) | implementada | completas | ejecutado en Kaggle | hecha | ✓ |
| OE3 | LLM estilo Quijote (S06) | implementada | completas | ejecutado en Kaggle | hecha | ✓ (coautor Daniel Pareja Perez) |

## Decisiones
- 2026-11-29: Evento 1 se ejecutó en local, en CPU: el driver NVIDIA (CUDA 11.7) es demasiado viejo para torch 2.14. Evento 2 en CPU se quedó sin memoria → eventos 2 y 3 se ejecutaron en Kaggle T4 (los ejecutó el usuario).
- 2026-11-30: Eventos 2 y 3 usan los TODO escritos por la pareja. Se restauró una celda de verificación modificada (E2 celda 22), se reescribió la sección 7 del E3 (la evaluación original medía el r=16) y se corrigieron números de las respuestas con las salidas reales. Ambos se volvieron a ejecutar.
- Cuestionario = Parte A (PDF); Parte B = notebook con sus 5 preguntas.
- Solo se editan celdas de estudiante; el notebook debe seguir corriendo tal cual en Kaggle/Colab.
- Visibilidad del repo: no se toca (la gestiona el usuario).
- Coautor del evento 3: Daniel Pareja Perez (`dpareja1`).
- OE1 receta: MLP 4×256 He + BatchNorm + Dropout 0.1; AdamW lr 3e-3 wd 1e-2, warmup 1 época + coseno, clip 1.0. Cambio único: sin BatchNorm.
- OE2 receta (de la pareja): ResNet-18 ImageNet fine-tuning; AdamW (backbone 1e-4, fc 1e-3, wd 1e-2), warmup + coseno, freeze_bn; augment hflip + vflip + rot90. Cambio único: linear probe.
- OE3: TODO 2 según enunciado (r=16). Cambio único: r=4.

## Resultados clave
- OE1: línea base val_loss 1.196 / F1 0.094 (solo predice la clase 2); receta 0.339 / F1 0.772 (prueba acc 0.860); sin BatchNorm 0.347 / F1 0.761.
- OE2: CNN desde cero val_acc 0.925; fine-tuning 0.975 (prueba 0.976); linear probe 0.905.
- OE3: J_test base 2.593, prompt 2.506, LoRA r16 1.939, r4 1.956; giros LoRA 0.9, otras 0.0.
