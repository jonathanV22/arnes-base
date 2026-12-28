# Para quien quiera construir sus propias herramientas

Lectura opcional. **No es parte del camino**: tu arnés funciona completo sin nada de esto, y la IA te lo muestra solo si lo pides. Es para quien ya usa su arnés, tiene un flujo de trabajo propio y quiere ir más lejos. Varias cosas piden escribir comandos o programar.

La regla es la misma de siempre: agrega una pieza solo si resuelve un problema que ya tienes, pruébala con un encargo real y consérvala solo si mejora.

## Ideas para mejorar tu arnés

Nueve lecturas cortas. Empieza por la que responda a tu problema:

| Si quieres | Lee |
|---|---|
| Saber qué pieza falta, o que otra IA revise el trabajo | [1. El arnés por dentro](avanzado/1-el-arnes-por-dentro.md) |
| Que la IA corrija sola hasta cumplir, sin gastar tu cuota | [2. Ciclos y grafos](avanzado/2-ciclos-y-grafos.md) |
| Pedir mejor lo que necesitas, o crear un programa | [3. Metodologías](avanzado/3-metodologias.md) |
| Crear tus recetas, un equipo o tu propio MCP | [4. Recetas, equipos y MCP](avanzado/4-recetas-equipos-y-mcp.md) |
| Programar paso a paso, con frases para copiar y un ejemplo | [5. Programar con tu arnés](avanzado/5-programar-con-tu-arnes.md) |
| Que Claude, Codex y Antigravity trabajen juntas | [6. Varias IA con herdr](avanzado/6-varias-ia-con-herdr.md) |
| Que la IA te arme un equipo según lo que necesitas | [7. Crear equipos](avanzado/7-crear-equipos.md) |
| Partir de un equipo ya pensado: documentos, git, programación, Docker, seguridad | [8. Equipos para adaptar](avanzado/8-equipos-para-adaptar.md) |
| Instalar Git, conectarlo a GitHub y no subir nada privado | [9. Git y GitHub en Windows](avanzado/9-git-y-github-en-windows.md) |

## Herramientas para elegir

Son recomendaciones: tú decides cuál, y "ninguna" también es una buena respuesta. Elige una a la vez.

Para que la IA te ayude, abre **la carpeta de esta guía**, no la de tu arnés, y escribe: **"Quiero elegir una herramienta para: …"**. Tu arnés no trae estas páginas; ahí esa frase no sabría dónde mirar.

No están probadas con esta guía; el autor usa herdr en otros trabajos. Revisadas en su página oficial entre el 2026-12-21 y el 2026-12-26; cambian rápido.

| Herramienta | Para qué | Qué cuidar |
|---|---|---|
| [agentmemory](https://github.com/rohitg00/agentmemory) | Que varias IA que programan compartan memoria | Deja un servidor funcionando en tu PC y puede guardar solo lo que haces con la IA. Es local por defecto; si activas un proveedor externo, parte de eso sale de tu PC. No lo uses con casos o datos de otras personas |
| [engram](https://github.com/Gentleman-Programming/engram) | Lo mismo que agentmemory, con un solo programa y un archivo en tu PC | En Windows el programa no viene firmado. Busca versiones nuevas en internet por su cuenta y, si tienes una clave de GitHub en el PC, la usa para eso. Tampoco lo uses con datos de otras personas |
| [CLI-Anything](https://github.com/HKUDS/CLI-Anything) | Que la IA maneje programas de escritorio con comandos | Pide Python. Instala piezas hechas por la comunidad: revisa cada una, y no dejes que la IA las busque e instale sola |
| [agent-browser](https://github.com/vercel-labs/agent-browser) | Que la IA use un navegador | Puede conectarse a un Chrome abierto, con tu correo y tus cuentas. Usa uno aparte y sin sesiones |
| [herdr](https://herdr.dev) | Tener varias IA abiertas y que una revise a otra | No es un espacio aislado y envía un informe diario de uso que se puede apagar. Los pasos están en [la lectura 6](avanzado/6-varias-ia-con-herdr.md) |

Antes de sumar una memoria externa, prueba con lo que ya tienes: `estado.md` para lo de ahora y `reglas/` para lo que dura. Son archivos que puedes leer y corregir.

## Probar un programa sin arriesgar tu PC

Un espacio aislado es un lugar aparte donde el programa corre sin tocar tus archivos. **Baja el riesgo, no lo elimina**, y que algo funcione ahí no prueba que sea seguro. Nunca pongas dentro tus claves ni datos reales.

| Opción | Para quién | Qué cuidar |
|---|---|---|
| [Espacio aislado de Windows](https://learn.microsoft.com/es-es/windows/security/application-security/application-isolation/windows-sandbox/) | Quien no programa: es un Windows temporal que se borra al cerrarlo | Viene con Windows Pro, Enterprise y Education, no con Home. No le compartas carpetas |
| [OpenSandbox](https://github.com/opensandbox-group/OpenSandbox) | Quien programa y quiere que una IA ejecute código aislado | Pide Docker y Python. Por defecto comparte el núcleo del sistema con lo que aísla; para separar más hay que agregar [gVisor o Kata](https://github.com/opensandbox-group/OpenSandbox/blob/main/docs/guides/secure-container.md) |

Si no tienes ninguna y el programa te da dudas, la mejor opción es no instalarlo.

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
