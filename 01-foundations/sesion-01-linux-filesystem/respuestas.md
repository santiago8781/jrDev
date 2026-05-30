## Ejercicio 1: Exploración de la jerarquía
ej 1.1
    total 10 dir

ej 1.2  
    127.0.0.1
    direccion ipv4 que es la de mi mac con alias de localhost 
    ahora entiendo que cuando escribo localhost port 'x' me estoy refiriendo a mi ip como un alias 

    255.255.255.255
    direccion para comunicarse con todos los dispositivos de la red 

    ::1
    es el localhost pero ipv6

ej 1.3
```bash 
    find /etc -name "*.conf" | wc -l
 ``` 
    59 archivos
    NOTA:
    Le modifique la parte de la ruta añadiendo /etc/ un -> '/' porque o sino no me retornaba nada 
    porque solo poner /etc es un enlace simbolico a private/etc y no la ruta que quiero listar

ej 1.4
    /Users/matiassinchi/

## Ejercicio 2: El filesystem virtual /proc
ej 2.1
    ```bash 
    sysctl -a | grep cpu
    ``` 
    -> 8 cores

ej 2.2
    ```bash 
    sysctl -a | grep ram
    ``` 
    -> 8192 mb total

    ```bash 
    top -l 1 | grep PhysMem
    ``` 
    -> 195M unused

ej 2.3
    ```bash 
        ps aux 
        lsof -p 97849
    ``` 

ej 2.4
    primer número = tiempoToltal activo 
    segundo número = tiempoTotal inactivo 

    en macOS -> command= uptime

## Ejercicio 3: Inodos
    ejercicio de inodo, se creo un softlink y un hardlink de un archivo, se elimino el archivo original y el hardlink se mantiene vivo porque un Hlink funciona como un una nueva entrada con el mismo inodo que el archivo original, y el Slink dejo de funcionr porque este solo apunta al archivo original y tiene un inodo diferente.

## Ejercicio 4: El agujero negro
ej 4.1
     entendiendo dev/null
    ls /etc > /dev/null     # DESVIA la salida del comando se puede usar el $? para el return de alguna respuesta silenciada
    cat archivo > /dev/null # evita que VEAS el contenido
    echo "hola" > /dev/null # texto "hola" desaparece, pero es nuevo texto

ej 4.2 
    ```2>/dev/null``` hace que se oculten los errores

ej 4.3
    lo usaria de ahora en adelante pera poder hacer sripts que funcionen de forma sileciosa sin resulatdos en la terminal 

## Ejercicio 5: Busqueda practica 
ej 5.1
    hay 27 archivos modificados en las ultimas 24 horas 

ej 5.2
    se uso stat para buscarlo en mac 
    el archivo mas grande es:
    210622336 /usr/local/mysql-9.0.1-macos14-arm64/bin/mysqld-debug

ej 5.3
    se supone que en linux /bin es un directorio simbolico que apunta a otros directorios donde se tiene los archivos reales, pero en macOS que tengo el 26.5 el directorio /bin tiene los archivos reales por eso cuando hacia un ls -l me salia -rwxr 

NOTA: se hace el cambio a de nombre de rama con el nombre sugerido:
git branch -m lesson-01 feat/JRDEV-NNN-sesion-01-linux-filesystem 