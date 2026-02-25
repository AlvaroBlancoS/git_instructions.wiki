# 📚 Recuperar Cambios y Commits en Git

## 1️⃣ Conceptos básicos

### 🔹 ¿Qué es HEAD?

HEAD es un puntero al commit actual en el que estás trabajando.

### 🔹 ¿Qué es un commit hash?

Es el identificador único de un commit.

Ejemplo: 072304e325758180d0ade0cf5348e6dc5e125312

Se obtiene con: git log

------------------------------------------------------------------------

## 2️⃣ Ver historial

### 🔹 Ver todos los commits

git log

### 🔹 Ver commits de una carpeta específica

git log -- carpeta/

### 🔹 Ver historial compacto

git log --oneline

------------------------------------------------------------------------

## 3️⃣ Recuperar archivos o carpetas de un commit anterior

### ✅ Caso 1: Recuperar una carpeta desde un commit específico

git checkout HASH -- carpeta/

Ejemplo: git checkout 072304e3 -- src/

O con Git moderno: git restore --source=072304e3 src/

Esto NO cambia de rama. Solo trae los archivos de ese commit a tu
directorio actual.

------------------------------------------------------------------------

### ✅ Caso 2: Recuperar cambios locales no confirmados

git checkout HEAD -- carpeta/

O: git restore carpeta/

Vuelve al estado del último commit actual.

------------------------------------------------------------------------

## 4️⃣ Usar el reflog para recuperar commits "perdidos"

### 🔹 ¿Qué es el reflog?

Es un historial interno donde Git guarda movimientos de HEAD.

Verlo: git reflog

Ejemplo de salida: 072304e HEAD@{2}: commit: new update a43bd21
HEAD@{1}: reset: moving to HEAD\~1

### 🔹 Recuperar usando reflog

Si ves HEAD@{2} puedes hacer:

git checkout HEAD@{2} -- carpeta/

IMPORTANTE: HEAD@{} usa un número, NO un hash.

Incorrecto: git checkout HEAD@{072304e}

Correcto: git checkout HEAD@{2}

------------------------------------------------------------------------

## 5️⃣ Volver TODO el repositorio a un commit anterior

⚠️ CUIDADO: Esto elimina cambios posteriores.

git reset --hard HASH

Ejemplo: git reset --hard 072304e3

------------------------------------------------------------------------

## 6️⃣ Resumen rápido

  Objetivo                         Comando
  -------------------------------- -------------------------------
  Ver commits                      git log
  Ver historial carpeta            git log -- carpeta/
  Recuperar carpeta de un commit   git checkout HASH -- carpeta/
  Recuperar usando reflog          git checkout HEAD@{n}
  Deshacer cambios locales         git restore carpeta/
  Volver todo el repo atrás        git reset --hard HASH

------------------------------------------------------------------------

## 🎯 Regla mental importante

-   HEAD → commit actual\
-   HASH → commit específico\
-   HEAD@{n} → movimiento anterior de HEAD (reflog)\
-   checkout HASH -- archivo → traer archivos del pasado sin cambiar de
    rama
