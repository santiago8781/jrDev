# Sesión 02 — Docker Compose

## Por qué Compose

Una app real no es un solo proceso. Tiene una base de datos, un cache, un servidor web que hace reverse proxy, quizás un worker en background. Arrancar cada contenedor a mano con `docker run`, configurando redes, volúmenes y variables de entorno manualmente, se vuelve inmanejable rápidamente.

Docker Compose es la herramienta para definir y orquestar múltiples contenedores como un stack coherente. Un archivo YAML describe todos los servicios, sus configuraciones, y cómo se conectan. Con un solo comando (`docker compose up`), levantás todo el stack.

En desarrollo, Compose es el estándar. En producción, se usa Kubernetes o ECS — pero entender Compose es el prerequisito para entender esas herramientas.

---

## Estructura básica de docker-compose.yml

```yaml
# La versión del schema de Compose (opcional en versiones recientes)
# Se puede omitir con Docker Compose v2+
services:
  # Cada clave debajo de "services" es un servicio
  web:
    build: .                     # buildear desde Dockerfile en el directorio actual
    ports:
      - "8080:8080"              # host:contenedor
    environment:
      - REDIS_HOST=redis         # variable de entorno
    depends_on:
      - redis

  redis:
    image: redis:7-alpine        # usar imagen del registry, no buildear

  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
    volumes:
      - ./nginx.conf:/etc/nginx/conf.d/default.conf:ro
    depends_on:
      - web
```

---

## Redes en Compose

Por defecto, Compose crea una red privada para todos los servicios del stack. Dentro de esa red, los servicios se pueden comunicar usando **el nombre del servicio como hostname**.

Si el servicio `web` necesita conectarse a Redis, la URL es simplemente `redis://redis:6379` — no necesita saber la IP del contenedor de Redis.

```yaml
services:
  web:
    environment:
      - REDIS_URL=redis://redis:6379   # "redis" es el nombre del servicio

  redis:
    image: redis:7-alpine
```

Si querés aislar servicios en redes separadas o controlar qué puede hablar con qué:

```yaml
services:
  web:
    networks:
      - frontend
      - backend

  redis:
    networks:
      - backend               # solo accesible por servicios en la red backend

  nginx:
    networks:
      - frontend

networks:
  frontend:
  backend:
```

---

## Volúmenes: bind mounts vs named volumes

Los contenedores son efímeros — cuando se eliminan, los datos que escribieron también desaparecen. Los volúmenes permiten persistir datos.

### Named volumes
Docker gestiona el almacenamiento. El contenido persiste aunque el contenedor se elimine y se vuelva a crear.

```yaml
services:
  db:
    image: postgres:15
    volumes:
      - postgres-data:/var/lib/postgresql/data  # named volume

volumes:
  postgres-data:   # declarar el volumen a nivel del stack
```

Usar named volumes para datos que deben persistir en producción: bases de datos, uploads, caches en disco.

### Bind mounts
Monta un directorio del host directamente en el contenedor. Los cambios en el host se reflejan inmediatamente en el contenedor.

```yaml
services:
  web:
    volumes:
      - ./src:/app/src          # bind mount: ./src en el host -> /app/src en el contenedor
      - ./nginx.conf:/etc/nginx/conf.d/default.conf:ro  # :ro = read-only
```

Usar bind mounts en desarrollo para que los cambios de código se reflejen sin reconstruir la imagen. En producción, no usar bind mounts — las rutas del host no son predecibles.

---

## depends_on y health checks

`depends_on` controla el orden de arranque de los servicios. Sin embargo, hay un problema: por defecto, `depends_on` solo espera a que el contenedor empiece — no a que el servicio dentro esté listo para recibir conexiones.

```yaml
services:
  web:
    depends_on:
      db:
        condition: service_healthy   # esperar que db esté healthy

  db:
    image: postgres:15
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 5s
      timeout: 5s
      retries: 5
      start_period: 10s
```

Con `condition: service_healthy`, Compose espera que el healthcheck de `db` pase antes de iniciar `web`. Esto evita el error clásico de que la app intenta conectarse a la base de datos antes de que Postgres esté listo.

---

## Override files

`docker-compose.override.yml` es un archivo que Compose carga automáticamente cuando existe. Las configuraciones en el override se mergean encima del `docker-compose.yml` base.

El patrón es:
- `docker-compose.yml`: configuración base que aplica en todos los ambientes
- `docker-compose.override.yml`: overrides para desarrollo local (no commiteado, o commiteado sin secretos)

```yaml
# docker-compose.override.yml (solo para desarrollo)
services:
  web:
    volumes:
      - ./src:/app/src     # hot-reload: cambios de código sin rebuild
    environment:
      - DEBUG=true
      - LOG_LEVEL=debug
    command: ["python", "-m", "flask", "run", "--reload"]
```

Para producción o CI, usar un archivo explícito:
```bash
docker compose -f docker-compose.yml -f docker-compose.prod.yml up
```

---

## Comandos esenciales

```bash
# Levantar todos los servicios en background
docker compose up -d

# Levantar y forzar rebuild de imágenes
docker compose up -d --build

# Ver logs de todos los servicios
docker compose logs

# Seguir logs de un servicio específico
docker compose logs -f web

# Ver el estado de los servicios
docker compose ps

# Ejecutar un comando en un servicio
docker compose exec web bash
docker compose exec web python manage.py migrate

# Detener todos los servicios
docker compose stop

# Detener y eliminar contenedores (conserva volúmenes)
docker compose down

# Detener y eliminar contenedores y volúmenes
docker compose down -v

# Reconstruir solo una imagen específica
docker compose build web
```

---

## Variables de entorno en Compose

Compose puede leer variables del ambiente del host o de un archivo `.env`:

```bash
# .env (en el mismo directorio que docker-compose.yml)
POSTGRES_PASSWORD=super-secreto
REDIS_PASSWORD=otro-secreto
APP_ENV=development
```

```yaml
services:
  db:
    image: postgres:15
    environment:
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}   # lee del .env o del ambiente
```

El archivo `.env` nunca va en el repositorio — agregarlo al `.gitignore`. Commitear un `.env.example` con los nombres de variables sin valores reales.

---

## Por qué le importa esto a un SWE

Cuando se une a una empresa y levanta el proyecto por primera vez, el proceso ideal es `git clone` + `docker compose up` — y la app corre completa, con base de datos, cache, y todo lo que necesita, sin instalar nada más en la máquina local. Ese nivel de reproducibilidad reduce el tiempo de onboarding de días a minutos. Diseñar ese stack es responsabilidad del ingeniero que conoce la plataforma.
