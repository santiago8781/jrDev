# Recursos — Sesión 08: Terraform Introducción

---

## Esencial

**Terraform Getting Started with AWS — HashiCorp Learn**
El tutorial oficial de HashiCorp para empezar con Terraform en AWS: instalación, primer recurso, variables, outputs, y destroy. Buscar: "Terraform get started AWS HashiCorp Learn tutorials".

**Terraform Language Documentation — HashiCorp**
La referencia completa del lenguaje HCL: resources, providers, variables, outputs, locals, data sources, meta-arguments. El manual de referencia. Buscar: "Terraform language documentation HashiCorp".

**AWS Provider Documentation — Terraform Registry**
Referencia de todos los recursos AWS disponibles en el provider de Terraform. Para cada recurso (como `aws_s3_bucket`), muestra todos los atributos configurables y los que devuelve. Buscar: "AWS provider Terraform registry documentation".

**Terraform state — conceptos**
Documentación oficial sobre qué es el state, dónde se guarda, y por qué es crítico. Incluye el comando `terraform state` para inspeccionar y manipular el state directamente. Buscar: "Terraform state documentation HashiCorp".

**Terraform fmt y validate — comandos**
Referencia de los comandos de formateo y validación. `terraform fmt` usa el estándar de HashiCorp; `terraform validate` verifica referencias y tipos. Buscar: "terraform fmt validate commands documentation".

---

## Para profundizar

**Terraform import — importar recursos existentes**
Cómo registrar en el state de Terraform recursos que ya existen en AWS pero que no fueron creados con Terraform. Útil para migrar infraestructura existente a IaC. Buscar: "terraform import command documentation".

**Terraform workspace — múltiples ambientes**
Los workspaces permiten mantener states separados (dev, staging, prod) usando el mismo código HCL. Una alternativa más simple a tener directorios separados por ambiente. Buscar: "terraform workspace documentation HashiCorp".

**tflint — linter para Terraform**
Un linter para código HCL que detecta errores comunes, convenciones que no se siguen, y configuraciones problemáticas. El equivalente de `flake8` para Python pero para Terraform. Buscar: "tflint Terraform linter GitHub".

**Checkov — seguridad en IaC**
Herramienta que escanea código Terraform en busca de misconfiguraciones de seguridad: buckets S3 públicos, security groups abiertos, instancias sin encriptación, etc. Se puede integrar en el pipeline de CI. Buscar: "Checkov IaC security scanner Terraform".

**IaC vs manual — artículos de filosofía**
Posts sobre por qué la infraestructura manual (ClickOps) no escala y cómo IaC resuelve el problema de reproducibilidad, auditabilidad, y colaboración. Buscar: "why infrastructure as code matters DevOps IaC philosophy".
