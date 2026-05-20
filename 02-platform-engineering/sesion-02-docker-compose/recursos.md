# Recursos — Sesión 02: Docker Compose

---

## Esencial

**Docker Compose overview — Docker docs**
Introducción oficial a Docker Compose: qué es, cómo funciona, y cuándo usarlo. Incluye la referencia del esquema de `docker-compose.yml`. Buscar: "Docker Compose overview Docker documentation".

**Compose file reference — Docker docs**
Referencia completa de todas las opciones disponibles en el archivo `docker-compose.yml`: servicios, redes, volúmenes, healthchecks, depends_on, y más. Buscar: "Compose file reference Docker documentation".

**Networking in Compose — Docker docs**
Explica cómo Compose crea redes por defecto, cómo los servicios se resuelven por nombre, y cómo configurar redes custom. Buscar: "networking in Compose Docker documentation".

**Use bind mounts — Docker docs**
Diferencias entre bind mounts y volumes, cuándo usar cada uno, y cómo evitar problemas de permisos en Linux/Mac. Buscar: "bind mounts Docker documentation".

**Control startup and shutdown order — Docker docs**
Cómo usar `depends_on` con `condition: service_healthy` para controlar el orden de arranque correctamente. Buscar: "startup order Docker Compose documentation".

---

## Para profundizar

**The Compose Specification**
La especificación oficial del formato de Compose (independiente de Docker), disponible en GitHub. Útil para entender qué características son parte del estándar vs. extensiones de Docker. Buscar: "Compose Specification GitHub compose-spec".

**Use Compose in production — Docker docs**
Consideraciones y diferencias al usar Compose en producción versus desarrollo. Por qué generalmente se prefiere Kubernetes o ECS para producción. Buscar: "use Compose in production Docker documentation".

**Awesome Compose — repositorio de ejemplos**
Colección oficial de ejemplos de docker-compose para stacks comunes: Django + PostgreSQL, React + Node.js + MongoDB, Nginx + WordPress, etc. Buscar: "awesome-compose Docker GitHub examples".

**healthcheck en Docker Compose — artículos técnicos**
Artículos y posts sobre el problema de race condition entre servicios (app intenta conectarse a DB antes de que esté lista) y soluciones con healthchecks. Buscar: "Docker Compose depends_on healthcheck service_healthy".

**Redis persistence: RDB vs AOF**
Documentación de Redis sobre los dos modos de persistencia. Relevante para el ejercicio de volúmenes — `appendonly yes` habilita AOF. Buscar: "Redis persistence RDB AOF documentation".
