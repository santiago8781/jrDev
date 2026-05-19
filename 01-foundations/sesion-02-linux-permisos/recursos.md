# Recursos — Sesión 02: Permisos y Usuarios

## Man pages esenciales

```bash
man chmod      # opciones completas
man chown
man sudo
man 5 passwd   # formato del archivo /etc/passwd
```

## Referencia rápida de permisos

| Octal | Simbólico | Uso típico |
|---|---|---|
| 600 | rw------- | Claves privadas SSH, archivos con contraseñas |
| 644 | rw-r--r-- | Archivos de configuración, archivos de texto |
| 755 | rwxr-xr-x | Directorios, scripts ejecutables |
| 700 | rwx------ | Directorios privados |
| 777 | rwxrwxrwx | Nunca en producción |

## Para profundizar (opcional)

- `man 5 sudoers` — formato completo del archivo sudoers
- Buscar "Linux file permissions explained" en cualquier fuente — hay buenos diagramas visuales del modelo rwx
