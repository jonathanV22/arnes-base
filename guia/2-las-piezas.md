# 2. Las piezas del primer día

Tu arnés empieza con pocas piezas. Cada una resuelve un problema concreto.

| Pieza | Para qué sirve | Qué pasa si falta |
|---|---|---|
| `AGENTS.md` | Tus reglas: quién eres, cómo hablarte, qué puede hacer la IA sola y qué no. Las dos apps lo leen solas, sin configurar nada | Cada conversación parte en blanco y gastas uso gratuito repitiendo lo mismo |
| `estado.md` | Dónde quedamos y qué sigue. La IA lo actualiza después de **cada** paso | Si se corta la conversación o cambias de app, explicas todo otra vez |
| `terminado.md` | De 3 a 5 preguntas de sí o no para revisar un trabajo antes de usarlo | "Listo" pasa a significar "la IA dice que está bien" |
| `COMO-USAR.md` | Frases listas para copiar: "Retoma", "Revisa con mi lista", "Guarda el estado y cierro" | A la tercera semana olvidas cómo se usaba y vuelves a empezar de cero |
| `entrevista-inicial.md` | Tus respuestas de la entrevista, tal como las diste | No se puede corregir el arnés desde el origen |
| `respaldos/` | Copias con fecha antes de cambiar o borrar algo importante | Un error borra un archivo y no hay cómo volver atrás |

## Una imagen para cada pieza

- `AGENTS.md` es **la hoja de instrucciones pegada en la puerta**: toda IA que entra la lee antes de tocar nada.
- `estado.md` es **el marcapáginas**: si se corta, la siguiente conversación sigue donde quedaste. Sus 3 primeras líneas dicen dónde estamos y qué sigue.
- `terminado.md` es **la lista que revisa el piloto antes de despegar**. La IA dice dónde se cumple cada punto; tú confirmas.
- `respaldos/` es **la caja de seguridad**: antes de tocar algo importante, se guarda una copia con la fecha en el nombre.
- `COMO-USAR.md` es **la tarjeta de frases rápidas**.

## Lo que va dentro de `AGENTS.md`

Además de quién eres y cómo hablarte, tus reglas traen dos partes que no se negocian:

**Frenos.** Cuándo la IA tiene que soltar el lápiz y preguntarte:

- antes de enviar, borrar o comprometer algo hacia afuera, espera tu "sí" (con o sin tilde); un "ok", un "dale" o tu silencio no cuentan;
- si corrige lo mismo dos veces sin lograrlo, para y te pregunta;
- si dos instrucciones se contradicen, para y te avisa;
- si falta un dato, lo marca **PENDIENTE** en vez de inventarlo.

**Datos y ética.** Qué no se le pasa a la IA y quién responde por el resultado. Lo explica [5. Datos y ética](5-datos-y-etica.md).

## Tamaños que importan

Las apps leen tus reglas hasta cierto tamaño; lo que sobra puede quedar fuera sin aviso. Por eso:

- `AGENTS.md` tiene como máximo **8.000 bytes** (más o menos 8.000 letras; una letra con tilde cuenta como dos);
- `estado.md` tiene como máximo **40 líneas**.

La IA los mide cada vez que los cambia.

## Un detalle de nombres

Mientras tu arnés se construye dentro de esta carpeta, su archivo de reglas se llama `AGENTS-borrador.md`. Así sus reglas no se mezclan con las de esta guía. Cuando lo mudes a una carpeta propia y escribas "Lee AGENTS-borrador.md y activa mi arnés", **la IA** le cambia el nombre a `AGENTS.md`. No lo renombres tú: Windows suele esconder la parte final del nombre y es fácil terminar con un archivo mal llamado.

Todo se lee en el Bloc de notas: si un archivo no se lee bien ahí, es un error y la IA lo corrige.

Siguiente: [3. Cómo crece](3-como-crece.md).
