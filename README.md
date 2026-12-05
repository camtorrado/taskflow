# TaskFlow

Gestor colaborativo de proyectos y tareas tipo **Kanban**, construido como proyecto del módulo
**Énfasis Profesional I: Integración Continua** (Politécnico Grancolombiano).

| Entrega | Semana | Alcance | Estado |
|---|---|---|---|
| 1 | 3 | Proyecto en GitHub + contenedores Docker comunicados entre sí | ✅ |
| 2 | 5 | Jenkins como servidor de integración continua | ⏳ |
| 3 | 7–8 | Integración con Travis CI y Codeship + documentación final | ⏳ |

## Arquitectura

```
navegador ──:8080──▶  web (Nginx)  ──frontend-net──▶  api (FastAPI)  ──backend-net──▶  db (PostgreSQL)
                      frontend +                       lógica de negocio                  datos
                      proxy /api                        + JWT                              (volumen pgdata)
```

| Contenedor | Imagen | Redes | Puerto |
|---|---|---|---|
| `taskflow-web` | `nginx:1.27-alpine` + frontend | frontend-net | **8080** → 80 (único expuesto) |
| `taskflow-api` | `python:3.12-slim` + FastAPI | frontend-net, backend-net | 8000 (interno) |
| `taskflow-db` | `postgres:16-alpine` | backend-net (`internal: true`) | 5432 (interno) |

`web` **no** puede comunicarse con `db`: no comparten red. Solo `api` está en ambas.

## Tecnologías

- **Backend:** Python 3.12, FastAPI, SQLAlchemy 2, Pydantic 2, JWT (PyJWT), bcrypt
- **Base de datos:** PostgreSQL 16 (relacional)
- **Frontend:** HTML, CSS y JavaScript sin frameworks, servido por Nginx
- **Contenedores:** Docker y Docker Compose
- **Pruebas:** pytest + TestClient (SQLite en memoria)
- **Control de versiones:** Git y GitHub (`main`, `develop`, `feature/*`)

## Cómo ejecutarlo

Requisitos: Git y Docker Desktop (Windows / macOS) o Docker Engine + Compose v2 (Linux).
No hace falta instalar Python, PostgreSQL ni Nginx: las imágenes se construyen en el equipo.

### Windows (PowerShell)

```powershell
git clone https://github.com/camtorrado/taskflow.git
cd taskflow
Copy-Item .env.example .env
docker compose up --build -d
docker compose ps
```

### macOS / Linux

```bash
git clone https://github.com/camtorrado/taskflow.git
cd taskflow
cp .env.example .env
docker compose up --build -d
docker compose ps
```

El comando `docker compose up --build -d` construye las imágenes e inicia
los tres servicios en segundo plano. Al ejecutar `docker compose ps`,
los servicios `db` y `api` deben aparecer como `healthy`.

> Los datos no viajan con el repositorio: una instalación nueva arranca con los datos de ejemplo.
> Si el puerto 8080 está ocupado, cambia `WEB_PORT` en `.env`.

- Aplicación: http://localhost:8080 (usuario demo `ana@taskflow.dev` / `taskflow123`)
- Documentación interactiva de la API (Swagger): http://localhost:8080/api/docs
- Salud API → BD: http://localhost:8080/api/health

## Verificar la comunicación entre contenedores

```bash
# api → db (misma red backend-net): funciona
docker compose exec api python -c "import socket; print(socket.create_connection(('db', 5432), 3))"

# web → api (misma red frontend-net): funciona
docker compose exec web wget -qO- http://api:8000/api/health

# web → db (redes distintas): falla con "bad address 'db'"
docker compose exec web ping -c 2 db

# Inspeccionar las redes
docker network inspect taskflow-frontend-net taskflow-backend-net
```

## Pruebas

```bash
docker compose exec api python -m pytest -v
```

## Integración continua con Jenkins

El pipeline está definido en el [`Jenkinsfile`](Jenkinsfile) y tiene cuatro etapas:
**Checkout** → **Test** (pytest) → **Build** (`docker compose build`) → **Deploy**
(`docker compose up -d --wait` y verificación de `/api/health`).

Jenkins corre en su propio contenedor ([`jenkins/`](jenkins/)) y usa el Docker del equipo
anfitrión para construir y desplegar TaskFlow.

### 1. Levantar Jenkins

```bash
docker compose -f jenkins/docker-compose.yml up -d --build
```

En Linux, indica el grupo dueño del socket de Docker para que Jenkins pueda usarlo:

```bash
DOCKER_GID=$(stat -c %g /var/run/docker.sock) docker compose -f jenkins/docker-compose.yml up -d --build
```

Jenkins queda en **http://localhost:8090** (no en el 8080, que es el puerto de TaskFlow).

### 2. Configuración inicial (solo la primera vez)

```bash
docker exec taskflow-jenkins cat /var/jenkins_home/secrets/initialAdminPassword
```

1. Abre http://localhost:8090 y pega esa contraseña.
2. Elige **Install suggested plugins** (incluye Pipeline y Git) y crea el usuario administrador.
3. **New Item** → nombre `taskflow` → **Pipeline** → en *Pipeline* elige
   **Pipeline script from SCM** → SCM **Git** → URL `https://github.com/camtorrado/taskflow.git`,
   rama `*/main` → *Script Path* `Jenkinsfile`.
4. **Build Now**. Al terminar, TaskFlow queda desplegado en http://localhost:8080.

### Detener Jenkins

```bash
docker compose -f jenkins/docker-compose.yml down      # conserva la configuración (volumen)
docker compose -f jenkins/docker-compose.yml down -v   # borra también la configuración
```

## Integración continua en la nube: GitHub Actions y CircleCI

Además de Jenkins, el mismo pipeline corre automáticamente en dos servicios en la nube:

| Servicio | Reemplaza a | Archivo | Cuándo se ejecuta |
|---|---|---|---|
| **GitHub Actions** | Codeship | [`.github/workflows/ci.yml`](.github/workflows/ci.yml) | Cada push a `main`, `develop` o `feature/*`, y cada pull request hacia `main` o `develop` |
| **CircleCI** | Travis CI | [`.circleci/config.yml`](.circleci/config.yml) | Cada push a cualquier rama (una vez conectado el proyecto en CircleCI) |

Ambos ejecutan dos trabajos en orden:

1. **Pruebas:** instalan las dependencias y corren `pytest` (18 pruebas).
2. **Construcción y despliegue:** `docker compose build`, `docker compose up -d --wait`
   y verificación de `http://localhost:8080/api/health`; al final limpian con `docker compose down -v`.

Los resultados se ven en la pestaña **Actions** del repositorio en GitHub y en el panel
del proyecto en [CircleCI](https://app.circleci.com/).

## Endpoints principales

| Método | Ruta | Descripción |
|---|---|---|
| POST | `/api/auth/register` | Registrar usuario |
| POST | `/api/auth/login` | Iniciar sesión (devuelve JWT) |
| GET | `/api/auth/me` | Usuario actual |
| GET/POST | `/api/projects` | Listar / crear proyectos |
| GET/PATCH/DELETE | `/api/projects/{id}` | Ver / editar / eliminar proyecto |
| GET/POST | `/api/projects/{id}/members` | Miembros del proyecto |
| GET | `/api/projects/{id}/stats` | Avance, tareas por estado y vencidas |
| GET/POST | `/api/projects/{id}/tasks` | Tareas (filtros: `status_filter`, `priority`, `assignee_id`) |
| GET/PATCH/DELETE | `/api/tasks/{id}` | Ver / mover / eliminar tarea |
| GET/POST | `/api/tasks/{id}/comments` | Comentarios |
| GET | `/api/health` | Estado de la API y de la conexión a la BD |

## Comandos útiles

```bash
docker compose logs -f api        # ver logs de la API
docker compose down               # detener (los datos se conservan en el volumen)
docker compose down -v            # detener y BORRAR los datos
```
