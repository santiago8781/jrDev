# Ejercicios — Sesión 03: Procesos y Señales

---

## Ejercicio 1: Exploración de procesos

1. Correr `ps aux` y encontrar:
   - El proceso con mayor consumo de CPU en este momento
   - El proceso con mayor consumo de memoria
   - Tu shell actual (bash o zsh) — ¿cuál es su PID?

2. Usar `pstree -p` para ver el árbol de procesos. Encontrar tu shell en el árbol y seguir la cadena hacia arriba hasta llegar a PID 1. ¿Qué procesos intermedios hay?

3. ¿Cuántos procesos están corriendo en tu sistema ahora mismo?
   ```bash
   ps aux | wc -l
   ```

---

## Ejercicio 2: /proc en acción

1. Encontrar el PID de tu shell actual:
   ```bash
   echo $$
   ```

2. Explorar el directorio de ese proceso en `/proc`:
   ```bash
   cat /proc/$$/status
   ```
   Anotar: State, Pid, PPid, Uid, VmRSS (memoria RAM usada).

3. ¿Cuántos file descriptors tiene tu shell abiertos?
   ```bash
   ls /proc/$$/fd
   ```
   ¿Qué son los descriptores 0, 1, y 2?

4. Ver el comando completo con que fue iniciado:
   ```bash
   cat /proc/$$/cmdline | tr '\0' ' '
   ```

---

## Ejercicio 3: Señales

1. Abrir una segunda terminal. En la terminal 1, iniciar un proceso que no termine:
   ```bash
   sleep 300 &
   echo "PID del sleep: $!"
   ```

2. Desde la terminal 2, verificar que el proceso existe:
   ```bash
   ps aux | grep sleep
   ```

3. Enviar SIGTERM:
   ```bash
   kill <PID>
   ```
   Verificar en la terminal 1 que el proceso terminó.

4. Repetir el experimento pero esta vez usar `sleep 300` (sin `&`), y matarlo con Ctrl+C desde la misma terminal. ¿Qué señal envía Ctrl+C?

5. **Experimento con SIGSTOP/SIGCONT:**
   ```bash
   sleep 300 &
   SLEEP_PID=$!
   kill -STOP $SLEEP_PID    # detener el proceso
   ps aux | grep sleep       # ¿qué estado tiene?
   kill -CONT $SLEEP_PID    # continuar
   kill $SLEEP_PID           # terminar
   ```

---

## Ejercicio 4: top interactivo

1. Abrir `top` y mantenerlo abierto.
2. En otra terminal, iniciar un proceso intensivo:
   ```bash
   # Generar carga de CPU (correr por 30 segundos)
   dd if=/dev/zero of=/dev/null &
   ```
3. Volver a `top` y ordenar por CPU (tecla `P`). ¿Aparece el proceso `dd`?
4. Desde `top`, matar el proceso `dd` usando la tecla `k` y su PID.
5. ¿Cuánta memoria (RSS) consume tu editor de texto (nvim) cuando está abierto?

---

## Ejercicio 5: systemd (si el sistema usa systemd)

```bash
systemctl --version    # confirmar que systemd está disponible
```

1. Ver el estado de un servicio del sistema:
   ```bash
   systemctl status ssh    # o sshd en algunos sistemas
   ```
   Interpretar el output: ¿está activo? ¿cuándo inició? ¿cuántas veces se reinició?

2. Ver los logs de ese servicio desde hace 30 minutos:
   ```bash
   journalctl -u ssh --since "30 minutes ago"
   ```

3. Listar todos los servicios activos:
   ```bash
   systemctl list-units --type=service --state=running
   ```
   ¿Cuántos servicios están corriendo?

4. ¿Qué diferencia hay entre `systemctl restart` y `systemctl reload`? ¿Cuándo usarías cada uno?

---

## Ejercicio 6: Procesos zombie (simulación)

Este ejercicio es de observación — no necesitás crear zombies reales.

1. Buscar si hay algún zombie en el sistema:
   ```bash
   ps aux | grep 'Z'
   ```

2. Leer la columna STAT de `ps aux` para 5 procesos diferentes. ¿Qué estados encontrás (S, R, D, I)?

3. Explicar con tus palabras: ¿por qué no podés matar un proceso zombie con `kill -9`?

---

## Entrega

Archivo `respuestas.md` con comandos, outputs clave, y respuestas.

PR con rama `feat/JRDEV-NNN-sesion-03-linux-procesos`.
