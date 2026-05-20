# Recursos — Sesión 09: Terraform AWS Stack Completo

---

## Esencial

**Terraform backend S3 — documentación**
Configuración completa del backend S3: atributos del bloque `backend "s3"`, configuración de locking con DynamoDB, encriptación, y cómo migrar de local a remoto. Buscar: "Terraform S3 backend configuration documentation HashiCorp".

**Terraform modules — documentación**
Cómo crear y usar módulos: estructura de directorios, variables de entrada y salida, fuentes (local, registry, Git). El patrón estándar para reutilizar configuración. Buscar: "Terraform modules documentation HashiCorp".

**aws_vpc resource — Terraform registry**
Referencia completa del recurso `aws_vpc` con todos los atributos configurables y los que exporta. Lo mismo aplica para `aws_subnet`, `aws_internet_gateway`, `aws_route_table`. Buscar: "aws_vpc Terraform registry resource AWS provider".

**aws_instance resource — Terraform registry**
Referencia del recurso `aws_instance`: ami, instance_type, subnet_id, vpc_security_group_ids, user_data, iam_instance_profile, y los atributos computados. Buscar: "aws_instance Terraform registry resource AWS provider".

**data sources — Terraform AWS provider**
Cómo usar `data "aws_ami"`, `data "aws_vpc"`, `data "aws_subnets"`, y `data "aws_iam_policy_document"`. Los data sources más usados en proyectos AWS. Buscar: "data sources AWS provider Terraform registry".

---

## Para profundizar

**Terraform modules en el registry público**
El registry oficial de módulos de Terraform tiene módulos de comunidad para VPC en AWS, ECS, RDS, etc. En vez de escribir todo desde cero, se puede usar un módulo validado. Buscar: "Terraform module registry AWS VPC hashicorp".

**Remote state y workspaces — múltiples ambientes**
Cómo organizar el remote state para múltiples ambientes (dev, staging, prod): un key diferente en S3 por ambiente, o workspaces de Terraform. Las ventajas y desventajas de cada enfoque. Buscar: "Terraform workspaces vs separate state files multiple environments".

**lifecycle meta-argument — create_before_destroy**
El argumento `lifecycle` controla cómo Terraform maneja la recreación de recursos: `create_before_destroy` crea el nuevo antes de destruir el viejo (evita downtime), `prevent_destroy` evita destrucciones accidentales. Buscar: "Terraform lifecycle meta-argument documentation HashiCorp".

**Terraform Cloud — remote runs y state management**
La plataforma SaaS de HashiCorp para ejecutar Terraform en remoto: runs, colaboración, gestión de state. Una alternativa más completa al backend S3 manual. Buscar: "Terraform Cloud documentation HashiCorp".

**Terragrunt — DRY para Terraform**
Una herramienta que añade funcionalidad a Terraform para reducir la repetición en múltiples módulos y ambientes. Muy usado en organizaciones grandes con muchos stacks. Buscar: "Terragrunt documentation gruntwork-io".
