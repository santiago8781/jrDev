# Recursos — Sesión 06: AWS Deploy Manual

---

## Esencial

**EC2 User Guide — Launch an instance**
Guía oficial paso a paso para lanzar una instancia desde la consola y desde la CLI. Incluye cómo seleccionar AMIs, tipos de instancia, y configurar el almacenamiento. Buscar: "EC2 User Guide launch instance AWS documentation".

**Connect to your Linux instance using SSH — AWS docs**
Instrucciones para conectarse por SSH a instancias Amazon Linux y Ubuntu: permisos del key pair, comandos de conexión, y troubleshooting de problemas comunes. Buscar: "connect Linux instance SSH EC2 AWS documentation".

**IAM roles for EC2 — AWS docs**
Explica cómo crear roles IAM para instancias EC2, qué es un instance profile, y cómo la instancia usa el metadata service para obtener credenciales temporales del role. Buscar: "IAM roles Amazon EC2 AWS documentation".

**Security groups for your VPC — AWS docs**
Referencia completa de cómo funcionan los security groups: reglas de entrada/salida, stateful behavior, y límites. Buscar: "security groups VPC AWS documentation".

**Amazon Linux 2023 — Getting started**
Qué es distinto en Amazon Linux 2023 vs AL2 (usa `dnf` en vez de `yum`, systemd, etc.) y cómo trabajar con él. Buscar: "Amazon Linux 2023 getting started documentation".

---

## Para profundizar

**EC2 Instance Connect — alternativa a key pairs**
Una forma de conectarse a instancias EC2 por SSH sin necesidad de mantener key pairs: AWS genera credenciales temporales usando IAM. Más seguro para equipos. Buscar: "EC2 Instance Connect AWS documentation".

**AWS Systems Manager Session Manager**
La forma más segura de acceder a instancias EC2: sin puertos SSH abiertos, sin key pairs. Todo el acceso va por AWS y queda auditado en CloudTrail. El estándar en empresas con postura de seguridad madura. Buscar: "AWS Systems Manager Session Manager documentation".

**EC2 user data and instance metadata**
Cómo funciona el user data en detalle: cuándo se ejecuta, cómo ver los logs, y cómo usar el metadata service (169.254.169.254) desde dentro de la instancia para obtener información sobre ella misma. Buscar: "EC2 user data instance metadata documentation".

**Elastic IP pricing — cuándo genera costo**
Las Elastic IPs son gratuitas cuando están asociadas a una instancia corriendo, pero generan costo cuando están sin asociar. Importante entenderlo para el cleanup de recursos. Buscar: "Amazon EC2 Elastic IP pricing".

**Hardening SSH en Linux — buenas prácticas**
Cómo configurar el servidor SSH para ser más seguro: deshabilitar root login, usar solo autenticación por clave, cambiar el puerto, etc. Buscar: "SSH hardening Linux best practices".
