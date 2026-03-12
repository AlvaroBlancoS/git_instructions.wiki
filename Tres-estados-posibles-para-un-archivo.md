## 🔹 Introducción

En Git, cuando haces cambios en tu proyecto, hay tres estados posibles para un archivo:

1. **Untracked / Modified** → Cambios que acabas de hacer pero Git aún no sabe qué hacer con ellos.

2. **Staged → Cambios** que has marcado para incluir en el próximo commit.

3. **Committed → Cambios** que ya están guardados en el historial de Git.

La área de staging (o “index”) es como un buzón temporal donde Git guarda los cambios que quieres que formen parte del próximo commit.

## 🔹 Ejemplo práctico
1. Modificas un archivo
``` Bash
echo "Hola Git" >> README.md
```
2. Verifica el estado:
 ``` Bash
git status
```
Salida típica:
``` Bash
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  modified: README.md
```
* Esto significa que el archivo ha cambiado, pero todavía no está en staging.
3. Añades el archivo al staging:
``` Bash
Changes not staged for commit:
git add README.md
```
4. Verifica nuevamente:
``` Bash
git status
```
Salida:
``` Bash
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
  modified: README.md
```
* Ahora el archivo está en staging, listo para el próximo commit
5. Haces el commit
``` Bash
Changes to be committed:
git commit -m "Agrego saludo a README"
```
 * Ahora los cambios están **committed** y forman parte del hisotrial de Git
## 🔹 Analogía rápida
* Working directory → tu escritorio, donde trabajas y modificas archivos.
* Staging area → bandeja de salida, eliges qué documentos vas a enviar.
* Repository (commit) → archivo final guardado en la biblioteca de tu historial Git.

## 🔹 Diagrama de flujo: Working Directory -> Staging -> Commit

``` Plaint text
      ┌───────────────────────────┐
      │   Working Directory       │
      │   (archivos modificados)  │
      └─────────────┬────────────┘
                    │ git add <archivo>
                    ▼
      ┌───────────────────────────┐
      │      Staging Area         │
      │ (cambios preparados para │
      │       el commit)          │
      └─────────────┬────────────┘
                    │ git commit -m "mensaje"
                    ▼
      ┌───────────────────────────┐
      │        Repository         │
      │ (historial de commits)    │
      └───────────────────────────┘
```

