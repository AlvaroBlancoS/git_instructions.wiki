## 🔹 Introducción

## 1️⃣ Ver todos los stashes guardados
```Bash
git stash list
```
Aunque no pusiste un mensaje, verá algo así:
```Bash
stash@{0}: WIP on feature/login: 123abc Añadir validación
stash@{1}: WIP on main: 456def Cambios en estilos
```
* **WIP** significa Work In Progress (trabajo en progreso).
* Lo que aparece después (**feature/login** o **main**) es la rama donde hiciste el stash.
* Los números (**stash@{0}**, **stash@{1}**) siguen siendo la manera de referenciarlos.

## 2️⃣ Ver el contenido de un stash

Si quieres ver exactamente qué cambios guardaste:
```Bash
git stash show -p stash@{0}
```
* Esto muestra el **diff** de ese stash.
* Cambia **o** por el número del stash que quieras revisar.

## 3️⃣ Recuperar un stash
Para aplicar los cambios de un stash:
```Bash
git stash apply stash@{0}
```
O si quieres aplicarlo y borrarlo de la lista:
```Bash
git stash pop stash@{0}
```
## 4️⃣ Crear un stash
a. Selecciona los archivos que quieres guardar temporalmente:
```Bash
git add .
```
O si quieres solo un archivo en particular, por ejemplo project.java:
```Bash
git add project.java
```
Esto mueve los cambios al staging area, es decir, listos para commit o stash.

b. Si solo escribes
```Bash
git stash
```
Git hace lo siguiente: 
1. Guarda tus cambios temporalmente (sin hacer commit).
2. Limpia tu directorio de trabajo (vuelve a dejarlo como estaba en el último commit).
3. Le asigna automáticamente un nombre como:
```Bash
stash@{0}
stash@{1}
```
* Estos números no son “aleatorios”, sino que son una pila: el **stash@{0}** siempre será el más reciente, stash@{1} el anterior, y así sucesivamente.
* Git también agrega un mensaje por defecto que indica la rama donde hiciste el stash y las primeras letras del último commit, por ejemplo:
```Bash
stash@{0}: WIP on main: 123abc Ajustes de estilo
```

### 💡 Tip: Si quieres poner un comentario en futuros stashes, usa:
```Bash
git stash push -m "Mi mensaje descriptivo"
```
Así siempre sabrás de qué se trata cada stash y no tendrás que adivinar por los números.

### 💡 Tip: profesional:
Si quieres hacer un stash solo de los archivos que están en staging y dejar otros cambios intactos, puedes usar:
```Bash
git stash push -m "Mensaje" --staged
```

Para ver el resultado:
```Bash
git stash list
```

Hay dos maneras de recuperar.
1- Si solo tiene un stash que ha sido almacenado temporalmente, el siguiente comando es:
```Bash
git stash pop
```

2- Ahora vamos a imaginar que tiene dos de stash
```Bash
stash@{0}: On mi-rama: cambios-angular
stash@{1}: On mi-rama: ejemplo
```
y solo quieres recuperar stash@{1}:
```Bash
git stash pop stash@{1}
```

Una vez recuperado, elimina de la lista de stash si se aplica correctamente

Sin embargo, si un día queremos recuperar la lista pero NO eliminarlo. El comando es:
```Bash
git stash apply stash@{1}
```

