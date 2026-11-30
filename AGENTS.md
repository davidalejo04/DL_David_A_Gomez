# AGENTS.md — Taller SI7011 Deep Learning (EAFIT)

## Proyecto
Resolver los 3 eventos evaluativos del curso [EAFIT-IA/si7011-DeepLearning](https://github.com/EAFIT-IA/si7011-DeepLearning/tree/main/evaluations).
Cada evento = **Parte A** (cuestionario del `examen_parte_a.pdf`) + **Parte B** (notebook integrador con 4 TODO y 5 preguntas).
Remoto: `https://github.com/davidalejo04/DL_David_A_Gomez` (rama `main`).

## Reglas (resumen de `docs/constitution.md`)
- La spec manda: solo se implementa lo que está en `specs/OE#/spec.md`. Si falta una decisión, parar y preguntar.
- **Notebooks**: respetar el código existente. Solo se editan las celdas para el estudiante: `# TODO n`, los `...` de `params`/`run(...)`, la celda vacía de "cambia una sola cosa" y los markdown `_Mi cambio y mi predicción:_` / `_Respuestas:_`. Nada de celdas nuevas ni ajustes locales: deben correr tal cual en Kaggle/Colab.
- Cuestionarios: simples, máximo 10 líneas por pregunta (1–2 frases por literal).
- Pocas librerías: solo las que el notebook ya usa.
- Ningún push sin aprobación del usuario. Un commit por fase.

## Flujo SDD (`.agents/skills/sdd/SKILL.md`)
Constitución → Spec → Clarificación → Plan → Tareas → Implementación → Validación → Cambio.
Roles: `planner` (spec/plan/tareas), `reviewer` (QA, no modifica), `implementer` (código de notebooks), `docwriter` (cuestionarios y documentos).

## Estructura
```
README.md · AGENTS.md · MEMORY.md · docs/constitution.md
specs/OE1|OE2|OE3/{spec,plan,tasks}.md   # OE# = evento #
evento1/sesion_02_6_integrador_covertype.ipynb + parte_a_respuestas.md
evento2/sesion_03_6_integrador_eurosat.ipynb   + parte_a_respuestas.md
evento3/sesion_06_6_integrador_estilo_llm.ipynb + parte_a_respuestas.md
```

## Ejecución
- Eventos 1 y 2: local (GTX 1650 4 GB) con `.venv` (torch CUDA, torchvision, mlflow, scikit-learn, nbconvert):
  `cd evento#; ../.venv/Scripts/jupyter nbconvert --to notebook --execute --inplace <nb>.ipynb`
- Evento 3: Kaggle GPU T4 + Internet + dataset `juanmartinezv4399/si7011-s06-dolly-quijote` (lo ejecuta el usuario y descarga el .ipynb con salidas).
- Verificar: ninguna salida de tipo `error` en el .ipynb; checks de `predict_raw`/`responder_raw` impresos.

## Git
- Mensajes: `chore: ...`, `docs(OE#): ...`, `feat(OE#): ...`, `fix(OE#): ...`. Terminar con `Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>`.
- Evento 3 (OE3): añadir además `Co-authored-by: Daniel Pareja Perez <177865720+dpareja1@users.noreply.github.com>`.
- `git add` solo de rutas concretas. Nunca versionar: datos, `mlflow.db`, `mlruns/`, `*.pt`, adaptadores (`lora_estilo/`), `.venv/`, credenciales/tokens, `.agents/`, `.opencode/`, `.claude/`.
