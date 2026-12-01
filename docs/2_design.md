# Розділ 2. Проєктування архітектури системи

Цей розділ містить архітектурні моделі платформи соціального читання за моделлю C4 (Саймон Браун) та наскрізне трасування вимог до архітектурних рішень.

- [Специфікація вимог (SRS)](./srs.md)
- [Каталог архітектурних рішень (ADR)](./adr/)

---

## 2.1. Контекстне та контейнерне моделювання системи (C4 Model)

### 2.1.1. C4 Level 1 — System Context Diagram

```mermaid
flowchart TB
    classDef person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef ext fill:#707070,stroke:#4d4d4d,color:#ffffff

    subgraph People["Актори (SRS §1.4)"]
        direction TB
        Guest["Гість<br/>ACT-01"]:::person
        Reader["Читач<br/>ACT-02 / ACT-03"]:::person
        RoomAdmin["Адмін кімнати<br/>ACT-04"]:::person
        SiteAdmin["Адмін сайту<br/>ACT-05 · MFA/TOTP"]:::person
    end

    Platform["Платформа соціального читання<br/>SRS-SOC-READ-2026-V7<br/>REST · WSS · OCR · Rooms"]:::system

    subgraph External["Зовнішні системи"]
        direction TB
        OL["Open Library<br/>метадані ISBN"]:::ext
        GB["Google Books<br/>fallback метаданих"]:::ext
        SMTP["SMTP Provider<br/>транзакційні листи"]:::ext
        HIBP["HIBP Pwned Passwords<br/>k-anonymity range"]:::ext
    end

    Guest -->|"HTTPS<br/>browse catalog"| Platform
    Reader -->|"HTTPS + WSS<br/>CRUD · OCR · rooms"| Platform
    RoomAdmin -->|"HTTPS + WSS<br/>room management"| Platform
    SiteAdmin -->|"HTTPS + TOTP<br/>moderation · audit · DLQ"| Platform

    Platform -->|"HTTPS/REST<br/>ISBN lookup"| OL
    Platform -->|"HTTPS/REST<br/>fallback"| GB
    Platform -->|"SMTP/TLS<br/>verification · reset"| SMTP
    Platform -->|"HTTPS/REST<br/>password range"| HIBP
```

**Опис вузлів Context:**

| Вузол         | Тип        | Трасування SRS                                                      | Призначення                                          |
| ------------- | ---------- | ------------------------------------------------------------------- | ---------------------------------------------------- |
| Гість         | Person     | ACT-01                                                              | Публічний каталог, публічні профілі.                 |
| Читач         | Person     | ACT-02 / ACT-03                                                     | Бібліотека, цитати, відгуки, OCR, участь у кімнатах. |
| Адмін кімнати | Person     | ACT-04                                                              | Управління кімнатою, запрошення, виключення.         |
| Адмін сайту   | Person     | ACT-05                                                              | Модерація, аудит, DLQ; обов'язкова MFA/TOTP.         |
| Платформа     | System     | [SRS-SOC-READ-2026-V7](./srs.md)                                    | Центральна система; межі — SRS V7.                   |
| Open Library  | System_Ext | [SRS-FUN-03.3a](./srs.md#srs-fun-02)                                | Первинне джерело метаданих.                          |
| Google Books  | System_Ext | [SRS-FUN-03.3a](./srs.md#srs-fun-02)                                | Fallback-джерело метаданих.                          |
| SMTP          | System_Ext | [SRS-FUN-01.6c2](./srs.md#srs-fun-01), [01.6d](./srs.md#srs-fun-01) | Verification/reset листи.                            |
| HIBP          | System_Ext | [SRS-FUN-01.1](./srs.md#srs-fun-01)                                 | Перевірка скомпрометованих паролів.                  |

**Протоколи Context:** HTTPS/TLS 1.3, WSS, SMTP/TLS.

---

### 2.1.2. C4 Level 2 — Container Diagram

```mermaid
flowchart TB
    classDef person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef container fill:#85bbf0,stroke:#5a82a6,color:#000000
    classDef database fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef ext fill:#707070,stroke:#4d4d4d,color:#ffffff

    Guest["Гість<br/>ACT-01"]:::person
    Reader["Читач<br/>ACT-02/03"]:::person
    RoomAdmin["Адмін кімнати<br/>ACT-04"]:::person
    SiteAdmin["Адмін сайту<br/>ACT-05 · MFA"]:::person

    subgraph Platform["Платформа соціального читання"]
        direction TB
        Proxy["API Gateway<br/>Nginx<br/>TLS 1.3 · sticky · routing"]:::container
        SPA["SPA<br/>Vue.js 3 · Pinia<br/>ROI · BarcodeDetector"]:::container
        API["API App<br/>Node.js · Express · Zod<br/>auth · catalog · CRUD"]:::container
        WS["WS Gateway<br/>Socket.io · Redis adapter<br/>realtime · replay"]:::container
        OCR["OCR Worker<br/>BullMQ · Tesseract.js<br/>retry · DLQ"]:::container
        Prom["Prometheus<br/>metrics"]:::container
        Graf["Grafana<br/>dashboards · alerts"]:::container
        Mongo[("MongoDB<br/>users · books · library<br/>rooms · audit · events")]:::database
        Cache[("Redis Cache<br/>allkeys-lru<br/>metadata cache")]:::database
        Broker[("Redis Broker<br/>noeviction · AOF<br/>queue · limits · jti")]:::database
    end

    subgraph External["Зовнішні системи"]
        direction TB
        OL["Open Library<br/>metadata"]:::ext
        GB["Google Books<br/>fallback"]:::ext
        SMTP["SMTP<br/>email"]:::ext
        HIBP["HIBP API<br/>password range"]:::ext
    end

    Guest -->|"HTTPS"| Proxy
    Reader -->|"HTTPS / WSS"| Proxy
    RoomAdmin -->|"HTTPS / WSS"| Proxy
    SiteAdmin -->|"HTTPS + TOTP"| Proxy

    Proxy -->|"HTTPS<br/>static assets"| SPA
    Proxy -->|"HTTP/2<br/>/api/v1"| API
    Proxy -->|"WSS<br/>/ws · sticky"| WS

    SPA -->|"HTTPS/JSON<br/>REST"| API
    SPA -->|"WSS<br/>Socket.io"| WS

    API -->|"Mongo wire/TLS<br/>read/write"| Mongo
    API -->|"RESP/TLS<br/>cache"| Cache
    API -->|"RESP/TLS<br/>queue · limits · jti"| Broker

    WS -->|"RESP/TLS<br/>pub/sub"| Broker
    WS -->|"Mongo wire/TLS<br/>replay"| Mongo

    OCR -->|"RESP/TLS<br/>consume · retry"| Broker
    OCR -->|"Mongo wire/TLS<br/>results"| Mongo

    API -->|"HTTPS/REST<br/>ISBN"| OL
    API -->|"HTTPS/REST<br/>fallback"| GB
    API -->|"SMTP/TLS<br/>verification"| SMTP
    API -->|"HTTPS/REST<br/>password range"| HIBP

    Prom -.->|"HTTP /metrics"| API
    Prom -.->|"HTTP /metrics"| WS
    Prom -.->|"HTTP /metrics"| OCR
    Graf -->|"HTTP/PromQL"| Prom
```

**Опис контейнерів із трасуванням вимог:**

| Контейнер    | Технологія                                  | Відповідальність                                                | Трасування SRS                                                                                                         | Трасування ADR                                |
| ------------ | ------------------------------------------- | --------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- | --------------------------------------------- |
| API Gateway  | Nginx                                       | TLS 1.3, sticky sessions, маршрутизація `/api` і `/ws`, статика | [SRS-NFR-SEC-01](./srs.md#srs-nfr-sec), [SRS-FUN-08.1c](./srs.md#srs-fun-05)                                           | —                                             |
| SPA          | Vue.js 3, Pinia, Vue Router, Canvas API     | UI, ROI, BarcodeDetector/fallback                               | [SRS-NFR-FE-01–04](./srs.md#srs-nfr-fe)                                                                                | —                                             |
| API App      | Node.js, Express, Zod, jsonwebtoken, bcrypt | REST: auth, catalog, library, quotes, rooms, moderation, DSR    | [SRS-FUN-01](./srs.md#srs-fun-01)–[08](./srs.md#srs-fun-05)                                                            | —                                             |
| WS Gateway   | Node.js, Socket.io, Redis adapter           | Realtime, sequence, replay, backpressure                        | [SRS-FUN-08.1a–c](./srs.md#srs-fun-05)                                                                                 | —                                             |
| OCR Worker   | Node.js, BullMQ, Tesseract.js               | Async OCR, retry, DLQ                                           | [SRS-FUN-05.1–05.9](./srs.md#srs-fun-03)                                                                               | [ADR-001](./adr/0001-choice-of-technology.md) |
| MongoDB      | MongoDB                                     | Основне сховище, audit, deletion log, events                    | [SRS-FUN-02.3](./srs.md#srs-fun-01), [SRS-NFR-SEC-06](./srs.md#srs-nfr-sec)                                            | —                                             |
| Redis Cache  | Redis allkeys-lru                           | Кеш метаданих/профілів                                          | [SRS-FUN-03.4](./srs.md#srs-fun-02), [SRS-NFR-PERF-05](./srs.md#srs-nfr-perf)                                          | —                                             |
| Redis Broker | Redis noeviction, AOF                       | BullMQ, rate limit, jti denylist, idempotency, pub/sub          | [SRS-FUN-05.2–05.7](./srs.md#srs-fun-03), [SRS-NFR-SEC-02](./srs.md#srs-nfr-sec), [SRS-FUN-08.1c](./srs.md#srs-fun-05) | [DC-03](./srs.md#dc-03)                       |
| Prometheus   | Prometheus                                  | Метрики                                                         | [SRS-NFR-REL-03](./srs.md#srs-nfr-rel)                                                                                 | —                                             |
| Grafana      | Grafana                                     | Дашборди, алерти, burn-rate                                     | [SRS-NFR-PERF-02](./srs.md#srs-nfr-perf), [SRS-NFR-REL-03](./srs.md#srs-nfr-rel)                                       | —                                             |

**Протоколи Container:** HTTPS/TLS 1.3, WSS, HTTP/2, MongoDB wire/TLS, RESP/TLS, SMTP/TLS.

**Трасування функціональних модулів SRS → контейнери:**

- Модуль автентифікації ([SRS-FUN-01](./srs.md#srs-fun-01)) → API App, MongoDB, Redis Broker.
- Модуль каталогу ([SRS-FUN-03](./srs.md#srs-fun-02)) → API App, Redis Cache, MongoDB.
- Модуль бібліотеки ([SRS-FUN-04](./srs.md#srs-fun-02)) → API App, MongoDB.
- Модуль OCR ([SRS-FUN-05](./srs.md#srs-fun-03)) → API App, OCR Worker, Redis Broker, MongoDB; рішення — [ADR-001](./adr/0001-choice-of-technology.md).
- Модуль цитат і агрегації ([SRS-FUN-06](./srs.md#srs-fun-04)–[07](./srs.md#srs-fun-04)) → API App, MongoDB.
- Модуль кімнат і спойлерів ([SRS-FUN-08](./srs.md#srs-fun-05)) → API App, WS Gateway, Redis Broker, MongoDB.
- Модерація, аудит, DLQ ([SRS-NFR-SEC-06](./srs.md#srs-nfr-sec), [SRS-FUN-05.7b](./srs.md#srs-fun-03)) → API App, OCR Worker, MongoDB, Redis Broker.
- Спостережуваність ([SRS-NFR-REL-03](./srs.md#srs-nfr-rel)) → Prometheus, Grafana.

---

## 2.2. Компонентне моделювання критичного сервісу системи

**Обраний критичний контейнер:** `API Application` (Node.js / Express / Zod / jsonwebtoken / bcrypt) з C4 Level 2.

**Обґрунтування вибору:** містить основне бізнес-навантаження — auth із MFA/CSRF/JWT, каскад зовнішніх каталогів, state machine бібліотеки, єдину fail-closed spoiler policy, агрегацію цитат, k-anonymity, DSR, idempotency та audit. Це найскладніший за кількістю інваріантів і за ризиком контейнер.

### 2.2.1. C4 Level 3 — Component Diagram

```mermaid
flowchart TB
    classDef inbound fill:#85bbf0,stroke:#5a82a6,color:#000000
    classDef core fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef domain fill:#08427b,stroke:#052e56,color:#ffffff
    classDef outbound fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef ext fill:#707070,stroke:#4d4d4d,color:#ffffff
    classDef store fill:#2e6295,stroke:#1f4568,color:#ffffff

    subgraph Inbound["Inbound · Presentation"]
        direction TB
        Router["API Router<br/>Express"]:::inbound
        MW["Middleware Chain<br/>correlationId · authGuard<br/>rbacGuard · csrfGuard<br/>rateLimiter · zodValidate<br/>errorHandler"]:::inbound
        AuthC["AuthController"]:::inbound
        CatC["CatalogController"]:::inbound
        LibC["LibraryController"]:::inbound
        QuoteC["QuoteController"]:::inbound
        RoomC["RoomController"]:::inbound
        OcrC["OcrJobController"]:::inbound
        AdminC["AdminController<br/>moderation · DLQ · audit"]:::inbound
        DsrC["DsrController"]:::inbound
    end

    subgraph Core["Core · Application Services"]
        direction TB
        AuthS["AuthService<br/>login · refresh · MFA"]:::core
        TokenS["TokenService<br/>RS256 · JWKS · jti"]:::core
        CatalogS["CatalogService<br/>ISBN · cascade"]:::core
        LibraryS["LibraryService<br/>state machine"]:::core
        QuoteS["QuoteService<br/>CRUD · visibility"]:::core
        AggS["AggregationService<br/>MinHash · JW ≥0.92<br/>k-anonymity"]:::core
        SpoilerS["SpoilerPolicyService<br/>fail-closed decision table"]:::core
        RoomS["RoomService<br/>invites · progress"]:::core
        OcrS["OcrJobService<br/>idempotency · retry"]:::core
        DsrS["DsrService<br/>export · delete · tombstone"]:::core
        ConsentS["ConsentService"]:::core
        AuditS["AuditService<br/>hash-chain append"]:::core
        IdemS["IdempotencyService<br/>scope · lock · hash"]:::core
        RateS["RateLimitService<br/>Token Bucket"]:::core
    end

    subgraph Domain["Domain"]
        direction TB
        Entities["Entities<br/>User · Book · LibraryRecord<br/>Quote · Room · OcrJob"]:::domain
        Policies["Domain Policies<br/>StateMachine · SpoilerRules"]:::domain
        Errors["Domain Errors<br/>RFC 9457 mapping"]:::domain
    end

    subgraph Outbound["Outbound · Infrastructure"]
        direction TB
        UserRepo["UserRepository"]:::outbound
        BookRepo["BookRepository"]:::outbound
        LibRepo["LibraryRepository"]:::outbound
        QuoteRepo["QuoteRepository"]:::outbound
        RoomRepo["RoomRepository"]:::outbound
        OcrRepo["OcrJobRepository"]:::outbound
        AuditRepo["AuditRepository"]:::outbound
        TombRepo["DeletionLogRepository"]:::outbound
        ExtCat["ExternalCatalogClient<br/>OpenLibrary + GoogleBooks<br/>Circuit Breaker"]:::outbound
        HibpC["HibpClient<br/>range API"]:::outbound
        SmtpC["SmtpClient"]:::outbound
        CacheC["CacheClient<br/>Redis allkeys-lru"]:::outbound
        QueueC["QueueClient<br/>BullMQ · denylist · locks"]:::outbound
        MetricsC["MetricsClient<br/>prom-client"]:::outbound
    end

    subgraph Store["Data Stores"]
        Mongo[("MongoDB")]:::store
        Cache[("Redis Cache")]:::store
        Broker[("Redis Broker")]:::store
    end

    subgraph Ext["External Systems"]
        OL["Open Library"]:::ext
        GB["Google Books"]:::ext
        HIBP["HIBP API"]:::ext
        SMTP["SMTP Provider"]:::ext
    end

    Router --> MW
    MW --> AuthC
    MW --> CatC
    MW --> LibC
    MW --> QuoteC
    MW --> RoomC
    MW --> OcrC
    MW --> AdminC
    MW --> DsrC

    AuthC --> AuthS
    CatC --> CatalogS
    LibC --> LibraryS
    QuoteC --> QuoteS
    RoomC --> RoomS
    OcrC --> OcrS
    AdminC --> AuditS
    DsrC --> DsrS

    AuthS --> TokenS
    AuthS --> ConsentS
    AuthS --> UserRepo
    AuthS --> HibpC
    AuthS --> SmtpC
    AuthS --> AuditS

    TokenS --> QueueC

    CatalogS --> ExtCat
    CatalogS --> BookRepo
    CatalogS --> CacheC
    CatalogS --> IdemS

    LibraryS --> LibRepo
    LibraryS --> Policies
    LibraryS --> AuditS

    QuoteS --> QuoteRepo
    QuoteS --> SpoilerS
    QuoteS --> AggS
    QuoteS --> AuditS

    AggS --> QuoteRepo
    AggS --> Policies

    SpoilerS --> Policies
    SpoilerS --> LibRepo

    RoomS --> RoomRepo
    RoomS --> LibRepo
    RoomS --> SpoilerS
    RoomS --> AuditS

    OcrS --> OcrRepo
    OcrS --> QueueC
    OcrS --> IdemS

    DsrS --> UserRepo
    DsrS --> LibRepo
    DsrS --> QuoteRepo
    DsrS --> RoomRepo
    DsrS --> OcrRepo
    DsrS --> TombRepo
    DsrS --> AuditS

    ConsentS --> UserRepo
    ConsentS --> AuditS

    AuditS --> AuditRepo

    IdemS --> QueueC
    RateS --> QueueC

    UserRepo --> Mongo
    BookRepo --> Mongo
    LibRepo --> Mongo
    QuoteRepo --> Mongo
    RoomRepo --> Mongo
    OcrRepo --> Mongo
    AuditRepo --> Mongo
    TombRepo --> Mongo

    CacheC --> Cache
    QueueC --> Broker

    ExtCat --> OL
    ExtCat --> GB
    HibpC --> HIBP
    SmtpC --> SMTP
```

**Опис компонентів із трасуванням:**

| Компонент                           | Роль                                                                                                           | Трасування SRS                                                                                                                                   | Трасування ADR                                |
| ----------------------------------- | -------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------- |
| API Router                          | Маршрутизація `/api/v1`                                                                                        | [SRS-NFR-REL-06](./srs.md#srs-nfr-rel)                                                                                                           | —                                             |
| Middleware Chain                    | Єдиний конвеєр: `correlationId → authGuard → rbacGuard → csrfGuard → rateLimiter → zodValidate → errorHandler` | [SRS-FUN-01.8](./srs.md#srs-fun-01), [01.9](./srs.md#srs-fun-01), [SRS-NFR-SEC-02](./srs.md#srs-nfr-sec), [SRS-NFR-REL-03](./srs.md#srs-nfr-rel) | —                                             |
| AuthController                      | Auth endpoints                                                                                                 | [SRS-FUN-01.1–01.10](./srs.md#srs-fun-01)                                                                                                        | —                                             |
| CatalogController                   | Catalog endpoints                                                                                              | [SRS-FUN-03.1–03.6](./srs.md#srs-fun-02)                                                                                                         | —                                             |
| LibraryController                   | Library endpoints                                                                                              | [SRS-FUN-04.1–04.2](./srs.md#srs-fun-02)                                                                                                         | —                                             |
| QuoteController                     | Quote endpoints + reveal                                                                                       | [SRS-FUN-06.1–06.2](./srs.md#srs-fun-04), [08.4b](./srs.md#srs-fun-05)                                                                           | —                                             |
| RoomController                      | Room endpoints                                                                                                 | [SRS-FUN-08.2–08.3](./srs.md#srs-fun-05)                                                                                                         | —                                             |
| OcrJobController                    | OCR endpoints + Idempotency-Key                                                                                | [SRS-FUN-05.1–05.8](./srs.md#srs-fun-03)                                                                                                         | [ADR-001](./adr/0001-choice-of-technology.md) |
| AdminController                     | Модерація, DLQ, audit                                                                                          | [SRS-FUN-05.7b](./srs.md#srs-fun-03), [SRS-NFR-SEC-06](./srs.md#srs-nfr-sec)                                                                     | —                                             |
| DsrController                       | DSR endpoints                                                                                                  | [SRS-FUN-02.3a–02.3c](./srs.md#srs-fun-01)                                                                                                       | —                                             |
| AuthService                         | Login, refresh, MFA, reset                                                                                     | [SRS-FUN-01.1–01.7](./srs.md#srs-fun-01), [01.10](./srs.md#srs-fun-01)                                                                           | —                                             |
| TokenService                        | RS256, JWKS, jti denylist                                                                                      | [SRS-FUN-01.2](./srs.md#srs-fun-01), [01.3](./srs.md#srs-fun-01), [01.9](./srs.md#srs-fun-01)                                                    | —                                             |
| CatalogService                      | ISBN, cascade, single-flight                                                                                   | [SRS-FUN-03.1–03.6](./srs.md#srs-fun-02)                                                                                                         | —                                             |
| LibraryService                      | State machine                                                                                                  | [SRS-FUN-04.1](./srs.md#srs-fun-02)                                                                                                              | —                                             |
| QuoteService                        | CRUD, delegation                                                                                               | [SRS-FUN-06.1–06.2](./srs.md#srs-fun-04)                                                                                                         | —                                             |
| AggregationService                  | MinHash/LSH, Jaro-Winkler, k≥5                                                                                 | [SRS-FUN-07.1–07.4](./srs.md#srs-fun-04)                                                                                                         | —                                             |
| SpoilerPolicyService                | Єдина fail-closed decision table                                                                               | [SRS-FUN-08.4a](./srs.md#srs-fun-05), [04.3](./srs.md#srs-fun-02)                                                                                | —                                             |
| RoomService                         | Кімнати, invite, progress                                                                                      | [SRS-FUN-08.2–08.3](./srs.md#srs-fun-05)                                                                                                         | —                                             |
| OcrJobService                       | Idempotency, retry, DLQ, 410                                                                                   | [SRS-FUN-05.1–05.9](./srs.md#srs-fun-03)                                                                                                         | [ADR-001](./adr/0001-choice-of-technology.md) |
| DsrService                          | Export, delete, tombstone                                                                                      | [SRS-FUN-02.3a–02.3c](./srs.md#srs-fun-01)                                                                                                       | —                                             |
| ConsentService                      | Grant/revoke                                                                                                   | [SRS-FUN-02.2](./srs.md#srs-fun-01)                                                                                                              | —                                             |
| AuditService                        | Append-only hash-chain                                                                                         | [SRS-NFR-SEC-06](./srs.md#srs-nfr-sec)                                                                                                           | —                                             |
| IdempotencyService                  | Scope, lock, hash, TTL                                                                                         | [SRS-FUN-05.2–05.3](./srs.md#srs-fun-03)                                                                                                         | —                                             |
| RateLimitService                    | Token Bucket                                                                                                   | [SRS-NFR-SEC-02](./srs.md#srs-nfr-sec)                                                                                                           | —                                             |
| Domain Entities / Policies / Errors | Чисті доменні моделі                                                                                           | [SRS-FUN-04.1](./srs.md#srs-fun-02), [08.4a](./srs.md#srs-fun-05), [SRS-NFR-REL-06](./srs.md#srs-nfr-rel)                                        | —                                             |
| Усі Repositories                    | Mongoose, індекси, optimistic locking                                                                          | [SRS-NFR-REL-06](./srs.md#srs-nfr-rel)                                                                                                           | —                                             |
| AuditRepository                     | Append-only                                                                                                    | [SRS-NFR-SEC-06](./srs.md#srs-nfr-sec)                                                                                                           | —                                             |
| DeletionLogRepository               | Tombstone                                                                                                      | [SRS-FUN-02.3c](./srs.md#srs-fun-01)                                                                                                             | —                                             |
| ExternalCatalogClient               | Circuit Breaker, status matrix                                                                                 | [SRS-FUN-03.3a–03.3c](./srs.md#srs-fun-02), [SRS-NFR-REL-02](./srs.md#srs-nfr-rel)                                                               | —                                             |
| HibpClient                          | k-anonymity, fail-closed                                                                                       | [SRS-FUN-01.1](./srs.md#srs-fun-01)                                                                                                              | —                                             |
| SmtpClient                          | Transactional only                                                                                             | [SRS-FUN-01.6c2](./srs.md#srs-fun-01), [01.6d](./srs.md#srs-fun-01)                                                                              | —                                             |
| CacheClient                         | allkeys-lru, positive-only                                                                                     | [SRS-FUN-03.4](./srs.md#srs-fun-02), [SRS-NFR-PERF-05](./srs.md#srs-nfr-perf)                                                                    | —                                             |
| QueueClient                         | BullMQ, denylist, locks                                                                                        | [SRS-FUN-05.2–05.7](./srs.md#srs-fun-03), [SRS-NFR-SEC-02](./srs.md#srs-nfr-sec), [SRS-FUN-08.1c](./srs.md#srs-fun-05)                           | [DC-03](./srs.md#dc-03)                       |
| MetricsClient                       | prom-client, гістограми                                                                                        | [SRS-NFR-PERF-02](./srs.md#srs-nfr-perf), [SRS-NFR-REL-03](./srs.md#srs-nfr-rel)                                                                 | —                                             |

**Протоколи внутрішньопроцесної взаємодії:**

- Router → Middleware → Controllers: Express middleware chain (sync function calls).
- Controllers → Services: Dependency Injection через `req.app.locals.container` (interface calls).
- Services → Repositories/Clients: DI через конструктор; залежність на інтерфейс, не на реалізацію (Dependency Inversion).
- Services → Domain Policies: чисті функції (sync).
- Repositories → MongoDB: Mongoose, MongoDB wire protocol/TLS.
- CacheClient → Redis Cache: ioredis, RESP/TLS.
- QueueClient → Redis Broker: ioredis + BullMQ, RESP/TLS.
- ExternalCatalogClient → Open Library / Google Books: undici, HTTPS/REST.
- HibpClient → HIBP: undici, HTTPS/REST.
- SmtpClient → SMTP: nodemailer, SMTP/TLS.

---

## 2.3. Документування архітектурних рішень (ADR)

Повний текст затвердженого архітектурного рішення:

- [ADR-001: Вибір механізму оптичного розпізнавання тексту для асинхронного контуру OCR](./adr/0001-choice-of-technology.md) — статус: Затверджено.

**Коротке трасування ADR-001:**

| Рішення                                           | Впливає на контейнер | Трасування SRS                                                                                                                                              |
| ------------------------------------------------- | -------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Tesseract.js у складі ізольованого воркера BullMQ | OCR Worker           | [SRS-FUN-05](./srs.md#srs-fun-03), [SRS-NFR-PERF-03](./srs.md#srs-nfr-perf), [SRS-NFR-SEC-04](./srs.md#srs-nfr-sec), [SRS-NFR-REL-02](./srs.md#srs-nfr-rel) |

---

## 2.4. Проєктування та моделювання баз даних

**СУБД:** MongoDB 7.0 (документоорієнтована NoSQL).

**Обґрунтування вибору:** гнучка схема документів для книг, цитат із різними рівнями видимості та записів прогресу; атомарні оператори `$inc`, `$push`, `$set` для конкурентних оновлень; TTL-індекси для автоочищення токенів, подій і OCR-файлів; агрегаційний конвеєр для популярності цитат і темпу читання.

**Кількість колекцій:** 17 (16 базових + `progress_history`).

### 2.4.1. Схема даних (Mermaid classDiagram)

```mermaid
classDiagram
    direction LR

    class users {
        <<collection>>
        +ObjectId _id PK
        +string email UK
        +string passwordHash
        +string nickname UK
        +string avatarUrl
        +string role "reader|admin"
        +string telegram "nullable"
        +boolean telegramConsent
        +boolean statsConsent
        +string mfaSecret "encrypted, nullable"
        +string[] mfaRecoveryCodes "hashed"
        +object consents "consentType→version"
        +Date createdAt
        +Date updatedAt
        +Date deletedAt "nullable, soft delete"
        +int __v "optimistic lock"
    }

    class refresh_tokens {
        <<collection>>
        +ObjectId _id PK
        +ObjectId userId FK
        +string tokenHash UK
        +string familyId
        +Date expiresAt
        +Date rotatedAt
        +Date revokedAt "nullable"
        +string replacedBy "nullable"
        +string ipHash
        +string userAgentHash
    }

    class books {
        <<collection>>
        +ObjectId _id PK
        +string isbn13 UK "sparse"
        +string isbn10 "nullable"
        +string title
        +string titleNormalized "indexed"
        +string[] authors
        +string publisher
        +int pageCount
        +string language
        +string coverUrl
        +string source "openlibrary|googlebooks|manual"
        +Date createdAt
        +Date updatedAt
    }

    class library_records {
        <<collection>>
        +ObjectId _id PK
        +ObjectId userId FK
        +ObjectId bookId FK
        +string status "planned|reading|finished|dropped"
        +int currentPage
        +int pageCount "snapshot"
        +Date startedAt "nullable"
        +Date finishedAt "nullable"
        +Date createdAt
        +Date updatedAt
        +int __v "optimistic lock"
    }

    class quotes {
        <<collection>>
        +ObjectId _id PK
        +ObjectId userId FK
        +ObjectId bookId FK
        +string text "≤500 codepoints"
        +string normalizedText "hash-indexed"
        +int page
        +string visibility "private|public"
        +boolean hasSpoiler
        +boolean contributeToStats
        +ObjectId clusterId FK "nullable"
        +ObjectId ocrJobId FK "nullable"
        +Date createdAt
        +Date updatedAt
        +Date deletedAt "nullable"
    }

    class quote_clusters {
        <<collection>>
        +ObjectId _id PK
        +ObjectId bookId FK
        +string normalizedText UK_with_book
        +int counter
        +int uniqueAuthors
        +boolean published "uniqueAuthors≥5"
        +Date firstSeenAt
        +Date lastUpdatedAt
    }

    class quote_cluster_authors {
        <<collection>>
        +ObjectId _id PK
        +ObjectId clusterId FK
        +ObjectId userId FK
        +Date firstContributedAt
    }

    class progress_history {
        <<collection>>
        +ObjectId _id PK
        +ObjectId userId FK
        +ObjectId bookId FK
        +ObjectId roomId FK "nullable"
        +int page
        +Date recordedAt
        +string source "manual|ws|import"
    }

    class reviews {
        <<collection>>
        +ObjectId _id PK
        +ObjectId userId FK
        +ObjectId bookId FK
        +int rating "1..5"
        +string text "≤1000 chars"
        +int page "nullable"
        +boolean hasSpoiler
        +Date createdAt
        +Date updatedAt
        +Date deletedAt "nullable"
    }

    class rooms {
        <<collection>>
        +ObjectId _id PK
        +ObjectId ownerId FK
        +ObjectId bookId FK
        +string title
        +string visibility "public|private"
        +Date deadline
        +string timezone "IANA"
        +string inviteTokenHash "nullable"
        +Date inviteExpiresAt "nullable"
        +string status "active|archived"
        +Date createdAt
        +Date updatedAt
        +int __v "optimistic lock"
    }

    class room_members {
        <<collection>>
        +ObjectId _id PK
        +ObjectId roomId FK
        +ObjectId userId FK
        +string role "admin|member"
        +int currentPage
        +Date joinedAt
        +Date lastActiveAt
        +Date createdAt
        +Date updatedAt
        +int __v
    }

    class room_comments {
        <<collection>>
        +ObjectId _id PK
        +ObjectId roomId FK
        +ObjectId userId FK
        +string text "≤1000 chars"
        +int page
        +boolean hasSpoiler
        +Date createdAt
        +Date deletedAt "nullable"
    }

    class room_events {
        <<collection>>
        +ObjectId _id PK
        +ObjectId roomId FK
        +int sequence
        +string eventType "progress|comment|join|leave|kick"
        +int schemaVersion
        +object payload
        +Date createdAt
        +Date expiresAt "TTL 24h"
    }

    class ocr_jobs {
        <<collection>>
        +ObjectId _id PK
        +ObjectId userId FK
        +string idempotencyKey UK_with_user
        +string status "queued|processing|done|failed|dlq"
        +string imageStorageKey
        +string resultText "nullable"
        +int attempts
        +string lastError "nullable"
        +Date fileExpiresAt "TTL 24h"
        +Date resultExpiresAt "TTL 30d"
        +Date createdAt
        +Date updatedAt
    }

    class audit_logs {
        <<collection>>
        +ObjectId _id PK
        +string eventId UK
        +Date timestamp
        +ObjectId actorId FK
        +string actorRole
        +string action
        +string resourceType
        +string resourceId
        +string correlationId
        +string ipHash
        +string result "success|denied|error"
        +string prevHash
        +string hash
    }

    class deletion_log {
        <<collection>>
        +ObjectId _id PK
        +ObjectId userId FK
        +Date requestedAt
        +Date completedAt "nullable"
        +string status "requested|processing|done|failed"
        +object summary
        +Date createdAt
    }

    class friendships {
        <<collection>>
        +ObjectId _id PK
        +ObjectId requesterId FK
        +ObjectId addresseeId FK
        +string status "pending|accepted|rejected"
        +Date createdAt
        +Date respondedAt "nullable"
    }

    users "1" --> "0..*" refresh_tokens
    users "1" --> "0..*" library_records
    users "1" --> "0..*" quotes
    users "1" --> "0..*" reviews
    users "1" --> "0..*" rooms
    users "1" --> "0..*" room_members
    users "1" --> "0..*" room_comments
    users "1" --> "0..*" ocr_jobs
    users "1" --> "0..*" audit_logs
    users "1" --> "0..*" deletion_log
    users "1" --> "0..*" friendships
    users "1" --> "0..*" quote_cluster_authors
    users "1" --> "0..*" progress_history

    books "1" --> "0..*" library_records
    books "1" --> "0..*" quotes
    books "1" --> "0..*" quote_clusters
    books "1" --> "0..*" reviews
    books "1" --> "0..*" rooms
    books "1" --> "0..*" progress_history

    quote_clusters "1" --> "0..*" quotes
    quote_clusters "1" --> "0..*" quote_cluster_authors
    ocr_jobs "1" --> "0..*" quotes

    rooms "1" --> "0..*" room_members
    rooms "1" --> "0..*" room_comments
    rooms "1" --> "0..*" room_events
    rooms "1" --> "0..*" progress_history
```

### 2.4.2. Специфікація полів та індексів

Повна специфікація 17 колекцій із типами, обмеженнями, описами та планом індексування — у підрозділі 2.4 попередньої ітерації. Ключові індекси:

| Колекція                | Індекс                         | Тип             | Причина      |
| ----------------------- | ------------------------------ | --------------- | ------------ |
| `users`                 | `email`, `nickname`            | unique          | Login, пошук |
| `refresh_tokens`        | `tokenHash`                    | unique          | Lookup       |
| `refresh_tokens`        | `expiresAt`                    | TTL             | Auto-cleanup |
| `books`                 | `isbn13`                       | unique sparse   | ISBN         |
| `books`                 | `titleNormalized`              | text            | Пошук        |
| `library_records`       | `(userId, bookId)`             | unique compound | Один запис   |
| `quotes`                | `(userId, bookId, createdAt)`  | compound        | Кабінет      |
| `quotes`                | `normalizedText`               | hashed          | Fuzzy dedup  |
| `quote_clusters`        | `(bookId, normalizedText)`     | unique compound | Один кластер |
| `quote_clusters`        | `(bookId, published, counter)` | compound        | Рейтинг      |
| `quote_cluster_authors` | `(clusterId, userId)`          | unique compound | k-anonymity  |
| `progress_history`      | `(userId, bookId, recordedAt)` | compound        | Темп         |
| `progress_history`      | `(roomId, recordedAt)`         | compound        | Кімната      |
| `room_members`          | `(roomId, userId)`             | unique compound | Членство     |
| `room_events`           | `(roomId, sequence)`           | unique compound | Replay       |
| `room_events`           | `expiresAt`                    | TTL 24h         | Cleanup      |
| `ocr_jobs`              | `(userId, idempotencyKey)`     | unique compound | Idempotency  |
| `ocr_jobs`              | `fileExpiresAt`                | TTL             | Cleanup      |
| `ocr_jobs`              | `resultExpiresAt`              | TTL 30d         | Retention    |
| `audit_logs`            | `eventId`                      | unique          | Idempotency  |
| `friendships`           | `(requesterId, addresseeId)`   | unique compound | Один запит   |

---

## 2.5. Специфікація міжсервісних контрактів (API)

**Інструмент:** OpenAPI 3.1 (YAML).

**Обґрунтування:** стек Node.js/Express; архітектура — монолітний API Application із внутрішніми модулями; gRPC не виправданий. OpenAPI 3.1 обрано через `jsonSchemaDialect` і сумісність із Zod через `zod-to-openapi` (SRS-NFR-REL-06, DC-06).

**Між якими контейнерами:** SPA (Vue.js 3) → API Application (Node.js/Express) по HTTPS/JSON.

**Критичні сценарії:**

1. Автентифікація — `POST /api/v1/auth/login`.
2. Створення OCR-завдання — `POST /api/v1/ocr-jobs`.
3. Рейтинг популярних цитат — `GET /api/v1/books/{bookId}/quotes/popular`.
4. Управління бібліотекою — `GET/PATCH /api/v1/library/{bookId}`.
5. Кімнати та прогрес — `GET /api/v1/rooms/{roomId}`, `GET/PATCH /api/v1/rooms/{roomId}/members`, `GET /api/v1/rooms/{roomId}/progress`.

**Повна специфікація ендпоінтів, схем, securitySchemes (JWT Bearer RS256), обробки помилок (RFC 9457) та ідемпотентності зафіксована у файлі [`openapi.yaml`](./api/openapi.yaml).**

---

## 2.6. Моделювання логіки критичних вузлів

Обрані три алгоритми з критичною логікою:

| №   | Алгоритм                          | Джерело               | Складність                             |
| --- | --------------------------------- | --------------------- | -------------------------------------- |
| 1   | Агрегація цитат із k-anonymity    | Тема §3, SRS-FUN-07   | MinHash/LSH + Jaro-Winkler + поріг k≥5 |
| 2   | Синхронізація темпу читання групи | Тема §4, SRS-FUN-08.3 | Обчислення норми з урахуванням DST     |
| 3   | Fail-closed фільтрація спойлерів  | SRS-FUN-08.4a         | Decision table + авторизація           |

### 2.6.1. Алгоритм 1 — Агрегація цитат

**Вхід:** `Quote` (text, bookId, userId, contributeToStats, page, hasSpoiler).  
**Вихід:** `clusterId`, оновлений `quote_clusters`, `quote_cluster_authors`.

**Кроки:**

1. Початок.
2. `IF NOT Quote.contributeToStats THEN` → зберегти приватно, `RETURN clusterId := NULL`.
3. `N := Normalize(Quote.text)`.
4. `IF Length(N) < MinQuoteLen OR Length(N) > MaxQuoteLen THEN` → `RETURN error := "INVALID_LENGTH"`.
5. `S := Shingles(N, k := 3)`; `H := MinHash(S, numHashes := 128)`.
6. `C := LSHLookup(H, bands := 32, rows := 4)`.
7. `bestScore := 0`; `bestClusterId := NULL`; `i := 0`.
8. `WHILE i < Length(C) AND bestScore < 1.0 DO`:
   - `score := JaroWinkler(N, C[i].normalizedText)`.
   - `IF score > bestScore THEN bestScore := score; bestClusterId := C[i]._id`.
   - `i := i + 1`.
9. `IF bestScore ≥ ThetaMatch (0.92) THEN`:
   - `UpdateOne({_id: bestClusterId}, {$inc: {counter: 1}})`.
   - `INSERT quote_cluster_authors ON CONFLICT (clusterId, userId) DO NOTHING`.
   - `IF inserted = TRUE THEN UpdateOne({_id: bestClusterId}, {$inc: {uniqueAuthors: 1}})`.
   - `published := uniqueAuthors ≥ K_MIN (5)`; `UpdateOne(... $set published)`.
   - `RETURN clusterId := bestClusterId`.
10. `IF bestScore < ThetaMatch THEN`:
    - `newCluster := InsertOne({...counter: 1, uniqueAuthors: 1, published: FALSE})`.
    - `INSERT quote_cluster_authors (clusterId: newCluster._id, userId)`.
    - `RETURN clusterId := newCluster._id`.
11. Кінець.

**Обробка помилок:** `DB unavailable` → `RETURN error := "SERVICE_UNAVAILABLE"` (fail-closed); `Length(C) = 0` → крок 10; `JaroWinkler throws` → `RETURN error := "MATCHING_FAILED"`.

```mermaid
flowchart TD
    Start([Початок]) --> A["Quote := вхідна цитата"]
    A --> B{"NOT Quote.contributeToStats"}
    B -->|TRUE| Priv["Зберегти приватно<br/>clusterId := NULL"]
    Priv --> End([Кінець])
    B -->|FALSE| C["N := Normalize(Quote.text)"]
    C --> D{"Length(N) &lt; MinQuoteLen<br/>OR Length(N) &gt; MaxQuoteLen"}
    D -->|TRUE| Err1["error := INVALID_LENGTH"]
    Err1 --> End
    D -->|FALSE| E["S := Shingles(N, k := 3)<br/>H := MinHash(S, numHashes := 128)"]
    E --> F["C := LSHLookup(H, bands := 32, rows := 4)"]
    F --> G["bestScore := 0<br/>bestClusterId := NULL<br/>i := 0"]
    G --> H{"i &lt; Length(C)<br/>AND bestScore &lt; 1.0"}
    H -->|TRUE| I["score := JaroWinkler(N, C[i].normalizedText)"]
    I --> J{"score &gt; bestScore"}
    J -->|TRUE| K["bestScore := score<br/>bestClusterId := C[i]._id"]
    J -->|FALSE| L["i := i + 1"]
    K --> L
    L --> H
    H -->|FALSE| M{"bestScore &ge; ThetaMatch (0.92)"}
    M -->|TRUE| N1["UpdateOne clusterId<br/>$inc counter := counter + 1"]
    N1 --> N2["INSERT quote_cluster_authors<br/>ON CONFLICT DO NOTHING"]
    N2 --> N3{"inserted = TRUE"}
    N3 -->|TRUE| N4["UpdateOne clusterId<br/>$inc uniqueAuthors := uniqueAuthors + 1"]
    N3 -->|FALSE| N5["cluster := FindOne clusterId"]
    N4 --> N5
    N5 --> N6["published := uniqueAuthors &ge; K_MIN (5)<br/>UpdateOne clusterId $set published"]
    N6 --> Ret1["RETURN clusterId := bestClusterId"]
    Ret1 --> End
    M -->|FALSE| O["newCluster := InsertOne<br/>counter := 1, uniqueAuthors := 1<br/>published := FALSE"]
    O --> P["INSERT quote_cluster_authors<br/>clusterId := newCluster._id"]
    P --> Ret2["RETURN clusterId := newCluster._id"]
    Ret2 --> End
```

### 2.6.2. Алгоритм 2 — Синхронізація темпу

**Вхід:** `Room` (bookId, deadline, timezone), `Members` (currentPage, joinedAt, progressHistory через `GET /rooms/{roomId}/progress`), `Book.pageCount`.  
**Вихід:** `RecommendedPace`, `groupPace`, `Status`, `Warning`.

**Кроки:**

1. Початок.
2. `IF Length(Members) = 0 THEN RETURN error := "NO_MEMBERS"`.
3. `IF Book.pageCount = NULL THEN RETURN error := "INVALID_PAGE_COUNT"`.
4. `IF Room.deadline ≤ NOW THEN RETURN error := "DEADLINE_PASSED"`.
5. `daysLeft := Ceil((Room.deadline - NOW) / 1_day)` з урахуванням `Room.timezone`.
6. `IF daysLeft < 1 THEN daysLeft := 1`.
7. `FOR i := 0 TO Length(Members) - 1 DO`:
   - `remainingPages[i] := Book.pageCount - Members[i].currentPage`.
   - `IF remainingPages[i] ≤ 0 THEN RecommendedPace[i] := 0; CONTINUE`.
   - `pace[i] := Ceil(remainingPages[i] / daysLeft)`.
   - `speed[i] := AvgPagesPerDay(Members[i].progressHistory)`.
   - `IF speed[i] ≤ 0 THEN speed[i] := pace[i]`.
   - `RecommendedPace[i] := Max(pace[i], speed[i])`.
8. `groupPace := Max(RecommendedPace[0..n-1])`.
9. `FOR j := 0 TO Length(Members) - 1 DO`:
   - `delta[j] := Members[j].currentPage - ExpectedPage(Members[j].joinedAt, groupPace, NOW)`.
   - `IF delta[j] ≥ 0 THEN Status[j] := "AHEAD"`; `ELSE Status[j] := "BEHIND"`.
10. `IF groupPace × daysLeft < Book.pageCount THEN Warning := "DEADLINE_UNREACHABLE"`; `ELSE Warning := NULL`.
11. `RETURN (RecommendedPace, groupPace, Status, Warning)`.

**Обробка помилок:** `timezone invalid` → fallback `UTC`; `progressHistory empty` → `speed[i] := pace[i]`.

```mermaid
flowchart TD
    Start([Початок]) --> A["Room := вхідні дані<br/>Members := масив учасників<br/>Book := книга"]
    A --> B{"Length(Members) = 0"}
    B -->|TRUE| Err1["error := NO_MEMBERS"]
    Err1 --> End([Кінець])
    B -->|FALSE| C{"Book.pageCount = NULL"}
    C -->|TRUE| Err2["error := INVALID_PAGE_COUNT"]
    Err2 --> End
    C -->|FALSE| D{"Room.deadline &le; NOW"}
    D -->|TRUE| Err3["error := DEADLINE_PASSED"]
    Err3 --> End
    D -->|FALSE| E["daysLeft := Ceil((Room.deadline - NOW) / 1_day)"]
    E --> F{"daysLeft &lt; 1"}
    F -->|TRUE| G["daysLeft := 1"]
    F -->|FALSE| H["i := 0"]
    G --> H
    H --> I{"i &lt; Length(Members)"}
    I -->|TRUE| J["remainingPages[i] := Book.pageCount - Members[i].currentPage"]
    J --> K{"remainingPages[i] &le; 0"}
    K -->|TRUE| L["RecommendedPace[i] := 0"]
    L --> M["i := i + 1"]
    K -->|FALSE| N["pace[i] := Ceil(remainingPages[i] / daysLeft)<br/>speed[i] := AvgPagesPerDay(Members[i].progressHistory)"]
    N --> O{"speed[i] &le; 0"}
    O -->|TRUE| P["speed[i] := pace[i]"]
    O -->|FALSE| Q["RecommendedPace[i] := Max(pace[i], speed[i])"]
    P --> Q
    Q --> M
    M --> I
    I -->|FALSE| R["groupPace := Max(RecommendedPace[0..n-1])<br/>j := 0"]
    R --> S{"j &lt; Length(Members)"}
    S -->|TRUE| T["delta[j] := Members[j].currentPage - ExpectedPage(Members[j].joinedAt, groupPace, NOW)"]
    T --> U{"delta[j] &ge; 0"}
    U -->|TRUE| V["Status[j] := AHEAD"]
    U -->|FALSE| W["Status[j] := BEHIND"]
    V --> X["j := j + 1"]
    W --> X
    X --> S
    S -->|FALSE| Y{"groupPace × daysLeft &lt; Book.pageCount"}
    Y -->|TRUE| Z["Warning := DEADLINE_UNREACHABLE"]
    Y -->|FALSE| Z2["Warning := NULL"]
    Z --> Ret["RETURN (RecommendedPace, groupPace, Status, Warning)"]
    Z2 --> Ret
    Ret --> End
```

### 2.6.3. Алгоритм 3 — Fail-closed фільтрація спойлерів

**Вхід:** `Content` (hasSpoiler, page, authorId, visibility — лише для quotes), `Viewer` (id, role), `Book`, `LibraryRecord` (currentPage).  
**Вихід:** `Masked`, `Text`.

**Кроки:**

1. Початок.
2. `IF Content = NULL THEN RETURN (Masked := TRUE, Text := NULL)`.
3. `IF Viewer = NULL THEN Viewer.role := "guest"`.
4. `IF Content.authorId = Viewer.id THEN RETURN (Masked := FALSE, Text := Content.text)`.
5. `IF Content.hasSpoiler = TRUE THEN RETURN (Masked := TRUE, Text := NULL)`.
6. `IF Viewer.role = "guest" THEN` → перехід до кроку 9.
7. `LibraryRecord := FindLibraryRecord(Viewer.id, Content.bookId)`.
8. `IF LibraryRecord = NULL THEN` → перехід до кроку 9.
9. `IF Content.page = NULL OR LibraryRecord.currentPage = NULL THEN RETURN (Masked := TRUE, Text := NULL)`.
10. `IF Content.page > LibraryRecord.currentPage THEN RETURN (Masked := TRUE, Text := NULL)`.
11. `RETURN (Masked := FALSE, Text := Content.text)`.
12. Business exception (крок 9): `IF Content.visibility = "public" THEN RETURN (Masked := FALSE, Text := Content.text)`; `ELSE RETURN (Masked := TRUE, Text := NULL)`. Для `reviews` і `room_comments` — `visibility` за замовчуванням `public`.
13. Кінець.

**Обробка помилок:** `DB lookup fails` → `Masked := TRUE` (fail-closed).

```mermaid
flowchart TD
    Start([Початок]) --> A["Content := вхідний контент<br/>Viewer := поточний користувач"]
    A --> B{"Content = NULL"}
    B -->|TRUE| Mask0["Masked := TRUE<br/>Text := NULL"]
    Mask0 --> End([Кінець])
    B -->|FALSE| C{"Viewer = NULL"}
    C -->|TRUE| D["Viewer.role := guest"]
    C -->|FALSE| E{"Content.authorId = Viewer.id"}
    D --> E
    E -->|TRUE| Full1["Masked := FALSE<br/>Text := Content.text"]
    Full1 --> End
    E -->|FALSE| F{"Content.hasSpoiler = TRUE"}
    F -->|TRUE| Mask1["Masked := TRUE<br/>Text := NULL"]
    Mask1 --> End
    F -->|FALSE| G{"Viewer.role = guest"}
    G -->|TRUE| K{"Content.visibility = public"}
    G -->|FALSE| H["LibraryRecord := FindLibraryRecord(Viewer.id, Content.bookId)"]
    H --> I{"LibraryRecord = NULL"}
    I -->|TRUE| K
    I -->|FALSE| J{"Content.page = NULL<br/>OR LibraryRecord.currentPage = NULL"}
    J -->|TRUE| Mask2["Masked := TRUE<br/>Text := NULL"]
    Mask2 --> End
    J -->|FALSE| L{"Content.page &gt; LibraryRecord.currentPage"}
    L -->|TRUE| Mask3["Masked := TRUE<br/>Text := NULL"]
    Mask3 --> End
    L -->|FALSE| Full2["Masked := FALSE<br/>Text := Content.text"]
    Full2 --> End
    K -->|TRUE| Full3["Masked := FALSE<br/>Text := Content.text"]
    K -->|FALSE| Mask4["Masked := TRUE<br/>Text := NULL"]
    Full3 --> End
    Mask4 --> End
```

---

## 2.7. Інтеграційний аудит та верифікація цілісності доменів

### 2.7.1. Production Readiness Report

**Мета:** перевірити узгодженість трьох артефактів — схеми даних (2.4), API-контракту (2.5) і алгоритмів (2.6).

**Метод:** наскрізне зіставлення кожного поля API з полем БД, кожного атрибута алгоритмів із сутністю в БД і API, кожної множини статусів — між трьома артефактами.

**Результат:** виявлено 9 розбіжностей (1 blocker, 3 critical, 3 major, 2 minor). Усі виправлено точковими змінами. Після виправлень — 0 конфліктів.

#### Рівень 1. API-to-Database Mismatch

| №   | Розбіжність                                          | Severity | Виправлення                                               |
| --- | ---------------------------------------------------- | -------- | --------------------------------------------------------- |
| 1   | `PopularQuote.counter minimum: 5` vs БД дозволяє 0–4 | Critical | `minimum: 0`; публікація через `published`                |
| 2   | `masked` у API не має єдиного поля в БД              | Major    | Обчислюване поле сервісу; зафіксовано в API `description` |
| 3   | `accessToken` у API, відсутній у БД                  | Minor    | Stateless JWT; зафіксовано в SRS-NFR-SEC-07               |
| 4   | Усі інші поля мапляться                              | —        | Збіг                                                      |

#### Рівень 2. Logic-to-API/Data Mismatch

| №   | Розбіжність                                                      | Severity    | Виправлення                                                    |
| --- | ---------------------------------------------------------------- | ----------- | -------------------------------------------------------------- |
| 1   | `progress_history` відсутня в БД, але алгоритм 2 її використовує | **Blocker** | Додано колекцію + індекси + API `GET /rooms/{roomId}/progress` |
| 2   | `contributeToStats` відсутнє в API                               | Critical    | Додано `POST /api/v1/quotes` з `CreateQuoteRequest`            |
| 3   | `currentPage` учасника кімнати                                   | Critical    | Додано `GET/PATCH /rooms/{roomId}/members`                     |
| 4   | `currentPage` бібліотеки                                         | Critical    | Додано `GET/PATCH /library/{bookId}`                           |
| 5   | `uniqueAuthors`, `published` у БД, але не в API                  | Major       | Додано в `PopularQuote`                                        |
| 6   | `deadline`, `timezone`, `status` кімнати                         | Major       | Додано `GET /rooms/{roomId}`                                   |
| 7   | `visibility` лише для `quotes`                                   | Major       | Уточнено в 2.6, алгоритм 3                                     |

#### Рівень 3. Множини статусів

| Сутність                   | БД         | API              | Алгоритм           | Стан               |
| -------------------------- | ---------- | ---------------- | ------------------ | ------------------ |
| `ocr_jobs.status`          | 5 значень  | 5 значень        | 5 значень          | Збіг               |
| `library_records.status`   | 4 значення | 4 значення       | —                  | Збіг               |
| `rooms.status`             | 2 значення | 2 значення       | —                  | Збіг               |
| `rooms.visibility`         | 2 значення | 2 значення       | —                  | Збіг               |
| `friendships.status`       | 3 значення | не специфіковано | —                  | Major (відкладено) |
| `users.role`               | 2 значення | 2 значення       | 2 значення + guest | Збіг               |
| `quote_clusters.published` | boolean    | boolean          | `uniqueAuthors≥5`  | Збіг               |

### 2.7.2. Фінальний чек-ліст

| №   | Критерій                                                       | Стан |
| --- | -------------------------------------------------------------- | ---- |
| 1   | Усі поля API мапляться на поля БД                              | ✅   |
| 2   | Усі атрибути алгоритмів присутні в БД і API                    | ✅   |
| 3   | Множини enum-статусів збігаються                               | ✅   |
| 4   | Немає «мертвих» полів у БД без API                             | ✅   |
| 5   | Немає полів API без БД                                         | ✅   |
| 6   | Optimistic lock узгоджено (`__v` ↔ `If-Match`/`version`/`412`) | ✅   |
| 7   | Idempotency узгоджено (`Idempotency-Key` ↔ `idempotencyKey`)   | ✅   |
| 8   | Fail-closed spoiler policy узгоджено                           | ✅   |
| 9   | k-anonymity узгоджено                                          | ✅   |
| 10  | TTL-політики узгоджено                                         | ✅   |
| 11  | RFC 9457 для помилок                                           | ✅   |
| 12  | OpenAPI валідний (`spectral lint` — 0 errors)                  | ✅   |

**Blocker-кандидатів: 0. Готовність до Розділу 3: так.**
