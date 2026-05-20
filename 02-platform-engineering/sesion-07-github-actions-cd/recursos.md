# Recursos — Sesión 07: GitHub Actions CD Pipeline

---

## Esencial

**Deployment environments — GitHub docs**
Explica qué son los environments en GitHub Actions, cómo configurar required reviewers, y cómo ver el historial de deploys por ambiente. Buscar: "deployment environments GitHub Actions documentation".

**appleboy/ssh-action — README**
La action más usada para ejecutar comandos SSH desde GitHub Actions. Explica todas las opciones: host, username, key, script, timeout. Buscar: "appleboy ssh-action GitHub".

**Using secrets in GitHub Actions — GitHub docs**
Cómo usar secretos en workflows, acceder a ellos con seguridad, y las limitaciones (no se pueden imprimir en logs). Buscar: "encrypted secrets GitHub Actions documentation".

**Deployment strategies — artículos de Martin Fowler**
Explicación clara de las estrategias de deploy: in-place, rolling, blue-green, canary. Cuándo usar cada una. Buscar: "deployment strategies Martin Fowler bliki".

**Docker: run command reference**
Referencia de `docker run` con todas las opciones: `--restart`, `-p`, `--name`, `-d`, variables de entorno. Buscar: "docker run command reference Docker documentation".

---

## Para profundizar

**Blue-green deployment on AWS**
Cómo implementar blue-green deployment con EC2, con Application Load Balancer o con Route 53. El siguiente paso después del deploy in-place que hacemos en el programa. Buscar: "blue-green deployment AWS EC2 documentation".

**GitHub Actions: reusable workflows para deploy**
Cómo extraer el job de deploy en un workflow reutilizable que múltiples repositorios pueden usar. El patrón para organizaciones con muchos servicios. Buscar: "reusable workflows GitHub Actions documentation".

**Notify on deploy — Slack integration**
Cómo enviar una notificación a Slack cuando un deploy termina (exitoso o fallido) desde GitHub Actions. Buscar: "GitHub Actions Slack notification deploy".

**Container restart policies — Docker docs**
Los distintos valores de `--restart`: `no`, `always`, `on-failure`, `unless-stopped`. Cuál usar en producción y por qué. Buscar: "start containers automatically restart policy Docker documentation".

**Rollback strategies — GitOps**
Cómo los equipos que practican GitOps manejan el rollback: usando `git revert` para volver a un estado anterior del repositorio, que automáticamente dispara el pipeline con la versión anterior. Buscar: "GitOps rollback strategy deployment".
