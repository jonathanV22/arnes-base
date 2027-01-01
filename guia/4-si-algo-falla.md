# 4. Si algo falla

Casi todo tiene arreglo, porque tu arnés guarda el avance en archivos, no en la conversación.

## Se acabó el uso

Todos los planes tienen un límite. Cuando se acaba:

1. Si puedes, escribe **"Guarda el estado y cierro"** antes de que se corte.
2. Abre la **misma carpeta** en otra app (Codex, Antigravity o Claude).
3. Escribe **"Retoma"**. La IA lee `estado.md` y sigue desde el primer paso sin terminar.

Si no alcanzaste a guardar, se pierde a lo más el último paso: la IA anota cada uno al terminarlo.

## Quieres cambiar de app

Igual que arriba: misma carpeta, otra app, "Retoma".

## La IA "no hace caso"

1. **Abre una conversación nueva.** En conversaciones muy largas la IA empieza a olvidar lo del principio.
2. Escribe: **"Lee AGENTS.md y estado.md, y dime la primera línea de estado.md"**. Si la dice bien, está leyendo tus reglas. En Claude, actualiza también la app: las versiones antiguas no leen `AGENTS.md`.
3. Si sigue sin hacer caso, pide: **"Mide el tamaño de AGENTS.md"**. Si pasa de 8.000 bytes, puede que la app no lea una parte: muda reglas a archivos aparte (ver [3. Cómo crece](3-como-crece.md)).
4. Si una regla falla una y otra vez, escríbela más corta y concreta: "Pregúntame antes de borrar cualquier archivo" funciona mejor que "ten cuidado".

## La app pide permiso

A veces la app muestra un aviso antes de que la IA haga algo. **Lee qué pide antes de aprobar.** Si no entiendes el aviso, elige la opción que permite solo esta vez, o responde que no y pregúntale a la IA qué quería hacer.

Ojo: la IA puede describir mal su propia app (en las pruebas de esta guía, una IA explicó un ajuste al revés). Sobre ajustes y permisos manda lo que ves en pantalla o la ayuda oficial de la app, no lo que diga la IA.

## La IA escribió donde no debía

En las pruebas, ni Codex ni Antigravity impidieron que la IA creara archivos fuera de la carpeta abierta. Tu arnés lo prohíbe por escrito, pero una regla escrita puede fallar. Si pasa:

1. Pídele que te diga **exactamente** qué archivos creó o cambió, y dónde.
2. Revisa esa carpeta en el Explorador de Windows.
3. Si cambió algo importante, recupera la copia (ver abajo) y agrega o refuerza la regla.

## Necesitas recuperar un archivo

1. Abre la carpeta `respaldos/` de tu arnés.
2. Busca la copia por la fecha de su nombre (por ejemplo `2027-03-15_estado.md`).
3. Cópiala junto al archivo dañado y pídele a la IA: **"Compara esta copia con el archivo actual y dime qué cambió"**.
4. Cuando estés de acuerdo, pide que la restaure.

Si tu carpeta está en OneDrive, puede que guarde versiones anteriores. Esta guía todavía no lo probó: no lo cuentes como respaldo hasta que hayas recuperado un archivo así al menos una vez.

## Archivos con nombres raros

Windows suele ocultar la parte final del nombre (la extensión). Si ves `AGENTS.md` pero la IA dice que no existe, puede llamarse `AGENTS.md.md` o `AGENTS.md.txt`. Pídele a la IA que lo revise y lo corrija; no lo renombres a mano.

## La carpeta no abre o faltan archivos

Si descargaste un archivo comprimido (ZIP), primero haz clic derecho sobre él y elige **"Extraer todo"**. Trabajar dentro del ZIP sin extraerlo hace que los cambios no se guarden.

Si la IA no puede leer un archivo que debería existir, se detiene y te avisa: que falte un archivo no significa que haya que empezar de cero.
