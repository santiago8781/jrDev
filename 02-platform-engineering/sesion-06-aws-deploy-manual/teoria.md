# Sesión 06 — AWS: Deploy Manual

## Por qué empezar con deploy manual

Antes de automatizar el deploy, hay que entender exactamente qué pasos requiere hacerlo a mano. La automatización que construirás en la sesión 07 no es más que una secuencia de los mismos comandos que ejecutás aquí manualmente. Si no entendés el proceso manual, no vas a poder diagnosticar cuando la automatización falle.

Esta sesión es el "momento de ensuciarse las manos": SSH al servidor, instalar Docker, correr el contenedor, y verificar que todo funciona.

---

## Lanzar una instancia EC2

### Desde la consola web

El flujo básico es:
1. EC2 > Launch Instance
2. Elegir AMI (Amazon Linux 2023 o Ubuntu 22.04)
3. Elegir tipo de instancia (`t3.micro` para el programa — free tier eligible)
4. Crear o seleccionar key pair
5. Configurar security group
6. (Opcional) User data — script de setup inicial
7. Launch

### Desde la CLI

```bash
# Obtener el AMI ID de Amazon Linux 2023 más reciente
AMI_ID=$(aws ec2 describe-images \
  --owners amazon \
  --filters "Name=name,Values=al2023-ami-*" "Name=architecture,Values=x86_64" \
  --query 'Images | sort_by(@, &CreationDate) | [-1].ImageId' \
  --output text)

echo "AMI: $AMI_ID"

# Lanzar la instancia
aws ec2 run-instances \
  --image-id $AMI_ID \
  --instance-type t3.micro \
  --key-name mi-key-pair \
  --security-group-ids sg-xxxxxxxxx \
  --subnet-id subnet-xxxxxxxxx \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=jrdev-app}]'
```

---

## Security groups: el firewall de EC2

Un security group define qué tráfico puede entrar y salir de una instancia. La regla de oro es el **principio de mínimo privilegio**: abrir solo lo necesario.

Para el servidor de la app necesitamos:

| Puerto | Protocolo | Origen | Para qué |
|--------|-----------|--------|----------|
| 22 | TCP | Tu IP específica | SSH para administración |
| 80 | TCP | 0.0.0.0/0 | Tráfico HTTP público |
| 443 | TCP | 0.0.0.0/0 | Tráfico HTTPS público (futuro) |

**Puerto 22 abierto a `0.0.0.0/0` (cualquier IP) es un error de seguridad**. Los bots escanean constantemente internet buscando servidores con SSH expuesto. Restringirlo a tu IP o a una red específica.

```bash
# Crear security group
SG_ID=$(aws ec2 create-security-group \
  --group-name jrdev-app-sg \
  --description "Security group para la app jrDev" \
  --query 'GroupId' \
  --output text)

# Obtener tu IP pública actual
MI_IP=$(curl -s https://checkip.amazonaws.com)

# Permitir SSH solo desde tu IP
aws ec2 authorize-security-group-ingress \
  --group-id $SG_ID \
  --protocol tcp \
  --port 22 \
  --cidr "$MI_IP/32"

# Permitir HTTP desde cualquier IP
aws ec2 authorize-security-group-ingress \
  --group-id $SG_ID \
  --protocol tcp \
  --port 80 \
  --cidr 0.0.0.0/0
```

---

## Conectarse por SSH

```bash
# El .pem debe tener permisos correctos — de lo contrario SSH rechaza la conexión
chmod 400 mi-key.pem

# Conectarse
ssh -i mi-key.pem ec2-user@<ip-publica>    # Amazon Linux
ssh -i mi-key.pem ubuntu@<ip-publica>       # Ubuntu
```

Si la instancia tiene Elastic IP, usar esa. Si no, la IP pública cambia cada vez que se detiene y reinicia la instancia.

---

## Instalar Docker en EC2

### Amazon Linux 2023

```bash
# Actualizar el sistema
sudo dnf update -y

# Instalar Docker
sudo dnf install -y docker

# Iniciar el servicio de Docker
sudo systemctl start docker
sudo systemctl enable docker    # que inicie automáticamente al arrancar

# Agregar el usuario al grupo docker (para no necesitar sudo en cada comando)
sudo usermod -aG docker ec2-user

# Cerrar sesión SSH y reconectarse para que el cambio de grupo tome efecto
exit
```

### Ubuntu 22.04

```bash
sudo apt-get update
sudo apt-get install -y docker.io
sudo systemctl start docker
sudo systemctl enable docker
sudo usermod -aG docker ubuntu
exit
```

---

## Pull y run de imagen desde ECR

Para que EC2 pueda hacer pull desde ECR, la instancia necesita permisos IAM. La forma correcta es con un **IAM Role** asignado a la instancia, no con credenciales hardcodeadas.

### Crear el IAM Role para EC2

```bash
# Crear el trust policy: permite que EC2 asuma este role
cat > ec2-trust-policy.json << 'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "ec2.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
EOF

# Crear el role
aws iam create-role \
  --role-name jrdev-ec2-role \
  --assume-role-policy-document file://ec2-trust-policy.json

# Adjuntar la política de acceso a ECR
aws iam attach-role-policy \
  --role-name jrdev-ec2-role \
  --policy-arn arn:aws:iam::aws:policy/AmazonEC2ContainerRegistryReadOnly

# Crear un instance profile y agregar el role
aws iam create-instance-profile --instance-profile-name jrdev-ec2-profile
aws iam add-role-to-instance-profile \
  --instance-profile-name jrdev-ec2-profile \
  --role-name jrdev-ec2-role
```

### En la instancia EC2: pull y run

```bash
# Autenticarse con ECR (la instancia usa el role automáticamente)
AWS_REGION=us-east-1
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
ECR_REGISTRY="$ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com"

aws ecr get-login-password --region $AWS_REGION | \
  docker login --username AWS --password-stdin $ECR_REGISTRY

# Pull de la imagen
docker pull $ECR_REGISTRY/jrdev-app:latest

# Correr el contenedor
docker run -d \
  --name jrdev-app \
  --restart unless-stopped \
  -p 80:8080 \
  $ECR_REGISTRY/jrdev-app:latest
```

---

## User data: automatizar el setup inicial

El user data se ejecuta una sola vez al arrancar la instancia por primera vez. Es útil para automatizar la instalación de Docker y la configuración inicial.

```bash
#!/bin/bash
set -euo pipefail

# Actualizar el sistema
dnf update -y

# Instalar Docker
dnf install -y docker
systemctl start docker
systemctl enable docker

# Agregar ec2-user al grupo docker
usermod -aG docker ec2-user

# Registrar que el setup completó
echo "Setup completado: $(date)" > /var/log/user-data-complete.log
```

---

## Elastic IP

Por defecto, la IP pública de una instancia cambia cada vez que se detiene y reinicia. Esto es un problema para DNS, para los secretos de deploy, y para cualquier configuración que referencia la IP.

Una Elastic IP es una IP estática que se puede asociar y desasociar de instancias:

```bash
# Allocar una Elastic IP
EIP=$(aws ec2 allocate-address --domain vpc --query 'AllocationId' --output text)

# Asociarla a una instancia
aws ec2 associate-address \
  --instance-id i-xxxxxxxxx \
  --allocation-id $EIP
```

Las Elastic IPs no tienen costo mientras están asociadas a una instancia corriendo. Si la reservás y no la asociás, o si la asociás a una instancia detenida, hay un costo pequeño por hora.

---

## Por qué le importa esto a un SWE

Entender cómo deployar manualmente da el piso para debuggear cuando la automatización falla. Si el pipeline de CD falla con "connection refused", necesitás saber cómo conectarte al servidor y verificar si Docker está corriendo, si la imagen se descargó correctamente, y si el contenedor está en el estado esperado. Eso no se puede hacer sin conocer el proceso manual.
