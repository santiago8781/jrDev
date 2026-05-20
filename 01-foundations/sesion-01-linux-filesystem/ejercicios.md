# Ejercicios — Sesión 01: Linux Filesystem
# fecha 19-mayo-26

Completar todos los ejercicios en tu terminal. Para cada uno, guardar el comando usado y el output relevante en un archivo `respuestas.md` dentro de esta carpeta. Ese archivo es lo que va en el PR.

---

## Ejercicio 1: Exploración de la jerarquía

**Objetivo:** Entender qué vive dónde.

1. Listar el contenido de `/` con detalles (`ls -la /`). ¿Cuántos directorios hay en el root?

2. Entrar a `/etc` y encontrar el archivo `hosts`. Mostrar su contenido. ¿Qué líneas hay ahí y qué significan?

3. ¿Cuántos archivos `.conf` hay en `/etc`? Usar `find` para contarlos.
   ```bash
   find /etc -name "*.conf" | wc -l
   ```

4. Encontrar el archivo de configuración de tu editor de texto (vim/nvim). ¿En qué directorio está?

**Criterio de éxito:** Podés responder cada pregunta sin mirar la teoría.

---

## Ejercicio 2: El filesystem virtual /proc

**Objetivo:** Leer el estado del sistema como archivos.

1. Mostrar la información de tu CPU:
   ```bash
   cat /proc/cpuinfo
   ```
   ¿Cuántos cores tiene tu máquina? ¿Cuál es el model name?

2. Ver el uso de memoria:
   ```bash
   cat /proc/meminfo
   ```
   ¿Cuánta memoria total tiene tu sistema (MemTotal)? ¿Cuánta está libre (MemAvailable)?

3. Encontrar el PID de un proceso que esté corriendo (usá `ps aux | grep nvim` o `ps aux | grep bash`). Luego explorar su directorio en `/proc`:
   ```bash
   ls /proc/<PID>/
   cat /proc/<PID>/status
   ```
   ¿Qué información encontrás en el archivo `status`?

4. ¿Qué hay en `/proc/uptime`? ¿Qué significan los dos números?

**Criterio de éxito:** Podés leer información del sistema sin usar comandos "especiales" — solo `cat` y `/proc`.

---

## Ejercicio 3: Inodos

**Objetivo:** Entender que los archivos son más que su nombre.

1. Crear un archivo de prueba y ver su número de inodo:
   ```bash
   echo "hola mundo" > prueba.txt
   ls -i prueba.txt
   stat prueba.txt
   ```
   Anotar el número de inodo.

2. Crear un hard link y verificar que comparten inodo:
   ```bash
   ln prueba.txt prueba-link.txt
   ls -i prueba.txt prueba-link.txt
   ```
   ¿Son el mismo número de inodo?

3. Crear un soft link y comparar:
   ```bash
   ln -s prueba.txt prueba-symlink.txt
   ls -la prueba-symlink.txt
   ls -i prueba-symlink.txt
   ```
   ¿Es el mismo inodo? ¿Qué muestra `ls -la`?

4. Borrar el archivo original y ver qué pasa con cada link:
   ```bash
   rm prueba.txt
   cat prueba-link.txt      # ¿funciona?
   cat prueba-symlink.txt   # ¿funciona?
   ```
   Explicar por qué el resultado es diferente.

**Criterio de éxito:** Podés explicar la diferencia entre hard link y symlink usando lo que observaste.

---

## Ejercicio 4: El agujero negro

**Objetivo:** Entender `/dev/null` y la redirección.

1. Redirigir output a `/dev/null`:
   ```bash
   ls /etc > /dev/null
   echo $?
   ```
   ¿Qué retorna `$?`? ¿Para qué sirve esto?

2. Redirigir errores a `/dev/null`:
   ```bash
   ls /directorio-que-no-existe 2>/dev/null
   ```
   ¿Qué diferencia hay con correr el comando sin el `2>/dev/null`?

3. ¿Cuándo usarías `/dev/null` en un script real? Escribir una situación concreta.

---

## Ejercicio 5: Búsqueda práctica

**Objetivo:** Usar `find` para navegar el sistema como en situaciones reales.

1. Encontrar todos los archivos modificados en las últimas 24 horas en `/var/log`:
   ```bash
   find /var/log -mtime -1 -type f
   ```

2. Encontrar el archivo más grande en `/usr`:
   ```bash
   find /usr -type f -printf '%s %p\n' | sort -rn | head -5
   ```

3. Encontrar todos los symlinks en `/bin`:
   ```bash
   find /bin -type l
   ```
   ¿Por qué hay tantos symlinks en `/bin`?

---

## Entrega

Crear el archivo `respuestas.md` con:
- Los comandos usados para cada ejercicio
- El output relevante (no hace falta copiar todo, solo la parte importante)
- Respuestas a las preguntas en texto libre

Abrir un PR con la rama `feat/JRDEV-NNN-sesion-01-linux-filesystem`.
