# Arquitetura Geral do Backend - Proof Social App

## 📋 Visão Geral

O Proof Social App é uma plataforma de gestão e análise de performance para criadores de conteúdo e agências. Esta documentação descreve a arquitetura completa do backend necessário para tornar o aplicativo funcional.

## 🏗️ Arquitetura do Sistema

```mermaid
graph TB
    subgraph "Frontend"
        FE[React App - Vite]
    end
    
    subgraph "API Gateway"
        API[Express.js API]
        AUTH[Middleware Auth]
        RATE[Rate Limiting]
    end
    
    subgraph "Serviços Core"
        AUTH_SVC[Auth Service]
        USER_SVC[User Service]
        CONTENT_SVC[Content Service]
        ANALYTICS_SVC[Analytics Service]
        AI_SVC[AI Service]
        CALENDAR_SVC[Calendar Service]
        SOCIAL_SVC[Social Media Service]
    end
    
    subgraph "Integrações Externas"
        IG[Instagram Graph API]
        AI_API[OpenAI/Claude API]
        STORAGE[Cloud Storage]
    end
    
    subgraph "Banco de Dados"
        PG[(PostgreSQL)]
        REDIS[(Redis Cache)]
    end
    
    subgraph "Fila de Jobs"
        QUEUE[Bull Queue]
        WORKER[Worker Process]
    end
    
    FE -->|HTTPS| API
    API --> AUTH
    API --> RATE
    AUTH --> AUTH_SVC
    API --> USER_SVC
    API --> CONTENT_SVC
    API --> ANALYTICS_SVC
    API --> AI_SVC
    API --> CALENDAR_SVC
    API --> SOCIAL_SVC
    
    AUTH_SVC --> PG
    USER_SVC --> PG
    CONTENT_SVC --> PG
    ANALYTICS_SVC --> PG
    CALENDAR_SVC --> PG
    
    CONTENT_SVC --> REDIS
    ANALYTICS_SVC --> REDIS
    
    SOCIAL_SVC --> IG
    SOCIAL_SVC --> QUEUE
    QUEUE --> WORKER
    WORKER --> IG
    
    AI_SVC --> AI_API
    CONTENT_SVC --> STORAGE
    ANALYTICS_SVC --> STORAGE
```

## 🛠️ Stack Tecnológica

### Backend Core
- **Runtime**: Node.js 18+
- **Framework**: Express.js
- **Linguagem**: TypeScript
- **ORM**: Prisma ou TypeORM
- **Validação**: Zod ou Joi

### Banco de Dados
- **Principal**: PostgreSQL 14+
- **Cache**: Redis 7+
- **Migrations**: Prisma Migrate ou TypeORM Migrations

### Autenticação
- **JWT**: jsonwebtoken
- **OAuth2**: Instagram Graph API
- **Bcrypt**: Para hash de senhas

### Integrações
- **Instagram**: Instagram Graph API / Instagram Basic Display API
- **IA**: OpenAI API ou Anthropic Claude API
- **Storage**: AWS S3, Google Cloud Storage ou Cloudinary

### Fila de Jobs
- **Bull**: Para processamento assíncrono
- **Redis**: Como broker de mensagens

### Monitoramento e Logs
- **Winston**: Logging
- **Sentry**: Error tracking
- **Prometheus**: Métricas (opcional)

## 📦 Estrutura de Diretórios

```
backend/
├── src/
│   ├── config/           # Configurações (DB, Redis, etc)
│   ├── controllers/      # Controladores das rotas
│   ├── services/         # Lógica de negócio
│   ├── models/           # Modelos de dados (Prisma/TypeORM)
│   ├── routes/           # Definição de rotas
│   ├── middleware/       # Middlewares (auth, validation, etc)
│   ├── utils/            # Utilitários
│   ├── types/            # TypeScript types
│   ├── jobs/             # Jobs para fila (Bull)
│   ├── workers/          # Workers para processamento
│   ├── integrations/     # Integrações externas
│   └── app.ts            # Aplicação principal
├── prisma/               # Schema e migrations (se usar Prisma)
├── tests/                # Testes
├── .env.example          # Exemplo de variáveis de ambiente
├── package.json
└── tsconfig.json
```

## 🔐 Segurança

### Autenticação e Autorização
- JWT tokens com refresh tokens
- Rate limiting por IP e por usuário
- CORS configurado adequadamente
- Validação de entrada em todas as rotas
- Sanitização de dados

### Proteção de Dados
- Senhas hasheadas com bcrypt (salt rounds: 10)
- Tokens de API com expiração
- HTTPS obrigatório em produção
- Validação de permissões em cada endpoint

## 📊 Modelo de Dados Principal

```mermaid
erDiagram
    User ||--o{ SocialAccount : has
    User ||--o{ Content : creates
    User ||--o{ CalendarPost : plans
    User ||--o{ AIAnalysis : requests
    
    SocialAccount ||--o{ Content : contains
    SocialAccount ||--o{ Analytics : generates
    SocialAccount ||--o{ CalendarPost : schedules
    
    Content ||--o{ AIAnalysis : analyzed_by
    Content ||--o{ ContentMetric : has
    Content ||--o{ ContentTag : tagged_with
    
    CalendarPost }o--|| Content : references
    
    User {
        uuid id PK
        string email UK
        string password_hash
        string name
        string agency_name
        enum role
        timestamp created_at
        timestamp updated_at
    }
    
    SocialAccount {
        uuid id PK
        uuid user_id FK
        string platform
        string username
        string account_id
        string access_token
        string refresh_token
        timestamp token_expires_at
        json metadata
        timestamp created_at
    }
    
    Content {
        uuid id PK
        uuid social_account_id FK
        string platform_content_id UK
        string title
        text caption
        enum media_type
        enum formato
        enum visual_style
        string hook_type
        integer duration_sec
        string thumbnail_url
        json color_dominants
        boolean has_captions
        timestamp published_at
        timestamp created_at
    }
    
    ContentMetric {
        uuid id PK
        uuid content_id FK
        integer views
        integer likes
        integer comments
        integer shares
        integer saves
        integer follower_delta
        float avg_watch_pct
        float ret3s
        float ret8s
        float ctr
        timestamp collected_at
    }
    
    AIAnalysis {
        uuid id PK
        uuid content_id FK
        uuid user_id FK
        json recommendations
        json insights
        text analysis_text
        timestamp created_at
    }
    
    CalendarPost {
        uuid id PK
        uuid user_id FK
        uuid social_account_id FK
        uuid content_id FK
        timestamp scheduled_at
        enum status
        timestamp created_at
    }
```

## 🔄 Fluxo de Dados Principal

```mermaid
sequenceDiagram
    participant U as Usuário
    participant FE as Frontend
    participant API as API Gateway
    participant AUTH as Auth Service
    participant DB as Database
    participant IG as Instagram API
    participant AI as AI Service
    
    U->>FE: Login
    FE->>API: POST /auth/login
    API->>AUTH: Validar credenciais
    AUTH->>DB: Verificar usuário
    DB-->>AUTH: Dados do usuário
    AUTH-->>API: JWT token
    API-->>FE: Token + User data
    
    U->>FE: Conectar Instagram
    FE->>API: GET /social/instagram/connect
    API->>IG: OAuth flow
    IG-->>API: Access token
    API->>DB: Salvar conta social
    API-->>FE: Conta conectada
    
    U->>FE: Sincronizar conteúdo
    FE->>API: POST /content/sync
    API->>IG: Buscar posts
    IG-->>API: Dados dos posts
    API->>DB: Salvar conteúdo
    API->>AI: Analisar conteúdo
    AI-->>API: Análise IA
    API->>DB: Salvar análise
    API-->>FE: Conteúdo sincronizado
```

## 🚀 Deploy e Infraestrutura

### Ambiente de Desenvolvimento
- Docker Compose para serviços locais (PostgreSQL, Redis)
- Hot reload com nodemon ou ts-node-dev
- Variáveis de ambiente via .env

### Ambiente de Produção
- Containerização com Docker
- Orquestração: Kubernetes ou Docker Swarm
- Load balancer (Nginx ou AWS ALB)
- CDN para assets estáticos
- Backup automático do banco de dados

## 📈 Escalabilidade

### Estratégias
- Cache com Redis para dados frequentes
- Processamento assíncrono para tarefas pesadas
- Paginação em todas as listagens
- Índices otimizados no banco de dados
- Rate limiting para prevenir abuso

### Monitoramento
- Logs estruturados
- Métricas de performance
- Alertas para erros críticos
- Dashboard de saúde do sistema

