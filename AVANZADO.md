# Para quien quiera construir sus propias herramientas

Lectura opcional. **No es parte del camino**: tu arnés funciona completo sin nada de esto, y la IA te lo muestra solo si lo pides. Es para quien ya usa su arnés, tiene un flujo de trabajo propio y quiere ir más lejos. Varias cosas piden escribir comandos o programar.

La regla es la misma de siempre: agrega una pieza solo si resuelve un problema que ya tienes, pruébala con un encargo real y consérvala solo si mejora.

## Ciclos ("loops")

**Qué es:** la IA hace algo, comprueba el resultado, corrige y repite, sin que le escribas cada paso.

**Cuándo sirve:** cuando "está bien" se puede comprobar. Por ejemplo, que las sumas cuadren o que no falte ningún campo.

**Cuándo no:** si el resultado depende de tu criterio. Ahí la IA puede darse la razón a sí misma.

Todo ciclo necesita, por escrito y antes de empezar:

1. Un objetivo que se pueda comprobar.
2. Quién comprueba, que no sea solo la opinión de la misma IA.
3. Un máximo de intentos. Tu arnés ya trae uno: 2, y después pregunta.
4. Qué hacer si se repite el mismo error: parar.
5. Un archivo donde quede en qué va. Tu arnés ya lo tiene: `estado.md`.
6. Las acciones que siempre esperan tu "sí".

## Grafos

**Qué es:** un mapa de pasos con flechas. Cada paso hace una sola cosa, y la flecha dice a cuál se va según el resultado. Por ejemplo: redactar → revisar → si falla, volver a redactar; si pasa, esperar tu "sí".

**Cuándo sirve:** cuando hay varios caminos, varios revisores o que retomar a la mitad.

**Cuándo no:** si tu trabajo es una lista de pasos en orden. Una lista con casillas hace lo mismo y se entiende mejor.

Puedes empezar sin programar: dibuja las cajas y las flechas en papel, y pide a la IA que lo escriba en `reglas/<tarea>.md`. Un ciclo puede vivir dentro de una caja del mapa.

Para leer más: [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents), de Anthropic, que aconseja partir por lo más simple, y [LangGraph](https://docs.langchain.com/oss/python/langgraph/overview), una herramienta para programar grafos. Las dos en inglés.

## Metodologías para crear software

Sirven si vas a construir un programa. No hace falta usarlas todas: elige la que responde a tu problema.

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

Para empezar solo y con una IA, suele bastar con SDD y TDD.

## Herramientas para elegir

Son recomendaciones: tú decides cuál, y "ninguna" también es una buena respuesta. Para que la IA te ayude, escribe: **"Quiero elegir una herramienta para: …"**. Elige una a la vez.

No están probadas con esta guía. Revisadas en su página oficial el 2026-12-21; cambian rápido.

| Herramienta | Para qué | Qué cuidar |
|---|---|---|
| [agentmemory](https://github.com/rohitg00/agentmemory) | Que varias IA que programan compartan memoria | Deja un servidor funcionando en tu PC y puede guardar solo lo que haces con la IA. Es local por defecto; si activas un proveedor externo, parte de eso sale de tu PC. No lo uses con casos o datos de otras personas |
| [CLI-Anything](https://github.com/HKUDS/CLI-Anything) | Que la IA maneje programas de escritorio con comandos | Pide Python. Instala piezas hechas por la comunidad: revisa cada una, y no dejes que la IA las busque e instale sola |
| [agent-browser](https://github.com/vercel-labs/agent-browser) | Que la IA use un navegador | Puede conectarse a un Chrome abierto, con tu correo y tus cuentas. Usa uno aparte y sin sesiones |

Antes de sumar una memoria externa, prueba con lo que ya tienes: `estado.md` para lo de ahora y `reglas/` para lo que dura. Son archivos que puedes leer y corregir.

## Obsidian

Los pasos para empezar están en [6. Herramientas opcionales](guia/6-herramientas-opcionales.md). Si ya lo usas, elige según lo que quieras:

| Si quieres | Mira |
|---|---|
| Traer notas de otra app | [obsidian-importer](https://github.com/obsidianmd/obsidian-importer) |
| Guardar páginas públicas | [obsidian-clipper](https://github.com/obsidianmd/obsidian-clipper) |
| Que la IA conozca el formato de Obsidian | [obsidian-skills](https://github.com/obsidianmd/obsidian-skills) |
| Ver un sistema de notas ya armado | [kepano-obsidian](https://github.com/kepano/kepano-obsidian) |
| Que se vea más limpio | [obsidian-minimal](https://github.com/kepano/obsidian-minimal) |
| Dibujar mapas de ideas que otras apps puedan abrir | [jsoncanvas](https://github.com/obsidianmd/jsoncanvas) |
| Resolver dudas de uso | [ayuda oficial](https://help.obsidian.md) |
| Programar tu propio plugin | [obsidian-sample-plugin](https://github.com/obsidianmd/obsidian-sample-plugin) |

La selección viene de [una guía de Nico Espínola](https://nicoespinola.ai/r/8-repositorios-de-obsidian-para-armar-tu-sistema-de-notas-con-ia), que explica cada uno y sus límites (página externa).

Prueba siempre sobre una **copia**. En los archivos de tu arnés sigue usando Markdown simple.

## Cómo adaptarlo a tu flujo

Abre tu arnés, no esta carpeta, y escribe:

> Quiero mejorar este paso de mi trabajo: … Hoy lo hago así: … Lo que falla es: … Propón el cambio más simple, dime cómo sabremos si funcionó y espera mi "sí".

Si basta con una regla o una lista, quédate con eso.
