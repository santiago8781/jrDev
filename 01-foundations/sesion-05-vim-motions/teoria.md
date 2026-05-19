# Sesión 05 — Vim: Motions Avanzados

## El lenguaje de Vim

Vim tiene un lenguaje propio. Los comandos se componen como oraciones:

```
[número] + operador + motion
```

- **Operadores:** `d` (delete), `y` (yank), `c` (change), `>` (indent), `<` (deindent), `=` (autoindent)
- **Motions:** `w`, `b`, `e`, `$`, `0`, `gg`, `G`, y todo lo demás
- **Número:** multiplicador opcional

Cuando dominás el lenguaje, no memorizás comandos — los construís.

---

## Text Objects

Los text objects son la función más poderosa de Vim. Permiten operar sobre unidades semánticas de texto: palabras, oraciones, bloques entre comillas, paréntesis, llaves.

Sintaxis: `operador + i/a + delimitador`
- `i` (inner) → el contenido, sin incluir el delimitador
- `a` (around) → el contenido más el delimitador

```
iw   → inner word (la palabra bajo el cursor)
aw   → around word (la palabra + espacio siguiente)
i"   → inner quotes (contenido entre "comillas")
a"   → around quotes (contenido + las comillas)
i'   → inner single quotes
i)   → inner parentheses
a)   → around parentheses (incluye los paréntesis)
i}   → inner curly braces
a}   → around curly braces
i]   → inner brackets
it   → inner tag (HTML: <div>contenido</div>)
```

Ejemplos en contexto:

```python
# Cursor en cualquier lugar dentro de "mundo"
nombre = "mundo"

diw   → borra "mundo" (solo la palabra)
di"   → borra mundo (contenido entre comillas)
da"   → borra "mundo" (comillas incluidas)
ci"   → borra mundo y entra en Insert (para reescribir)
yi"   → copia mundo (sin las comillas)
```

```javascript
// Cursor dentro de los paréntesis
console.log("hola", nombre)

di)   → borra "hola", nombre
da)   → borra ("hola", nombre)
ci)   → borra el contenido y entra en Insert
```

---

## Motions de búsqueda en línea: f, t, F, T

```
f{char}   → moverse al siguiente {char} en la línea
t{char}   → moverse justo antes del siguiente {char}
F{char}   → moverse al {char} anterior en la línea
T{char}   → moverse justo después del {char} anterior
;         → repetir el último f/t/F/T
,         → repetir en dirección contraria
```

Ejemplos:

```
La variable nombre = "mundo"
           ^cursor

ft    → cursor salta a la 't' de "=
fe    → cursor salta a la 'e' de "nombre"
df=   → borra desde el cursor hasta '=' (incluido)
ct"   → cambia desde el cursor hasta '"' (entra en Insert)
```

---

## Marcas (Marks)

Las marcas guardan posiciones en el archivo para volver a ellas.

```
ma      → crear marca 'a' en la posición actual
`a      → ir exactamente a la posición de la marca 'a'
'a      → ir al inicio de la línea de la marca 'a'
``      → volver a la posición anterior al último salto
'.      → ir a la última posición donde se editó
```

Marks de mayúscula (A-Z) son globales — funcionan entre archivos.

---

## Registers (Registros)

Los registros son como el portapapeles, pero hay muchos. Cuando hacés `yy`, el texto va al registro sin nombre (`"`). Podés usar registros nombrados para guardar múltiples cosas.

```
"ayy    → copiar la línea al registro 'a'
"ap     → pegar el contenido del registro 'a'
"byiw   → copiar la palabra al registro 'b'

:reg    → ver todos los registros
```

Registros especiales:
```
"+      → portapapeles del sistema (copy/paste con otras apps)
"0      → último yank
".      → último texto insertado
"%      → nombre del archivo actual
```

---

## Macros

Las macros graban una secuencia de comandos para repetirla.

```
qa      → empezar a grabar en el registro 'a'
[hacer lo que querés grabar]
q       → parar la grabación

@a      → ejecutar la macro del registro 'a'
@@      → repetir la última macro
10@a    → ejecutar la macro 10 veces
```

Ejemplo: tienes 20 líneas y en cada una querés agregar un punto y coma al final.

```
# Ponerse en la primera línea
qa          → empezar grabación
A;          → ir al final de la línea, agregar ';'
Esc         → volver a Normal
j           → bajar una línea
q           → terminar grabación

19@a        → repetir 19 veces (las 20 líneas menos la primera ya hecha)
```

---

## El punto: repetir el último cambio

El comando `.` (punto) repite el último cambio completo. Es uno de los comandos más útiles de Vim.

```
# Cambiar "var" por "let" en la primera ocurrencia:
/var        → buscar
cwlet       → change word → escribir "let"
Esc

# Ir a la siguiente ocurrencia y repetir el cambio:
n           → siguiente "var"
.           → repetir cwlet

# Repetir para todas las ocurrencias
n.n.n.n.
```

---

## Splits y múltiples archivos

```
:sp archivo.txt     → abrir en split horizontal
:vsp archivo.txt    → abrir en split vertical
Ctrl+w h/j/k/l      → moverse entre splits
Ctrl+w =            → igualar tamaño de splits
:q                  → cerrar el split actual

:e archivo.txt      → abrir archivo en el buffer actual
:bn / :bp           → próximo / anterior buffer
:ls                 → listar buffers abiertos
```

---

## Indentación

```
>>          → indentar la línea actual
<<          → desindentar la línea actual
>3j         → indentar las próximas 3 líneas
gg=G        → auto-indentar todo el archivo
=ap         → auto-indentar el párrafo actual
```

---

## Combinando todo: ejemplos reales

**Refactoring:** renombrar una variable en todo el archivo
```
*           → buscar la palabra bajo el cursor
:%s//nuevo_nombre/g    → reemplazar todas (la búsqueda queda del *)
```

**Borrar un bloque de código entre llaves:**
```
# Cursor dentro del bloque
di{         → borrar todo dentro de {}
```

**Duplicar una línea:**
```
yyp         → yank + paste = duplicar
```

**Intercambiar dos palabras:**
```
# Cursor en la primera palabra
"adaw       → cut primera palabra al registro a
w           → avanzar a la segunda
"bdiw       → cut segunda palabra al registro b
"ap         → pegar la primera
b           → volver
"bp         → pegar la segunda
```
