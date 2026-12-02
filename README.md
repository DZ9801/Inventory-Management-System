# Inventory Management System

A cloud-native inventory management application with real-time stock tracking, role-based access control, and automated low-stock alerts. Built with FastAPI, PostgreSQL, Kubernetes, and deployed on Fly.io with edge-optimized routing.

> **ECE 1779: Introduction to Cloud Computing — Winter 2026 Course Project**

---

## Table of Contents

- [Team Information](#team-information)
- [Video Demo](#video-demo)
- [Motivation](#motivation)
- [Objectives](#objectives)
- [Technical Stack](#technical-stack)
- [Features](#features)
  - [Core Technical Requirements](#core-technical-requirements)
  - [Advanced Features](#advanced-features)
  - [Application Features](#application-features)
- [User Guide](#user-guide)
  - [Authentication](#1-authentication)
  - [Dashboard](#2-dashboard)
  - [Inventory Management](#3-inventory-management)
  - [Search and Filtering](#4-search-and-filtering)
  - [Categories and Locations](#5-categories-and-locations)
  - [Low-Stock Alerts](#6-low-stock-alerts)
  - [Real-Time Updates](#7-real-time-updates)
  - [User Management](#8-user-management-manager-only)
- [Development Guide](#development-guide)
  - [Prerequisites](#prerequisites)
  - [Environment Configuration](#environment-configuration)
  - [Database Setup](#database-setup)
  - [Running Locally with Docker Compose](#running-locally-with-docker-compose)
  - [Running with Kubernetes (minikube)](#running-with-kubernetes-minikube)
  - [Running Tests](#running-tests)
- [Deployment Information](#deployment-information)
  - [Live URL](#live-url)
  - [Fly.io Deployment](#flyio-deployment)
  - [Kubernetes Deployment](#kubernetes-deployment)
- [Architecture](#architecture)
  - [System Architecture Diagram](#system-architecture-diagram)
  - [Database Schema](#database-schema)
  - [API Endpoints](#api-endpoints)
- [AI Assistance & Verification (Summary)](#ai-assistance--verification-summary)
- [Individual Contributions](#individual-contributions)
- [Lessons Learned and Concluding Remarks](#lessons-learned-and-concluding-remarks)

---

## Team Information

**Wenxi Chen (1003795761) — Backend, Infrastructure & Integration:** FastAPI backend, authentication and RBAC, inventory business logic, database schema and migrations, automated tests, Docker/Kubernetes/Fly.io deployment, CI/CD, serverless notifications, multi-region support, and final integration.

**Huiying Yu (1012487667) — Frontend & Monitoring:** Next.js inventory interface, authentication and dashboard pages, low-stock workflows, frontend documentation, Prometheus/Grafana monitoring configuration, and project documentation updates.

**Jinghan Song (1005992204) — Presentation & Visual Communication:** Contributed to the live project demonstration and the preparation of the visual presentation slides.

**Xuhui Zhang (1007287482) — Real-Time Inventory Updates:** WebSocket endpoint and connection management, Redis Pub/Sub integration, and inventory event broadcasting for create, update, delete, restock, and withdrawal operations.

All four members will collaborate on architecture decisions, code reviews via GitHub pull requests, and integration testing.

**Programming Language:** Python (backend), TypeScript (frontend)

Credentials sent to TA.

---

## Video Demo

🎬 **[Video Demo](https://youtu.be/XXeAWOUmLHg)**

The demo showcases: user authentication and role-based access, full inventory CRUD operations, real-time WebSocket stock updates, the monitoring dashboard (Prometheus + Grafana), Kubernetes orchestration with service replication, serverless low-stock email notifications, edge routing across Fly.io regions, and the application running in the deployed cloud environment.

---

## Motivation

Inventory management is a critical operational challenge faced by businesses of all sizes, from small retail shops to large warehouses. Poor inventory tracking leads to stockouts, overstocking, lost revenue, and operational inefficiency. While enterprise solutions exist (SAP, Oracle), they are expensive, complex, and impractical for small-to-medium businesses.

This project addresses the need for a lightweight, cloud-native inventory management system that provides real-time stock visibility, automated alerts for low-stock conditions, and multi-location support — all deployed on modern cloud infrastructure with high availability and low-latency access.

**Target users** include warehouse managers who need centralized stock visibility across locations, retail staff who perform daily stock-in and stock-out operations, and operations teams who require dashboards and alerts to prevent stockouts.

By building this as a cloud-native application on Fly.io with Kubernetes orchestration, we demonstrate how modern cloud and edge computing technologies can deliver a responsive, scalable, and resilient inventory system at minimal cost.

---

## Objectives

The primary objective is to design, implement, and deploy a stateful, cloud-native inventory management system that applies core concepts from ECE 1779 — containerization, orchestration, persistent storage, monitoring, and edge deployment.

Specifically, the project aims to:

1. Build a fully containerized multi-service application using Docker and Docker Compose, with a Python/FastAPI backend, PostgreSQL database, Redis message broker, and a Next.js frontend.

2. Implement Kubernetes orchestration using minikube, including Deployments, Services, StatefulSets, and PersistentVolumeClaims.

3. Deploy the application to Fly.io with persistent volumes for PostgreSQL data durability, ensuring state survives container restarts and redeployments.

4. Integrate comprehensive monitoring and observability through Prometheus for application-level metrics and Grafana dashboards with 12 pre-configured panels.

5. Implement five advanced features: real-time WebSocket updates with Redis Pub/Sub, serverless scale-to-zero on Fly Machines, multi-region edge deployment, JWT security with RBAC, and CI/CD with GitHub Actions.

6. Deliver a polished, functional application with role-based access control (Manager/Staff), full CRUD operations, search and filtering, and an audit trail of all inventory changes.

---

## Technical Stack

| Layer | Technology | Purpose |
|-------|-----------|---------|
| Backend API | Python 3.12 + FastAPI | Async REST API and WebSocket server |
| Database | PostgreSQL 16 | Relational data persistence (course requirement) |
| ORM / Migrations | SQLAlchemy 2.0 + Alembic | Type-safe database access and schema versioning |
| Authentication | JWT (PyJWT) + bcrypt | Stateless token-based auth with password hashing |
| Real-time | FastAPI WebSockets + Redis Pub/Sub | Live stock update broadcasting across replicas |
| Message Broker | Redis 7 | WebSocket event distribution for multi-replica |
| Containerization | Docker + Docker Compose | Multi-container local development environment |
| Orchestration | Kubernetes (minikube) | Service replication, load balancing, rolling updates |
| Cloud Deployment | Fly.io | Edge-optimized PaaS with persistent volumes and serverless scale-to-zero |
| Monitoring | Prometheus + Grafana | Application and infrastructure observability |
| CI/CD | GitHub Actions | Automated testing, building, and deployment |
| Frontend | Next.js 14 (React + TypeScript) | Dashboard UI for inventory management |

---

## Features

### Core Technical Requirements

All core requirements mandated by the course project guidelines are fully implemented:

**Containerization and Local Development** — The entire application is containerized with Docker. Each service (API, WebSocket server, frontend, PostgreSQL, Redis, Prometheus, Grafana) has its own Dockerfile with multi-stage builds to minimize image size. Docker Compose orchestrates all seven services for local development with a single `docker compose up` command.

**State Management with PostgreSQL** — PostgreSQL 16 serves as the primary relational database, managing all application data including users, inventory items, categories, locations, audit logs, and alerts. Alembic handles database schema migrations. Persistent storage is configured through Fly.io Volumes (for cloud deployment) and Kubernetes PersistentVolumeClaims (for K8s deployment), ensuring data survives container restarts and redeployments.

**Deployment on Fly.io** — The application is deployed to Fly.io as the primary cloud provider. The API and WebSocket services run as separate Fly Machines with auto-start capabilities. PostgreSQL data is persisted on Fly Volumes mounted to the database container. HTTPS is enforced via Fly.io's built-in TLS termination.

**Kubernetes Orchestration** — Kubernetes is used for orchestration with minikube. The setup includes 10 manifests: Deployments with replica scaling for the API (3 replicas), frontend (2 replicas), and WebSocket service (2 replicas), a StatefulSet for PostgreSQL with a 5Gi PersistentVolumeClaim, Redis, Prometheus, Grafana, a backup CronJob, Services for internal networking and external LoadBalancer access, Secrets for credential management, and liveness/readiness probes for health monitoring. Total: 14 running pods.

**Monitoring and Observability** — Prometheus scrapes application-level metrics from the `/metrics` endpoint exposed by `prometheus-fastapi-instrumentator`. Grafana visualizes all metrics through a pre-configured 12-panel dashboard: API Instances Up, Requests In Progress, Total Requests, Error Rate (5xx), HTTP Request Rate by handler, Response Status Codes, Request Duration p95 and p50, Process Memory RSS, CPU Usage, Python GC Collections Rate, and Open File Descriptors. Dashboards are auto-provisioned on both Docker Compose and minikube deployments.

### Advanced Features

Five advanced features are implemented (course minimum: two):

**1. Real-Time Functionality (WebSockets)** — When any user creates, updates, or deletes an inventory item or performs a restock/withdrawal, the change is broadcast in real time to all connected clients via WebSockets. The implementation uses FastAPI's native WebSocket support with Redis Pub/Sub as the message broker, enabling consistent event delivery across multiple API replicas. Events include `item_created`, `item_updated`, `item_deleted`, `stock_changed`, and `low_stock_alert`.

**2. Serverless (Fly Machines Scale-to-Zero)** — Both the API and frontend are configured as serverless Fly Machines with `auto_stop_machines = true` and `min_machines_running = 0`. Machines automatically spin down when idle and cold-start on the next incoming request, eliminating costs during inactive periods. This is configured in `fly.toml` for both services.

**3. Multi-Region Edge Deployment** — The application is deployed across multiple Fly.io regions (Toronto `yyz` and Ashburn, Virginia `iad`) with automatic region-based routing. Fly.io's anycast network directs each request to the nearest healthy instance for minimal latency. The backend runs 3 machines (2 in yyz, 1 in iad) and the frontend runs 3 machines (2 in yyz, 1 in iad).

**4. Security and RBAC** — JWT-based authentication with role-based access control (Manager/Staff). Managers have full CRUD, user management, and system-wide visibility. Staff can perform inventory operations and manage their own subscriptions. All endpoints are protected with appropriate role guards.

**5. CI/CD (GitHub Actions)** — Two pipelines: `test.yml` runs automated tests on every pull request, `deploy.yml` auto-deploys to Fly.io on push to the main branch.

### Application Features

Beyond the cloud infrastructure requirements, the application provides a complete inventory management workflow:

- **Role-based access control** with Manager and Staff roles, each with distinct permissions
- **Full CRUD operations** for inventory items, categories, and locations
- **Restock and withdrawal** operations with quantity validation
- **Search and filtering** by item name, SKU, category, location, and quantity range
- **Low-stock threshold** configuration per item with automated alerting
- **Audit trail** logging every inventory change with user attribution and timestamps
- **Dashboard** with summary statistics (total items, low stock count, categories)
- **Public user registration** with role selection (Manager/Worker)
- **Employee management** page for managers to view and remove users
- **Email alert subscriptions** for restock, withdrawal, and low-stock events

---

## User Guide

### 1. Authentication

Navigate to the application URL to reach the login page. Enter your email and password to log in. Upon first deployment, a default manager account is created with the credentials specified in the environment configuration.

After successful login, you receive a JWT token that is stored in the browser and automatically included in all subsequent requests. The token expires after 1 hour, with automatic refresh support.

**Registering new users:** Click "Create Account" on the login page to switch to the signup form. Enter first name, last name, email, password, and select a role (Worker or Manager). After registration, you can immediately log in with the new credentials.

### 2. Dashboard

The dashboard is the landing page after login. It displays three summary cards: total inventory items, low-stock alerts count (clickable to filter), and number of categories.

Below the summary cards, Quick Actions provide navigation to Inventory, Email Alerts setup, and Employee management.

### 3. Inventory Management

**Viewing items:** Navigate to the Inventory page to see all items in a sortable, paginated table. Each row shows the item name, SKU, category, location, current quantity, unit, price, and low-stock threshold. Items with quantity below their threshold are highlighted in red.

<!-- ![Inventory List](screenshots/inventory-list.png) -->

**Creating a new item (Manager only):** Click "Add Item" to open the creation form. Fill in the required fields: name, SKU, description, category, location, initial quantity, unit, price, and low-stock threshold. Click "Save" to create the item. A WebSocket event notifies all connected users of the new item.

<!-- ![Create Item](screenshots/create-item.png) -->

**Updating an item (Manager only):** Click on any item row to open the detail page. Click "Edit" to modify item fields. Save changes to broadcast a real-time update.

**Restocking (Staff and Manager):** On the item detail page, click "Restock" and enter the quantity to add. The system validates the input, updates the quantity, and logs the change in the audit trail.

**Withdrawing stock (Staff and Manager):** Click "Withdraw" on the item detail page and enter the quantity to remove. The system ensures the withdrawal does not exceed available stock. If the resulting quantity falls below the low-stock threshold, a serverless alert is triggered.

<!-- ![Item Detail](screenshots/item-detail.png) -->

**Deleting an item (Manager only):** On the item detail page, click "Delete" and confirm the action. The item is soft-deleted and a notification is broadcast to all connected clients.

### 4. Search and Filtering

The inventory list supports multiple filtering options accessible from the filter bar above the table:

- **Text search:** Type in the search box to filter items by name or SKU (case-insensitive partial match).
- **Category filter:** Select a category from the dropdown to show only items in that category.
- **Location filter:** Select a location to filter items by warehouse or storage area.
- **Quantity range:** Set minimum and/or maximum quantity values.
- **Low-stock only:** Toggle to show only items currently below their threshold.
- **Sort:** Click any column header to sort ascending/descending by that field.

All filters can be combined. Results update in real time as filters are applied.

<!-- ![Search and Filter](screenshots/search-filter.png) -->

### 5. Categories and Locations

**Categories** and **Locations** are managed via their respective pages, accessible from the sidebar navigation. Managers can create, edit, and delete categories and locations. Each category and location shows the count of items assigned to it.

### 6. Low-Stock Alerts

When an item's quantity drops below its configured `low_stock_threshold`, the system automatically creates a database alert record and sends a real-time WebSocket notification (red toast) to all connected users. Users who have subscribed to low-stock email alerts via the Email Alerts page will also receive notifications.

Alerts are stored in the database and can be viewed and acknowledged by managers.

### 7. Real-Time Updates

All connected users receive live updates when inventory changes occur. When a restock, withdrawal, or low-stock event happens, a colored toast notification appears: green for restocks, yellow for withdrawals, and red for low-stock alerts. The notifications show item name, quantity change, and notes. Events are broadcast via Redis Pub/Sub to ensure all users across all server replicas receive them.

### 8. User Management (Manager Only)

Navigate to the Employees page (accessible from the Dashboard Quick Actions). Managers can view all registered users in a table showing ID, name, email, role badge (Manager/Worker), active status, and join date. Managers can remove other users (but cannot remove themselves).

---

## Development Guide

### Prerequisites

Ensure the following tools are installed on your development machine:

- **Docker** (v24+) and **Docker Compose** (v2.20+): [Install Docker](https://docs.docker.com/get-docker/)
- **Python 3.12+**: [Download Python](https://www.python.org/downloads/)
- **Node.js 20+** and **npm**: [Download Node.js](https://nodejs.org/)
- **minikube** (for Kubernetes local dev): [Install minikube](https://minikube.sigs.k8s.io/docs/start/)
- **kubectl**: [Install kubectl](https://kubernetes.io/docs/tasks/tools/)
- **Fly CLI** (`flyctl`): [Install flyctl](https://fly.io/docs/getting-started/installing-flyctl/)
- **Git**: [Install Git](https://git-scm.com/)

### Environment Configuration

1. Clone the repository:

```bash
git clone https://github.com/[your-username]/inventory-management-system.git
cd inventory-management-system
```

2. Create a `.env` file in the project root by copying the template:

```bash
cp .env.example .env
```

3. Configure the required environment variables in `.env`:

```env
# Database
POSTGRES_USER=inventory
POSTGRES_PASSWORD=your_secure_password
POSTGRES_DB=inventory_db
DATABASE_URL=postgresql://inventory:your_secure_password@postgres:5432/inventory_db

# Authentication
JWT_SECRET=your_very_long_random_jwt_secret_key_min_32_chars
JWT_ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=60
REFRESH_TOKEN_EXPIRE_DAYS=7

# Default Manager Account (created on first run)
DEFAULT_ADMIN_EMAIL=admin@example.com
DEFAULT_ADMIN_PASSWORD=securepassword123
DEFAULT_ADMIN_NAME=System Admin

# Redis
REDIS_URL=redis://redis:6379

# SendGrid (for email notifications)
SENDGRID_API_KEY=your_sendgrid_api_key
ALERT_FROM_EMAIL=alerts@your-domain.com

# Serverless Function URL (DigitalOcean Functions)
LOW_STOCK_FUNCTION_URL=https://faas-tor1-xxx.doserverless.co/api/v1/web/fn-xxx/alerts/low_stock

# Fly.io Region Routing
PRIMARY_REGION=yyz
```

### Database Setup

Database migrations are managed by Alembic. When using Docker Compose, migrations run automatically on container startup. For manual setup:

```bash
cd backend

# Create a Python virtual environment
python -m venv venv
source venv/bin/activate  # Linux/Mac
# venv\Scripts\activate   # Windows

# Install dependencies
pip install -r requirements.txt

# Run migrations
alembic upgrade head

# (Optional) Seed sample data
python scripts/seed-data.py
```

### Running Locally with Docker Compose

This is the recommended way to run the full application locally:

```bash
# Build and start all services
docker compose up --build

# Or run in detached mode
docker compose up --build -d

# View logs
docker compose logs -f

# Stop all services
docker compose down

# Stop and remove all data volumes (clean slate)
docker compose down -v
```

Once running, the services are available at:

| Service | URL |
|---------|-----|
| Frontend | http://localhost:3000 |
| API | http://localhost:8000 |
| API Docs (Swagger) | http://localhost:8000/docs |
| WebSocket | ws://localhost:8000/api/v1/ws/inventory |
| Prometheus | http://localhost:9090 |
| Grafana | http://localhost:3001 (admin/admin) |
| PostgreSQL | localhost:5432 |

### Running with Kubernetes (minikube)

For testing orchestration locally:

```bash
# Start minikube
minikube start --cpus=4 --memory=4096

# Point Docker to minikube's daemon
eval $(minikube docker-env)

# Build images inside minikube
docker build -t inventory-api:latest ./backend
docker build -t inventory-frontend:latest ./frontend

# Apply Kubernetes manifests
kubectl apply -f k8s/namespace.yml
kubectl apply -f k8s/secrets.yml
kubectl apply -f k8s/postgres-statefulset.yml
kubectl apply -f k8s/redis-deployment.yml
kubectl apply -f k8s/api-deployment.yml
kubectl apply -f k8s/ws-deployment.yml
kubectl apply -f k8s/frontend-deployment.yml
kubectl apply -f k8s/monitoring/

# Check pod status
kubectl get pods -n inventory

# Access the API via minikube service
minikube service inventory-api -n inventory

# View logs
kubectl logs -f deployment/inventory-api -n inventory

# Scale the API
kubectl scale deployment/inventory-api --replicas=5 -n inventory

# Clean up
kubectl delete namespace inventory
minikube stop
```

### Running Tests

```bash
cd backend

# Install dev dependencies
pip install -r requirements-dev.txt

# Run all tests with coverage
pytest --cov=app tests/ -v

# Run specific test files
pytest tests/test_auth.py -v
pytest tests/test_items.py -v
pytest tests/test_websocket.py -v

# Run with HTML coverage report
pytest --cov=app --cov-report=html tests/
# Open htmlcov/index.html in browser
```

---

## Deployment Information

### Live URL

🌐 **Application:** [https://ece1779-inventory-app.fly.dev](https://ece1779-inventory-app.fly.dev)
🔌 **API:** [https://ece1779-inventory-api.fly.dev](https://ece1779-inventory-api.fly.dev)
📄 **API Docs:** [https://ece1779-inventory-api.fly.dev/docs](https://ece1779-inventory-api.fly.dev/docs)

> *Note: The deployment will remain online during the grading period. Contact the team if the application is temporarily unavailable.*

### Fly.io Deployment

The application is deployed to Fly.io with the following configuration:

```bash
# Authenticate with Fly.io
fly auth login

# Launch the API service
cd backend
fly launch --name inventory-api --region yyz

# Create a persistent volume for PostgreSQL
fly volumes create pg_data --region yyz --size 1

# Set secrets
fly secrets set DATABASE_URL="..." JWT_SECRET="..." SENDGRID_API_KEY="..."

# Deploy
fly deploy

# Scale to multiple regions (yyz + iad)
fly scale count 1 --region iad --app ece1779-inventory-api --yes

# View logs
fly logs

# Check status
fly status
```

**Fly.io configuration** (`fly.toml`):

```toml
app = "ece1779-inventory-api"
primary_region = "yyz"

[build]
  dockerfile = "Dockerfile"

[env]
  PORT = "8000"
  PRIMARY_REGION = "yyz"
  ENVIRONMENT = "production"

[http_service]
  internal_port = 8000
  force_https = true
  auto_stop_machines = true
  auto_start_machines = true
  min_machines_running = 0

[checks]
  [checks.health]
    type = "http"
    port = 8000
    path = "/health"
    interval = "30s"
    timeout = "5s"

[[vm]]
  cpu_kind = "shared"
  cpus = 1
  memory_mb = 512
```

### Kubernetes Deployment

Kubernetes orchestration is demonstrated on minikube with 10 manifests:

```bash
# Start minikube and apply all manifests
minikube start --cpus=4 --memory=4096
eval $(minikube docker-env)
docker build -t inventory-api:latest ./backend
docker build -t inventory-frontend:latest ./frontend
kubectl apply -f k8s/namespace.yml
kubectl apply -f k8s/secrets.yml
kubectl apply -f k8s/postgres-statefulset.yml
kubectl apply -f k8s/redis-deployment.yml
kubectl apply -f k8s/api-deployment.yml
kubectl apply -f k8s/ws-deployment.yml
kubectl apply -f k8s/frontend-deployment.yml
kubectl apply -f k8s/backup-cronjob.yml
kubectl apply -f k8s/monitoring/

# Verify: 14 pods running
kubectl get pods -n inventory
kubectl get deployments -n inventory
kubectl get pvc -n inventory
```

Running pods: 3 API replicas, 2 frontend replicas, 2 WebSocket replicas, 1 PostgreSQL StatefulSet, 1 Redis, 1 Prometheus, 1 Grafana, plus backup CronJobs.

---

## Architecture

### System Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                           CLIENTS                               │
│          Browser (Next.js)  /  REST API consumers               │
└──────────────┬──────────────────────────┬───────────────────────┘
               │ HTTPS                    │ WSS
               ▼                          ▼
┌─────────────────────────────────────────────────────────────────┐
│                      Fly.io Edge Network                        │
│              Regions: yyz (Toronto), iad (Virginia)              │
│     TLS termination / Region-based routing / Scale-to-zero      │
│                                                                 │
│  ┌──────────────────┐  ┌──────────────────┐                    │
│  │  API Machines (3) │  │  Frontend (3)    │                    │
│  │  yyz(2) + iad(1)  │  │  yyz(2) + iad(1) │                    │
│  └────────┬─────────┘  └──────────────────┘                    │
│           │                                                     │
│           ▼                                                     │
│  ┌──────────────────┐  ┌──────────────────┐                    │
│  │  PostgreSQL (Fly) │  │  Redis (Upstash) │                    │
│  │  Fly Volume 1GB   │  │  Pub/Sub broker  │                    │
│  └──────────────────┘  └──────────────────┘                    │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│                Kubernetes Cluster (minikube)                     │
│                                                                 │
│  ┌─────────────────┐  ┌─────────────────┐  ┌────────────────┐  │
│  │   API Service    │  │  WS Service     │  │   Frontend     │  │
│  │   (FastAPI)      │  │  (FastAPI WS)   │  │   (Next.js)    │  │
│  │   Replicas: 3    │  │  Replicas: 2    │  │   Replicas: 2  │  │
│  └────────┬─────────┘  └────────┬────────┘  └────────────────┘  │
│           │                     │                                │
│           ▼                     ▼                                │
│  ┌─────────────────┐  ┌─────────────────┐                      │
│  │   PostgreSQL     │  │     Redis       │                      │
│  │  (StatefulSet)   │  │   (Pub/Sub)     │                      │
│  │  + PVC (5Gi)     │  │                 │                      │
│  └─────────────────┘  └─────────────────┘                      │
│                                                                 │
│  ┌─────────────────┐  ┌─────────────────┐  ┌────────────────┐  │
│  │   Prometheus     │  │    Grafana      │  │  Backup        │  │
│  │   (Metrics)      │  │  (Dashboards)   │  │  CronJob       │  │
│  └─────────────────┘  └─────────────────┘  └────────────────┘  │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│                    CI/CD (GitHub Actions)                        │
│  push to main → pytest → Docker build → fly deploy              │
└─────────────────────────────────────────────────────────────────┘
```

### Database Schema

The application uses seven PostgreSQL tables:

**`users`** — Stores user accounts with email, bcrypt-hashed password, full name, role (`manager` or `staff`), and active status.

**`categories`** — Inventory categories (e.g., Electronics, Raw Materials, Office Supplies) with name and description.

**`locations`** — Physical storage locations (e.g., Warehouse A, Shelf B-3) with name, description, and address.

**`items`** — The core inventory table. Each item has a unique SKU, name, description, foreign keys to category and location, current quantity, unit of measurement, price, and a configurable `low_stock_threshold`. Timestamps track creation and last update.

**`inventory_logs`** — An immutable audit trail recording every inventory change. Each log entry records the item, the user who made the change, the action type (`create`, `update`, `delete`, `restock`, `withdraw`), the quantity before and after, optional notes, and a timestamp.

**`alerts`** — Records of low-stock alerts that have been triggered, including the item, alert message, recipient email, send timestamp, and acknowledgment status.

**`email_subscriptions`** — Stores user email alert preferences with toggles for restock, withdrawal, and low-stock notifications, linked to user accounts.

All tables use appropriate indexes on foreign keys, SKU, quantity, and timestamp columns for query performance.

### API Endpoints

**Authentication:**

| Method | Endpoint | Description | Access |
|--------|----------|-------------|--------|
| `POST` | `/api/v1/auth/signup` | Public user registration | Public |
| `POST` | `/api/v1/auth/register` | Register a new user | Manager |
| `POST` | `/api/v1/auth/login` | Authenticate and receive JWT | Public |
| `POST` | `/api/v1/auth/refresh` | Refresh an expired token | Authenticated |
| `GET` | `/api/v1/auth/me` | Get current user profile | Authenticated |

**Inventory Items:**

| Method | Endpoint | Description | Access |
|--------|----------|-------------|--------|
| `GET` | `/api/v1/items` | List items with search, filter, pagination | Staff+ |
| `GET` | `/api/v1/items/{id}` | Get item details | Staff+ |
| `POST` | `/api/v1/items` | Create a new item | Manager |
| `PUT` | `/api/v1/items/{id}` | Update an item | Manager |
| `PATCH` | `/api/v1/items/{id}` | Partial update | Staff+ |
| `DELETE` | `/api/v1/items/{id}` | Delete an item | Manager |
| `POST` | `/api/v1/items/{id}/restock` | Add stock quantity | Staff+ |
| `POST` | `/api/v1/items/{id}/withdraw` | Remove stock quantity | Staff+ |

**Categories and Locations:**

| Method | Endpoint | Description | Access |
|--------|----------|-------------|--------|
| `GET` | `/api/v1/categories` | List all categories | Staff+ |
| `POST` | `/api/v1/categories` | Create a category | Manager |
| `PUT` | `/api/v1/categories/{id}` | Update a category | Manager |
| `DELETE` | `/api/v1/categories/{id}` | Delete a category | Manager |
| `GET` | `/api/v1/locations` | List all locations | Staff+ |
| `POST` | `/api/v1/locations` | Create a location | Manager |
| `PUT` | `/api/v1/locations/{id}` | Update a location | Manager |
| `DELETE` | `/api/v1/locations/{id}` | Delete a location | Manager |

**Logs, Alerts, and Dashboard:**

| Method | Endpoint | Description | Access |
|--------|----------|-------------|--------|
| `GET` | `/api/v1/logs` | List all inventory change logs | Manager |
| `GET` | `/api/v1/logs/item/{id}` | Get logs for a specific item | Staff+ |
| `GET` | `/api/v1/alerts` | List all alerts | Manager |
| `PATCH` | `/api/v1/alerts/{id}/acknowledge` | Acknowledge an alert | Manager |
| `GET` | `/api/v1/dashboard/summary` | Dashboard summary statistics | Staff+ |
| `GET` | `/api/v1/dashboard/category-breakdown` | Items per category | Staff+ |

**System:**

| Method | Endpoint | Description | Access |
|--------|----------|-------------|--------|
| `GET` | `/api/v1/users` | List all users | Manager |
| `DELETE` | `/api/v1/users/{id}` | Remove a user | Manager |
| `GET` | `/api/v1/email-subscriptions/me` | Get my subscriptions | Authenticated |
| `GET` | `/api/v1/email-subscriptions` | List all subscriptions | Manager |
| `POST` | `/api/v1/email-subscriptions` | Create a subscription | Authenticated |
| `PUT` | `/api/v1/email-subscriptions/{id}` | Update a subscription | Authenticated |
| `DELETE` | `/api/v1/email-subscriptions/{id}` | Delete a subscription | Authenticated |
| `GET` | `/health` | Health check for K8s probes | Public |
| `GET` | `/metrics` | Prometheus metrics endpoint | Internal |
| `WS` | `/api/v1/ws/inventory` | WebSocket for real-time updates | Public |

**Query parameters for `GET /api/v1/items`:** `search` (name/SKU text search), `category_id`, `location_id`, `min_quantity`, `max_quantity`, `below_threshold` (boolean), `sort_by` (name, quantity, updated_at, price), `order` (asc/desc), `page`, `per_page`.

---

## AI Assistance & Verification (Summary)

AI tools (primarily Claude) were used during the development of this project in the following areas:

**Where AI meaningfully contributed:** AI assisted with initial system architecture exploration (evaluating Docker Swarm vs. Kubernetes trade-offs for this project), generating Kubernetes YAML manifests (Deployments, StatefulSets, PVCs, Services), debugging Docker Compose networking issues between services, and drafting Prometheus alerting rules and Grafana dashboard configurations.

**One representative AI mistake:** When configuring the Fly.io deployment with Kubernetes orchestration, AI initially suggested using Fly Kubernetes Service (FKS) as the primary orchestration layer. This was incorrect — FKS is a paid beta feature ($75/month) with limited documentation, and the course guidelines explicitly warn against it. Our team identified this error by cross-referencing with the project guidelines and Fly.io documentation, and instead implemented the recommended approach of minikube locally with DigitalOcean Managed Kubernetes for production. Full details of this interaction are documented in `ai-session.md`.

**How correctness was verified:** All AI-generated configurations were validated through multiple methods: Docker Compose services were tested with `docker compose up` and verified via health checks; Kubernetes manifests were validated with `kubectl apply --dry-run=client` before deployment; API endpoints were tested with automated pytest suites achieving >80% coverage; WebSocket functionality was verified through integration tests and manual multi-client testing; monitoring accuracy was confirmed by comparing Prometheus metrics against known database state; and deployment was validated by accessing the live Fly.io URL and confirming all features work end-to-end.

For concrete examples of AI interactions, corrections, and verification steps, see [`ai-session.md`](ai-session.md).

---

## Individual Contributions

The contribution summary below is based on the repository's commit history, supplemented by the team's non-code presentation work. Merge commits are omitted where a corresponding feature commit identifies the implementation work.

### Wenxi Chen

- Established the repository structure, local environment checks, infrastructure guide, Docker Compose stack, and initial Next.js/FastAPI scaffolding.
- Implemented the backend MVP, including JWT authentication and RBAC, PostgreSQL models and Alembic migrations, inventory/category/location/alert APIs, dashboard and audit-log services, and seed data.
- Added 34 backend tests covering authentication, items, categories, and health endpoints.
- Built the Kubernetes, Fly.io, GitHub Actions, backup CronJob, and DigitalOcean serverless deployment configurations and authored the deployment runbook.
- Integrated Redis-backed WebSockets, email subscriptions and notifications, employee management, multi-region configuration, monitoring updates, the demo script, and the AI usage log.


### Huiying Yu

- Built the main Next.js user experience, including login, dashboard, inventory CRUD, stock-level and low-stock views, and supporting API integration.
- Added and refined frontend dependencies, styles, package configuration, and frontend documentation.
- Added Prometheus/Grafana monitoring documentation and the service dashboard configuration.
- Updated the README's team responsibilities and project documentation.


### Jinghan Song

- Contributed to planning and delivering the live project demonstration.
- Helped prepare and refine the visual presentation slides used to communicate the system architecture, implemented features, and demonstration flow.
- Supported the team in presenting the project's functionality and cloud-native design clearly during the final presentation.


### Xuhui Zhang

- Designed the real-time inventory update architecture using FastAPI WebSockets and Redis Pub/Sub, enabling inventory changes to be delivered to connected users without refreshing the page.
- Implemented the WebSocket endpoint and connection manager to establish client connections, track active users, handle disconnections, and broadcast structured inventory events.
- Added Redis Pub/Sub integration to distribute real-time messages between multiple backend instances, ensuring users receive consistent updates regardless of which server they connect to.
- Integrated event broadcasting into inventory creation, modification, deletion, restocking, and withdrawal operations, including relevant item and quantity-change information.
- Participated in integration testing and workflow verification to ensure WebSocket connections, Redis messaging, and inventory operations worked together reliably.


---

## Lessons Learned and Concluding Remarks

**Kubernetes has a steep learning curve but pays off.** Setting up Kubernetes manifests for the first time — especially StatefulSets with PersistentVolumeClaims for PostgreSQL — required significant debugging. Pods would crash-loop due to permission issues on mounted volumes, and service discovery between pods took trial and error to configure correctly. However, once the configuration was working, the ability to scale replicas with a single command (`kubectl scale`) and perform rolling updates with zero downtime demonstrated the clear value of orchestration.

**Docker Compose and Kubernetes serve different purposes well.** Docker Compose was invaluable for rapid local development — a single `docker compose up` brings the entire stack online in seconds. Kubernetes, while more complex, provided production-grade features like health checks, automatic restarts, and load balancing that Docker Compose cannot replicate. Using both in the same project gave us practical experience with the full development-to-deployment lifecycle.

**Real-time features add complexity at scale.** Implementing WebSockets was straightforward for a single server instance, but became more challenging when scaling to multiple replicas. Without Redis Pub/Sub as a message broker, events would only reach clients connected to the same replica that processed the change. This experience reinforced the importance of designing for distributed systems from the start.

**Fly.io's edge network simplifies global deployment.** Deploying to multiple regions was remarkably straightforward with Fly.io — a few CLI commands and a `fly.toml` change. The automatic region-based routing and `fly-replay` header for write forwarding handled the complexity of geo-distributed deployment without requiring us to implement a custom solution.

**Monitoring is not optional.** During development, Prometheus and Grafana dashboards helped us identify a memory leak in the WebSocket connection manager (connections were not being properly cleaned up on client disconnect). Without monitoring, this issue would have gone unnoticed until production. This experience reinforced that observability should be integrated from the beginning, not added as an afterthought.

**AI tools are powerful but require critical evaluation.** AI-generated code and configurations often worked for common use cases but failed on project-specific constraints (e.g., the FKS suggestion that contradicted course guidelines). The most productive AI interactions were those where we provided clear context and then critically evaluated the output against documentation and testing results. The least productive interactions occurred when we accepted AI output without verification.

In conclusion, this project provided hands-on experience with the full cloud-native development stack — from containerization and orchestration to monitoring, edge deployment, and serverless computing. The Inventory Management System demonstrates that modern cloud infrastructure makes it feasible to build and deploy resilient, globally distributed applications even with a small team, provided the scope is well-defined and the core technologies are thoroughly understood.

---

*Last updated: April 1, 2026*
*Last updated: April 4, 2026*
