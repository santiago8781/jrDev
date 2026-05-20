# Sesión 09 — Terraform: AWS Stack Completo

## Remote state: el state en equipo

En la sesión anterior, el state vivía localmente en `terraform.tfstate`. Eso funciona para práctica individual, pero tiene dos problemas críticos en un equipo:

1. **El state no se comparte**: si otra persona corre `terraform apply`, no sabe el estado actual y puede crear conflictos o recursos duplicados.
2. **Sin locking**: dos personas corriendo `terraform apply` simultáneamente pueden corromper el state.

La solución es el **remote state**: guardar el state en un backend compartido con locking automático.

En AWS, el patrón estándar es:
- **S3**: guardar el archivo de state
- **DynamoDB**: locking — solo un `apply` puede correr a la vez

```hcl
terraform {
  backend "s3" {
    bucket         = "jrdev-terraform-state"
    key            = "app/terraform.tfstate"
    region         = "us-east-1"
    dynamodb_table = "jrdev-terraform-locks"
    encrypt        = true
  }
}
```

El bucket S3 y la tabla DynamoDB deben existir antes de correr `terraform init`. El "bootstrapping problem": necesitás infraestructura para guardar el estado de tu infraestructura. Generalmente se crean manualmente una sola vez o con un módulo de bootstrap separado.

---

## Módulos: reutilizar configuración

Un módulo en Terraform es un directorio con archivos `.tf` que define un conjunto de recursos reutilizables. Equivale a una función: recibe inputs (variables), crea recursos, y devuelve outputs.

```
infraestructura/
├── main.tf               # llama a los módulos
├── variables.tf
├── outputs.tf
└── modules/
    ├── networking/        # módulo para VPC, subnets, etc.
    │   ├── main.tf
    │   ├── variables.tf
    │   └── outputs.tf
    └── ec2/               # módulo para la instancia
        ├── main.tf
        ├── variables.tf
        └── outputs.tf
```

Llamar a un módulo:
```hcl
module "networking" {
  source = "./modules/networking"

  vpc_cidr    = "10.0.0.0/16"
  ambiente    = var.ambiente
  region      = var.region
}

module "app" {
  source = "./modules/ec2"

  subnet_id        = module.networking.public_subnet_id
  security_group_id = module.networking.app_sg_id
  ami_id           = var.ami_id
  instance_type    = "t3.micro"
}
```

Para acceder a outputs de un módulo: `module.networking.public_subnet_id`.

---

## Data sources: referenciar recursos existentes

Un `data source` permite que Terraform lea información de recursos que ya existen en AWS (que no gestiona Terraform) para usarlos en la configuración.

```hcl
# Obtener el AMI más reciente de Amazon Linux 2023
data "aws_ami" "amazon_linux" {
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

# Usar el AMI en una instancia
resource "aws_instance" "app" {
  ami           = data.aws_ami.amazon_linux.id
  instance_type = "t3.micro"
}
```

```hcl
# Obtener la VPC por defecto de la cuenta
data "aws_vpc" "default" {
  default = true
}

# Obtener subredes de esa VPC
data "aws_subnets" "default" {
  filter {
    name   = "vpc-id"
    values = [data.aws_vpc.default.id]
  }
}
```

---

## El stack completo: VPC, subnets, EC2, IAM, S3

### VPC y networking

```hcl
# VPC
resource "aws_vpc" "main" {
  cidr_block           = var.vpc_cidr
  enable_dns_support   = true
  enable_dns_hostnames = true

  tags = merge(local.tags_comunes, { Name = "${local.prefijo}-vpc" })
}

# Subnet pública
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
  tags   = merge(local.tags_comunes, { Name = "${local.prefijo}-igw" })
}

# Route table para la subnet pública
resource "aws_route_table" "public" {
  vpc_id = aws_vpc.main.id

  route {
    cidr_block = "0.0.0.0/0"
    gateway_id = aws_internet_gateway.main.id
  }

  tags = merge(local.tags_comunes, { Name = "${local.prefijo}-rt-publica" })
}

resource "aws_route_table_association" "public" {
  subnet_id      = aws_subnet.public.id
  route_table_id = aws_route_table.public.id
}
```

### Security group

```hcl
resource "aws_security_group" "app" {
  name        = "${local.prefijo}-app-sg"
  description = "Security group para la app"
  vpc_id      = aws_vpc.main.id

  ingress {
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  ingress {
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = [var.ssh_allowed_cidr]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"       # todos los protocolos
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = merge(local.tags_comunes, { Name = "${local.prefijo}-app-sg" })
}
```

### IAM Role para EC2

```hcl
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

resource "aws_iam_role" "ec2" {
  name               = "${local.prefijo}-ec2-role"
  assume_role_policy = data.aws_iam_policy_document.ec2_assume_role.json
  tags               = local.tags_comunes
}

resource "aws_iam_role_policy_attachment" "ecr_readonly" {
  role       = aws_iam_role.ec2.name
  policy_arn = "arn:aws:iam::aws:policy/AmazonEC2ContainerRegistryReadOnly"
}

resource "aws_iam_instance_profile" "ec2" {
  name = "${local.prefijo}-ec2-profile"
  role = aws_iam_role.ec2.name
}
```

### Instancia EC2

```hcl
resource "aws_instance" "app" {
  ami                    = data.aws_ami.amazon_linux.id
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
}

resource "aws_eip" "app" {
  instance = aws_instance.app.id
  domain   = "vpc"
  tags     = merge(local.tags_comunes, { Name = "${local.prefijo}-eip" })
}
```

---

## depends_on implícito vs explícito

Cuando un recurso referencia a otro, Terraform infiere automáticamente la dependencia:

```hcl
# Implícito: Terraform sabe que el route_table_association
# depende del route_table porque referencia su ID
resource "aws_route_table_association" "public" {
  subnet_id      = aws_subnet.public.id
  route_table_id = aws_route_table.public.id   # referencia implica dependencia
}
```

A veces la dependencia no está en el código pero existe operacionalmente. En ese caso, se usa `depends_on` explícito:

```hcl
resource "aws_instance" "app" {
  # ...
  depends_on = [aws_internet_gateway.main]   # explícito: la instancia necesita el IGW
}
```

---

## Por qué le importa esto a un SWE

Al finalizar esta sesión, Matías puede reproducir toda la infraestructura del programa con un solo `terraform apply` — desde la VPC hasta la instancia EC2 con Elastic IP. Eso significa que si alguien destruye todo por error, o si necesita crear un segundo ambiente para staging, el costo es correr un comando y esperar 3 minutos. Esa capacidad de reproducción es el superpoder de IaC.
