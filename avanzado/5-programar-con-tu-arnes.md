# Programar con tu arnés

Lectura opcional, parte de [AVANZADO.md](../AVANZADO.md). Es la parte práctica de [Metodologías](3-metodologias.md): qué escribirle a la IA en cada paso. Sirve igual en Claude, Codex y Antigravity.

## Antes de empezar

Cada programa va en **su propia carpeta**, fuera de tu arnés, con un `AGENTS.md` corto:

- qué hace el programa y para quién;
- cómo se enciende y cómo se corren sus pruebas (el comando exacto);
- qué no se toca sin preguntar;
- las palabras de tu oficio, tal como las usas (esto viene de DDD).

Guarda versiones con git desde el primer día: es lo que te deja volver atrás.

## El recorrido

| Paso | Escribe | Tu parte |
|---|---|---|
| 1. Idea | "Tengo esta idea: … Hazme preguntas y ordénala en `historias.md`: 10 como máximo, de una línea cada una. No programes ni hables de tecnología." | Quitar lo que sobra |
| 2. Una historia | "Prepara la historia 2: hasta 3 criterios con ejemplo, un plan de 5 puntos y qué queda fuera. No programes." | Aprobar los criterios |
| 3. Pruebas | "Dime solo los nombres de las pruebas, una por criterio, y espera mi sí." | Ver si falta un caso |
| 4. Construir | "Haz la primera: escribe la prueba, muéstrame que falla, escribe lo mínimo para que pase y para." | Leer y decir "sigue" |
| 5. Revisar | En una conversación nueva, mejor con otra IA: "Compara los cambios con la historia 2. Busca errores y cosas que nadie pidió. No corrijas." | Decidir qué se corrige |
| 6. Cerrar | "Corre todas las pruebas y muéstrame el resultado. Anota el avance." | Probarlo tú, con tus manos |

Una historia dice **quién, qué y para qué**: "Como encargada, quiero anotar un préstamo, para saber quién tiene cada libro". Cada una debe servir por sí sola: "crear la base de datos" no es una historia. La primera que construyas es la más pequeña que se pueda usar de principio a fin.

## Un ejemplo completo

**Pedido:** "que cobre 100 por cada día de atraso, con 3 días de gracia, y nunca más de 2.000".

**Criterios como tabla** (ATDD). Los casos justo en el límite son los que más fallan:

| Días de atraso | Multa | Por qué |
|---|---|---|
| 0 | 0 | A tiempo |
| 3 | 0 | Último día de gracia |
| 4 | 100 | Primer día que se cobra |
| 23 | 2.000 | Llega al máximo |
| 60 | 2.000 | No lo pasa |

**La prueba, primero** (`test_multa.py`). Los resultados salen de la tabla, no del programa:

```python
import unittest
from multa import multa


class TestMulta(unittest.TestCase):
    def test_tabla_acordada(self):
        casos = [(0, 0), (3, 0), (4, 100), (23, 2000), (60, 2000)]
        for dias, esperado in casos:
            with self.subTest(dias=dias):
                self.assertEqual(multa(dias), esperado)
```

Se corre con `python -m unittest` y **falla**, porque `multa.py` no existe. Eso confirma que la prueba mira algo.

**Lo mínimo para que pase** (`multa.py`):

```python
def multa(dias):
    return min(max(dias - 3, 0) * 100, 2000)
```

Se corre de nuevo y pasa. Recién ahí se ordena el código, sin agregar funciones.

## Cuándo la IA debe parar

Pega esto en el `AGENTS.md` del programa:

> Para y pregúntame si: falta una decisión que no está en la historia; quieres agregar algo que no pedí; para pasar una prueba tendrías que cambiarla o borrarla; llevas 2 intentos sin lograrlo; o el cambio toca más de 3 archivos. No instales nada sin mi "sí".

## Casos que cambian el recorrido

- **Ya existe un programa y no tiene pruebas.** Primero: "Escribe pruebas de lo que hace hoy, sin cambiar nada".
- **Un error.** Primero una prueba que lo repita; después el arreglo. Esa prueba queda.
- **Rápido, seguro o que no se caiga** (ADD). Ponle número: "responde en menos de 2 segundos con 50 personas a la vez". "Que sea rápido" no se puede comprobar.
- **Decisiones caras de cambiar:** datos que no se pueden perder, leyes, uso sin internet, cobros. Pide 2 opciones con lo que pierdes en cada una, y decide antes de construir.
- **Datos de personas o dinero.** Que lo revise alguien que sepa, además de otra IA.

## De dónde sale

El recorrido historia, criterios y una prueba a la vez se inspira en [hola-ai](https://github.com/nschurmann/hola-ai) (licencia MIT), contado aquí con otras palabras.
