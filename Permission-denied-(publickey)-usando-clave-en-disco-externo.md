# Solución: Permission denied (publickey) usando clave en disco externo

## Contexto

Escenario típico en entorno de empresa:

-   Portátil corporativo (configuración restringida)
-   Clave SSH personal fuera del sistema
-   Ubicación personalizada:

```{=html}
<!-- -->
```
    D:/MiGitHub/ssh/github_ed25519

------------------------------------------------------------------------

## Problema

Al ejecutar:

``` bash
git push
```

aparece:

    git@github.com: Permission denied (publickey)
    fatal: Could not read from remote repository.

------------------------------------------------------------------------

## Causa

Aunque la clave SSH es válida, Git:

-   ❌ No está usando tu clave personal
-   ❌ Intenta usar la clave del sistema (empresa)
-   ❌ O no usa ninguna clave

------------------------------------------------------------------------

## Comprobación

Verifica que tu clave funciona:

``` bash
ssh -T git@github.com
```

Resultado correcto:

    Hi USERNAME! You've successfully authenticated

Si esto funciona → la clave es válida ✅

------------------------------------------------------------------------

## Solución (IMPORTANTE)

Forzar el uso de tu clave SOLO en ese repositorio:

``` bash
git config core.sshCommand "ssh -i /d/MiGitHub/ssh/github_ed25519"
```

------------------------------------------------------------------------

## Verificar configuración

``` bash
git config --get core.sshCommand
```

Debe mostrar:

    ssh -i /d/MiGitHub/ssh/github_ed25519

------------------------------------------------------------------------

## Probar de nuevo

``` bash
git push
```

------------------------------------------------------------------------

## Debug (opcional)

Para ver qué clave usa Git:

``` bash
GIT_SSH_COMMAND="ssh -v -i /d/MiGitHub/ssh/github_ed25519" git push
```

Buscar:

    Offering public key: /d/MiGitHub/ssh/github_ed25519

------------------------------------------------------------------------

## Ventajas de este enfoque

-   No modifica configuración global
-   No interfiere con entorno de empresa
-   Funciona por repositorio
-   Total control desde tu disco personal

------------------------------------------------------------------------

## Estructura recomendada

    D:/MiGitHub/
        ssh/
            github_ed25519
            github_ed25519.pub
        proyectos/
            repo/

------------------------------------------------------------------------

## Resumen

  Problema                 Solución
  ------------------------ ----------------------------
  Git no usa tu clave      Forzar con core.sshCommand
  Entorno restringido      Configuración local
  Clave en disco externo   Ruta absoluta en comando

------------------------------------------------------------------------

## Nota

Este método es ideal para trabajar con repositorios personales en
equipos corporativos sin modificar configuraciones del sistema.
