# Ejercicios — Sesión 02: Permisos y Usuarios

Guardar comandos y outputs relevantes en `respuestas.md`. Abrir PR al terminar.

---

## Ejercicio 1: Leer permisos

1. Correr `ls -la /etc/` y elegir 5 archivos con permisos diferentes. Para cada uno:
   - Escribir los permisos en formato `rwxr-xr-x`
   - Convertir a notación octal
   - Explicar quién puede leerlo, modificarlo, ejecutarlo

2. ¿Qué permisos tiene `/etc/shadow`? ¿Por qué tiene esos permisos y no `644`?

3. Encontrar al menos un archivo con SUID activo en `/usr/bin`:
   ```bash
   find /usr/bin -perm -4000
   ```
   Elegir uno y explicar por qué necesita SUID.

**Criterio de éxito:** Podés leer la columna de permisos de `ls -la` sin pensar.

---

## Ejercicio 2: chmod en la práctica

1. Crear un script de prueba:
   ```bash
   echo '#!/bin/bash
   echo "hola desde el script"' > mi-script.sh
   ```

2. Intentar ejecutarlo antes de darle permisos:
   ```bash
   ./mi-script.sh
   ```
   ¿Qué error aparece?

3. Dar permisos de ejecución solo al dueño:
   ```bash
   chmod u+x mi-script.sh
   ls -la mi-script.sh
   ./mi-script.sh
   ```

4. Cambiar a `755` usando notación octal. ¿Qué cambia en `ls -la`?

5. ¿Cuál es la diferencia práctica entre `chmod 755` y `chmod 777` para un script? ¿Por qué `777` es peligroso en producción?

---

## Ejercicio 3: Usuarios y /etc/passwd

1. Ver el contenido de `/etc/passwd`:
   ```bash
   cat /etc/passwd
   ```
   Encontrar tu usuario. ¿Cuál es tu UID? ¿Cuál es tu shell por defecto?

2. ¿Qué usuarios tienen `/bin/false` o `/usr/sbin/nologin` como shell? ¿Por qué existen esos usuarios?

3. Correr `id` y `groups`. ¿A qué grupos pertenecés? ¿Para qué sirve el grupo `sudo` o `wheel`?

4. ¿Qué usuario tiene UID 0? ¿Por qué el UID importa y no solo el nombre?

---

## Ejercicio 4: Claves SSH y permisos correctos

Este ejercicio simula un error real que los desarrolladores cometen frecuentemente.

1. Si no tenés una clave SSH, generarla:
   ```bash
   ssh-keygen -t ed25519 -C "tu@email.com"
   ```

2. Ver los permisos actuales del directorio y la clave:
   ```bash
   ls -la ~/.ssh/
   ```
   ¿Qué permisos tienen `id_ed25519` y `id_ed25519.pub`?

3. Cambiar los permisos de la clave privada a algo inseguro y observar qué pasa:
   ```bash
   chmod 644 ~/.ssh/id_ed25519
   ssh -T git@github.com
   ```
   ¿Qué error da SSH?

4. Restaurar los permisos correctos:
   ```bash
   chmod 600 ~/.ssh/id_ed25519
   ```
   ¿Por qué SSH se niega a usar una clave con permisos `644`?

---

## Ejercicio 5: umask

1. Ver la umask actual:
   ```bash
   umask
   ```

2. Crear un archivo y un directorio:
   ```bash
   touch nuevo-archivo.txt
   mkdir nuevo-directorio
   ls -la nuevo-archivo.txt nuevo-directorio
   ```
   ¿Los permisos coinciden con lo que predice la umask?

3. Cambiar temporalmente la umask y crear otro archivo:
   ```bash
   umask 077
   touch archivo-privado.txt
   ls -la archivo-privado.txt
   ```
   ¿Qué permisos tiene ahora? ¿Cuándo usarías esta umask?

---

## Entrega

Archivo `respuestas.md` con comandos, outputs, y respuestas a cada pregunta.

PR con rama `feat/JRDEV-NNN-sesion-02-linux-permisos`.
