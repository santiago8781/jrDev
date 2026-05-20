# Sesión 08 — Terraform: Introducción

## Qué es IaC y por qué importa

IaC (Infrastructure as Code) es la práctica de definir y gestionar la infraestructura con código, en vez de hacerlo manualmente a través de consolas web o scripts ad-hoc.

El problema con la infraestructura manual es el mismo que con el código sin tests: funciona hasta que alguien modifica algo, no queda registro de lo que se cambió, y cuando algo se rompe es difícil saber qué estaba antes. Con IaC, el estado deseado de la infraestructura está en el repositorio. Se puede revisar con `git log`, se puede hacer code review, y se puede reproducir en otro ambiente corriendo un solo comando.

Para un ingeniero de plataforma, IaC no es opcional. Es la forma correcta de gestionar infraestructura en cualquier empresa seria.

---

## Terraform vs CloudFormation vs Pulumi

**CloudFormation**: el servicio de IaC nativo de AWS. Sintaxis YAML o JSON verbosa. Solo funciona con AWS.

**Pulumi**: permite definir infraestructura en lenguajes de programación reales (Python, TypeScript, Go). Más flexible pero más complejo para empezar.

**Terraform**: sintaxis declarativa (HCL) diseñada para infraestructura. Soporta múltiples proveedores (AWS, GCP, Azure, Kubernetes, y cientos más). El más adoptado en la industria para entornos multi-cloud.

Terraform es el estándar en el programa porque es la herramienta que más probablemente Matías encuentre en su primer trabajo.

---

## HCL — HashiCorp Configuration Language

Terraform usa HCL (HashiCorp Configuration Language), un lenguaje declarativo diseñado para describir infraestructura. No es un lenguaje de programación — no tiene loops complejos ni OOP. Es una declaración del estado deseado.

### Provider: quién gestiona los recursos

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"    # cualquier versión 5.x
    }
  }

  required_version = ">= 1.6"
}

provider "aws" {
  region = "us-east-1"
}
```

### Resource: un recurso de infraestructura

```hcl
resource "aws_s3_bucket" "mi_bucket" {
  bucket = "jrdev-matias-tf-ejemplo"

  tags = {
    Environment = "desarrollo"
    Proyecto    = "jrdev"
  }
}
```

La sintaxis es `resource "<tipo>" "<nombre_local>"`. El tipo (`aws_s3_bucket`) define qué recurso es. El nombre local (`mi_bucket`) es como se referencia dentro de Terraform — no es el nombre real del bucket en AWS.

Para referenciar el bucket en otro recurso:
```hcl
resource "aws_s3_bucket_versioning" "mi_bucket" {
  bucket = aws_s3_bucket.mi_bucket.id   # referencia al recurso

  versioning_configuration {
    status = "Enabled"
  }
}
```

### Variables: parametrizar la configuración

```hcl
# variables.tf
variable "region" {
  description = "Región de AWS"
  type        = string
  default     = "us-east-1"
}

variable "nombre_bucket" {
  description = "Nombre del bucket S3"
  type        = string
  # Sin default: Terraform lo pide al hacer apply
}
```

Para usar una variable: `var.nombre_bucket`.

Para pasar valores a las variables:
```bash
terraform apply -var="nombre_bucket=mi-bucket-unico"
# O con un archivo:
terraform apply -var-file="terraform.tfvars"
```

Archivo `terraform.tfvars`:
```hcl
nombre_bucket = "jrdev-matias-prod"
region        = "us-east-1"
```

### Outputs: exponer valores para uso externo

```hcl
# outputs.tf
output "bucket_name" {
  description = "Nombre del bucket creado"
  value       = aws_s3_bucket.mi_bucket.bucket
}

output "bucket_arn" {
  description = "ARN del bucket"
  value       = aws_s3_bucket.mi_bucket.arn
}
```

Después de `terraform apply`, los outputs se muestran en pantalla. También se pueden leer con `terraform output bucket_name`.

### Locals: valores calculados o reutilizables

```hcl
locals {
  nombre_comun = "jrdev-${var.ambiente}"
  tags_comunes = {
    Proyecto    = "jrdev"
    Ambiente    = var.ambiente
    GestionadoPor = "terraform"
  }
}

resource "aws_s3_bucket" "ejemplo" {
  bucket = "${local.nombre_comun}-assets"
  tags   = local.tags_comunes
}
```

---

## State: el corazón de Terraform

El **state** es un archivo JSON que Terraform usa para mapear los recursos definidos en el código con los recursos reales en AWS. Es la "memoria" de Terraform — sabe qué recursos creó y cuál es su estado actual.

```
Tu código HCL  →  terraform apply  →  AWS (recursos reales)
                                    ↓
                              terraform.tfstate (estado)
```

Sin el state, Terraform no puede saber si un recurso ya existe, qué atributos tiene, o si necesita actualizarse.

### Por qué el state es crítico

Si el state se corrompe o se pierde, Terraform ya no puede gestionar los recursos existentes. Necesitarías hacer `terraform import` para re-registrar cada recurso, o destruir y recrear todo desde cero.

Por defecto, el state se guarda localmente en `terraform.tfstate`. Para trabajo en equipo, el state debe vivir en un lugar compartido y con locking — eso se llama **remote state** y se cubre en la sesión 09.

**Nunca commiteés el `terraform.tfstate` en el repositorio.** Puede contener información sensible y causa conflictos en el trabajo en equipo.

---

## Comandos esenciales

```bash
# Inicializar: descarga el provider de AWS y configura el directorio
terraform init

# Formatear el código HCL
terraform fmt

# Validar la sintaxis del código
terraform validate

# Ver qué va a cambiar ANTES de aplicar (nunca hace cambios reales)
terraform plan

# Aplicar los cambios — crea/modifica/elimina recursos
terraform apply

# Aplicar sin pedir confirmación (para scripts)
terraform apply -auto-approve

# Ver el estado actual
terraform show

# Listar todos los recursos en el state
terraform state list

# Eliminar todos los recursos gestionados
terraform destroy
```

---

## El flujo de trabajo

```
1. Escribir o modificar recursos en .tf
2. terraform fmt        (formatear)
3. terraform validate   (verificar sintaxis)
4. terraform plan       (revisar qué va a cambiar)
5. terraform apply      (aplicar, previa revisión del plan)
6. git commit -m "..."  (versionar el cambio)
```

**Leer el plan antes de aplicar es obligatorio.** El output de `terraform plan` muestra exactamente qué recursos se van a crear (`+`), modificar (`~`), o destruir (`-`). Una modificación puede forzar la recreación del recurso (marcada con `-/+` en el plan), lo que significa downtime.

---

## Por qué le importa esto a un SWE

Un SWE que creó infraestructura manualmente en la consola de AWS tiene un problema: nadie más sabe cómo reproducir ese entorno. Cuando esa persona se va, el conocimiento se va con ella. Con Terraform, la infraestructura está en el repositorio: cualquiera puede leerla, modificarla, hacer code review, y reproducirla en otro ambiente. Eso no es solo buena práctica — es el estándar en cualquier empresa que se toma la operabilidad en serio.
