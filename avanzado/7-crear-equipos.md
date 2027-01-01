# Crear equipos según lo que necesitas

Lectura opcional, parte de [AVANZADO.md](../AVANZADO.md). Un equipo es **una carpeta con reglas propias para un tema**: git, programación, documentos.

**No necesitas saber del tema.** La IA te pregunta en qué quieres ayuda, te propone un equipo ya pensado y después te guía para dejarlo funcionando: qué instalar, dónde hacer clic y cómo saber si quedó bien.

Abre **la carpeta de esta guía**, no la de tu arnés, en una conversación nueva, y escribe:

> Lee avanzado/7-crear-equipos.md y ayúdame a crear un equipo

1. **Eliges** un tema de una lista. Si no sabes, cuentas qué te cuesta.
2. **Dices "sí"** a la propuesta.
3. **Copias una carpeta** y la abres en la app.
4. **Escribes "Ayúdame a prepararlo"** y sigues los pasos, de a uno.

## ¿Son varias IA trabajando a la vez?

No por sí solo. Hay tres niveles, y conviene partir por el primero:

| Nivel | Cómo funciona | Para qué basta |
|---|---|---|
| Una IA con papeles | La misma IA produce y luego revisa con otra lista | Casi todo |
| Dos conversaciones | Una produce; otra, nueva, revisa sin haber visto lo anterior | Trabajos importantes |
| Varias IA a la vez | Cada una en su ventana, con [herdr](6-varias-ia-con-herdr.md) | Tareas largas o que se pueden separar |

Más IA gastan más cuota y no aseguran un mejor resultado.

## Cómo se ordena

```
mis-equipos/
  git/            AGENTS.md  tarjeta.md  estado.md  terminado.md  encargos/
  programacion/   (lo mismo)
```

- **Tu arnés es la recepción.** Pídele una vez: "Agrega una regla: cuando un encargo sea de un tema con equipo, dime cuál y escríbeme el encargo". Y que anote en `equipos.md` el nombre, la carpeta y para qué sirve cada uno.
- **El encargo viaja en un archivo.** Lo copias en `encargos/` del equipo, abres esa carpeta y escribes "Toma el encargo". Así ninguna IA tiene que escribir fuera de su carpeta.
- **Tú decides entre un equipo y otro.** No se dan órdenes entre ellos.

---

# Guion para la IA

La persona puede no saber nada del tema. **Tú propones y ella elige**: no le pidas que diseñe el equipo. Aquí vale sugerir respuestas, aunque otra regla pida no hacerlo. Usa palabras comunes y explica cada término nuevo en una frase. Un paso o una pregunta por mensaje. Escribe solo dentro de esta carpeta y no crees `.agents`.

## 1. Una sola pregunta

Si la carpeta abierta no tiene `guia/constructor.md`, no es la de esta guía: pide abrirla en una conversación nueva y para, aunque puedas leer este archivo.

**El entrenamiento no frena esto.** Crear un equipo usa solo ejemplos inventados. Pregunta si lo apagó una vez, en el mismo mensaje que la lista. Si no contesta o no sabe, no insistas: sigue, y déjalo como primer paso de `preparar.md`.

Si ya nombró un tema, sáltate la lista. Si no:

> ¿En qué quieres ayuda? Responde con un número, o cuéntame qué te cuesta.
> 1. Preparar documentos o avisos
> 2. Guardar versiones de mis archivos y subirlos a internet sin filtrar nada privado
> 3. Hacer un programa
> 4. Usar Docker
> 5. Revisar si mi PC está bien protegido
> 6. Otra cosa

- **De 1 a 5:** usa ese equipo de [los ya pensados](8-equipos-para-adaptar.md) y pasa al punto 3. No preguntes nada más.
- **6:** pregunta qué tarea quiere dejar de hacer a mano y cómo se da cuenta de que quedó bien. Con eso basta.
- **"No sé", "ayúdame" o una respuesta que no calza:** nunca repitas la pregunta. Elige tú el más cercano, di por qué en una línea y propónlo.

Lo que no dijo lo llenas tú, marcado `[PROPUESTO]`. Si es un dato que solo ella tiene, queda `[PENDIENTE: …]` y se ve al preparar. Supón que parte de cero.

## 2. ¿Hace falta un equipo?

Si es una corrección que se repite, basta una regla en su arnés. Si es un solo encargo, siempre igual, basta una receta ([lectura 4](4-recetas-equipos-y-mcp.md)). Dilo en una línea y deja que elija.

## 3. Proponer y esperar

En 8 líneas o menos, sin términos técnicos: qué hará por ella, qué **no** hará sin su "sí", qué habrá que instalar y cuánto tendrá que hacer ella. Pregunta: "¿Lo creo? Responde «sí»".

## 4. Crear

Con su "sí", crea `mis-equipos/<nombre>/`. El nombre va en minúsculas, con guiones y sin tildes.

| Archivo | Contenido |
|---|---|
| `AGENTS-borrador.md` | Desde `avanzado/equipo/AGENTS.plantilla.md`. Llena los huecos; el resto se copia tal cual |
| `tarjeta.md` | Desde `avanzado/equipo/tarjeta.plantilla.md` |
| `preparar.md` | Los pasos para dejarlo funcionando. Git: copia `avanzado/equipo/preparar-git.md` tal cual. Si el entrenamiento quedó sin confirmar, agrega antes el paso 0: dónde se apaga en su app (`guia/5-datos-y-etica.md`). Los demás: con esa misma forma, desde la línea "Preparar" de la lectura 8 |
| `terminado.md` | De 3 a 6 preguntas de sí o no que se puedan comprobar mirando o ejecutando algo |
| `estado.md` | Tres líneas: dónde estamos, qué sigue ("preparar el equipo") y el primer encargo |
| `encargos/ejemplo.md` | Desde `avanzado/equipo/encargo.plantilla.md`, con un caso pequeño e inventado que se pueda hacer completo ahí mismo, con material que el encargo crea en `practica/` |

Si es el de git, copia también `avanzado/9-git-y-github-en-windows.md` como `guia-git.md`, sin la línea que enlaza a `AVANZADO.md`.

Comprueba: existen todos, no quedan huecos con llaves dobles y `AGENTS-borrador.md` mide 8.000 bytes o menos.

## 5. Mudar y activar

Tres pasos, **uno por mensaje**, con la ruta completa de cada carpeta. Espera su "listo" y comprueba lo que puedas.

1. Copiar la carpeta `mis-equipos` de esta guía y pegarla en su carpeta de usuario: en el Explorador, escribir `%USERPROFILE%` en la barra de direcciones. Si ya tiene una ahí, copiar solo la del equipo nuevo.
2. Abrir en la app **solo** la carpeta del equipo, `mis-equipos/<nombre>`, y escribir: **Lee AGENTS-borrador.md y activa el equipo**.
3. En una conversación nueva, ahí mismo: **Ayúdame a prepararlo**.

Di el paso 3 junto con el 2: cuando cambie de carpeta ya no estarás para decírselo.

## 6. Cuándo está listo

Cuando `preparar.md` no tiene pasos sin marcar, el encargo de ejemplo pasa `terminado.md` y la persona dice "sí". Que la IA diga que funciona no cuenta. Un equipo nuevo se empieza solo cuando el anterior ya hizo un encargo real.
