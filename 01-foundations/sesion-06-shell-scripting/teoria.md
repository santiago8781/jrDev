# Sesión 06 — Shell Scripting

## Por qué shell scripting

La automatización es el superpoder del ingeniero de plataforma. Todo lo que hacés más de dos veces en la terminal merece ser un script. Los pipelines de CI/CD, los scripts de deploy, los cron jobs, los healthchecks — todo eso es shell scripting.

No necesitás ser un experto. Necesitás saber lo suficiente para escribir scripts que funcionen, sean legibles, y fallen de forma predecible.

---

## El shebang y permisos

Todo script de bash empieza con:

```bash
#!/bin/bash
```

Esto le dice al sistema qué intérprete usar. Sin esta línea, el sistema podría intentar ejecutarlo como sh (shell más básico) u otro intérprete.

Para ejecutar un script:
```bash
chmod +x mi-script.sh
./mi-script.sh

# O sin darle permisos:
bash mi-script.sh
```

---

## Variables

```bash
# Asignar (sin espacios alrededor del =)
NOMBRE="Matías"
NUMERO=42
RESULTADO=$(date)       # guardar output de un comando

# Usar (siempre con $, usar "" para proteger espacios)
echo "Hola $NOMBRE"
echo "El número es: ${NUMERO}"
echo "Hoy es: $RESULTADO"

# Variables de entorno del sistema
echo $HOME              # directorio home del usuario
echo $PATH              # rutas donde se buscan ejecutables
echo $USER              # usuario actual
echo $$                 # PID del proceso actual
echo $?                 # exit code del último comando (0 = éxito)
```

**Convención:** variables de entorno en MAYÚSCULAS, variables locales en minúsculas.

---

## Exit codes

Todo comando termina con un exit code:
- `0` → éxito
- `1-255` → error (el significado depende del programa)

```bash
ls /etc/hosts
echo $?          # 0 — archivo existe

ls /no-existe
echo $?          # 1 o 2 — no encontrado

# Uso en scripts:
if ls /etc/hosts; then
    echo "El archivo existe"
fi
```

---

## Condicionales

```bash
# if básico
if [ condición ]; then
    # comandos
elif [ otra-condición ]; then
    # comandos
else
    # comandos
fi

# Operadores de comparación para strings
[ "$A" = "$B" ]     # igual
[ "$A" != "$B" ]    # diferente
[ -z "$A" ]         # A está vacío
[ -n "$A" ]         # A no está vacío

# Operadores de comparación para números
[ $A -eq $B ]       # igual (equal)
[ $A -ne $B ]       # diferente (not equal)
[ $A -lt $B ]       # menor que (less than)
[ $A -gt $B ]       # mayor que (greater than)
[ $A -le $B ]       # menor o igual
[ $A -ge $B ]       # mayor o igual

# Operadores de archivos
[ -f archivo ]      # existe y es un archivo regular
[ -d directorio ]   # existe y es un directorio
[ -e ruta ]         # existe (cualquier tipo)
[ -r archivo ]      # es legible
[ -x archivo ]      # es ejecutable
```

Ejemplo real:
```bash
#!/bin/bash
ARCHIVO="/etc/hosts"

if [ -f "$ARCHIVO" ]; then
    echo "El archivo existe, tiene $(wc -l < $ARCHIVO) líneas"
else
    echo "El archivo no existe"
    exit 1
fi
```

---

## Loops

### for loop

```bash
# Iterar sobre una lista
for ITEM in uno dos tres cuatro; do
    echo "Item: $ITEM"
done

# Iterar sobre archivos
for ARCHIVO in /etc/*.conf; do
    echo "Configuración: $ARCHIVO"
done

# Iterar con rango numérico
for i in {1..10}; do
    echo "Número $i"
done

# C-style for loop
for ((i=0; i<5; i++)); do
    echo "i=$i"
done
```

### while loop

```bash
# Mientras la condición sea verdadera
CONTADOR=0
while [ $CONTADOR -lt 5 ]; do
    echo "Contador: $CONTADOR"
    CONTADOR=$((CONTADOR + 1))
done

# Leer un archivo línea por línea
while IFS= read -r LINEA; do
    echo "Línea: $LINEA"
done < mi-archivo.txt
```

---

## Funciones

```bash
# Definir una función
saludar() {
    local NOMBRE=$1         # $1 = primer argumento
    echo "Hola, $NOMBRE!"
}

# Llamar a la función
saludar "Matías"
saludar "Santiago"

# Función con exit code
verificar_archivo() {
    local RUTA=$1
    if [ -f "$RUTA" ]; then
        return 0    # éxito
    else
        return 1    # error
    fi
}

if verificar_archivo "/etc/hosts"; then
    echo "Archivo encontrado"
fi
```

---

## Argumentos del script

```bash
$0          # nombre del script
$1, $2...   # argumentos posicionales
$#          # número de argumentos
$@          # todos los argumentos como lista
$*          # todos los argumentos como string
```

Ejemplo:
```bash
#!/bin/bash
# Uso: ./script.sh nombre apellido

if [ $# -ne 2 ]; then
    echo "Uso: $0 <nombre> <apellido>"
    exit 1
fi

NOMBRE=$1
APELLIDO=$2
echo "Hola, $NOMBRE $APELLIDO"
```

---

## Pipes y redirección

```bash
# Redirección de output
comando > archivo.txt       # sobreescribir
comando >> archivo.txt      # agregar al final

# Redirección de stderr
comando 2> errores.txt      # solo errores
comando > output.txt 2>&1   # stdout y stderr al mismo archivo
comando 2>/dev/null         # descartar errores

# Pipes
ls /etc | grep ".conf" | wc -l    # contar archivos .conf
cat archivo.txt | sort | uniq     # ordenar y deduplicar
ps aux | grep python | awk '{print $2}'    # extraer PIDs de python
```

---

## Aritmética

```bash
SUMA=$((3 + 4))
RESULTADO=$((10 * SUMA))
MODULO=$((10 % 3))

# Incrementar
CONTADOR=$((CONTADOR + 1))
((CONTADOR++))          # también funciona
```

---

## set -e y buenas prácticas

```bash
#!/bin/bash
set -e          # salir inmediatamente si cualquier comando falla
set -u          # error si se usa variable no definida
set -o pipefail # error si cualquier parte de un pipe falla

# Con estos tres activos, el script falla rápido y limpio
```

**Siempre** poner `set -euo pipefail` al inicio de scripts de producción.

---

## trap — cleanup al salir

Con `set -e`, el script puede terminar abruptamente en cualquier punto. `trap` permite ejecutar código de limpieza cuando el script termina, sea por error, por señal, o normalmente.

```bash
#!/bin/bash
set -euo pipefail

# Definir función de cleanup
cleanup() {
    echo "Limpiando archivos temporales..."
    rm -f /tmp/mi-script-temp-*
}

# Registrar el cleanup para que corra al salir (EXIT cubre éxito, error, y señales)
trap cleanup EXIT

# El resto del script
TEMPFILE=$(mktemp /tmp/mi-script-temp-XXXX)
echo "datos" > "$TEMPFILE"
# Si algo falla aquí, cleanup() corre igual
```

`trap cleanup EXIT` garantiza que el cleanup corre sin importar cómo termine el script. Sin esto, un script que falla a mitad puede dejar archivos temporales, locks, o procesos huérfanos.

Señales útiles con `trap`:
- `EXIT` — cualquier salida (error, éxito, Ctrl+C)
- `ERR` — solo cuando un comando falla (complementa `set -e`)
- `INT` — Ctrl+C

---

## cron — tareas programadas

```bash
crontab -e      # editar las tareas del usuario actual
crontab -l      # listar tareas actuales
```

Formato de crontab:
```
# .---------------- minuto (0-59)
# |  .------------- hora (0-23)
# |  |  .---------- día del mes (1-31)
# |  |  |  .------- mes (1-12)
# |  |  |  |  .---- día de la semana (0-6, domingo=0)
# |  |  |  |  |
# *  *  *  *  *  comando

0 * * * *       /ruta/al/script.sh    # cada hora en punto
0 0 * * *       /ruta/al/script.sh    # cada día a medianoche
0 9 * * 1-5     /ruta/al/script.sh    # lunes a viernes a las 9am
*/15 * * * *    /ruta/al/script.sh    # cada 15 minutos
```

---

## Por qué le importa esto a un SWE

Los scripts de bash son el pegamento de DevOps. Los pipelines de GitHub Actions son scripts de bash. Los entrypoints de contenedores Docker son scripts de bash. Los scripts de deploy, los healthchecks, los backups automáticos — todo es bash.

Un ingeniero que no puede escribir un script de bash simple tiene que hacer cosas manualmente que sus compañeros automatizan. Esa brecha se acumula.
