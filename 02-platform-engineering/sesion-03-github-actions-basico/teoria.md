# Sesión 03 — GitHub Actions: Básico

## Por qué automatizar con GitHub Actions

Cada vez que un desarrollador hace push a un repositorio, hay una serie de tareas que siempre deberían ocurrir: verificar que el código no tiene errores de estilo, correr los tests, verificar que la imagen Docker buildea correctamente. Hacerlo manualmente es lento y propenso a olvidos.

GitHub Actions permite definir esas tareas como código — workflows que se ejecutan automáticamente en respuesta a eventos en el repositorio. El resultado es que el pipeline de verificación corre solo, sin intervención humana, en cada PR y en cada push.

Para un ingeniero de plataforma, entender Actions es fundamental: es la herramienta con la que se implementa CI/CD en GitHub.

---

## Anatomía de un workflow

Los workflows viven en el directorio `.github/workflows/` del repositorio, en archivos YAML.

```yaml
# .github/workflows/ci.yml

name: CI                          # nombre que aparece en la UI de GitHub

on:                               # triggers — cuándo ejecutar este workflow
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:                             # uno o más jobs
  verificar:                      # nombre del job (identificador)
    runs-on: ubuntu-latest        # en qué tipo de runner ejecutar

    steps:                        # lista de pasos dentro del job
      - name: Clonar el repositorio
        uses: actions/checkout@v4  # usar una action del marketplace

      - name: Mostrar la versión de Python
        run: python --version      # ejecutar un comando shell

      - name: Ejecutar tests
        run: |                     # bloque multi-línea
          pip install pytest
          pytest tests/
```

### Los componentes

**Triggers (`on`)**: definen cuándo se ejecuta el workflow. Los más comunes son:
- `push`: cuando se hace push a una rama
- `pull_request`: cuando se abre, actualiza, o sincroniza un PR
- `workflow_dispatch`: trigger manual desde la UI de GitHub
- `schedule`: ejecución programada con sintaxis cron

**Jobs**: unidades de ejecución independientes. Por defecto corren en paralelo. Si hay dependencias entre jobs, se define con `needs`.

**Steps**: pasos dentro de un job. Se ejecutan secuencialmente. Si un step falla, el job falla (a menos que se configure `continue-on-error`).

**Runners**: las máquinas virtuales donde corre el job. GitHub provee `ubuntu-latest`, `windows-latest`, `macos-latest`. También es posible usar self-hosted runners.

---

## Tipos de triggers

```yaml
on:
  # Push a ramas específicas
  push:
    branches:
      - main
      - 'release/*'     # patrón glob
    paths:
      - 'src/**'        # solo si cambia algo en src/

  # En pull requests hacia main
  pull_request:
    branches: [main]
    types: [opened, synchronize, reopened]

  # Trigger manual con parámetros opcionales
  workflow_dispatch:
    inputs:
      ambiente:
        description: 'Ambiente de deploy'
        required: true
        default: 'staging'
        type: choice
        options:
          - staging
          - production

  # Programado: todos los días a las 2am UTC
  schedule:
    - cron: '0 2 * * *'
```

---

## Contextos

Los contextos son objetos que exponen información sobre el workflow, el repositorio, y el ambiente. Se acceden con la sintaxis `${{ contexto.propiedad }}`.

```yaml
steps:
  - name: Información del contexto
    run: |
      echo "Repositorio: ${{ github.repository }}"
      echo "Rama: ${{ github.ref_name }}"
      echo "SHA del commit: ${{ github.sha }}"
      echo "Actor: ${{ github.actor }}"
      echo "Evento: ${{ github.event_name }}"
```

Los contextos más usados:
- `github`: información del evento, repositorio, commit, branch
- `env`: variables de entorno del workflow
- `secrets`: secretos configurados en el repositorio (no se imprimen en logs)
- `jobs`: outputs de otros jobs (cuando hay dependencias)
- `runner`: información sobre la máquina donde corre el job

---

## Steps: uses vs run

Un step puede hacer dos cosas: usar una action pre-construida (`uses`) o ejecutar comandos shell (`run`).

### uses — actions del marketplace

```yaml
steps:
  # Clonar el repositorio
  - uses: actions/checkout@v4

  # Configurar Python
  - uses: actions/setup-python@v5
    with:
      python-version: '3.11'

  # Login a Docker Hub
  - uses: docker/login-action@v3
    with:
      username: ${{ secrets.DOCKER_USERNAME }}
      password: ${{ secrets.DOCKER_PASSWORD }}
```

Las actions tienen versiones — siempre pinear a una versión mayor (`@v4`, `@v3`). No usar `@main` o `@latest` en producción — una actualización de la action podría romper el workflow.

### run — comandos shell

```yaml
steps:
  - name: Instalar dependencias
    run: pip install -r requirements.txt

  - name: Comandos múltiples
    run: |
      echo "Iniciando proceso..."
      flake8 .
      pytest tests/ -v

  - name: Comando con variable de entorno
    env:
      MI_VARIABLE: "valor"
    run: echo "La variable es $MI_VARIABLE"
```

---

## Variables de entorno y secrets

### Variables de entorno

Se pueden definir a nivel de workflow, job, o step:

```yaml
env:
  PYTHON_VERSION: '3.11'    # nivel workflow — disponible en todos los jobs

jobs:
  build:
    env:
      APP_ENV: testing       # nivel job
    steps:
      - name: Build
        env:
          BUILD_FLAGS: '--verbose'   # nivel step
        run: python build.py $BUILD_FLAGS
```

### Secrets

Los secretos se configuran en `Settings > Secrets and variables > Actions` del repositorio. En el workflow se acceden con `${{ secrets.NOMBRE_DEL_SECRETO }}`.

```yaml
steps:
  - name: Usar secreto
    env:
      API_KEY: ${{ secrets.API_KEY }}
    run: curl -H "Authorization: Bearer $API_KEY" https://api.ejemplo.com/
```

Los secretos nunca se imprimen en los logs — GitHub los enmascara automáticamente. Si intentás hacer `echo ${{ secrets.ALGO }}`, el output mostrará `***`.

---

## Artifacts

Los artifacts son archivos que un job produce y que se pueden descargar después o pasar a otros jobs.

```yaml
jobs:
  build:
    steps:
      - name: Buildear
        run: python build.py --output dist/

      - name: Subir artifact
        uses: actions/upload-artifact@v4
        with:
          name: app-dist
          path: dist/
          retention-days: 7    # cuántos días guardar el artifact

  deploy:
    needs: build
    steps:
      - name: Bajar artifact
        uses: actions/download-artifact@v4
        with:
          name: app-dist
          path: dist/

      - name: Deployar
        run: ./deploy.sh dist/
```

---

## Jobs dependientes y paralelos

Por defecto, los jobs de un workflow corren en paralelo. Para definir dependencias:

```yaml
jobs:
  lint:
    runs-on: ubuntu-latest
    steps: [...]

  test:
    runs-on: ubuntu-latest
    steps: [...]

  build:
    needs: [lint, test]        # espera que lint y test terminen con éxito
    runs-on: ubuntu-latest
    steps: [...]
```

Si `lint` o `test` fallan, `build` no se ejecuta.

---

## Por qué le importa esto a un SWE

Un PR sin pipeline automatizado es un PR que podría mergear código roto. En cualquier empresa seria, no se puede hacer merge a `main` si el pipeline no pasó. Saber escribir y mantener GitHub Actions es la habilidad que permite a un equipo moverse rápido con confianza — cada cambio llega verificado antes de tocar producción.
