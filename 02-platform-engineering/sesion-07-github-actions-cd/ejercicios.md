# Ejercicios — Sesión 07: GitHub Actions CD Pipeline

Completar todos los ejercicios. El resultado final es un pipeline completo que deploya automáticamente a EC2 en cada merge a `main`. Guardar links, outputs, y reflexiones en `respuestas.md`.

**Prerequisito**: sesiones 05 y 06 completadas. Instancia EC2 corriendo con Elastic IP y app respondiendo.

Ticket: `JRDEV-016`
Rama: `feat/JRDEV-016-sesion-07-github-actions-cd`

---

## Ejercicio 1: Preparar los secretos de deploy

**Objetivo:** Configurar los secretos SSH en GitHub para que el pipeline pueda conectarse a EC2.

1. Obtener el contenido de la clave privada:
   ```bash
   cat ~/.ssh/jrdev-key.pem
   ```

2. En GitHub, ir a `Settings > Secrets and variables > Actions` y agregar:
   - `EC2_HOST`: la Elastic IP de la instancia (o la IP pública si no tiene Elastic IP)
   - `EC2_SSH_KEY`: el contenido completo del archivo `.pem`, incluyendo las líneas de `-----BEGIN` y `-----END`

3. Verificar que los secretos que ya deberían existir de la sesión 05 siguen ahí:
   - `AWS_ACCESS_KEY_ID`
   - `AWS_SECRET_ACCESS_KEY`
   - `AWS_ACCOUNT_ID`

4. En `respuestas.md`: ¿por qué la clave privada SSH nunca debe commitearse en el repositorio? ¿Qué harías si accidentalmente la commitearas?

**Criterio de éxito:** Los cinco secretos están configurados en el repositorio.

---

## Ejercicio 2: Agregar health check endpoint a la app

**Objetivo:** Asegurarse de que la app tiene un endpoint `/health` que el pipeline pueda verificar post-deploy.

Si `app.py` ya tiene el endpoint `/health` que retorna 200, este ejercicio es una verificación. Si no, agregarlo:

```python
@app.route("/health")
def health():
    return {"status": "ok", "version": "1.0"}, 200
```

Hacer commit del cambio si fue necesario:
```bash
git add app.py
git commit -m "feat: mejora endpoint de health check con version"
```

**Criterio de éxito:** `curl http://<EC2_HOST>/health` devuelve JSON con `status: ok`.

---

## Ejercicio 3: Crear el workflow de CD

**Objetivo:** Escribir el job de deploy que se ejecuta solo en merge a `main`.

Crear `.github/workflows/cd.yml`:

```yaml
name: CD

on:
  push:
    branches: [main]

jobs:
  lint:
    name: Lint
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: '3.11'
          cache: 'pip'
      - run: pip install flake8
      - run: flake8 . --max-line-length=100 --exclude=.git,__pycache__,venv,.venv,tests

  test:
    name: Tests
    needs: lint
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: '3.11'
          cache: 'pip'
      - run: pip install -r requirements.txt
      - run: pytest tests/ -v

  build-push:
    name: Build y Push a ECR
    needs: test
    runs-on: ubuntu-latest
    outputs:
      image: ${{ steps.build.outputs.image }}
    steps:
      - uses: actions/checkout@v4

      - uses: aws-actions/configure-aws-credentials@v4
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: us-east-1

      - id: login-ecr
        uses: aws-actions/amazon-ecr-login@v2

      - name: Buildear y pushear imagen
        id: build
        env:
          REGISTRY: ${{ steps.login-ecr.outputs.registry }}
          IMAGE_TAG: ${{ github.sha }}
        run: |
          docker build -t $REGISTRY/jrdev-app:$IMAGE_TAG .
          docker push $REGISTRY/jrdev-app:$IMAGE_TAG

          docker tag $REGISTRY/jrdev-app:$IMAGE_TAG $REGISTRY/jrdev-app:latest
          docker push $REGISTRY/jrdev-app:latest

          echo "image=$REGISTRY/jrdev-app:$IMAGE_TAG" >> $GITHUB_OUTPUT

  deploy:
    name: Deploy a EC2
    needs: build-push
    runs-on: ubuntu-latest
    environment: production

    steps:
      - name: Deploy via SSH
        uses: appleboy/ssh-action@v1.0.3
        with:
          host: ${{ secrets.EC2_HOST }}
          username: ec2-user
          key: ${{ secrets.EC2_SSH_KEY }}
          script: |
            set -euo pipefail

            REGISTRY="${{ secrets.AWS_ACCOUNT_ID }}.dkr.ecr.us-east-1.amazonaws.com"
            IMAGE="$REGISTRY/jrdev-app:${{ github.sha }}"

            echo "=== Deploy iniciado: $(date -u) ==="
            echo "Imagen: $IMAGE"

            # Autenticarse con ECR
            aws ecr get-login-password --region us-east-1 | \
              docker login --username AWS --password-stdin $REGISTRY

            # Pull de la nueva imagen
            echo "Descargando imagen..."
            docker pull $IMAGE

            # Reiniciar el contenedor con la nueva imagen
            echo "Reiniciando contenedor..."
            docker stop jrdev-app || true
            docker rm jrdev-app || true

            docker run -d \
              --name jrdev-app \
              --restart unless-stopped \
              -p 80:8080 \
              $IMAGE

            # Health check
            echo "Verificando servicio..."
            RETRIES=0
            MAX_RETRIES=12
            until curl -sf http://localhost/health; do
              RETRIES=$((RETRIES + 1))
              if [ $RETRIES -ge $MAX_RETRIES ]; then
                echo "ERROR: el servicio no levantó"
                docker logs jrdev-app
                exit 1
              fi
              echo "Esperando... ($RETRIES/$MAX_RETRIES)"
              sleep 5
            done

            echo "=== Deploy exitoso: $(date -u) ==="

      - name: Verificar desde Actions runner
        run: |
          sleep 5
          HTTP_CODE=$(curl -s -o /dev/null -w "%{http_code}" http://${{ secrets.EC2_HOST }}/health)
          if [ "$HTTP_CODE" != "200" ]; then
            echo "ERROR: el servicio responde con $HTTP_CODE desde el exterior"
            exit 1
          fi
          echo "Verificacion externa exitosa: HTTP $HTTP_CODE"
```

1. Hacer commit y push a la rama:
   ```bash
   git add .github/workflows/cd.yml
   git commit -m "feat: agrega pipeline de CD con deploy a EC2"
   git push origin feat/JRDEV-016-sesion-07-github-actions-cd
   ```

2. Abrir un PR. El workflow de `ci.yml` (de la sesión anterior) debería dispararse en el PR. El `cd.yml` NO debería dispararse (porque el trigger es solo en push a `main`).

**Criterio de éxito:** El archivo `cd.yml` existe y el PR muestra el CI corriendo pero no el CD.

---

## Ejercicio 4: Disparar el pipeline completo

**Objetivo:** Mergear el PR y observar el pipeline de CD completo.

1. Si el CI del PR pasa, mergear a `main`.

2. En la pestaña Actions, observar el workflow de CD dispararse y correr los jobs: lint → test → build-push → deploy.

3. Cuando el job `deploy` termine, verificar desde tu máquina:
   ```bash
   curl http://<EC2_HOST>/
   curl http://<EC2_HOST>/health
   ```

4. Observar los logs del job `deploy` en GitHub Actions. ¿Qué outputó el script en el servidor?

**Criterio de éxito:** El pipeline completo pasó, el job de deploy terminó exitosamente, y la app responde desde internet.

---

## Ejercicio 5: Simular un deploy fallido y observar el comportamiento

**Objetivo:** Entender cómo el pipeline maneja errores en el deploy.

1. Crear una nueva rama:
   ```bash
   git checkout -b test/deploy-fallido
   ```

2. Modificar `app.py` para que el endpoint `/health` retorne 500:
   ```python
   @app.route("/health")
   def health():
       return {"status": "error"}, 500
   ```

3. Hacer commit y push, abrir un PR, y mergearlo a `main`.

4. Observar: ¿el job de deploy falla? ¿En qué paso? ¿Qué logs muestra?

5. Verificar que la versión anterior sigue corriendo en el servidor (el deploy fallido no "rompió" la versión anterior porque el contenedor anterior se detuvo):
   ```bash
   docker ps   # (por SSH en la instancia)
   ```
   ¿Qué imagen está corriendo?

6. Hacer rollback manual al commit anterior:
   ```bash
   # Obtener el SHA del último deploy exitoso
   git log --oneline -5
   PREVIOUS_SHA="<sha del commit anterior>"

   # Conectarse al servidor y rollback
   ssh -i ~/.ssh/jrdev-key.pem ec2-user@$EC2_HOST
   ```
   En el servidor:
   ```bash
   REGISTRY="${AWS_ACCOUNT_ID}.dkr.ecr.us-east-1.amazonaws.com"
   PREVIOUS_SHA="<sha del commit anterior>"

   docker stop jrdev-app || true
   docker rm jrdev-app || true
   docker run -d \
     --name jrdev-app \
     --restart unless-stopped \
     -p 80:8080 \
     $REGISTRY/jrdev-app:$PREVIOUS_SHA

   curl http://localhost/health
   ```

7. Revertir el cambio de `app.py` y abrir un nuevo PR con el fix.

**Criterio de éxito:** Podés identificar un deploy fallido, hacer rollback manual a la versión anterior, y describir el proceso.

---

## Ejercicio 6: Observar el environment de producción

**Objetivo:** Entender el concepto de environments en GitHub Actions.

El `cd.yml` tiene `environment: production` en el job de deploy. Esto crea un ambiente de producción en GitHub con su propio historial de deploys.

1. En GitHub, ir a `Settings > Environments`. ¿Ves el ambiente "production"?

2. Hacer clic en el ambiente. ¿Qué información muestra sobre los deploys anteriores?

3. (Opcional) Configurar una "required reviewer" para el ambiente: esto haría que el deploy a producción requiera aprobación manual antes de ejecutarse. No habilitarlo para el programa, pero entender cuándo se usaría.

**Criterio de éxito:** Entendés qué es un environment en GitHub Actions y para qué sirven en pipelines de producción.

---

## Entrega

Crear `respuestas.md` con:
- Links a los workflow runs de CI y CD
- Evidencia de la app respondiendo post-deploy (`curl http://<EC2_HOST>/`)
- El proceso de rollback del ejercicio 5
- Respuesta: ¿qué diferencia hay entre `Continuous Delivery` y `Continuous Deployment`?
- Reflexión: ¿qué mejorarías en este pipeline de CD para un servicio con usuarios reales?

Abrir PR con la rama `feat/JRDEV-016-sesion-07-github-actions-cd`.
