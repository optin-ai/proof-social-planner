# Módulo de Calendário Editorial

## 📋 Visão Geral

Este módulo gerencia o calendário editorial, permitindo agendar posts, visualizar conteúdo planejado e gerenciar publicações futuras. Integra com a biblioteca de conteúdo e APIs de redes sociais para publicação automática.

## 🏗️ Arquitetura do Módulo

```mermaid
graph TB
    A[Cliente] -->|GET /calendar| B[Calendar Controller]
    A -->|POST /calendar/posts| B
    A -->|PUT /calendar/posts/:id| B
    A -->|DELETE /calendar/posts/:id| B
    
    B --> C[Calendar Service]
    C --> D[Calendar Repository]
    C --> E[Content Service]
    C --> F[Social Media Service]
    
    D --> G[(PostgreSQL)]
    E --> G
    F --> H[Instagram API]
    
    I[Scheduler Worker] --> F
    I --> D
```

## 🔄 Fluxo de Agendamento

```mermaid
sequenceDiagram
    participant U as Usuário
    participant FE as Frontend
    participant API as API Gateway
    participant Calendar as Calendar Service
    participant DB as Database
    participant Queue as Job Queue
    participant Worker as Scheduler Worker
    participant IG as Instagram API
    
    U->>FE: Criar post agendado
    FE->>API: POST /calendar/posts
    API->>Calendar: Validar e criar
    Calendar->>DB: Salvar post agendado
    Calendar->>Queue: Agendar job de publicação
    Calendar->>API: Post criado
    API->>FE: 201 Created
    
    Note over Queue,IG: No horário agendado
    Queue->>Worker: Executar job
    Worker->>IG: Publicar post
    IG-->>Worker: Post publicado
    Worker->>DB: Atualizar status
    Worker->>DB: Criar conteúdo na biblioteca
    Worker->>Queue: Iniciar coleta de métricas
```

## 📡 Endpoints da API

### 1. Listar Posts do Calendário

**GET** `/api/calendar/posts`

Lista posts agendados com filtros e paginação.

#### Headers

```
Authorization: Bearer {accessToken}
```

#### Query Parameters

- `accountId` (opcional): Filtrar por conta social
- `status` (opcional): Filtrar por status (`scheduled`, `published`, `failed`, `cancelled`)
- `dateFrom` (opcional): Data inicial (ISO 8601)
- `dateTo` (opcional): Data final (ISO 8601)
- `month` (opcional): Mês específico (YYYY-MM)
- `page` (opcional): Número da página
- `limit` (opcional): Itens por página

#### Response Success (200 OK)

```json
{
  "success": true,
  "data": {
    "posts": [
      {
        "id": "cal-123",
        "socialAccountId": "660e8400-e29b-41d4-a716-446655440000",
        "contentId": "v1",
        "scheduledAt": "2024-01-20T10:00:00Z",
        "status": "scheduled",
        "content": {
          "id": "v1",
          "title": "5 Exercícios que Transformaram Meu Corpo",
          "caption": "Esses exercícios mudaram tudo...",
          "mediaType": "video",
          "thumbnailUrl": "https://storage.example.com/thumbnails/v1.jpg"
        },
        "account": {
          "id": "660e8400-e29b-41d4-a716-446655440000",
          "username": "@optin.ag",
          "platform": "instagram"
        },
        "createdAt": "2024-01-15T10:00:00Z"
      }
    ],
    "pagination": {
      "page": 1,
      "limit": 20,
      "total": 45
    }
  }
}
```

---

### 2. Obter Post do Calendário

**GET** `/api/calendar/posts/:postId`

Retorna detalhes de um post agendado específico.

#### Headers

```
Authorization: Bearer {accessToken}
```

#### Response Success (200 OK)

```json
{
  "success": true,
  "data": {
    "id": "cal-123",
    "socialAccountId": "660e8400-e29b-41d4-a716-446655440000",
    "contentId": "v1",
    "scheduledAt": "2024-01-20T10:00:00Z",
    "status": "scheduled",
    "content": {
      "id": "v1",
      "title": "5 Exercícios que Transformaram Meu Corpo",
      "caption": "Esses exercícios mudaram tudo para mim! 💪",
      "mediaType": "video",
      "mediaUrl": "https://storage.example.com/media/v1.mp4",
      "thumbnailUrl": "https://storage.example.com/thumbnails/v1.jpg"
    },
    "account": {
      "id": "660e8400-e29b-41d4-a716-446655440000",
      "username": "@optin.ag",
      "platform": "instagram"
    },
    "publishedAt": null,
    "publishedContentId": null,
    "error": null,
    "createdAt": "2024-01-15T10:00:00Z",
    "updatedAt": "2024-01-15T10:00:00Z"
  }
}
```

---

### 3. Criar Post Agendado

**POST** `/api/calendar/posts`

Cria um novo post agendado no calendário.

#### Headers

```
Authorization: Bearer {accessToken}
```

#### Request Body

```json
{
  "socialAccountId": "660e8400-e29b-41d4-a716-446655440000",
  "contentId": "v1",
  "scheduledAt": "2024-01-20T10:00:00Z",
  "caption": "Esses exercícios mudaram tudo para mim! 💪 #fitness",
  "firstComment": "Link na bio para mais dicas!"
}
```

#### Validações

- `socialAccountId`: obrigatório, UUID válido, conta deve pertencer ao usuário
- `contentId`: obrigatório, UUID válido, conteúdo deve existir
- `scheduledAt`: obrigatório, ISO 8601, deve ser no futuro
- `caption`: opcional, string, max 2200 caracteres (limite Instagram)
- `firstComment`: opcional, string, max 2200 caracteres

#### Response Success (201 Created)

```json
{
  "success": true,
  "data": {
    "id": "cal-123",
    "socialAccountId": "660e8400-e29b-41d4-a716-446655440000",
    "contentId": "v1",
    "scheduledAt": "2024-01-20T10:00:00Z",
    "status": "scheduled",
    "createdAt": "2024-01-15T10:00:00Z"
  }
}
```

---

### 4. Atualizar Post Agendado

**PUT** `/api/calendar/posts/:postId`

Atualiza um post agendado (apenas se ainda não foi publicado).

#### Headers

```
Authorization: Bearer {accessToken}
```

#### Request Body

```json
{
  "scheduledAt": "2024-01-20T14:00:00Z",
  "caption": "Nova caption atualizada! 💪"
}
```

#### Validações

- Apenas posts com status `scheduled` podem ser atualizados
- `scheduledAt` deve ser no futuro

#### Response Success (200 OK)

```json
{
  "success": true,
  "data": {
    "id": "cal-123",
    "scheduledAt": "2024-01-20T14:00:00Z",
    "status": "scheduled",
    "updatedAt": "2024-01-15T11:00:00Z"
  }
}
```

---

### 5. Deletar Post Agendado

**DELETE** `/api/calendar/posts/:postId`

Remove um post agendado (apenas se ainda não foi publicado).

#### Headers

```
Authorization: Bearer {accessToken}
```

#### Response Success (200 OK)

```json
{
  "success": true,
  "message": "Post agendado removido com sucesso"
}
```

---

### 6. Visualização do Calendário

**GET** `/api/calendar/view`

Retorna posts agendados formatados para visualização em calendário.

#### Headers

```
Authorization: Bearer {accessToken}
```

#### Query Parameters

- `view` (obrigatório): Tipo de visualização (`month`, `week`, `day`)
- `date` (obrigatório): Data de referência (ISO 8601)
- `accountId` (opcional): Filtrar por conta

#### Response Success (200 OK) - Visualização Mensal

```json
{
  "success": true,
  "data": {
    "view": "month",
    "date": "2024-01-15",
    "posts": [
      {
        "date": "2024-01-20",
        "posts": [
          {
            "id": "cal-123",
            "scheduledAt": "2024-01-20T10:00:00Z",
            "status": "scheduled",
            "content": {
              "title": "5 Exercícios que Transformaram Meu Corpo",
              "mediaType": "video",
              "thumbnailUrl": "https://storage.example.com/thumbnails/v1.jpg"
            },
            "account": {
              "username": "@optin.ag"
            }
          }
        ],
        "count": 1
      }
    ],
    "summary": {
      "totalScheduled": 15,
      "totalPublished": 8,
      "totalFailed": 0
    }
  }
}
```

---

### 7. Publicar Post Imediatamente

**POST** `/api/calendar/posts/:postId/publish-now`

Publica um post agendado imediatamente (sem aguardar o horário).

#### Headers

```
Authorization: Bearer {accessToken}
```

#### Response Success (202 Accepted)

```json
{
  "success": true,
  "message": "Publicação iniciada",
  "data": {
    "jobId": "publish-job-123",
    "status": "queued"
  }
}
```

---

### 8. Obter Estatísticas do Calendário

**GET** `/api/calendar/stats`

Retorna estatísticas do calendário editorial.

#### Headers

```
Authorization: Bearer {accessToken}
```

#### Query Parameters

- `accountId` (opcional): Filtrar por conta
- `period` (opcional): Período (`7d`, `30d`, `90d`) - padrão: `30d`

#### Response Success (200 OK)

```json
{
  "success": true,
  "data": {
    "totalScheduled": 45,
    "totalPublished": 38,
    "totalFailed": 2,
    "totalCancelled": 5,
    "upcoming": {
      "next7Days": 8,
      "next30Days": 25
    },
    "byStatus": {
      "scheduled": 7,
      "published": 38,
      "failed": 2,
      "cancelled": 5
    },
    "byAccount": [
      {
        "accountId": "660e8400-e29b-41d4-a716-446655440000",
        "username": "@optin.ag",
        "scheduled": 25,
        "published": 20
      }
    ]
  }
}
```

---

## 📊 Modelo de Dados

### Tabela: calendar_posts

```sql
CREATE TABLE calendar_posts (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    social_account_id UUID NOT NULL REFERENCES social_accounts(id) ON DELETE CASCADE,
    content_id UUID REFERENCES content(id) ON DELETE SET NULL,
    scheduled_at TIMESTAMP NOT NULL,
    status VARCHAR(20) NOT NULL DEFAULT 'scheduled' CHECK (status IN ('scheduled', 'published', 'failed', 'cancelled')),
    caption TEXT,
    first_comment TEXT,
    published_at TIMESTAMP,
    published_content_id VARCHAR(100),
    error_message TEXT,
    job_id VARCHAR(100),
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_calendar_posts_user_id ON calendar_posts(user_id);
CREATE INDEX idx_calendar_posts_social_account_id ON calendar_posts(social_account_id);
CREATE INDEX idx_calendar_posts_scheduled_at ON calendar_posts(scheduled_at);
CREATE INDEX idx_calendar_posts_status ON calendar_posts(status);
CREATE INDEX idx_calendar_posts_content_id ON calendar_posts(content_id);
```

---

## ⏰ Sistema de Agendamento

### Worker de Publicação

O sistema utiliza um worker que verifica periodicamente (a cada minuto) posts agendados que devem ser publicados:

```mermaid
flowchart TD
    A[Worker Inicia] --> B[Buscar Posts Agendados]
    B --> C{Posts Encontrados?}
    C -->|Não| D[Aguardar 1 minuto]
    C -->|Sim| E[Para Cada Post]
    E --> F{Status = scheduled?}
    F -->|Não| G[Próximo Post]
    F -->|Sim| H{Hora Agendada?}
    H -->|Não| G
    H -->|Sim| I[Publicar no Instagram]
    I --> J{Sucesso?}
    J -->|Sim| K[Atualizar Status = published]
    J -->|Não| L[Atualizar Status = failed]
    K --> M[Criar Content na Biblioteca]
    L --> N[Registrar Erro]
    M --> G
    N --> G
    G --> O{Mais Posts?}
    O -->|Sim| E
    O -->|Não| D
```

### Validações Antes de Publicar

1. Token da conta ainda válido
2. Conteúdo existe e está acessível
3. Mídia disponível no storage
4. Caption dentro do limite de caracteres
5. Conta ativa e não bloqueada

---

## 🔄 Integração com Instagram API

### Publicação de Vídeo

```typescript
// 1. Upload do vídeo
const videoUpload = await instagramAPI.uploadVideo({
  accountId: socialAccount.accountId,
  accessToken: socialAccount.accessToken,
  videoUrl: content.mediaUrl,
  caption: calendarPost.caption
});

// 2. Aguardar processamento
await waitForVideoProcessing(videoUpload.id);

// 3. Publicar
const publishedPost = await instagramAPI.publishVideo({
  accountId: socialAccount.accountId,
  accessToken: socialAccount.accessToken,
  creationId: videoUpload.id
});
```

### Publicação de Imagem

```typescript
const publishedPost = await instagramAPI.publishImage({
  accountId: socialAccount.accountId,
  accessToken: socialAccount.accessToken,
  imageUrl: content.mediaUrl,
  caption: calendarPost.caption
});
```

---

## 🧪 Exemplos de Uso

### Criar Post Agendado

```typescript
const createScheduledPost = async (
  accountId: string,
  contentId: string,
  scheduledAt: Date
) => {
  const response = await fetch('/api/calendar/posts', {
    method: 'POST',
    headers: {
      'Authorization': `Bearer ${accessToken}`,
      'Content-Type': 'application/json'
    },
    body: JSON.stringify({
      socialAccountId: accountId,
      contentId: contentId,
      scheduledAt: scheduledAt.toISOString(),
      caption: 'Novo post agendado! 🚀'
    })
  });
  
  return await response.json();
};
```

### Visualizar Calendário Mensal

```typescript
const getCalendarMonth = async (date: Date, accountId?: string) => {
  const params = new URLSearchParams({
    view: 'month',
    date: date.toISOString()
  });
  
  if (accountId) {
    params.append('accountId', accountId);
  }
  
  const response = await fetch(`/api/calendar/view?${params}`, {
    headers: {
      'Authorization': `Bearer ${accessToken}`
    }
  });
  
  return await response.json();
};
```

### Publicar Imediatamente

```typescript
const publishNow = async (postId: string) => {
  const response = await fetch(`/api/calendar/posts/${postId}/publish-now`, {
    method: 'POST',
    headers: {
      'Authorization': `Bearer ${accessToken}`
    }
  });
  
  const { jobId } = await response.json();
  
  // Verificar status da publicação
  const checkStatus = async () => {
    const statusResponse = await fetch(`/api/calendar/posts/${postId}`, {
      headers: {
        'Authorization': `Bearer ${accessToken}`
      }
    });
    
    const { status } = await statusResponse.json();
    
    if (status === 'published') {
      console.log('Post publicado com sucesso!');
    } else if (status === 'failed') {
      console.error('Falha na publicação');
    } else {
      setTimeout(checkStatus, 2000);
    }
  };
  
  checkStatus();
};
```

---

## 📝 Códigos de Erro

| Código | Descrição |
|--------|-----------|
| `CALENDAR_POST_NOT_FOUND` | Post agendado não encontrado |
| `INVALID_SCHEDULE_TIME` | Data/hora de agendamento inválida |
| `POST_ALREADY_PUBLISHED` | Post já foi publicado |
| `CONTENT_NOT_FOUND` | Conteúdo não encontrado |
| `ACCOUNT_NOT_FOUND` | Conta social não encontrada |
| `PUBLICATION_FAILED` | Falha na publicação |
| `INVALID_TOKEN` | Token da conta inválido ou expirado |
| `MEDIA_NOT_AVAILABLE` | Mídia não disponível |

