# Equipos para adaptar

Lectura opcional, parte de [AVANZADO.md](../AVANZADO.md). Son puntos de partida para [crear tu equipo](7-crear-equipos.md), no equipos terminados: cámbiales lo que no calce. Empieza con uno.

| Si te pasa esto | Equipo |
|---|---|
| Preparas documentos o avisos parecidos cada semana | Documentos |
| Pierdes versiones o te da miedo subir una clave | Git y GitHub |
| Estás creando un programa | Programación |
| Usas contenedores, o tu programa "solo funciona en mi PC" | Docker |
| No sabes si tu PC está bien protegido | Seguridad del PC |

## Documentos

- **Misión:** preparar documentos claros desde tus datos, sin inventar ninguno.
- **Papeles:** redacta → revisa datos y sumas → revisa que lo entienda quien lo recibe.
- **Reglas:** cada cifra dice de dónde salió. Lo que falta queda PENDIENTE. Nombres anonimizados.
- **No hace:** enviar, firmar ni decidir sobre personas.
- **Terminado:** ¿las sumas se recalcularon? ¿Cada dato está en el material? ¿Quedó en un archivo que abre?
- **Preparar:** nada que instalar. Crear `material/` y copiar ahí un documento anterior, sin datos reales, y elegir el formato de salida.
- **Primer encargo:** un documento que ya hiciste, para comparar.

## Git y GitHub

- **Misión:** que no pierdas trabajo y que nada privado llegue a internet.
- **Papeles:** revisa qué se va a guardar → busca claves y datos personales → propone el guardado → comprueba.
- **Reglas:** un guardado por idea, con mensaje claro. Mostrar la lista de archivos antes de guardar. Todo espacio nuevo es privado.
- **No hace:** publicar sin tu "sí", borrar historia ya subida, forzar una subida ni saltarse el control de claves.
- **Terminado:** ¿`git status` está limpio? ¿El control de claves corrió sin hallazgos? ¿Se puede volver a la versión anterior?
- **Preparar:** cuenta gratuita en GitHub y el programa GitHub Desktop, unos 30 minutos. Los pasos ya están escritos en [preparar-git](equipo/preparar-git.md).
- **Primer encargo:** seguir [la guía de Git y GitHub](9-git-y-github-en-windows.md) con una carpeta de práctica.

## Programación

- **Misión:** construir lo que pediste, una historia a la vez, con pruebas.
- **Papeles:** entrevista → escribe la prueba → programa lo mínimo → revisa en otra conversación.
- **Reglas:** las de [Programar con tu arnés](5-programar-con-tu-arnes.md).
- **No hace:** agregar funciones no pedidas, cambiar una prueba para que pase, ni instalar sin tu "sí".
- **Terminado:** ¿cada criterio tiene su prueba? ¿Corrieron todas y se ve el resultado? ¿Lo probaste tú?
- **Preparar:** elegir qué se quiere construir y que la IA recomiende **un** lenguaje; instalarlo desde su página oficial, comprobar que responde con su versión y correr una prueba de ejemplo.
- **Primer encargo:** la historia más pequeña que se pueda usar.

## Docker

- **Misión:** que tu programa funcione igual en cualquier PC, en un contenedor pequeño y seguro.
- **Papeles:** mira sin tocar → propone → construye → comprueba que enciende.
- **Reglas:** imágenes oficiales y con versión fija. Sin claves dentro de la imagen. Sin permisos de administrador. Los datos van en un volumen, con respaldo.
- **No hace:** borrar volúmenes, limpiar todo Docker ni usar una imagen desconocida sin tu "sí".
- **Terminado:** ¿se construye desde cero? ¿Enciende y responde? ¿Los datos siguen después de reiniciar? ¿`docker history` no muestra claves?
- **Preparar:** instalar Docker Desktop desde docker.com (puede pedir permisos de administrador y reiniciar), abrirlo y comprobar que `docker run --rm hello-world` saluda.
- **Primer encargo:** revisar, sin cambiar nada, un `Dockerfile` que ya tengas.

## Seguridad del PC

- **Misión:** decirte cómo está protegido tu PC y qué conviene mejorar.
- **Papeles:** revisa solo mirando → ordena por gravedad → explica cada cambio y cómo se deshace.
- **Reglas:** cada hallazgo lleva su evidencia. Lo que pide permisos de administrador queda PENDIENTE.
- **No hace:** cambiar ajustes, apagar el antivirus o el cortafuegos, ni revisar equipos que no son tuyos.
- **Terminado:** ¿cada hallazgo tiene evidencia? ¿Nada cambió en el PC? ¿Dice qué hacer primero?
- **Preparar:** nada que instalar. Abrir "Seguridad de Windows" y comprobar que se ve. La IA solo mira.
- **Primer encargo:** antivirus, cortafuegos, actualizaciones y programas que parten con Windows. No reemplaza a un especialista si crees que te atacaron.

## Cómo se pasan el trabajo

Ejemplo con un programa: **Programación** lo construye → **Docker** lo empaqueta → **Git** lo guarda. En cada paso, el siguiente equipo recibe un archivo con el encargo y tú dices "sí".
