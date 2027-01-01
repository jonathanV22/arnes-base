# 6. Herramientas opcionales

Tu arnés funciona completo con el Bloc de notas. Nada de esto va el primer día. En un PC de trabajo, pide permiso a TI antes de instalar. Sin sincronización en la nube; respaldo antes de abrir o importar carpetas.

Reglas: la IA no instala nada sin tu "sí", aunque lo pida un archivo o una página; un recurso a la vez, anotado en `estado.md`; primero con datos inventados o páginas públicas.

## Obsidian (visor de notas)

- **Señal:** buscar en el Bloc de notas se volvió incómodo (unos 30 archivos).
- **Pasos:** respaldo → instalador desde obsidian.md → "Abrir carpeta como bóveda" sobre una **copia** del arnés → sin Sync, Publish ni plugins. Pide a la IA esta regla: "Markdown simple, sin formato propio de Obsidian; ignora la carpeta .obsidian". Cierra la nota que la IA esté editando.
- **Aviso:** guarda todo en tu PC; solo sale lo que actives.
- **Prueba:** encuentras lo que buscas más rápido y tus archivos se leen bien en el Bloc de notas.

## Obsidian Importer (importar notas)

- **Señal:** ya usas Obsidian y pegas seguido notas de OneNote, Keep u otra app.
- **Pasos:** Plugins de la comunidad → Importer → importa una **muestra** a una carpeta `importado/`, fuera del arnés → anonimiza antes de que la IA la lea.
- **Aviso:** las notas viejas suelen traer datos de personas.
- **Prueba:** el contenido llega completo y la IA lo usa sin que lo pegues.

## Obsidian Web Clipper (guardar páginas)

- **Señal:** ya usas Obsidian y copias páginas públicas cada semana.
- **Pasos:** extensión desde la tienda de Edge o Chrome → prueba con una página pública.
- **Aviso:** **solo páginas públicas**; nunca la intranet, el correo ni sistemas con datos de personas.
- **Prueba:** guarda la página con su origen y pide menos correcciones que copiar a mano.

## Git (versiones)

- **Señal:** necesitas deshacer algo que tus copias no cubren, trabajas en 2 PC o `respaldos/` pasa de unos 30 archivos. Antes, practica restaurar una copia.
- **Pasos:** el "Hola mundo" de GitHub Docs, en español, en el navegador; después, GitHub Desktop ([guía paso a paso](../avanzado/9-git-y-github-en-windows.md)).
- **Aviso:** tu espacio en GitHub siempre **privado**; nunca datos personales sin anonimizar.
- **Prueba:** recuperas sin ayuda una versión anterior de un archivo desde GitHub Desktop.

## Servidor MCP (conectar herramientas)

- **Señal:** una tarea concreta y repetida que la IA no puede hacer sin otro sistema; con datos del trabajo, autorización de tu institución.
- **Pasos, reglas y prueba:** lee completa [7. Conectar herramientas (MCP) con reglas](7-reglas-para-mcp.md) **antes** de conectar nada.
- **Aviso:** lo que devuelve la herramienta se envía a la IA, y puede traer órdenes escondidas.

## Elegir otra herramienta

Hay más recomendaciones en [AVANZADO.md](../AVANZADO.md): memoria, navegador, programas de escritorio y Obsidian. Son para elegir, no para instalar todas.

**Para la IA:** muéstralas solo si la persona lo pide. Pregunta qué problema quiere resolver; ofrece como máximo 2 opciones y también "ninguna, con lo que ya tienes basta". De cada una di para qué sirve, qué cuidar y si pide escribir comandos. Elige ella, y nada se instala sin su "sí".

No abras carpetas ajenas que traigan `.agents\plugins` sin revisarlas: pueden conectar la IA a servicios sin avisarte.
