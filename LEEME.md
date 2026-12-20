# arnes-base

Una guía para que una IA te entreviste y te arme **tu propio arnés**: unos pocos archivos de texto con tus reglas, para que la IA trabaje a tu manera. No necesitas saber de computación. Probado solo en **Windows**.

## Para empezar

1. **Descarga** esta carpeta como ZIP (botón "Code" > "Download ZIP"), haz clic derecho sobre el archivo y elige **"Extraer todo"**. No trabajes dentro del ZIP. Si usas el botón "Use this template" de GitHub, elige **"Private"**.
2. **Instala una de las dos apps** y entra con una cuenta gratuita:
   - **Codex** viene dentro de la app de ChatGPT: [chatgpt.com/download](https://chatgpt.com/download/).
   - **Antigravity**: en [antigravity.google/download](https://antigravity.google/download/), elige "Antigravity App" para Windows (no el IDE). Si no sabes qué versión bajar, "x64" sirve en casi todos los PC.
3. **Apaga el entrenamiento con tus datos** en cada cuenta que uses:
   - **ChatGPT** (vale también para Codex): Configuración > Controles de datos > "Mejorar el modelo para todos".
   - **Antigravity**: en la configuración de la app (el nombre exacto del ajuste está por confirmar; guíate por lo que ves en pantalla).
4. **Abre la carpeta extraída** en Codex o en Antigravity (las dos tienen plan gratuito). Al extraer, Windows deja una carpeta `arnes-base-main` dentro de otra con el mismo nombre: abre **la de adentro**, la que tiene `LEEME.md` y `AGENTS.md`.
5. **Escribe:** **Quiero crear mi arnés**

La IA te hará 8 preguntas, de a una. Si se acaba el uso gratuito, abre la misma carpeta en la otra app y escribe **Continuemos**.

## Antes de usar datos reales

- No pegues nombres, números de documento ni datos de otras personas sin anonimizarlos. Lee [5. Datos y ética](guia/5-datos-y-etica.md).
- **No abras carpetas ajenas que traigan una carpeta `.agents\plugins` sin revisarla**: puede conectar la IA a servicios sin avisarte. Esta carpeta nunca la trae.

## Qué hay aquí

- `guia/`: qué es un arnés, sus piezas, cómo crece, qué hacer si algo falla, datos y ética, y herramientas opcionales.
- `AGENTS.md`: las instrucciones que lee la IA. No necesitas abrirlo.

## Licencia

[CC BY 4.0](LICENCIA.md): puedes copiar, adaptar y compartir esta guía, también con fines comerciales, dando crédito e indicando si hiciste cambios.

Para quien quiera profundizar: [REFERENCIAS-AUTOR.md](REFERENCIAS-AUTOR.md).
