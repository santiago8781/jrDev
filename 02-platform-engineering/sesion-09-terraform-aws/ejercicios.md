# Ejercicios — Sesión 09: Terraform AWS Stack Completo

El objetivo de esta sesión es escribir con Terraform toda la infraestructura que se creó manualmente en las sesiones 04-06. Al final, `terraform apply` reproduce el entorno completo desde cero.

Ticket: `JRDEV-018`
Rama: `feat/JRDEV-018-sesion-09-terraform-aws`

---

## Ejercicio 1: Configurar el remote state

**Objetivo:** Crear el bucket S3 y la tabla DynamoDB para el remote state, y configurar el backend.

### Paso 1: Crear los recursos de bootstrap

Estos recursos se crean manualmente (con la CLI) una sola vez — son el prerequisito para el remote state.

```bash
# Bucket S3 para el state
aws s3 mb s3://jrdev-terraform-state-<tus-iniciales> --region us-east-1

# Habilitar versioning en el bucket (para poder recuperar versiones anteriores del state)
aws s3api put-bucket-versioning \
  --bucket jrdev-terraform-state-<tus-iniciales> \
  --versioning-configuration Status=Enabled

# Tabla DynamoDB para el locking
aws dynamodb create-table \
  --table-name jrdev-terraform-locks \
  --attribute-definitions AttributeName=LockID,AttributeType=S \
  --key-schema AttributeName=LockID,KeyType=HASH \
  --billing-mode PAY_PER_REQUEST \
  --region us-east-1

echo "Bootstrap completado"
```

### Paso 2: Crear la estructura de directorios

```bash
mkdir -p ~/jrdev-practica/sesion-09
cd ~/jrdev-practica/sesion-09
```

### Paso 3: Configurar el backend

Crear `provider.tf`:
```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }

  required_version = ">= 1.6"

  backend "s3" {
    bucket         = "jrdev-terraform-state-<tus-iniciales>"
    key            = "jrdev-app/terraform.tfstate"
    region         = "us-east-1"
    dynamodb_table = "jrdev-terraform-locks"
    encrypt        = true
  }
}

provider "aws" {
  region = var.region

  default_tags {
    tags = {
      GestionadoPor = "terraform"
      Proyecto      = "jrdev"
    }
  }
}
```

### Paso 4: Inicializar con el backend remoto

```bash
terraform init
```

¿Qué dice Terraform sobre el backend? ¿Dónde va a guardar el state ahora?

**Criterio de éxito:** `terraform init` configura el backend S3 y no hay errores.

---

## Ejercicio 2: Variables, locals, y outputs

**Objetivo:** Definir la estructura de variables del proyecto.

Crear `variables.tf`:
```hcl
variable "region" {
  description = "Region de AWS"
  type        = string
  default     = "us-east-1"
}

variable "ambiente" {
  description = "Ambiente de infraestructura"
  type        = string
  default     = "desarrollo"
}

variable "vpc_cidr" {
  description = "CIDR block para la VPC"
  type        = string
  default     = "10.0.0.0/16"
}

variable "public_subnet_cidr" {
  description = "CIDR block para la subnet publica"
  type        = string
  default     = "10.0.1.0/24"
}

variable "instance_type" {
  description = "Tipo de instancia EC2"
  type        = string
  default     = "t3.micro"
}

variable "key_pair_name" {
  description = "Nombre del key pair de EC2"
  type        = string
}

variable "ssh_allowed_cidr" {
  description = "CIDR desde donde se permite SSH (tu IP con /32)"
  type        = string
}
```

Crear `locals.tf`:
```hcl
locals {
  prefijo = "jrdev-${var.ambiente}"

  tags_comunes = {
    Ambiente = var.ambiente
    Sesion   = "09"
  }
}
```

Crear `terraform.tfvars` (no se commitea — en `.gitignore`):
```hcl
key_pair_name    = "jrdev-key"
ssh_allowed_cidr = "<tu-ip>/32"
```

Crear `terraform.tfvars.example` (sí se commitea):
```hcl
key_pair_name    = "nombre-del-keypair"
ssh_allowed_cidr = "0.0.0.0/0"  # reemplazar con tu IP real
```

Crear `.gitignore`:
```
.terraform/
terraform.tfstate
terraform.tfstate.backup
.terraform.tfstate.lock.info
terraform.tfvars
*.tfvars
!*.tfvars.example
crash.log
```

**Criterio de éxito:** Las variables están definidas y el proyecto tiene un `.gitignore` correcto.

---

## Ejercicio 3: Networking — VPC, subnets, y routing

**Objetivo:** Definir el stack de red con Terraform.

Crear `networking.tf`:
```hcl
# VPC
resource "aws_vpc" "main" {
  cidr_block           = var.vpc_cidr
  enable_dns_support   = true
  enable_dns_hostnames = true

  tags = merge(local.tags_comunes, { Name = "${local.prefijo}-vpc" })
}

# Subnet publica
resource "aws_subnet" "public" {
  vpc_id                  = aws_vpc.main.id
  cidr_block              = var.public_subnet_cidr
  availability_zone       = "${var.region}a"
  map_public_ip_on_launch = true

  tags = merge(local.tags_comunes, { Name = "${local.prefijo}-subnet-publica" })
}

# Internet Gateway
resource "aws_internet_gateway" "main" {
  vpc_id = aws_vpc.main.id

  tags = merge(local.tags_comunes, { Name = "${local.prefijo}-igw" })
}

# Route table para la subnet publica
resource "aws_route_table" "public" {
  vpc_id = aws_vpc.main.id

  route {
    cidr_block = "0.0.0.0/0"
    gateway_id = aws_internet_gateway.main.id
  }

  tags = merge(local.tags_comunes, { Name = "${local.prefijo}-rt-publica" })
}

# Asociar la route table con la subnet publica
resource "aws_route_table_association" "public" {
  subnet_id      = aws_subnet.public.id
  route_table_id = aws_route_table.public.id
}
```

1. Correr el plan:
   ```bash
   terraform plan
   ```
   ¿Cuántos recursos va a crear el stack de networking?

**Criterio de éxito:** El plan muestra los recursos de networking correctamente sin errores.

---

## Ejercicio 4: Security group e IAM

**Objetivo:** Definir el firewall y los permisos de la instancia.

Crear `security.tf`:
```hcl
# Security group
resource "aws_security_group" "app" {
  name        = "${local.prefijo}-app-sg"
  description = "Security group para la app jrdev"
  vpc_id      = aws_vpc.main.id

  ingress {
    description = "HTTP publico"
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  ingress {
    description = "SSH restringido"
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = [var.ssh_allowed_cidr]
  }

  egress {
    description = "Trafico saliente irrestricto"
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = merge(local.tags_comunes, { Name = "${local.prefijo}-app-sg" })
}
```

Crear `iam.tf`:
```hcl
# Trust policy para que EC2 asuma el role
data "aws_iam_policy_document" "ec2_assume_role" {
  statement {
    effect  = "Allow"
    actions = ["sts:AssumeRole"]

    principals {
      type        = "Service"
      identifiers = ["ec2.amazonaws.com"]
    }
  }
}

# Role
resource "aws_iam_role" "ec2" {
  name               = "${local.prefijo}-ec2-role"
  assume_role_policy = data.aws_iam_policy_document.ec2_assume_role.json

  tags = merge(local.tags_comunes, { Name = "${local.prefijo}-ec2-role" })
}

# Adjuntar politica de ECR read-only
resource "aws_iam_role_policy_attachment" "ecr_readonly" {
  role       = aws_iam_role.ec2.name
  policy_arn = "arn:aws:iam::aws:policy/AmazonEC2ContainerRegistryReadOnly"
}

# Instance profile
resource "aws_iam_instance_profile" "ec2" {
  name = "${local.prefijo}-ec2-profile"
  role = aws_iam_role.ec2.name
  tags = local.tags_comunes
}
```

**Criterio de éxito:** El plan incluye el security group y el IAM role sin errores.

---

## Ejercicio 5: Instancia EC2 y Elastic IP

**Objetivo:** Definir la instancia y su IP fija.

Crear `compute.tf`:
```hcl
# AMI mas reciente de Amazon Linux 2023
data "aws_ami" "amazon_linux_2023" {
  most_recent = true
  owners      = ["amazon"]

  filter {
    name   = "name"
    values = ["al2023-ami-*"]
  }

  filter {
    name   = "architecture"
    values = ["x86_64"]
  }
}

# Instancia EC2
resource "aws_instance" "app" {
  ami                    = data.aws_ami.amazon_linux_2023.id
  instance_type          = var.instance_type
  subnet_id              = aws_subnet.public.id
  vpc_security_group_ids = [aws_security_group.app.id]
  iam_instance_profile   = aws_iam_instance_profile.ec2.name
  key_name               = var.key_pair_name

  user_data = <<-EOF
    #!/bin/bash
    set -euo pipefail
    dnf update -y
    dnf install -y docker
    systemctl start docker
    systemctl enable docker
    usermod -aG docker ec2-user
    echo "Setup completado: $(date -u)" > /var/log/user-data-complete.log
  EOF

  tags = merge(local.tags_comunes, { Name = "${local.prefijo}-app" })

  lifecycle {
    create_before_destroy = false
  }
}

# Elastic IP
resource "aws_eip" "app" {
  instance = aws_instance.app.id
  domain   = "vpc"

  depends_on = [aws_internet_gateway.main]

  tags = merge(local.tags_comunes, { Name = "${local.prefijo}-eip" })
}
```

Crear `outputs.tf`:
```hcl
output "elastic_ip" {
  description = "IP publica fija de la instancia"
  value       = aws_eip.app.public_ip
}

output "instance_id" {
  description = "ID de la instancia EC2"
  value       = aws_instance.app.id
}

output "vpc_id" {
  description = "ID de la VPC"
  value       = aws_vpc.main.id
}

output "ssh_comando" {
  description = "Comando para conectarse por SSH"
  value       = "ssh -i ~/.ssh/jrdev-key.pem ec2-user@${aws_eip.app.public_ip}"
}
```

**Criterio de éxito:** El plan completo muestra todos los recursos sin errores de referencia.

---

## Ejercicio 6: Aplicar el stack completo

**Objetivo:** Crear toda la infraestructura con un solo `terraform apply`.

1. Correr el plan final:
   ```bash
   terraform plan
   ```
   Leer el output completo. ¿Cuántos recursos va a crear? Guardar el output en `respuestas.md`.

2. Aplicar:
   ```bash
   terraform apply
   ```
   Escribir `yes` cuando pida confirmación.

3. Observar los outputs al finalizar. Guardar el valor de `elastic_ip` y el `ssh_comando`.

4. Esperar 2-3 minutos para que el user data termine, luego conectarse:
   ```bash
   ssh -i ~/.ssh/jrdev-key.pem ec2-user@<elastic_ip>
   ```

5. Dentro de la instancia, verificar Docker:
   ```bash
   docker --version
   docker ps
   ```

6. Verificar el state en S3:
   ```bash
   aws s3 ls s3://jrdev-terraform-state-<tus-iniciales>/jrdev-app/
   ```
   ¿Aparece el archivo `terraform.tfstate`?

**Criterio de éxito:** Toda la infraestructura está creada, la instancia tiene Docker instalado, y el state está en S3.

---

## Ejercicio 7: Modificar y observar el comportamiento de Terraform

**Objetivo:** Entender cómo Terraform gestiona modificaciones a infraestructura existente.

1. Agregar un tag a la instancia EC2 en `compute.tf`:
   ```hcl
   tags = merge(local.tags_comunes, {
     Name    = "${local.prefijo}-app"
     Version = "v1"
   })
   ```

2. Correr el plan:
   ```bash
   terraform plan
   ```
   ¿Qué tipo de cambio es? ¿`+`, `-`, `~`, o `-/+`?

3. Aplicar el cambio:
   ```bash
   terraform apply
   ```

4. Intentar cambiar el `key_name` de la instancia (simular el cambio):
   ```hcl
   key_name = "otro-key-que-no-existe"
   ```
   Correr el plan. ¿Qué tipo de cambio muestra? ¿Qué significa `-/+`?

5. Revertir el cambio del key_name (sin aplicarlo).

**Criterio de éxito:** Entendés la diferencia entre cambios in-place y cambios que requieren recreación del recurso.

---

## Ejercicio 8: Destruir y recrear

**Objetivo:** Verificar que la infraestructura es completamente reproducible.

1. Destruir todo:
   ```bash
   terraform destroy
   ```
   Escribir `yes` para confirmar.

2. Verificar que los recursos no existen más:
   ```bash
   aws ec2 describe-instances \
     --filters "Name=tag:Proyecto,Values=jrdev" \
     --query 'Reservations[*].Instances[*].[InstanceId,State.Name]' \
     --output table
   ```

3. Volver a crear todo desde cero:
   ```bash
   terraform apply
   ```

4. ¿Cuánto tardó? ¿La Elastic IP es la misma que antes? (no tiene que serlo)

5. En `respuestas.md`: ¿qué ventaja tiene poder recrear la infraestructura en minutos? ¿En qué situaciones usarías esto?

**Criterio de éxito:** La infraestructura fue destruida y recreada correctamente a partir del mismo código.

---

## Entrega

Crear `respuestas.md` con:
- Output completo del `terraform plan` antes del apply final
- Output de los outputs de Terraform (`elastic_ip`, `instance_id`, etc.)
- Reflexión: ¿qué diferencia hay entre la infraestructura creada manualmente en la sesión 06 y la creada con Terraform?
- Reflexión: ¿qué agregarías al stack para que esté "production-ready"?

Los archivos a incluir en el PR:
- `provider.tf`
- `variables.tf`
- `locals.tf`
- `outputs.tf`
- `networking.tf`
- `security.tf`
- `iam.tf`
- `compute.tf`
- `.gitignore`
- `terraform.tfvars.example`
- `respuestas.md`

**No incluir**: `terraform.tfstate`, `.terraform/`, `terraform.tfvars`.

Abrir PR con la rama `feat/JRDEV-018-sesion-09-terraform-aws`.
