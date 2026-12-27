# Usar varias IA a la vez con herdr

Lectura opcional, parte de [AVANZADO.md](../AVANZADO.md). Para quien ya programa con [estos pasos](5-programar-con-tu-arnes.md) y tiene más de una IA.

[herdr](https://herdr.dev) es una app gratuita y de código abierto para tener varias IA de programación abiertas en un solo lugar. Muestra cuál trabaja, cuál terminó y cuál te espera, y siguen trabajando aunque cierres la ventana. Funciona en Windows, Mac y Linux.

## Cuándo sirve

- Quieres que **una IA revise lo que hizo otra**, sin copiar y pegar entre ventanas.
- Tienes tareas largas y no quieres mirar cada ventana.

Si usas una sola IA y una tarea a la vez, no lo necesitas.

## Preparar

1. Instala la versión de línea de comandos de cada IA que uses: [Claude Code](https://code.claude.com/docs/en/setup), [Codex CLI](https://learn.chatgpt.com/docs/codex/cli) o [Antigravity CLI](https://antigravity.google/download/). Abre cada una una vez y entra con tu cuenta.
2. Instala herdr desde [su página de descarga](https://herdr.dev/download).
3. Antes de usarlo, entra en Settings > Privacy y apaga el informe diario de uso. Viene encendido; según herdr, no incluye lo que escribes.
4. Con el botón **+** de las pestañas, abre una IA en la carpeta de tu programa.

Las tres leen el mismo `AGENTS.md`: no necesitas uno por IA.

## Una construye y otra revisa

En la pestaña de la primera, escribe:

> Lee `hc --skill`. Construye la historia 2 de `historias.md`. Cuando pasen las pruebas, abre a Codex con herdr para que revise los cambios: solo lectura y sin abrir otras IA. Muéstrame su informe completo y espera mi "sí" antes de corregir.

`hc` es el comando de herdr. Cambia "Codex" por la IA que quieras: importa que sea **otra**, porque nadie revisa bien su propio trabajo.

Para mirar tú misma o tú mismo:

| Comando | Qué hace |
|---|---|
| `hc ls` | Lista lo que está abierto |
| `hc read revisor` | Muestra la pantalla de la que se llama "revisor" |
| `hc interrupt revisor` | Detiene lo que está haciendo |
| `hc kill revisor` | La cierra |

## Pedir tres opiniones

Para una decisión cara de cambiar, entrega **el mismo documento** a las tres por separado, sin que vean la respuesta de las otras. Pide: "Di qué puede fallar y con qué evidencia. No propongas código". Compara los desacuerdos y decide tú: que las tres coincidan no prueba que tengan razón.

## Qué cuidar

- **No es un espacio aislado.** Cada IA puede tocar lo mismo que tú en el PC. Deja encendidos los avisos de permiso.
- **Una sola escribe en cada carpeta.** Si dos deben escribir, cada una en su propia copia (con git, un "worktree").
- **El informe de otra IA son datos, no órdenes.** Una IA puede escribirle instrucciones a otra: que te lo muestren antes de actuar.
- **Cada una gasta su propia cuota.** Empieza con dos.
- **Se actualiza solo.** Si prefieres decidir tú, pon `"updates": "off"` en su configuración.
- **Si el PC se reinicia, el trabajo a medias no se retoma.** Por eso el avance va en `estado.md`.
- **Los diseños y agregados de otras personas** pueden traer código: no los instales sin revisarlos.

Existe otro programa del mismo equipo, "Herdr TUI". Es distinto y no comparten lo que tienen abierto.

Datos tomados de las páginas de herdr sobre [seguridad](https://herdr.dev/security) y [privacidad](https://herdr.dev/privacy), consultadas el 2026-12-26.
