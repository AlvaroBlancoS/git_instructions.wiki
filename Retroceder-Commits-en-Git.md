## Introducción
En Git, retroceder un commit significa deshacer uno o varios commits realizados. La forma de hacerlo depende de si ya has subido los cambios al repositorio remoto (push) o no.
Existen varias herramientas principales:

* **git reset** → modifica el historial local
* **git revert** → crea un commit que deshace los cambios
* **git log** → ver historial de commits

## 1️⃣ Antes de hacer push
Si no has hecho push, puedes modificar el historial local sin afectar a otros.
a. Retroceder el último commit pero mantener los cambios 
``` Bash
git reset --soft HEAD~1
```
* _HEAD~1_ retrocede 1 commit
* Los cambios se mantienen como cambios pendientes (staged) para volver a hacer commit si quieres

b. Retroceder el último commit y descartar cambios
``` Bash
git reset --hard HEAD~1
```
* El commit se borra y los cambios desaparecen de tu carpeta de trabajo
* ⚠️ Precaución: los cambios se pierden definitivamente (usa git reflog si quieres recuperarlos).

c. Retroceder varios commits
``` Bash
git reset --hard HEAD~3
```
* Retrocede 3 commits y descarta los cambios correspondientes.
* _HEAD~N_ retrocede N commits

## 2️⃣ Después de hacer push

Si ya hiciste push, el commit está en el repositorio remoto. No se recomienda borrarlo directamente si otros trabajan en la rama.

a) Forma segura: Revertir commit
``` Bash
git revert <commit_id>
```
* Crea un nuevo commit que deshace los cambios del commit indicado.
* Ideal cuando otros ya han descargado tu repositorio.
* No altera el historial remoto.
Ejemplo:
``` Bash
git revert a1b2c3d4
```
*  Esto genera un nuevo commit que cancela los cambios de **a1b2c3d4**

b) Forma peligrosa: **Reset + Force Push**
Si realmente quieres borrar el commit del remoto (no recomendado si otros trabajan en el repositorio):

``` Bash
git reset --hard HEAD~1
```
``` Bash
git push origin main --force
```
* _--force_ reemplaza el historial remoto con tu historial local.
* Puede causar problemas si otros ya descargaron esos commits.
* ⚠️ **Solo usar si eres el único trabajando en la rama o tienes acuerdo con tu equipo.**

## 3️⃣ Ver historial de commits
Antes de retroceder, siempre es recomendable revisar el historial:
``` Bash
git log --oneline
```
Ejemplo de salida
``` Bash
a1b2c3d4 Añadido README
e5f6g7h8 Arreglado bug
i9j0k1l2 Primer commit
```
* Copia el **commit_id** que quieras revertir si vas a usar **git revert**

Os dejo [opciones útiles](https://github.com/AlvaroBlancoS/git_instructions/wiki/Gu%C3%ADa-de-%60git-log%60-%E2%80%90%E2%80%90-Opciones-%C3%BAtiles) de git log.

## 4️⃣ Resumen rápido de comandos
# Resumen rápido de comandos para retroceder commits en Git

| Situación                        | Comando recomendado                                      | Efecto                                   |
|---------------------------------|---------------------------------------------------------|-----------------------------------------|
| Antes de push, mantener cambios | `git reset --soft HEAD~1`                               | Borra commit, deja cambios staged       |
| Antes de push, descartar cambios| `git reset --hard HEAD~1`                               | Borra commit y cambios                   |
| Después de push, seguro          | `git revert <commit_id>`                                | Crea commit que deshace el anterior     |
| Después de push, forzar          | `git reset --hard HEAD~1 && git push --force`           | Borra commit remoto (peligroso)         |

## Notas

- ⚠️ `--hard` elimina los cambios de la carpeta de trabajo, asegúrate de no perder trabajo importante.  
- `git revert` es la opción más segura cuando ya se ha hecho push a un remoto.  
- Para ver los commits antes de revertir o resetear, utiliza:  

## 5️⃣ Diagrama de flujo
``` Plain text
           ┌───────────────────────────┐
           │  ¿Has hecho push?        │
           └─────────────┬────────────┘
                         │
          ┌──────────────┴──────────────┐
          │                             │
        NO push                        SÍ push
          │                             │
 ┌────────┴─────────┐         ┌─────────┴─────────┐
 │ Último commit    │         │ Quieres eliminar  │
 │ mantener cambios │         │ historial remoto? │
 └────────┬─────────┘         └─────────┬─────────┘
          │                             │
  git reset --soft HEAD~1          ┌─────┴─────┐
          │                        │           │
  Mantiene cambios staged      NO revert     SÍ force push
          │                        │           │
  Listo para nuevo commit   git revert <id>   git reset --hard HEAD~1
                                        │           git push --force
                               Crea commit que cancela anterior
```
