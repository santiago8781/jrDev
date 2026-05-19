# Ejercicios — Sesión 04: Vim Básico

**Regla:** No usar el mouse. No usar las flechas del teclado (usar hjkl).

Completar todos los ejercicios en la terminal. Para cada uno, anotar en `respuestas.md` los comandos usados.

---

## Ejercicio 0: Vimtutor

Antes de los ejercicios propios, completar el tutorial interactivo de Vim:

```bash
vimtutor
```

Completar al menos las lecciones 1, 2, y 3. Anotar en `respuestas.md`:
- ¿Qué comandos ya conocías?
- ¿Cuál fue el más nuevo o sorprendente?

---

## Ejercicio 1: Navegación pura

Crear el archivo de práctica:

```bash
curl -o practica.txt https://raw.githubusercontent.com/jrDev-mentorship/01-foundations/main/sesion-04-vim-basico/practica.txt
```

Si no tenés acceso al repo todavía, crear el archivo manualmente:

```bash
cat > practica.txt << 'EOF'
La primera línea del archivo de práctica.
Esta es la segunda línea con algunas palabras.
Tercera línea: tiene puntuación, paréntesis (y más cosas).
Cuarta línea con     espacios   extras.
Quinta línea.
Sexta línea - la penúltima.
Esta es la última línea del archivo.
EOF
```

Abrir en Vim: `vim practica.txt`

Completar cada tarea **solo con los comandos de teclado indicados**:

1. Ir a la última línea → `G`
2. Volver a la primera → `gg`
3. Ir a la línea 4 → `4G`
4. Ir al fin de la línea actual → `$`
5. Ir al inicio de la línea → `0`
6. Avanzar 3 palabras → `3w`
7. Retroceder 2 palabras → `2b`
8. Bajar 3 líneas sin flechas → `3j`
9. Salir sin guardar → `:q!`

---

## Ejercicio 2: Edición básica

Abrir `practica.txt` de nuevo.

1. Agregar una nueva línea al final del archivo:
   - Ir a la última línea: `G`
   - Agregar línea nueva debajo: `o`
   - Escribir: `Esta línea fue agregada por Matías.`
   - Volver a Normal: `Esc`
   - Guardar y salir: `:wq`

2. Abrir el archivo de nuevo. Borrar la segunda línea completa:
   - Ir a la línea 2: `2G`
   - Borrar la línea: `dd`
   - Guardar: `:w`

3. Deshacer el borrado: `u`. ¿Volvió la línea?

4. Copiar la primera línea y pegarla al final:
   - `gg` → `yy` → `G` → `p`
   - Guardar: `:w`

5. Reemplazar la palabra "línea" por "fila" en todo el archivo:
   ```
   :%s/línea/fila/g
   ```
   ¿Cuántos reemplazos hizo? (Vim te dice el número)

6. Salir sin guardar el último cambio: `:q!`

---

## Ejercicio 3: Buscar y navegar

Abrir cualquier archivo de configuración del sistema:
```bash
vim /etc/hosts
```

1. Buscar la palabra "localhost": `/localhost` + Enter
2. Ir al siguiente resultado: `n`
3. Ir al resultado anterior: `N`
4. Poner el cursor sobre una palabra y buscar todas sus ocurrencias: `*`
5. Salir sin modificar nada: `:q!`

---

## Ejercicio 4: Edición real — un script de bash

Crear este archivo con Vim (no con `echo` ni `cat`):

```bash
vim mi-script.sh
```

Escribir desde cero (en modo Insert con `i`):

```bash
#!/bin/bash

NOMBRE="mundo"
echo "Hola $NOMBRE"
echo "El directorio actual es: $(pwd)"
echo "Hay $(ls | wc -l) archivos aquí"
```

Pasos:
1. Abrir vim `vim mi-script.sh`
2. Entrar en Insert: `i`
3. Escribir el contenido
4. Volver a Normal: `Esc`
5. Guardar: `:w`
6. Darle permisos de ejecución desde otra terminal: `chmod +x mi-script.sh`
7. Volver a vim, corregir cualquier error que encuentres
8. Salir: `:wq`
9. Ejecutar: `./mi-script.sh`

---

## Ejercicio 5: El desafío del archivo de configuración

Editar `/etc/hosts` (necesitás sudo) para agregar una entrada:

```bash
sudo vim /etc/hosts
```

1. Ir al final del archivo: `G`
2. Agregar una nueva línea: `o`
3. Escribir: `127.0.0.1   mi-app.local`
4. Guardar con sudo: `:w` (si da error de permisos: `:w!` o abrí con sudo desde el inicio)
5. Verificar que funciona:
   ```bash
   ping -c 1 mi-app.local
   ```

Opcional: revertir el cambio borrando la línea que agregaste.

---

## Entrega

`respuestas.md` con:
- Comandos usados en cada ejercicio
- Qué fue lo más difícil / contraintuitivo
- Una cosa de Vim que querés aprender en la próxima sesión

PR con rama `feat/JRDEV-NNN-sesion-04-vim-basico`.
