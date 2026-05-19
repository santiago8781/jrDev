# Sesión 04 — Vim: Modos y Movimiento Básico

## Por qué Vim

Vim está disponible en absolutamente cualquier servidor Linux, incluso los más mínimos. Cuando estás conectado por SSH a una instancia EC2 sin interfaz gráfica y necesitás editar un archivo de configuración urgente, Vim es lo que hay.

Además, Vim hace que editar texto sea mucho más rápido una vez dominado. Los editores modernos (NeoVim, VS Code con Vim mode) son básicamente Vim con extras. La inversión en aprenderlo devuelve dividendos toda la carrera.

> Matías ya usa NeoVim — el objetivo de estas dos sesiones es formalizar lo que quizás aprendiste de forma fragmentada y agregar lo que falta.

---

## El modelo mental: modos

La diferencia clave entre Vim y cualquier otro editor es que Vim tiene **modos**. La misma tecla hace cosas distintas según el modo en que estés.

| Modo | Propósito | Cómo entrar |
|---|---|---|
| **Normal** | Navegar y ejecutar comandos | `Esc` desde cualquier modo |
| **Insert** | Escribir texto | `i`, `a`, `o`, `I`, `A`, `O` |
| **Visual** | Seleccionar texto | `v`, `V`, `Ctrl+v` |
| **Command** | Comandos de Vim (guardar, salir, buscar) | `:` desde Normal |

**Regla de oro:** siempre volvé a Normal con `Esc` antes de hacer cualquier otra cosa. En Normal, Vim escucha comandos. En Insert, simplemente escribe.

---

## Modo Normal: movimiento básico

### Movimiento por caracteres

```
h  ← izquierda
j  ↓ abajo
k  ↑ arriba
l  → derecha
```

Podés usar números como multiplicadores:
```
5j    → bajar 5 líneas
10l   → moverse 10 caracteres a la derecha
```

### Movimiento por palabras

```
w    → inicio de la próxima palabra
b    → inicio de la palabra anterior
e    → fin de la palabra actual / próxima
W    → próxima PALABRA (separada por espacio, ignora puntuación)
B    → PALABRA anterior
```

### Movimiento por línea

```
0    → inicio de la línea
^    → primer carácter no-espacio de la línea
$    → fin de la línea
```

### Movimiento por archivo

```
gg   → primera línea del archivo
G    → última línea del archivo
50G  → ir a la línea 50
Ctrl+d  → bajar media pantalla
Ctrl+u  → subir media pantalla
Ctrl+f  → bajar una pantalla completa
Ctrl+b  → subir una pantalla completa
```

---

## Modo Insert: entrar y salir

```
i    → insertar antes del cursor
a    → insertar después del cursor (append)
I    → insertar al inicio de la línea
A    → insertar al final de la línea
o    → nueva línea debajo y entrar en Insert
O    → nueva línea arriba y entrar en Insert
Esc  → volver a Normal
```

---

## Modo Normal: edición básica

```
x    → borrar el carácter bajo el cursor
dd   → borrar (cut) la línea completa
yy   → copiar (yank) la línea completa
p    → pegar después del cursor
P    → pegar antes del cursor
u    → deshacer (undo)
Ctrl+r  → rehacer (redo)
.    → repetir el último cambio — uno de los comandos más poderosos
```

### Operadores + movimientos

En Vim, los comandos de edición siguen el patrón `operador + movimiento`:

```
d    → delete (borrar)
y    → yank (copiar)
c    → change (borrar y entrar en Insert)

dw   → borrar hasta el inicio de la siguiente palabra
d$   → borrar hasta el fin de la línea
d0   → borrar hasta el inicio de la línea
diw  → borrar la palabra bajo el cursor (delete inner word)
yG   → copiar desde el cursor hasta el final del archivo
c$   → cambiar desde el cursor hasta el fin de la línea
```

---

## Modo Visual: seleccionar

```
v         → selección por caracteres
V         → selección por líneas
Ctrl+v    → selección por bloque rectangular
```

Con una selección activa podés usar operadores:
```
d    → borrar la selección
y    → copiar la selección
>    → indentar
<    → desindentar
```

---

## Modo Command: guardar y salir

```
:w           → guardar (write)
:q           → salir (quit) — falla si hay cambios sin guardar
:wq          → guardar y salir
:q!          → salir sin guardar (forzado)
:x           → guardar y salir (equivalente a :wq)
ZZ           → guardar y salir (desde Normal, sin los dos puntos)
ZQ           → salir sin guardar (desde Normal)
```

### Buscar

```
/patron      → buscar hacia adelante
?patron      → buscar hacia atrás
n            → siguiente resultado
N            → resultado anterior
*            → buscar la palabra bajo el cursor (hacia adelante)
#            → buscar la palabra bajo el cursor (hacia atrás)
```

### Reemplazar

```
:s/viejo/nuevo/          → reemplazar primera ocurrencia en la línea actual
:s/viejo/nuevo/g         → reemplazar todas en la línea actual
:%s/viejo/nuevo/g        → reemplazar todas en el archivo
:%s/viejo/nuevo/gc       → reemplazar con confirmación
```

---

## Números + comandos

Los números multiplican casi cualquier comando:

```
3dd     → borrar 3 líneas
5yy     → copiar 5 líneas
10j     → bajar 10 líneas
2dw     → borrar 2 palabras
```

---

## Por qué el modelo de modos es poderoso

En un editor normal, para borrar una palabra tenés que: seleccionar con el mouse (o Shift+flechas) → presionar Delete. Con Vim: `diw` desde donde esté el cursor. Sin mouse, sin selección.

Para cambiar el texto entre comillas: en un editor normal es click antes de la primera comilla, Shift+click después de la última, escribir. Con Vim: `ci"` — "change inside quotes". Una acción atómica.

Esa composibilidad (operador + movimiento) es lo que hace a Vim rápido en serio. Lo que parece críptico al principio se vuelve instintivo.
