# Recursos — Sesión 03: Procesos y Señales

## Man pages esenciales

```bash
man ps
man kill
man signal      # o man 7 signal — lista completa de señales
man systemctl
man journalctl
```

## Referencia de señales

| Señal | Núm | Uso |
|---|---|---|
| SIGTERM | 15 | Terminar limpiamente — siempre intentar primero |
| SIGKILL | 9 | Forzar terminación — último recurso |
| SIGHUP | 1 | Recargar configuración (nginx, sshd) |
| SIGINT | 2 | Ctrl+C |
| SIGSTOP | 19 | Pausar proceso |
| SIGCONT | 18 | Reanudar proceso pausado |

## Comandos de referencia rápida

```bash
ps aux                          # todos los procesos
ps aux --sort=-%cpu | head      # top 10 por CPU
ps aux --sort=-%mem | head      # top 10 por memoria
pstree -p                       # árbol con PIDs

kill -15 <PID>                  # SIGTERM
kill -9 <PID>                   # SIGKILL
pkill -f "nombre del proceso"   # matar por nombre/patrón

cat /proc/<PID>/status          # estado del proceso
ls /proc/<PID>/fd               # file descriptors abiertos
cat /proc/<PID>/cmdline | tr '\0' ' '  # comando completo

systemctl status <servicio>
systemctl restart <servicio>
journalctl -u <servicio> -f     # logs en tiempo real
```

## Para profundizar (opcional)

- `man 5 proc` — documentación completa del filesystem /proc
- Buscar "Linux process states" — hay buenos diagramas de la máquina de estados (R/S/D/Z/T)
