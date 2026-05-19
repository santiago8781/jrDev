# Recursos — Sesión 07: Git Internals

## Comandos de inspección interna

```bash
git cat-file -t <SHA>       # tipo del objeto (blob, tree, commit)
git cat-file -p <SHA>       # contenido del objeto
git ls-tree <SHA>           # contenido de un tree
git rev-parse HEAD          # SHA del commit actual
git reflog                  # historial de movimientos de HEAD
```

## Referencia de rebase interactivo

```
pick   → mantener el commit como está
reword → mantener pero editar el mensaje
edit   → pausar para editar el commit (amend)
squash → combinar con el commit anterior, unir mensajes
fixup  → combinar con el anterior, descartar este mensaje
drop   → eliminar el commit
```

## Undoing — referencia rápida

```bash
git reset HEAD~1            # deshacer commit, mantener cambios (mixed)
git reset --soft HEAD~1     # deshacer commit, mantener en staging
git reset --hard HEAD~1     # deshacer commit y cambios — DESTRUCTIVO
git revert <SHA>            # crear commit que revierte — SEGURO
git restore --staged file   # sacar del staging
git restore file            # descartar cambios en working dir
```

## git log útil

```bash
git log --oneline --graph --all   # ver todos los branches con árbol
git log -p archivo.txt            # historial con diff de un archivo
git log --grep="fix"              # buscar en mensajes
git blame archivo.txt             # ver quién escribió cada línea
```

## Para profundizar (opcional)

- **"Pro Git" capítulos 10 (Git Internals)** — el mejor recurso sobre cómo funciona Git por dentro. Gratis en git-scm.com/book/es/v2
- `git help <comando>` — documentación completa de cada comando
- `gitvisualizer.com` — visualizador interactivo de cómo Git maneja los objetos
