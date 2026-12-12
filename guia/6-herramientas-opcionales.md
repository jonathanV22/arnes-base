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
- **Pasos:** el "Hola mundo" de GitHub Docs, en español, en el navegador; después, GitHub Desktop.
- **Aviso:** tu espacio en GitHub siempre **privado**; nunca datos personales sin anonimizar.
- **Prueba:** recuperas sin ayuda una versión anterior de un archivo desde GitHub Desktop.

## Servidor MCP (conectar herramientas)

- **Señal:** una tarea concreta y repetida que la IA no puede hacer sin otro sistema; con datos del trabajo, autorización de tu institución.
- **Codex:** Ajustes > Servidores MCP > Añadir servidor MCP > HTTP, con nombre y dirección.
- **Antigravity:** solo trae un catálogo; otro servidor entra como plugin de carpeta que crea la IA en **tu** arnés (nunca aquí): `.agents/plugins/<nombre>/`. Se activa sin aviso y no figura en Plugins. El único control es el aviso del primer uso, "Allow using this MCP tool?":
  1. Sí, esta vez (este pedido).
  2. Sí, y siempre en esta conversación.
  3. Sí, y siempre.
  4. No, y le dices qué hacer.

  Elige la 1 o la 2; nunca la 3 con un servidor desconocido.
- **Para practicar:** la documentación de Esri para desarrolladores, `https://developers-mcp.arcgis.com/mcp`: pública, sin cuenta, solo lectura.
- **Aviso:** lo que devuelve la herramienta se envía a la IA; en planes gratuitos, ningún dato personal. Una regla escrita no es un permiso técnico. Sobre los ajustes manda la pantalla, no la IA.
- **Prueba:** la IA responde con datos de la herramienta y dice de cuál. Para desconectarla en Antigravity: borra la carpeta, reinicia y comprueba que no aparece.

No abras carpetas ajenas que traigan `.agents\plugins` sin revisarlas: pueden conectar la IA a servicios sin avisarte.
