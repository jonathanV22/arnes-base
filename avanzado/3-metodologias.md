# Metodologías para crear software

Lectura opcional, parte de [AVANZADO.md](../AVANZADO.md). Las dos primeras secciones sirven también para encargos que no son programas.

## Escribir bien lo que necesitas

Con un pedido vago, la IA decide por ti y no te avisa. Este formato, llamado [EARS](https://alistairmavin.com/ears/), obliga a ser concreto:

| Para | Escribe | Ejemplo |
|---|---|---|
| Algo que siempre se cumple | Debe… | Debe mostrar los precios en pesos |
| Algo que pasa cuando… | CUANDO…, debe… | CUANDO llegue una inscripción, debe anotar la fecha |
| Mientras dura una situación | MIENTRAS…, debe… | MIENTRAS no haya sala confirmada, debe decir "por confirmar" |
| Un problema | SI…, ENTONCES debe… | SI falta el teléfono, ENTONCES debe avisar y no guardar |
| Algo opcional | DONDE exista…, debe… | DONDE exista correo, debe enviar una copia |

Agrega siempre **qué queda fuera**. Y cita tus palabras exactas: si la IA las resume, pueden cambiar de sentido.

## Decir cuándo está listo

Con dos o tres ejemplos por pedido suele bastar:

> **Dado** que hay 10 inscritos y 10 lugares, **cuando** llega otra persona, **entonces** queda en lista de espera.

Si necesitas más de tres, probablemente son dos pedidos: sepáralos.

## Elegir una metodología

No hace falta usarlas todas: elige la que responde a tu problema.

| Si tu problema es | Mira | La idea en una línea |
|---|---|---|
| La IA programa algo distinto de lo que pediste | [SDD](https://github.com/github/spec-kit) | Primero se escribe y aprueba qué debe hacer; después se programa |
| Algo que funcionaba se rompe con cada cambio | [TDD](https://martinfowler.com/bliki/TestDrivenDevelopment.html) | Primero la prueba, después el código que la pasa |
| No queda claro cuándo está listo | [ATDD](https://agilealliance.org/glossary/atdd/) | Quien lo pide y quien lo hace acuerdan antes las pruebas de aceptación |
| Las personas y el programa no hablan igual | [BDD](https://cucumber.io/docs/bdd/) | Ejemplos con "dado, cuando, entonces" |
| El tema es complejo y tiene su propio vocabulario | [DDD](https://www.domainlanguage.com/ddd/) | El programa usa las palabras del oficio y separa sus áreas |
| Importa mucho la rapidez, la seguridad o que no se caiga | [ADD](https://www.sei.cmu.edu/library/attribute-driven-design-method-collection/) | Esas exigencias deciden cómo se arma |
| Equipo grande con muchas funciones por hacer | [FDD](http://www.featuredrivendevelopment.com/) | Lista de funciones pequeñas, entregadas una a una |
| Los pasos previos pesan más que el cambio | [ODD](https://github.com/Gentleman-Programming/gentle-ai) | Lo pequeño se hace directo; lo grande lleva un solo documento de seguimiento |

## Cómo se combinan

Cada una actúa en un momento distinto:

1. **Entender el problema:** DDD, ADD o FDD. Solo en proyectos grandes o complejos.
2. **Acordar qué se hará:** SDD, ATDD o BDD.
3. **Construir:** TDD.

| Tu proyecto | Empieza con |
|---|---|
| Algo pequeño, tú y una IA | SDD y TDD |
| Lo usarán otras personas | Suma los ejemplos de BDD |
| Debe ser muy rápido o muy seguro | Suma ADD |
| Muchas áreas y reglas de negocio | Suma DDD |

## ¿Hace falta un documento?

Una pregunta tomada de ODD: **si la conversación se corta ahora, ¿alguien podría retomar solo con tu pedido y los cambios hechos?** Si la respuesta es sí, hazlo directo. Si es no, escribe antes un documento con el pedido literal, las tareas y el avance.

## Ocho pasos para un programa pequeño

Las frases para pedir cada paso y un ejemplo completo están en [5. Programar con tu arnés](5-programar-con-tu-arnes.md).

Resumen del recorrido SDD de [hello-sdd](https://github.com/mouredev/hello-sdd), de MoureDev (en español):

1. Reglas fijas del proyecto, cortas.
2. Entrevista: la IA pregunta y **no programa**.
3. Revisión de lo escrito: buscar dudas y contradicciones.
4. Plan de cómo se hará, con lo que se descartó y por qué.
5. Lista de tareas pequeñas, cada una comprobable.
6. Construir, una tarea a la vez.
7. Comprobar contra lo que se pidió.
8. ¿Cambió la idea? Primero se corrige lo escrito y después el programa.

Tu "sí" va después del paso 3 y después del 4.
