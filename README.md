# DMS — Distributed Document Management System

A cloud-native Document Management System built as a set of independent microservices, with a React front-end and a full event-driven pipeline for background document translation.

This project was built to practice real-world distributed systems patterns: an API gateway, JWT-based auth, polyglot persistence (PostgreSQL, Cassandra, Redis), object storage (S3/MinIO), async messaging (Kafka), and container orchestration (Docker Compose / Kubernetes).

## Architecture

```
                        ┌─────────────┐
                        │   React UI  │
                        │  (dms_ui)   │
                        └──────┬──────┘
                               │
                        ┌──────▼──────┐
                        │   Gateway   │  Spring Cloud Gateway
                        │   :8085     │  (routes /api/** to services)
                        └──────┬──────┘
           ┌───────────┬───────┼───────────┬─────────────┐
           │           │       │           │             │
     ┌─────▼────┐ ┌────▼───┐ ┌─▼───────┐ ┌─▼─────────┐  │
     │   Auth   │ │Document│ │Comments │ │ S3 Storage│  │
     │  :8082   │ │ :8081  │ │ :8083   │ │  :8021    │  │
     │(Postgres)│ │(Postgres│ │(Cassandra)│ (MinIO)  │  │
     │  + JWT   │ │ +Redis) │ │         │ │           │  │
     └──────────┘ └───┬────┘ └─────────┘ └───────────┘  │
                       │                                 │
                       │ publishes "document uploaded"    │
                       ▼                                 │
                 ┌──────────┐                     ┌───────▼──────┐
                 │  Kafka   │────────────────────▶│ Orchestration│
                 │ (events) │                     │   Service    │
                 └────┬─────┘                     └──────────────┘
                      │                          (aggregates document
                      ▼                            + comments via
              ┌───────────────┐                    Spring Integration)
              │  Translator    │
              │ (Python +      │
              │  Gemini API)   │
              └────────────────┘
```

## Services

| Service | Stack | Responsibility |
|---|---|---|
| **gateway** | Spring Cloud Gateway | Single entry point (`:8085`). Routes `/api/documents`, `/api/comments`, `/api/s3`, `/api/auth`, `/api/departments`, `/api/categories` to the right backend and rewrites paths. |
| **security** (auth) | Spring Boot, Spring Security, JWT, PostgreSQL | User authentication and authorization, issues/validates JWTs. |
| **document** | Spring Boot, JPA, PostgreSQL, Redis, Kafka, JWT | Core CRUD for documents, departments and categories. Caches reads with Redis and publishes a Kafka event whenever a document is uploaded. |
| **comments** | Spring Boot, Spring Data Cassandra | Stores and serves document comments in Cassandra (optimized for high write throughput). |
| **s3_storage** | Spring Boot, AWS S3 SDK | Handles file upload/download against a MinIO (S3-compatible) bucket. |
| **Orchestration** | Spring Boot, Spring Integration | Aggregates a document with its comments in one call, using message-driven integration flows instead of direct REST calls between services. Degrades gracefully — returns the document even if the comments service is down. |
| **translator** | Python, kafka-python, Google Gemini API | Kafka consumer/producer: listens for `dms.documents.uploaded` events, translates the document title with Gemini, and republishes the result on `dms.documents.translated`. |
| **dms_ui** | React 19, React Router, Axios, Vite | Front-end SPA with separate admin (user/department/category management) and user (document list/detail/versions) areas, protected routes, and Playwright E2E tests. |

## Tech Stack

- **Backend:** Java 17+, Spring Boot 3, Spring Cloud Gateway, Spring Integration, Spring Security, Spring Data JPA / Cassandra
- **Frontend:** React 19, React Router 7, Axios, Vite
- **Messaging:** Apache Kafka
- **Databases:** PostgreSQL (documents, auth), Cassandra (comments), Redis (caching)
- **Storage:** MinIO (S3-compatible object storage)
- **AI:** Google Gemini API (translation microservice)
- **Infra:** Docker Compose for local dev, Kubernetes manifests for deployment
- **Testing:** Playwright (E2E), Spring Boot Test

## Getting Started

### Prerequisites
- Docker & Docker Compose
- Node.js 18+ (for the frontend, if running outside Docker)
- A Google Gemini API key (for the translator service)

### Run everything with Docker Compose

```bash
cd DMS/dms_ec/backend/deployment
docker compose up --build
```

This spins up: the gateway, auth, document, comments, and s3-storage services, plus PostgreSQL (x2), Cassandra, Redis, Kafka + Kafka UI, and MinIO.

| Service | URL |
|---|---|
| API Gateway | http://localhost:8085 |
| Kafka UI | http://localhost:8090 |
| MinIO Console | http://localhost:9001 |



### Run the frontend

```bash
cd DMS/dms_ui
npm install
npm run dev
```

This starts Vite (the app) alongside a `json-server` mock API on port 3001.

### Run tests

```bash
cd DMS/dms_ui
npx playwright test
```

## Kubernetes

Production-style manifests for every service (plus Cassandra, MinIO, Kafka, secrets, and namespace) are in `DMS/dms_ec/backend/deployment/K8s/`.

```bash
kubectl apply -f DMS/dms_ec/backend/deployment/K8s/
```

## Project Structure

```
DMS/
├── dms_ec/backend/
│   ├── gateway/          # API Gateway
│   ├── security/         # Auth service (JWT)
│   ├── document/         # Documents, departments, categories
│   ├── comments/         # Comments (Cassandra)
│   ├── s3_storage/       # File storage (MinIO/S3)
│   ├── Orchestration/    # Aggregation service (Spring Integration)
│   ├── translator/       # Kafka consumer + Gemini translation
│   └── deployment/       # docker-compose.yml + K8s manifests
└── dms_ui/                # React frontend
```

## Author

Built by Lola as a hands-on microservices / distributed systems project.
