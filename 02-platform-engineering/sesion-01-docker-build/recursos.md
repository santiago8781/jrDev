# Recursos — Sesión 01: Docker Build y Buenas Prácticas

---

## Esencial

**Documentación oficial de Dockerfile**
Referencia completa de todas las instrucciones disponibles (FROM, RUN, COPY, CMD, ENTRYPOINT, etc.) con explicaciones y ejemplos. Buscar: "Dockerfile reference Docker docs".

**Best practices for writing Dockerfiles — Docker docs**
La guía oficial de buenas prácticas: orden de capas, uso de .dockerignore, imágenes base mínimas, y multi-stage builds. Buscar: "best practices Dockerfile Docker documentation".

**Multi-stage builds — Docker docs**
Explicación oficial de multi-stage builds con ejemplos en varios lenguajes. Buscar: "multi-stage builds Docker documentation".

**Docker security top 10 — OWASP**
Las vulnerabilidades más comunes en entornos Docker y cómo evitarlas. Incluye el tema del usuario no-root en detalle. Buscar: "OWASP Docker security top 10".

**Dive — herramienta para explorar capas de imágenes**
Una herramienta de línea de comandos que muestra visualmente las capas de una imagen Docker y qué archivos cambia cada capa. Útil para entender qué está pesando. Buscar: "wagoodman dive Docker image explorer GitHub".

---

## Para profundizar

**Distroless images — Google**
Imágenes base sin shell, sin gestor de paquetes, con la superficie de ataque mínima posible. Una alternativa más extrema a `slim` para producción. Buscar: "Google distroless container images GitHub".

**BuildKit — el motor de build moderno de Docker**
El backend de build actual de Docker. Permite caché avanzado, builds paralelos, y montar secretos sin dejarlos en las capas. Buscar: "Docker BuildKit documentation".

**Snyk Container — escaneo de vulnerabilidades en imágenes**
Herramienta para escanear imágenes Docker en busca de CVEs conocidos en las dependencias del sistema operativo y librerías. Buscar: "Snyk container scanning Docker".

**The twelve-factor app — Factor VI: Processes**
El factor sobre stateless processes explica por qué los contenedores no deben guardar estado local. Contexto importante para entender el diseño de apps que corren en Docker. Buscar: "twelve-factor app processes".

**Docker layer caching in CI — artículos de CircleCI y GitHub**
Cómo aprovechar el cache de capas de Docker en pipelines de CI/CD para reducir tiempos de build. Buscar: "Docker layer caching GitHub Actions" o "Docker layer caching CI optimization".
