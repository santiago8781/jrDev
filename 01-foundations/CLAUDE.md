# CLAUDE.md — 01 Foundations

Track de fundamentos del programa jrDev. Prerequisito para todos los demás tracks.

## Propósito

Desarrollar las habilidades base que todo ingeniero de software usa todos los días: navegar y operar Linux, editar con eficiencia en Vim, automatizar con shell scripts, y entender Git a fondo — no solo los comandos, sino cómo funciona por dentro.

## Cómo Usar Este Repo

Cada sesión tiene tres archivos:
- `teoria.md` — leer antes o durante la sesión 1:1
- `ejercicios.md` — completar de forma autónoma después de la sesión
- `recursos.md` — material de referencia y lecturas opcionales

El flujo esperado:
1. El mentor introduce el tema en la sesión 1:1
2. El estudiante lee `teoria.md` para reforzar
3. El estudiante completa `ejercicios.md` y abre un PR por sesión
4. El mentor hace code review del PR

## Sesiones

| # | Tema | Prerequisito |
|---|---|---|
| 01 | Linux: Filesystem y Jerarquía | Ninguno |
| 02 | Linux: Permisos y Usuarios | Sesión 01 |
| 03 | Linux: Procesos y Señales | Sesión 02 |
| 04 | Vim: Modos y Movimiento Básico | Sesión 01 |
| 05 | Vim: Motions Avanzados | Sesión 04 |
| 06 | Shell Scripting | Sesiones 01-03 |
| 07 | Git Internals | Sesiones 01-03 |

## Convenciones de PR

Una rama por sesión:
```
feat/JRDEV-NNN-sesion-01-linux-filesystem
```

El PR debe incluir en la descripción:
- Qué ejercicios completaste
- Qué fue lo más difícil
- Una pregunta que te quedó

## Criterio de Completitud del Track

El track está completo cuando los 7 PRs están mergeados y el estudiante puede pasar la evaluación práctica de Nivel 0 → 1 definida en `jrDev/mentor-playbook/rubrica-evaluacion.md`.
