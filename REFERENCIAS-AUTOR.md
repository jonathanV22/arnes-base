# Referencias para profundizar

Lecturas para quien quiera entender mejor las ideas detrás de esta guía o mantenerla. **No son parte del camino**: ninguna se instala, ninguna hace falta para construir un arnés, y la IA no las ofrece por su cuenta. Varias exigen saber de código o trabajar en otros sistemas.

Las juzgó un consejo de tres IA el 2026-12-11; lo que dijo cada IA fue tratado como opinión, no como orden.

## Para construir tus propias herramientas

[AVANZADO.md](AVANZADO.md): ciclos, grafos, metodologías para crear software, herramientas de memoria y automatización, y más sobre Obsidian. Dice cuándo sirve cada cosa y cuándo no.

## Sobre qué es un arnés

**Harness2** (Google Research), https://github.com/google-research/harness2

- Proyecto de investigación que define el arnés como el sistema alrededor de un modelo que le permite actuar como agente.
- Útil como lista de control de 8 componentes: instrucciones de sistema, barandas, memoria, guía de herramientas, subagentes, skills, scripts y plugins.
- De aquí viene el ciclo que usa `guia/3-como-crece.md`: **proponer, probar con un encargo real y conservar solo si mejora**.
- No es para quien no escribe código: corre en Linux y usa Codex sin aislamiento.

## Sobre memoria por capas

**OpenViking** (Volcengine), https://github.com/volcengine/OpenViking

- Base de datos de memoria para agentes, con resúmenes por capas: un resumen corto siempre a mano y el detalle disponible por su ruta.
- En esta guía la idea aparece como `AGENTS.md` que funciona de índice y las 3 primeras líneas de `estado.md`.
- No se copia su código (licencia AGPL-3.0). Requiere un servidor con claves de acceso, o un servicio alojado en Asia Pacífico.

## Sobre memoria curada y flujo de trabajo

**gentle-ai** y **engram** (Gentleman-Programming), https://github.com/Gentleman-Programming

- Configuran agentes de código con memoria persistente, skills curadas y un método de trabajo propio.
- Ideas tomadas: la memoria que la persona puede revisar y corregir, y no depender de herramientas que cambian muy rápido.
- En Windows, gentle-ai exige compilar con Go.

## Sobre Obsidian

**obsidian-skills** (equipo de Obsidian), https://github.com/obsidianmd/obsidian-skills

- Skills que enseñan a una IA el formato propio de Obsidian.
- Solo tendría sentido con Obsidian ya adoptado, y solo en una carpeta de notas: nunca en los archivos del arnés, que deben leerse bien en el Bloc de notas.

**Ayuda oficial de Obsidian**, https://help.obsidian.md

- La documentación de la aplicación. Se enlaza, no se copia: no declara licencia.

## Por qué no están en la guía

La guía está pensada para alguien que no escribe código, en Windows, con planes gratuitos. Estos recursos exigen otro sistema, mueven datos fuera del PC o cambian demasiado rápido para una persona que no los puede mantener. Si alguno se vuelve útil para ese público, entra a la guía con su señal, sus pasos sin instalar nada raro y su aviso de datos, como las herramientas de `guia/6-herramientas-opcionales.md`.
