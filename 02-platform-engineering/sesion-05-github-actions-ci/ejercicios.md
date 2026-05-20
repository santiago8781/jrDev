# Ejercicios — Sesión 05: GitHub Actions CI Pipeline

Completar todos los ejercicios en el repositorio de práctica de GitHub. Guardar links a workflow runs, outputs, y respuestas en `respuestas.md`.

**Prerequisito**: cuenta AWS activa, ECR accesible, credenciales AWS configuradas.

Ticket: `JRDEV-014`
Rama: `feat/JRDEV-014-sesion-05-github-actions-ci`

---

## Ejercicio 1: Preparar el proyecto con tests

**Objetivo:** Agregar tests al proyecto Flask del stack de Docker Compose para que el pipeline tenga algo que verificar.

En el repositorio de práctica (el que tiene el stack de Docker Compose de la sesión 02, o uno nuevo), asegurarse de tener la app Flask básica y agregar tests.

### Estructura de archivos esperada

```
.
├── app.py
├── requirements.txt
├── Dockerfile
├── tests/
│   └── test_app.py
└── .github/
    └── workflows/
        └── (archivos a crear en los ejercicios)
```

### Agregar tests

```bash
mkdir -p tests

cat > tests/test_app.py << 'EOF'
import pytest
from app import app as flask_app


@pytest.fixture
def client():
    flask_app.config["TESTING"] = True
    with flask_app.test_client() as client:
        yield client


def test_health_endpoint(client):
    """El endpoint /health debe retornar 200."""
    response = client.get("/health")
    assert response.status_code == 200


def test_home_endpoint(client):
    """El endpoint / debe retornar 200."""
    response = client.get("/")
    assert response.status_code == 200
EOF
```

Asegurarse de que `app.py` tenga el endpoint `/health` que retorne 200. Si la app usa Redis, modificar el test para que use un mock o que el endpoint no dependa de Redis cuando se testea:

```python
# app.py — version sin Redis para que los tests pasen en CI sin Redis
import os
from flask import Flask

app = Flask(__name__)

@app.route("/")
def home():
    return "Hola desde jrDev!\n"

@app.route("/health")
def health():
    return {"status": "ok"}, 200

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=8080)
```

Actualizar `requirements.txt`:
```
flask==3.0.0
pytest==7.4.0
flake8==6.1.0
```

Verificar que los tests pasan localmente:
```bash
pip install -r requirements.txt
pytest tests/ -v
```

**Criterio de éxito:** `pytest tests/ -v` pasa localmente sin errores.

---

## Ejercicio 2: Pipeline de lint y test

**Objetivo:** Crear el pipeline que corre en cada PR.

Crear `.github/workflows/ci.yml`:

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  lint:
    name: Lint
    runs-on: ubuntu-latest

    steps:
      - name: Clonar repositorio
        uses: actions/checkout@v4

      - name: Configurar Python
        uses: actions/setup-python@v5
        with:
          python-version: '3.11'
          cache: 'pip'

      - name: Instalar herramientas de lint
        run: pip install flake8

      - name: Correr flake8
        run: |
          flake8 . \
            --max-line-length=100 \
            --exclude=.git,__pycache__,venv,.venv,tests

  test:
    name: Tests
    runs-on: ubuntu-latest
    needs: lint

    steps:
      - name: Clonar repositorio
        uses: actions/checkout@v4

      - name: Configurar Python
        uses: actions/setup-python@v5
        with:
          python-version: '3.11'
          cache: 'pip'

      - name: Instalar dependencias
        run: pip install -r requirements.txt

      - name: Correr tests
        run: pytest tests/ -v
```

1. Hacer commit y push a una rama nueva (no a `main` directamente):
   ```bash
   git checkout -b feat/JRDEV-014-sesion-05-github-actions-ci
   git add .
   git commit -m "feat: agrega pipeline de CI con lint y tests"
   git push origin feat/JRDEV-014-sesion-05-github-actions-ci
   ```

2. Abrir un PR hacia `main` en GitHub.

3. Verificar que los jobs `lint` y `test` corren automáticamente en el PR.

4. Introducir un error de estilo en `app.py` (por ejemplo, una línea muy larga o una variable sin usar):
   ```python
   una_variable_sin_usar = "esto va a fallar el lint"
   ```
   Hacer commit. ¿El job de lint falla?

5. Corregir el error y hacer commit. ¿El pipeline pasa ahora?

**Criterio de éxito:** El pipeline corre automáticamente en el PR, lint detecta errores de estilo, y test verifica los tests.

---

## Ejercicio 3: Crear repositorio ECR

**Objetivo:** Crear el repositorio de imágenes en AWS ECR donde el pipeline va a pushear.

1. Crear el repositorio ECR:
   ```bash
   aws ecr create-repository \
     --repository-name jrdev-app \
     --region us-east-1 \
     --image-scanning-configuration scanOnPush=true
   ```
   Guardar el `repositoryUri` del output.

2. Verificar que el repositorio existe:
   ```bash
   aws ecr describe-repositories --repository-names jrdev-app --output table
   ```

3. Obtener el ID de la cuenta AWS (lo vamos a necesitar para los secretos):
   ```bash
   aws sts get-caller-identity --query Account --output text
   ```
   Guardar este número.

4. Configurar los secretos en el repositorio de GitHub:
   - Ir a `Settings > Secrets and variables > Actions`
   - Agregar:
     - `AWS_ACCESS_KEY_ID`: el access key del usuario IAM
     - `AWS_SECRET_ACCESS_KEY`: el secret key del usuario IAM
     - `AWS_ACCOUNT_ID`: el ID de la cuenta AWS

**Criterio de éxito:** El repositorio ECR existe en AWS y los tres secretos están configurados en GitHub.

---

## Ejercicio 4: Agregar el job de build y push a ECR

**Objetivo:** Extender el pipeline para que buildee la imagen Docker y la pushee a ECR.

Actualizar `.github/workflows/ci.yml` agregando el job `build-push` al final:

```yaml
  build-push:
    name: Build y Push a ECR
    runs-on: ubuntu-latest
    needs: test

    steps:
      - name: Clonar repositorio
        uses: actions/checkout@v4

      - name: Configurar credenciales AWS
        uses: aws-actions/configure-aws-credentials@v4
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: us-east-1

      - name: Login a Amazon ECR
        id: login-ecr
        uses: aws-actions/amazon-ecr-login@v2

      - name: Buildear y pushear imagen
        env:
          REGISTRY: ${{ steps.login-ecr.outputs.registry }}
          REPOSITORY: jrdev-app
          IMAGE_TAG: ${{ github.sha }}
        run: |
          echo "Buildeando imagen: $REGISTRY/$REPOSITORY:$IMAGE_TAG"
          docker build -t $REGISTRY/$REPOSITORY:$IMAGE_TAG .
          docker push $REGISTRY/$REPOSITORY:$IMAGE_TAG

          echo "Imagen pusheada: $REGISTRY/$REPOSITORY:$IMAGE_TAG"

      - name: Guardar imagen URI como output
        env:
          REGISTRY: ${{ steps.login-ecr.outputs.registry }}
          IMAGE_TAG: ${{ github.sha }}
        run: |
          echo "image=$REGISTRY/jrdev-app:$IMAGE_TAG" >> $GITHUB_OUTPUT
```

1. Hacer commit y push a la rama del PR:
   ```bash
   git add .github/workflows/ci.yml
   git commit -m "feat: agrega job de build y push a ECR"
   git push origin feat/JRDEV-014-sesion-05-github-actions-ci
   ```

2. Observar el pipeline en GitHub Actions. ¿El job `build-push` corrió solo después de que `test` pasó?

3. Verificar que la imagen llegó a ECR:
   ```bash
   aws ecr describe-images \
     --repository-name jrdev-app \
     --query 'imageDetails[*].[imageTags[0],imagePushedAt,imageSizeInBytes]' \
     --output table
   ```
   ¿Aparece la imagen con el SHA del commit como tag?

**Criterio de éxito:** La imagen está en ECR con el tag del SHA del commit, y solo se buildeó después de pasar los tests.

---

## Ejercicio 5: Branch protection rules

**Objetivo:** Configurar el repositorio para que no se pueda mergear sin que el CI pase.

1. En GitHub, ir a `Settings > Branches > Add branch protection rule`.

2. En "Branch name pattern" escribir `main`.

3. Habilitar:
   - "Require a pull request before merging"
   - "Require status checks to pass before merging"
   - En el campo de status checks, buscar y agregar: `Lint`, `Tests`, y `Build y Push a ECR`

4. Guardar la regla.

5. En `respuestas.md`: ¿qué pasa si intentás pushear directamente a `main` con esta regla activa? ¿Qué error da?

**Criterio de éxito:** El repositorio tiene branch protection configurado en `main`.

---

## Entrega

Crear `respuestas.md` con:
- Link al PR y a los workflow runs
- Output del `aws ecr describe-images` mostrando la imagen en ECR
- Screenshot o texto del pipeline pasando (los tres jobs en verde)
- Respuesta: ¿por qué usar el SHA del commit como tag de imagen en vez de `v1`, `v2`, etc.?
- Reflexión: ¿qué más agregarías a este pipeline en un proyecto real?

Mergear el PR si todos los checks pasan (o pedirle review al mentor).

Abrir PR con la rama `feat/JRDEV-014-sesion-05-github-actions-ci`.
