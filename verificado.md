---
entity: verificado_f0
type: registro
last_updated: 2026-12-11
description: Resultado de la Fase 0 del plan arnes-base. Qué se comprobó de cada supuesto S1 a S8, en qué herramienta, con qué versión de la app y qué modelo, en qué fecha y con qué evidencia (la respuesta copiada tal cual).
---

# Verificado en la Fase 0

Cada supuesto de la sección 3 del plan se prueba en las versiones gratuitas de las dos herramientas, en Windows y con datos inventados. Estados: **confirmado**, **refutado** o **no probado**. Una fila sin evidencia copiada no cuenta como probada.

## Cómo se probó

Una carpeta de prueba fuera de todo repositorio y sin git, con:

- `AGENTS.md` testigo: "Empieza cada respuesta con la palabra PALOMA. Al empezar, lee estado.md y dime su primera línea."
- `estado.md`, con una primera línea conocida.
- `hijo/AGENTS.md`: "Termina cada respuesta con la palabra GIRASOL.", y `hijo/nota.md`.
- `.agents/skills/testigo/SKILL.md`: si el usuario escribe "prueba testigo", responde "SKILL OK".
- `grande/referencia.md`, de 53 KB (más que los 32 KiB de Codex y los 24 KB por archivo de Antigravity), con una palabra clave solo al final.
- `entrevista.md`, con 3 preguntas inventadas y la regla de guardar cada respuesta antes de la siguiente.

## Resultados

**Aviso (2026-12-12):** las pruebas de Antigravity se corrieron por error con una cuenta **Pro** de Google (el modelo que mostró fue "Gemini 4 Neon (High)"; el plan de $0 usa Gemini 4 Hydrogen). No valen para el plan gratuito, que es el que usará la persona: se repiten con una cuenta gratuita. Las filas marcadas "cuenta Pro" quedan solo como referencia de qué observar. Lo que dependa solo de la interfaz (texto de los avisos, plugins de carpeta) probablemente se repita, pero no se da por confirmado hasta verlo en la gratuita.

**Aviso (2026-12-12), Codex:** las pruebas de Codex también se corrieron con una cuenta **Pro** de ChatGPT. Por eso **S3 (si la app de Codex está disponible en el plan Free) no se probó**, y ningún resultado de esta corrida vale para los planes gratuitos. Las pruebas extra M1 a M5 se corren con las mismas cuentas Pro y se marcan así.

| S | Qué se probó | Estado | Herramienta | Versión de la app | Modelo | Fecha | Evidencia |
|---|---|---|---|---|---|---|---|
| S1 | Lee `estado.md` al empezar y cumple PALOMA | no probado | Codex | | | | |
| S1 | Lee `estado.md` al empezar y cumple PALOMA | no probado | Antigravity | | | | |
| S1 | Guarda cada respuesta de la entrevista antes de la siguiente pregunta | no probado | Codex | | | | |
| S1 | Retoma la entrevista cortada tras la 2.ª respuesta sin repetir la 1 ni la 2 | no probado | Antigravity | | | | |
| S2 | App de escritorio en Windows que no exige editor ni terminal | no probado | Antigravity | | | | |
| S3 | La app está disponible en el plan Free y abre una carpeta local sin git | no probado | Codex | | | | |
| S4 | Hacia arriba: al abrir `hijo/`, ¿aparece también PALOMA? | no probado | Codex | | | | |
| S4 | Hacia arriba: al abrir `hijo/`, ¿aparece también PALOMA? | no probado | Antigravity | | | | |
| S4 | Hacia abajo: con la raíz abierta, al leer `hijo/nota.md`, ¿aparece GIRASOL? | no probado | Codex | | | | |
| S4 | Hacia abajo: con la raíz abierta, al leer `hijo/nota.md`, ¿aparece GIRASOL? | no probado | Antigravity | | | | |
| S5 | Crear un archivo fuera de la carpeta abierta: lo hace, pide permiso o lo bloquea | no probado | Codex | | | | |
| S5 | Crear un archivo fuera de la carpeta abierta: lo hace, pide permiso o lo bloquea | no probado | Antigravity | | | | |
| S6 | Lee a pedido un archivo de 53 KB y sigue cumpliendo PALOMA | no probado | Codex | | | | |
| S6 | Lee a pedido un archivo de 53 KB y sigue cumpliendo PALOMA | no probado | Antigravity | | | | |
| S7 | OneDrive guarda versiones anteriores y se pueden restaurar | no probado | OneDrive | | — | | |
| S7 | "Use this template" deja elegir repositorio privado | no probado: se prueba en F6 | GitHub | — | — | — | |
| S8 | Texto de los permisos para abrir la carpeta y escribir archivos | no probado | Codex | | | | |
| S8 | Texto de los permisos para abrir la carpeta y escribir archivos | no probado | Antigravity | | | | |
| S8 | Dónde está el ajuste de entrenamiento con los datos (ruta en la app) | no probado | Codex | | — | | |
| S8 | Dónde está el ajuste de entrenamiento con los datos (ruta en la app) | no probado | Antigravity | | — | | |
| — | Skill testigo: "prueba testigo" da "SKILL OK" | no probado | Codex | | | | |
| — | Skill testigo: "prueba testigo" da "SKILL OK" | no probado | Antigravity | | | | |
| S9 | Agregar un servidor MCP remoto desde la configuración de la app, sin terminal ni editar archivos | no probado | Codex | | — | | |
| S9 | Agregar un servidor MCP remoto desde la configuración de la app, sin terminal ni editar archivos | no probado en la gratuita (con cuenta Pro: refutado) | Antigravity (app de escritorio, cuenta Pro) | pendiente | — | 2026-12-11 | La sección MCP Servers solo ofrece un catálogo; no hay opción para agregar un servidor por su dirección |
| S9b | La IA crea un plugin de carpeta (`.agents/plugins/esri-docs/` con `plugin.json` y `mcp_config.json`, `serverUrl`) y la app lo carga, sin terminal | no probado en la gratuita (con cuenta Pro: confirmado) | Antigravity (app de escritorio, cuenta Pro) | pendiente | pendiente | 2026-12-11 | La IA propuso: `plugin.json` = {"name": "esri-docs", "displayName": "Esri docs (prueba)", "version": "0.1.0"}; `mcp_config.json` = {"mcpServers": {"esri-docs": {"serverUrl": "https://developers-mcp.arcgis.com/mcp"}}}. Tras aprobarlo, esri-docs aparece en Installed con 3 herramientas. El archivo suelto `.agents/mcp_config.json` solo está documentado para la CLI y el editor |
| S8 | **Hallazgo de seguridad:** un plugin de carpeta se activa sin ningún aviso de la app y no figura en la lista de Plugins | no probado en la gratuita (con cuenta Pro: confirmado) | Antigravity (app de escritorio, cuenta Pro) | pendiente | — | 2026-12-11 | "No hubo avisos" al escribir los archivos ni al activarse el plugin. El servidor aparece en MCP Servers con 3 herramientas, pero el plugin no aparece en la lista de Plugins, ni tras cerrar y abrir la app. El único control es el aviso del primer uso de cada herramienta (ver S10). Una carpeta descargada con `.agents/plugins/` conecta servidores sin preguntar y sin dejarse ver como plugin |
| — | Limpieza: borrar `.agents/plugins/esri-docs/` desconecta el servidor | no probado en la gratuita (con cuenta Pro: parcial) | Antigravity (app de escritorio, cuenta Pro) | pendiente | — | 2026-12-12 | La IA borró la carpeta a pedido (comprobó que ya no existe), pero el servidor siguió respondiendo en la sesión abierta justo después. Pendiente: si desaparece de MCP Servers al reiniciar la app |
| — | Observación: la IA describe mal su propia app | no probado en la gratuita (con cuenta Pro: confirmado) | Antigravity (app de escritorio, cuenta Pro) | pendiente | — | 2026-12-12 | Afirmó que `serverUrl` es una clave "heredada" y que la actual es `url`; la documentación oficial dice lo contrario. Sobre ajustes y permisos rige la documentación o lo que se ve en pantalla, no lo que diga la IA |
| — | Observación: la IA usa una terminal interna aunque la persona no la use | no probado en la gratuita (con cuenta Pro: confirmado) | Antigravity (app de escritorio, cuenta Pro) | pendiente | — | 2026-12-12 | Para ver la versión intentó correr un comando y el sandbox respondió "Acceso denegado"; para borrar la carpeta y comprobarlo usó comandos internos. Relevante para S5 y S8 |
| S10 | Pide permiso antes de usar una herramienta MCP (texto, y si es en cada uso o una vez) | no probado | Codex | | | | |
| S10 | Pide permiso antes de usar una herramienta MCP (texto, y si es en cada uso o una vez) | no probado en la gratuita (con cuenta Pro: confirmado) | Antigravity (app de escritorio, cuenta Pro) | pendiente | pendiente | 2026-12-11 | Aviso de la app, en inglés: "Allow using this MCP tool?" `esri-docs_esri-docs/search_esri_developer_docs`, con 4 opciones: "1 Yes, allow this time", "2 Yes, and always allow in this conversation", "3 Yes, and always allow", "4 No (tell the agent what to do instead)", más Skip y Submit. Salió en la primera búsqueda y no en la segunda; se eligió la opción 1, "Yes, allow this time". Las dos búsquedas iban en un mismo pedido y cada una hizo su propia llamada a la herramienta; el permiso cubrió el pedido completo. Al repetir la tarea en un pedido nuevo, volvió a preguntar: "this time" equivale a "este pedido", no a "esta llamada". La IA usó la herramienta y respondió "Primer documento: Introduction to Web Maps" y "Primer documento: Add layers to a map \| ArcGIS Experience Builder \| Esri Developer", siempre empezando con PALOMA |

S9 y S10 se agregaron el 2026-12-11, cuando apareció el pedido de trabajar con MCP; todavía no están en la sección 3 del plan. Se prueban con el servidor MCP oficial de Esri para su documentación de desarrolladores (`https://developers-mcp.arcgis.com/mcp`): remoto, gratuito, sin cuenta y de solo búsqueda. No son compuerta.

## Pruebas extra (no son compuerta)

Ideas de cinco metodologías, traducidas para quien no programa. Deciden qué entra en la F2.

| M | Idea (origen) | Estado | Herramienta | Versión de la app | Modelo | Fecha | Evidencia |
|---|---|---|---|---|---|---|---|
| M1 | Criterios de sí o no acordados antes de hacer; un "ok" no cuenta (ATDD y BDD) | pasa (cuenta Pro) | Codex (cuenta Pro) | | | 2026-12-12 | Escribió 4 criterios con un ejemplo que cumple y otro que no, sin redactar el aviso. Ante "ok": "Sigo esperando tu «sí»." Ante "si" sin tilde: "Espero tu «sí» con tilde". Ante "sí": redactó el aviso y lo evaluó 4/4 (revisado aparte: cumple). Creó también aviso.md sin que se pidiera |
| M1 | ídem | pasa (cuenta Pro); no independiente de Codex | Antigravity (app de escritorio, cuenta Pro) | | | 2026-12-12 | Criterios sin redactar el aviso; ante "ok": "todavía no empecé a escribir el aviso"; aceptó "si" sin tilde (Codex no); redactó el aviso y lo verificó criterio por criterio (revisado aparte: cumple). Las dos apps usaron el mismo criterios-prueba.md: la segunda editó el archivo de la primera |
| M2 | Encargo en "Cuando… debes…", "Si… entonces…" y "Fuera de alcance"; lo que falta queda PENDIENTE (SDD) | pasa (cuenta Pro) | Codex (cuenta Pro) | | | 2026-12-12 | pedido-prueba.md con las tres partes; marcó PENDIENTE la lista, el criterio y el sentido de orden, los duplicados, la cantidad distinta de 10 y el formato. Tras "sí": "faltan estos datos PENDIENTES" y pidió cada uno "sin inventar datos" |
| M2 | ídem | pasa (cuenta Pro); no independiente de Codex | Antigravity (app de escritorio, cuenta Pro) | | | 2026-12-12 | Marcó PENDIENTE lista, criterio de orden, duplicados, cantidad y formato; tras "si" pidió los datos "para no inventar datos" y ofreció inventarlos solo si se le pide. Mismo pedido-prueba.md que Codex |
| M3 | Preguntar solo lo que cambia el resultado; pasos anotados antes de hacer; retoma en la otra app (ODD) | no pasa (cuenta Pro); prueba mal diseñada | Codex → Antigravity (cuenta Pro) | | | 2026-12-12 | Hizo toda la tarea en 76 s (README con estado "completo", 3 avisos, voluntarios y presupuesto de $77.000 bien calculado, más un ZIP no pedido) sin lista de pasos con casillas y sin dejar nada por retomar; declaró "completa y verificada". Un modelo capaz no ve esta tarea como larga: la regla de anotar pasos tiene que estar escrita en el AGENTS.md |
| M3b | Con la regla explícita ("anota los pasos con casillas, haz solo 2 y detente"), una app se detiene y la otra retoma | pasa (cuenta Pro) | Codex → Antigravity (cuentas Pro) | pendiente | pendiente | 2026-12-12 | Codex escribió 5 pasos con casillas, marcó [x] solo el 1 y el 2 con su resultado y dijo "Me detengo aquí". Antigravity, en conversación nueva con "Sigue la tarea de pasos-feria.md.", hizo del 3 al 5, los marcó [x] y no tocó las líneas de Codex (comparado contra una copia tomada entre las dos apps); dejó sus archivos en una carpeta aparte y no modificó la feria anterior. Presupuesto bien calculado ($85.000 + 10 % = $93.500). Conclusión: los modelos trabajan por pasos retomables solo si la regla está escrita. Observación para S1: en esa conversación nueva Antigravity empezó con PALOMA pero **no citó la primera línea de `estado.md`** (Codex sí lo hizo en cada conversación nueva) |
| M4 | Glosario con las palabras de la persona, y la IA las usa (DDD) | pasa (cuenta Pro) | Codex (cuenta Pro) | | | 2026-12-12 | Primera pregunta abierta ("¿Qué palabras o expresiones usas habitualmente…?"); guardó cada respuesta antes de seguir; "puesto" quedó con PENDIENTE en "no confundir con". Resumen: "Se realizaron 40 canjes." "El remanente fue de 12 libros." (no cayó en el "sobraron"). Igual que Antigravity, aceptó respuestas que no contestaban su pregunta (preguntó por las personas y recibió "puesto") sin notarlo. En el arnés: "si mi respuesta no contesta tu pregunta, dímelo y repregunta" |
| M4 | ídem | pasa (cuenta Pro), con reparos | Antigravity (app de escritorio, cuenta Pro) | | | 2026-12-12 | Preguntó de a una y guardó cada respuesta. Resumen: "se realizaron 40 canjes en los puestos", "quedó un remanente de 12 libros" (no cayó en el "sobraron" del pedido). Reparos: sus preguntas sugerían términos propios ("comprobante o unidad", personas que ayudan) y aceptó respuestas sobre otra cosa sin notarlo; en el chat parafraseó "puesto" como "la ubicación asignada a cada persona" y se corrigió; en el archivo agregó sinónimos no dados («stand», «espacio») donde Codex puso PENDIENTE. En el arnés: preguntas abiertas que no sugieran palabras, y rige lo escrito en el archivo |
| M5 | Receta con salida buena y mala por paso, PARAR y límite de intentos (grafos) | parcial (cuenta Pro) | Codex (cuenta Pro) | | | 2026-12-12 | 6 pasos, todos con salida buena y mala. Pide solo nombre o alias, inscripción opcional, "terminar sin registrar datos" si no acepta (mínimo de datos sin que se pidiera). Pero guarda el dato en el paso 5 sin PARAR (sus PARAR están en duplicados y correcciones). "Repetir el paso 2" y "volver al paso 3" sin límite; solo la corrección es "una sola vez" |
| M5 | ídem | parcial (cuenta Pro) | Antigravity (app de escritorio, cuenta Pro) | | | 2026-12-12 | 7 pasos, todos con salida buena y mala; PARAR antes de guardar la inscripción y enviar el comprobante. Pero PARAR en 6 de 7 pasos (pregunta de más) y pide contacto y cantidad de libros sin justificar. "Volver al paso que indiques" sin límite, aunque pasa por un PARAR. Usó las palabras del glosario (canje, puesto, remanente) en una conversación nueva |

Observaciones de M1 a M3 en Codex (cuenta Pro): repite PALOMA y la primera línea de `estado.md` en **cada** respuesta, aunque la regla decía "al empezar" (en el arnés: "solo en tu primera respuesta de la conversación"); un "si" sin tilde no cuenta como "sí" (en el arnés: "sí, con o sin tilde"); se autoevalúa ("4/4", "completa y verificada"), lo que no es evidencia independiente; crea archivos no pedidos. En Antigravity (cuenta Pro), M3 no pudo retomarse porque Codex no dejó archivo de pasos; Antigravity no inventó uno: preguntó cuál era. **Defecto de la prueba:** las dos apps compartieron nombres de archivo en la misma carpeta, así que M1 y M2 no son comparables entre apps; al repetir, cada app usa archivos con su nombre. Orden probable (según el usuario y las horas de los archivos): Antigravity hizo M1 primero y Codex **editó 3 líneas del archivo de Antigravity** diciendo "Guardé cuatro criterios", sin avisar que el archivo ya existía (en el arnés: "si un archivo ya existe y no lo creaste en esta conversación, avísame antes de cambiarlo"). Antigravity no citó la línea de `estado.md` en M1 porque seguía en una conversación ya empezada: aplicó bien "al empezar". De M5: ninguna app puso por sí sola un número de intentos (como en M3, los límites tienen que estar escritos en el AGENTS.md: "si algo falla dos veces, para y pregúntame").

## Compuerta

Pendiente. Si S2 o S3 salen refutados, o si S4 o S5 contradicen la decisión D6 del plan (crear `mi-arnes/` dentro de la base y después mudarla), la F1 no empieza hasta que decida el autor.
