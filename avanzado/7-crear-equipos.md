# Crear equipos según lo que necesitas

Lectura opcional, parte de [AVANZADO.md](../AVANZADO.md). Un equipo es **una carpeta con reglas propias para un tema**: git, programación, documentos.

**No necesitas saber del tema.** La IA te pregunta en qué quieres ayuda, te propone un equipo ya pensado y después te guía para dejarlo funcionando: qué instalar, dónde hacer clic y cómo saber si quedó bien.

Abre **tu arnés** o la carpeta de esta guía, en una conversación nueva, y escribe:

> Quiero crear un equipo

¿Tu arnés es anterior a 2027 y no encuentra la guía? Abre la carpeta de la guía y escribe lo mismo ahí.

1. **Eliges** un tema de una lista. Si no sabes, cuentas qué te cuesta.
2. **Dices "sí"** a la propuesta.
3. **Mueves una carpeta** y la abres en la app.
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

La persona puede no saber nada del tema. **Tú propones y ella elige**: no le pidas que diseñe el equipo. Aquí vale sugerir respuestas, aunque otra regla pida no hacerlo. Usa palabras comunes y explica cada término nuevo en una frase. Un paso o una pregunta por mensaje. Escribe solo dentro de la carpeta abierta y no crees `.agents`.

## 1. Una sola pregunta

**Dos carpetas.** La de la guía es la que contiene `avanzado/`, donde está este archivo: de ahí lees, y las rutas de abajo parten de ella. La carpeta abierta puede ser otra, como su arnés: ahí escribes. Si la app pide permiso para leer la guía, dile que lo acepte. Si no hay forma de leerla, que abra la carpeta de la guía y escriba la misma frase.

**El entrenamiento no frena esto.** Crear un equipo usa solo ejemplos inventados. No lo preguntes aquí: va como paso 0 de `preparar.md`. Si ya se preguntó y no contestó, no insistas.

Si en esta conversación ya nombró un tema, sáltate la lista. Si no, muéstrala completa: no elijas por lo que diga su arnés.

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

Escríbelo **en el chat**, no solo en un archivo, y vuelve a mostrarlo si cambia el tema. Con esta forma, sin términos técnicos:

> Te propongo el equipo **<nombre>**, porque <motivo>.
> - **Hará por ti:** …
> - **No hará sin tu "sí":** …
> - **Habrá que instalar:** …
> - **Te tocará a ti:** … (y cuántos minutos)
>
> ¿Lo creo? Responde «sí».

## 4. Crear

Con su "sí", crea `mis-equipos/<nombre>/` en la carpeta abierta. El nombre va en minúsculas, con guiones y sin tildes.

| Archivo | Contenido |
|---|---|
| `AGENTS-borrador.md` | Desde `avanzado/equipo/AGENTS.plantilla.md`. Llena los huecos; el resto se copia tal cual |
| `tarjeta.md` | Desde `avanzado/equipo/tarjeta.plantilla.md` |
| `preparar.md` | Los pasos para dejarlo funcionando. Git: copia `avanzado/equipo/preparar-git.md` tal cual. En todos, agrega antes el paso 0: apagar el entrenamiento con sus datos, y dónde se hace en su app (`guia/5-datos-y-etica.md`). Los demás: con esa misma forma, desde la línea "Preparar" de la lectura 8 |
| `terminado.md` | De 3 a 6 preguntas de sí o no que se puedan comprobar mirando o ejecutando algo |
| `estado.md` | Tres líneas: dónde estamos, qué sigue ("preparar el equipo") y el primer encargo |
| `encargos/ejemplo.md` | Desde `avanzado/equipo/encargo.plantilla.md`, con un caso pequeño e inventado que se pueda hacer completo ahí mismo, con material que el encargo crea en `practica/` |

Si es el de git, copia también `avanzado/9-git-y-github-en-windows.md` como `guia-git.md`, sin la línea que enlaza a `AVANZADO.md`.

Comprueba: existen todos, no quedan huecos con llaves dobles y `AGENTS-borrador.md` mide 8.000 bytes o menos.

## 5. Mudar y activar

Tres pasos, **uno por mensaje**, con la ruta completa de cada carpeta. Espera su "listo" y comprueba lo que puedas.

1. Mover la carpeta `mis-equipos` recién creada, **completa, no la del equipo que está dentro**: clic derecho > Cortar. Después, en el Explorador, escribir `%USERPROFILE%` en la barra de direcciones, Enter, y pegar **ahí**, en un espacio vacío. Tiene que quedar `%USERPROFILE%\mis-equipos\<nombre>`. Si ya tiene una ahí, mover solo la del equipo nuevo, dentro de ella.
2. Abrir en la app **solo** la carpeta del equipo, `mis-equipos/<nombre>`, y escribir: **Lee AGENTS-borrador.md y activa el equipo**.
3. En una conversación nueva, ahí mismo: **Ayúdame a prepararlo**.

Di el paso 3 junto con el 2: cuando cambie de carpeta ya no estarás para decírselo.

## 6. Cuándo está listo

Cuando `preparar.md` no tiene pasos sin marcar, el encargo de ejemplo pasa `terminado.md` y la persona dice "sí". Que la IA diga que funciona no cuenta. Un equipo nuevo se empieza solo cuando el anterior ya hizo un encargo real.
