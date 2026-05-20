# Ejercicios — Sesión 03: GitHub Actions Básico

Completar todos los ejercicios en un repositorio real de GitHub. Guardar los outputs, links a workflow runs, y respuestas en `respuestas.md`.

Ticket: `JRDEV-012`
Rama: `feat/JRDEV-012-sesion-03-github-actions-basico`

---

## Prerequisito: repositorio de práctica

Si no tenés un repositorio de práctica en tu cuenta de GitHub, crear uno ahora:
1. Ir a GitHub y crear un repositorio nuevo: `jrdev-practica-actions`
2. Clonarlo localmente
3. Todo el trabajo de esta sesión va en ese repositorio

---

## Ejercicio 1: Primer workflow

**Objetivo:** Crear y disparar el primer workflow de GitHub Actions.

1. En el repositorio, crear la estructura de directorios:
   ```bash
   mkdir -p .github/workflows
   ```

2. Crear el archivo `.github/workflows/hola-mundo.yml`:
   ```yaml
   name: Hola Mundo

   on:
     push:
       branches: [main]
     workflow_dispatch:

   jobs:
     saludo:
       runs-on: ubuntu-latest

       steps:
         - name: Clonar repositorio
           uses: actions/checkout@v4

         - name: Mostrar información del evento
           run: |
             echo "Repositorio: ${{ github.repository }}"
             echo "Rama: ${{ github.ref_name }}"
             echo "Commit SHA: ${{ github.sha }}"
             echo "Actor: ${{ github.actor }}"
             echo "Evento: ${{ github.event_name }}"

         - name: Mostrar fecha y hora del runner
           run: |
             echo "Fecha y hora UTC: $(date -u)"
             echo "Sistema operativo: $(uname -a)"
   ```

3. Hacer commit y push:
   ```bash
   git add .github/workflows/hola-mundo.yml
   git commit -m "feat: agrega workflow hola-mundo"
   git push origin main
   ```

4. Ir a la pestaña **Actions** del repositorio en GitHub. ¿Apareció el workflow? ¿Cuál es el estado?

5. Hacer clic en el workflow run, luego en el job, y explorar los logs de cada step.

6. Disparar el workflow manualmente desde la UI (botón "Run workflow"). ¿Qué diferencia hay en el valor de `github.event_name`?

**Criterio de éxito:** El workflow corre exitosamente en push y en dispatch manual. Podés navegar los logs de cada step.

---

## Ejercicio 2: Validar permisos de scripts

**Objetivo:** Construir un paso de validación que verifique buenas prácticas en el repositorio.

1. Crear un script de ejemplo que vamos a validar:
   ```bash
   mkdir -p scripts

   cat > scripts/healthcheck.sh << 'EOF'
   #!/bin/bash
   set -euo pipefail

   ENDPOINT="${1:-http://localhost:8080/health}"

   echo "Verificando: $ENDPOINT"
   HTTP_CODE=$(curl -s -o /dev/null -w "%{http_code}" "$ENDPOINT")

   if [ "$HTTP_CODE" = "200" ]; then
       echo "OK: el servicio responde con 200"
       exit 0
   else
       echo "ERROR: el servicio respondio con $HTTP_CODE"
       exit 1
   fi
   EOF

   cat > scripts/build.sh << 'EOF'
   #!/bin/bash
   set -euo pipefail

   IMAGE_NAME="${1:-mi-app}"
   TAG="${2:-latest}"

   echo "Buildeando $IMAGE_NAME:$TAG"
   docker build -t "$IMAGE_NAME:$TAG" .
   echo "Build exitoso"
   EOF
   ```

2. Por ahora, NO darles permisos de ejecución (a propósito, para probar el workflow):
   ```bash
   # Verificar que no tienen permisos de ejecución
   ls -la scripts/
   ```

3. Crear el workflow `.github/workflows/validar-scripts.yml`:
   ```yaml
   name: Validar Scripts

   on:
     push:
     pull_request:

   jobs:
     validar-permisos:
       runs-on: ubuntu-latest

       steps:
         - name: Clonar repositorio
           uses: actions/checkout@v4

         - name: Verificar permisos de ejecución en scripts .sh
           run: |
             echo "Verificando archivos .sh en el repositorio..."
             SCRIPTS_SIN_PERMISO=0

             while IFS= read -r -d '' script; do
               if [ ! -x "$script" ]; then
                 echo "FALTA PERMISO DE EJECUCION: $script"
                 SCRIPTS_SIN_PERMISO=$((SCRIPTS_SIN_PERMISO + 1))
               else
                 echo "OK: $script"
               fi
             done < <(find . -name "*.sh" -not -path "./.git/*" -print0)

             if [ $SCRIPTS_SIN_PERMISO -gt 0 ]; then
               echo "Error: $SCRIPTS_SIN_PERMISO script(s) sin permiso de ejecucion"
               exit 1
             fi

             echo "Todos los scripts tienen permisos correctos"
   ```

4. Hacer commit y push — el workflow debería **fallar**:
   ```bash
   git add .
   git commit -m "feat: agrega scripts de ejemplo y workflow de validacion"
   git push origin main
   ```

5. Observar el fallo en la pestaña Actions. ¿Qué dice el mensaje de error?

6. Corregir el problema dando permisos a los scripts:
   ```bash
   chmod +x scripts/healthcheck.sh scripts/build.sh
   git add scripts/
   git commit -m "fix: agrega permisos de ejecucion a scripts"
   git push origin main
   ```

7. ¿El workflow ahora pasa?

**Criterio de éxito:** Podés observar un workflow fallar, entender por qué, corregirlo, y ver cómo pasa.

---

## Ejercicio 3: Artifact con timestamp del build

**Objetivo:** Generar y subir un artifact desde un workflow.

1. Crear el workflow `.github/workflows/build-info.yml`:
   ```yaml
   name: Build Info

   on:
     push:
       branches: [main]
     workflow_dispatch:

   jobs:
     generar-info:
       runs-on: ubuntu-latest

       steps:
         - name: Clonar repositorio
           uses: actions/checkout@v4

         - name: Generar archivo de build info
           run: |
             mkdir -p build-artifacts

             cat > build-artifacts/build-info.txt << EOF
             ================================
             BUILD INFO
             ================================
             Fecha:        $(date -u '+%Y-%m-%d %H:%M:%S UTC')
             Repositorio:  ${{ github.repository }}
             Rama:         ${{ github.ref_name }}
             Commit SHA:   ${{ github.sha }}
             Actor:        ${{ github.actor }}
             Runner OS:    ${{ runner.os }}
             Evento:       ${{ github.event_name }}
             ================================
             EOF

             echo "Archivo generado:"
             cat build-artifacts/build-info.txt

         - name: Subir artifact
           uses: actions/upload-artifact@v4
           with:
             name: build-info-${{ github.run_number }}
             path: build-artifacts/
             retention-days: 7
   ```

2. Hacer commit y push. Luego ir a la UI de Actions, abrir el workflow run, y descargar el artifact desde la sección "Artifacts" al final de la página.

3. Abrir el archivo descargado. ¿Tiene los valores correctos del commit y la fecha?

4. Correr el workflow varias veces (con `workflow_dispatch`). ¿Cómo cambia el `github.run_number`?

**Criterio de éxito:** Podés descargar el artifact y verificar que contiene la información correcta del build.

---

## Ejercicio 4: Jobs dependientes

**Objetivo:** Entender cómo los jobs se encadenan y qué pasa cuando uno falla.

1. Crear `.github/workflows/pipeline-ejemplo.yml`:
   ```yaml
   name: Pipeline Ejemplo

   on:
     push:
     workflow_dispatch:

   jobs:
     lint:
       runs-on: ubuntu-latest
       steps:
         - uses: actions/checkout@v4
         - name: Simular lint
           run: |
             echo "Corriendo lint..."
             sleep 2
             echo "Lint OK"

     test:
       runs-on: ubuntu-latest
       steps:
         - uses: actions/checkout@v4
         - name: Simular tests
           run: |
             echo "Corriendo tests..."
             sleep 3
             echo "Tests OK"

     build:
       needs: [lint, test]
       runs-on: ubuntu-latest
       steps:
         - uses: actions/checkout@v4
         - name: Simular build
           run: |
             echo "Buildeando..."
             echo "Build completado en: $(date -u)"

         - name: Guardar timestamp
           run: |
             mkdir -p artifacts
             echo "$(date -u '+%Y-%m-%dT%H:%M:%SZ')" > artifacts/build-timestamp.txt

         - uses: actions/upload-artifact@v4
           with:
             name: build-output
             path: artifacts/
   ```

2. Hacer push. En la UI de Actions, observar cómo `lint` y `test` corren en paralelo, y cómo `build` espera a que ambos terminen.

3. Modificar el job `lint` para que falle a propósito:
   ```yaml
   - name: Simular lint con fallo
     run: |
       echo "Corriendo lint..."
       exit 1
   ```

4. Hacer push y observar. ¿Qué le pasa al job `build` cuando `lint` falla?

5. Revertir el cambio para que `lint` vuelva a pasar.

**Criterio de éxito:** Podés visualizar la ejecución paralela de jobs y entender cómo `needs` controla el flujo.

---

## Ejercicio 5: Trigger por pull request

**Objetivo:** Entender cómo los workflows se comportan en PRs.

1. Crear una rama nueva:
   ```bash
   git checkout -b feat/JRDEV-012-sesion-03-github-actions-basico
   ```

2. Hacer un cambio pequeño (por ejemplo, agregar un comentario a un script):
   ```bash
   # Agregar una línea de comentario al inicio de healthcheck.sh
   ```

3. Hacer commit y push de la rama:
   ```bash
   git add .
   git commit -m "feat: completa ejercicios sesion 03"
   git push origin feat/JRDEV-012-sesion-03-github-actions-basico
   ```

4. Abrir un Pull Request en GitHub hacia `main`.

5. Observar los checks que aparecen en la interfaz del PR. ¿Qué workflows se disparan? ¿En qué contexto corren (push o pull_request)?

6. En la pestaña Actions, comparar el workflow run del PR con el run del push directo a main. ¿Qué diferencias hay en el contexto (`github.ref`, `github.event_name`)?

**Criterio de éxito:** Entendés que los PRs pueden disparar workflows separados y que el contexto es diferente al de un push directo.

---

## Entrega

Crear `respuestas.md` con:
- Links a cada workflow run en GitHub (URL de la pestaña Actions)
- Capturas o copias del output de los steps más importantes
- Respuesta a: ¿qué diferencia hay entre usar `uses` y `run` en un step?
- Respuesta a: ¿por qué no se debe usar `@latest` al referenciar una action?
- Reflexión sobre qué validaciones automáticas agregarías en el pipeline de cualquier proyecto Python

Abrir el PR desde la rama `feat/JRDEV-012-sesion-03-github-actions-basico` hacia `main` con los archivos:
- `.github/workflows/hola-mundo.yml`
- `.github/workflows/validar-scripts.yml`
- `.github/workflows/build-info.yml`
- `.github/workflows/pipeline-ejemplo.yml`
- `scripts/healthcheck.sh`
- `scripts/build.sh`
- `respuestas.md`
