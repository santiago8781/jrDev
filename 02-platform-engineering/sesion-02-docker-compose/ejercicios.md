# Ejercicios — Sesión 02: Docker Compose

Completar todos los ejercicios. Guardar comandos, outputs relevantes y respuestas en `respuestas.md`. Ese archivo va en el PR.

Ticket: `JRDEV-011`
Rama: `feat/JRDEV-011-sesion-02-docker-compose`

---

## Ejercicio 1: Stack de tres servicios — contador de visitas

**Objetivo:** Construir un stack real con app Python, Redis, y Nginx como reverse proxy.

### Estructura del proyecto

Crear el directorio de trabajo:
```bash
mkdir -p ~/jrdev-practica/sesion-02
cd ~/jrdev-practica/sesion-02
```

### La aplicación Flask

```bash
cat > app.py << 'EOF'
import os
import redis
from flask import Flask

app = Flask(__name__)

REDIS_HOST = os.environ.get("REDIS_HOST", "localhost")
REDIS_PORT = int(os.environ.get("REDIS_PORT", 6379))

r = redis.Redis(host=REDIS_HOST, port=REDIS_PORT, decode_responses=True)

@app.route("/")
def home():
    visitas = r.incr("visitas")
    return f"Visitas totales: {visitas}\n"

@app.route("/health")
def health():
    try:
        r.ping()
        return {"status": "ok", "redis": "conectado"}, 200
    except Exception as e:
        return {"status": "error", "redis": str(e)}, 500

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=8080)
EOF
```

```bash
cat > requirements.txt << 'EOF'
flask==3.0.0
redis==5.0.1
EOF
```

### El Dockerfile de la app

```bash
cat > Dockerfile << 'EOF'
FROM python:3.11-slim
WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY app.py .

RUN addgroup --system appgroup \
    && adduser --system --ingroup appgroup appuser \
    && chown -R appuser:appgroup /app

USER appuser

EXPOSE 8080
CMD ["python", "app.py"]
EOF
```

### La configuración de Nginx

```bash
mkdir -p nginx

cat > nginx/default.conf << 'EOF'
upstream app {
    server web:8080;
}

server {
    listen 80;

    location / {
        proxy_pass http://app;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }

    location /health {
        proxy_pass http://app/health;
    }
}
EOF
```

### El docker-compose.yml

Crear el archivo `docker-compose.yml`:
```yaml
services:
  web:
    build: .
    environment:
      - REDIS_HOST=redis
      - REDIS_PORT=6379
    depends_on:
      redis:
        condition: service_healthy
    restart: unless-stopped

  redis:
    image: redis:7-alpine
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      timeout: 3s
      retries: 5
    restart: unless-stopped

  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
    volumes:
      - ./nginx/default.conf:/etc/nginx/conf.d/default.conf:ro
    depends_on:
      - web
    restart: unless-stopped
```

### Levantar el stack

1. Buildear e iniciar:
   ```bash
   docker compose up -d --build
   ```

2. Verificar que los tres servicios están corriendo:
   ```bash
   docker compose ps
   ```

3. Hacer varias peticiones y observar el contador:
   ```bash
   curl http://localhost/
   curl http://localhost/
   curl http://localhost/
   curl http://localhost/health
   ```
   ¿El contador incrementa en cada petición? ¿El health check reporta Redis como conectado?

4. Ver los logs de los tres servicios juntos:
   ```bash
   docker compose logs
   ```

5. Ver solo los logs de Nginx:
   ```bash
   docker compose logs nginx
   ```

**Criterio de éxito:** El contador incrementa en cada petición, el health check devuelve `ok`, y podés ver los logs de cada servicio por separado.

---

## Ejercicio 2: Redes — verificar el aislamiento

**Objetivo:** Confirmar que los servicios se comunican por nombre y entender el aislamiento de red.

1. Entrar al contenedor de la app y verificar que puede resolver el hostname de Redis:
   ```bash
   docker compose exec web sh -c "ping -c 3 redis"
   ```
   ¿Qué IP tiene Redis dentro de la red de Compose?

2. Verificar que Redis no es accesible desde fuera del stack (desde tu máquina):
   ```bash
   # Esto debería fallar o no recibir respuesta
   redis-cli -h localhost -p 6379 ping
   ```
   ¿Por qué Redis no está expuesto al exterior aunque la app sí se conecta?

3. Desde el contenedor de Nginx, verificar que puede resolver `web`:
   ```bash
   docker compose exec nginx sh -c "ping -c 2 web"
   ```

4. En `respuestas.md`: explicar qué red usa Compose por defecto y qué nombre tiene.
   ```bash
   docker network ls
   ```

**Criterio de éxito:** Podés explicar por qué los servicios se comunican por nombre dentro de Compose y qué los aísla del exterior.

---

## Ejercicio 3: Volúmenes — persistencia de datos

**Objetivo:** Entender que los datos en Redis sobreviven al restart del contenedor con named volumes.

1. Hacer varias peticiones para acumular un número de visitas:
   ```bash
   for i in {1..10}; do curl -s http://localhost/; done
   ```
   Anotar el número de visitas final.

2. Reiniciar el stack **sin** volumen persistente — los datos de Redis se pierden:
   ```bash
   docker compose down
   docker compose up -d
   curl http://localhost/
   ```
   ¿El contador volvió a 1? ¿Por qué?

3. Modificar `docker-compose.yml` para agregar un named volume a Redis:
   ```yaml
   services:
     redis:
       image: redis:7-alpine
       volumes:
         - redis-data:/data
       command: redis-server --appendonly yes
       healthcheck:
         test: ["CMD", "redis-cli", "ping"]
         interval: 5s
         timeout: 3s
         retries: 5

   volumes:
     redis-data:
   ```

4. Levantar con el volumen, acumular visitas, y luego reiniciar:
   ```bash
   docker compose up -d
   for i in {1..10}; do curl -s http://localhost/; done
   docker compose down
   docker compose up -d
   curl http://localhost/
   ```
   ¿El contador continúa desde donde estaba?

**Criterio de éxito:** Con el named volume, los datos de Redis persisten entre reinicios del stack.

---

## Ejercicio 4: Override file para desarrollo

**Objetivo:** Usar `docker-compose.override.yml` para configurar el entorno de desarrollo sin modificar el archivo base.

1. Crear `docker-compose.override.yml`:
   ```yaml
   services:
     web:
       volumes:
         - ./app.py:/app/app.py
       environment:
         - FLASK_ENV=development
         - FLASK_DEBUG=1
       command: ["python", "-m", "flask", "--app", "app", "run", "--host", "0.0.0.0", "--port", "8080", "--reload"]
   ```

2. Levantar el stack:
   ```bash
   docker compose up -d --build
   ```

3. Modificar el mensaje en `app.py` (sin detener el stack):
   ```python
   return f"Visitas totales: {visitas} [dev]\n"
   ```

4. Hacer una petición:
   ```bash
   curl http://localhost/
   ```
   ¿El cambio se refleja sin haber rebuildeado la imagen?

5. En `respuestas.md`: explicar qué ventaja tiene el override file en un equipo donde distintos desarrolladores tienen configuraciones locales distintas.

**Criterio de éxito:** Los cambios en el código fuente se reflejan en el contenedor sin necesidad de rebuild.

---

## Ejercicio 5: Variables de entorno con .env

**Objetivo:** Externalizar configuración sensible del docker-compose.yml.

1. Crear el archivo `.env`:
   ```bash
   cat > .env << 'EOF'
   REDIS_PORT=6379
   APP_PORT=8080
   NGINX_PORT=80
   EOF
   ```

2. Crear `.gitignore`:
   ```bash
   cat > .gitignore << 'EOF'
   .env
   __pycache__
   *.pyc
   EOF
   ```

3. Crear `.env.example` (este sí se commitea):
   ```bash
   cat > .env.example << 'EOF'
   REDIS_PORT=6379
   APP_PORT=8080
   NGINX_PORT=80
   EOF
   ```

4. Modificar `docker-compose.yml` para usar las variables:
   ```yaml
   services:
     web:
       environment:
         - REDIS_HOST=redis
         - REDIS_PORT=${REDIS_PORT}
     nginx:
       ports:
         - "${NGINX_PORT}:80"
   ```

5. Verificar que Compose resuelve las variables:
   ```bash
   docker compose config
   ```
   El output muestra el docker-compose.yml con las variables resueltas. ¿Qué valores aparecen?

**Criterio de éxito:** Las variables del `.env` se inyectan correctamente en el stack al levantar.

---

## Entrega

Guardar en `respuestas.md`:
- Outputs de cada ejercicio
- Respuestas a las preguntas
- Una captura del `docker compose ps` mostrando los tres servicios corriendo
- Reflexión: ¿qué diferencia hay entre `docker compose down` y `docker compose down -v`? ¿Cuándo usarías cada uno?

Abrir PR con la rama `feat/JRDEV-011-sesion-02-docker-compose`.

Los archivos a incluir en el PR:
- `Dockerfile`
- `docker-compose.yml`
- `docker-compose.override.yml`
- `.env.example`
- `.gitignore`
- `nginx/default.conf`
- `app.py`
- `requirements.txt`
- `respuestas.md`
