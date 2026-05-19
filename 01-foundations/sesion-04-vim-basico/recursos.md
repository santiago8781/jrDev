# Recursos — Sesión 04: Vim Básico

## Referencia rápida de modos

| Modo | Entrar | Salir |
|---|---|---|
| Normal | `Esc` | — |
| Insert | `i` `a` `o` `I` `A` `O` | `Esc` |
| Visual | `v` `V` `Ctrl+v` | `Esc` |
| Command | `:` | `Enter` o `Esc` |

## Comandos más usados

```
# Movimiento
gg / G / NNG   primera / última / línea N
0 / ^ / $      inicio / primer no-espacio / fin de línea
w / b / e      por palabras

# Edición
i / a / o      entrar en Insert
dd / yy / p    cut / copy / paste (línea)
u / Ctrl+r     undo / redo
.              repetir último cambio

# Buscar
/patron        buscar
n / N          siguiente / anterior
*              buscar palabra bajo cursor

# Guardar/salir
:w  :q  :wq  :q!
```

## Para correr dentro de Vim

```vim
:help           " ayuda general
:help w         " ayuda sobre el comando w
:set number     " mostrar números de línea
:set relativenumber  " números de línea relativos
```

## Recursos externos

- `vimtutor` — el mejor punto de partida, disponible en cualquier sistema con Vim
- `:help user-manual` dentro de Vim — el manual completo
- `vim-adventures.com` — aprende Vim jugando (en el navegador)
