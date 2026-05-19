# Recursos — Sesión 01: Linux Filesystem

## Lectura esencial

- `man hier` — la página del manual que explica la jerarquía de directorios de Linux. Correr directamente en la terminal.
- `man find` — referencia completa del comando `find`. Buscar la sección EXAMPLES.

## Referencias rápidas

- **Filesystem Hierarchy Standard (FHS):** el estándar que define qué va dónde en Linux. No necesitás leerlo completo, pero es bueno saber que existe.
- `man 5 proc` — documentación del filesystem virtual `/proc`. Útil cuando necesitás saber qué hay en un archivo específico de `/proc`.

## Para profundizar (opcional)

- **"The Linux Command Line" de William Shotts** — capítulos 3 y 4. Libro gratuito online. Es el mejor recurso en inglés para fundamentos de Linux.
- `man inode` o `man 7 inode` — si querés entender los inodos a nivel técnico.

## Comandos de esta sesión

```bash
# Navegación
pwd | ls | ls -la | cd | find

# Inodos y links
ls -i    # ver número de inodo
stat     # info completa del inodo
ln       # hard link
ln -s    # soft link (symlink)

# Información del sistema
cat /proc/cpuinfo
cat /proc/meminfo
cat /proc/<PID>/status

# Búsqueda
find /ruta -name "*.conf"
find /ruta -type f -size +1M
find /ruta -mtime -1
```
