# Ciclos y grafos

Lectura opcional, parte de [AVANZADO.md](../AVANZADO.md).

## Ciclos ("loops")

**Qué es:** la IA hace algo, comprueba el resultado, corrige y repite, sin que le escribas cada paso.

**Cuándo sirve:** cuando "está bien" se puede comprobar. Por ejemplo, que las sumas cuadren o que no falte ningún campo.

**Cuándo no:** si el resultado depende de tu criterio. Ahí la IA puede darse la razón a sí misma.

Todo ciclo necesita, por escrito y antes de empezar:

1. **Un objetivo que se pueda comprobar.** No "que quede bonito", sino "que cumpla los 5 puntos de la lista".
2. **Qué lo inicia.** Una frase tuya, o un archivo nuevo en una carpeta.
3. **Quién comprueba**, que no sea solo la opinión de la misma IA.
4. **Un máximo de intentos.** Tu arnés ya trae uno: 2, y después pregunta.
5. **Qué hacer si no resulta.** Si se repite el mismo error, parar y mostrarte qué intentó.
6. **Dónde queda anotado** en qué va, para retomar si se corta: `estado.md`.

Un ciclo sin máximo gasta tu cuota sin avanzar.

**Plantilla para copiar:**

> Haz [tarea]. Está listo cuando [comprobación]. Después de cada intento, compruébalo y anota en `estado.md` qué falló. Máximo 2 intentos; si se repite el mismo error, para antes. Si no resulta, muéstrame qué probaste y espera mi "sí".

## Grafos

**Qué es:** un mapa de pasos con flechas. Cada paso hace una sola cosa, y la flecha dice a cuál se va según el resultado.

```
redactar → revisar → ¿pasa? — sí → esperar tu "sí" → listo
   ↑                    |
   └──── no, intento 1 ─┤
                        └─ no, intento 2 → parar y preguntarte
```

**Cuándo sirve:** cuando hay varios caminos, varios revisores o que retomar a la mitad.

**Cuándo no:** si tu trabajo es una lista de pasos en orden. Una lista con casillas hace lo mismo y se entiende mejor.

**Cómo hacerlo sin programar:**

1. Anota qué información pasa de un paso a otro. Solo la necesaria.
2. Dibuja las cajas. Quien produce y quien revisa van en cajas distintas.
3. Dibuja las flechas, también las de "no pasa".
4. Ponle salida a cada vuelta: un máximo de intentos y tu decisión.
5. Pide a la IA que lo escriba en `reglas/<tarea>.md` y que anote en `estado.md` en qué caja va.

## Cinco formas que se repiten

Descritas por Anthropic en [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents) (en inglés), que aconseja usar la solución más simple posible:

| Forma | Cómo es | Ejemplo |
|---|---|---|
| En cadena | Un paso alimenta al siguiente | Resumir, después traducir |
| Con desvío | Primero se clasifica y después se elige el camino | Un reclamo va por un lado, una consulta por otro |
| En paralelo | Varias partes a la vez y luego se juntan | Revisar ortografía, datos y tono por separado |
| Con encargado | Uno reparte el trabajo y reúne los resultados | Un informe con varias secciones |
| Con revisor | Uno produce, otro evalúa, y se repite | Redactar y corregir contra una lista |

## Usarlos juntos

El grafo dice **qué paso sigue**; el ciclo, **cómo se corrige dentro de un paso**. Lo habitual es que el ciclo viva dentro de una caja. Antes de entrar a un ciclo, guarda una copia en `respaldos/`: si empeora, vuelves a ella.

¿Vale la pena ordenar los pasos? En [una investigación sobre problemas de programación](https://arxiv.org/abs/2401.08500), el mismo modelo pasó de 19 % a 44 % de aciertos solo por seguir un flujo de pasos con pruebas. Es un caso medido en 2024 en programación, no una promesa para tu trabajo.

Para programar grafos existe [LangGraph](https://docs.langchain.com/oss/python/langgraph/overview) (en inglés).
