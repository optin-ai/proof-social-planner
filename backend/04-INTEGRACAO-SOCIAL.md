# Módulo de Integração com Redes Sociais (Instagram)

## 📋 Visão Geral

Este módulo gerencia a integração com o Instagram através da Instagram Graph API. Permite conectar contas, sincronizar conteúdo, coletar métricas e agendar publicações.

## 🏗️ Arquitetura do Módulo

```mermaid
graph TB
    A[Cliente] -->|GET /social/instagram/connect| B[Social Controller]
    A -->|POST /social/instagram/callback| B
    A -->|GET /social/accounts| B
    A -->|POST /social/accounts/:id/sync| B
    
    B --> C[Social Service]
    C --> D[Instagram API Client]
    C --> E[Social Account Repository]
    C --> F[Queue Service]
    
    D --> G[Instagram Graph API]
    E --> H[(PostgreSQL)]
    F --> I[Bull Queue]
    I --> J[Sync Worker]
    J --> G
```

## 🔄 Fluxo de OAuth Instagram

```mermaid
sequenceDiagram
    participant U as Usuário
    participant FE as Frontend
    participant API as API Gateway
    participant IG as Instagram API
    participant DB as Database
    
    U->>FE: Conectar Instagram
    FE->>API: GET /social/instagram/connect
    API->>IG: Iniciar OAuth (redirect URL)
    IG-->>API: Authorization URL
    API-->>FE: Redirect para Instagram
    
    U->>IG: Autorizar aplicativo
    IG->>API: GET /social/instagram/callback?code=xxx
    API->>IG: Trocar code por access token
    IG-->>API: Access Token + User Info
    API->>DB: Salvar conta social
    API->>API: Iniciar sincronização inicial
    API-->>FE: Conta conectada
    
    Note over API,DB: Sincronização em Background
    API->>Queue: Job de sincronização
    Queue->>Worker: Processar job
    Worker->>IG: Buscar posts
    IG-->>Worker: Dados dos posts
    Worker->>DB: Salvar conteúdo
    Worker->>DB: Salvar métricas
```

## 📡 Endpoints da API

### 1. Iniciar Conexão Instagram

**GET** `/api/social/instagram/connect`

Inicia o fluxo OAuth para conectar uma conta do Instagram.

#### Headers

```
Authorization: Bearer {accessToken}
```

#### Query Parameters

- `redirectUri` (opcional): URL de callback customizada

#### Response Success (302 Redirect)

Redireciona para a página de autorização do Instagram.

**URL de Redirecionamento:**
```
https://api.instagram.com/oauth/authorize?
  client_id={CLIENT_ID}&
  redirect_uri={REDIRECT_URI}&
  scope=user_profile,user_media&
  response_type=code
```

---

### 2. Callback OAuth Instagram

**GET** `/api/social/instagram/callback`

Endpoint de callback após autorização do usuário no Instagram.

#### Query Parameters

- `code`: Código de autorização retornado pelo Instagram
- `state`: Estado CSRF (opcional)

#### Response Success (200 OK)

```json
{
  "success": true,
  "data": {
    "account": {
      "id": "660e8400-e29b-41d4-a716-446655440000",
      "platform": "instagram",
      "username": "@optin.ag",
      "accountId": "17841405309211844",
      "followers": 12500,
      "isActive": true,
      "connectedAt": "2024-01-15T10:00:00Z"
    },
    "syncStatus": {
      "status": "in_progress",
      "progress": 0,
      "message": "Sincronização inicial iniciada"
    }
  }
}
```

---

### 3. Listar Contas Conectadas

**GET** `/api/social/accounts`

Lista todas as contas sociais conectadas do usuário.

#### Headers

```
Authorization: Bearer {accessToken}
```

#### Query Parameters

- `platform` (opcional): Filtrar por plataforma (`instagram`)
- `isActive` (opcional): Filtrar por status (`true`, `false`)

#### Response Success (200 OK)

```json
{
  "success": true,
  "data": {
    "accounts": [
      {
        "id": "660e8400-e29b-41d4-a716-446655440000",
        "platform": "instagram",
        "username": "@optin.ag",
        "accountId": "17841405309211844",
        "followers": 12500,
        "sector": "agencia",
        "isActive": true,
        "connectedAt": "2024-01-15T10:00:00Z",
        "lastSyncAt": "2024-01-15T09:30:00Z",
        "tokenExpiresAt": "2024-02-15T10:00:00Z"
      }
    ],
    "total": 1
  }
}
```

---

### 4. Obter Detalhes de uma Conta

**GET** `/api/social/accounts/:accountId`

Retorna detalhes completos de uma conta social específica.

#### Headers

```
Authorization: Bearer {accessToken}
```

#### Response Success (200 OK)

```json
{
  "success": true,
  "data": {
    "id": "660e8400-e29b-41d4-a716-446655440000",
    "platform": "instagram",
    "username": "@optin.ag",
    "accountId": "17841405309211844",
    "followers": 12500,
    "following": 450,
    "posts": 245,
    "sector": "agencia",
    "isActive": true,
    "connectedAt": "2024-01-15T10:00:00Z",
    "lastSyncAt": "2024-01-15T09:30:00Z",
    "tokenExpiresAt": "2024-02-15T10:00:00Z",
    "metadata": {
      "profilePicture": "https://scontent.cdninstagram.com/...",
      "bio": "Agência de marketing digital",
      "website": "https://optin.ag"
    }
  }
}
```

---

### 5. Sincronizar Conta Manualmente

**POST** `/api/social/accounts/:accountId/sync`

Força uma sincronização manual de uma conta.

#### Headers

```
Authorization: Bearer {accessToken}
```

#### Request Body

```json
{
  "syncContent": true,
  "syncMetrics": true,
  "fullSync": false
}
```

#### Validações

- `syncContent`: opcional, boolean, padrão: `true`
- `syncMetrics`: opcional, boolean, padrão: `true`
- `fullSync`: opcional, boolean, padrão: `false` (se `true`, sincroniza todo histórico)

#### Response Success (202 Accepted)

```json
{
  "success": true,
  "message": "Sincronização iniciada",
  "data": {
    "jobId": "job-123456",
    "status": "queued"
  }
}
```

---

### 6. Verificar Status de Sincronização

**GET** `/api/social/accounts/:accountId/sync/status`

Retorna o status atual da sincronização de uma conta.

#### Headers

```
Authorization: Bearer {accessToken}
```

#### Response Success (200 OK)

```json
{
  "success": true,
  "data": {
    "status": "in_progress",
    "progress": 65,
    "message": "Sincronizando posts...",
    "itemsProcessed": 130,
    "itemsTotal": 200,
    "startedAt": "2024-01-15T10:00:00Z",
    "estimatedCompletion": "2024-01-15T10:05:00Z"
  }
}
```

**Status possíveis:**
- `queued`: Na fila, aguardando processamento
- `in_progress`: Sendo processada
- `completed`: Concluída com sucesso
- `failed`: Falhou
- `cancelled`: Cancelada

---

### 7. Desconectar Conta

**DELETE** `/api/social/accounts/:accountId`

Desconecta uma conta social e remove todos os dados associados.

#### Headers

```
Authorization: Bearer {accessToken}
```

#### Response Success (200 OK)

```json
{
  "success": true,
  "message": "Conta desconectada com sucesso"
}
```

**Nota**: Esta ação é irreversível e removerá todos os dados da conta.

---

### 8. Renovar Token

**POST** `/api/social/accounts/:accountId/refresh-token`

Renova o access token de uma conta (se expirado ou próximo do vencimento).

#### Headers

```
Authorization: Bearer {accessToken}
```

#### Response Success (200 OK)

```json
{
  "success": true,
  "message": "Token renovado com sucesso",
  "data": {
    "tokenExpiresAt": "2024-02-15T10:00:00Z"
  }
}
```

---

## 🔄 Sincronização Automática

### Jobs Agendados

O sistema executa sincronizações automáticas em intervalos regulares:

1. **Sincronização de Conteúdo**: A cada 6 horas
2. **Sincronização de Métricas**: A cada 1 hora
3. **Renovação de Tokens**: Diariamente, verifica e renova tokens próximos do vencimento

### Processo de Sincronização

```mermaid
flowchart TD
    A[Iniciar Sincronização] --> B{Token Válido?}
    B -->|Não| C[Renovar Token]
    C --> D[Buscar Posts do Instagram]
    B -->|Sim| D
    D --> E[Processar Cada Post]
    E --> F[Extrair Metadados]
    F --> G[Download Thumbnail]
    G --> H[Salvar no Banco]
    H --> I[Coletar Métricas]
    I --> J[Calcular KPIs]
    J --> K[Atualizar Status]
    K --> L{Mais Posts?}
    L -->|Sim| E
    L -->|Não| M[Finalizar]
```

---

## 📊 Modelo de Dados

### Tabela: social_accounts

```sql
CREATE TABLE social_accounts (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    platform VARCHAR(20) NOT NULL CHECK (platform IN ('instagram', 'tiktok', 'youtube')),
    username VARCHAR(100) NOT NULL,
    account_id VARCHAR(100) NOT NULL,
    access_token TEXT NOT NULL,
    refresh_token TEXT,
    token_expires_at TIMESTAMP,
    followers INTEGER DEFAULT 0,
    following INTEGER DEFAULT 0,
    posts_count INTEGER DEFAULT 0,
    sector VARCHAR(50),
    is_active BOOLEAN DEFAULT true,
    last_sync_at TIMESTAMP,
    metadata JSONB DEFAULT '{}',
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW(),
    
    UNIQUE(user_id, platform, account_id)
);

CREATE INDEX idx_social_accounts_user_id ON social_accounts(user_id);
CREATE INDEX idx_social_accounts_platform ON social_accounts(platform);
CREATE INDEX idx_social_accounts_is_active ON social_accounts(is_active);
```

### Tabela: sync_jobs

```sql
CREATE TABLE sync_jobs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    social_account_id UUID NOT NULL REFERENCES social_accounts(id) ON DELETE CASCADE,
    status VARCHAR(20) NOT NULL CHECK (status IN ('queued', 'in_progress', 'completed', 'failed', 'cancelled')),
    progress INTEGER DEFAULT 0 CHECK (progress >= 0 AND progress <= 100),
    message TEXT,
    items_processed INTEGER DEFAULT 0,
    items_total INTEGER,
    error_message TEXT,
    started_at TIMESTAMP,
    completed_at TIMESTAMP,
    created_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_sync_jobs_social_account_id ON sync_jobs(social_account_id);
CREATE INDEX idx_sync_jobs_status ON sync_jobs(status);
```

---

## 🔐 Segurança

### Armazenamento de Tokens

- Tokens são criptografados antes de serem armazenados no banco
- Usar biblioteca de criptografia (ex: `crypto` do Node.js)
- Chave de criptografia armazenada em variável de ambiente

### Renovação Automática

- Verificar expiração diariamente
- Renovar tokens que expiram em menos de 7 dias
- Notificar usuário se renovação falhar

### Rate Limiting

- Respeitar limites da Instagram Graph API
- Implementar retry com backoff exponencial
- Cache de respostas quando apropriado

---

## 🧪 Exemplos de Uso

### Conectar Conta Instagram

```typescript
// 1. Iniciar conexão
const connectResponse = await fetch('/api/social/instagram/connect', {
  headers: {
    'Authorization': `Bearer ${accessToken}`
  }
});

// Redirecionar usuário para URL retornada
// Após autorização, Instagram redireciona para callback

// 2. Callback é tratado automaticamente pelo backend
// Frontend apenas aguarda notificação de sucesso
```

### Sincronizar Conta Manualmente

```typescript
const syncAccount = async (accountId: string) => {
  const response = await fetch(`/api/social/accounts/${accountId}/sync`, {
    method: 'POST',
    headers: {
      'Authorization': `Bearer ${accessToken}`,
      'Content-Type': 'application/json'
    },
    body: JSON.stringify({
      syncContent: true,
      syncMetrics: true,
      fullSync: false
    })
  });
  
  const { jobId } = await response.json();
  
  // Polling para verificar status
  const checkStatus = async () => {
    const statusResponse = await fetch(
      `/api/social/accounts/${accountId}/sync/status`,
      {
        headers: {
          'Authorization': `Bearer ${accessToken}`
        }
      }
    );
    
    const { status, progress } = await statusResponse.json();
    
    if (status === 'completed') {
      console.log('Sincronização concluída!');
    } else if (status === 'in_progress') {
      console.log(`Progresso: ${progress}%`);
      setTimeout(checkStatus, 2000); // Verificar novamente em 2s
    }
  };
  
  checkStatus();
};
```

---

## 📝 Códigos de Erro

| Código | Descrição |
|--------|-----------|
| `OAUTH_ERROR` | Erro no fluxo OAuth |
| `INVALID_TOKEN` | Token inválido ou expirado |
| `ACCOUNT_NOT_FOUND` | Conta não encontrada |
| `ACCOUNT_ALREADY_CONNECTED` | Conta já está conectada |
| `SYNC_IN_PROGRESS` | Sincronização já em andamento |
| `SYNC_FAILED` | Falha na sincronização |
| `RATE_LIMIT_EXCEEDED` | Limite de requisições excedido |
| `INSTAGRAM_API_ERROR` | Erro na API do Instagram |

---

## 🔗 Referências

- [Instagram Graph API Documentation](https://developers.facebook.com/docs/instagram-api)
- [Instagram Basic Display API](https://developers.facebook.com/docs/instagram-basic-display-api)
- [OAuth 2.0 Specification](https://oauth.net/2/)

