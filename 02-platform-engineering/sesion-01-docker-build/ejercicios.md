# Ejercicios — Sesión 01: Docker Build y Buenas Prácticas

Completar todos los ejercicios en tu terminal local. Guardar los comandos usados, outputs relevantes y respuestas a las preguntas en un archivo `respuestas.md` dentro de esta carpeta. Ese archivo es lo que va en el PR.

Ticket: `JRDEV-010`
Rama: `feat/JRDEV-010-sesion-01-docker-build`

---

## Ejercicio 1: Instalar y verificar Docker

**Objetivo:** Confirmar que Docker está instalado y funciona.

1. Verificar la versión instalada:
   ```bash
   docker --version
   docker info
   ```

2. Correr el contenedor de prueba oficial:
   ```bash
   docker run hello-world
   ```
   Leer el output completo. ¿Qué pasos describe Docker que ocurrieron para que ese mensaje apareciera?

3. Listar las imágenes que tenés localmente:
   ```bash
   docker images
   ```

**Criterio de éxito:** `hello-world` corrió sin errores y podés explicar qué hizo Docker al ejecutar ese comando.

---

## Ejercicio 2: Primera imagen — Flask hello world

**Objetivo:** Buildear una imagen desde cero.

Crear el siguiente directorio de trabajo:
```bash
mkdir -p ~/jrdev-practica/sesion-01
cd ~/jrdev-practica/sesion-01
```

Crear la aplicación Flask:
```bash
cat > app.py << 'EOF'
from flask import Flask

app = Flask(__name__)

@app.route("/")
def home():
    return "Hola desde Docker!\n"

@app.route("/health")
def health():
    return {"status": "ok"}, 200

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=8080)
EOF
```

Crear el archivo de dependencias:
```bash
cat > requirements.txt << 'EOF'
flask==3.0.0
EOF
```

Crear un `Dockerfile` básico (sin optimizaciones todavía):
```dockerfile
FROM python:3.11-slim
WORKDIR /app
COPY . .
RUN pip install --no-cache-dir -r requirements.txt
EXPOSE 8080
CMD ["python", "app.py"]
```

1. Buildear la imagen:
   ```bash
   docker build -t jrdev-app:v1 .
   ```
   Observar y guardar el output del build. ¿Cuántas capas se crearon?

2. Correr el contenedor:
   ```bash
   docker run -d --name jrdev-v1 -p 8080:8080 jrdev-app:v1
   ```

3. Verificar que responde:
   ```bash
   curl http://localhost:8080/
   curl http://localhost:8080/health
   ```

4. Ver los logs del contenedor:
   ```bash
   docker logs jrdev-v1
   ```

5. Detener y eliminar el contenedor:
   ```bash
   docker stop jrdev-v1
   docker rm jrdev-v1
   ```

**Criterio de éxito:** La app responde en los dos endpoints con los mensajes esperados.

---

## Ejercicio 3: Entender el caching de capas

**Objetivo:** Observar cómo el orden de las instrucciones afecta la velocidad del build.

1. Correr el build de nuevo sin cambiar nada:
   ```bash
   docker build -t jrdev-app:v1 .
   ```
   ¿Cuánto tardó esta vez comparado con la primera? ¿Qué dice Docker sobre el cache en el output?

2. Modificar el archivo `app.py` — cambiar el mensaje del endpoint `/`:
   ```python
   return "Hola desde Docker! (v2)\n"
   ```

3. Buildear de nuevo:
   ```bash
   docker build -t jrdev-app:v2 .
   ```
   ¿En qué capa se invalidó el cache? ¿Se reinstalaron las dependencias?

4. Ahora corregir el orden del Dockerfile para usar el cache correctamente:
   ```dockerfile
   FROM python:3.11-slim
   WORKDIR /app
   COPY requirements.txt .
   RUN pip install --no-cache-dir -r requirements.txt
   COPY . .
   EXPOSE 8080
   CMD ["python", "app.py"]
   ```

5. Buildear la primera vez con este nuevo orden, luego modificar `app.py` y buildear de nuevo. ¿Ahora se reusan las capas de instalación?

**Criterio de éxito:** Podés explicar en `respuestas.md` por qué el segundo orden es más eficiente para desarrollo.

---

## Ejercicio 4: Multi-stage build

**Objetivo:** Reducir el tamaño de la imagen final.

1. Ver el tamaño de la imagen actual:
   ```bash
   docker images jrdev-app
   ```
   Anotar el tamaño.

2. Crear un nuevo archivo `Dockerfile.multistage`:
   ```dockerfile
   FROM python:3.11 AS builder
   WORKDIR /build
   COPY requirements.txt .
   RUN pip install --no-cache-dir --target=/build/deps -r requirements.txt

   FROM python:3.11-slim AS final
   WORKDIR /app
   COPY --from=builder /build/deps /app/deps
   COPY app.py .
   ENV PYTHONPATH=/app/deps
   EXPOSE 8080
   CMD ["python", "app.py"]
   ```

3. Buildear con este Dockerfile:
   ```bash
   docker build -f Dockerfile.multistage -t jrdev-app:multistage .
   ```

4. Comparar tamaños:
   ```bash
   docker images jrdev-app
   ```
   ¿Cuánto pesa cada imagen? ¿Cuánto se ahorró?

5. Correr la imagen multi-stage y verificar que funciona:
   ```bash
   docker run -d --name jrdev-multi -p 8080:8080 jrdev-app:multistage
   curl http://localhost:8080/
   docker stop jrdev-multi && docker rm jrdev-multi
   ```

**Criterio de éxito:** La imagen multi-stage pesa menos y la app sigue respondiendo correctamente.

---

## Ejercicio 5: Usuario no-root y .dockerignore

**Objetivo:** Aplicar buenas prácticas de seguridad.

1. Crear el archivo `.dockerignore`:
   ```
   .git
   __pycache__
   *.pyc
   .env
   *.log
   Dockerfile*
   respuestas.md
   ```

2. Crear el `Dockerfile.seguro` con usuario no-root:
   ```dockerfile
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
   ```

3. Buildear y verificar con qué usuario corre el proceso:
   ```bash
   docker build -f Dockerfile.seguro -t jrdev-app:seguro .
   docker run -d --name jrdev-seguro -p 8080:8080 jrdev-app:seguro
   docker exec jrdev-seguro whoami
   docker exec jrdev-seguro id
   ```
   ¿Qué usuario aparece? ¿Es root?

4. Intentar escribir en `/etc` desde dentro del contenedor:
   ```bash
   docker exec jrdev-seguro sh -c "echo test > /etc/test.txt"
   ```
   ¿Qué error da? ¿Por qué es eso bueno?

5. Limpiar:
   ```bash
   docker stop jrdev-seguro && docker rm jrdev-seguro
   ```

**Criterio de éxito:** El contenedor corre como usuario no-root y no tiene permisos para escribir en directorios del sistema.

---

## Ejercicio 6: Inspeccionar imágenes

**Objetivo:** Entender qué hay dentro de una imagen.

1. Inspeccionar los metadatos de una imagen:
   ```bash
   docker inspect jrdev-app:seguro
   ```
   Encontrar en el output JSON: el usuario configurado, el working directory, y los puertos expuestos.

2. Ver el historial de capas de la imagen:
   ```bash
   docker history jrdev-app:seguro
   ```
   ¿Cuántas capas crearon las instrucciones del Dockerfile? ¿Cuántas vienen de la imagen base?

3. Comparar capas entre la imagen original (`v1`) y la segura. ¿Dónde se ven las diferencias?

**Criterio de éxito:** Podés identificar cada capa y la instrucción del Dockerfile que la generó.

---

## Entrega

Crear el archivo `respuestas.md` con:
- Los comandos ejecutados en cada ejercicio
- El output relevante (copiado de la terminal)
- Respuestas a las preguntas en texto
- Tamaño de imágenes comparado (ejercicio 4)
- Una reflexión sobre qué buenas práctica cambiarías en un Dockerfile de producción

Abrir PR con la rama `feat/JRDEV-010-sesion-01-docker-build`.

Descripción del PR:
- Qué hiciste
- Qué fue lo más difícil de entender
- Una pregunta que te quedó sobre Docker
