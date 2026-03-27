# Solución al error: SSH key marcada como **read-only** en GitHub

## Problema

Al ejecutar:

``` bash
git push
```

aparece el error:

    ERROR: The key you are authenticating with has been marked as read only.
    fatal: Could not read from remote repository.

Esto significa que la conexión SSH funciona, pero **la clave solo tiene
permisos de lectura**.

------------------------------------------------------------------------

# Comprobación de la conexión SSH

Para verificar que la autenticación funciona:

``` bash
ssh -T git@github.com
```

Resultado esperado:

    Hi USERNAME! You've successfully authenticated, but GitHub does not provide shell access.

Este mensaje es **correcto** y significa que la autenticación SSH
funciona.

------------------------------------------------------------------------

# Por qué ocurre este error

En GitHub existen dos tipos de claves SSH:

## 1. Deploy Keys

Se configuran en:

    Repository → Settings → Deploy Keys

Características:

-   Normalmente **solo lectura**
-   Usadas para servidores o CI/CD
-   No permiten `git push`

------------------------------------------------------------------------

## 2. User SSH Keys (las correctas para desarrollo)

Se configuran en:

    User Settings → SSH and GPG Keys

Características:

-   Asociadas a tu cuenta
-   Permiten **push, pull y clone**
-   Son las recomendadas para desarrollo personal

------------------------------------------------------------------------

# Solución

## Opción 1 -- Activar escritura en Deploy Key

1.  Ir al repositorio en GitHub
2.  Abrir:

```{=html}
<!-- -->
```
    Settings → Deploy Keys

3.  Editar la clave
4.  Activar:

```{=html}
<!-- -->
```
    Allow write access

------------------------------------------------------------------------

## Opción 2 -- Añadir la clave como User SSH Key (recomendado)

1.  Copiar la clave pública:

``` bash
cat /d/MiGitHub/ssh/github_ed25519.pub
```

2.  Ir a GitHub

3.  Abrir:

```{=html}
<!-- -->
```
    Settings → SSH and GPG Keys

4.  Pulsar:

```{=html}
<!-- -->
```
    New SSH Key

5.  Pegar la clave

------------------------------------------------------------------------

# Estructura recomendada para claves personales

Ejemplo usado en este caso:

    D:/MiGitHub/
        ssh/
            github_ed25519
            github_ed25519.pub

Esto permite:

-   Mantener las claves fuera del sistema del portátil de empresa
-   Guardar configuraciones personales separadas
-   Usar el disco personal como espacio de trabajo

------------------------------------------------------------------------

# Comandos útiles

### Ver claves cargadas

``` bash
ssh-add -l
```

### Añadir una clave manualmente

``` bash
ssh-add /d/MiGitHub/ssh/github_ed25519
```

### Probar conexión

``` bash
ssh -T git@github.com
```

### Ver repositorio remoto

``` bash
git remote -v
```

------------------------------------------------------------------------

# Resumen

| Problema \| Estado \|

\|--------\|--------\| SSH conexión \| Funciona \| \| Clave cargada \|
Correcta \| \| Permiso push \| Bloqueado (read-only) \|

La solución es **usar una clave SSH asociada a tu usuario o permitir
escritura en Deploy Key**.
