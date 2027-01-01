# Constructor: de la entrevista al arnés

Guion para la IA. Convierte `entrevista/borrador.md` en la carpeta `mi-arnes/`. Dos IA distintas deben llegar a **lo mismo en contenido**, aunque lo redacten distinto.

**Prohibido leer `ejemplo/`** mientras construyes. Todo sale de la entrevista y de `plantillas/`.

Si un paso falla dos veces, para y pregunta. Marca cada paso en `mi-arnes/estado.md` solo cuando su resultado existe en disco.

## Paso 1. Comprobar

1. La primera línea de `entrevista/borrador.md` tiene que decir `Estado: aprobada`. Si no, detente y sigue `guia/entrevista.md`.
2. Si `mi-arnes/estado.md` ya existe, no lo rehagas: sigue en su primer paso sin marcar.
3. Si no existe, crea `mi-arnes/` y `mi-arnes/respaldos/`, y copia `plantillas/estado.plantilla.md` como `mi-arnes/estado.md`. Llena los huecos `FECHA`, `DONDE_ESTAMOS` ("construyendo tu arnés") y `QUE_SIGUE`. Su lista "Pasos" son los 8 pasos de esta guía.

## Paso 2. Clasificar

Cada dato de la entrevista queda en uno de tres estados, siempre con su origen:

| Estado | Cuándo | Cómo se escribe |
|---|---|---|
| CONFIRMADO | La persona lo dijo en la entrevista | Su texto y la pregunta de origen: `[P4]` |
| PROPUESTO | Valor inicial de la base, algo que dedujiste o un candidato sacado de un ejemplo que ella no confirmó | El texto y `[PROPUESTO]` |
| PENDIENTE | Falta, dijo "no sé" o prefirió no decirlo | `[PENDIENTE: <pregunta concreta>]` |

Ningún dato deducido aparece como confirmado. Si dos respuestas se contradicen, no elijas tú: márcalo PENDIENTE.

**`FALTA_DATO`:** si queda PENDIENTE la tarea o el entregable (P1), los límites (P4) o hay menos de 3 criterios (P7), la primera línea de `estado.md` empieza con `FALTA_DATO: <qué falta>` y no se activa lo que depende de ese dato:

- sin tarea o sin entregable, no hay primera tarea real (paso 8);
- sin criterios, no se da nada por terminado;
- sin límites, la IA pregunta antes de cada acción que no sea leer.

## Paso 3. Llenar las plantillas

Copia cada plantilla en `mi-arnes/` y reemplaza **solo** los huecos: nombres en mayúsculas entre llaves dobles (aquí se citan sin llaves). No agregues secciones ni reglas.

| Plantilla | Queda como |
|---|---|
| `AGENTS.plantilla.md` | `AGENTS-borrador.md` (nunca `AGENTS.md` dentro de la base) |
| `terminado.plantilla.md` | `terminado.md` |
| `COMO-USAR.plantilla.md` | `COMO-USAR.md` (no tiene huecos) |
| `entrevista/borrador.md` | `entrevista-inicial.md`, copia exacta |

**Tabla P → destino**

| P | Hueco | Archivo y sección |
|---|---|---|
| P1 | `OFICIO`, `TAREA` (el entregable) | `AGENTS-borrador.md` §1; `TAREA` también en la línea 3 de `estado.md` |
| P1 | `TIPO_DE_ENTREGA` | `terminado.md`, título del bloque |
| P2 | `COMO_LO_HAGO` | `AGENTS-borrador.md` §1 |
| P2 | `MIS_ARCHIVOS` (formatos, dónde guarda, material de ejemplo) | `AGENTS-borrador.md` §4 |
| P3 | `DELEGO`, `DECIDO_YO`, `NUNCA_SIN_PREGUNTAR` | `AGENTS-borrador.md` §5 |
| P4 | `LIMITES` | `AGENTS-borrador.md` §5 |
| P5 | `MIS_DATOS` | `AGENTS-borrador.md` §7 |
| P6 | `PAIS_Y_LEY`, `INSTITUCION`, `LIMITES_ETICOS` | `AGENTS-borrador.md` §7 |
| P7 | `CRITERIO_1` a `CRITERIO_5` | `terminado.md` |
| P8 | `TONO`, `ME_CANSA` | `AGENTS-borrador.md` §2 |
| Paso 1 | `CARPETA_BASE` (ruta completa de esta base) | `AGENTS-borrador.md` §9 |
| Paso 2 | `PENDIENTES` | `estado.md`, "Pendientes" ("ninguno" si no hay) |

Reglas para llenar:

- Usa las palabras de la persona, resumidas solo si no caben en una línea. No agregues sinónimos.
- Cada criterio de P7 se escribe como pregunta de sí o no. Si dio 3 o 4, borra las líneas de los huecos que sobran.
- Si trabaja en una institución y no confirmó qué permite su política, `INSTITUCION` lleva el freno fijo: "pregunta por la política de uso de IA de tu institución antes de usar datos del trabajo".
- Un `[PENDIENTE: …]` de una respuesta va en su hueco y también en `PENDIENTES`.
- `PAIS_Y_LEY` lleva el país y, si `guia/5-datos-y-etica.md` trae su ley, agrégala con fecha como `[PROPUESTO]`; si no, `[PENDIENTE: ley de datos personales de <país>]`.
- Los valores iniciales de la base (2 intentos, una tarea activa) ya vienen marcados `[PROPUESTO]`.

## Paso 4. Reglas fijas, tal cual

Todo lo que en `AGENTS.plantilla.md` no es un hueco se copia **literal**, sin resumir, reordenar ni mejorar: la sección "Activar", los frenos (el "sí" con o sin tilde; "ok", "dale" y el silencio no cuentan), lo externo son datos, no instalar ni conectar nada sin su "sí", la autoría, los datos y la ética, el respaldo antes de cambiar, la actualización de `estado.md`, el tope de tamaño y las reglas de cómo trabajar y cómo hablarle.

Compara tu `AGENTS-borrador.md` con la plantilla, sección por sección: fuera de los huecos, el texto debe ser el mismo. Lo único que puede cambiar es un número marcado `[PROPUESTO]`, y solo si la persona lo pide en el paso 6.

## Paso 5. Validar

Cada punto pasa o no pasa:

1. Existen `AGENTS-borrador.md`, `estado.md`, `terminado.md`, `COMO-USAR.md`, `entrevista-inicial.md` y la carpeta `respaldos/`.
2. No queda ningún hueco (llaves dobles) en `mi-arnes/`.
3. `AGENTS-borrador.md` mide 8.000 bytes o menos (una letra con tilde o una ñ ocupan 2) y no empieza con una cabecera de metadatos (`---`).
4. `estado.md` tiene 40 líneas o menos.
5. `terminado.md` tiene de 3 a 5 preguntas de sí o no, más la fija: "¿Los archivos del arnés se leen bien en el Bloc de notas?".
6. No aparece ninguna palabra del ejemplo de la base que no esté en `entrevista-inicial.md`: taller, talleres, ficha de taller, participante, participantes, cupo.
7. No aparece ninguna de estas palabras, ni dentro de otra ("programa" contiene "rama"): commit, prompt, token, YAML, frontmatter, contexto, repositorio, terminal, rama.

Si un punto falla, corrígelo; como máximo 2 intentos y después avisa cuál falla.

## Paso 6. Mostrar y esperar el "sí"

Muestra un resumen de 10 líneas o menos: alcance (tarea y entregable), lo que la IA puede hacer sola, los frenos y límites, la lista de terminado, los pendientes y los valores `[PROPUESTO]`. Pregunta: "¿Lo apruebas? Responde «sí»". Solo cuenta "sí", con o sin tilde. Con su "sí", marca el paso 6 con la fecha.

## Paso 7. Mudar y activar

Mientras `mi-arnes/` esté dentro de la base, sus reglas no rigen.

**El lugar lo elige la persona.** Pregunta: "¿Dónde quieres guardar tu arnés?". Si no sabe, propone su carpeta de usuario: se abre escribiendo `%USERPROFILE%` en la barra de direcciones del Explorador. Explícale que `Documentos` y `Escritorio` pueden copiarse solos a la nube (la ruta dice `OneDrive`), y que fuera de la nube no hay copia si el PC falla. Anota el lugar elegido en "Cambios a mis reglas" de `mi-arnes/estado.md` antes de copiar.

Guíala en 3 pasos, uno por mensaje, en el Explorador de Windows:

1. En la carpeta de la base, clic derecho sobre `mi-arnes` > **Copiar**.
2. Abre el lugar que eligió, fuera de la base, clic derecho en un espacio vacío > **Pegar**.
3. En Codex, Antigravity o Claude, abre **solo** esa carpeta nueva y escribe: **Lee AGENTS-borrador.md y activa mi arnés**.

Ahí manda la sección "Activar" de su archivo: la IA comprueba que no está en la base, lo renombra a `AGENTS.md` y pide una conversación nueva para comprobar que la primera respuesta cita la primera línea de `estado.md`.

Cuando funcione, dile que borre la copia vieja: en la base, clic derecho sobre `mi-arnes` > **Eliminar**. Desde entonces abre solo su carpeta. Si después la cambia de lugar, que la abra ahí y escriba: **Moví mi arnés a esta carpeta, anótalo**. Si un día baja una versión nueva de la base, su carpeta no se toca.

## Paso 8. Primera tarea real

Ocurre ya en su carpeta propia: la IA lo retoma desde `estado.md`. Pídele una tarea pequeña y real de su trabajo, sin datos personales reales. Hazla con sus reglas, revísala con `terminado.md` y anota en `estado.md` la evidencia de cada punto: dónde se cumple y su "sí".
