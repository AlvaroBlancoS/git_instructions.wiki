Guía rápida para **deshacer commits en Git antes de hacer `push`**.\
Esto es seguro porque los cambios aún no se han enviado al repositorio
remoto.

------------------------------------------------------------------------

# 1. Ver los commits recientes

Antes de deshacer algo, revisa el historial.

``` bash
git log --oneline
```

Os dejo [opciones útiles](https://github.com/AlvaroBlancoS/git_instructions/wiki/Gu%C3%ADa-de-%60git-log%60-%E2%80%90%E2%80%90-Opciones-%C3%BAtiles) de git log.

Ejemplo:

``` bash
a3f5d21 Fix login bug
9c12ab4 Add login page
```

Esto permite identificar cuántos commits quieres deshacer.

------------------------------------------------------------------------

# 2. Deshacer el último commit manteniendo los cambios en staging

El commit se elimina pero los cambios permanecen listos para commit.

``` bash
git reset --soft HEAD~1
```

### Qué ocurre

-   Se elimina el último commit
-   Los archivos permanecen en **staging**
-   Puedes corregir el mensaje o añadir más cambios

Ejemplo:

``` bash
git commit -m "Mensaje incorrecto"
git reset --soft HEAD~1
git commit -m "Mensaje corregido"
```

------------------------------------------------------------------------

# 3. Deshacer el commit pero mantener los cambios sin staging

El commit se elimina pero los archivos vuelven al **working directory**.

``` bash
git reset --mixed HEAD~1
```

### Qué ocurre

-   El commit desaparece
-   Los cambios siguen en tu código
-   Necesitas ejecutar `git add` otra vez

------------------------------------------------------------------------

# 4. Deshacer commit y borrar completamente los cambios

⚠️ Este comando elimina el commit **y los cambios del código**.

``` bash
git reset --hard HEAD~1
```

### Qué ocurre

-   El commit desaparece
-   Los cambios se eliminan
-   El repositorio vuelve exactamente al commit anterior

Usar con cuidado.

------------------------------------------------------------------------

# 5. Deshacer varios commits

Puedes retroceder varios commits.

``` bash
git reset --soft HEAD~3
```

Esto elimina los **últimos 3 commits**.

------------------------------------------------------------------------

# 6. Corregir el mensaje del último commit

Si solo necesitas cambiar el mensaje:

``` bash
git commit --amend
```

Esto abre el editor para modificar el mensaje.

------------------------------------------------------------------------

# Resumen rápido

  -----------------------------------------------------------------------
  Comando                       Resultado
  ----------------------------- -----------------------------------------
  `git reset --soft HEAD~1`     Elimina commit y mantiene cambios en
                                staging

  `git reset --mixed HEAD~1`    Elimina commit y mantiene cambios sin
                                staging

  `git reset --hard HEAD~1`     Elimina commit y borra los cambios

  `git commit --amend`          Modifica el mensaje del último commit
  -----------------------------------------------------------------------

------------------------------------------------------------------------

# Recomendación

Usa normalmente:

``` bash
git reset --soft HEAD~1
```

Porque **no pierdes tus cambios** y puedes rehacer el commit
correctamente.

------------------------------------------------------------------------

Autor: Documentación personal para Wiki Git
