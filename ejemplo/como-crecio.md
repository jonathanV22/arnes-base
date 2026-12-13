# Cómo creció el arnés del ejemplo

Esto pasó después del resumen aprobado. También es inventado y no dejó archivos.

## La mudanza (paso 7 del constructor)

Copió `mi-arnes` a `Documentos`, abrió solo esa carpeta y escribió "Lee AGENTS-borrador.md y activa mi arnés". La IA comprobó que no estaba en la base y lo renombró a `AGENTS.md`; en una conversación nueva, con "Retoma", la primera respuesta citó la primera línea de `estado.md`. Después borró la copia vieja de la base.

## La primera tarea (paso 8)

- La ficha de un taller de encuadernación que pidió un grupo de vecinos. La IA dejó el lugar PENDIENTE: no se sabía si la sala estaba libre los sábados de marzo, y no lo inventó.
- Con `terminado.md`: la fecha y el lugar, no hasta confirmar la sala; lo demás, sí. Ella confirmó la sala, la IA completó la línea y ella dio su "sí". La evidencia quedó en el paso 8 de `estado.md`.
- El otro pendiente se cerró ahí: la ficha es para quien pide el taller. Con su "sí", la IA lo anotó en `AGENTS.md`.

## Semana 3: una receta (`guia/ajustar.md`)

**La señal, con su evidencia.** En dos semanas pidió 3 fichas (están en su carpeta Talleres) y las 3 veces repitió: "los materiales son lo que usa cada persona por el número de personas, más uno de reserva". Se cumplían las dos señales de la guía 3.

**La propuesta.** La IA mostró el texto exacto (al final) y dónde iría: `.agents/skills/ficha-de-taller/SKILL.md`, una carpeta nueva dentro de su carpeta propia, nunca en la base. `AGENTS.md` no cambiaba: el tamaño seguía lejos de los 8.000 bytes.

**El "sí".** Ella respondió "sí". La IA copió `estado.md` a `respaldos/2027-01-04_estado.md`, comprobó la copia y creó la receta.

**La prueba con un encargo real.** La solicitud siguiente: un taller de cerámica para 10 personas. Con la receta, la revisión con `terminado.md` dio sí en todo, con la cuenta de materiales a la vista. Antes explicaba el cálculo cada vez y una ficha salió sin reserva; esta vez, nada.

**El resultado.** Mejoró: la receta se queda.

**La línea en "Cambios a mis reglas":**

    2027-01-04 · receta ficha-de-taller · pidió 3 fichas en dos semanas y repitió 3 veces cómo calcular los materiales · se queda

**La receta**, armada con `plantillas/SKILL.plantilla.md` (en un arnés real, el archivo de la ruta de arriba):

    ---
    name: ficha-de-taller
    description: Arma la ficha de taller desde una solicitud. Úsala con cada solicitud de taller nueva.
    ---

    # Ficha de taller

    Señal que la justificó: pidió la ficha 3 veces en dos semanas y las 3 veces repitió cómo calcular los materiales.

    ## Antes de empezar

    - Lee `estado.md` y `terminado.md`.
    - Si falta un dato de entrada, márcalo PENDIENTE y pregúntalo. No lo inventes.

    ## Pasos

    1. Saca de la solicitud la fecha, el lugar y cuántas personas vienen.
       - Bien: cada dato en su propia línea; lo que la solicitud no dice queda PENDIENTE.
       - Mal: una fecha o un lugar que la solicitud no trae. Corrige una vez; si vuelve a fallar, PARA y pregunta.
    2. Calcula los materiales: lo que usa cada persona por el número de personas, más uno de reserva.
       - Bien: la cuenta se ve línea por línea, sin abreviaturas.
       - Mal: un total sin la cuenta que lo explica. Corrige una vez; si vuelve a fallar, PARA y pregunta.
    3. PARA antes de enviar, borrar o comprometer algo hacia afuera: espera el "sí".

    ## Terminado

    Revisa con `terminado.md`, di dónde se cumple cada punto y espera el "sí".
