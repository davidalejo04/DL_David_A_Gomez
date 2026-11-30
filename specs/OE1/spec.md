# Spec OE1 — Evento evaluativo 1: Covertype + MLflow (S02): receta de entrenamiento de un MLP

Estado: aprobada

## Contexto y objetivo
Resolver el evento 1 del curso SI7011: la Parte A (cuestionario del `examen_parte_a.pdf`) y la Parte B (notebook integrador `sesion_02_6_integrador_covertype.ipynb`), y entregarlo en la carpeta `evento1/` del repositorio.

## Usuarios
- Estudiante (autor de la entrega) y profesor (evaluador).

## Historias de usuario
- HU-1. Como estudiante, quiero completar los 4 TODO para que el notebook corra completo y pase sus verificaciones.
- HU-2. Como estudiante, quiero responder las preguntas con números de mis corridas para justificar mis conclusiones.
- HU-3. Como estudiante, quiero responder la Parte A de forma breve para tener el cuestionario resuelto.

## Definiciones
- Celda de estudiante: celda con `# TODO n`, los `...` de `params`/`run`, la celda vacía de "cambia una sola cosa" y los markdown de predicción y respuestas.

## Requisitos funcionales
- RF-1: EL SISTEMA resuelve el TODO 1: partición estratificada 60/20/20 (random_state=0), submuestra de TRAIN_SIZE y StandardScaler ajustado solo con entrenamiento sobre las 10 numéricas.
- RF-2: EL SISTEMA resuelve el TODO 2: my_model con inicialización He y BatchNorm1d tras cada Linear oculta (Dropout opcional).
- RF-3: EL SISTEMA resuelve el TODO 3: my_opt con AdamW (weight decay > 0) y LambdaLR con warmup lineal de 1 época y coseno; params y clip registrados.
- RF-4: EL SISTEMA resuelve el TODO 4: predict_raw sobre filas crudas usando solo el checkpoint (contrato, escalado, eval, softmax, clase 1–7 y confianza).
- RF-5: EL SISTEMA ejecuta una corrida adicional que cambia una sola cosa: quitar BatchNorm (nobn_model), con la predicción escrita antes de ejecutarla.
- RF-6: CUANDO se ejecute el notebook de principio a fin, EL SISTEMA pasa todas las verificaciones existentes sin errores.
- RF-7: EL SISTEMA responde las 5 preguntas de la sección 11 citando números de las corridas.
- RF-8: EL SISTEMA responde todas las preguntas de la Parte A en `parte_a_respuestas.md`, con un máximo de 10 líneas por pregunta.
- RF-9: SI una celda no es de estudiante, ENTONCES EL SISTEMA no la modifica.
- RF-10: EL SISTEMA entrega el notebook ejecutado y con las salidas visibles en `evento1/sesion_02_6_integrador_covertype.ipynb`.

## Requisitos no funcionales
- El notebook sigue corriendo tal cual en Kaggle o Colab. Entorno de ejecución: local (GPU GTX 1650).
- No se instalan librerías distintas de las que el notebook ya usa.

## Casos límite
- Si la ejecución falla por el entorno, se arregla el entorno, no el notebook.
- Si una respuesta necesita más de 10 líneas, se consulta al usuario.

## Fuera de alcance
- Las secciones "Si quieres ir más allá" (Optuna, ViT, LLM como juez, etc.).
- Subir datos, checkpoints, `mlflow.db` o adaptadores.

## Criterios de finalización
- El notebook no tiene salidas de error, los checks de despliegue están impresos y las respuestas están escritas.
- `parte_a_respuestas.md` está completo y hay commit + push en `main`.

## Dudas abiertas
### Bloqueantes
- (ninguna)
### No bloqueantes
- (ninguna)
### Respondidas
- Entorno: local (GPU GTX 1650). Cuestionario = Parte A (PDF). No se toca la visibilidad del repo.
