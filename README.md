# Distributed Lovable

An AI app builder built as Java microservices on Kubernetes. A user describes an app in chat, an LLM writes React code, the files are stored in object storage, and a live preview runs in a sandboxed pod at its own subdomain.

---

## Contents

1. [Big picture](#1-big-picture)
2. [Tech stack](#2-tech-stack)
3. [Repositories and folders](#3-repositories-and-folders)
4. [Services](#4-services)
5. [Configuration](#5-configuration)
6. [Request flows](#6-request-flows)
7. [Data layer: PostgreSQL, Redis, Kafka, MinIO](#7-data-layer)
8. [Live preview system](#8-live-preview-system)
9. [Networking: DNS, ingress, services, proxy, network policies](#9-networking)
10. [Kubernetes inventory](#10-kubernetes-inventory)
11. [CI/CD pipelines](#11-cicd-pipelines)
12. [Deployment, step by step](#12-deployment-step-by-step)
13. [Running locally](#13-running-locally)
14. [Observability](#14-observability)
15. [Operations runbook](#15-operations-runbook)
16. [API reference](#16-api-reference)
17. [Known issues](#17-known-issues)

---

## 1. Big picture

```mermaid
flowchart TB
    user(["User browser"])

    subgraph edge["Edge"]
        dns["DNS: snapcart.dev"]
        lb["Ingress / load balancer<br/>TLS termination"]
    end

    subgraph core["Namespace: lovable-core"]
        fe["lovable-frontend :80"]
        gw["api-gateway :8080"]
        proxy["lovable-me-proxy :80<br/>Node.js wildcard proxy"]
        cfg["config-service :8888"]
        acc["account-service :9050"]
        ws["workspace-service :9020"]
        ai["intelligence-service :9030"]

        pg[("PostgreSQL + pgvector")]
        redis[("Redis")]
        kafka[["Kafka"]]
        minio[("MinIO")]
    end

    subgraph previews["Namespace: lovable-previews"]
        runner["runner pods<br/>Vite :5173 + MinIO syncer"]
    end

    llm["OpenRouter LLM API"]
    stripe["Stripe"]
    gitcfg["Git: lovable-config-server"]

    user --> dns --> lb
    lb -->|"lovable.snapcart.dev"| fe
    lb -->|"api.snapcart.dev"| gw
    lb -->|"*.previews.snapcart.dev"| proxy

    gw --> acc
    gw --> ws
    gw --> ai

    cfg -.reads.-> gitcfg
    gw -.config.-> cfg
    acc -.config.-> cfg
    ws -.config.-> cfg
    ai -.config.-> cfg

    acc --> pg
    ws --> pg
    ai --> pg
    ai <--> kafka
    ws <--> kafka
    ws --> minio
    ws --> redis
    ws -->|"Kubernetes API"| runner
    proxy -->|"route lookup"| redis
    proxy -->|"HTTP + WebSocket"| runner
    runner -->|"mirror files"| minio

    ai --> llm
    ai -->|"Feign"| ws
    ai -->|"Feign"| acc
    ws -->|"Feign"| acc
    acc <--> stripe
```

**In one paragraph:** the browser loads the frontend, which calls the API gateway. The gateway checks the JWT and routes to one of three business services. `intelligence-service` streams LLM output to the browser, then publishes each generated file to Kafka. `workspace-service` consumes those messages, writes the files to MinIO, and replies. When the user asks for a preview, `workspace-service` claims a warm pod, syncs the project into it, starts Vite, and writes a route into Redis. The wildcard proxy reads that route and forwards preview traffic to the pod.

---

## 2. Tech stack

| Layer | Technology |
|---|---|
| Language | Java 21, Node.js 20 (proxy and preview runners) |
| Framework | Spring Boot 4.0.3, Spring Cloud 2025.1.0 |
| Gateway | Spring Cloud Gateway (WebFlux) |
| Service-to-service HTTP | OpenFeign |
| AI | Spring AI (OpenAI-compatible client) pointed at OpenRouter, model `deepseek/deepseek-chat` |
| Messaging | Apache Kafka (KRaft mode, no ZooKeeper) |
| Database | PostgreSQL 16 with the pgvector image |
| Cache / routing table | Redis 7 |
| Object storage | MinIO (S3-compatible) |
| Payments | Stripe |
| Auth | JWT (HMAC signed, jjwt 0.12.6), BCrypt passwords |
| Kubernetes client | Fabric8 7.3.1 |
| Image build | Jib 3.4.4 (no Dockerfile for Java services) |
| CI | Jenkins, GitHub Actions |
| CD | ArgoCD (app of apps), Argo Rollouts |
| Metrics | Micrometer, Prometheus, Grafana |

---

## 3. Repositories and folders

Three Git repositories make up the system.

| Repository | Holds | Read by |
|---|---|---|
| `distributed-lovable` (this one) | Application code, CI definitions, base manifests | Jenkins, GitHub Actions |
| `lovable-config-server` | Per-service Spring configuration | `config-service` at runtime |
| `lovable-gitops` | Kustomize manifests and ArgoCD applications | ArgoCD |

This repository:

```
distributed-lovable/
├── api-gateway/            Spring Cloud Gateway: routing, CORS, JWT check
├── account-service/        Users, auth, plans, subscriptions, Stripe
├── workspace-service/      Projects, members, files, preview deployment
├── intelligence-service/   LLM chat, streaming, usage tracking
├── config-service/         Spring Cloud Config Server
├── discovery-service/      Eureka server (local development only)
├── common-lib/             Shared DTOs, enums, events, security, errors
├── k8s/
│   ├── infra/              Namespaces, ingress, network policies, runner pool, cert issuer
│   ├── stateful/           PostgreSQL, Redis, Kafka, MinIO
│   ├── services/           Application Deployments and Services
│   ├── proxy/              Wildcard proxy source, Dockerfile, manifest
│   └── metallb-config.yaml Load balancer IPs for a local kind cluster
└── .github/workflows/      GitHub Actions pipelines
```

The frontend source is not in this repository. Only its image (`lovable-frontend`) is referenced.

> **Which manifests are live?** `k8s/` here and `lovable-gitops` have diverged. The GitOps repo is the newer one (AWS ALB, ArgoCD, Rollouts, `gp2` volumes). `k8s/` is useful for kind or a plain nginx-ingress cluster.

---

## 4. Services

### 4.1 Ports and paths

| Service | Container port | Context path | K8s Service port | Database |
|---|---|---|---|---|
| api-gateway | 8080 | `/` | 80 | none |
| account-service | 9050 | `/account` | 80 | `account_db` |
| workspace-service | 9020 | `/workspace` | 80 | `workspace_db` |
| intelligence-service | 9030 | `/intelligence` | 80 | `intelligence_db` |
| config-service | 8888 | `/` | 8888 | none |
| discovery-service | 8761 | `/` | not deployed | none |
| lovable-me-proxy | 80 | `/` | 80 | Redis |
| lovable-frontend | 80 | `/` | 80 | none |

### 4.2 api-gateway

The only public entry point for the API.

```mermaid
flowchart LR
    req["Incoming request"] --> cors["CorsWebFilter"]
    cors --> opt{"OPTIONS?"}
    opt -->|yes| route
    opt -->|no| pub{"Path in<br/>public-routes?"}
    pub -->|yes| route
    pub -->|no| hdr{"Bearer token<br/>present and valid?"}
    hdr -->|no| err["401 JSON error"]
    hdr -->|yes| route["Route match<br/>StripPrefix=2"]
    route --> svc["Downstream service"]
```

| Incoming path | Forwarded to | Example result |
|---|---|---|
| `/api/v1/account/**` | account-service | `/account/...` |
| `/api/v1/workspace/**` | workspace-service | `/workspace/...` |
| `/api/v1/intelligence/**` | intelligence-service | `/intelligence/...` |

`StripPrefix=2` removes `/api/v1`, which leaves exactly the downstream context path.

Public routes (no token needed at the gateway): `auth/login`, `auth/signup`, `webhooks/**`, `api/me/subscription` (the service still requires a token), and `/api/v1/workspace/public/**` (no controller serves this yet).

Allowed CORS origins are set in `CorsConfig.java`: `https://lovable.snapcart.dev`, `http://lovable.localdev.me`, `http://localhost:5173`, `http://localhost:3000`.

### 4.3 account-service

- Signup and login. Passwords are BCrypt hashed. Login returns a JWT valid for 100 minutes.
- Plans, seeded at first start by `DataSeeder`:

| Plan | Max projects | Tokens per day | Max previews | Unlimited AI |
|---|---|---|---|---|
| PRO | 25 | 50,000 | 100 | no |
| BUSINESS | 100 | ignored | 1000 | yes |

- Stripe checkout, customer portal and webhooks.
- Internal endpoints used by other services (user lookup, current plan).

### 4.4 workspace-service

- Projects (soft delete) and members with roles.
- File metadata in PostgreSQL, file content in MinIO.
- Kafka consumer that saves LLM-generated files.
- Preview deployment through the Kubernetes API and Redis.

Role permissions:

| Permission | OWNER | EDITOR | VIEWER |
|---|---|---|---|
| View project | ✅ | ✅ | ✅ |
| Edit project | ✅ | ✅ | ❌ |
| Delete project | ✅ | ✅ | ❌ |
| View members | ✅ | ✅ | ✅ |
| Manage members | ✅ | ❌ | ❌ |

### 4.5 intelligence-service

- Streams LLM responses as Server-Sent Events.
- `FileTreeContextAdvisor` adds the project's file list to the prompt.
- The model can call the `read_files` tool, which fetches content from `workspace-service`.
- Output uses XML-like tags that `LlmResponseParser` turns into chat events:

| Tag | Event type | Initial status |
|---|---|---|
| (added by the service) | `THOUGHT` | `CONFIRMED` |
| `<message>` | `MESSAGE` | `CONFIRMED` |
| `<tool args="...">` | `TOOL_LOG` | `CONFIRMED` |
| `<file path="...">` | `FILE_EDIT` | `PENDING` |

The system prompt (`PromptUtils.java`) targets React 18, TypeScript, Vite, Tailwind CSS 4 and daisyUI 5.

### 4.6 config-service and discovery-service

`config-service` serves YAML from the `lovable-config-server` Git repo.

`discovery-service` is a Eureka server for local development. In the `k8s` profile Eureka is disabled and services use Kubernetes DNS.

```mermaid
flowchart LR
    subgraph local["Local profile"]
        a1["caller"] -->|"lb://account-service"| e["Eureka :8761"]
        e --> b1["instance"]
    end
    subgraph k8s["k8s profile"]
        a2["caller"] -->|"http://account-service"| d["CoreDNS + Service"]
        d --> b2["pod"]
    end
```

The switch is the `ACCOUNT_SERVICE_URI`, `WORKSPACE_SERVICE_URI` and `INTELLIGENCE_SERVICE_URI` properties. When set, Feign and the gateway call that URL; when empty, they resolve through Eureka.

### 4.7 common-lib

A plain Maven library (`com.codingshuttle.distributed-lovable:common-lib:1.0.0`) that must be installed before building the three business services.

| Package | Contents |
|---|---|
| `security` | `AuthUtil` (create and verify JWT), `JwtAuthFilter`, Feign interceptor that forwards the token |
| `error` | `GlobalExceptionHandler`, `ApiError`, custom exceptions |
| `event` | `FileStoreRequestEvent`, `FileStoreResponseEvent` |
| `dto` | `UserDto`, `PlanDto`, `FileTreeDto`, `FileNode` |
| `enums` | Roles, permissions, chat event types and statuses |

It registers its beans through Spring Boot auto-configuration, so services get them just by adding the dependency.

---

## 5. Configuration

### 5.1 How a service gets its config

```mermaid
sequenceDiagram
    participant S as Service pod
    participant C as config-service
    participant G as Git config repo
    S->>S: Read local application.yaml (name + CONFIG_SERVER_URL)
    S->>C: GET /{service-name}/k8s
    C->>G: Clone or pull (GIT_USERNAME, GIT_PASSWORD)
    G-->>C: application.yml + service-name.yml
    C-->>S: Merged properties
    S->>S: Resolve ${ENV} placeholders from pod env
```

`config-service` must be up before the others. Pods retry up to 10 times, starting at 3 seconds (`SPRING_CLOUD_CONFIG_RETRY_*`).

### 5.2 Config repo files

| File | Main keys |
|---|---|
| `application.yml` (shared) | JPA, Kafka, Eureka, `jwt.secretKey`, preview settings, actuator, service URIs |
| `api-gateway.yml` | Port, routes, public routes |
| `account-service.yml` | Port, datasource, Stripe |
| `workspace-service.yml` | Port, datasource, Redis, MinIO |
| `intelligence-service.yml` | Port, datasource, LLM provider and model |

### 5.3 Secrets

One Kubernetes Secret named `app-secrets`, needed in **both** `lovable-core` and `lovable-previews`.

| Key | Used by |
|---|---|
| `POSTGRES_PASSWORD` | PostgreSQL superuser |
| `ACCOUNT_DB_PASSWORD` | PostgreSQL init, account-service |
| `WORKSPACE_DB_PASSWORD` | PostgreSQL init, workspace-service |
| `INTELLIGENCE_DB_PASSWORD` | PostgreSQL init, intelligence-service |
| `JWT_SECRET` (32+ bytes) | gateway, account, workspace, intelligence |
| `STRIPE_API_KEY` | account-service |
| `STRIPE_WEBHOOK_SECRET` | account-service |
| `AI_API_KEY` (OpenRouter) | intelligence-service |
| `MINIO_ROOT_USER`, `MINIO_ROOT_PASSWORD` | MinIO, workspace-service, runner syncer |
| `GIT_USERNAME`, `GIT_PASSWORD` | config-service |

Never commit real values. `lovable-previews` only needs the two MinIO keys.

### 5.4 Shared ConfigMap `lovable-shared-config`

| Key | Value | Meaning |
|---|---|---|
| `PREVIEW_DOMAIN` | `previews.snapcart.dev` | Suffix of preview URLs (**no leading dot**) |
| `PREVIEW_NAMESPACE` | `lovable-previews` | Where runner pods live |
| `PROXY_PORT` | `80` | `80` produces a URL with no port |
| `APP_FRONTEND_URL` | `https://lovable.snapcart.dev` | Stripe redirect target |

---

## 6. Request flows

### 6.1 Signup, login and authenticated calls

```mermaid
sequenceDiagram
    actor U as Browser
    participant G as api-gateway
    participant A as account-service
    participant DB as account_db
    participant W as workspace-service

    U->>G: POST /api/v1/account/auth/login
    G->>A: POST /account/auth/login (public)
    A->>DB: Find user, check BCrypt hash
    A-->>U: JWT + profile

    U->>G: GET /api/v1/workspace/projects (Bearer)
    G->>G: Verify signature and expiry
    G->>W: GET /workspace/projects (Bearer)
    W->>W: JwtAuthFilter sets the user
    W-->>U: Project list
```

The token is checked twice (gateway and service), and Feign forwards it on internal calls, so downstream services always know the real user.

### 6.2 Create a project

```mermaid
sequenceDiagram
    actor U as Browser
    participant W as workspace-service
    participant DB as workspace_db
    participant M as MinIO

    U->>W: POST /projects {name}
    W->>DB: Insert project
    W->>DB: Insert member (OWNER)
    W->>M: List starter-projects/react-vite-tailwind-daisyui-starter/
    loop each template file
        W->>M: Copy to projects/{projectId}/{path}
    end
    W->>DB: Save project_files rows
    W-->>U: 201 Project
```

### 6.3 AI code generation (the core flow, a saga over Kafka)

```mermaid
sequenceDiagram
    actor U as Browser
    participant AI as intelligence-service
    participant W as workspace-service
    participant L as LLM (OpenRouter)
    participant K as Kafka
    participant M as MinIO

    U->>AI: POST /chat/stream {message, projectId}
    AI->>W: Check EDIT permission
    AI->>W: Get file tree
    AI->>L: System prompt + file tree + message
    L-->>AI: tool call read_files
    AI->>W: Get file content
    W->>M: Read object
    AI->>L: Tool result
    loop token stream
        L-->>AI: chunk
        AI-->>U: SSE event
    end
    AI->>AI: Parse tags, save messages and events
    loop each generated file
        AI->>K: file-storage-request-event (key project-{id})
    end
    K->>W: Consume (group workspace-group)
    W->>W: Already in processed_events?
    W->>M: Put object
    W->>W: Upsert project_files, record sagaId
    W->>K: file-store-responses
    K->>AI: Consume (group intelligence-group)
    AI->>AI: PENDING to CONFIRMED or FAILED
```

Why a saga: the chat record and the file write live in different services and databases, so one transaction cannot cover both.

- **Idempotency on the writer:** `processed_events` stores each `sagaId`; duplicates are acknowledged again without rewriting.
- **Idempotency on the caller:** only `PENDING` events are updated.
- **Ordering:** the message key is the project, so one project's files stay in order.

```mermaid
stateDiagram-v2
    [*] --> PENDING: file tag parsed
    PENDING --> CONFIRMED: success response
    PENDING --> FAILED: failure response
```

### 6.4 Billing

```mermaid
sequenceDiagram
    actor U as Browser
    participant A as account-service
    participant S as Stripe

    U->>A: POST /api/payments/checkout {planId}
    A->>S: Create Checkout Session (metadata user_id, plan_id)
    S-->>U: Hosted payment page
    S->>A: Webhook checkout.session.completed
    A->>A: Save subscription (INCOMPLETE)
    S->>A: Webhook invoice.paid / subscription.updated
    A->>A: ACTIVE, set billing period
```

| Webhook event | Effect |
|---|---|
| `checkout.session.completed` | Create subscription, save Stripe customer ID |
| `customer.subscription.updated` | Sync status, period, plan, cancel flag |
| `customer.subscription.deleted` | `CANCELED` |
| `invoice.paid` | Renew period, reactivate |
| `invoice.payment_failed` | `PAST_DUE` |

Webhook URL to register in Stripe: `https://api.snapcart.dev/api/v1/account/webhooks/payment`

---

## 7. Data layer

### 7.1 PostgreSQL

One StatefulSet (`pgvector`), three isolated databases with their own users. They are created by the `pgvector-init` ConfigMap script, which **runs only when the data volume is empty**. Tables are created by Hibernate (`ddl-auto: update`).

```mermaid
erDiagram
    users ||--o{ subscription : has
    plan ||--o{ subscription : defines
    users {
        long id
        string username
        string password
        string name
        string stripe_customer_id
    }
    subscription {
        long id
        string status
        string stripe_subscription_id
        instant current_period_end
    }
    plan {
        long id
        string name
        string stripe_price_id
        int max_projects
        int max_tokens_per_day
    }
```

```mermaid
erDiagram
    projects ||--o{ project_members : has
    projects ||--o{ project_files : contains
    projects {
        long id
        string name
        boolean is_public
        instant deleted_at
    }
    project_members {
        long project_id
        long user_id
        string project_role
    }
    project_files {
        long id
        long project_id
        string path
        string minio_object_key
    }
    processed_events {
        string saga_id
        datetime processed_at
    }
```

```mermaid
erDiagram
    chat_sessions ||--o{ chat_messages : has
    chat_messages ||--o{ chat_events : has
    chat_sessions {
        long project_id
        long user_id
    }
    chat_messages {
        long id
        string role
        text content
        int tokens_used
    }
    chat_events {
        long id
        string type
        int sequence_order
        string file_path
        text content
        string saga_id
        string status
    }
    usage_logs {
        long user_id
        date date
        int tokens_used
    }
```

`user_id` in workspace and intelligence tables is a plain number, not a foreign key, because users live in another database. The pgvector extension is available but no code uses vectors yet.

### 7.2 Redis

Redis has one job: **the preview routing table**.

| Item | Value |
|---|---|
| Key | `route:project-42.previews.snapcart.dev` |
| Value | `10.0.3.17:5173` (pod IP and port) |
| TTL | 6 hours, refreshed on each deploy call |
| Writer | `workspace-service` (`StringRedisTemplate`) |
| Reader | `lovable-me-proxy` (`ioredis`) |

```mermaid
flowchart LR
    ws["workspace-service"] -->|"SET route:host ip:5173 EX 21600"| r[("Redis")]
    p["lovable-me-proxy"] -->|"GET route:host"| r
```

Redis runs as a single replica with a 2Gi volume behind a headless Service. It is not used for sessions or caching.

Inspect it:

```bash
kubectl exec -it redis-0 -n lovable-core -- redis-cli
> KEYS route:*
> GET route:project-42.previews.snapcart.dev
> TTL route:project-42.previews.snapcart.dev
```

### 7.3 Kafka

Single broker that is also the KRaft controller.

| Topic | Producer | Consumer (group) | Payload |
|---|---|---|---|
| `file-storage-request-event` | intelligence | workspace (`workspace-group`) | projectId, sagaId, filePath, content, userId |
| `file-store-responses` | workspace | intelligence (`intelligence-group`) | sagaId, success, errorMessage, projectId |

| Listener | Port | Use |
|---|---|---|
| `PLAINTEXT` | 9092 | In-cluster clients (`kafka:9092`) |
| `CONTROLLER` | 29093 | KRaft quorum |
| `PLAINTEXT_HOST` | 29092 | Local access through port-forward |

### 7.4 MinIO

| Bucket | Layout | Purpose |
|---|---|---|
| `starter-projects` | `react-vite-tailwind-daisyui-starter/**` | Template for new projects |
| `projects` | `{projectId}/{path}` | Live project files |

**Both buckets and the template files must be created by hand.** Nothing in the code creates them. API on port 9000, web console on 9001.

---

## 8. Live preview system

### 8.1 The warm pool

`runner-pool` is a Deployment of idle pods, so a preview does not wait for scheduling or image pulls. Each pod has two containers sharing an `emptyDir` at `/app`:

```mermaid
flowchart LR
    subgraph pod["runner pod"]
        r["runner<br/>node:20-alpine<br/>npm run dev :5173"]
        s["syncer<br/>minio/mc<br/>mc mirror --watch"]
        v[("emptyDir /app")]
        s -->|writes| v
        r -->|reads| v
    end
    m[("MinIO projects/id/")] --> s
```

### 8.2 Claiming a pod

The Deployment selects `app=runner,status=idle`. Relabelling a pod to `status=busy` removes it from the selector, so Kubernetes **immediately creates a replacement**.

```mermaid
flowchart TB
    start["POST /projects/{id}/deploy"] --> q{"Running pod with<br/>project-id and status=busy?"}
    q -->|yes| reg["Refresh Redis route"]
    q -->|no| idle{"Idle pod available?"}
    idle -->|no| fail["Error: scale up runner-pool"]
    idle -->|yes| label["Relabel: status=busy, project-id=id"]
    label --> sync["syncer: initial mc mirror"]
    sync --> watch["syncer: mc mirror --watch (background)"]
    watch --> dev["runner: npm install, npm run dev (background)"]
    dev --> reg
    reg --> url["Return https://project-id.previews.snapcart.dev"]
    sync -.error.-> del["Delete pod"]
```

The commands run through the Kubernetes `exec` API. Later AI edits land in MinIO, the watcher copies them into `/app`, and Vite hot-reloads the browser.

The URL is returned before `npm install` finishes, so expect a 502 for a short while on first open.

### 8.3 Serving preview traffic

```mermaid
sequenceDiagram
    actor U as Browser
    participant I as Ingress
    participant P as lovable-me-proxy
    participant R as Redis
    participant V as Vite pod

    U->>I: GET https://project-42.previews.snapcart.dev/
    I->>P: Forward, Host header kept
    P->>R: GET route:project-42.previews.snapcart.dev
    alt no route
        P-->>U: 404 Preview not found or spinning up
    else route found
        P->>V: Forward to podIP:5173
        alt pod not answering
            P-->>U: 502 unavailable or starting
        else
            V-->>U: App
        end
    end
    U->>P: WebSocket upgrade (hot reload)
    P->>V: Proxied WebSocket
```

Proxy details (`k8s/proxy/index.js`): `http-proxy` with `ws`, `xfwd` and `changeOrigin` enabled; Redis reconnects with backoff capped at 2 seconds; a target without a port defaults to 5173.

Build and publish it (it is the one component with a Dockerfile, and no pipeline builds it):

```bash
cd k8s/proxy
docker build -t <your-registry>/lovable-me-proxy:latest .
docker push <your-registry>/lovable-me-proxy:latest
```

### 8.4 Permissions to manage pods

```mermaid
flowchart LR
    sa["ServiceAccount<br/>workspace-service-account<br/>(lovable-core)"] --> rb["RoleBinding<br/>preview-manager-binding<br/>(lovable-previews)"]
    rb --> role["Role preview-manager-role<br/>pods, pods/exec, pods/log, pods/status"]
```

The role is scoped to `lovable-previews`, so `workspace-service` cannot touch core pods.

### 8.5 Lifecycle

The Redis route expires after 6 hours, but **nothing deletes busy pods**. Clean them up manually or with a CronJob:

```bash
kubectl delete pod -n lovable-previews -l status=busy
```

---

## 9. Networking

### 9.1 Hostnames

| Host | Backend Service |
|---|---|
| `lovable.snapcart.dev` | `lovable-frontend:80` |
| `api.snapcart.dev` | `api-gateway-stable` (GitOps) or `api-gateway` (base manifests) |
| `*.previews.snapcart.dev` | `lovable-me-proxy:80` |

### 9.2 Ingress option A: AWS ALB (current GitOps setup)

```mermaid
flowchart LR
    u(["User"]) --> r53["DNS records<br/>managed by external-dns"]
    r53 --> alb["AWS ALB<br/>internet-facing<br/>ACM certificate, 80 to 443"]
    alb -->|"target-type: ip"| pods["Pod IPs"]
```

| Annotation | Effect |
|---|---|
| `alb.ingress.kubernetes.io/scheme: internet-facing` | Public load balancer |
| `alb.ingress.kubernetes.io/target-type: ip` | Sends straight to pod IPs |
| `alb.ingress.kubernetes.io/listen-ports` | HTTP 80 and HTTPS 443 |
| `alb.ingress.kubernetes.io/certificate-arn` | ACM certificate |
| `alb.ingress.kubernetes.io/ssl-redirect: "443"` | Force HTTPS |
| `external-dns.alpha.kubernetes.io/hostname` | Create DNS records |

Needs the AWS Load Balancer Controller and external-dns. The ACM certificate must cover `*.previews.snapcart.dev` as well as the two fixed hosts.

The `api` rule uses port `use-annotation`: Argo Rollouts writes the weighted stable/canary split into the ALB.

Chat responses are long-lived streams. The ALB idle timeout defaults to 60 seconds; raise it:

```yaml
alb.ingress.kubernetes.io/load-balancer-attributes: idle_timeout.timeout_seconds=3600
```

### 9.3 Ingress option B: nginx + cert-manager

In `k8s/infra/ingress.yaml` (currently commented out; uncomment to use).

```mermaid
flowchart LR
    u(["User"]) --> lb["LoadBalancer IP<br/>(cloud LB, or MetalLB on kind)"]
    lb --> ng["ingress-nginx"]
    ng --> svc["frontend / gateway / proxy"]
    cm["cert-manager<br/>ClusterIssuer letsencrypt-prod"] -.TLS secret.-> ng
```

- `proxy-read-timeout` and `proxy-send-timeout` of 3600 keep streams and WebSockets open.
- The issuer uses an HTTP-01 challenge, which **cannot issue wildcard certificates**. Preview HTTPS needs a DNS-01 solver.
- `local-ingress.yaml` is the HTTP-only variant using `*.localdev.me`.
- `metallb-config.yaml` hands out `172.18.255.200-250` on a kind network.

### 9.4 Services and in-cluster DNS

| Type | Used by | Behaviour |
|---|---|---|
| ClusterIP | app services, proxy, frontend, MinIO | One virtual IP, load balanced |
| Headless (`clusterIP: None`) | pgvector, Redis, Kafka | DNS returns pod IPs; stable names like `redis-0.redis...` |

### 9.5 Network policies

```mermaid
flowchart LR
    ing["ingress-nginx ns"] -->|allowed| front["gateway, proxy, frontend"]
    core["lovable-core pods"] -->|allowed| core2["lovable-core pods"]
    prev["runner pods"] -->|"9000 only"| minio["MinIO"]
    proxy["lovable-me-proxy"] -->|"5173 only"| prev
    prev -->|DNS| kube["kube-system"]
    prev -->|"public internet (npm)"| net(["Internet"])
    prev -.blocked.-> priv["Private IP ranges"]
```

| Policy | Namespace | Rule |
|---|---|---|
| `allow-internal-only` | core | Ingress only from the same namespace |
| `allow-previews-to-minio` | core | Previews may reach MinIO on 9000 |
| `allow-nginx-ingress` | core | `ingress-nginx` may reach gateway, proxy, frontend |
| `strict-preview-sandbox` | previews | In: proxy on 5173. Out: DNS, MinIO, public internet |

Policies only work if the CNI enforces them. With ALB or Prometheus, add rules allowing the VPC subnets and the `monitoring` namespace before enforcing.

---

## 10. Kubernetes inventory

### 10.1 Namespaces

| Namespace | Contents |
|---|---|
| `lovable-core` | All platform services and data stores |
| `lovable-previews` | Runner pods only |
| `argocd` | ArgoCD |
| `argo-rollouts` | Rollouts controller |
| `monitoring` | kube-prometheus-stack |

### 10.2 Application workloads

| Workload | Kind (GitOps) | Replicas | CPU req / limit | Memory req / limit |
|---|---|---|---|---|
| api-gateway | Rollout (canary) | 3 to 10 (HPA) | 80m / 250m | 200Mi / 250Mi |
| account-service | Rollout (blue-green) | 1 | 100m / 250m | 240Mi / 380Mi |
| workspace-service | Deployment | 1 | 80m / 250m | 256Mi / 512Mi |
| intelligence-service | Deployment | 1 | 150m / 200m | 250Mi / 480Mi |
| config-service | Deployment | 1 | 100m / 250m | 192Mi / 384Mi |
| lovable-me-proxy | Deployment | 1 | 50m / 250m | 252Mi / 512Mi |
| lovable-frontend | Deployment | 1 | 50m / 150m | 128Mi / 200Mi |
| runner-pool: runner | Deployment | 2 | 80m / 450m | 312Mi / 600Mi |
| runner-pool: syncer | (same pod) | | 60m / 200m | 128Mi / 256Mi |

### 10.3 Stateful workloads

| StatefulSet | Image | Volume | CPU req / limit | Memory req / limit |
|---|---|---|---|---|
| pgvector | `pgvector/pgvector:pg16` | 100Mi | 100m / 250m | 256Mi / 350Mi |
| redis | `redis:7-alpine` | 2Gi | 100m / 250m | 128Mi / 150Mi |
| kafka | `confluentinc/confluent-local:7.5.0` | 150Mi | 250m / 800m | 550Mi / 1Gi |
| minio | `minio/minio:latest` | 100Mi | 50m / 50m | 300Mi / 350Mi |

These sizes suit a demo. EBS `gp2` rounds small claims up to 1Gi.

### 10.4 Health probes

| Service | Path | Startup allowance |
|---|---|---|
| gateway | `/actuator/health` | readiness after 90s |
| account | `/account/actuator/health` | up to 300s |
| workspace | `/workspace/actuator/health` | up to 300s |
| intelligence | `/intelligence/actuator/health` | up to 300s |
| config | `/actuator/health` | readiness after 90s |

---

## 11. CI/CD pipelines

There are **two pipelines in the repo**. Use one; running both means two systems changing the same workloads, and ArgoCD self-heal will undo `kubectl set image`.

### 11.1 Jenkins to GitOps to ArgoCD (primary)

```mermaid
flowchart LR
    dev["git push"] --> j["Jenkins<br/>agent: kubernetes"]
    j --> lib["Install common-lib"]
    lib --> build["Maven build"]
    build --> jib["Jib push<br/>:BUILD_NUMBER and :latest"]
    jib --> hub[("Docker Hub")]
    jib --> bump["sed newTag in<br/>lovable-gitops kustomization"]
    bump --> git[("lovable-gitops")]
    git --> argo["ArgoCD auto-sync<br/>prune + self-heal"]
    argo --> k8s["Cluster"]
    hub --> k8s
```

Stages (`<service>/Jenkinsfile`, 30 minute timeout, no concurrent builds):

1. Checkout `main`
2. Make Maven wrappers executable
3. Print tool versions
4. Build and install `common-lib`
5. Build the service (tests skipped)
6. Build and push the image with Jib (no Docker daemon needed)
7. Update `backend/<service>/kustomization.yaml` in the GitOps repo and push

Jenkins credentials required: `github-creds`, `dockerhub-creds`, `gitops-creds`.

The upper half of each Jenkinsfile is a commented-out earlier version with SonarQube, Trivy and dependency scanning; the active pipeline has none of those.

### 11.2 ArgoCD app of apps

```mermaid
flowchart TB
    root["lovable-root<br/>path: argocd"] --> inf["lovable-infrastructure<br/>namespaces, configmap, ingress,<br/>network policies, runner pool"]
    root --> st["lovable-stateful<br/>postgres, redis, kafka, minio"]
    root --> be["lovable-backend<br/>5 services"]
    root --> fe["lovable-frontend"]
    root --> px["lovable-proxy"]
```

All use `automated: {prune: true, selfHeal: true}`: Git is the truth, and manual cluster edits are reverted.

### 11.3 api-gateway: canary release

```mermaid
flowchart LR
    a["New image"] --> b["10%"] --> c["pause 30s<br/>analysis"] --> d["25%"] --> e["pause 30s<br/>analysis"] --> f["50%"] --> g["pause 30s<br/>analysis"] --> h["100%"]
    c -.fail.-> x["Abort, back to stable"]
    e -.fail.-> x
    g -.fail.-> x
```

The `api-gateway-error-rate` analysis queries Prometheus every 30s, 4 times: share of 5xx responses in `lovable-core` must stay below 5%.

### 11.4 account-service: blue-green release

```mermaid
flowchart LR
    new["New version (green)"] --> prev["account-service-preview"]
    old["Current version (blue)"] --> act["account-service"]
    prev -->|"manual promote"| act
    act -.->|"after 30s"| down["Scale down blue"]
```

`autoPromotionEnabled: false`, so **someone must promote each release**:

```bash
kubectl port-forward svc/account-service-preview 8081:80 -n lovable-core
curl http://localhost:8081/account/actuator/health
kubectl argo rollouts promote account-service -n lovable-core
```

### 11.5 GitHub Actions to GKE (alternative)

| Workflow | Branch | Paths |
|---|---|---|
| `deploy-api-gateway.yaml` | `main` | its own folder |
| `deploy-account-service.yaml` | `main` | service + `common-lib` |
| `deploy-intelligence-service.yaml` | `main` | service + `common-lib` |
| `depoly-workspace-service.yaml` | `main` | service + `common-lib` |
| `deploy-config-service.yaml` | `master` | its own folder (does not fire, the branch is `main`) |

Each builds with Jib (tag = commit SHA), authenticates to Google Cloud with Workload Identity Federation, then runs `kubectl set image` and `kubectl rollout status`.

Repository secrets: `DOCKERHUB_USERNAME`, `DOCKERHUB_TOKEN`, `GCP_WORKLOAD_IDENTITY_PROVIDER`, `GCP_SERVICE_ACCOUNT`, `GCP_CLUSTER`, `GCP_ZONE`.

---

## 12. Deployment, step by step

```mermaid
flowchart TB
    s1["1. Cluster + CLI tools"] --> s2["2. Add-ons"] --> s3["3. Namespaces + secrets"]
    s3 --> s4["4. Images"] --> s5["5. Data stores"] --> s6["6. MinIO buckets"]
    s6 --> s7["7. config-service"] --> s8["8. Services"] --> s9["9. Proxy, frontend, runners"]
    s9 --> s10["10. Ingress + DNS"] --> s11["11. Stripe webhook"] --> s12["12. Verify"]
```

### Step 1: Cluster and tools

You need `kubectl`, `helm`, JDK 21, Docker (for the proxy), and a cluster (EKS, GKE or kind) with a default or `gp2` StorageClass. Budget at least 4 vCPU and 8 GB RAM.

### Step 2: Cluster add-ons

```bash
# ArgoCD
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

# Argo Rollouts
kubectl create namespace argo-rollouts
kubectl apply -n argo-rollouts -f https://github.com/argoproj/argo-rollouts/releases/latest/download/install.yaml

# Prometheus + Grafana (provides the ServiceMonitor CRD)
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
helm install monitoring prometheus-community/kube-prometheus-stack -n monitoring --create-namespace
```

Also install, depending on the ingress choice:

- **ALB:** AWS Load Balancer Controller, external-dns, an ACM certificate, metrics-server (for the HPA), EBS CSI driver.
- **nginx:** ingress-nginx and cert-manager (plus MetalLB on kind).

### Step 3: Namespaces and secrets

```bash
kubectl apply -f k8s/infra/namespaces.yaml
```

Put the keys from [5.3](#53-secrets) in a local `.env` file (keep it out of Git):

```bash
kubectl create secret generic app-secrets --from-env-file=.env -n lovable-core
kubectl create secret generic app-secrets --from-env-file=.env -n lovable-previews
```

### Step 4: Build and push images

```bash
cd common-lib && ./mvnw clean install -DskipTests && cd ..

for s in config-service api-gateway account-service workspace-service intelligence-service; do
  (cd $s && ./mvnw compile jib:build -Djib.to.image=docker.io/<you>/lovable-$s:v1)
done
```

Build the proxy as in [8.3](#83-serving-preview-traffic), then update image names and tags in the manifests.

### Step 5: Data stores

```bash
kubectl apply -f k8s/stateful/
kubectl get pods -n lovable-core -w     # wait for pgvector-0, redis-0, kafka-0, minio-0
kubectl exec -it pgvector-0 -n lovable-core -- psql -U postgres -c '\l'
```

You should see `account_db`, `workspace_db` and `intelligence_db`.

### Step 6: MinIO buckets and starter template

```bash
kubectl port-forward svc/minio 9000:9000 -n lovable-core
# in a second terminal
mc alias set lv http://localhost:9000 <MINIO_ROOT_USER> <MINIO_ROOT_PASSWORD>
mc mb lv/projects
mc mb lv/starter-projects
mc cp --recursive ./my-vite-starter/ lv/starter-projects/react-vite-tailwind-daisyui-starter/
```

`my-vite-starter` is a Vite + React + Tailwind + daisyUI app without `node_modules`. It is not included here.

### Step 7: config-service first

```bash
kubectl apply -f k8s/services/config-service.yaml
kubectl rollout status deployment/config-service -n lovable-core
kubectl port-forward svc/config-service 8888:8888 -n lovable-core
curl -s -o /dev/null -w '%{http_code}\n' http://localhost:8888/account-service/k8s   # expect 200
```

### Step 8: Business services and gateway

```bash
kubectl apply -f k8s/services/account-service.yaml
kubectl apply -f k8s/services/workspace-service.yaml     # includes ServiceAccount and RBAC
kubectl apply -f k8s/services/intelligence-service.yaml
kubectl apply -f k8s/services/api-gateway.yaml
```

Check the image in `api-gateway.yaml` first: it points at a different Docker Hub account from the others.

### Step 9: Proxy, frontend and runners

```bash
kubectl apply -f k8s/proxy/proxy-deployment.yaml
kubectl apply -f k8s/services/frontend.yaml
kubectl apply -f k8s/infra/runner-pool.yaml
kubectl apply -f k8s/infra/core-network-policies.yaml
kubectl apply -f k8s/infra/preview-network-policies.yaml
```

### Step 10: Ingress and DNS

Uncomment and apply `k8s/infra/ingress.yaml` (nginx) or `local-ingress.yaml`, or use the ALB ingress from the GitOps repo. Then point these records at the load balancer:

```
lovable.snapcart.dev     -> load balancer
api.snapcart.dev         -> load balancer
*.previews.snapcart.dev  -> load balancer
```

### Step 11: Stripe

Create two recurring prices, put their IDs in `DataSeeder.java` before the first start (or update the `plan` table), and register the webhook URL from [6.4](#64-billing).

### Step 12: Verify end to end

```bash
BASE=https://api.snapcart.dev/api/v1

TOKEN=$(curl -s -X POST $BASE/account/auth/signup -H 'Content-Type: application/json' \
  -d '{"username":"me@example.com","name":"Me","password":"change-me-please"}' | jq -r .token)

curl -s -X POST $BASE/workspace/projects -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json' -d '{"name":"demo"}'

curl -N -X POST $BASE/intelligence/chat/stream -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json' -d '{"projectId":1,"message":"Build a todo app"}'

curl -s -X POST $BASE/workspace/projects/1/deploy -H "Authorization: Bearer $TOKEN"
```

### GitOps alternative to steps 5 and 7 to 10

After steps 1 to 4 and with secrets in place:

```bash
git clone <lovable-gitops> && cd lovable-gitops
kubectl apply -f argocd/root.yaml
kubectl get applications -n argocd
kubectl port-forward svc/argocd-server -n argocd 8087:443
```

Fix the items marked GitOps in [Known issues](#17-known-issues) first.

---

## 13. Running locally

| Dependency | Address expected by the default profile |
|---|---|
| PostgreSQL | `localhost:5432`, databases `lovable-account-db`, `lovable-workspace-db`, `lovable-intelligence-db` |
| Redis | `localhost:6379` |
| Kafka | `localhost:29092` |
| MinIO | `localhost:9000` |

Start in this order, each in its own terminal:

```bash
cd common-lib && ./mvnw clean install -DskipTests
cd config-service && ./mvnw spring-boot:run          # :8888
cd discovery-service && ./mvnw spring-boot:run       # :8761
cd account-service && ./mvnw spring-boot:run         # :9050
cd workspace-service && ./mvnw spring-boot:run       # :9020
GEMINI_API_KEY=<openrouter-key> sh -c 'cd intelligence-service && ./mvnw spring-boot:run'   # :9030
cd api-gateway && ./mvnw spring-boot:run             # :8080
```

The variable is named `GEMINI_API_KEY` but holds an OpenRouter key.

Previews locally need a cluster in your kubeconfig with namespace `shuttle-apps` and a runner pool in it, plus the proxy on port 8090:

```bash
cd k8s/proxy && npm install && PORT=8090 node index.js
```

The pod IPs stored in Redis are usually unreachable from your laptop, so full preview testing is easiest in-cluster.

---

## 14. Observability

```mermaid
flowchart LR
    s["Spring services<br/>/actuator/prometheus"] --> sm["ServiceMonitor<br/>every 15s"] --> p["Prometheus"]
    p --> g["Grafana"]
    p --> a["Argo Rollouts analysis"]
```

```bash
kubectl port-forward -n monitoring svc/monitoring-grafana 8086:80
kubectl port-forward -n monitoring svc/monitoring-kube-prometheus-prometheus 9090:9090
kubectl get secret monitoring-grafana -n monitoring -o jsonpath='{.data.admin-password}' | base64 -d
```

Logs:

```bash
kubectl logs -f deploy/intelligence-service -n lovable-core
kubectl logs -f deploy/lovable-me-proxy -n lovable-core
kubectl exec <runner-pod> -c runner -n lovable-previews -- cat /app/dev.log
kubectl exec <runner-pod> -c syncer -n lovable-previews -- cat /app/sync.log
```

---

## 15. Operations runbook

| Symptom | Likely cause | Check or fix |
|---|---|---|
| Services crash on startup | config-service not ready or Git auth failed | `kubectl logs deploy/config-service -n lovable-core` |
| `password authentication failed` | Secret changed after the volume was initialised | Alter the DB user, or delete the PVC (**destroys data**) |
| Project creation fails | Buckets or template missing | Step 6 |
| `No idle runners available` | Pool exhausted | `kubectl scale deploy/runner-pool --replicas=5 -n lovable-previews` |
| Preview 404 | No route or TTL expired | Call deploy again; check `route:*` in Redis |
| Preview 502 | Vite still installing or crashed | Read `/app/dev.log` |
| Files stay `PENDING` | Kafka or workspace consumer problem | Check consumer lag and workspace logs |
| Chat stream cuts off | Load balancer idle timeout | [9.2](#92-ingress-option-a-aws-alb-current-gitops-setup) |
| 401 on everything | `JWT_SECRET` differs or token expired | Compare secrets, log in again |

Scaling notes: the Java services are stateless and can scale horizontally. Kafka topics have few partitions, so add partitions before adding consumers. The four data stores are single replicas with no backups.

Rollback:

```bash
# GitOps: revert the tag-bump commit in lovable-gitops, ArgoCD applies it
kubectl argo rollouts undo account-service -n lovable-core
kubectl argo rollouts abort api-gateway -n lovable-core
# Without GitOps
kubectl rollout undo deployment/<name> -n lovable-core
```

---

## 16. API reference

Prefix every path with `/api/v1`. All need `Authorization: Bearer <token>` unless noted.

### Account

| Method | Path | Body | Notes |
|---|---|---|---|
| POST | `/account/auth/signup` | `username` (email), `name`, `password` | public |
| POST | `/account/auth/login` | `username`, `password` | public |
| GET | `/account/api/me/subscription` | | |
| POST | `/account/api/payments/checkout` | `planId` | returns `checkoutUrl` |
| POST | `/account/api/payments/portal` | | returns `portalUrl` |
| POST | `/account/webhooks/payment` | Stripe event | public, signature checked |

### Workspace

| Method | Path | Body |
|---|---|---|
| GET, POST | `/workspace/projects` | `name` (POST) |
| GET, PATCH, DELETE | `/workspace/projects/{id}` | `name` (PATCH) |
| POST | `/workspace/projects/{id}/deploy` | |
| GET | `/workspace/projects/{id}/files` | |
| GET | `/workspace/projects/{id}/files/content?path=` | |
| GET, POST | `/workspace/projects/{id}/members` | `username`, `role` (POST) |
| PATCH, DELETE | `/workspace/projects/{id}/members/{userId}` | `role` (PATCH) |

### Intelligence

| Method | Path | Body |
|---|---|---|
| POST | `/intelligence/chat/stream` | `message`, `projectId` (SSE response) |
| GET | `/intelligence/chat/projects/{projectId}` | |

Errors share one shape: `status`, `message`, `timestamp`, and `errors[]` for validation failures.

---

## 17. Known issues

Found by reading the code and manifests; not reproduced against a running cluster, except where noted.

**Deployment (GitOps)**

| Issue | Effect | Fix |
|---|---|---|
| `proxy/kustomization.yaml` ends with an empty `-` item (confirmed: `kubectl kustomize proxy` fails) | `lovable-proxy` app cannot sync | Remove the empty line |
| `PREVIEW_DOMAIN` is `.previews.snapcart.dev` | URLs become `project-1..previews...` | Remove the leading dot |
| ServiceMonitors scrape `/actuator/prometheus` | 404 for services with a context path | Use `/account/actuator/prometheus` and so on |
| `api-gateway-stable` Service has no labels | Gateway not scraped | Add label `app: api-gateway` to the Service |
| Canary query covers the whole namespace | Does not isolate the new version | Filter by canary pods |
| HPA and ArgoCD self-heal both set gateway replicas | Replica count may flap | Remove `replicas` or add `ignoreDifferences` |

**Application**

| Issue | Effect |
|---|---|
| Daily token and project limit checks are commented out | Plan limits are not enforced |
| Users without a subscription have no plan object | Re-enabling the checks would throw for free users |
| Kafka messages are sent before chat events are saved | A fast reply can miss its event, leaving it `PENDING` |
| Chat finalisation assumes token usage is present | Fails if the provider omits usage |
| Busy runner pods are never reclaimed | Cluster capacity leaks |
| No automated tests beyond context-load stubs | Pipelines skip tests |

**Repository housekeeping:** `common-lib/bin/` is a stale copy, `untitled/` is a stray IDE project, and `discovery-service/jenkinsfile` is empty.
