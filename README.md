# Complete Backend Microservice Architecture Summary

---

## High Level Architecture Overview

```
┌─────────────────────────────────────────────────────────────────────────┐
│                        CLIENT LAYER                                      │
│                                                                          │
│         Angular SPA (S3 + CloudFront + Route 53)                        │
│         HTTP Interceptor attaches JWT to every request                  │
└─────────────────────────────┬───────────────────────────────────────────┘
                              │ HTTPS
                              ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                        ENTRY LAYER                                       │
│                                                                          │
│         AWS API Gateway                                                  │
│         - Single entry point for all requests                           │
│         - Rate limiting, throttling                                      │
│         - Routes to ALB                                                 │
└─────────────────────────────┬───────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                        AUTH LAYER                                        │
│                                                                          │
│         AWS Cognito                                                      │
│         - User authentication                                           │
│         - JWT token issuance and validation                             │
│         - Role based access control                                     │
└─────────────────────────────┬───────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                        LOAD BALANCING LAYER                              │
│                                                                          │
│         Application Load Balancer (ALB)                                 │
│         - Distributes traffic across microservices                      │
│         - Health checks                                                 │
│         - Path based routing (/users → User Service)                   │
└──────────────┬──────────────┬──────────────┬───────────────────────────┘
               │              │              │
               ▼              ▼              ▼
┌──────────────────────────────────────────────────────────────────────────┐
│                        MICROSERVICE LAYER                                 │
│                                                                           │
│   ┌─────────────┐   ┌─────────────┐   ┌─────────────┐  ┌─────────────┐ │
│   │   User      │   │   Order     │   │  Product    │  │  Payment    │ │
│   │   Service   │   │   Service   │   │  Service    │  │  Service    │ │
│   │             │   │             │   │             │  │             │ │
│   │ ECS/EKS/    │   │ ECS/EKS/    │   │ ECS/EKS/    │  │ ECS/EKS/    │ │
│   │ Lambda      │   │ Lambda      │   │ Lambda      │  │ Lambda      │ │
│   └──────┬──────┘   └──────┬──────┘   └──────┬──────┘  └──────┬──────┘ │
└──────────┼─────────────────┼─────────────────┼────────────────┼─────────┘
           │                 │                 │                │
           ▼                 ▼                 ▼                ▼
┌──────────────────────────────────────────────────────────────────────────┐
│                        SERVICE DISCOVERY                                  │
│                                                                           │
│         AWS Cloud Map                                                     │
│         - Services register themselves on startup                        │
│         - Other services discover each other by name                    │
│         - No hardcoded IPs or URLs between services                     │
└──────────────────────────────────────────────────────────────────────────┘
```

---

## Data Layer

```
┌─────────────────────────────────────────────────────────────────────────┐
│                          DATA LAYER                                      │
│                                                                          │
│  ┌──────────────────────┐      ┌──────────────────────────────────────┐ │
│  │  Relational Data     │      │        NoSQL Data                    │ │
│  │                      │      │                                      │ │
│  │  RDS / Aurora        │      │  DynamoDB                            │ │
│  │  - Structured data   │      │  - High speed lookups                │ │
│  │  - Transactions      │      │  - Session data                      │ │
│  │  - PostgreSQL        │      │  - Flexible schema                   │ │
│  │  - PL/pgSQL          │      │                                      │ │
│  │    Stored Procedures │      │                                      │ │
│  └──────────────────────┘      └──────────────────────────────────────┘ │
│                                                                          │
│  ┌──────────────────────┐      ┌──────────────────────────────────────┐ │
│  │  Caching             │      │        File Storage                  │ │
│  │                      │      │                                      │ │
│  │  ElastiCache (Redis) │      │  S3                                  │ │
│  │  Cache Aside Pattern │      │  - Images, documents                 │ │
│  │  - Check cache first │      │  - Static assets                     │ │
│  │  - On miss hit DB    │      │  - Angular SPA hosting               │ │
│  │  - Write to cache    │      │                                      │ │
│  │  - TTL + Invalidation│      │                                      │ │
│  └──────────────────────┘      └──────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## Configuration and Secrets Layer

```
┌─────────────────────────────────────────────────────────────────────────┐
│                   CONFIGURATION AND SECRETS LAYER                        │
│                                                                          │
│  ┌─────────────────────┐  ┌──────────────────┐  ┌─────────────────────┐ │
│  │  Configuration      │  │  Parameter Store │  │  Secrets Manager    │ │
│  │  Server             │  │                  │  │                     │ │
│  │  (AWS AppConfig)    │  │  - Non sensitive  │  │  - DB passwords     │ │
│  │                     │  │    key values    │  │  - API keys         │ │
│  │  - Feature flags    │  │  - App settings  │  │  - Certificates     │ │
│  │  - Dynamic runtime  │  │  - URLs          │  │  - Auto rotation    │ │
│  │    config changes   │  │  - Port numbers  │  │  - Encrypted        │ │
│  │  - No redeploy      │  │                  │  │                     │ │
│  │    needed           │  │                  │  │                     │ │
│  └─────────────────────┘  └──────────────────┘  └─────────────────────┘ │
│                                                                          │
│  Rule:                                                                   │
│  Non sensitive config → Parameter Store                                  │
│  Sensitive credentials → Secrets Manager                                 │
│  Runtime feature flags → AppConfig                                       │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## Messaging Layer

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         MESSAGING LAYER                                  │
│                                                                          │
│  ┌───────────────────────────────┐  ┌───────────────────────────────┐   │
│  │  SQS (Queue)                  │  │  SNS (Notifications)          │   │
│  │                               │  │                               │   │
│  │  - Async communication        │  │  - Fan out to multiple        │   │
│  │  - Decouples services         │  │    subscribers                │   │
│  │  - Guaranteed delivery        │  │  - Pub/Sub pattern            │   │
│  │  - One consumer per message   │  │  - One message → many queues  │   │
│  └───────────────────────────────┘  └───────────────────────────────┘   │
│                                                                          │
│  Example Flow:                                                           │
│  Order Service publishes "order placed" event to SNS                    │
│             │                                                            │
│             ├──► SQS Queue → Payment Service processes payment          │
│             ├──► SQS Queue → Inventory Service updates stock            │
│             └──► SQS Queue → Email Service sends confirmation           │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## Monitoring Layer

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         MONITORING LAYER                                 │
│                                                                          │
│  CloudWatch                                                              │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────────────┐  │
│  │  Logs           │  │  Metrics        │  │  Alarms                 │  │
│  │                 │  │                 │  │                         │  │
│  │  - App logs     │  │  - CPU usage    │  │  - Trigger on threshold │  │
│  │  - Error logs   │  │  - Memory       │  │  - Notify via SNS       │  │
│  │  - Access logs  │  │  - Latency      │  │  - Auto scaling         │  │
│  │  - Audit logs   │  │  - Error rates  │  │                         │  │
│  └─────────────────┘  └─────────────────┘  └─────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## Complete Request Flow End to End

```
1. USER ACTION
   User clicks "Place Order" in Angular app
          │
          ▼
2. HTTP INTERCEPTOR
   Interceptor attaches JWT token to request header
   POST /api/orders  Authorization: Bearer <JWT>
          │
          ▼
3. CLOUDFRONT + ROUTE 53
   DNS resolves, CloudFront routes to API Gateway
          │
          ▼
4. API GATEWAY
   - Validates request
   - Rate limits
   - Routes to ALB
          │
          ▼
5. AWS COGNITO
   - Validates JWT token
   - Confirms user identity and roles
          │
          ▼
6. ROUTE GUARD (Angular side already checked)
   ALB routes /api/orders → Order Service
          │
          ▼
7. ORDER SERVICE (ECS/EKS/Lambda)
   - Reads config from AppConfig / Parameter Store
   - Reads DB credentials from Secrets Manager
          │
          ├──► Check ElastiCache (Redis) for cached product data
          │         │
          │    Cache HIT → use cached data
          │    Cache MISS → query RDS/Aurora → write to cache
          │
          ├──► Write order to RDS/Aurora (PostgreSQL)
          │    PL/pgSQL stored procedure processes order logic
          │
          └──► Publish "order_placed" event to SNS
                    │
          ┌─────────┼──────────┐
          ▼         ▼          ▼
      SQS Queue  SQS Queue  SQS Queue
          │         │          │
          ▼         ▼          ▼
      Payment   Inventory   Email
      Service   Service     Service
   (processes) (updates    (sends
                 stock)   confirmation)
          │
          ▼
8. RESPONSE
   Order Service returns order confirmation
          │
          ▼
9. CLOUDWATCH
   Logs entire transaction, metrics updated
          │
          ▼
10. ANGULAR COMPONENT
    HTTP Interceptor receives response
    Service processes and transforms data
    Component displays confirmation to user
```

---

## Full Component Reference Table

| Component | AWS Service | Purpose |
|-----------|-------------|---------|
| **Frontend Hosting** | S3 + CloudFront | Hosts Angular SPA, CDN delivery |
| **DNS** | Route 53 | Domain routing |
| **Entry Point** | API Gateway | Single entry, rate limiting, routing |
| **Authentication** | AWS Cognito | JWT tokens, user auth, RBAC |
| **Load Balancing** | ALB | Distributes traffic to microservices |
| **Compute** | ECS / EKS / Lambda | Runs microservices |
| **Service Discovery** | AWS Cloud Map | Services find each other by name |
| **Relational DB** | RDS / Aurora (PostgreSQL) | Structured data, transactions |
| **NoSQL DB** | DynamoDB | Fast lookups, sessions, flexible schema |
| **Cache** | ElastiCache (Redis) | Cache Aside pattern, reduces DB load |
| **File Storage** | S3 | Images, documents, static assets |
| **Feature Flags** | AWS AppConfig | Dynamic runtime config, no redeploy |
| **Non Sensitive Config** | Parameter Store | URLs, ports, app settings |
| **Sensitive Secrets** | Secrets Manager | Passwords, API keys, auto rotation |
| **Async Messaging** | SQS | Decoupled async communication |
| **Event Fan Out** | SNS | Pub/Sub, one event to many consumers |
| **Monitoring** | CloudWatch | Logs, metrics, alarms |

---

## Angular Frontend Layer Reference

| Layer | Responsibility |
|-------|---------------|
| **Component** | Presentation — displays data, captures user events |
| **Service** | Business logic — API calls, data transformation, shared state |
| **Route Guard** | Security — auth and role checks before component loads |
| **HTTP Interceptor** | Cross cutting — attaches JWT, handles 401/403 globally |
| **NgRx** | State management — single source of truth for app state |
| **Environment Files** | Config — API Gateway URLs, no hardcoded values |
| **Lazy Loading** | Performance — loads feature modules only when needed |

---

### 📝 Key Architecture Principles Applied
- **Separation of Concerns** — each component has one clear responsibility
- **Security at every layer** — Cognito, Route Guards, JWT Interceptors, Secrets Manager
- **Performance** — ElastiCache reduces DB load, CloudFront reduces latency, Lazy Loading reduces bundle size
- **Scalability** — microservices scale independently, SQS/SNS decouples services
- **Resilience** — async messaging means services dont fail together
- **Maintainability** — centralized config, secrets, logging, and error handling 🚀
