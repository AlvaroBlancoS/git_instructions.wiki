## 1. Historial básico

### Historial completo

``` bash
git log
```

### Historial resumido en una línea

``` bash
git log --oneline
```

### Historial con gráfico de ramas

``` bash
git log --graph --oneline --all
```

------------------------------------------------------------------------

## 2. Ver archivos modificados en los commits

### Mostrar archivos modificados y su estado

``` bash
git log --name-status
```

Estados: - **M** → Modificado - **A** → Añadido - **D** → Eliminado

### Mostrar solo nombres de archivos modificados

``` bash
git log --name-only
```

### Ver cambios completos (diff)

``` bash
git log -p
```

------------------------------------------------------------------------

## 3. Filtrar commits por autor

``` bash
git log --author="Nombre"
```

Ejemplo:

``` bash
git log --author="Juan"
```

También funciona con email:

``` bash
git log --author="juan@email.com"
```

------------------------------------------------------------------------

## 4. Buscar commits por mensaje

Buscar texto dentro del mensaje del commit:

``` bash
git log --grep="login"
```

------------------------------------------------------------------------

## 5. Filtrar commits por fecha

Commits después de una fecha:

``` bash
git log --since="2025-01-01"
```

Commits antes de una fecha:

``` bash
git log --until="2025-02-01"
```

Formato natural:

``` bash
git log --since="2 weeks ago"
```

------------------------------------------------------------------------

## 6. Limitar número de commits

Mostrar solo los últimos commits:

``` bash
git log -n 5
```

o

``` bash
git log --max-count=5
```

------------------------------------------------------------------------

## 7. Ver commits de un archivo o carpeta

Ver commits de una carpeta:

``` bash
git log -- src/
```

Ver commits de un archivo:

``` bash
git log -- app.js
```

Mostrar además los cambios:

``` bash
git log --name-status -- src/
```

------------------------------------------------------------------------

## 8. Buscar cambios en código específico

Buscar commits donde apareció o cambió un texto:

``` bash
git log -S "loginUser"
```

------------------------------------------------------------------------

## 9. Ver commits entre dos commits

``` bash
git log commit1..commit2
```

Ejemplo:

``` bash
git log a3f5c21..f45b8aa
```

------------------------------------------------------------------------

## 10. Ver commits de una rama

``` bash
git log main
```

``` bash
git log feature-login
```

------------------------------------------------------------------------

## 11. Formato personalizado

``` bash
git log --pretty=format:"%h - %an, %ar : %s"
```

Significado:

-   **%h** → hash corto
-   **%an** → autor
-   **%ar** → fecha relativa
-   **%s** → mensaje del commit

------------------------------------------------------------------------

# Comandos más usados en la práctica

``` bash
git log --oneline --graph --decorate --all
```

``` bash
git log -p
```

``` bash
git log --author="nombre"
```

``` bash
git log --name-status
```

------------------------------------------------------------------------

# Consejo

Muchos desarrolladores crean un alias para ver el historial de forma más
visual:

``` bash
git config --global alias.lg "log --oneline --graph --decorate --all"
```

Luego solo escribes:

``` bash
git lg
```
