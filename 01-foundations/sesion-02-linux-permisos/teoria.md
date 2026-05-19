# Sesión 02 — Linux: Permisos y Usuarios

## Por qué existen los permisos

Linux es un sistema multiusuario. Nació en entornos donde muchas personas comparten la misma máquina. Los permisos son el mecanismo que garantiza que el proceso de un usuario no pueda leer, modificar, o ejecutar lo que pertenece a otro.

En producción esto importa por seguridad: si una aplicación es comprometida, los permisos limitan el daño. Un proceso que corre como usuario sin privilegios no puede borrar `/etc/passwd`.

---

## Usuarios y Grupos

Todo archivo pertenece a un **usuario** y a un **grupo**.

```bash
ls -la /etc/hosts
# -rw-r--r-- 1 root root 185 Jan 10 12:00 /etc/hosts
#             ^    ^    ^
#             |    |    tamaño
#             |    grupo
#             usuario dueño
```

### /etc/passwd

Contiene la lista de todos los usuarios del sistema. No guarda contraseñas (eso va en `/etc/shadow`).

```
matias:x:1000:1000:Matias Sinchi:/home/matias:/bin/bash
  ^    ^ ^    ^    ^              ^             ^
  |    | |    |    |              home dir      shell
  |    | |    |    nombre completo
  |    | |    GID (Group ID)
  |    | UID (User ID)
  |    x = contraseña en /etc/shadow
  nombre de usuario
```

Comandos útiles:
```bash
whoami                    # qué usuario soy
id                        # UID, GID, y grupos del usuario actual
groups                    # grupos a los que pertenezco
cat /etc/passwd           # lista de usuarios
```

---

## El modelo de permisos rwx

Cada archivo tiene tres sets de permisos:

```
-rwxr-xr--
^           tipo: - archivo, d directorio, l symlink
 ^^^        permisos del dueño (owner)
    ^^^     permisos del grupo
       ^^^  permisos de otros (others)
```

Cada set tiene tres bits:
- `r` — read (leer)
- `w` — write (escribir/modificar)
- `x` — execute (ejecutar si es archivo, entrar si es directorio)
- `-` — permiso no otorgado

### Notación octal

Cada bit tiene un valor: r=4, w=2, x=1.

| Binario | Octal | Permisos |
|---|---|---|
| 111 | 7 | rwx |
| 110 | 6 | rw- |
| 101 | 5 | r-x |
| 100 | 4 | r-- |
| 000 | 0 | --- |

Ejemplos comunes:
- `644` → rw-r--r-- (archivos normales, config files)
- `755` → rwxr-xr-x (directorios, scripts ejecutables)
- `600` → rw------- (archivos privados, claves SSH)
- `777` → rwxrwxrwx (nunca en producción — todos pueden todo)

---

## chmod — cambiar permisos

```bash
# Notación octal
chmod 644 archivo.txt
chmod 755 script.sh

# Notación simbólica
chmod u+x script.sh        # agregar execute al dueño (user)
chmod g-w archivo.txt      # quitar write al grupo
chmod o+r archivo.txt      # agregar read a otros
chmod a+x script.sh        # agregar execute a todos (all)

# Recursivo
chmod -R 755 /mi/directorio
```

---

## chown — cambiar dueño

```bash
chown matias archivo.txt              # cambiar dueño
chown matias:developers archivo.txt   # cambiar dueño y grupo
chown -R matias:web /var/www          # recursivo
```

Solo root puede hacer `chown`.

---

## sudo — ejecutar como root

`sudo` permite a usuarios autorizados ejecutar comandos como root (o como otro usuario).

```bash
sudo cat /etc/shadow       # ver contraseñas cifradas (solo root)
sudo systemctl restart nginx
sudo chown root:root archivo.txt
```

Quién puede usar sudo está definido en `/etc/sudoers`. No editar ese archivo directamente — usar `visudo` que valida la sintaxis antes de guardar.

```bash
sudo visudo
```

---

## umask — permisos por defecto

Cuando creás un archivo nuevo, los permisos iniciales se calculan restando la `umask` a los permisos máximos.

```bash
umask                      # ver la umask actual (típicamente 022)
```

Con `umask 022`:
- Archivo nuevo → 666 - 022 = **644** (rw-r--r--)
- Directorio nuevo → 777 - 022 = **755** (rwxr-xr-x)

---

## Permisos especiales

**SUID (Set User ID):** cuando se ejecuta el archivo, corre con los permisos del dueño, no del que lo ejecuta.
```bash
ls -la /usr/bin/passwd
# -rwsr-xr-x   ← la 's' en lugar de 'x' indica SUID
```
`passwd` necesita modificar `/etc/shadow` (solo root puede), pero cualquier usuario puede cambiar su propia contraseña. SUID lo hace posible.

**Sticky bit:** en directorios, solo el dueño del archivo puede borrarlo, aunque otros tengan write en el directorio.
```bash
ls -la /tmp
# drwxrwxrwt   ← la 't' indica sticky bit
```
`/tmp` es escribible por todos, pero nadie puede borrar los archivos de otro.

---

## Por qué le importa esto a un SWE

- Archivos de configuración con contraseñas deben ser `600` — si son `644`, cualquier usuario del sistema puede leerlos
- Scripts de deploy deben ser `755` para ejecutarse, pero no `777`
- Las claves SSH en `~/.ssh/` deben ser `600` — si no, SSH se niega a usarlas
- Un proceso que corre como root tiene acceso a todo — los servicios en producción deben correr con usuarios dedicados de mínimo privilegio
