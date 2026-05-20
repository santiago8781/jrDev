# Sesión 05 — GitHub Actions: CI Pipeline

## Qué es CI y por qué importa

CI (Continuous Integration) es la práctica de integrar los cambios de código frecuentemente y verificar automáticamente que no rompan el sistema. El nombre viene de la idea de integrar ("mergear") continuamente, en vez de acumular cambios durante días o semanas y luego tener un merge traumático.

Un pipeline de CI es la automatización que hace esa verificación: cada vez que alguien abre un PR o hace push, el pipeline corre lint, tests, y build. Si algo falla, el PR no se puede mergear.

El beneficio real no es técnico — es cultural. Los equipos que tienen CI bien configurado se mueven más rápido con más confianza porque confían en que si el pipeline está verde, el código está bien.

---

## Estructura de un pipeline CI completo

Un pipeline de CI para una app Python típica tiene cuatro etapas:

```
lint → test → build → push
```

Cada etapa depende de la anterior. Si el lint falla, no tiene sentido correr los tests. Si los tests fallan, no tiene sentido buildear la imagen.

```yaml
jobs:
  lint:
    ...
  test:
    needs: lint
    ...
  build:
    needs: test
    ...
  push:
    needs: build
    ...
```

---

## Lint: verificar estilo de código

Para Python, `flake8` es el linter estándar. Verifica que el código siga PEP 8 (las convenciones de estilo de Python) y detecta errores comunes.

```yaml
lint:
  runs-on: ubuntu-latest
  steps:
    - uses: actions/checkout@v4

    - uses: actions/setup-python@v5
      with:
        python-version: '3.11'

    - name: Instalar dependencias de lint
      run: pip install flake8

    - name: Correr flake8
      run: |
        flake8 . \
          --max-line-length=100 \
          --exclude=.git,__pycache__,venv
```

---

## Tests: verificar que el código funciona

Para Python, `pytest` es el framework de testing más usado.

```yaml
test:
  needs: lint
  runs-on: ubuntu-latest
  steps:
    - uses: actions/checkout@v4

    - uses: actions/setup-python@v5
      with:
        python-version: '3.11'

    - name: Instalar dependencias
      run: pip install -r requirements.txt pytest

    - name: Correr tests
      run: pytest tests/ -v
```

---

## Amazon ECR — Container Registry

ECR (Elastic Container Registry) es el registry de imágenes Docker de AWS. Es donde vas a guardar las imágenes que buildea el pipeline para luego deployarlas en EC2.

### Crear un repositorio ECR

```bash
aws ecr create-repository \
  --repository-name jrdev-app \
  --region us-east-1
```

El comando devuelve el URI del repositorio: `123456789012.dkr.ecr.us-east-1.amazonaws.com/jrdev-app`.

### Autenticarse con ECR

Para hacer push de imágenes, Docker necesita autenticarse con ECR:

```bash
aws ecr get-login-password --region us-east-1 | \
  docker login --username AWS --password-stdin \
  123456789012.dkr.ecr.us-east-1.amazonaws.com
```

En GitHub Actions, esto se hace con la action oficial de AWS:

```yaml
- uses: aws-actions/configure-aws-credentials@v4
  with:
    aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
    aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
    aws-region: us-east-1

- uses: aws-actions/amazon-ecr-login@v2
  id: login-ecr
  # Outputs: registry (el URI del ECR)
```

---

## Build y push de imagen Docker

```yaml
build-push:
  needs: test
  runs-on: ubuntu-latest
  steps:
    - uses: actions/checkout@v4

    - uses: aws-actions/configure-aws-credentials@v4
      with:
        aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
        aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
        aws-region: us-east-1

    - uses: aws-actions/amazon-ecr-login@v2
      id: login-ecr

    - name: Buildear y pushear imagen
      env:
        REGISTRY: ${{ steps.login-ecr.outputs.registry }}
        REPOSITORY: jrdev-app
        IMAGE_TAG: ${{ github.sha }}
      run: |
        docker build -t $REGISTRY/$REPOSITORY:$IMAGE_TAG .
        docker push $REGISTRY/$REPOSITORY:$IMAGE_TAG

        # También taggear como latest en main
        if [ "${{ github.ref_name }}" = "main" ]; then
          docker tag $REGISTRY/$REPOSITORY:$IMAGE_TAG $REGISTRY/$REPOSITORY:latest
          docker push $REGISTRY/$REPOSITORY:latest
        fi
```

El tag `${{ github.sha }}` es el hash del commit. Esto es la práctica correcta: cada imagen tiene un tag inmutable que identifica exactamente qué commit buildeó. Usar `:latest` solo como conveniencia adicional, nunca como el tag principal.

---

## Secrets en GitHub Actions

Los secretos para AWS se configuran en el repositorio en `Settings > Secrets and variables > Actions > New repository secret`.

Para el pipeline de CI necesitás:
- `AWS_ACCESS_KEY_ID`: el access key del usuario IAM
- `AWS_SECRET_ACCESS_KEY`: el secret key del usuario IAM
- `AWS_ACCOUNT_ID`: el ID de la cuenta AWS (para construir el URI del ECR)

**Nunca** commiteés credenciales en el código. Si accidentalmente commiteas una clave de AWS, rotate las credenciales inmediatamente — los bots escanean GitHub en tiempo real buscando credenciales expuestas.

---

## Caché de dependencias y capas Docker

Los builds de CI son lentos por defecto porque instalan todo desde cero en cada ejecución. Hay dos optimizaciones principales:

### Caché de dependencias Python

```yaml
- uses: actions/setup-python@v5
  with:
    python-version: '3.11'
    cache: 'pip'              # cachear pip automáticamente
```

### Caché de capas Docker (BuildKit)

```yaml
- name: Set up Docker Buildx
  uses: docker/setup-buildx-action@v3

- name: Buildear con caché
  uses: docker/build-push-action@v5
  with:
    context: .
    push: true
    tags: ${{ env.REGISTRY }}/${{ env.REPOSITORY }}:${{ github.sha }}
    cache-from: type=gha          # leer caché de GitHub Actions
    cache-to: type=gha,mode=max   # escribir caché
```

---

## Status checks: bloquear merge si el pipeline falla

En la configuración del repositorio (`Settings > Branches > Branch protection rules`), se puede configurar que el pipeline de CI sea un "required status check". Con esto habilitado, GitHub bloquea el botón de merge si el pipeline no pasó.

Esto es la barrera técnica que garantiza que nada llega a `main` sin pasar la verificación automática.

---

## Por qué le importa esto a un SWE

Un ingeniero que puede configurar un pipeline de CI completo — lint, test, build, push a registry — está contribuyendo a que todo el equipo trabaje con más confianza. Cada PR que pasa el pipeline es una garantía de que no rompiste nada obvio. Y cuando el pipeline falla, la información está ahí para debuggear en minutos, no horas.
