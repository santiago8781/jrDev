# Recursos — Sesión 04: AWS Fundamentos

---

## Esencial

**AWS Free Tier — qué está incluido**
Detalla qué servicios son gratuitos y por cuánto tiempo (750 horas de EC2 t2.micro/t3.micro por mes durante 12 meses, 5 GB de S3, etc.). Leer esto antes de crear cualquier recurso para no generar costos sorpresa. Buscar: "AWS Free Tier documentation".

**IAM User Guide — AWS docs**
Documentación completa de IAM: usuarios, grupos, roles, políticas, buenas prácticas de seguridad. El capítulo de "Security best practices" es obligatorio. Buscar: "IAM User Guide AWS documentation".

**EC2 Getting Started — AWS docs**
Tutorial oficial para lanzar la primera instancia EC2: elegir AMI, tipo de instancia, security group, y conectarse por SSH. Buscar: "EC2 Getting Started AWS documentation".

**AWS CLI Command Reference — S3 y EC2**
Referencia de todos los comandos disponibles para `aws s3`, `aws s3api`, y `aws ec2`. El formato de query con `--query` (JMESPath) lleva práctica. Buscar: "AWS CLI command reference documentation".

**VPC User Guide — subredes y routing**
Explica VPCs, subredes públicas vs privadas, Internet Gateways, y Route Tables. La base para entender cómo funcionan las redes en AWS. Buscar: "Amazon VPC User Guide subnets routing".

---

## Para profundizar

**AWS IAM policy simulator**
Herramienta online de AWS que permite probar políticas IAM antes de aplicarlas. Podés simular qué acciones permite o deniega una política para un usuario o rol específico. Buscar: "AWS IAM policy simulator".

**AWS Well-Architected Framework — Security Pillar**
Los principios de seguridad que AWS recomienda para arquitecturas bien diseñadas. Incluye IAM, encriptación, y control de acceso. Buscar: "AWS Well-Architected Framework Security Pillar".

**S3 security best practices — AWS docs**
Cómo configurar correctamente los permisos de S3 para evitar buckets públicos accidentales, logs de acceso, y encriptación. Buscar: "Amazon S3 security best practices AWS documentation".

**ARN (Amazon Resource Name) — formato y usos**
Explicación del formato de los ARNs y cómo se usan en políticas IAM para referenciar recursos específicos. Buscar: "Amazon Resource Names ARN AWS documentation".

**AWS Regions and Availability Zones — guía de latencia**
Cómo elegir la región correcta para una aplicación considerando latencia, cumplimiento regulatorio, y disponibilidad de servicios. Buscar: "AWS Regions Availability Zones choosing documentation".
