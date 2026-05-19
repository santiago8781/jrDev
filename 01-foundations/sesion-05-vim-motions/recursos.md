# Recursos — Sesión 05: Vim Motions Avanzados

## Referencia de Text Objects

```
iw / aw     palabra (sin/con espacio)
i" / a"     comillas dobles
i' / a'     comillas simples
i` / a`     backticks
i) / a)     paréntesis
i} / a}     llaves
i] / a]     corchetes
it / at     tags HTML
ip / ap     párrafo
```

## Referencia de f/t

```
f{c}   → al carácter {c}
t{c}   → justo antes de {c}
F{c}   → al {c} anterior
T{c}   → justo después del {c} anterior
;      → repetir
,      → repetir en reversa
```

## Referencia de Registers

```
"ayy    → copiar al registro a
"ap     → pegar del registro a
"+y     → copiar al portapapeles del sistema
"+p     → pegar del portapapeles del sistema
:reg    → ver todos los registros
```

## Referencia de Macros

```
q{a}    → empezar a grabar en registro {a}
q       → parar grabación
@{a}    → ejecutar macro {a}
N@{a}   → ejecutar macro {a} N veces
@@      → repetir la última macro
```

## Para seguir practicando

- `vim-adventures.com` — juego en el browser que enseña motions
- `:help text-objects` dentro de Vim
- `:help motion.txt` dentro de Vim — referencia completa de movimientos
