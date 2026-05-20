# Recursos — Sesión 05: GitHub Actions CI Pipeline

---

## Esencial

**Amazon ECR User Guide — Getting started**
Cómo crear repositorios ECR, autenticarse con Docker, hacer push y pull de imágenes, y configurar permisos. Buscar: "Amazon ECR User Guide getting started AWS documentation".

**aws-actions/configure-aws-credentials — README**
La action oficial de AWS para configurar credenciales en GitHub Actions. Explica cómo usarla correctamente incluyendo la opción de usar OIDC (sin access keys). Buscar: "aws-actions configure-aws-credentials GitHub".

**aws-actions/amazon-ecr-login — README**
La action oficial para autenticarse con ECR desde GitHub Actions. Buscar: "aws-actions amazon-ecr-login GitHub".

**Caching dependencies — GitHub docs**
Cómo usar `actions/cache` y la opción `cache: 'pip'` en `setup-python` para acelerar los builds de CI. Buscar: "caching dependencies to speed up workflows GitHub Actions documentation".

**flake8 documentation**
Referencia completa de flake8: opciones de configuración, qué errores detecta, cómo crear un archivo `setup.cfg` o `.flake8` para configurarlo a nivel del proyecto. Buscar: "flake8 Python linter documentation".

---

## Para profundizar

**OIDC con GitHub Actions y AWS — sin access keys**
La forma moderna de autenticar GitHub Actions con AWS sin usar access keys: usando OpenID Connect (OIDC), los workflows obtienen credenciales temporales sin necesidad de guardar secretos. Buscar: "GitHub Actions OpenID Connect AWS OIDC IAM role".

**pytest documentation**
Documentación oficial de pytest: fixtures, parametrize, markers, plugins. Ir más allá de los tests básicos. Buscar: "pytest documentation Python testing".

**Docker Build Push action — cache y multi-platform**
La action `docker/build-push-action` tiene soporte avanzado de caché con BuildKit y puede buildear para múltiples arquitecturas (amd64 y arm64). Buscar: "docker build-push-action GitHub".

**ECR lifecycle policies — limpiar imágenes viejas**
Cómo configurar políticas en ECR para eliminar automáticamente imágenes viejas y evitar que el repositorio crezca indefinidamente. Buscar: "Amazon ECR lifecycle policies documentation".

**GitHub Actions: measuring CI pipeline performance**
Posts sobre cómo medir y optimizar el tiempo de un pipeline de CI: qué pasos tardan más, cómo usar el paralelismo, y cuándo vale la pena optimizar. Buscar: "GitHub Actions CI pipeline optimization speed".
