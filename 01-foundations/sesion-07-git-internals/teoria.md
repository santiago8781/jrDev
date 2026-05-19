# Sesión 07 — Git Internals

## Git no es magia

La mayoría de los desarrolladores usa Git como una caja negra: `add`, `commit`, `push`, y rezar. Cuando algo sale mal — un rebase que se descarriló, un push que no debería haberse hecho, un merge conflict raro — no saben qué hacer porque no entienden qué hay adentro.

Esta sesión abre la caja. Una vez que entendés cómo Git almacena datos, los comandos dejan de ser incantaciones y se vuelven herramientas con comportamiento predecible.

> **Repaso**: esto expande lo que vimos en la sesión 1 del programa (fork, PRs, code review). Ahora vamos a lo que pasa por debajo.

---

## El modelo de datos de Git

Git es un sistema de archivos content-addressable. Todo lo que guardás en Git tiene un hash SHA-1 que lo identifica. Si el contenido cambia, el hash cambia.

Git tiene cuatro tipos de objetos:

### 1. Blob
Un blob guarda el contenido de un archivo. Solo el contenido — sin nombre, sin permisos.

```bash
echo "hola mundo" | git hash-object --stdin
# 8ab686eafeb1f44702738c8b0f24f2567c36da6d
```

### 2. Tree
Un tree es como un directorio. Apunta a blobs (archivos) y otros trees (subdirectorios), guardando nombres y permisos.

```
100644 blob 8ab686... README.md
100644 blob 3f4e2c... app.py
040000 tree 9d1234... src/
```

### 3. Commit
Un commit apunta a un tree (el estado del proyecto en ese momento), al commit padre, y guarda metadata (autor, fecha, mensaje).

```
tree   9d1234...
parent a1b2c3...
author Matías Sinchi <matias@example.com> 1234567890 -0300
committer Santiago <santi@example.com> 1234567890 -0300

feat: agrega endpoint de salud
```

### 4. Tag
Un tag apunta a un commit con metadata adicional (nombre de versión, firma GPG).

---

## La carpeta .git

Todo el historial de Git vive en `.git/`:

```
.git/
├── HEAD           ← apunta al branch actual
├── config         ← configuración del repo
├── index          ← el staging area (índice)
├── objects/       ← todos los blobs, trees, commits
│   ├── 8a/
│   │   └── b686eafeb1f44702738c8b0f24f2567c36da6d
│   └── pack/      ← objetos comprimidos
└── refs/
    ├── heads/     ← branches locales
    │   └── main   ← contiene el SHA del commit más reciente de main
    └── remotes/   ← branches remotos
        └── origin/
            └── main
```

```bash
cat .git/HEAD
# ref: refs/heads/main

cat .git/refs/heads/main
# a1b2c3d4e5f6...  ← SHA del último commit de main
```

**Un branch es simplemente un archivo de texto que contiene un SHA.**

---

## El staging area (índice)

El flujo de trabajo de Git tiene tres zonas:

```
Working Directory  →  Staging Area  →  Repository
     (editar)           (git add)       (git commit)
```

- **Working directory:** los archivos que ves en el filesystem
- **Staging area:** snapshot parcial de lo que va en el próximo commit
- **Repository:** historial permanente de commits

```bash
git status              # diferencias entre las tres zonas
git diff                # working dir vs staging area
git diff --staged       # staging area vs último commit
git diff HEAD           # working dir vs último commit
```

---

## Comandos que reescriben historia

### git rebase

Rebase mueve commits de una rama a otra base, reescribiéndolos con nuevos SHAs.

```
Antes del rebase:
main:    A─B─C
feature:     └─D─E

git checkout feature
git rebase main

Después:
main:    A─B─C
feature:         └─D'─E'   ← nuevos commits (nuevo SHA)
```

```bash
git rebase main             # rebase feature sobre main
git rebase -i HEAD~3        # rebase interactivo: reordená, squash, editar los últimos 3 commits
```

**Regla de oro:** nunca hagas rebase de commits que ya están en un remote compartido. Reescribe historia que otros pueden tener.

### git rebase interactivo

```bash
git rebase -i HEAD~3
```

Abre un editor con los últimos 3 commits:
```
pick a1b2c3 feat: agrega login
pick d4e5f6 fix: typo en login
pick g7h8i9 feat: agrega logout

# Opciones:
# pick   → mantener el commit
# reword → mantener pero editar el mensaje
# edit   → pausar para editar el commit
# squash → combinar con el commit anterior
# fixup  → combinar con el anterior, descartar este mensaje
# drop   → eliminar el commit
```

Usar `squash` para combinar varios commits pequeños en uno limpio antes de un PR.

---

## git bisect — encontrar qué commit rompió algo

`bisect` hace una búsqueda binaria en el historial para encontrar el commit que introdujo un bug.

```bash
git bisect start
git bisect bad                  # el commit actual está roto
git bisect good v1.0            # este tag/commit estaba bien

# Git hace checkout de un commit intermedio
# Probás si el bug existe
git bisect good                 # este commit está bien
# o
git bisect bad                  # este commit también está roto

# Git sigue bisectando hasta encontrar el commit exacto
git bisect reset                # volver al estado original
```

---

## git stash — guardar trabajo temporalmente

```bash
git stash                       # guardar cambios sin commit
git stash push -m "descripción" # con descripción
git stash list                  # ver stashes guardados
git stash pop                   # aplicar el último stash y borrarlo
git stash apply stash@{0}       # aplicar sin borrar
git stash drop stash@{0}        # borrar un stash específico
git stash clear                 # borrar todos los stashes
```

Útil cuando necesitás cambiar de rama pero no estás listo para hacer commit.

---

## git cherry-pick — traer commits específicos

```bash
git cherry-pick a1b2c3          # aplicar ese commit en la rama actual
git cherry-pick a1b2c3..d4e5f6  # aplicar un rango de commits
```

Útil para traer un fix de producción a una rama de feature sin mergear todo.

---

## Undoing things — deshacer en Git

```bash
# Deshacer el último commit (mantener los cambios en working dir)
git reset HEAD~1

# Deshacer el último commit y los cambios también
git reset --hard HEAD~1

# Revertir un commit creando uno nuevo (seguro para repos compartidos)
git revert a1b2c3

# Deshacer un git add
git restore --staged archivo.txt

# Descartar cambios en working dir
git restore archivo.txt

# Ver qué pasó recientemente (historial de HEAD)
git reflog
```

**`git reflog` es tu red de seguridad.** Guarda un registro de cada vez que HEAD se movió. Si hiciste un `reset --hard` y perdiste algo, `reflog` te muestra cómo volver.

---

## Buen uso de git log

```bash
git log --oneline               # una línea por commit
git log --oneline --graph       # con árbol visual de branches
git log --oneline --all         # incluir todos los branches
git log -p                      # con el diff de cada commit
git log --author="Matías"       # filtrar por autor
git log --since="1 week ago"    # filtrar por fecha
git log archivo.txt             # historial de un archivo específico
git log --grep="fix"            # buscar en mensajes de commit
```

---

## Por qué le importa esto a un SWE

En un equipo real vas a:
- Hacer `rebase -i` para limpiar commits antes de un PR
- Usar `bisect` cuando un bug apareció "en algún momento" y nadie sabe cuándo
- Usar `cherry-pick` para llevar hotfixes entre ramas
- Entender `reflog` para recuperarte de un error grave
- Saber por qué `reset --hard` en una rama compartida es peligroso

Git es la herramienta que usás todo el día, todos los días. Vale la pena entenderla bien.
