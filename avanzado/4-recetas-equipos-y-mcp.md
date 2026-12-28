# Crear recetas, equipos y tu propio MCP

Lectura opcional, parte de [AVANZADO.md](../AVANZADO.md). Va de lo más simple a lo más difícil. Sube un escalón solo si el anterior te quedó corto.

| Escalón | Sirve cuando | ¿Hay que programar? |
|---|---|---|
| Regla | Corregiste lo mismo 2 veces | No |
| Receta ("skill") | Pediste el mismo encargo unas 3 veces | No |
| Equipo | Varias recetas de un mismo tema necesitan reglas distintas a las tuyas | No |
| MCP propio | La IA necesita usar un sistema que nadie conectó todavía | Sí |

## Crear una receta

Abre tu arnés y escribe:

> Crea una receta para: … La he pedido estas veces: … Un buen resultado se ve así: … Muéstramela antes de guardarla y espera mi "sí".

Una buena receta:

1. **Dice cuándo usarla**, con las palabras que tú usarías al pedirla.
2. **Hace una sola cosa.** Si tiene dos finales distintos, son dos recetas.
3. **Muestra una salida buena y una mala** en cada paso.
4. **Dice cuándo parar.**
5. **Se prueba en una conversación nueva**, con un encargo real. Si tienes que explicarle algo que no está escrito, agrégalo.

6. **Queda anotada en `AGENTS.md`**: "Para …, lee `.agents/skills/<nombre>/SKILL.md`". Con esa línea la encuentran Codex, Antigravity y Claude.

Esta guía trae el molde: `plantillas/SKILL.plantilla.md`. Si la receta viene de internet, léela completa antes: puede traer órdenes que no pediste.

## Crear un equipo

Un equipo es **una carpeta aparte, con sus propias reglas y recetas, para un tema**. Por ejemplo, uno para informes y otro para comunicaciones. Que sea una IA o varias da lo mismo: lo que cambia es la carpeta que abres.

La IA puede entrevistarte y armarlo contigo: [7. Crear equipos](7-crear-equipos.md). Si prefieres hacerlo a mano, créalo fuera de tu arnés, para que no se mezclen las reglas. Lleva:

| Archivo | Qué dice |
|---|---|
| `AGENTS.md` | Su misión en una frase, sus papeles, sus reglas y **qué no hace** |
| `tarjeta.md` | Qué sabe hacer, qué necesita que le entregues y dónde deja el resultado |
| `estado.md` | En qué va |
| `terminado.md` | Cómo se comprueba su trabajo |

Pasos:

1. Escribe la misión y lo que **no** hará. Si no puedes en dos frases, el tema es muy amplio.
2. Define los papeles. Como mínimo, quien produce y quien revisa.
3. Pídele a la IA los cuatro archivos y apruébalos uno por uno.
4. **Pruébalo con un encargo real y pequeño.** Que diga "estoy listo" no es una prueba.
5. Termina uno antes de empezar otro.

Para encargarle algo, déjale un archivo con el pedido, no un resumen de otra conversación.

## Crear un MCP propio

Exige programar. Antes de empezar, busca si ya existe uno oficial y revísalo con [las reglas para MCP](../guia/7-reglas-para-mcp.md). Si lo construyes, comprueba esto en **cada** herramienta que ofrezca:

1. **Entradas:** rechaza lo que no tenga el formato esperado.
2. **Carpetas:** solo toca las que declaraste, aunque le pidan otra.
3. **Claves:** nunca escritas en el código.
4. **Acciones sin vuelta atrás:** borrar, reemplazar, enviar o pagar piden confirmación, o no existen.

Además:

- Que haga lo mínimo: leer antes que escribir.
- Que no ejecute comandos que le lleguen en un pedido.
- Que deje un registro de lo que hizo.
- Repite la revisión en cada versión nueva.

La guía oficial está en [modelcontextprotocol.io](https://modelcontextprotocol.io) (en inglés).
