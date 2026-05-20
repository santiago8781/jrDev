# Sesión 04 — AWS: Fundamentos

## Nota importante antes de comenzar

Esta sesión requiere una cuenta AWS activa con MFA habilitado. Si la cuenta de Matías no está lista todavía, los conceptos de teoría se pueden estudiar ahora, pero los ejercicios prácticos quedan pendientes hasta tener acceso. No avances a los ejercicios sin cuenta AWS — no tiene sentido hacerlos en simulación.

---

## Por qué AWS

AWS (Amazon Web Services) es la plataforma de cloud computing más usada en la industria. Un ingeniero de plataforma que no puede operar en AWS tiene una brecha significativa. No se trata de memorizar cada servicio — AWS tiene más de 200 — sino de entender los servicios fundamentales que usás en casi cualquier proyecto: cómputo, almacenamiento, identidad, y redes.

Esta sesión cubre los conceptos que necesitás para desplegar tu primera aplicación real en la nube.

---

## Regiones y zonas de disponibilidad

AWS divide su infraestructura geográficamente:

- **Región**: área geográfica con múltiples data centers. Ejemplos: `us-east-1` (Virginia), `sa-east-1` (São Paulo), `eu-west-1` (Irlanda).
- **Availability Zone (AZ)**: data center físico dentro de una región. Cada región tiene al menos 2-3 AZs.

Los recursos que creás se crean en una región específica. Una instancia EC2 en `us-east-1` no es visible desde la consola si estás parado en `eu-west-1`.

Para aplicaciones de producción, distribuir recursos en múltiples AZs garantiza alta disponibilidad. Para el programa, trabajaremos en una sola región: `us-east-1`.

---

## IAM — Identidad y Acceso

IAM (Identity and Access Management) controla quién puede hacer qué en tu cuenta de AWS. Es el servicio de seguridad más importante de entender bien.

### Componentes

**Usuarios**: una identidad para una persona o aplicación. Tienen credenciales (password para consola, access key para CLI).

**Grupos**: colección de usuarios. Las políticas se aplican al grupo y se heredan por todos los miembros.

**Roles**: identidades que no tienen credenciales propias. Se asumen temporalmente. Son la forma correcta de dar permisos a servicios de AWS (una instancia EC2 que necesita acceder a S3 usa un role, no credenciales hardcodeadas).

**Políticas**: documentos JSON que definen permisos — qué acciones se permiten o deniegan sobre qué recursos.

### Principio de mínimo privilegio

Nunca dar más permisos de los necesarios. Si una Lambda solo necesita leer de un bucket S3 específico, su política debe permitir únicamente `s3:GetObject` en ese bucket — no `s3:*` en todos los buckets.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["s3:GetObject"],
      "Resource": "arn:aws:s3:::mi-bucket/*"
    }
  ]
}
```

### La cuenta root nunca se usa para trabajo diario

La cuenta root tiene acceso total a todo, sin excepciones. Se usa solo para crear la cuenta y nunca más. El trabajo diario se hace con un usuario IAM con permisos específicos.

---

## EC2 — Cómputo

EC2 (Elastic Compute Cloud) son máquinas virtuales en la nube. Podés elegir la cantidad de CPU, RAM, y sistema operativo.

### Componentes clave

**AMI (Amazon Machine Image)**: template del sistema operativo. Equivalente a una imagen Docker pero para una VM completa. AWS provee AMIs oficiales de Amazon Linux, Ubuntu, y otros. También podés crear las tuyas.

**Tipos de instancia**: combinaciones de CPU y RAM. La nomenclatura es `familia.tamaño`:
- `t3.micro`: 2 vCPU, 1 GB RAM — la más barata, free tier
- `t3.small`: 2 vCPU, 2 GB RAM
- `m5.large`: 2 vCPU, 8 GB RAM — propósito general, producción
- `c5.large`: 2 vCPU, 4 GB RAM — optimizada para cómputo

**Key pair**: par de claves SSH para conectarte a la instancia. AWS guarda la clave pública, vos guardás la privada (`.pem`). Sin esto no podés conectarte.

**Security group**: firewall virtual que controla el tráfico de entrada y salida de la instancia. Por defecto, todo el tráfico entrante está bloqueado.

**Elastic IP**: IP pública fija. Por defecto, la IP pública de una instancia cambia si se detiene y se reinicia. Una Elastic IP no cambia.

**User data**: script que se ejecuta una sola vez al arrancar la instancia por primera vez. Útil para automatizar el setup inicial.

---

## S3 — Almacenamiento de objetos

S3 (Simple Storage Service) es almacenamiento de archivos en la nube. No es un filesystem — es un sistema de objetos. No hay directorios reales, solo keys (nombres de objetos) que pueden contener `/` para simular estructura.

### Conceptos

**Bucket**: contenedor de objetos. El nombre debe ser único globalmente en todo AWS. Ejemplo: `jrdev-matias-app-artifacts`.

**Objeto**: un archivo y sus metadatos. La key es el nombre completo del objeto incluyendo el "path". El objeto puede pesar desde bytes hasta 5TB.

**Storage classes**: distintas opciones de durabilidad, disponibilidad y precio:
- `STANDARD`: acceso frecuente — el default
- `STANDARD_IA`: acceso infrecuente — más barato para datos que no se acceden a diario
- `GLACIER`: archivado — muy barato, pero la recuperación tarda minutos/horas

**Políticas de bucket**: quién puede leer o escribir en el bucket. Por defecto, los buckets son privados.

**Versioning**: guardar múltiples versiones del mismo objeto. Útil para backups y para poder recuperar versiones anteriores.

---

## VPC — Redes

VPC (Virtual Private Cloud) es tu red privada dentro de AWS. Cuando creás una cuenta, AWS crea una VPC por defecto en cada región. Para producción, se crean VPCs custom.

### Conceptos esenciales

**VPC**: red privada con un rango de IPs (CIDR block), por ejemplo `10.0.0.0/16`.

**Subnet**: subdivisión de la VPC. Dos tipos:
- **Pública**: tiene ruta al Internet Gateway — las instancias pueden tener IP pública y recibir tráfico de internet.
- **Privada**: sin ruta directa a internet — para bases de datos, servicios internos.

**Internet Gateway (IGW)**: el gateway entre la VPC y el internet público. Sin esto, nada en la VPC puede comunicarse con el exterior.

**Route table**: tabla de enrutamiento — qué tráfico va a qué destino. Las subnets públicas tienen una ruta `0.0.0.0/0 -> IGW`.

---

## AWS CLI

La CLI de AWS permite interactuar con todos los servicios desde la terminal, igual que la consola web pero automatizable.

### Configuración

```bash
# Instalar (en macOS con Homebrew)
brew install awscli

# Configurar credenciales
aws configure
# Pide: Access Key ID, Secret Access Key, región default, output format
```

Las credenciales se guardan en `~/.aws/credentials` y la configuración en `~/.aws/config`.

### Comandos esenciales

```bash
# Verificar identidad actual
aws sts get-caller-identity

# EC2 — listar instancias
aws ec2 describe-instances \
  --query 'Reservations[*].Instances[*].[InstanceId,State.Name,PublicIpAddress]' \
  --output table

# S3 — listar buckets
aws s3 ls

# S3 — listar contenido de un bucket
aws s3 ls s3://mi-bucket/

# S3 — subir un archivo
aws s3 cp archivo.txt s3://mi-bucket/archivo.txt

# S3 — sincronizar directorio local con bucket
aws s3 sync ./dist s3://mi-bucket/

# IAM — listar usuarios
aws iam list-users

# Ver quién sos
aws sts get-caller-identity
```

### Profiles

Si manejás múltiples cuentas AWS, usás profiles:

```bash
# Configurar un profile específico
aws configure --profile jrdev

# Usar ese profile
aws s3 ls --profile jrdev

# O setear la variable de entorno
export AWS_PROFILE=jrdev
```

---

## Por qué le importa esto a un SWE

La infraestructura es código y los SWE modernos operan su propia infraestructura. Esperar a que un equipo de ops configure un servidor para poder hacer deploy es el modelo viejo. Entender IAM, EC2, y S3 es el piso mínimo para poder operar en cualquier empresa que use AWS — que es la mayoría.
