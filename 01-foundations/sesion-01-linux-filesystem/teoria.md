# Sesión 01 — Linux: Filesystem y Jerarquía

## El principio fundamental: todo es un archivo

En Linux, casi todo se representa como un archivo: un documento de texto, un disco duro, un proceso corriendo, una conexión de red, un dispositivo USB. Esto no es una metáfora — es la arquitectura real del sistema.

Lo que esto significa en la práctica: las mismas herramientas que usás para leer un archivo de texto (`cat`, `less`, `grep`) las podés usar para inspeccionar hardware, procesos, y configuración del sistema.

---

## El árbol de directorios

Linux tiene una jerarquía única que arranca desde `/` (la raíz). No existen "discos C:" ni "discos D:". Todo cuelga de `/`.

```
/
├── bin/       Comandos esenciales del sistema (ls, cp, mv, cat)
├── etc/       Configuración del sistema — todo en texto plano
├── home/      Directorios personales de usuarios (/home/matias)
├── proc/      Sistema de archivos virtual — estado del kernel y procesos
├── var/       Datos variables: logs, bases de datos, colas de mail
├── tmp/       Archivos temporales — se borra en cada reinicio
├── usr/       Programas instalados por el usuario
├── lib/       Librerías compartidas del sistema
├── dev/       Dispositivos: discos, terminales, cámara, USB
└── root/      Home del usuario root (no es /home/root)
```

### Los más importantes para un SWE

**`/etc`** — La carpeta de configuración. Cada servicio que instalás deja su configuración acá.
- `/etc/hosts` — mapa de hostnames a IPs (se evalúa antes que DNS)
- `/etc/passwd` — lista de usuarios del sistema
- `/etc/cron.d/` — tareas programadas del sistema

**`/proc`** — Un filesystem virtual generado en memoria por el kernel. No existe en disco.
- `/proc/cpuinfo` — información de la CPU
- `/proc/meminfo` — uso de memoria
- `/proc/1234/` — todo sobre el proceso con PID 1234
- `/proc/net/tcp` — conexiones de red activas

**`/var/log`** — Logs del sistema. Si algo falla, acá es el primer lugar donde mirar.
- `/var/log/syslog` o `/var/log/messages` — log general del sistema
- `/var/log/auth.log` — intentos de login

**`/dev`** — Dispositivos representados como archivos.
- `/dev/null` — el agujero negro: todo lo que se escribe acá desaparece
- `/dev/sda` — primer disco del sistema
- `/dev/tty` — terminal actual

---

## Inodos (inodes)

Cada archivo en Linux tiene dos partes:
1. **El nombre** — guardado en el directorio
2. **El inodo** — la ficha técnica del archivo (permisos, dueño, tamaño, ubicación en disco)

El nombre apunta al inodo. El inodo apunta a los datos.

```
Directorio:    "config.txt" → inodo 4829
Inodo 4829:    permisos=644, dueño=matias, tamaño=1024, bloques=[12,13,14]
```

Esto explica por qué dos nombres pueden apuntar al mismo archivo (hard links) — comparten el mismo inodo.

Comandos útiles:
```bash
ls -i archivo.txt          # muestra el número de inodo
stat archivo.txt           # muestra toda la info del inodo
df -i                      # muestra uso de inodos por filesystem
```

---

## Hard links vs Soft links

**Hard link:** otro nombre para el mismo inodo. Ambos apuntan a los mismos datos.
```bash
ln archivo.txt copia.txt
```
Si borrás `archivo.txt`, los datos siguen existiendo a través de `copia.txt`.

**Soft link (symlink):** un archivo que contiene la ruta a otro archivo. Como un acceso directo.
```bash
ln -s /etc/hosts mis-hosts
```
Si borrás el archivo original, el symlink queda "roto".

```bash
ls -la /usr/bin/python3    # probablemente es un symlink
```

---

## Navegación esencial

```bash
pwd                        # dónde estoy ahora
ls -la                     # listar con detalles y archivos ocultos
cd /etc                    # ir a /etc
cd ~                       # ir al home del usuario
cd -                       # volver al directorio anterior
find /etc -name "*.conf"   # buscar archivos .conf en /etc
find . -type f -size +1M   # archivos mayores a 1MB en el directorio actual
```

---

## Por qué le importa esto a un SWE

Cuando algo falla en producción:
- Los logs están en `/var/log`
- La configuración del servicio está en `/etc`
- El estado del proceso está en `/proc/PID`
- Los archivos temporales que pueden estar llenando el disco están en `/tmp` o `/var`

Saber dónde buscar es la diferencia entre resolver un incidente en 5 minutos y en 2 horas.
