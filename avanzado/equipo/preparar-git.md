# Preparar el equipo de Git

Git guarda versiones de una carpeta en tu PC. GitHub guarda una copia en internet. Son unos 30 minutos y se puede cortar en cualquier paso: la próxima vez seguimos en el primero sin marcar.

**Cómo lo haremos:** con **botones**, usando GitHub Desktop. Es lo recomendado si partes de cero. Si prefieres que la IA escriba los comandos por ti, o usas Linux, dilo: se sigue el camino B de `guia-git.md`.

## Tu cuenta

- [ ] 1. Crear una cuenta en https://github.com. Si ya tienes, sigue.
  - Comprobar: arriba a la derecha ves tu foto o un dibujo.
- [ ] 2. Activar la verificación en dos pasos: tu foto > Settings > Password and authentication. Guarda los códigos de recuperación fuera del PC.
  - Comprobar: la página dice que está activada.
- [ ] 3. Ocultar tu correo: Settings > Emails > marca "Keep my email addresses private" y "Block command line pushes that expose my email". Copia la dirección que termina en `@users.noreply.github.com`.
  - Comprobar: las dos opciones quedaron marcadas.

## El programa

- [ ] 4. Instalar GitHub Desktop desde https://desktop.github.com. Está en inglés.
  - Comprobar: el programa abre.
- [ ] 5. Entrar: File > Options > Accounts > Sign in. Se abre el navegador y vuelves al programa.
  - Comprobar: aparece tu usuario en esa ventana.
- [ ] 6. File > Options > Git: tu usuario y la dirección `noreply` del paso 3.
  - Comprobar: el correo que se ve no es el tuyo.

## Practicar con archivos inventados

- [ ] 7. La IA crea `practica/primera-carpeta/` con tres archivos: `nota.txt`, `.env` con una clave inventada y `.gitignore`, que le dice a git qué dejar fuera.
  - Comprobar: existen los tres, y `.gitignore` nombra a `.env`.
- [ ] 8. En GitHub Desktop: File > Add local repository > elige esa carpeta. Si dice que no es un repositorio, usa el enlace que ofrece crearlo y confirma.
  - Comprobar: **`.env` no aparece** en la lista de archivos. Si aparece, para.
- [ ] 9. Guardar una versión: escribe un resumen abajo a la izquierda y pulsa "Commit to main". Si ya no hay cambios en la lista, es que se guardó al crearlo.
  - Comprobar: la pestaña History muestra la versión.
- [ ] 10. Subirla: "Publish repository", con **"Keep this code private" marcado**.
  - Comprobar: en la página de GitHub dice "Private" y `.env` no está.

## Tu primera carpeta de verdad

- [ ] 11. Dime qué carpeta quieres subir. No uses una que esté dentro de OneDrive.
  - La IA la mira **sin cambiar nada** y te dice, en una lista, qué se puede subir, qué no y qué no sabe. De las claves dice en qué archivo están, sin copiarlas.
- [ ] 12. Con tu "sí", la IA crea el `.gitignore` de esa carpeta. Después repites los pasos 8 a 10 con ella.
  - Comprobar: antes de subir, leen juntos la lista de archivos. Ninguna revisión es perfecta: si dudas de un archivo, no lo subas.
