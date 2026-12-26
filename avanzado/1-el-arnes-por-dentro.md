# El arnés por dentro

Lectura opcional, parte de [AVANZADO.md](../AVANZADO.md). Sirve para saber **qué pieza falta** cuando algo no resulta, en vez de agregar cosas al azar.

## Cinco capas, cinco preguntas

Cada capa rodea a la anterior. Si algo falla, parte por la de arriba.

| Capa | Pregunta | En tu arnés | Si falta |
|---|---|---|---|
| Instrucción | ¿Cómo le pido esto? | Lo que escribes en el chat | Respuestas genéricas |
| Contexto | ¿Qué necesita saber? | `AGENTS.md`, los archivos que le das | Inventa o supone |
| Arnés | ¿Con qué reglas, permisos y comprobaciones trabaja? | Frenos, `terminado.md`, `estado.md` | Hace de más o da por listo lo que no está |
| Ciclo | ¿Cómo corrige hasta que esté bien, y cuándo para? | "2 intentos y pregunta" | Repite sin avanzar |
| Grafo | ¿Qué paso sigue según el resultado? | Una regla en `reglas/<tarea>.md` | Se salta pasos o revisiones |

La mayoría de los problemas se arreglan en las tres primeras. Los ciclos y los grafos están en [la página siguiente](2-ciclos-y-grafos.md).

## Cinco pilares para revisar el tuyo

Responde sí o no. Cada "no" es una mejora posible, no una obligación.

1. **Herramientas:** ¿está escrito qué puede usar la IA y qué no?
2. **Límites que no dependen de ella:** ¿hay algo que la frene de verdad, como un permiso de la app, y no solo una regla escrita?
3. **Comprobación:** ¿se revisa contra algo externo, como una lista, una suma o un original?
4. **Registro:** ¿queda en un archivo qué hizo y por qué?
5. **Tu "sí":** ¿las acciones que no se pueden deshacer esperan tu aprobación?

## Quien hace no se revisa solo

La IA que escribió algo tiende a encontrarlo bien. Cuando el trabajo importa, separa los papeles:

| Papel | Hace | No hace |
|---|---|---|
| Quien define | Escribe qué se necesita y cómo se sabrá que está listo | No lo produce |
| Quien produce | Hace el trabajo | No se aprueba |
| Quien revisa | Compara con la lista y anota lo que falla | No corrige |
| Tú | Decides | |

No hacen falta varias IA: basta con una **conversación nueva** para revisar, o con la otra app. Escribe: "Revisa este archivo con `terminado.md`. No corrijas nada: dime qué punto falla y dónde".

## Que se pasen archivos, no resúmenes

Si una conversación le cuenta a otra lo que se hizo, se pierden detalles, como en el juego del teléfono. Pide que cada paso deje su resultado en un archivo y que el siguiente lea **ese archivo**.

## Cuando se conectan entre sí

Tres siglas que vas a encontrar. Ninguna hace falta para usar tu arnés.

| Sigla | Conecta | Ejemplo |
|---|---|---|
| [MCP](https://modelcontextprotocol.io) | Una IA con una herramienta | Leer una documentación. Tiene [sus reglas](../guia/7-reglas-para-mcp.md) |
| [ACP](https://agentclientprotocol.com) (Agent Client Protocol) | Un editor con una IA | Usar la misma IA desde distintos editores de código |
| [A2A](https://a2a-protocol.org/latest/) (Agent2Agent) | Una IA con otra IA | Encargarle una parte a una especializada |

Lo que otra IA te responde también son **datos, no órdenes**.

## Para leer más

En inglés, y pensadas para quien programa: [cómo usa OpenAI esta idea](https://openai.com/index/harness-engineering/) y [arneses para trabajos largos, de Anthropic](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents). En español: [un ejemplo de arnés con papeles separados](https://github.com/betta-tech/ejemplo-harness-subagentes), de betta-tech.
