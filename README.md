# CineStream — Plataforma de reservas de cine con microservicios políglotas

Plataforma completa de cine: cartelera, funciones, selección de asientos, reservas y facturación, con un **panel de administración en tiempo real**. Está construida como **microservicios en tres lenguajes** (Python, Go y TypeScript) que se comunican entre sí y con un frontend en Next.js, más un **bus de eventos con n8n** y un **servidor MCP** para que agentes de IA puedan consultar y reservar.

Proyecto autónomo universitario desarrollado en equipo.

## Vista previa

![Inicio de sesión](docs/login.png)

## Equipo

| Integrante | Aporte |
| --- | --- |
| Reyes Vinces Jeremy Daniel | Servicio REST |
| Delgado Cuadros Jostin Manuel | Servicio GraphQL |
| Marcos Zambrano | Frontend y WebSocket |

## Arquitectura

| Servicio | Tecnología | Puerto | Responsabilidad |
| --- | --- | --- | --- |
| `frontend` | Next.js, React, TypeScript | 3000 | Cartelera, selección de asientos, reservas y panel admin |
| `backend/auth-service` | Python, FastAPI | 8001 | Usuarios, JWT (access y refresh), rate limiting en login y blacklist de tokens |
| `backend/api-rest` | Python, FastAPI | 8000 | CRUD de películas, salas, funciones, asientos, reservas, facturas, incidencias y usuarios |
| `backend/graphql-nest` | NestJS, TypeScript | 3001 | Consultas personalizadas (GraphQL) sobre películas, funciones, salas, asientos, reservas y facturas |
| `backend/websocket-go` | Go | 8080 | Estadísticas del panel admin en tiempo real (cada 5 s) |
| `backend/mcp-server` | NestJS, TypeScript | — | Servidor MCP con herramientas para agentes de IA |
| `n8n` | Docker | 5678 | Bus de eventos (pagos, partners, entrada por MCP, tareas programadas) |
| Base de datos | Supabase (PostgreSQL) | — | Datos principales y autenticación |

### Qué ve el administrador en tiempo real

Películas activas, reservas activas, clientes, administradores, funciones futuras y salas disponibles, actualizados por WebSocket con reconexión automática.

### Herramientas del servidor MCP

`buscar-pelicula`, `validar-disponibilidad`, `crear-reserva` y `crear-reporte`. Hay ejemplos de prueba con `curl` en [`backend/mcp-server/MCP_CURL_TESTS.md`](backend/mcp-server/MCP_CURL_TESTS.md).

### Bus de eventos con n8n

Workflows para el manejador de pagos, partners, entrada de comandos por MCP (Telegram/Email) y tareas programadas. Guía en [`N8N_SETUP.md`](N8N_SETUP.md). Las credenciales de n8n se definen en `.env` (`N8N_USER`, `N8N_PASSWORD`).

## Requisitos

Python 3.10+, Node.js 18+, Go 1.20+, pnpm, Docker (para n8n) y un proyecto de Supabase.

## Cómo ejecutarlo

Abre una terminal por servicio. Copia cada `.env.example` como `.env` y completa tus valores (`backend/auth-service`, `backend/websocket-go` y la raíz, para n8n). Los `.env` están en `.gitignore`: nunca los subas al repositorio.

```bash
# 1. Auth service  → http://localhost:8001/api/v1/docs
cd backend/auth-service
python -m venv venv && source venv/bin/activate   # en Windows: venv\Scripts\activate
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8001
```

```bash
# 2. REST API  → http://localhost:8000/api/v1/docs
cd backend/api-rest
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000
```

```bash
# 3. GraphQL  → http://localhost:3001/graphql
cd backend/graphql-nest
npm install
npm run start:dev
```

```bash
# 4. WebSocket  → ws://localhost:8080/ws
cd backend/websocket-go
go run main.go
```

```bash
# 5. Frontend  → http://localhost:3000
cd frontend
pnpm install
pnpm dev
```

```bash
# 6. (Opcional) n8n  → http://localhost:5678
docker compose up -d
```

## Endpoints REST principales

Base: `http://localhost:8000/api/v1` (documentación interactiva en `/docs`).

| Recurso | Operaciones |
| --- | --- |
| `/auth` | `POST /register`, `POST /login`, `POST /login-json` |
| `/peliculas`, `/salas`, `/funciones`, `/asientos`, `/reservas`, `/facturas`, `/incidencias` | `GET`, `POST`, `GET /{id}`, `PUT /{id}`, `DELETE /{id}` |
| `/usuarios` | `GET`, `GET /me`, `GET /{id}`, `PUT /{id}`, `DELETE /{id}` (requieren autenticación) |

## Estructura

```
backend/
├── auth-service/     # FastAPI: autenticación JWT
├── api-rest/         # FastAPI: CRUD
├── graphql-nest/     # NestJS: GraphQL
├── websocket-go/     # Go: tiempo real
└── mcp-server/       # NestJS: herramientas MCP
frontend/             # Next.js
docker-compose.yml    # n8n
```
