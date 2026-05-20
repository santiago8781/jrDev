# Ejercicios — Sesión 08: Terraform Introducción

Completar todos los ejercicios localmente y en AWS. Guardar los planes, outputs, y reflexiones en `respuestas.md`.

Ticket: `JRDEV-017`
Rama: `feat/JRDEV-017-sesion-08-terraform-intro`

---

## Ejercicio 1: Instalar y configurar Terraform

**Objetivo:** Tener Terraform instalado y verificar que funciona con las credenciales de AWS.

1. Instalar Terraform:
   ```bash
   # macOS con Homebrew
   brew tap hashicorp/tap
   brew install hashicorp/tap/terraform

   # Verificar
   terraform version
   ```

2. Crear el directorio de trabajo:
   ```bash
   mkdir -p ~/jrdev-practica/sesion-08
   cd ~/jrdev-practica/sesion-08
   ```

3. Crear el archivo `main.tf` con el provider de AWS:
   ```hcl
   terraform {
     required_providers {
       aws = {
         source  = "hashicorp/aws"
         version = "~> 5.0"
       }
     }

     required_version = ">= 1.6"
   }

   provider "aws" {
     region = "us-east-1"
   }
   ```

4. Inicializar el directorio:
   ```bash
   terraform init
   ```
   ¿Qué descargó Terraform? ¿Qué directorio creó?

5. Verificar que puede autenticarse con AWS:
   ```bash
   terraform plan
   ```
   Sin recursos definidos, el plan debe decir "No changes. Your infrastructure matches the configuration."

**Criterio de éxito:** `terraform init` y `terraform plan` terminan sin errores.

---

## Ejercicio 2: Crear un bucket S3 con Terraform

**Objetivo:** Definir, planificar, y crear un recurso AWS con Terraform.

1. Agregar a `main.tf` la definición del bucket (o crear un archivo separado `s3.tf`):
   ```hcl
   resource "aws_s3_bucket" "practica" {
     bucket = "jrdev-tf-practica-<tus-iniciales>-001"

     tags = {
       Environment  = "desarrollo"
       Proyecto     = "jrdev"
       GestionadoPor = "terraform"
       Sesion       = "08"
     }
   }

   output "bucket_name" {
     description = "Nombre del bucket creado"
     value       = aws_s3_bucket.practica.bucket
   }

   output "bucket_arn" {
     description = "ARN del bucket"
     value       = aws_s3_bucket.practica.arn
   }
   ```

2. Formatear el código:
   ```bash
   terraform fmt
   ```
   ¿Modificó algo?

3. Validar la sintaxis:
   ```bash
   terraform validate
   ```

4. Ver el plan:
   ```bash
   terraform plan
   ```
   Leer el output con atención. ¿Qué dice que va a crear? ¿Cuántos recursos?

5. Aplicar:
   ```bash
   terraform apply
   ```
   Terraform pedirá confirmación. Escribir `yes` y enter.

6. Verificar que el bucket existe en AWS:
   ```bash
   aws s3 ls | grep jrdev-tf
   ```

7. Ver el state generado:
   ```bash
   terraform show
   cat terraform.tfstate
   ```
   ¿Qué información contiene el state file?

**Criterio de éxito:** El bucket existe en S3 y el state lo registra correctamente.

---

## Ejercicio 3: Modificar el recurso

**Objetivo:** Entender cómo Terraform detecta y aplica cambios.

1. Agregar versioning al bucket. Agregar al `main.tf` (o en un archivo `s3.tf`):
   ```hcl
   resource "aws_s3_bucket_versioning" "practica" {
     bucket = aws_s3_bucket.practica.id

     versioning_configuration {
       status = "Enabled"
     }
   }
   ```

2. Ver el plan:
   ```bash
   terraform plan
   ```
   ¿Qué dice que va a agregar? ¿Va a destruir el bucket existente?

3. Aplicar el cambio:
   ```bash
   terraform apply
   ```

4. Ahora modificar los tags del bucket — cambiar el valor de `Environment` a `"produccion"`:
   ```hcl
   tags = {
     Environment  = "produccion"
     ...
   }
   ```

5. Correr el plan:
   ```bash
   terraform plan
   ```
   ¿Qué acción muestra? ¿Es `+` (crear), `~` (modificar), o `-` (destruir)?

6. Aplicar el cambio:
   ```bash
   terraform apply
   ```

7. En `respuestas.md`: ¿cuándo una modificación en Terraform requiere destruir y recrear el recurso? ¿Cuándo solo modifica en el lugar?

**Criterio de éxito:** Podés modificar recursos existentes y entender la diferencia entre un cambio in-place y uno que requiere recreación.

---

## Ejercicio 4: Variables y outputs

**Objetivo:** Parametrizar la configuración con variables.

1. Crear el archivo `variables.tf`:
   ```hcl
   variable "ambiente" {
     description = "Ambiente de deploy (desarrollo, staging, produccion)"
     type        = string
     default     = "desarrollo"
   }

   variable "proyecto" {
     description = "Nombre del proyecto"
     type        = string
     default     = "jrdev"
   }
   ```

2. Crear el archivo `locals.tf`:
   ```hcl
   locals {
     prefijo = "${var.proyecto}-${var.ambiente}"

     tags_comunes = {
       Proyecto      = var.proyecto
       Ambiente      = var.ambiente
       GestionadoPor = "terraform"
     }
   }
   ```

3. Modificar el bucket para usar las variables:
   ```hcl
   resource "aws_s3_bucket" "practica" {
     bucket = "${local.prefijo}-tf-practica-<tus-iniciales>"
     tags   = local.tags_comunes
   }
   ```

4. Correr el plan para verificar cómo se resuelven las variables:
   ```bash
   terraform plan
   ```
   ¿Cuál es el nombre del bucket en el plan?

5. Probar sobreescribir la variable desde la CLI:
   ```bash
   terraform plan -var="ambiente=staging"
   ```
   ¿Cambia el nombre del bucket en el plan?

**Criterio de éxito:** La configuración usa variables y locals, y los valores se pueden sobreescribir desde la CLI.

---

## Ejercicio 5: Destruir infraestructura

**Objetivo:** Entender cómo `terraform destroy` funciona y por qué hay que leer el plan.

1. Ver qué recursos existen en el state:
   ```bash
   terraform state list
   ```

2. Ver el plan de destrucción:
   ```bash
   terraform plan -destroy
   ```
   ¿Qué recursos dice que va a eliminar?

3. Destruir todo:
   ```bash
   terraform destroy
   ```
   Terraform pide confirmación. Escribir `yes`.

4. Verificar que el bucket no existe más:
   ```bash
   aws s3 ls | grep jrdev-tf
   ```

5. Verificar el state después de la destrucción:
   ```bash
   cat terraform.tfstate
   ```
   ¿Tiene recursos? ¿Qué dice?

**Criterio de éxito:** Todos los recursos fueron destruidos y el state refleja el estado vacío.

---

## Ejercicio 6: .gitignore para Terraform

**Objetivo:** Configurar qué archivos de Terraform no deben ir al repositorio.

1. Crear `.gitignore` en el directorio del proyecto:
   ```
   # Estado de Terraform — contiene información sensible
   terraform.tfstate
   terraform.tfstate.backup
   .terraform.tfstate.lock.info

   # Directorio de plugins y módulos descargados
   .terraform/

   # Variables con valores reales (si contienen secretos)
   *.tfvars
   !terraform.tfvars.example

   # Archivos de crash
   crash.log
   crash.*.log

   # Archivos generados por el CLI de Terraform
   override.tf
   override.tf.json
   *_override.tf
   *_override.tf.json
   ```

2. Crear un `terraform.tfvars.example` para documentar las variables:
   ```hcl
   ambiente = "desarrollo"
   proyecto = "jrdev"
   ```

3. En `respuestas.md`: ¿por qué el `terraform.tfstate` no debe ir en el repositorio? ¿Qué información sensible puede contener?

**Criterio de éxito:** El `.gitignore` está configurado correctamente y el state no sería commiteado accidentalmente.

---

## Entrega

Crear `respuestas.md` con:
- Output de `terraform init`
- Output de `terraform plan` para la creación del bucket (ejercicio 2)
- Output de `terraform plan` para la modificación de tags (ejercicio 3)
- Respuestas a las preguntas de cada ejercicio
- Reflexión: ¿qué ventaja tiene Terraform sobre crear el bucket manualmente con la CLI de AWS?

Los archivos a incluir en el PR:
- `main.tf` (o `provider.tf`)
- `s3.tf`
- `variables.tf`
- `locals.tf`
- `outputs.tf` (si aplica)
- `.gitignore`
- `terraform.tfvars.example`
- `respuestas.md`

**No incluir**: `terraform.tfstate`, `terraform.tfstate.backup`, el directorio `.terraform/`.

Abrir PR con la rama `feat/JRDEV-017-sesion-08-terraform-intro`.
