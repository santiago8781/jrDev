# Sesión 01 — Docker: Build y Buenas Prácticas

## Por qué Docker

Antes de Docker, el problema clásico era: "en mi máquina funciona". El código corría en la laptop del desarrollador, pero fallaba en el servidor porque las versiones de Python eran distintas, faltaba una dependencia del sistema, o la variable de entorno de producción estaba mal seteada.

Docker resuelve esto empaquetando la aplicación junto con todo lo que necesita para correr: el runtime, las dependencias, la configuración de sistema. El resultado se llama **imagen**. Cuando ejecutás esa imagen, obtenés un **contenedor** — un proceso aislado que se comporta igual en cualquier máquina que tenga Docker.

Para un ingeniero de plataforma, Docker es infraestructura básica. Todo lo que despliegues en AWS, GCP, o cualquier cloud va a correr en contenedores.

---

## Imágenes y contenedores

La distinción es importante:

- Una **imagen** es un template inmutable. Es el plano del edificio.
- Un **contenedor** es una instancia de esa imagen corriendo. Es el edificio construido.

Podés tener una imagen y correr cinco contenedores a partir de ella simultáneamente. Cada contenedor es independiente — lo que pasa dentro de uno no afecta a los otros ni a la imagen original.

---

## El Dockerfile

El `Dockerfile` es el script que le dice a Docker cómo construir tu imagen. Cada instrucción crea una **capa** en la imagen final.

### Instrucciones esenciales

```dockerfile
# FROM: la imagen base — el punto de partida
FROM python:3.11-slim

# WORKDIR: define el directorio de trabajo dentro del contenedor
# Si no existe, Docker lo crea. Todos los COPY, RUN, CMD
# siguientes operan relativos a este directorio.
WORKDIR /app

# COPY: copia archivos del host al contenedor
# Sintaxis: COPY <fuente-en-host> <destino-en-contenedor>
COPY requirements.txt .

# RUN: ejecuta un comando durante el build
# Cada RUN crea una nueva capa — esto importa para el cache
RUN pip install --no-cache-dir -r requirements.txt

# COPY del código fuente — después de instalar dependencias
COPY . .

# EXPOSE: documenta qué puerto escucha el contenedor
# No abre el puerto — es solo metadata
EXPOSE 8080

# CMD: el comando por defecto cuando se corre el contenedor
# Formato array (recomendado): evita que el proceso corra como subproceso de shell
CMD ["python", "app.py"]
```

### CMD vs ENTRYPOINT

Esta diferencia confunde mucho al principio.

**CMD** define el comando por defecto. Puede sobreescribirse completamente al hacer `docker run`:
```bash
docker run mi-imagen python otro-script.py   # CMD ignorado
```

**ENTRYPOINT** define el ejecutable fijo del contenedor. Los argumentos de `docker run` se agregan como parámetros:
```bash
docker run mi-imagen --puerto 9090   # se pasa como argumento al ENTRYPOINT
```

El patrón más común en producción es combinarlos:
```dockerfile
ENTRYPOINT ["python", "app.py"]
CMD ["--host", "0.0.0.0", "--port", "8080"]
```

`ENTRYPOINT` fija el ejecutable; `CMD` provee los argumentos por defecto (sobreescribibles).

---

## Capas y caching

Cada instrucción en el Dockerfile produce una capa. Docker cachea las capas — si una capa no cambió, no la reconstruye.

Esto importa porque el orden de las instrucciones afecta la velocidad del build.

**Orden incorrecto** (lento):
```dockerfile
FROM python:3.11-slim
WORKDIR /app
COPY . .                          # copia todo el código fuente
RUN pip install -r requirements.txt  # instala dependencias
```
Cada vez que cambiás una línea de código, Docker invalida el cache en el `COPY . .` y reinstala todas las dependencias desde cero.

**Orden correcto** (usa el cache):
```dockerfile
FROM python:3.11-slim
WORKDIR /app
COPY requirements.txt .           # solo el archivo de dependencias
RUN pip install -r requirements.txt  # instalación cacheada
COPY . .                          # código fuente al final
```
Ahora la capa de instalación solo se invalida cuando cambia `requirements.txt`, no cuando cambia el código.

Regla: **lo que cambia menos frecuente va primero**.

---

## Multi-stage builds

Una imagen de Python que incluye `gcc`, `make`, y todas las herramientas de compilación puede pesar 800MB. Tu app en producción no necesita esas herramientas — solo el resultado de compilar.

Los multi-stage builds permiten usar una imagen "de build" para compilar/instalar, y copiar solo los artefactos necesarios a una imagen final mínima.

```dockerfile
# Etapa 1: build
FROM python:3.11 AS builder
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir --target=/app/deps -r requirements.txt

# Etapa 2: imagen final — imagen base mínima
FROM python:3.11-slim AS final
WORKDIR /app

# Copiamos solo las dependencias instaladas, no las herramientas de build
COPY --from=builder /app/deps /app/deps
COPY . .

ENV PYTHONPATH=/app/deps

CMD ["python", "app.py"]
```

El resultado final solo contiene lo que está en la etapa `final`. La etapa `builder` existe durante el build pero no en la imagen producida.

---

## .dockerignore

Igual que `.gitignore`, el `.dockerignore` le dice a Docker qué ignorar al copiar archivos con `COPY . .`.

Sin esto, el contexto de build incluye todo: el directorio `.git`, archivos de logs, el `.env` con secretos, archivos temporales. Eso hace el build más lento y puede exponer información sensible.

```
# .dockerignore
.git
.gitignore
__pycache__
*.pyc
*.pyo
.env
.env.*
*.log
.DS_Store
node_modules
```

---

## Seguridad: usuario no-root

Por defecto, los procesos dentro de un contenedor corren como `root`. Eso es un problema de seguridad: si la aplicación tiene una vulnerabilidad que permite ejecutar comandos arbitrarios, el atacante tiene acceso root al contenedor.

La práctica correcta es crear un usuario sin privilegios:

```dockerfile
FROM python:3.11-slim
WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

# Crear usuario sin privilegios
RUN addgroup --system appgroup && adduser --system --ingroup appgroup appuser

# Cambiar ownership del directorio de la app
RUN chown -R appuser:appgroup /app

# Cambiar al usuario sin privilegios
USER appuser

CMD ["python", "app.py"]
```

---

## Comandos esenciales

```bash
# Construir una imagen desde el Dockerfile en el directorio actual
docker build -t mi-app:1.0 .

# Construir con un Dockerfile en otra ruta
docker build -t mi-app:1.0 -f Dockerfile.prod .

# Listar imágenes locales
docker images

# Correr un contenedor
docker run mi-app:1.0

# Correr en background (-d = detached)
docker run -d --name mi-contenedor -p 8080:8080 mi-app:1.0

# Ver contenedores corriendo
docker ps

# Ver todos los contenedores (incluyendo detenidos)
docker ps -a

# Ver logs de un contenedor
docker logs mi-contenedor
docker logs -f mi-contenedor   # seguir en tiempo real (como tail -f)

# Ejecutar un comando en un contenedor corriendo
docker exec -it mi-contenedor bash
docker exec -it mi-contenedor sh   # si bash no está disponible

# Detener y eliminar un contenedor
docker stop mi-contenedor
docker rm mi-contenedor

# Eliminar imagen
docker rmi mi-app:1.0

# Limpiar todo lo que no se está usando
docker system prune
```

---

## Por qué le importa esto a un SWE

Un SWE que no puede escribir un Dockerfile está bloqueado para hacer deploy de cualquier cosa moderna. Los pipelines de CI/CD buildean imágenes Docker. Los servicios en AWS ECS, Kubernetes, y Lambda Container Image corren imágenes Docker. Saber construir imágenes bien — con buen caching, tamaño mínimo, y sin rootear el contenedor — es la diferencia entre un deploy que tarda 2 minutos y uno que tarda 15.
