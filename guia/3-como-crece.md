# 3. Cómo crece tu arnés

Tu arnés empieza chico a propósito. Crece solo cuando aparece una **señal**: algo que pasó de verdad en tu trabajo, no algo que "podría servir algún día".

## La regla para agregar algo

Una pieza nueva entra solo si se cumplen las tres cosas:

1. **Apareció su señal** (ver la tabla de abajo).
2. **Tú das el sí.** La IA puede proponerla; no la agrega por su cuenta.
3. **Se revisa el tamaño.** Si `AGENTS.md` se acerca a los 8.000 bytes, entra una regla y otra se muda a un archivo aparte.

Y cada cambio se prueba: la IA lo **propone**, lo **prueba con un encargo real** revisado con tu `terminado.md`, y se **conserva solo si mejoró** el resultado. Lo que cambió, por qué y cómo resultó queda anotado en la sección "Cambios a mis reglas" de `estado.md`.

## Piezas para crecer y su señal

| Pieza | Señal para agregarla |
|---|---|
| Regla nueva | Corregiste lo mismo 2 veces |
| Receta propia (instrucciones guardadas para un encargo que repites) | Pediste el mismo encargo unas 3 veces, o repetiste las mismas indicaciones 2 veces |
| Otro bloque en `terminado.md` | Aparece un tipo de entrega nuevo por segunda vez |
| Reglas por tarea (un archivo aparte para cada tipo de tarea) | `AGENTS.md` pasa de 8.000 bytes, o una regla vale solo para un tipo de tarea |
| Plantillas de tus entregas | Aprobaste 2 o 3 entregas reales y quieres repetir su estructura |
| Bitácora (registro de decisiones) | Necesitas consultar decisiones viejas que ya salieron de `estado.md` |
| Dos pasadas (redactar en una conversación y revisar en otra) | Se colaron errores aunque la lista dijo "sí", o la entrega es delicada |
| Herramientas opcionales | Ver [6. Herramientas opcionales](6-herramientas-opcionales.md): cada una trae su propia señal |

## Por qué no agregar todo de una vez

- **Más reglas no es mejor arnés.** Si el archivo crece de más, la app puede dejar de leer una parte sin avisar, y nadie sabe cuál.
- **Cada pieza pide algo de ti**: revisarla, mantenerla al día, recordar que existe. Si no resuelve un problema real, solo suma trabajo.
- **Lo que no se prueba no se sabe si sirve.** Una regla que suena bien puede empeorar los resultados. Por eso se prueba con un encargo real antes de quedarse.

## Cómo pedir un cambio

Escribe algo como: **"Agrega una regla: …"** o **"Quita la regla de …"**. La IA:

1. guarda una copia del archivo en `respaldos/` con la fecha;
2. te muestra el cambio antes de hacerlo y espera tu "sí";
3. lo hace y mide el tamaño;
4. lo anota en "Cambios a mis reglas".

Si después de probarlo no mejoró, pide **"Vuelve a la versión anterior"**: la copia está en `respaldos/`.

## Señales de que conviene quitar algo

- Una regla que la IA nunca necesitó en un mes.
- Dos reglas que dicen lo mismo con otras palabras.
- Una pieza que agregaste "por si acaso".

Quitar también es mejorar. Sigue el mismo camino: copia, muestra, sí, cambio, anotación.

Siguiente: [4. Si algo falla](4-si-algo-falla.md).
