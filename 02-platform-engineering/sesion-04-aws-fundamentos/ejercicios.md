# Ejercicios — Sesión 04: AWS Fundamentos

Completar todos los ejercicios con la cuenta AWS del programa. Guardar outputs de comandos CLI y capturas de la consola (o texto equivalente) en `respuestas.md`.

**Prerequisito**: cuenta AWS activa con MFA habilitado y usuario IAM con permisos de administrador para el programa. Si la cuenta no está lista, coordinar con el mentor antes de continuar.

Ticket: `JRDEV-013`
Rama: `feat/JRDEV-013-sesion-04-aws-fundamentos`

---

## Ejercicio 1: Configurar AWS CLI y verificar acceso

**Objetivo:** Configurar la CLI y entender con qué identidad estás operando.

1. Instalar AWS CLI si no está instalado:
   ```bash
   # macOS
   brew install awscli

   # Verificar
   aws --version
   ```

2. Configurar las credenciales del programa. El mentor provee las credenciales del usuario IAM:
   ```bash
   aws configure --profile jrdev
   # AWS Access Key ID: (el que provee el mentor)
   # AWS Secret Access Key: (el que provee el mentor)
   # Default region name: us-east-1
   # Default output format: json
   ```

3. Verificar la identidad:
   ```bash
   aws sts get-caller-identity --profile jrdev
   ```
   ¿Qué `UserId`, `Account`, y `Arn` devuelve?

4. Setear el profile por defecto para no tener que escribirlo en cada comando:
   ```bash
   export AWS_PROFILE=jrdev
   # Agregar esta línea al ~/.zshrc o ~/.bashrc para que persista
   ```

5. Verificar de nuevo sin el flag `--profile`:
   ```bash
   aws sts get-caller-identity
   ```

**Criterio de éxito:** La CLI devuelve el ARN del usuario IAM del programa sin errores.

---

## Ejercicio 2: IAM — Explorar permisos y crear política

**Objetivo:** Entender qué permisos tiene el usuario actual y cómo leer una política IAM.

1. Ver los grupos a los que pertenece el usuario:
   ```bash
   aws iam list-groups-for-user --user-name $(aws sts get-caller-identity --query 'Arn' --output text | cut -d'/' -f2)
   ```

2. Listar las políticas adjuntas al usuario directamente:
   ```bash
   aws iam list-attached-user-policies \
     --user-name $(aws sts get-caller-identity --query 'Arn' --output text | cut -d'/' -f2)
   ```

3. Listar usuarios IAM de la cuenta:
   ```bash
   aws iam list-users --output table
   ```

4. En `respuestas.md`: explicar qué es un ARN (Amazon Resource Name). ¿Qué partes componen el ARN de tu usuario? Ejemplo: `arn:aws:iam::123456789012:user/matias`.

**Criterio de éxito:** Podés leer un ARN y entender cada segmento del mismo.

---

## Ejercicio 3: S3 — Crear bucket y subir archivos

**Objetivo:** Crear un bucket, subir archivos, y explorar opciones básicas.

1. Crear un bucket con un nombre único (incluir tu nombre o initials para evitar colisiones):
   ```bash
   aws s3 mb s3://jrdev-matias-$(date +%Y%m) --region us-east-1
   ```
   El nombre del bucket debe ser único globalmente. Si falla por nombre existente, agregarle un sufijo.

2. Verificar que el bucket se creó:
   ```bash
   aws s3 ls
   ```

3. Crear un archivo local y subirlo:
   ```bash
   echo "Hola desde jrDev - $(date)" > archivo-prueba.txt
   aws s3 cp archivo-prueba.txt s3://jrdev-matias-$(date +%Y%m)/archivo-prueba.txt
   ```

4. Listar el contenido del bucket:
   ```bash
   aws s3 ls s3://jrdev-matias-$(date +%Y%m)/
   ```

5. Descargar el archivo desde S3 con otro nombre:
   ```bash
   aws s3 cp s3://jrdev-matias-$(date +%Y%m)/archivo-prueba.txt archivo-descargado.txt
   cat archivo-descargado.txt
   ```

6. Subir un directorio entero:
   ```bash
   mkdir -p carpeta-prueba
   echo "archivo 1" > carpeta-prueba/uno.txt
   echo "archivo 2" > carpeta-prueba/dos.txt
   aws s3 sync carpeta-prueba/ s3://jrdev-matias-$(date +%Y%m)/carpeta-prueba/
   aws s3 ls s3://jrdev-matias-$(date +%Y%m)/carpeta-prueba/
   ```

7. Ver la URL del objeto (sin hacerlo público):
   ```bash
   aws s3 presign s3://jrdev-matias-$(date +%Y%m)/archivo-prueba.txt --expires-in 3600
   ```
   ¿Qué es una URL presignada? ¿Cuándo la usarías?

**Criterio de éxito:** Podés crear bucket, subir, listar, descargar, y generar URLs presignadas.

---

## Ejercicio 4: EC2 — Explorar instancias y tipos

**Objetivo:** Familiarizarse con EC2 desde la CLI antes de crear instancias.

1. Listar las instancias EC2 en la región (puede estar vacío si no hay ninguna):
   ```bash
   aws ec2 describe-instances \
     --query 'Reservations[*].Instances[*].[InstanceId,InstanceType,State.Name,PublicIpAddress]' \
     --output table
   ```

2. Listar las AMIs de Amazon Linux 2023 disponibles en la región:
   ```bash
   aws ec2 describe-images \
     --owners amazon \
     --filters "Name=name,Values=al2023-ami-*" "Name=architecture,Values=x86_64" \
     --query 'Images | sort_by(@, &CreationDate) | [-3:] | [*].[ImageId,Name,CreationDate]' \
     --output table
   ```
   ¿Cuál es el AMI ID más reciente de Amazon Linux 2023?

3. Listar los security groups existentes:
   ```bash
   aws ec2 describe-security-groups \
     --query 'SecurityGroups[*].[GroupId,GroupName,Description]' \
     --output table
   ```

4. Listar las key pairs disponibles:
   ```bash
   aws ec2 describe-key-pairs --output table
   ```

5. Ver los tipos de instancia disponibles en us-east-1 (solo familia t3):
   ```bash
   aws ec2 describe-instance-types \
     --filters "Name=instance-type,Values=t3.*" \
     --query 'InstanceTypes[*].[InstanceType,VCpuInfo.DefaultVCpus,MemoryInfo.SizeInMiB]' \
     --output table
   ```

**Criterio de éxito:** Podés listar y consultar recursos EC2 con la CLI y entender la información que devuelven.

---

## Ejercicio 5: VPC — Explorar la red

**Objetivo:** Entender la estructura de red de la cuenta.

1. Listar las VPCs:
   ```bash
   aws ec2 describe-vpcs \
     --query 'Vpcs[*].[VpcId,CidrBlock,IsDefault,Tags[?Key==`Name`].Value | [0]]' \
     --output table
   ```

2. Listar las subredes de la VPC por defecto:
   ```bash
   DEFAULT_VPC=$(aws ec2 describe-vpcs --filters "Name=isDefault,Values=true" --query 'Vpcs[0].VpcId' --output text)
   echo "VPC por defecto: $DEFAULT_VPC"

   aws ec2 describe-subnets \
     --filters "Name=vpc-id,Values=$DEFAULT_VPC" \
     --query 'Subnets[*].[SubnetId,CidrBlock,AvailabilityZone,MapPublicIpOnLaunch]' \
     --output table
   ```
   ¿Cuántas subredes hay en la VPC por defecto? ¿En cuántas AZs están distribuidas?

3. Ver el Internet Gateway de la VPC por defecto:
   ```bash
   aws ec2 describe-internet-gateways \
     --filters "Name=attachment.vpc-id,Values=$DEFAULT_VPC" \
     --output table
   ```
   ¿Existe un Internet Gateway? ¿Qué significa eso para las instancias en las subredes de esta VPC?

**Criterio de éxito:** Podés explicar la estructura de red de la cuenta: VPC, subredes, y su relación con el Internet Gateway.

---

## Ejercicio 6: Consola web — Exploración

**Objetivo:** Familiarizarse con la consola web de AWS además de la CLI.

1. Ir a [console.aws.amazon.com](https://console.aws.amazon.com) y loguearse.

2. Verificar que la región seleccionada sea `US East (N. Virginia) us-east-1` en el menú superior derecho.

3. Explorar el servicio IAM:
   - ¿Cuántos usuarios hay?
   - ¿Hay algún rol creado?
   - ¿Qué muestra el "Security recommendations" del dashboard de IAM?

4. Explorar S3:
   - ¿Aparece el bucket que creaste en el ejercicio 3?
   - Hacer clic en el bucket y verificar que el archivo está ahí.

5. Explorar EC2:
   - ¿Cuántas instancias hay en el dashboard?
   - ¿Qué security groups existen?

En `respuestas.md`: describir una situación donde preferirías usar la consola web sobre la CLI y viceversa.

**Criterio de éxito:** Podés navegar la consola web y relacionar lo que ves con los comandos CLI que usaste.

---

## Limpieza

Al finalizar los ejercicios, limpiar los recursos para no generar costos innecesarios:

```bash
# Vaciar y eliminar el bucket S3
aws s3 rm s3://jrdev-matias-$(date +%Y%m)/ --recursive
aws s3 rb s3://jrdev-matias-$(date +%Y%m)/
```

---

## Entrega

Crear `respuestas.md` con:
- Output de `aws sts get-caller-identity`
- Output de los comandos de S3 y EC2
- Respuestas a las preguntas de cada ejercicio
- Reflexión: ¿qué diferencia al usuario root de un usuario IAM? ¿Por qué nunca se usa root para el trabajo diario?

Abrir PR con la rama `feat/JRDEV-013-sesion-04-aws-fundamentos`.

Nota: no incluir en el PR ningún archivo que contenga credenciales, access keys, o secret keys de AWS.
