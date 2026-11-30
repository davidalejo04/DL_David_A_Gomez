# MEMORY.md — Estado del taller

Última actualización: 2026-11-29

## Estado por OE
| OE | Evento | Spec | Plan/Tareas | Notebook | Parte A | Push |
|---|---|---|---|---|---|---|
| OE1 | Covertype (S02) | aprobada | aprobados | pendiente | pendiente | — |
| OE2 | EuroSAT (S03) | aprobada | aprobados | pendiente | pendiente | — |
| OE3 | LLM estilo Quijote (S06) | aprobada | aprobados | pendiente | pendiente | — |

## Decisiones
- 2026-11-29: Eventos 1–2 se ejecutan en local (GTX 1650, `.venv`, Python 3.14); evento 3 en Kaggle T4 (no cabe en 4 GB y su dataset requiere token de Kaggle).
- Cuestionario = Parte A (PDF); Parte B = notebook con sus 5 preguntas.
- Solo se editan celdas de estudiante; el notebook debe seguir corriendo tal cual en Kaggle/Colab.
- Visibilidad del repo: no se toca (la gestiona el usuario).
- Coautor del evento 3: Daniel Pareja Perez (`dpareja1`).
- OE1 receta: MLP 4×256 He + BatchNorm + Dropout 0.1; AdamW lr 3e-3 wd 1e-2, warmup 1 época + coseno, clip 1.0. Cambio único: sin BatchNorm.
- OE2 receta: ResNet-18 ImageNet fine-tuning; AdamW (backbone 1e-4, fc 1e-3, wd 0.05), warmup + coseno; augment flips + rot90. Cambio único: linear probe.
- OE3: TODO 2 según enunciado (r=16). Cambio único: r=4.

## Resultados clave
(se completa tras cada ejecución)
