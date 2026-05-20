# Sesión 07 — GitHub Actions: CD Pipeline

## Qué es CD y cómo complementa CI

CI verifica que el código es correcto. CD (Continuous Delivery o Continuous Deployment) lleva ese código verificado hasta el entorno donde va a servir usuarios reales.

La diferencia entre los dos:
- **CI**: corre en cada PR, en cada branch. El objetivo es detectar problemas rápido.
- **CD**: corre cuando algo llega a `main`. El objetivo es que cada merge a `main` se traduzca en un deploy automático.

Juntos forman el pipeline completo: code review + CI garantizan que el código es de calidad; CD garantiza que llega a producción sin intervención manual.

---

## Estrategias de deploy

### In-place (rolling restart)

El servidor existente descarga la nueva imagen y reinicia el contenedor. Es simple y funciona bien para aplicaciones sin estado.

Desventaja: hay un momento de downtime mientras el contenedor viejo se detiene y el nuevo inicia.

```bash
# Script de deploy in-place
docker pull $REGISTRY/$IMAGE:$TAG
docker stop jrdev-app || true
docker rm jrdev-app || true
docker run -d --name jrdev-app -p 80:8080 --restart unless-stopped $REGISTRY/$IMAGE:$TAG
```

### Rolling

Se va reemplazando una instancia a la vez en un grupo de instancias. No hay downtime, pero requiere múltiples instancias. Apropiado para servicios con tráfico real.

### Blue-Green

Se mantienen dos entornos idénticos (blue y green). El tráfico va a uno de ellos. Para deployar, se actualiza el entorno que no recibe tráfico, se verifica que funciona, y luego se cambia el tráfico al entorno nuevo. Rollback instantáneo.

Para el programa, usaremos in-place por simplicidad. En un entorno de producción real, blue-green o rolling son preferibles.

---

## Deploy a EC2 por SSH desde GitHub Actions

El job de deploy necesita:
1. Conectarse al servidor EC2 por SSH
2. Autenticarse con ECR
3. Hacer pull de la nueva imagen
4. Reiniciar el contenedor con la nueva imagen
5. Verificar que el servicio está respondiendo

```yaml
deploy:
  name: Deploy a EC2
  needs: build-push
  runs-on: ubuntu-latest
  if: github.ref == 'refs/heads/main'   # solo en merge a main

  steps:
    - name: Deploy via SSH
      uses: appleboy/ssh-action@v1
      with:
        host: ${{ secrets.EC2_HOST }}
        username: ec2-user
        key: ${{ secrets.EC2_SSH_KEY }}
        script: |
          # Autenticarse con ECR
          aws ecr get-login-password --region us-east-1 | \
            docker login --username AWS --password-stdin \
            ${{ secrets.AWS_ACCOUNT_ID }}.dkr.ecr.us-east-1.amazonaws.com

          # Variables
          REGISTRY="${{ secrets.AWS_ACCOUNT_ID }}.dkr.ecr.us-east-1.amazonaws.com"
          IMAGE="$REGISTRY/jrdev-app:${{ github.sha }}"

          # Pull de la nueva imagen
          docker pull $IMAGE

          # Reiniciar con la nueva imagen
          docker stop jrdev-app || true
          docker rm jrdev-app || true
          docker run -d \
            --name jrdev-app \
            --restart unless-stopped \
            -p 80:8080 \
            $IMAGE

          echo "Deploy completado: $IMAGE"
```

---

## Secretos para el deploy

Además de los secretos de AWS del pipeline de CI, el deploy necesita:

**`EC2_HOST`**: la IP pública o Elastic IP de la instancia EC2.

**`EC2_SSH_KEY`**: el contenido completo del archivo `.pem` (la clave privada SSH). El contenido del archivo `.pem` — incluyendo las líneas `-----BEGIN RSA PRIVATE KEY-----` y `-----END RSA PRIVATE KEY-----`.

Para obtener el contenido del `.pem` para pegarlo como secreto:
```bash
cat ~/.ssh/jrdev-key.pem
```

---

## Condicional: deploy solo en merge a main

El job de deploy no debe correr en cada PR — solo cuando algo llega a `main`. Hay dos formas de controlarlo:

### Con `if` en el job

```yaml
deploy:
  needs: build-push
  if: github.ref == 'refs/heads/main' && github.event_name == 'push'
```

### Dividiendo el trigger del workflow

```yaml
# ci.yml: corre en PRs y en push a main, pero sin deploy
on:
  push:
    branches: [main]
  pull_request:

# cd.yml: corre solo en push a main (merge)
on:
  push:
    branches: [main]
```

El segundo enfoque es más claro: separa la responsabilidad de CI y CD en archivos distintos.

---

## Health check post-deploy

Después de deployar, verificar que el servicio está respondiendo antes de declarar el deploy como exitoso:

```bash
# Esperar que el servicio levante
RETRIES=0
MAX_RETRIES=10

until curl -sf http://localhost/health; do
  RETRIES=$((RETRIES + 1))
  if [ $RETRIES -ge $MAX_RETRIES ]; then
    echo "ERROR: el servicio no levantó después de $MAX_RETRIES intentos"
    exit 1
  fi
  echo "Intento $RETRIES/$MAX_RETRIES... esperando"
  sleep 5
done

echo "Servicio saludable"
```

Si el health check falla, el paso del workflow falla y GitHub notifica. El deploy anterior sigue corriendo porque no lo detuvimos antes de levantar el nuevo — aquí entra el rollback.

---

## Rollback manual

El rollback más simple: correr el contenedor con el tag anterior. Por eso es crítico usar el SHA del commit como tag: siempre podés volver a cualquier punto del historial.

```bash
# Ver los tags disponibles en ECR
aws ecr describe-images \
  --repository-name jrdev-app \
  --query 'imageDetails[*].[imageTags[0],imagePushedAt]' \
  --output table

# Rollback a un tag específico
PREVIOUS_SHA="abc1234..."
docker stop jrdev-app
docker rm jrdev-app
docker run -d \
  --name jrdev-app \
  --restart unless-stopped \
  -p 80:8080 \
  $REGISTRY/jrdev-app:$PREVIOUS_SHA
```

---

## Pipeline completo: CI + CD

La estructura final del pipeline:

```
PR abierto:
  └── ci.yml → lint → test → build-push (no deploy)

Merge a main:
  └── ci.yml → lint → test → build-push → deploy → health-check
```

Cada paso depende del anterior. Si el lint falla, no se corre test. Si el build falla, no se deploya. Si el health check falla, el deploy se marca como fallido y hay notificación.

---

## Por qué le importa esto a un SWE

Cuando el pipeline de CD está configurado correctamente, el costo de hacer un deploy es cero: es un merge a `main`. Eso cambia la cultura del equipo: los releases dejan de ser eventos estresantes y se convierten en algo rutinario. Los bugs se detectan más rápido porque el ciclo entre código y producción es de minutos, no días.
