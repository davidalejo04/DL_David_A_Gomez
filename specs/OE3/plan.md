# Plan OE3

## Archivos y responsabilidades
- `evento3/sesion_06_6_integrador_estilo_llm.ipynb`: copia del original; solo se editan las celdas de estudiante (RF-9).
- `evento3/parte_a_respuestas.md`: respuestas de la Parte A (RF-8).

## Decisiones por TODO
- TODO 1: {'prompt': mensajes(fila['instruction'], sistema), 'completion': [{'role': 'assistant', 'content': fila['response_estilo']}]}.
- TODO 2: parámetros literales del enunciado; fp16 = (dev == "cuda"), lr_scheduler_type="cosine".
- TODO 3: dentro de disable_adapter(): nll(conjunto(filas)) y nll(conjunto(filas, ESTILO)); fuera: nll(conjunto(filas)).
- Sección 7: modelo recargado, LoRA r=4, run_name 2-lora-r4; comparar con trainer reasignado temporalmente y restaurado.
- TODO 4: validar → _CACHE[carpeta] = PeftModel.from_pretrained(base del contrato, carpeta).eval() → responder(m, q, max_nuevos=contrato).

## Ejecución
- Kaggle GPU T4 (lo ejecuta el usuario); `jupyter nbconvert --to notebook --execute --inplace`.
- Las respuestas se escriben en el markdown después de ejecutar (no hace falta volver a ejecutar).

## Decisión justificada
- Se ejecuta el notebook original sin adaptarlo al entorno. Alternativa descartada: parches locales, porque romperían la compatibilidad con Kaggle/Colab.
