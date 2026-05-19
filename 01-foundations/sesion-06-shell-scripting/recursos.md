# Recursos — Sesión 06: Shell Scripting

## Referencia rápida

```bash
# Variables
VAR="valor"           # asignar
$VAR / ${VAR}         # usar
$1 $2 ... $#          # argumentos
$? $$ $0              # exit code / PID / nombre del script

# Condicionales de archivos
[ -f archivo ]        # es archivo regular
[ -d dir ]            # es directorio
[ -e ruta ]           # existe
[ -x archivo ]        # es ejecutable

# Comparación de strings
[ "$A" = "$B" ]
[ -z "$A" ]           # vacío
[ -n "$A" ]           # no vacío

# Comparación de números
[ $A -eq $B ]         # igual
[ $A -lt $B ]         # menor que
[ $A -gt $B ]         # mayor que

# Aritmética
$((expresión))
```

## Buenas prácticas siempre

```bash
#!/bin/bash
set -euo pipefail

# Variables en quotes cuando tienen espacios
echo "$VARIABLE"

# Rutas absolutas en scripts de cron
/usr/bin/python3 /home/usuario/script.py
```

## Debugging

```bash
bash -n script.sh      # verificar sintaxis sin ejecutar
bash -x script.sh      # ejecutar con tracing (ver cada comando)
set -x                 # activar tracing dentro del script
set +x                 # desactivar tracing
```

## crontab

```
# crontab -e para editar
# min hora dia mes diasemana comando
0 2 * * *    /ruta/script.sh >> /var/log/script.log 2>&1
```

## Man pages

```bash
man bash           # manual completo de bash (muy largo, usar /busqueda)
man crontab
man test           # todos los operadores de [ ]
```

## Para profundizar (opcional)

- **"The Linux Command Line"** — capítulos 24-36 (shell scripting completo)
- `shellcheck` — herramienta que analiza tu script y sugiere mejoras. `brew install shellcheck`
- `explainshell.com` — pegar cualquier comando y te explica cada parte
