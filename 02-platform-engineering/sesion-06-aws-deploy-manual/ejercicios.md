# Ejercicios — Sesión 06: AWS Deploy Manual

Completar todos los ejercicios usando la cuenta AWS del programa. Guardar outputs de comandos, el proceso seguido, y reflexiones en `respuestas.md`.

**Prerequisito**: sesiones 04 y 05 completadas. Imagen de la app en ECR.

Ticket: `JRDEV-015`
Rama: `feat/JRDEV-015-sesion-06-aws-deploy-manual`

---

## Ejercicio 1: Crear el key pair para SSH

**Objetivo:** Crear y guardar de forma segura la clave SSH para conectarse a EC2.

1. Crear el key pair desde la CLI y guardar la clave privada:
   ```bash
   aws ec2 create-key-pair \
     --key-name jrdev-key \
     --query 'KeyMaterial' \
     --output text > ~/.ssh/jrdev-key.pem

   chmod 400 ~/.ssh/jrdev-key.pem
   ```

2. Verificar que el key pair existe:
   ```bash
   aws ec2 describe-key-pairs --key-names jrdev-key --output table
   ```

3. Verificar los permisos del archivo:
   ```bash
   ls -la ~/.ssh/jrdev-key.pem
   ```
   ¿Qué permisos tiene? ¿Por qué SSH requiere `400` y rechaza permisos más amplios?

**Criterio de éxito:** El key pair existe en AWS y la clave privada está guardada localmente con permisos `400`.

---

## Ejercicio 2: Crear el security group

**Objetivo:** Configurar el firewall de la instancia con mínimo privilegio.

1. Obtener la VPC por defecto:
   ```bash
   DEFAULT_VPC=$(aws ec2 describe-vpcs \
     --filters "Name=isDefault,Values=true" \
     --query 'Vpcs[0].VpcId' \
     --output text)
   echo "VPC: $DEFAULT_VPC"
   ```

2. Obtener tu IP pública actual:
   ```bash
   MI_IP=$(curl -s https://checkip.amazonaws.com)
   echo "Mi IP: $MI_IP"
   ```

3. Crear el security group:
   ```bash
   SG_ID=$(aws ec2 create-security-group \
     --group-name jrdev-app-sg \
     --description "Security group app jrDev - sesion 06" \
     --vpc-id $DEFAULT_VPC \
     --query 'GroupId' \
     --output text)
   echo "Security Group ID: $SG_ID"
   ```

4. Agregar las reglas de entrada:
   ```bash
   # SSH solo desde tu IP
   aws ec2 authorize-security-group-ingress \
     --group-id $SG_ID \
     --protocol tcp \
     --port 22 \
     --cidr "$MI_IP/32"

   # HTTP desde cualquier IP
   aws ec2 authorize-security-group-ingress \
     --group-id $SG_ID \
     --protocol tcp \
     --port 80 \
     --cidr 0.0.0.0/0
   ```

5. Verificar las reglas:
   ```bash
   aws ec2 describe-security-groups \
     --group-ids $SG_ID \
     --query 'SecurityGroups[0].IpPermissions' \
     --output table
   ```

6. En `respuestas.md`: ¿por qué es un error de seguridad abrir el puerto 22 a `0.0.0.0/0`?

**Criterio de éxito:** Security group creado con SSH restringido a tu IP y HTTP abierto al mundo.

---

## Ejercicio 3: Crear el IAM Role para la instancia

**Objetivo:** Darle a la instancia EC2 permisos para hacer pull de imágenes en ECR sin credenciales hardcodeadas.

1. Crear el trust policy:
   ```bash
   cat > /tmp/ec2-trust-policy.json << 'EOF'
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
   ```

2. Crear el role:
   ```bash
   aws iam create-role \
     --role-name jrdev-ec2-role \
     --assume-role-policy-document file:///tmp/ec2-trust-policy.json
   ```

3. Adjuntar la política de ECR read-only:
   ```bash
   aws iam attach-role-policy \
     --role-name jrdev-ec2-role \
     --policy-arn arn:aws:iam::aws:policy/AmazonEC2ContainerRegistryReadOnly
   ```

4. Crear el instance profile:
   ```bash
   aws iam create-instance-profile \
     --instance-profile-name jrdev-ec2-profile

   aws iam add-role-to-instance-profile \
     --instance-profile-name jrdev-ec2-profile \
     --role-name jrdev-ec2-role
   ```

5. En `respuestas.md`: ¿cuál es la diferencia entre asignar credenciales AWS directamente en la instancia vs. usar un IAM Role?

**Criterio de éxito:** Role e instance profile creados y conectados.

---

## Ejercicio 4: Lanzar la instancia EC2

**Objetivo:** Lanzar la instancia con el user data que instala Docker automáticamente.

1. Obtener el AMI ID más reciente de Amazon Linux 2023:
   ```bash
   AMI_ID=$(aws ec2 describe-images \
     --owners amazon \
     --filters "Name=name,Values=al2023-ami-*" "Name=architecture,Values=x86_64" \
     --query 'Images | sort_by(@, &CreationDate) | [-1].ImageId' \
     --output text)
   echo "AMI: $AMI_ID"
   ```

2. Crear el script de user data:
   ```bash
   cat > /tmp/user-data.sh << 'EOF'
   #!/bin/bash
   set -euo pipefail

   dnf update -y
   dnf install -y docker
   systemctl start docker
   systemctl enable docker
   usermod -aG docker ec2-user

   echo "Setup completado: $(date -u)" > /var/log/user-data-complete.log
   EOF
   ```

3. Lanzar la instancia:
   ```bash
   INSTANCE_ID=$(aws ec2 run-instances \
     --image-id $AMI_ID \
     --instance-type t3.micro \
     --key-name jrdev-key \
     --security-group-ids $SG_ID \
     --iam-instance-profile Name=jrdev-ec2-profile \
     --user-data file:///tmp/user-data.sh \
     --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=jrdev-app}]' \
     --query 'Instances[0].InstanceId' \
     --output text)

   echo "Instance ID: $INSTANCE_ID"
   ```

4. Esperar a que la instancia esté en estado `running`:
   ```bash
   aws ec2 wait instance-running --instance-ids $INSTANCE_ID
   echo "Instancia corriendo"

   # Obtener la IP pública
   IP_PUBLICA=$(aws ec2 describe-instances \
     --instance-ids $INSTANCE_ID \
     --query 'Reservations[0].Instances[0].PublicIpAddress' \
     --output text)
   echo "IP pública: $IP_PUBLICA"
   ```

5. Guardar el `$INSTANCE_ID` y la `$IP_PUBLICA` en `respuestas.md` — los vamos a necesitar.

**Criterio de éxito:** La instancia está en estado `running` con una IP pública.

---

## Ejercicio 5: Conectarse y verificar Docker

**Objetivo:** SSH a la instancia y verificar que Docker se instaló correctamente.

1. Esperar 60-90 segundos para que el user data termine de ejecutarse, luego conectarse:
   ```bash
   ssh -i ~/.ssh/jrdev-key.pem ec2-user@$IP_PUBLICA
   ```

2. Dentro de la instancia, verificar Docker:
   ```bash
   docker --version
   docker ps
   sudo systemctl status docker
   ```

3. Verificar que el user data completó:
   ```bash
   cat /var/log/user-data-complete.log
   # Si no existe aún, esperar más: sudo cat /var/log/cloud-init-output.log
   ```

4. Verificar que el usuario `ec2-user` puede correr Docker sin sudo:
   ```bash
   docker run hello-world
   ```
   Si da error de permisos, cerrar sesión y reconectarse.

**Criterio de éxito:** Docker responde, y `docker run hello-world` funciona sin sudo desde `ec2-user`.

---

## Ejercicio 6: Pull y run de la imagen desde ECR

**Objetivo:** Descargar la imagen buildeada en la sesión 05 y correrla en EC2.

Dentro de la instancia EC2 por SSH:

1. Autenticarse con ECR:
   ```bash
   AWS_REGION=us-east-1
   ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
   ECR_REGISTRY="$ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com"

   aws ecr get-login-password --region $AWS_REGION | \
     docker login --username AWS --password-stdin $ECR_REGISTRY

   echo "Login exitoso a: $ECR_REGISTRY"
   ```

2. Hacer pull de la imagen:
   ```bash
   docker pull $ECR_REGISTRY/jrdev-app:latest
   docker images
   ```

3. Correr el contenedor:
   ```bash
   docker run -d \
     --name jrdev-app \
     --restart unless-stopped \
     -p 80:8080 \
     $ECR_REGISTRY/jrdev-app:latest
   ```

4. Verificar que el contenedor está corriendo:
   ```bash
   docker ps
   docker logs jrdev-app
   ```

5. Hacer un curl desde adentro de la instancia:
   ```bash
   curl http://localhost/
   curl http://localhost/health
   ```

6. Salir de la instancia y probar desde tu máquina:
   ```bash
   exit
   curl http://$IP_PUBLICA/
   curl http://$IP_PUBLICA/health
   ```

**Criterio de éxito:** La app responde en HTTP desde internet, accediendo a la IP pública de la instancia.

---

## Ejercicio 7: Allocar y asociar Elastic IP

**Objetivo:** Darle una IP fija a la instancia para que no cambie en reinicios.

1. Allocar una Elastic IP:
   ```bash
   EIP_ID=$(aws ec2 allocate-address \
     --domain vpc \
     --query 'AllocationId' \
     --output text)
   echo "Elastic IP Allocation ID: $EIP_ID"

   # Ver la IP asignada
   aws ec2 describe-addresses \
     --allocation-ids $EIP_ID \
     --query 'Addresses[0].PublicIp' \
     --output text
   ```

2. Asociarla a la instancia:
   ```bash
   aws ec2 associate-address \
     --instance-id $INSTANCE_ID \
     --allocation-id $EIP_ID
   ```

3. Verificar la nueva IP:
   ```bash
   ELASTIC_IP=$(aws ec2 describe-addresses \
     --allocation-ids $EIP_ID \
     --query 'Addresses[0].PublicIp' \
     --output text)
   echo "Elastic IP: $ELASTIC_IP"

   curl http://$ELASTIC_IP/
   ```

4. Detener y reiniciar la instancia, verificar que la IP no cambió:
   ```bash
   aws ec2 stop-instances --instance-ids $INSTANCE_ID
   aws ec2 wait instance-stopped --instance-ids $INSTANCE_ID
   aws ec2 start-instances --instance-ids $INSTANCE_ID
   aws ec2 wait instance-running --instance-ids $INSTANCE_ID

   # ¿La IP sigue siendo la misma?
   aws ec2 describe-instances \
     --instance-ids $INSTANCE_ID \
     --query 'Reservations[0].Instances[0].PublicIpAddress' \
     --output text
   ```

**Criterio de éxito:** La Elastic IP persiste después de detener y reiniciar la instancia.

---

## Entrega

Crear `respuestas.md` con:
- IDs de los recursos creados (instance ID, SG ID, EIP)
- Evidencia de que la app responde en HTTP (`curl http://<ip>/` desde tu máquina)
- Respuesta: ¿por qué el IAM Role es mejor que las credenciales hardcodeadas para dar a EC2 acceso a ECR?
- Reflexión: ¿qué pasos de este proceso son candidatos obvios para automatizar en la sesión 07?

Abrir PR con la rama `feat/JRDEV-015-sesion-06-aws-deploy-manual`.

Nota: no incluir credenciales, access keys, ni el contenido del archivo `.pem` en el PR.
