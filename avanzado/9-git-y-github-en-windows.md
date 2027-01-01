# Git y GitHub en Windows, paso a paso

Lectura opcional, parte de [AVANZADO.md](../AVANZADO.md).

¿Prefieres que una IA te lleve de la mano? [Crea el equipo de git](7-crear-equipos.md): te guía por estos pasos, de a uno.

- **Git** guarda versiones de una carpeta en tu PC: puedes volver atrás.
- **GitHub** guarda una copia en internet: no pierdes el trabajo si el PC falla.

| Tu caso | Camino |
|---|---|
| No quieres escribir comandos | **A. GitHub Desktop** |
| Programas, o quieres que la IA use git por ti | **B. Línea de comandos** |

## 1. Tu cuenta, para los dos caminos

En [github.com](https://github.com), crea la cuenta y entra en tu foto > **Settings**:

1. **Password and authentication:** activa la verificación en dos pasos con una app de códigos. **Descarga los códigos de recuperación** y guárdalos fuera del PC: sin ellos puedes perder la cuenta.
2. **Emails:** marca **Keep my email addresses private** y **Block command line pushes that expose my email**. Copia la dirección que termina en `@users.noreply.github.com`: la usarás en vez de tu correo.
3. **Code security:** deja encendida **Push protection for yourself**. Frena algunas claves antes de que lleguen a un espacio público.

## 2. Qué no se sube nunca

- Contraseñas, claves y archivos `.env`.
- Datos de personas: nombres, documentos, teléfonos, casos.
- Tu arnés, si trae algo de lo anterior. Si lo subes, siempre **privado**.

Privado no es secreto: si una clave se sube, dala por perdida y cámbiala.

Crea un archivo `.gitignore` en la carpeta, con lo que git debe pasar por alto:

```
.env
*.key
*.pem
privado/
node_modules/
.venv/
```

Solo sirve para archivos que **aún no** se guardaron. No uses git en una carpeta dentro de OneDrive: los dos intentan sincronizar lo mismo y pueden dañarla.

## Camino A. GitHub Desktop

La app está en inglés.

1. Instálala desde [desktop.github.com](https://desktop.github.com).
2. **File > Options > Accounts > Sign in**: se abre el navegador y vuelves a la app.
3. **File > Options > Git**: pon tu nombre y la dirección `noreply`.
4. **File > Add local repository** y elige tu carpeta. Si dice que no es un repositorio, usa el enlace que ofrece crearlo.
5. Mira la lista de **Changes**. Si hay algo que no debe subir, agrégalo a `.gitignore` antes de seguir.
6. Escribe un resumen y pulsa **Commit to main**. Eso guarda una versión en tu PC.
7. **Publish repository**, con **Keep this code private** marcado.

**Cada día:** cambias algo > Changes > resumen > Commit > **Push origin**.

**Volver atrás:** pestaña **History**, clic derecho en la versión > **Revert changes in commit**. Crea una versión nueva que deshace esa, sin borrar nada.

## Camino B. Línea de comandos

Abre PowerShell. Puedes pedirle a tu IA que te acompañe: "Guíame con el camino B de avanzado/9. Un paso a la vez, dime qué hace cada comando y espera mi sí".

**Instalar:**

```powershell
winget install --id Git.Git -e
winget install --id GitHub.cli -e
winget install --id Gitleaks.Gitleaks -e
```

Cierra y vuelve a abrir PowerShell. `gitleaks` busca claves antes de guardar.

**Configurar, una sola vez.** Cambia los dos datos por los tuyos:

```powershell
git config --global user.name "tu-usuario"
git config --global user.email "123456+tu-usuario@users.noreply.github.com"
git config --global init.defaultBranch main
gh auth login --web --git-protocol https
gh auth setup-git
```

Entras por el navegador, así que no tienes que crear ni pegar una clave. No le des esa clave a la IA ni la escribas en un archivo.

**Primera carpeta:**

```powershell
cd C:\ruta\de\tu\proyecto
git init
git status
```

Lee la lista. Si hay algo privado, va a `.gitignore`. Después **pon el freno para claves**: crea el archivo `.git\hooks\pre-commit`, sin extensión, con esto:

```sh
#!/bin/sh
gitleaks git --pre-commit --staged --redact --no-banner || {
  echo "GUARDADO DETENIDO: parece haber una clave."
  exit 1
}
```

Se pone en cada carpeta: no se copia con el proyecto. Luego:

```powershell
git add .
git commit -m "Primera version"
gh repo create mi-proyecto --private --source . --push
```

**Cada día:** `git status`, `git add .`, `git commit -m "qué cambió"`, `git push`.

**Volver atrás:**

| Quiero | Comando |
|---|---|
| Descartar lo que no guardé en un archivo | `git restore archivo` (se pierde ese cambio) |
| Deshacer la última versión guardada | `git revert HEAD` |
| Ver las versiones | `git log --oneline` |

Que la IA no use sin tu "sí": `push`, `push --force`, `reset --hard`, `clean`, ni `--no-verify`, que se salta el freno.

## Comprobar que quedó bien

1. En GitHub, tu proyecto dice **Private**.
2. En la lista de archivos no hay nada de la sección 2.
3. Tu correo real no aparece: `git log -1 --format=%ae` muestra la dirección `noreply`.
4. Haz un cambio de prueba, guárdalo y deshazlo.
5. En el camino B, prueba el freno con una clave **inventada**: el guardado tiene que detenerse.

## Si subiste una clave o un dato privado

1. **Cambia la clave ahora** en el servicio donde se usa. Borrar el archivo no basta: sigue en las versiones anteriores.
2. Si el proyecto era público, ponlo en privado.
3. Si eran datos de personas, avisa a quien corresponda en tu trabajo.
4. Para limpiar la historia, sigue [la guía de GitHub](https://docs.github.com/es/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository) con ayuda de alguien que sepa.

Fuentes: documentación de GitHub, consultada el 2026-12-27: [correo privado](https://docs.github.com/es/account-and-profile/how-tos/email-preferences/setting-your-commit-email-address), [verificación en dos pasos](https://docs.github.com/es/authentication/securing-your-account-with-two-factor-authentication-2fa/configuring-two-factor-authentication) y [GitHub Desktop](https://docs.github.com/es/desktop/overview/creating-your-first-repository-using-github-desktop).
