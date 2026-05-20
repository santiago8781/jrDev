# Recursos — Sesión 03: GitHub Actions Básico

---

## Esencial

**GitHub Actions documentation — quickstart**
El punto de entrada oficial: cómo crear el primer workflow, la estructura básica de un archivo YAML, y cómo ver los resultados. Buscar: "GitHub Actions quickstart documentation".

**Understanding GitHub Actions — GitHub docs**
Explica en profundidad los conceptos clave: workflows, events, jobs, steps, actions, runners. La lectura base antes de escribir cualquier pipeline. Buscar: "Understanding GitHub Actions GitHub documentation".

**Workflow syntax for GitHub Actions — GitHub docs**
Referencia completa de todas las opciones disponibles en un archivo de workflow: triggers, jobs, steps, contexts, expressions. Tenerla a mano mientras se escribe YAML. Buscar: "workflow syntax GitHub Actions documentation".

**Contexts — GitHub docs**
Referencia de todos los contextos disponibles (`github`, `env`, `secrets`, `jobs`, `runner`, etc.) y sus propiedades. Importante para entender qué información está disponible en cada punto del workflow. Buscar: "contexts GitHub Actions documentation".

**GitHub Marketplace — Actions**
El catálogo de actions disponibles: checkout, setup-python, setup-node, docker actions, cloud provider actions, etc. Buscar: "GitHub Marketplace Actions".

---

## Para profundizar

**Security hardening for GitHub Actions — GitHub docs**
Buenas prácticas de seguridad: cómo evitar inyección de scripts, por qué pinear versiones de actions, manejo seguro de secretos. Buscar: "security hardening GitHub Actions documentation".

**Reusing workflows — GitHub docs**
Cómo crear workflows reutilizables que otros workflows pueden llamar. El equivalente a funciones para pipelines. Buscar: "reusing workflows GitHub Actions documentation".

**Caching dependencies — GitHub docs**
Cómo usar `actions/cache` para cachear `node_modules`, `.venv`, capas de Docker, etc. Reduce dramáticamente los tiempos de CI. Buscar: "caching dependencies GitHub Actions documentation".

**GitHub Actions: good practices for CI/CD security — artículos**
Posts de seguridad sobre los riesgos de usar actions de terceros sin verificar, cómo auditar dependencias en pipelines, y el problema de supply chain en Actions. Buscar: "GitHub Actions security supply chain risks".

**act — correr GitHub Actions localmente**
Herramienta que permite ejecutar workflows de GitHub Actions en tu máquina local sin hacer push. Útil para iterar rápido sin generar runs en GitHub. Buscar: "nektos act GitHub Actions local runner GitHub".
