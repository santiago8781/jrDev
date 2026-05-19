# Sesión 03 — Linux: Procesos y Señales

## Qué es un proceso

Un proceso es un programa en ejecución. Cuando corrés `python app.py`, el kernel crea un proceso: le asigna memoria, un PID (Process ID), y empieza a ejecutar el código.

Todo proceso tiene:
- **PID:** identificador único numérico
- **PPID:** PID del proceso padre (todo proceso tiene uno, excepto `init`/`systemd` con PID 1)
- **UID/GID:** con qué usuario y grupo corre — define qué puede acceder
- **Estado:** Running, Sleeping, Stopped, Zombie

---

## El árbol de procesos

En Linux los procesos forman un árbol. Todo proceso es creado por otro (su padre), usando la syscall `fork()`.

```
PID 1: systemd
├── PID 234: sshd
│   └── PID 891: bash (tu sesión SSH)
│       └── PID 1045: python app.py
└── PID 301: nginx
    ├── PID 302: nginx worker
    └── PID 303: nginx worker
```

```bash
pstree -p          # ver el árbol completo con PIDs
```

---

## Comandos para inspeccionar procesos

### ps — Process Status

```bash
ps aux
# USER  PID %CPU %MEM    VSZ   RSS TTY  STAT START   TIME COMMAND
# root    1  0.0  0.1 168000  9000 ?    Ss   10:00   0:01 /sbin/init

# Campos clave:
# %CPU  → porcentaje de CPU
# %MEM  → porcentaje de memoria RAM
# RSS   → memoria RAM usada (en KB)
# STAT  → estado del proceso
# TIME  → tiempo total de CPU consumido
```

Estados del proceso (columna STAT):
- `R` — Running o Runnable
- `S` — Sleeping (esperando algo)
- `D` — Disk sleep (esperando I/O, no interrumpible)
- `T` — Stopped (detenido con SIGSTOP)
- `Z` — Zombie

```bash
ps aux | grep python          # buscar proceso específico
ps aux --sort=-%cpu | head    # ordenar por CPU
ps aux --sort=-%mem | head    # ordenar por memoria
```

### top / htop

```bash
top              # monitor interactivo en tiempo real
# Teclas útiles dentro de top:
# q → salir
# k → matar proceso (pide PID)
# M → ordenar por memoria
# P → ordenar por CPU
```

`htop` es top mejorado con colores y navegación con teclas de flecha. Si no está instalado: `sudo apt install htop` o `brew install htop`.

---

## /proc/PID — el proceso como archivo

Cada proceso tiene un directorio en `/proc` con toda su información:

```bash
ls /proc/1234/
# cmdline   cwd   environ   exe   fd   maps   mem   net   status   task
```

Archivos importantes:
```bash
cat /proc/1234/cmdline     # comando completo con argumentos (separados por \0)
cat /proc/1234/status      # estado, memoria, PID, PPID, UID
ls -la /proc/1234/exe      # symlink al binario ejecutable
ls /proc/1234/fd/          # file descriptors abiertos
cat /proc/1234/environ     # variables de entorno
```

---

## Señales (Signals)

Las señales son mensajes que el sistema operativo o un proceso envía a otro proceso. Son la forma de comunicarse con un proceso en ejecución.

| Señal | Número | Significado | Se puede ignorar |
|---|---|---|---|
| SIGTERM | 15 | Terminar (por favor) | Sí |
| SIGKILL | 9 | Terminar (ahora, sin excusas) | No |
| SIGHUP | 1 | Colgar (hangup) — recarga config | Sí |
| SIGINT | 2 | Interrupción — es lo que hace Ctrl+C | Sí |
| SIGSTOP | 19 | Detener el proceso | No |
| SIGCONT | 18 | Continuar un proceso detenido | — |

### kill — enviar señales

```bash
kill 1234             # envía SIGTERM (15) al PID 1234
kill -9 1234          # envía SIGKILL — garantiza que el proceso muere
kill -HUP 1234        # envía SIGHUP — útil para recargar configuración
kill -15 1234         # explícito: SIGTERM

pkill python          # matar por nombre de proceso
killall nginx         # matar todos los procesos con ese nombre
```

**Regla:** siempre intentar SIGTERM primero. Usar SIGKILL solo si SIGTERM no funciona después de unos segundos. SIGKILL no le da al proceso oportunidad de limpiar (cerrar archivos, conexiones, etc.).

---

## Procesos en background y foreground

```bash
python app.py &          # iniciar en background, libera la terminal
jobs                     # listar procesos en background de esta sesión
fg                       # traer el último proceso al foreground
fg %2                    # traer el job número 2 al foreground
bg                       # enviar al background un proceso detenido con Ctrl+Z

Ctrl+Z                   # detener el proceso actual (SIGSTOP) y ponerlo en background
Ctrl+C                   # interrumpir el proceso actual (SIGINT)
```

---

## Procesos Zombie

Un proceso zombie es un proceso que terminó de ejecutarse pero su entrada sigue en la tabla de procesos porque el proceso padre no leyó su exit code con `wait()`.

```bash
ps aux | grep 'Z'        # ver zombies
```

Los zombies no consumen CPU ni memoria real, pero sí consumen un PID. Demasiados zombies pueden agotar los PIDs disponibles.

La causa raíz siempre es un bug en el proceso padre que no llama a `wait()`. Matar el hijo zombie no funciona — hay que matar al padre para que el sistema limpie.

---

## systemd — el gestor de servicios

En Linux moderno, los servicios (nginx, docker, postgresql) son gestionados por `systemd` (PID 1).

```bash
systemctl status nginx            # ver estado de un servicio
systemctl start nginx             # iniciar
systemctl stop nginx              # detener
systemctl restart nginx           # reiniciar
systemctl reload nginx            # recargar config sin reiniciar (SIGHUP)
systemctl enable nginx            # iniciar automáticamente al boot
systemctl disable nginx           # no iniciar al boot

journalctl -u nginx               # ver logs del servicio nginx
journalctl -u nginx -f            # seguir los logs en tiempo real
journalctl -u nginx --since "1h ago"
```

---

## Por qué le importa esto a un SWE

En un incidente real:
1. `ps aux` o `top` te dice qué proceso está consumiendo recursos
2. `/proc/PID/status` te dice qué está haciendo ese proceso
3. `kill -HUP` recarga la configuración de nginx sin downtime
4. `journalctl -u servicio -f` te muestra logs en tiempo real mientras investigás
5. Saber la diferencia entre SIGTERM y SIGKILL te salva de corromper datos

Un proceso mal matado (SIGKILL a una base de datos) puede dejar archivos de datos corruptos. SIGTERM le da la oportunidad de hacer flush y cerrar correctamente.
