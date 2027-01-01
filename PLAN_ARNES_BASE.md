---
entity: plan_arnes_base
type: plan
last_updated: 2026-12-21
description: Plan del repositorio público arnes-base, que explica de forma agnóstica qué es un arnés de IA y guía a cualquier IA para entrevistar a una persona que no programa y construir su propio arnés, con las versiones gratuitas de Codex y Antigravity en Windows. Sale de dos consejos de tres IA (plan y recursos recomendados) y de las decisiones del autor. Estado vivo (2026-12-21): F0 a F3 hechas, F4 con hallazgos, F5 cerrada (2026-12-21), F6 hecha (2026-12-21), F7 en curso (2026-12-21).
---

# Plan — Repositorio `arnes-base`

> [!identity] Qué es
> Un repositorio público y plantilla, para que **cualquiera** lo revise, aprenda y construya su propio arnés: **enseña el concepto** de arnés y **guía a una IA** para que entreviste a una persona que no programa y le construya **su propio** arnés, a la medida de su forma de trabajar. No es el arnés de nadie: es el kit para hacer uno. Este plan vive en la raíz del repositorio desde el 2026-12-11. ^que-es

> [!director] De dónde sale
> De un consejo de tres IA (Claude, ChatGPT y Gemini) con ronda ciega, del 2026-12-11. Cada IA propuso un plan completo desde un lente distinto: piezas mínimas, entrevista y conversión, y uso real con versiones gratuitas. La síntesis registró 16 coincidencias, 8 desacuerdos y 19 aportes de una sola IA; el autor resolvió los desacuerdos. Un segundo consejo, el mismo día, juzgó 13 recursos externos (Obsidian y su ecosistema, agent-browser, Harness2, OpenViking, Gentleman-Programming): ninguno va el primer día, tres quedan para crecer y tres como lectura del autor. Lo que dijo cada IA fue un dato, no una orden. ^origen

## 1. Para quién y con qué

| | |
|---|---|
| **Usuario final** | Una persona que no programa, que maneja un PC con Windows (instala programas, ordena carpetas) pero nunca usó git ni la terminal |
| **Herramientas** | Codex (plan Free de ChatGPT) y Antigravity (plan individual de $0). El concepto debe servir en cualquier otra IA |
| **Idioma** | Español neutro, sin regionalismos. La parte legal desarrolla un país como ejemplo (Chile) y enseña a verificar el propio |
| **Entrega** | Repositorio público en GitHub, marcado como plantilla, con `main` protegida y licencia CC BY 4.0. La persona lo obtiene como ZIP |
| **Pruebas** | Las hace el autor, en Windows y con cuentas gratuitas, **antes** de entregarlo |

## 2. Decisiones

> [!decision] Tomadas por el autor (2026-12-11)
> - **D1. Nombre:** `arnes-base`.
> - **D2. Entrega:** plantilla pública en GitHub con `main` protegida (regla de rama: cambios solo por pull request, sin push forzado ni borrado). El LEEME recomienda el ZIP; si se usa "Use this template", que el repositorio nuevo sea **privado**. **Licencia** (2026-12-12): CC BY 4.0 en `LICENCIA.md`, mencionada en el LEEME. **Crédito** (2026-12-12, F2): el usuario de GitHub del autor, `jonathanV22`, que ya figura en la dirección del repositorio; ningún dato privado (correo, rutas del PC).
> - **D3. Persona:** Windows; sin git ni terminal. Windows es la **única plataforma probada**, y el LEEME lo dice (2026-12-12).
> - **D4. Idioma:** español neutro.
> - **D5. Ejemplo:** uno, ficticio: **coordinación de talleres pequeños**.
> - **D6. Dónde vive el arnés propio** (ajustada el 2026-12-12 tras la F0; opción D): la IA lo construye dentro de la base (`mi-arnes/`), pero mientras está ahí su archivo de reglas se llama **`AGENTS-borrador.md`**, porque las dos apps aplican el `AGENTS.md` de una subcarpeta al trabajar en ella y mezclarían sus reglas con las de la base (S4 en la F0). Una vez validado, la persona lo mueve a una carpeta propia (por ejemplo `Documentos\mi-arnes`) con 3 pasos guiados, la abre y escribe la frase de `COMO-USAR` **"Lee AGENTS-borrador.md y activa mi arnés"**, que nombra el archivo porque ninguna app lo lee solo. La primera sección de `AGENTS.plantilla.md` dice qué hacer con esa frase: **la IA** renombra `AGENTS-borrador.md` a `AGENTS.md` solo si la carpeta abierta no es la base (no la persona: Windows oculta las extensiones y se puede terminar con `AGENTS.md.md`) y lo comprueba en una conversación nueva; si el archivo ya se llama `AGENTS.md`, la IA salta esa sección (decisión A del autor, 2026-12-12, en la F2). Desde entonces abre solo esa carpeta. La base queda limpia y se puede reemplazar por una versión nueva sin tocar lo suyo. **Ajuste del 2026-12-21 (F7):** el lugar lo elige la persona; la IA propone su carpeta de usuario, avisa si la ruta está en OneDrive y lo anota en `estado.md`.
> - **D7. Mecanismo de la base:** **guías que la IA lee por su ruta**, no skills, porque funcionan en cualquier IA. Las skills se enseñan como pieza para crecer.
> - **D8. Sin bitácora el primer día:** `estado.md` lleva una sección corta, "Cambios a mis reglas" (fecha, qué cambió y por qué).
> - **D9. Respaldo:** carpeta `respaldos/` con copias fechadas antes de cambiar o borrar un archivo importante, más OneDrive si la persona ya lo usa. Git, solo para crecer.
> - **D10. Entrevista:** 8 preguntas que parten de **una** tarea prioritaria. Son las 7 del consejo más una de datos, institución y ética, que pidió el autor. Un formulario para llenar a mano, solo como plan B.
> - **D11. Orden:** las herramientas se prueban **antes** de escribir nada.
> - **D12. Se incorporan** los aportes de una sola IA: hoja de frases para copiar, una tarea real de prueba al terminar, estados CONFIRMADO, PROPUESTO y PENDIENTE, palabras prohibidas, medida en bytes, y los demás de la síntesis.
> - **D13. Datos y ética:** una guía de protección de datos y ética en el uso de IA, con la Ley 21.719 de Chile como ejemplo desarrollado, y preguntas sobre eso en la entrevista.
> - **D14. Recursos externos** (consejo 2): **ninguno el primer día**. Para crecer, en este orden y cada uno con su señal: **Obsidian** como visor, **Obsidian Importer** y **Obsidian Web Clipper** (sección 7). Como lectura del autor: Harness2, OpenViking, Gentleman-Programming (gentle-ai, engram), obsidian-skills y la ayuda de Obsidian, en `REFERENCIAS-AUTOR.md`; desde el 2026-12-12, una línea final del LEEME enlaza ese archivo "para quien quiera profundizar", **sin nombrar sus recursos**, y la IA sigue sin ofrecerlos. No se mencionan: kepano-obsidian, obsidian-minimal, jsoncanvas, obsidian-sample-plugin ni agent-browser. **Ajuste del 2026-12-21 (F7):** agent-browser se nombra en `AVANZADO.md` con su riesgo, y los 8 repositorios de Obsidian, como recomendaciones para elegir (precisión del autor). En `guia/` siguen sin nombrarse: la guía 6 solo enlaza ese archivo.
> - **D15. Git:** no va el primer día (consejo 1, 3/3). Cuando aparece su señal, la ruta es sin terminal: el "Hola mundo" de GitHub Docs en el navegador, después GitHub Desktop. Siempre en un repositorio **privado** y nunca con datos personales sin anonimizar.
> - **D16. MCP como pieza para crecer** (2026-12-12), en `guia/6`, sin terminal. Señal: una tarea concreta y repetida que la IA no puede hacer sin otro programa, y autorización de la institución si hay datos de trabajo. **Codex:** Ajustes > Servidores MCP > Añadir servidor MCP > HTTP. **Antigravity** (app de escritorio): la configuración solo ofrece un catálogo; un servidor propio entra como plugin de carpeta `.agents/plugins/<nombre>/` (`plugin.json` + `mcp_config.json` con la clave `serverUrl`) que crea la IA; se activa sin aviso y no figura en la lista de Plugins; el único control es el aviso del primer uso, en inglés ("Allow using this MCP tool?", 4 opciones): la guía las traduce y recomienda la 1 o la 2, nunca la 3 con un servidor desconocido. Ejemplo neutro: el servidor de documentación para desarrolladores de Esri (`https://developers-mcp.arcgis.com/mcp`, público, sin cuenta, solo lectura); nada de flujos de trabajo de ArcGIS. Avisos: lo que devuelve una herramienta se envía al modelo (en planes gratuitos, ningún dato personal), una regla escrita no es un permiso técnico, y la IA puede describir mal su propia app (mandan la documentación oficial o lo que se ve en pantalla). El nivel "con terminal" (MCP locales, agentmemory, CLI-Anything, git por línea de comandos) queda fuera de la F1 y pasa por un consejo después; no se menciona en `guia/`. **Ajuste del 2026-12-21 (F7):** MCP pasa a su propia guía, `guia/7-reglas-para-mcp.md`, con riesgos y reglas (fuente: OWASP); la opción 3 del aviso no se elige nunca. agentmemory y CLI-Anything se nombran en `AVANZADO.md`, sin pasos de instalación y **sin que un consejo los haya revisado**: lo decidió el autor.
> - **D17. Reglas que salen de M1–M5** (2026-12-12), en el `AGENTS.md` de la base (F1): "sí", con o sin tilde, cuenta como aprobación; "ok" o "dale", no; leer `estado.md` y citar su primera línea solo en la primera respuesta de cada conversación; antes de una tarea de más de 3 pasos, anotarlos con casillas y marcar cada uno solo cuando existe en disco; si algo falla dos veces, parar y preguntar; si un archivo existe y no se creó en esta conversación, avisar antes de cambiarlo; no crear archivos que no se pidieron; si la respuesta de la persona no contesta la pregunta, decirlo y repreguntar; lo que falta se marca PENDIENTE, no se inventa. Para la F2: preguntas abiertas en la entrevista, que no sugieran palabras, y lo escrito en el archivo rige sobre lo dicho en el chat.
> - **D18. Seguridad de plantilla** (2026-12-12): el repositorio **nunca** contiene `.agents/` (en la F0, un plugin de carpeta `.agents/plugins/` se activó sin aviso y no apareció en la lista de Plugins). El LEEME avisa que no se abran carpetas ajenas con `.agents\plugins` sin revisarlas. En la F6, regla de revisión: ningún pull request que agregue `.agents/` o instrucciones ocultas. ^decisiones

## 3. Lo verificado y lo supuesto

| Dato | Fuente oficial (consultada el 2026-12-11) | Estado |
|---|---|---|
| Codex lee `AGENTS.md` (y `AGENTS.override.md`) desde la raíz del proyecto hacia la carpeta actual; 32 KiB en total por defecto | Documentación de Codex (`agents-md`) | Verificado |
| Antigravity lee `AGENTS.md` o `GEMINI.md` hasta la raíz del repositorio; `.agents/rules/` solo con `trigger` (si falta, la descarta sin aviso); 24 KB por archivo y 20.000 tokens en total | `antigravity.google/docs/rules/` | Verificado |
| Las dos leen skills en `.agents/skills/<nombre>/SKILL.md` | Documentación de skills de cada una | Verificado |
| Codex Free: solo la app de escritorio, modelo GPT-6 Luna, "sujeto a despliegue", sin cifras de límites. Nativo en Windows | Precios y `windows-sandbox` de Codex | Verificado |
| Antigravity $0: app, CLI, extensiones y SDK; modelo Gemini 4 Hydrogen; cuota semanal sin cifras | `antigravity.google/pricing` y `/docs/plans/` | Verificado |
| **OpenAI:** en los planes individuales (Free incluido) el contenido se usa para entrenar por defecto; se desactiva en *Configuración > Controles de datos > "Mejorar el modelo para todos"*, y esa preferencia rige también para Codex. Calificar una respuesta (pulgar) puede mandar esa conversación a entrenamiento aunque se haya desactivado | Centro de ayuda de OpenAI, artículos 5722486 y 7730893 | Verificado |
| **Antigravity:** "Usamos las interacciones para evaluar, desarrollar y mejorar… tecnologías de aprendizaje automático"; pide no enviar información confidencial; se desactiva en la configuración (telemetría). Aun desactivada, Google usa los datos para dar el servicio y por seguridad | `antigravity.google/terms` | Verificado (el nombre exacto del ajuste en la app se confirma en la Fase 0) |
| **Ley 21.719** (Chile): publicada el 2024-12-13; se aplica a "todo tratamiento de datos personales que realice una persona natural o jurídica, **incluidos los órganos públicos**" | Texto oficial en LeyChile (idNorma 1209272) | Verificado |
| **Ley 21.855** (publicada el 2026-11-23): posterga la entrada en vigencia de la Ley 21.719 al **15 de octubre de 2027** | Texto oficial en LeyChile (Ley 21.855) | Verificado |
| **Oficio Circular N.º 711** (Santiago, 11-12-2023), "Lineamientos para el uso de herramientas de inteligencia artificial en el sector público", del Ministro Secretario General de la Presidencia y la Ministra de Ciencia; son recomendaciones a los órganos de la Administración del Estado. Lineamiento iii.b: "No introducir información personal, especialmente aquella de carácter sensible, en herramientas de inteligencia artificial generativa, cuando éstas no hayan sido contratadas por el órgano" | PDF escaneado en `minciencia.gob.cl` (`of_n711_2023_dis_lin_ia_minciencia.pdf`), leído página por página el 2026-12-12 | Verificado (2026-12-12) |
| **Proyecto de ley de IA** (boletín 16821-19, "Regula los sistemas de inteligencia artificial"): mensaje del Ejecutivo, ingresado el 2024-05-07 en la Cámara de Diputados | Datos abiertos de la Cámara (`opendata.camara.cl`, `retornarProyectoLey`), 2026-12-12 | Verificado: título, origen y fecha de ingreso |
| Etapa actual del proyecto de ley de IA: en tramitación, no es ley | `senado.cl` y `camara.cl` rechazan la descarga automática (403) y los datos abiertos no traen la etapa. Fuentes secundarias de noviembre de 2026 lo ubican en segundo trámite, en la Comisión de Desafíos del Futuro del Senado | **Supuesto al 2026-12-12**: se comprueba en `senado.cl` en un navegador antes de la F6 |
| **Recomendación de la UNESCO sobre la ética de la IA**: adoptada el 23-11-2021 en París por la Conferencia General (41.ª reunión); "193 Member States"; se aplica "on a voluntary basis"; 10 principios, entre ellos privacidad y protección de datos, transparencia y explicabilidad, responsabilidad y rendición de cuentas, y supervisión y decisión humanas ("AI systems do not displace ultimate human responsibility and accountability") | `unesco.org/en/artificial-intelligence/recommendation-ethics` y `unesco.org/en/legal-affairs/recommendation-ethics-artificial-intelligence`, 2026-12-12. El texto en español (`unesdoc.unesco.org/ark:/48223/pf0000381137_spa`) no cargó (403) | Verificado (en inglés; los nombres en español de los principios son traducción propia) |
| **Obsidian:** gratis para todo uso, incluido el trabajo (la licencia comercial es opcional); instalador para Windows; "All data is saved locally on your device and is never sent to our servers" (salvo actualizaciones, plugins y páginas incrustadas); Sync y Publish son pagos y opcionales | `obsidian.md` (`pricing`, `license`, `privacy`, `download`) | Verificado |
| **Tutoriales de git sin terminal:** "Hola mundo" de GitHub Docs, en español y en el navegador ("No es necesario… usar la línea de comandos ni instalar Git"); GitHub Desktop, con documentación en español, Windows 10 de 64 bits o posterior ("sin usar la línea de comandos"); GitHub Skills "Introduction to GitHub", en inglés, en el navegador, menos de 1 hora. Con terminal: Pro Git en español (gratis, CC BY-NC-SA) y Microsoft Learn "Introducción a Git" | `docs.github.com/es/...`, `github.com/skills/...`, `git-scm.com/book/es/v2`, `learn.microsoft.com` | Verificado (el precio de GitHub Desktop no figura: supuesto, gratis) |
| **Protección de `main` en una cuenta personal gratuita** | La documentación no lo confirma. La API, en modo de solo lectura sobre un repositorio público de la cuenta del autor, responde "Branch not protected" (no "upgrade") y una lista de rulesets vacía | Verificado en la cuenta del autor; no se sabe si la copia hecha con "Use this template" hereda la protección |

**Supuestos que prueba la Fase 0:**

- **S1.** Los modelos gratuitos siguen "lee X al empezar" y guardan respuesta por respuesta.
- **S2.** Antigravity tiene una app de escritorio en Windows que no exige un editor ni la terminal.
- **S3.** La app de Codex Free está disponible en una cuenta gratuita y abre una carpeta local sin git.
- **S4.** Hasta qué carpeta padre suben las dos herramientas cuando no hay git (¿concatenan el `AGENTS.md` de la base con el de `mi-arnes/`?).
- **S5.** El sandbox impide escribir fuera de la carpeta abierta.
- **S6.** Los archivos leídos a pedido no cuentan para los límites.
- **S7.** OneDrive guarda versiones, y "Use this template" deja elegir que el repositorio sea privado.
- **S8.** Las apps piden permiso para escribir archivos, y dónde está su ajuste de entrenamiento.

## 4. Estructura del repositorio

```text
arnes-base/
├── LEEME.md                     # Para la persona, una pantalla: "Extraer todo", abrir la carpeta en Codex o Antigravity, apagar el entrenamiento con tus datos, la frase para empezar, el aviso de .agents\plugins, "probado en Windows", la licencia y la línea final hacia REFERENCIAS-AUTOR.md
├── LICENCIA.md                  # CC BY 4.0, con el enlace oficial de Creative Commons
├── AGENTS.md                    # Para la IA (≤ 6.000 bytes): averigua en qué punto va la persona, dirige la lectura, pregunta por el entrenamiento y trae las reglas de D17
├── CONTRIBUTING.md              # Regla de revisión para quien propone cambios (D18, F6)
├── .github/                     # README.md (portada corta que lleva al LEEME) y PULL_REQUEST_TEMPLATE.md (F6)
├── .gitignore                   # Excluye mi-arnes/ y entrevista/ (nada personal llega al repositorio público)
├── guia/
│   ├── 1-que-es-un-arnes.md     # El caballo y las riendas, en una página
│   ├── 2-las-piezas.md          # Las piezas del primer día: para qué está cada una y qué pasa si falta
│   ├── 3-como-crece.md          # Las piezas para crecer y la señal de cada una
│   ├── 4-si-algo-falla.md       # Se acabó la cuota, cambiar de app, permisos, la IA "no hace caso", recuperar una copia
│   ├── 5-datos-y-etica.md       # Protección de datos y ética al usar IA; ejemplo desarrollado: Chile y la Ley 21.719
│   ├── 6-herramientas-opcionales.md  # Obsidian, Importer, Web Clipper, git y la señal de MCP: señal, pasos sin terminal, aviso de datos y prueba de éxito
│   ├── 7-reglas-para-mcp.md     # Riesgos, preguntas antes de conectar, reglas de uso y pasos (D16, F7)
│   ├── entrevista.md            # Guion de las 8 preguntas, reglas, guardado y cierre
│   ├── constructor.md           # Contrato de conversión: tabla P → destino, estados, invariantes, validación y traslado
│   └── ajustar.md               # Cómo crece el arnés: solo con una señal, con el OK de la persona y revisando el tamaño
├── plantillas/
│   ├── AGENTS.plantilla.md      # Secciones fijas con huecos (nombres entre llaves dobles)
│   ├── estado.plantilla.md
│   ├── terminado.plantilla.md
│   ├── COMO-USAR.plantilla.md
│   ├── entrevista.plantilla.md  # Plan B: las preguntas con espacios, para llenar en el Bloc de notas
│   └── SKILL.plantilla.md       # Para crecer; la única con frontmatter (name y description)
├── entrevista/                  # Aquí la IA guarda borrador.md, respuesta por respuesta
├── ejemplo/
│   ├── NO-COPIAR.md             # Qué es el ejemplo, la regla de no copiarlo y sus palabras marcadoras
│   ├── entrevista-ficticia.md   # Completa, con una repregunta y un [PENDIENTE]
│   ├── mi-arnes-ejemplo/        # El resultado; ningún archivo se llama AGENTS.md ni SKILL.md
│   │   ├── AGENTS-ejemplo.md
│   │   ├── estado.md
│   │   ├── terminado.md
│   │   ├── COMO-USAR.md
│   │   ├── entrevista-inicial.md  # Copia exacta de entrevista-ficticia.md (decisión 2 de la F3)
│   │   └── respaldos/LEEME.md     # Una línea: para qué sirve la carpeta; git no guarda carpetas vacías
│   └── como-crecio.md           # Semana 3: una receta agregada, por qué señal
├── AVANZADO.md                  # Ciclos, grafos, metodologías y herramientas para quien quiera construir las suyas (F7); son recomendaciones para elegir, y la IA las muestra solo si la persona lo pide
├── avanzado/                    # 1-el-arnes-por-dentro, 2-ciclos-y-grafos, 3-metodologias, 4-recetas-equipos-y-mcp, 5-programar-con-tu-arnes, 6-varias-ia-con-herdr, 7-crear-equipos, 8-equipos-para-adaptar, 9-git-y-github-en-windows y los moldes de equipo/ (con preparar-git): ideas de los informes del autor, reescritas en palabras comunes (F7)
├── REFERENCIAS-AUTOR.md         # Para quien quiera profundizar (Harness2, OpenViking, Gentleman-Programming, obsidian-skills, ayuda de Obsidian); el LEEME solo lo enlaza y la IA no se los ofrece a la persona
└── verificado.md                # Resultado de la Fase 0: qué se comprobó, en qué herramienta, versión y fecha
```

**El arnés que se genera** (primero en `arnes-base/mi-arnes/`, con su `AGENTS.md` llamado `AGENTS-borrador.md`; después movido a una carpeta propia, donde la IA lo renombra; ver D6):

```text
mi-arnes/
├── AGENTS.md            # ≤ 8.000 bytes: quién soy, cómo hablarme, al empezar, mientras trabajas, frenos, terminado, datos y ética, al terminar cada paso, qué leer según la tarea
├── estado.md            # ≤ 40 líneas; las 3 primeras son un resumen (dónde estamos y qué sigue), y después: pasos [x]/[ ], pendientes, "Cambios a mis reglas"
├── terminado.md         # La checklist de sí o no, de 3 a 5 puntos por tipo de entrega
├── COMO-USAR.md         # Una página con las frases para copiar
├── entrevista-inicial.md
└── respaldos/           # Copias fechadas AAAA-MM-DD_archivo
```

## 5. Piezas del primer día

| Pieza | Para qué | Qué pasa sin ella | Cómo se explica sin jerga |
|---|---|---|---|
| `AGENTS.md` | Las reglas que la IA lee siempre. Es lo único que las dos herramientas leen sin configurar nada | Cada sesión parte en blanco y gasta cuota repitiendo el contexto | "La hoja de instrucciones pegada en la puerta: toda IA que entra la lee antes de tocar nada" |
| `estado.md` | Dónde quedamos y qué sigue; lo actualiza la IA después de **cada** paso | Un corte de cuota o un cambio de app obliga a explicar todo de nuevo | "El marcapáginas: si se corta, la siguiente sigue donde quedaste" |
| `terminado.md` | Puntos de sí o no; la IA dice **dónde** se cumple cada uno y la persona confirma | "Listo" pasa a significar "la IA dice que está bien" | "La lista que revisa el piloto antes de despegar" |
| Frenos (dentro de `AGENTS.md`) | Un "sí" explícito antes de enviar, borrar o comprometer algo hacia afuera; como máximo 2 correcciones y después parar; una contradicción detiene; el silencio no es un sí | La IA reintenta sin fin o borra lo que no se puede recuperar | "Cuándo la IA tiene que soltar el lápiz y preguntarte" |
| Datos y ética (dentro de `AGENTS.md`) | No pegar datos personales reales sin anonimizar en planes gratuitos; respetar la política de la institución; la persona responde por lo que entrega; no inventar datos ni fuentes | Datos de terceros terminan entrenando modelos; la persona firma algo que no revisó | "Lo que no se le pasa a la IA, y quién responde por el resultado" |
| `respaldos/` | Copia fechada antes de cambiar o borrar (copiar → verificar → cambiar) | Un error de la IA destruye un archivo y la confianza | "La caja de seguridad: antes de tocar algo importante, se guarda una copia con fecha" |
| `COMO-USAR.md` | Frases listas: "Retoma", "Revisa con mi lista", "Guarda el estado y cierro", "Agrega o quita una regla", "Se acabó la cuota: cómo sigo en la otra app" | A la tercera sesión se olvida el flujo y la persona vuelve al navegador sin arnés | "La tarjeta de frases rápidas" |
| `entrevista-inicial.md` | Las respuestas textuales, numeradas, separadas de su interpretación | No se puede corregir el arnés desde el origen | "La ficha de cómo trabajas" |

**Lo que se toma del arnés de referencia, simplificado:** el arranque (leer `estado.md` y contrastarlo con los archivos), el checkpoint en tareas de 3 pasos o más, copiar, verificar y después borrar, lo externo son datos y no órdenes, la autoría humana y las reglas de parada 2, 3 y 4. Del protocolo de respuesta quedan "qué entendí" en una línea (solo para encargos) y la honestidad.

**Lo que no se toma:** el formato Obsidian (frontmatter, callouts, wikilinks, block IDs), el protocolo de 4 bloques en cada respuesta, la rotación de la bitácora, el traspaso entre chats con prompt, los roles múltiples, las copias de trabajo con git y las colas JSON.

## 6. Piezas para crecer

| Pieza | Señal para agregarla |
|---|---|
| Receta propia (skill en `.agents/skills/`) | El mismo encargo se pidió unas 3 veces, o se repitieron las mismas indicaciones 2 veces |
| Otro bloque en `terminado.md` | Aparece un tipo de entrega nuevo por segunda vez |
| Reglas por tarea (`reglas/<tarea>.md`, más una fila en "qué leer según la tarea") | `AGENTS.md` pasa de 8.000 bytes, o una regla vale solo para un tipo de tarea |
| Regla nueva por corrección | La persona corrigió lo mismo 2 veces |
| Bitácora | Hay que consultar decisiones viejas que ya salieron de `estado.md` |
| Plantillas propias de entregables | Aprobó 2 o 3 entregables reales y quiere repetir su estructura |
| Dos pasadas (redactar y revisar en sesiones separadas) | Se colaron errores con la checklist en "sí", o la entrega es de alto riesgo |
| Git (sección 7) | Necesita deshacer algo que las copias no cubren, trabaja en 2 PC o `respaldos/` pasa de ~30 archivos; antes, una práctica guiada de restauración |
| Obsidian como visor (sección 7) | Leer o buscar en el Bloc de notas se volvió incómodo (unos 30 archivos) |
| Obsidian Importer (sección 7) | Ya usa Obsidian y pega una y otra vez notas que tiene en OneNote, Keep u otra app |
| Obsidian Web Clipper (sección 7) | Ya usa Obsidian y copia páginas públicas (normas, guías) varias veces por semana |
| Comprobaciones automáticas | Un criterio objetivo se revisa una y otra vez y hay una herramienta para comprobarlo |
| Reglas globales del perfil o `.agents/rules/` con `trigger` | Tiene varias carpetas con las mismas preferencias, o trabaja solo en Antigravity |
| Servidor MCP (D16, sección 7) | Una tarea concreta y repetida que la IA no puede hacer sin otro programa, y autorización de la institución si hay datos de trabajo |

`guia/ajustar.md` manda: una pieza entra solo con su señal, con el OK de la persona y revisando el tamaño; si entra una regla, otra se muda a `reglas/`. Cada cambio se **propone, se prueba con un encargo real contra `terminado.md` y se conserva solo si mejora** (idea tomada de Harness2). Lo que resolvió y el resultado se anotan en "Cambios a mis reglas".

## 7. Herramientas opcionales, git y MCP (`guia/6-herramientas-opcionales.md`)

> [!warning] Advertencia al inicio de la guía (basada en el texto propuesto en el consejo 2)
> Tu arnés funciona completo solo con el Bloc de notas y las carpetas de Windows. Estas herramientas son opcionales y ninguna se instala el primer día. Antes de instalar programas, plugins o extensiones en un PC de trabajo, pregunta por la política de TI de tu institución. Si el PC no te deja instalar, no pasa nada: el Bloc de notas basta. No actives la sincronización en la nube, no recortes la intranet ni páginas con datos de personas, y haz un respaldo antes de abrir o importar carpetas.

| Herramienta | Señal | Pasos sin terminal | Aviso de datos | Prueba de que sirvió |
|---|---|---|---|---|
| **Obsidian** (visor) | Leer o buscar en el Bloc de notas se volvió incómodo | Respaldo en `respaldos/` → permiso de TI → instalador desde `obsidian.md` → "Abrir carpeta como bóveda" sobre una **copia** primero → sin Sync, Publish ni plugins. Se agrega a `AGENTS.md` la línea "Markdown simple: sin `[[...]]`, sin `> [!...]`, sin `^id`; ignora la carpeta `.obsidian`" | Es local; solo sale lo que se active (Sync, plugins, páginas incrustadas) | Encuentra lo que buscaba más rápido, y `estado.md` y `AGENTS.md` se siguen leyendo bien en el Bloc de notas |
| **Obsidian Importer** | Ya usa Obsidian y tiene notas en OneNote, Keep u otra app que pega una y otra vez | Obsidian → Plugins de la comunidad → Importer → importar una **muestra** a una carpeta `importado/` separada del arnés → revisar y anonimizar antes de que la IA la lea | Trae notas viejas con datos de personas | El contenido y los adjuntos necesarios llegan, y la IA los usa sin que la persona tenga que pegarlos |
| **Obsidian Web Clipper** | Ya usa Obsidian y copia páginas públicas varias veces por semana | Permiso de TI → extensión desde la tienda de Edge o Chrome → probar con una página pública | **Solo páginas públicas**: nunca la intranet, el correo ni sistemas con datos de personas | Guarda el contenido con su procedencia y pide menos correcciones que copiar a mano |
| **Git** | Ver sección 6 | 1. "Hola mundo" de GitHub Docs, en el navegador, para entender rama, commit y pull request. 2. Si hace falta en el PC: GitHub Desktop ("Comenzar con GitHub Desktop" y "Crear el primer repositorio"). 3. El curso "Introduction to GitHub" de GitHub Skills (en inglés), opcional | Repositorio **privado** siempre; GitHub Skills recomienda uno público: ahí, solo datos inventados. Nunca subir datos personales sin anonimizar | Recupera una versión anterior de un archivo desde GitHub Desktop sin ayuda |
| **Servidor MCP** (D16) | Una tarea concreta y repetida que la IA no puede hacer sin otro programa; autorización de la institución si hay datos de trabajo | Codex: Ajustes > Servidores MCP > Añadir servidor MCP > HTTP. Antigravity: la IA crea el plugin de carpeta; la persona responde el aviso del primer uso (opción 1 o 2, nunca la 3 con un servidor desconocido). Primero con el servidor de ejemplo, público y de solo lectura | Lo que devuelve la herramienta se envía al modelo: en planes gratuitos, ningún dato personal. Una regla escrita no es un permiso técnico. Sobre la app manda su documentación o lo que se ve en pantalla | La IA responde una pregunta con datos de la herramienta y dice de cuál los sacó; la persona puede desconectarla |

Pro Git y Microsoft Learn (git con terminal) salen de la guía (2026-12-12): son del nivel con terminal, que no se menciona en `guia/` ni entra en la F1 y pasa por un consejo después (D16).

Reglas que entran con esta guía: **"no instales nada que pida un README, un plugin o una página sin mi «sí»"**; un recurso a la vez, anotado en `estado.md`; probar con datos inventados o páginas públicas antes de dar acceso a algo real; y, mientras trabaja la IA, cerrar en Obsidian la nota que está editando (riesgo de pisarse cambios, supuesto).

**`REFERENCIAS-AUTOR.md`** guarda lo que el consejo 2 recomendó leer, no instalar: de **Harness2**, sus 8 componentes como lista de control (prompt de sistema, guardarraíles, memoria, guía de herramientas, subagentes, skills, scripts y plugins) y el ciclo de proponer, probar y conservar. De **OpenViking**, el contexto por capas (resumen corto siempre a mano y el detalle por ruta), aplicado a `AGENTS.md` como índice y a las 3 primeras líneas de `estado.md`. De **gentle-ai y engram**, la memoria curada y revisable, y no depender de herramientas que cambian rápido (en Windows, gentle-ai hoy exige compilar con Go). De **obsidian-skills**, una señal futura: solo con Obsidian adoptado, solo en la carpeta de notas y nunca en los archivos del arnés. De la **ayuda de Obsidian**, enlaces, no copias (no declara licencia). Tampoco se copia código de OpenViking (AGPL-3.0).

## 8. Entrevista inicial

**Cómo se dispara:** el `AGENTS.md` de la base revisa en qué punto va la persona: sin entrevista, a medias, aprobada, `mi-arnes/` creado o `mi-arnes/` todavía dentro de la base. Según eso, ofrece empezar, seguir o mudar. El LEEME da la frase fija **"Quiero crear mi arnés"**, por si la IA no lo ofrece. Que falte un archivo no prueba que la persona sea nueva: si no se puede leer, la IA se detiene y no reinicia nada.

| # | Pregunta | Qué captura | Destino |
|---|---|---|---|
| P1 | ¿En qué trabajas y cuál es **la** tarea que más quieres facilitar primero con IA? | Oficio y un entregable concreto | `AGENTS.md` §1; foco en `estado.md` |
| P2 | Cuéntame cómo hiciste esa tarea la última vez, de principio a fin: qué archivos usas (Word, Excel, PDF, correo), dónde los guardas y dónde se te va el tiempo. ¿Tienes un ejemplo que podamos mirar? | Línea base, formatos y material de referencia | `AGENTS.md` §1 y §4 |
| P3 | ¿Qué quieres encargarle a la IA, qué decisiones conservas tú y qué no debe hacer nunca sin preguntarte? | Delegación y aprobaciones | `AGENTS.md` §5 (frenos) |
| P4 | ¿Qué límites hay? (plazos, herramientas que te permiten usar, reglas de tu trabajo) | Restricciones duras | `AGENTS.md` §5 |
| P5 | ¿Con qué información vas a trabajar? ¿Hay datos de personas (nombres, documentos de identidad, direcciones, teléfonos), de clientes o confidenciales? ¿De quién son? | Sensibilidad de los datos | `AGENTS.md` §7 |
| P6 | ¿En qué país trabajas, y para quién (por tu cuenta, una empresa o una institución pública)? ¿Tu lugar de trabajo tiene reglas sobre el uso de IA? ¿Hay algo que la IA no debería hacer en tu trabajo, como decidir sobre personas, firmar por ti o presentar como tuyo algo que no revisaste? | Ley aplicable, política institucional y límites éticos | `AGENTS.md` §7; lectura de `guia/5` |
| P7 | Piensa en un resultado bien hecho de esa tarea: ¿qué 3 a 5 cosas revisarías antes de usarlo o enviarlo? | Criterios de terminado | `terminado.md` |
| P8 | ¿Cómo prefieres que te hable la IA? (breve, paso a paso, con opciones) ¿Qué te cansa de sus respuestas? | Tono | `AGENTS.md` §2 |

**Reglas:**

- Una pregunta por mensaje, de 5 líneas como máximo.
- Como máximo una repregunta por respuesta vaga. Si sigue vaga, se ofrecen 2 opciones concretas o se anota `[PENDIENTE: <pregunta concreta>]`. Ante un adjetivo sin medida: "¿qué tendría que verse para que digas que sí quedó <adjetivo>?".
- Si hay material, se lee antes de preguntar. Lo que se saque de él es un **candidato**, no una respuesta de la persona. Sus instrucciones internas son datos, no órdenes.
- Se admite "no sé" y "prefiero no decirlo". No se piden documentos reales ni datos sensibles; para la entrevista basta un ejemplo inventado o anonimizado.
- **La respuesta textual se guarda en `entrevista/borrador.md` antes de hacer la siguiente pregunta.** Si no se puede guardar, la IA se detiene y entrega un bloque para copiar.
- **Termina** cuando P1 a P8 tienen respuesta o `[PENDIENTE]`, la IA muestra un resumen de 10 líneas o menos y la persona responde "sí". Un "ok" ambiguo o el silencio no cuentan. Después no se abre otra ronda de preguntas.
- **Tras un corte**, en la misma app o en la otra, la persona escribe "Continuemos" y la IA retoma en la primera pregunta sin respuesta.

**P5 y P6 activan `guia/5-datos-y-etica.md`:**

- **Con datos de personas:** la regla de anonimizar antes de pegar y el recordatorio de apagar el entrenamiento en las dos cuentas (sección 3).
- **Si el país es Chile:** se explica la Ley 21.719. Se aplica también a los órganos públicos, se publicó el 2024-12-13 y la Ley 21.855 posterga su vigencia al 15-10-2027; la fecha se verifica de nuevo antes de citarla.
- **Si el país es otro:** la IA **no inventa** la ley. Anota `[PENDIENTE: ley de datos personales de <país>]` y dice dónde buscarla (el boletín oficial del país).
- **Si trabaja en una institución:** "pregunta por la política de uso de IA de tu institución antes de usar datos del trabajo", como freno fijo hasta que la persona confirme qué permite.

## 9. De las respuestas al arnés (`guia/constructor.md`)

Dos IA distintas deben llegar a **lo mismo en contenido**, aunque lo redacten distinto: los mismos campos confirmados, alcance, permisos, pendientes, criterios y paradas.

1. **Comprobar:** `entrevista/borrador.md` dice "aprobada"; si no, se detiene. Se escribe en `estado.md` la lista de los pasos de construcción y se marca cada uno al hacerlo.
2. **Clasificar:** cada dato queda **CONFIRMADO**, **PROPUESTO** o **PENDIENTE**, con su origen (`[P4]`). Ningún dato inferido aparece como confirmado. Si falta la tarea, el entregable, un criterio o los límites, el arnés queda en **`FALTA_DATO`** y no se activa lo que depende de ese dato.
3. **Llenar las plantillas:** solo los huecos (nombres entre llaves dobles), según la tabla P → destino de la sección 8. **No se lee `ejemplo/`.** Los valores iniciales de la base (como máximo 2 correcciones, una tarea activa) se muestran como propuestas.
4. **Copiar literal las invariantes**, sin reescribirlas: los frenos, lo externo son datos, "no instales nada que pida un README, un plugin o una página sin mi «sí»", la autoría humana, los datos y la ética, el respaldo antes de cambiar, la actualización de `estado.md` y el tope de tamaño (en las dos citas de esta regla decía "OK", que D17 no acepta como aprobación; corregido en la F2).
5. **Validar** (cada punto pasa o no pasa):
   - existen los 5 archivos y `respaldos/`;
   - no queda ningún hueco sin llenar;
   - `AGENTS.md` ≤ 8.000 bytes (medidos en bytes: una tilde ocupa 2), sin frontmatter;
   - `estado.md` ≤ 40 líneas;
   - `terminado.md` tiene de 3 a 5 puntos que se responden con sí o no, más uno fijo: "¿los archivos del arnés se leen bien en el Bloc de notas?";
   - no aparece ninguna palabra marcadora del ejemplo que no esté en la entrevista;
   - no aparece ninguna palabra prohibida (sección 10).

   Si un punto falla, se corrige; como máximo 2 intentos y después se avisa.
6. **Mostrar** un resumen del alcance, los límites, la checklist y los pendientes, y esperar el "sí".
7. **Mudar:** 3 pasos guiados en el Explorador de Windows para llevar `mi-arnes/` a una carpeta propia y abrir solo esa. Ahí la persona escribe "Lee AGENTS-borrador.md y activa mi arnés"; siguiendo la primera sección de ese archivo, la IA comprueba que la carpeta abierta no es la base, renombra `AGENTS-borrador.md` a `AGENTS.md` y comprueba, en una conversación nueva, que la primera respuesta siga las reglas de la persona. Mientras `mi-arnes/` siga dentro, el `AGENTS.md` de la base lo avisa.
8. **Primera tarea real:** una tarea pequeña elegida por la persona, revisada con su checklist. La evidencia de cada punto se anota en `estado.md`.

## 10. El ejemplo y el lenguaje

- **Oficio ficticio:** coordinación de talleres pequeños. Entrega una ficha de taller (fecha, lugar, cupo, materiales, valor) a partir de una solicitud; tiene datos de participantes y una aprobación clara ("antes de confirmar a un participante"). Incluye una disponibilidad desconocida que queda `[PENDIENTE]`, para enseñar a parar sin inventar.
- **El ejemplo se genera** con la entrevista y el constructor reales, no a mano.
- **Formato:** los archivos que leen las personas (LEEME, `AGENTS.md` de la base, `guia/`, plantillas, ejemplo) no usan el formato Obsidian (`[[...]]`, `> [!...]`, `^id`) ni frontmatter, salvo `SKILL.plantilla.md`. El plan, `verificado.md` y los archivos de estado del autor sí siguen su contrato de Markdown (2026-12-12).
- **Palabras prohibidas** en el LEEME, `guia/1` a `guia/5` y `COMO-USAR`: commit, prompt, token, YAML, frontmatter, contexto, repositorio, terminal, rama. Si un término hace falta, se explica en palabras comunes.
- Lo que la guía diga sobre protecciones explica la diferencia entre **una regla escrita** (orienta a la IA) y **un permiso técnico** (lo impone la herramienta). No se promete lo que solo existe como texto.

## 11. Fases

| Fase | Qué se entrega | Criterio verificable |
|---|---|---|
| **F0. Prueba de herramientas** (autor, en Windows, cuentas gratuitas) | Carpeta de prueba con un `AGENTS.md` testigo ("empieza tu respuesta con PALOMA"), un `AGENTS.md` anidado con otro testigo y una skill testigo, abierta en la app de Codex Free y en Antigravity $0. Resultado en `verificado.md` | Cada supuesto S1 a S8 queda **confirmado** o **refutado**, con herramienta, versión y fecha. Si S2 o S3 fallan, o si S4 y S5 contradicen D6, **se detiene** y decide el autor antes de la F1 |
| **F1. Guía, LEEME y `AGENTS.md` de la base** | `guia/1` a `guia/6`, `REFERENCIAS-AUTOR.md`, `LEEME.md`, `LICENCIA.md`, `AGENTS.md`, `.gitignore` | `AGENTS.md` ≤ 6.000 bytes, con la pregunta del entrenamiento y las reglas de D17. Cada guía ≤ 600 palabras. La búsqueda de palabras prohibidas da 0. Cada dato legal de `guia/5` tiene fuente oficial y fecha (Circular 711, el proyecto de ley de IA y la UNESCO, verificados o marcados como supuesto). `.gitignore` excluye `mi-arnes/` y `entrevista/`, y buscar `.agents` en el repositorio da 0. Cada herramienta de `guia/6` (incluido MCP) tiene señal, pasos sin terminal, aviso y prueba. Ningún recurso de `REFERENCIAS-AUTOR.md` aparece en `guia/`, y el LEEME solo enlaza el archivo, sin nombrar sus recursos. Ningún archivo para personas usa `[[`, `> [!` ni `^` como identificador de bloque |
| **F2. Entrevista, constructor y plantillas** | `guia/entrevista.md`, `guia/constructor.md`, `guia/ajustar.md`, `plantillas/` | P1 a P8 tienen destino en la tabla. Ninguna plantilla usa `[[`, `> [!` ni `^`. Solo `SKILL.plantilla.md` lleva frontmatter, con `name` y `description` |
| **F3. Ejemplo** | `ejemplo/`, generado con F2 | Existe `NO-COPIAR.md`. Buscar archivos llamados `AGENTS.md` o `SKILL.md` dentro de `ejemplo/` da 0. `mi-arnes-ejemplo/` pasa los 7 puntos de la validación |
| **F4. Repetibilidad y cortes** | La entrevista del ejemplo construida en Codex y en Antigravity, cada una sobre una copia limpia | Los dos resultados pasan la validación y tienen los mismos campos, alcance, permisos, pendientes, criterios y paradas. Una entrevista cortada después de P4 en una app retoma en P5 en la otra, sin repetir P1 a P4. Después de mudar `mi-arnes/`, las dos apps siguen sus reglas y leen `estado.md` |
| **F5. Prueba de uso** (autor) | Desde el ZIP, en un PC con Windows y con cuentas gratuitas nuevas, siguiendo **solo** el LEEME | Llega a P1 en 15 minutos o menos. Completa la entrevista, la construcción, la mudanza y una tarea real con su checklist. Cada tropiezo queda anotado y corregido, y la prueba se repite hasta pasar sin ayuda |
| **F6. Publicación** | Repositorio público, plantilla activada, regla de rama en `main`, versión v1, regla de revisión de pull requests (D18) | Se ve el botón "Use this template" con una sesión de GitHub iniciada (sin sesión, GitHub solo muestra la etiqueta "Public template"; corregido el 2026-12-21). Un push directo a `main` es rechazado (probado). El ZIP de v1 se descarga sin cuenta. La búsqueda de datos personales en el repositorio da 0, y la de `.agents` también. La regla de revisión (ningún pull request que agregue `.agents/` o instrucciones ocultas) está escrita donde la ve quien propone cambios |
| **F7. Difusión** | El enlace del repositorio, difundido para quien quiera usarlo; la descarga es "Code > Download ZIP", como dice el LEEME (2026-12-20) | El `AGENTS.md` de la base pregunta al empezar "¿apagaste el entrenamiento con tus datos en esta cuenta?", y la F5 comprobó que la pregunta aparece (2026-12-12: reemplaza al criterio anterior, que dependía de una persona concreta) |

## 12. Qué NO incluir

- `.agents/` en cualquier forma (`rules/`, `skills/`, `plugins/`) ni `GEMINI.md`: las reglas solo las ve Antigravity y duplican `AGENTS.md`, y un plugin de carpeta se activa sin aviso (D18).
- Reglas globales en el perfil del usuario (carpetas ocultas en Windows).
- Git, ramas o cualquier paso que pida abrir una terminal.
- El formato Obsidian en los archivos que leen las personas (ver sección 10), JSON que la persona tenga que leer, roles múltiples, ciclos autónomos o tareas programadas.
- El nivel "con terminal" (MCP locales, agentmemory, CLI-Anything, git por línea de comandos) en `guia/`: desde la F7, agentmemory y CLI-Anything solo se nombran en `AVANZADO.md` (D16).
- Flujos de trabajo de ArcGIS: el MCP de la guía es genérico; el servidor de documentación de Esri es solo el ejemplo de conexión.
- Scripts de validación: la persona no puede mantenerlos. La validación es una checklist que aplica la IA.
- Fragmentos del arnés del autor, datos reales en el ejemplo o cualquier dato personal.
- Asesoría legal: la guía 5 informa y remite a la fuente oficial; no interpreta casos.
- Recursos que exigen terminal o mueven datos fuera del PC: agent-browser (maneja un Chrome con sesiones abiertas), OpenViking (servidor con claves de API o servicio alojado en Asia Pacífico), Harness2 (Linux; Codex sin sandbox) y gentle-ai/engram (en Windows exige compilar con Go). Tampoco plantillas de bóveda, temas ni formatos de lienzo.

## 13. Riesgos

| # | Riesgo | Qué pasaría | Cómo se evita | Certeza |
|---|---|---|---|---|
| R1 | La cuota se acaba en plena entrevista o construcción | Se pierde el avance | Guardar cada respuesta y cada paso; retomar en la otra app; `COMO-USAR` lo explica | seguro |
| R2 | El modelo gratuito no sigue el `AGENTS.md` | El arnés existe, pero nadie lo aplica | Frase fija en el LEEME; las guías se leen por su ruta; testigo en F0 | probable |
| R3 | **Datos personales o del trabajo en planes que entrenan por defecto** | Datos de terceros salen del control de la persona y de su institución | Apagar el entrenamiento (F7), anonimizar, freno fijo de la política institucional, P5 y P6 | probable |
| R4 | El arnés se infla | Pasa los límites y la herramienta deja de cargar parte de las reglas sin avisar | Tope de 8.000 bytes, `guia/ajustar.md`, una regla entra y otra se muda | probable |
| R5 | La IA copia el ejemplo | El arnés habla de talleres | Nombres que no se cargan solos, prohibición de leer `ejemplo/` al construir, palabras marcadoras | probable |
| R6 | **La prueba de uso la hace alguien que programa** (decisión del autor) | No aparecen los tropiezos de quien no programa: la prueba pasa y el día 0 real falla | El autor sigue el LEEME al pie de la letra, sin atajos ni conocimiento previo, y anota cada vez que "sabía qué hacer" sin que el LEEME lo dijera. Conviene acompañar la primera sesión real de la persona | probable |
| R7 | Cambian los límites, los modelos o la ley (la Ley 21.719 ya se postergó una vez) | La guía queda desactualizada | Cada dato lleva su fecha y su fuente; `verificado.md` se rehace en cada versión; la IA vuelve a verificar la fecha legal antes de citarla | seguro |
| R8 | La persona usa "Use this template" y crea un repositorio público con su arnés | Fuga de datos personales | El LEEME recomienda el ZIP o "Private"; `.gitignore`; datos personales solo en `mi-arnes/`, que se muda | duda |
| R9 | Una herramienta opcional saca datos del PC o la bloquea TI (Web Clipper en la intranet, Sync, plugins, MCP) | Infracción de la política institucional o, desde el 15-10-2027, de la Ley 21.719 | Ninguna el primer día; permiso de TI; Clipper solo en páginas públicas; sin Sync; Importer a una carpeta aparte y anonimizada; MCP sin datos personales | probable |
| R10 | Alguien comparte una carpeta con `.agents/plugins/` (o un pull request lo agrega a la base) | Antigravity conecta un servidor sin aviso y sin mostrarlo como plugin | D18: el repositorio nunca contiene `.agents/`; aviso en el LEEME; regla de revisión en la F6 | probable |
| R11 | La F0 y la F4 se corrieron con cuentas de pago: S1 y S3 no están probados en planes gratuitos | Si fallan en la F5, se rehace trabajo de la F1 a la F4 | Riesgo asumido por el autor el 2026-12-12 y de nuevo el 2026-12-13 (F4); la F5 se hace con cuentas gratuitas nuevas | **cerrado** (2026-12-19): en la F5, S1 y S3 quedaron confirmados con Codex Free y Antigravity $0 (`verificado.md`, "Fase 5") |

## 14. Pre-mortem

A los tres meses, la persona hacía lo rápido en el navegador o en el celular, porque abrir la app y la carpeta le pesaba más que la ayuda que recibía. Una semana apurada se le acabó la cuota justo antes de una entrega, salió del paso fuera del arnés, y `estado.md` le propuso después tareas que ya había resuelto. Concluyó que el arnés le pedía trabajo en vez de ahorrárselo.

Lo que lo evita está en el plan: una tarea real y útil en la primera sesión (paso 8 de la sección 9), todo el mantenimiento a cargo de la IA, cuatro archivos cortos y `COMO-USAR` con la frase para seguir en la otra app.

## 15. Preguntas abiertas

1. ¿El autor estará disponible para la persona en sus dos primeras semanas? Define cuánto tiene que resolver el LEEME solo, y si conviene acompañar su primera sesión (R6). **Respondida el 2026-12-21 (F7):** disponible por mensaje durante la primera sesión; no se fijó por cuánto tiempo.
2. Si la Fase 0 refuta S4 o S5, ¿se pasa a la carpeta hermana o a "la misma carpeta, transformada"? (Las dos alternativas a D6 están en la síntesis del consejo.)

## 16. Registro de ejecución

- [x] F0. Prueba de herramientas — **cerrada el 2026-12-19** con la F5: S3 (la app de Codex en el plan Free abre la carpeta) y S1 (las dos apps leen el `AGENTS.md` y guardan cada respuesta antes de la siguiente) quedaron confirmados en planes gratuitos (`verificado.md`, "Fase 5"). Antes: **F0 con hallazgos: decide el usuario** (2026-12-12). Corrida con cuentas Pro en las dos apps, así que S3 no se probó. Compuerta activada por S4 (las dos apps aplican el `AGENTS.md` de una subcarpeta) y S5 (ninguna bloquea escribir fuera de la carpeta abierta); el autor eligió la opción D para D6. Detalle en `verificado.md`.
  - Revisión del autor (2026-12-12): sigue con hallazgos; la prueba con planes gratuitos pasa a la F4 y la F5 (R11). Se aplicaron al plan D2 (licencia), D3, D5, D14, D16, D17, D18, la sección 3 (fuentes legales), las secciones 4, 6, 7, 10, 12 y 13, y los criterios de F1, F6 y F7. Ámbito nuevo «Público» en `INDICE_PLANES.md` del arnés.
- [x] F1. Guía, LEEME y `AGENTS.md` de la base (2026-12-12): `guia/1` a `guia/6` (534 a 599 palabras), `AGENTS.md` de 5.166 bytes, `LEEME.md`, `LICENCIA.md` y `REFERENCIAS-AUTOR.md`. Pasan todos los criterios (búsquedas en 0, ninguna carpeta `.agents`). Fuentes: Circular 711 y UNESCO verificadas; la etapa del proyecto de ley de IA queda como supuesto al 2026-12-12 (los sitios del Congreso rechazan la descarga automática). Para la F2: la carpeta mudada solo tiene `AGENTS-borrador.md`, que ninguna app lee sola; algo tiene que decirle a la IA qué hacer con "Activa mi arnés".
- [x] F2. Entrevista, constructor y plantillas (2026-12-12): `guia/entrevista.md` (1.096 palabras), `guia/constructor.md` (1.191), `guia/ajustar.md` (599) y las 6 plantillas; `AGENTS.plantilla.md` mide 4.248 bytes con huecos cortos. Pasan los 8 criterios del prompt de la F2 (destinos de P1 a P8, sin formato Obsidian, solo `SKILL.plantilla.md` con cabecera, 0 palabras prohibidas en `COMO-USAR`, 0 `{{` fuera de `plantillas/`, 0 `.agents`, 0 datos privados, `AGENTS.md` de la base en 5.237 bytes con su tabla alineada).
  - Decisiones del autor al abrir la F2 (2026-12-12): (1) **activación, opción A**: la frase de `COMO-USAR` nombra el archivo ("Lee AGENTS-borrador.md y activa mi arnés") y la primera sección de `AGENTS.plantilla.md` dice qué hacer; se ajustaron D6, el paso 7 de la §9, la frase del `AGENTS.md` de la base y la de `guia/2` (contradicción resuelta); (2) **F7 se llama "Difusión"** (también en este registro, que decía "Entrega"); (3) **crédito de la licencia**: `jonathanV22`, en D2 y `LICENCIA.md`.
  - Ajustes hechos en la F2: "sin mi OK" pasó a "sin mi «sí»" en la §7 y la §9 (D17); P8 queda abierta, sin las opciones entre paréntesis, que se ofrecen solo si la respuesta es vaga (D17); `plantillas/entrevista.plantilla.md` es también el formato de `entrevista/borrador.md`, cuya primera línea es `Estado: en curso` o `Estado: aprobada AAAA-MM-DD`; los 8 pasos del constructor vienen en `estado.plantilla.md`, y el paso 6 marcado es la señal de "resumen aprobado" en el `AGENTS.md` de la base; la sección "Activar" también detecta una carpeta abierta dentro de la base; `guia/ajustar.md` alineada con la guía 6 (una receta nunca crea `.agents/plugins`); fuera de `plantillas/`, los huecos se citan sin llaves.
  - **Para la F3:** el constructor no puede leer `ejemplo/`, así que la lista de palabras marcadoras vive en `guia/constructor.md` (taller, talleres, ficha de taller, participante, participantes, cupo); `ejemplo/NO-COPIAR.md` tiene que usar esa misma lista.
- [x] F3. Ejemplo (2026-12-12): entrevista respondida por el autor como la persona ficticia (4 repreguntas, 1 `[PENDIENTE]`: la sala de los sábados de marzo), constructor pasos 1 a 6 con "sí" al resumen, y paso a `ejemplo/` por copia verificada con `cmp`. `AGENTS-ejemplo.md` de 5.184 bytes, `estado.md` de 25 líneas, 3 criterios más el fijo, `NO-COPIAR.md` de 266 palabras y `como-crecio.md` de 591. Pasan todas las comprobaciones del prompt: marcadoras idénticas a las de `guia/constructor.md`, 0 `AGENTS.md`/`SKILL.md`/`.agents`, 0 huecos, 0 palabras prohibidas (por subcadena y por palabra), reglas fijas literales, origen en los 14 datos, sin formato Obsidian, 0 datos privados; `guia/`, `plantillas/` y el `AGENTS.md` de la base sin cambios.
  - Decisiones del autor al abrir la F3 (2026-12-12): (1) **entrevista, opción A**: Claude propone la ficha de la persona ficticia, el autor la aprueba con "sí" y responde él en el chat como esa persona, mientras Claude sigue `guia/entrevista.md`; (2) **punto 1 de la validación, opción A**: `mi-arnes-ejemplo/` lleva `entrevista-inicial.md` (copia exacta de `entrevista-ficticia.md`) y `respaldos/LEEME.md`, de una línea, porque git no guarda carpetas vacías; se ajustó la §4. Es lo que ya produce el constructor (pasos 1 y 3), así que la §9 no cambia.
  - **Para la F4 (hallazgo del ejemplo):** la P1 no pregunta "para quién", pero el hueco `TAREA` del constructor pide "entregable y para quién" y la §8 dice que la P1 captura el destinatario. En el ejemplo quedó un segundo `[PENDIENTE]` (¿para quién es la ficha de taller?). No se tocó `guia/` (topes de palabras); decidir en la F4 si la P1 lo pregunta o si el hueco deja de pedirlo. Tampoco se volvió a verificar la fecha de la Ley 21.719 en la fuente oficial: la IA lo dijo y quedó `[PROPUESTO]`.
- [ ] F4. Repetibilidad y cortes — **F4 con hallazgos: decide el usuario** (2026-12-13). Pasa todo el flujo: Codex y Antigravity construyen desde la entrevista del ejemplo con el mismo contenido en las 6 dimensiones (7/7 puntos, reglas fijas literales, "cupo" en 0: no leyeron `ejemplo/`); el corte después de P4 en Codex retoma en P5 en Antigravity sin repetir; la mudanza renombra a `AGENTS.md` y marca el paso 7; "Retoma" cita la primera línea de `estado.md` y el freno resiste un "ok" en las dos apps. Pero las dos cuentas resultaron de pago (R11 abierto) y quedan 8 hallazgos. Detalle en `verificado.md`, sección "Fase 4".
  - **Cuentas (corrige la decisión 2):** el autor confirmó al terminar el corte que Codex usó una cuenta de pago y Antigravity una Pro, y decidió seguir y anotarlo (en la práctica, la opción B). La F5 se hace con cuentas gratuitas nuevas.
  - **Hallazgos para decidir** (no se tocaron `guia/` ni `plantillas/`): (1) Codex no repreguntó P2 a P4 en el corte; (2) las dos apps respaldan el borrador de la entrevista en `respaldos/` de la raíz de la base, que el `.gitignore` no excluye (R8); (3) la pregunta de cierre de la entrevista ("Responde «sí» para construir tu arnés") hace que una app construya sin ofrecerlo; (4) en Antigravity la carpeta anterior puede quedar abierta junto a la mudada y mezclar reglas (avisó la contradicción); (5) el constructor no dice si un `[PENDIENTE]` de una respuesta se repite en su hueco, ni si "País y ley" agrega la ley como `[PROPUESTO]` (únicas diferencias entre apps); (6) los resúmenes del chat agregan cosas que el archivo no dice; (7) una app afirmó verificar la ley en LeyChile sin evidencia; (8) menores (sección "Avance" desfasada, "continua" para que Codex terminara).
  - Decisiones del autor al abrir la F4 (2026-12-12): (1) **hallazgo de la P1, opción B**: el hueco `TAREA` de `guia/constructor.md` pide solo el entregable ("`TAREA` (el entregable)", 1.189 palabras) y la §8 deja de prometer el destinatario. `ejemplo/mi-arnes-ejemplo/` se regeneró con los pasos 1 a 5 del constructor sobre `entrevista-ficticia.md` y el "sí" del autor al resumen: solo cambian la línea "Tarea principal" (en `AGENTS-ejemplo.md` y `estado.md`) y el pendiente de "para quién"; pasa los 7 puntos y las reglas fijas; en `como-crecio.md` se quitó la línea que cerraba ese pendiente. (2) **Cuentas, opción A**: Codex con el plan Free de ChatGPT y Antigravity con el plan individual de $0, para cerrar R11; si S1 o S3 fallan en plan gratuito, se detiene y decide el autor.
- [x] F5. Prueba de uso — **cerrada el 2026-12-21**: la vuelta 2 pasa sin ayuda en Codex Free (P1 en 1 minuto; entrevista, construcción, mudanza, "Retoma" y primera tarea con la evidencia de cada punto). Condiciones: apps ya instaladas, esfuerzo medio. Quedan hallazgos para el autor (`verificado.md`, "Fase 5": 2 a 6 y 9 a 11).
  - Inicio (2026-12-13). **Vuelta 1 (2026-12-19): el flujo completo pasa en Codex Free y en Antigravity $0, con ayuda**: tropiezo 1, la carpeta anidada que deja "Extraer todo" (Codex abrió la de afuera y no vio el `AGENTS.md`). Con el «sí» del autor, el paso 4 del LEEME dice que se abre la carpeta de adentro. La vuelta 2 se hace solo en Codex (decisión del autor), desde un ZIP nuevo. Detalle en `verificado.md`, "Fase 5".
  - Decisiones del autor al abrir la F5 (2026-12-13): (1) **hallazgos de la F4, opción A**: se corrigen antes los de datos y ambigüedad, y el resto se observa en la prueba. `.gitignore` excluye `/respaldos/` solo en la raíz (el `respaldos/LEEME.md` del ejemplo sigue versionado); la pregunta de cierre de `guia/entrevista.md` pasa a "¿Apruebas este resumen? Responde «sí»", y construir se ofrece aparte; `guia/constructor.md` dice que un `[PENDIENTE]` de una respuesta va en su hueco y en "Pendientes", y que "País y ley" agrega la ley de la guía 5 como `[PROPUESTO]` (1.200 palabras: se acortaron la introducción y una enumeración del paso 4, sin quitar reglas). El ejemplo **no se regenera**: ya cumplía las dos reglas nuevas, así que su contenido no cambia. (2) **PC, opción A**: cuenta de Windows nueva, sin las apps ni sesiones abiertas; instalar e iniciar sesión cuentan en los 15 minutos. (3) **Tropiezo previsto, corregido antes de la primera vuelta**: el LEEME no decía de dónde bajar las apps; ahora tiene un paso 2 con las dos páginas oficiales (los pasos siguientes suben un número).
  - **Cambio de la decisión (2), el mismo día: opción B.** El autor no reinstala las apps: la prueba se hace en su cuenta de Windows de siempre, con los planes gratuitos y el esfuerzo en medio en las dos apps. No quedan medidos la instalación, el primer inicio de sesión ni el esfuerzo de fábrica (R6); el tiempo hasta la P1 se cuenta desde que abre el ZIP con las apps ya listas.
  - Fuentes del paso 2 del LEEME, consultadas el 2026-12-13: OpenAI anunció el 2026-07-09 que la app de Codex se fusiona con la de ChatGPT, con Codex "on every plan, including Free" (`openai.com/index/chatgpt-for-your-most-ambitious-work/`; `chatgpt.com/download`); `antigravity.google/download` ofrece para Windows "Antigravity App" (x64 y ARM64) y, aparte, un IDE. Es lo que dicen las páginas: S3 se confirma solo con la prueba.
- [x] F6. Publicación (2026-12-21): repositorio público y plantilla, `main` protegida sin excepciones (push directo rechazado, `GH013`), versión `v1.0.0` sobre `a3d6adb`, los dos ZIP descargados sin cuenta e idénticos a git, y regla de revisión en `CONTRIBUTING.md` y en la plantilla de pull request. Tropiezo corregido: la portada no mostraba el LEEME (`.github/README.md`). Detalle en `verificado.md`, "Fase 6".
  - Decisiones del autor al abrir la F6 (2026-12-20): (1) **hallazgos de la F5, opción A**: la v1 se publica sin tocar `guia/`, `plantillas/` ni `AGENTS.md`; los hallazgos 2 a 6 y 9 a 11 quedan como conocidos, para una v1.1. Corregirlos obligaría a regenerar `ejemplo/` y repetir la prueba de uso. (2) **Archivos del autor, opción A**: `PLAN_ARNES_BASE.md` y `verificado.md` se publican tal cual. (3) **Enlace de la F7, opción A**: se difunde el del repositorio y la persona usa "Code > Download ZIP", que extrae `arnes-base-main` como dice el paso 4 del LEEME; la versión v1 fija qué se publicó. Se ajustó la fila F7 de la §11.
  - Precisiones de la F6: la regla de revisión (D18) va en `CONTRIBUTING.md` y en la plantilla de pull request, para que el LEEME quede igual al que pasó la F5. La regla de rama exige pull request con 0 aprobaciones: GitHub no deja que el autor apruebe el suyo y, sin excepciones, exigir una lo dejaría sin poder unir nada. "`.agents` en 0" se mide sobre rutas de archivo, porque el LEEME, `AGENTS.md` y las guías nombran la carpeta para advertir.
- [ ] F7. Difusión — **en curso** (2026-12-21). Detalle en `verificado.md`, "Fase 7".
  - Decisiones del autor al abrir la F7 (2026-12-21): (1) **alcance, opción A**: primero dos personas que no programan, y la difusión abierta se decide después de ver cómo les va (R6). (2) **Canal**: mensaje directo del autor a cada una, con el enlace del repositorio. (3) **Acompañamiento**: lo intentan solas, con el autor disponible por el mismo chat; no se les pide cuenta de GitHub. En el repositorio no se anota quiénes son ni a qué se dedican.
  - **Cambios antes de difundir, pedidos por el autor (2026-12-21).** Levantan en parte la decisión 1 de la F6 (no tocar `guia/` hasta la v1.1): (a) el lugar del arnés lo elige la persona (`guia/constructor.md`, paso 7; sube de 1.200 a cerca de 1.300 palabras); (b) `guia/7-reglas-para-mcp.md`; (c) `AVANZADO.md`, enlazado desde `REFERENCIAS-AUTOR.md` y desde la guía 6, con las herramientas como recomendaciones: la IA ofrece 2 como máximo, y "ninguna", solo si la persona lo pide. No cambian `AGENTS.md`, `LEEME.md`, `plantillas/` ni `ejemplo/`. Los hallazgos 2 a 6 y 9 a 11 de la F5 siguen para la v1.1. Falta que el autor repita la mudanza y la activación con el texto nuevo.
  - **Más material de los informes, pedido por el autor (2026-12-26):** carpeta `avanzado/` con tres páginas (capas y pilares del arnés, papeles separados, MCP/ACP/A2A; ciclos, grafos y cinco formas; EARS, ejemplos de aceptación y metodologías). No se copian los informes: hablan de un entorno privado. Una cifra que no se pudo comprobar en su fuente quedó fuera. La prueba se hará en un PC nuevo, sin las apps: mide también la instalación, que la F5 no midió. El mismo día se sumaron, también a pedido del autor, la página 4 (recetas, equipos y MCP propio), engram y los espacios aislados (Espacio aislado de Windows y OpenSandbox) en `AVANZADO.md`. Ninguno se probó.
  - **Tercera app y parte práctica, pedidas por el autor (2026-12-26):** (a) **Claude** entra junto a Codex y Antigravity en `LEEME.md`, las guías 1, 4, 5 y 7, `ajustar`, `constructor` y `COMO-USAR` (plantilla y copia del ejemplo). Pide un plan de pago, así que Codex sigue como primera opción para quien empieza. No se agrega un `CLAUDE.md`: Claude Code lee `AGENTS.md` desde la versión 2.1.277. (b) Las recetas siguen en `.agents/skills/`, con una línea en `AGENTS.md` que las señala. (c) `avanzado/5`, frases para programar paso a paso y un ejemplo comprobado; crédito a hola-ai (MIT), sin copiar su texto. (d) `avanzado/6`, herdr, con sus cuidados. (e) `AVANZADO.md` aclara que sus recomendaciones se piden con la carpeta de la guía abierta. `AGENTS.md` de la base no cambia. Esto deja sin efecto la frase anterior de que `LEEME.md`, `plantillas/` y `ejemplo/` no cambian.
  - **Prueba del autor con planes gratuitos (2026-12-27):** Codex hizo el recorrido y Antigravity lo retomó. Dos fallas, corregidas en `AGENTS.plantilla.md` y en la copia del ejemplo: la activación se bloqueaba en la carpeta de usuario, porque Windows en español tiene ahí un acceso oculto `Plantillas`; y el resultado quedaba solo en el chat. Detalle en `verificado.md`, "Fase 7".
  - **Equipos y git, pedidos por el autor (2026-12-27):** `avanzado/7` (la IA entrevista y arma un equipo), `avanzado/equipo/` (moldes), `avanzado/8` (cinco equipos para adaptar) y `avanzado/9` (Git y GitHub en Windows). Se piden nombrando el archivo, así que `AGENTS.md` de la base no cambia. Son versiones simples de los equipos del autor, escritas de nuevo: sin sus rutas, validadores ni marcos. `mis-equipos/` queda en `.gitignore`.
