# Ver todas las ramas locales

``` bash
git branch
```

# Ver todas las ramas (locales y remotas)

``` bash
git branch -a
```

# Ver las ramas ordenadas por uso reciente

Git guarda la referencia de cuándo estuvo apuntando `HEAD` a cada rama.
Puedes verlas con:

``` bash
git reflog
```

o más específicamente:

``` bash
git reflog --decorate
```

# Mostrar ramas ordenadas por la fecha del último commit

``` bash
git for-each-ref --sort=-committerdate refs/heads/ \
  --format='%(committerdate:relative) %(refname:short)'
```

Ejemplo de salida:

``` text
2 hours ago feature/login
1 day ago bugfix/api-error
3 days ago develop
1 week ago main
```

# Ver la rama en la que estabas antes

``` bash
git checkout -
```

o

``` bash
git switch -
```

Esto alterna entre la rama actual y la última rama usada.

Si lo que buscas es "¿qué ramas he ido usando durante los últimos
días?", el comando más útil suele ser:

``` bash
git reflog
```

porque muestra todos los cambios de rama (`checkout`, `switch`, `merge`,
`pull`, etc.) realizados en tu repositorio local.

------------------------------------------------------------------------

# Nota sobre la tecla `q`

Si estabas viendo la salida de un comando como `git reflog`, `git log` o
`git branch -a` dentro del visor `less`, la tecla:

``` text
q
```

sirve para salir del visor y volver a la terminal.

# --list
Si aparece una lista larga que no sabes dónde encontrar, la solución es usar --list. Por ejemplo:
``` bash
git branch --list '*global*'
```
