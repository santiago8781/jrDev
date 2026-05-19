# Ejercicios — Sesión 07: Git Internals

> **Recordatorio:** esto expande lo que ya vimos sobre Git (fork, PRs, branches, code review). Si algo te suena familiar, bien — la práctica lo solidifica.

---

## Ejercicio 1: Explorar .git

En este mismo repo (`01-foundations`):

1. Listar el contenido de `.git/`:
   ```bash
   ls -la .git/
   ```
   Identificar: `HEAD`, `config`, `index`, `objects/`, `refs/`.

2. Ver a qué apunta `HEAD`:
   ```bash
   cat .git/HEAD
   ```
   ¿Qué branch está activo?

3. Ver el SHA del commit más reciente del branch actual:
   ```bash
   cat .git/refs/heads/main
   ```

4. Inspeccionar ese commit:
   ```bash
   git cat-file -p $(cat .git/refs/heads/main)
   ```
   ¿Qué campos tiene? Identificar: tree, parent, author, committer, mensaje.

5. Inspeccionar el tree al que apunta ese commit:
   ```bash
   git cat-file -p <SHA-DEL-TREE>
   ```
   ¿Qué archivos aparecen?

Anotar en `respuestas.md` los outputs de cada paso.

---

## Ejercicio 2: El staging area

Crear un repo de práctica nuevo:

```bash
mkdir /tmp/git-practica
cd /tmp/git-practica
git init
```

1. Crear un archivo y ver los estados:
   ```bash
   echo "primera línea" > archivo.txt
   git status
   ```
   ¿En qué zona está el archivo?

2. Agregar al staging:
   ```bash
   git add archivo.txt
   git status
   git diff --staged
   ```

3. Modificar el archivo sin commitearlo:
   ```bash
   echo "segunda línea" >> archivo.txt
   git status
   git diff
   git diff --staged
   ```
   ¿Cuántas versiones del archivo existen ahora? Explicar la diferencia entre `git diff` y `git diff --staged`.

4. Hacer el commit y ver el objeto creado:
   ```bash
   git commit -m "primer commit"
   git log --oneline
   ```

---

## Ejercicio 3: Rebase interactivo

Crear un escenario de práctica:

```bash
cd /tmp/git-practica

# Crear 4 commits pequeños
echo "feature" > feature.txt
git add feature.txt
git commit -m "feat: agrega feature"

echo "fix typo" >> feature.txt
git add feature.txt
git commit -m "fixtypo"

echo "more" >> feature.txt
git add feature.txt
git commit -m "wip"

echo "done" >> feature.txt
git add feature.txt
git commit -m "done finally"
```

Usar rebase interactivo para convertir los 4 commits en 1 limpio:

```bash
git rebase -i HEAD~4
```

Objetivo: dejar solo un commit con el mensaje `feat: implementa feature completa`.
- Usar `pick` para el primero
- Usar `squash` (o `fixup`) para los otros tres

¿Cuántos commits quedan después? ¿Cambió el SHA del primer commit?

---

## Ejercicio 4: git bisect

Este ejercicio simula encontrar un bug introducido en algún commit.

```bash
cd /tmp/git-practica

# Crear historial con un "bug"
echo "version 1" > app.txt && git add . && git commit -m "v1: ok"
echo "version 2" > app.txt && git add . && git commit -m "v2: ok"
echo "BUG AQUI" > app.txt && git add . && git commit -m "v3: bug introducido"
echo "version 4" > app.txt && git add . && git commit -m "v4: ok pero bug persiste"
echo "version 5" > app.txt && git add . && git commit -m "v5: ok pero bug persiste"
```

Encontrar el commit que introdujo el bug:

```bash
git bisect start
git bisect bad                          # el commit actual está mal
git bisect good HEAD~4                  # el commit v1 estaba bien

# Git hace checkout de un commit intermedio
# Verificar si el bug existe:
cat app.txt                             # ¿dice "BUG AQUI"?
git bisect good   # o git bisect bad según lo que veas

# Continuar hasta que bisect identifique el commit exacto
git bisect reset
```

¿Qué commit identificó bisect como el culpable?

---

## Ejercicio 5: Stash y cherry-pick

```bash
cd /tmp/git-practica
git checkout -b feature-nueva

# Empezar a trabajar
echo "trabajo en progreso" > wip.txt
git add wip.txt
```

Escenario: te piden hacer un fix urgente en main mientras tenés trabajo sin terminar.

1. Guardar el trabajo actual:
   ```bash
   git stash push -m "WIP: nueva feature"
   git stash list
   ```

2. Volver a main y hacer el fix:
   ```bash
   git checkout main
   echo "fix urgente" > fix.txt
   git add fix.txt
   git commit -m "fix: corrige error critico"
   ```

3. Volver a la feature y recuperar el trabajo:
   ```bash
   git checkout feature-nueva
   git stash pop
   git status
   ```

4. Traer el fix a la rama de feature con cherry-pick:
   ```bash
   git log main --oneline -3
   git cherry-pick <SHA-del-fix>
   git log --oneline
   ```

---

## Ejercicio 6: reflog — recuperar lo "perdido"

```bash
cd /tmp/git-practica

echo "importante" > importante.txt
git add importante.txt
git commit -m "commit importante"

# Simular un error: reset hard
git reset --hard HEAD~1
```

¿El archivo `importante.txt` desapareció? Recuperarlo con reflog:

```bash
git reflog
# Buscar el commit que tenía el archivo
git checkout <SHA-del-commit-perdido>
# O:
git reset --hard <SHA>
```

Anotar qué encontraste en el reflog y cómo recuperaste el commit.

---

## Entrega

`respuestas.md` con:
- Outputs clave de cada ejercicio
- Respuestas a las preguntas
- ¿Qué comando de Git entendiste diferente después de estos ejercicios?

PR con rama `feat/JRDEV-NNN-sesion-07-git-internals`.
