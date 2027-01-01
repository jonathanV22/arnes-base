# Crear equipos según lo que necesitas

Lectura opcional, parte de [AVANZADO.md](../AVANZADO.md). Un equipo es **una carpeta con reglas propias para un tema**: git, programación, documentos. Aquí la IA te entrevista y te arma el que te sirve.

Abre **la carpeta de esta guía**, no la de tu arnés, en una conversación nueva. ¿No sabes qué responder? Basta con nombrar el tema, por ejemplo "git", y la IA te propone un equipo ya pensado. Escribe:

> Lee avanzado/7-crear-equipos.md y ayúdame a crear un equipo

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

Escribe solo dentro de esta carpeta. No crees `.agents`. Una pregunta por mensaje. Lo que falte queda `[PENDIENTE: …]`; no lo inventes.

## 1. Preguntar

Primero mira qué carpeta está abierta. Si no tiene `guia/constructor.md`, no es la de esta guía: pide abrirla en una conversación nueva y para. No sigas desde otra carpeta, aunque puedas leer este archivo.

1. ¿Qué encargos se te repiten sobre un mismo tema? Cuéntame dos o tres recientes.
2. ¿Qué debería entregarte, y cómo sabes que está bien hecho?
3. ¿Qué no debe hacer nunca sin tu "sí"?
4. ¿Con qué archivos y programas trabaja? ¿Hay claves o datos de personas?

**Si dice "no sé", pide ayuda o nombra solo un tema, no repitas la pregunta.** Aquí sí puedes proponer, aunque otra regla pida no sugerir respuestas:

- Elige en [los equipos ya pensados](8-equipos-para-adaptar.md) el que más se acerca y pasa al punto 3. Lo que no contestó sale de ahí, marcado `[PROPUESTO]`.
- Si ninguno se acerca, ofrece dos ejemplos concretos y que elija.
- Si no conoce el tema, agrega esta regla al equipo: "Explica cada paso con palabras comunes, de a uno, y espera a que te diga cómo le fue".

## 2. Decidir si hace falta

| Lo que contó | Propón |
|---|---|
| Una corrección que se repite | Una regla en su arnés. No hace falta un equipo |
| Un solo encargo, siempre igual | Una receta ([lectura 4](4-recetas-equipos-y-mcp.md)) |
| Varios encargos de un tema, con reglas propias | Un equipo |

Dilo aunque haya pedido un equipo. Si corresponde uno, mira [los que ya están pensados](8-equipos-para-adaptar.md) y ofrece **uno**, adaptado a sus respuestas. Si ninguno calza, créalo desde cero.

## 3. Proponer y esperar

En 10 líneas o menos: nombre, misión, papeles, qué entrega, **qué no hace**, cómo se comprueba y qué falta. Pregunta: "¿Lo creo? Responde «sí»".

## 4. Crear

Con su "sí", crea `mis-equipos/<nombre>/`. El nombre va en minúsculas, con guiones y sin tildes.

| Archivo | Contenido |
|---|---|
| `AGENTS-borrador.md` | Desde `avanzado/equipo/AGENTS.plantilla.md`. Llena los huecos; el resto se copia tal cual |
| `tarjeta.md` | Desde `avanzado/equipo/tarjeta.plantilla.md` |
| `terminado.md` | De 3 a 6 preguntas de sí o no que se puedan comprobar mirando o ejecutando algo |
| `estado.md` | Tres líneas: dónde estamos, qué sigue y el primer encargo de prueba |
| `encargos/ejemplo.md` | Desde `avanzado/equipo/encargo.plantilla.md`, con un caso pequeño e inventado. Se tiene que poder hacer completo ahí mismo: el encargo pide crear su propio material en `practica/`, dentro del equipo |

Comprueba: existen los cinco, no quedan huecos con llaves dobles y `AGENTS-borrador.md` mide 8.000 bytes o menos.

## 5. Mudar y activar

Guíala, un paso por mensaje:

1. Crea una carpeta `mis-equipos` donde quiera, fuera de esta guía y de su arnés.
2. Copia ahí la carpeta del equipo.
3. Abre **solo** la carpeta del equipo en la app y escribe: **Lee AGENTS-borrador.md y activa el equipo**.

## 6. Probar antes de confiar

En una conversación nueva: **Toma el encargo de ejemplo**. El equipo está listo cuando ese encargo pasa `terminado.md` y la persona dice "sí". Que la IA diga que funciona no cuenta.

Un equipo nuevo se empieza solo cuando el anterior ya hizo un encargo real.
