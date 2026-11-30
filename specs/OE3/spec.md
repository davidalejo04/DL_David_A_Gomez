# Spec OE3 — Evento evaluativo 3: LLM con estilo de Don Quijote (S06): prompt frente a LoRA con TRL, peft y MLflow

Estado: aprobada

## Contexto y objetivo
Resolver el evento 3 del curso SI7011: la Parte A (cuestionario del `examen_parte_a.pdf`) y la Parte B (notebook integrador `sesion_06_6_integrador_estilo_llm.ipynb`), y entregarlo en la carpeta `evento3/` del repositorio.

## Usuarios
- Estudiante (autor de la entrega) y profesor (evaluador).

## Historias de usuario
- HU-1. Como estudiante, quiero completar los 4 TODO para que el notebook corra completo y pase sus verificaciones.
- HU-2. Como estudiante, quiero responder las preguntas con números de mis corridas para justificar mis conclusiones.
- HU-3. Como estudiante, quiero responder la Parte A de forma breve para tener el cuestionario resuelto.

## Definiciones
- Celda de estudiante: celda con `# TODO n`, los `...` de `params`/`run`, la celda vacía de "cambia una sola cosa" y los markdown de predicción y respuestas.

## Requisitos funcionales
- RF-1: EL SISTEMA resuelve el TODO 1: a_conversacion en formato prompt/completion de TRL con la respuesta CON estilo.
- RF-2: EL SISTEMA resuelve el TODO 2: LoraConfig (r=16, alpha 32, q/k/v/o_proj) y SFTConfig exactamente como en el enunciado.
- RF-3: EL SISTEMA resuelve el TODO 3: comparar devuelve la J de test en base, base + estilo en el prompt y LoRA.
- RF-4: EL SISTEMA resuelve el TODO 4: responder_raw con contrato (str no vacío, ≤ max_tokens_pregunta), base + adaptador en _CACHE, plantilla sin sistema.
- RF-5: EL SISTEMA ejecuta una corrida adicional que cambia una sola cosa: LoRA con r = 4, con la predicción escrita antes de ejecutarla.
- RF-6: CUANDO se ejecute el notebook de principio a fin, EL SISTEMA pasa todas las verificaciones existentes sin errores.
- RF-7: EL SISTEMA responde las 5 preguntas de la sección 9 citando números de las corridas.
- RF-8: EL SISTEMA responde todas las preguntas de la Parte A en `parte_a_respuestas.md`, con un máximo de 10 líneas por pregunta.
- RF-9: SI una celda no es de estudiante, ENTONCES EL SISTEMA no la modifica.
- RF-10: EL SISTEMA entrega el notebook ejecutado y con las salidas visibles en `evento3/sesion_06_6_integrador_estilo_llm.ipynb`.
- RF-11: CUANDO se versione el evento 3, EL SISTEMA incluye como coautor a Daniel Pareja Perez (`dpareja1`).

## Requisitos no funcionales
- El notebook sigue corriendo tal cual en Kaggle o Colab. Entorno de ejecución: Kaggle GPU T4 (lo ejecuta el usuario).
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
- Entorno: Kaggle GPU T4 (lo ejecuta el usuario). Cuestionario = Parte A (PDF). No se toca la visibilidad del repo.
