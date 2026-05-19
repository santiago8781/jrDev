# Ejercicios — Sesión 05: Vim Motions Avanzados

**Regla:** No usar el mouse. No usar flechas. No usar backspace para borrar más de un carácter — usar operadores.

---

## Ejercicio 1: Text Objects

Crear este archivo: `vim codigo.py`

```python
nombre = "Juan"
apellido = 'García'
edad = 25
mensaje = "Hola, mi nombre es Juan y tengo 25 años"
lista = [1, 2, 3, 4, 5]
datos = {"nombre": "Juan", "edad": 25}
```

Completar cada tarea **con el comando indicado**. Verificar el resultado y deshacer con `u` para la siguiente tarea.

1. Cambiar `"Juan"` por `"Matías"` → cursor dentro de las comillas → `ci"` → escribir `Matías` → `Esc`
2. Borrar el contenido entre corchetes de `lista` (dejar `[]` vacío) → cursor dentro de `[]` → `di]`
3. Cambiar el valor de `edad` → cursor sobre `25` → `ciw` → escribir el nuevo valor
4. Borrar la clave `"nombre"` del diccionario (el string con las comillas) → cursor dentro → `da"`
5. Seleccionar visualmente todo el diccionario (incluidas las llaves) → cursor dentro → `va}`

Anotar en `respuestas.md` el resultado de cada operación.

---

## Ejercicio 2: f, t y búsqueda en línea

Abrir `codigo.py` del ejercicio anterior.

En la línea `mensaje = "Hola, mi nombre es Juan y tengo 25 años"`:

1. Desde el inicio de la línea, ir directamente a la `J` de `Juan`:
   → `fJ`

2. Desde el inicio, borrar todo hasta la primera coma (sin incluirla):
   → `dt,`

3. Desde el inicio, borrar todo hasta la primera coma (incluyéndola):
   → `df,`

4. Deshacer con `u` y cambiar la palabra `Hola` por `Buenas`:
   → cursor al inicio → `fH` → `cw` → escribir `Buenas`

Para cada operación, anotar el comando y qué hizo exactamente.

---

## Ejercicio 3: Macros

Crear este archivo con 8 líneas: `vim variables.js`

```javascript
var nombre
var apellido
var edad
var email
var telefono
var direccion
var ciudad
var pais
```

Objetivo: convertir cada `var` a `const` y agregar ` = null` al final de cada línea.

Resultado esperado:
```javascript
const nombre = null
const apellido = null
...
```

1. Posicionarse en la primera línea
2. Grabar la macro:
   ```
   qa
   ^        → ir al inicio de la línea
   cwnombre → no, usar: cwconst → Esc  (cambiar var por const)
   A = null → ir al final, agregar " = null" → Esc
   j        → bajar una línea
   q        → terminar macro
   ```
3. Ejecutar para las 7 líneas restantes: `7@a`
4. Verificar el resultado

Anotar el proceso y el resultado en `respuestas.md`.

---

## Ejercicio 4: El punto (.)

Abrir un archivo de código Python o el que estés trabajando actualmente.

1. Encontrar una variable que quieras renombrar (que aparezca al menos 3 veces).
2. Posicionarse sobre ella y buscar todas las ocurrencias: `*`
3. Cambiar la primera con `cw` → nuevo nombre → `Esc`
4. Ir a la siguiente con `n` y repetir con `.`
5. Continuar con `n.` para cada ocurrencia

¿Cuántos keystrokes necesitaste comparado con buscar y reemplazar manualmente?

---

## Ejercicio 5: Marks y navigación entre archivos

1. Abrir `teoria.md` de esta sesión en Vim
2. Poner una marca al principio de la sección "Text Objects": ir a esa línea → `ma`
3. Ir al final del archivo: `G`
4. Volver a la marca: `` `a ``
5. Poner otra marca `b` en la sección "Macros"
6. Saltar entre `a` y `b`: `` `a `` y `` `b ``

---

## Ejercicio 6: Refactoring real

Crear este archivo: `vim config.js`

```javascript
const API_URL = "http://localhost:3000"
const DB_HOST = "localhost"
const DB_PORT = "5432"
const DB_NAME = "miapp_dev"
const LOG_LEVEL = "debug"
```

Tarea: cambiar todos los valores de `"localhost"` a `"production.miapp.com"` usando solo Vim, sin tocar los demás valores.

Solución sugerida:
```
/localhost     → buscar
n              → ir a la siguiente ocurrencia
ci"            → cambiar el contenido de las comillas
production.miapp.com
Esc
n.             → siguiente y repetir
```

¿Cuántas ocurrencias de "localhost" hay? ¿Cuáles cambiaste y cuáles no?

---

## Ejercicio 7: Splits (opcional, pero recomendado)

1. Abrir `teoria.md` y `ejercicios.md` de esta sesión lado a lado:
   ```
   vim teoria.md
   :vsp ejercicios.md
   ```
2. Navegar entre los dos splits con `Ctrl+w l` y `Ctrl+w h`
3. Leer un concepto de la teoría y buscarlo en los ejercicios
4. Cerrar uno de los splits con `:q`

---

## Entrega

`respuestas.md` con:
- Comandos usados en cada ejercicio
- El output o resultado de las ediciones más importantes
- ¿Qué motion o text object te resultó más útil?

PR con rama `feat/JRDEV-NNN-sesion-05-vim-motions`.
