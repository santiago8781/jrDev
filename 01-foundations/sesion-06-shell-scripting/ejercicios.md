# Ejercicios — Sesión 06: Shell Scripting

Escribir todos los scripts en esta carpeta. Cada script debe tener `#!/bin/bash` en la primera línea y ser ejecutable (`chmod +x`).

---

## Ejercicio 1: Variables y exit codes

Escribir `01-variables.sh` que haga lo siguiente:

1. Defina las variables: `NOMBRE`, `DIRECTORIO_ACTUAL` (usando `$(pwd)`), `FECHA` (usando `$(date +%Y-%m-%d)`)
2. Imprima un mensaje usando las tres variables
3. Intente listar un directorio que no existe
4. Imprima el exit code del comando anterior
5. Verifique si `/etc/hosts` existe con `[ -f ]` e imprima el resultado

Output esperado (aproximado):
```
Hola, [tu nombre]. Hoy es 2026-05-18.
Estás en: /ruta/actual
Error al listar directorio, exit code: 2
/etc/hosts existe y tiene [N] líneas
```

---

## Ejercicio 2: Script con argumentos y validación

Escribir `02-saludo.sh` que:

1. Reciba exactamente 2 argumentos: nombre y apellido
2. Si se pasa un número incorrecto de argumentos, imprima el uso correcto y termine con exit code 1
3. Si se pasa un tercer argumento `-v` (verbose), imprima información adicional
4. Imprima el saludo completo

```bash
# Uso esperado:
./02-saludo.sh Matías Sinchi
# Output: Hola, Matías Sinchi!

./02-saludo.sh
# Output: Uso: ./02-saludo.sh <nombre> <apellido>
# Exit code: 1

./02-saludo.sh Matías Sinchi -v
# Output: Hola, Matías Sinchi!
# Output: Ejecutado por el usuario: [usuario]
# Output: En el directorio: [directorio actual]
```

---

## Ejercicio 3: Loops

Escribir `03-archivos.sh` que:

1. Reciba un directorio como argumento (por defecto `.` si no se especifica)
2. Itere sobre todos los archivos `.sh` en ese directorio
3. Para cada archivo, imprima:
   - Nombre del archivo
   - Si es ejecutable o no
   - Número de líneas

Output esperado:
```
Archivo: 01-variables.sh
  Ejecutable: sí
  Líneas: 15

Archivo: 02-saludo.sh
  Ejecutable: sí
  Líneas: 23
...
```

---

## Ejercicio 4: Funciones y modularidad

Escribir `04-sistema.sh` — un script de diagnóstico del sistema.

Debe tener al menos 3 funciones:

```bash
mostrar_cpu()    # muestra % de CPU usada
mostrar_memoria()    # muestra MB de memoria usada y disponible
mostrar_disco()    # muestra uso de disco en /
```

Y un menú simple:
```
./04-sistema.sh cpu      # ejecutar solo mostrar_cpu
./04-sistema.sh memoria  # ejecutar solo mostrar_memoria
./04-sistema.sh disco    # ejecutar solo mostrar_disco
./04-sistema.sh todo     # ejecutar las 3 funciones
./04-sistema.sh          # mostrar uso
```

---

## Ejercicio 5: Script de backup (aplicación real)

Escribir `05-backup.sh` que:

1. Reciba un directorio origen y un directorio destino como argumentos
2. Valide que el directorio origen existe
3. Cree el directorio destino si no existe
4. Copie todos los archivos `.md` del origen al destino
5. Al final, imprima cuántos archivos copió y el tamaño total
6. Use `set -euo pipefail` al inicio
7. Si algo falla, imprima un mensaje de error útil

```bash
# Uso:
./05-backup.sh /ruta/origen /ruta/destino

# Output esperado:
Iniciando backup de /ruta/origen...
Directorio destino /ruta/destino creado.
Copiando archivos .md...
  ✓ teoria.md
  ✓ ejercicios.md
  ✓ recursos.md
Backup completado: 3 archivos, 45K en total.
```

---

## Ejercicio 6: cron (sin entrega de código, entrega de respuestas)

Responder en `respuestas.md`:

1. Escribir una línea de crontab que ejecute `/home/matias/backup.sh` todos los días a las 2am.

2. Escribir una línea de crontab que ejecute un script cada 5 minutos.

3. Escribir una línea de crontab que ejecute un script los lunes y miércoles a las 8am.

4. ¿Cómo verificarías que tu cron job se ejecutó? ¿Dónde estarían los logs?

5. ¿Por qué es importante usar rutas absolutas en los cron jobs?

---

## Entrega

- Todos los scripts `.sh` de los ejercicios 1-5
- `respuestas.md` con las respuestas del ejercicio 6 y cualquier nota adicional
- Todos los scripts deben correr sin errores: `bash -n script.sh` para verificar sintaxis

PR con rama `feat/JRDEV-NNN-sesion-06-shell-scripting`.
