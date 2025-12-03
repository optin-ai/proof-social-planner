# Módulo de Biblioteca de Conteúdo e Análise

## 📋 Visão Geral

Este módulo gerencia a biblioteca de conteúdo sincronizado do Instagram, incluindo posts, vídeos, métricas e análises. Fornece filtros avançados, busca e análise de performance.

## 🏗️ Arquitetura do Módulo

```mermaid
graph TB
    A[Cliente] -->|GET /content| B[Content Controller]
    A -->|GET /content/:id| B
    A -->|GET /content/:id/metrics| B
    A -->|POST /content/analyze| B
    
    B --> C[Content Service]
    C --> D[Content Repository]
    C --> E[Metrics Service]
    C --> F[AI Service]
    
    D --> G[(PostgreSQL)]
    E --> G
    F --> H[OpenAI/Claude API]
    
    I[Sync Worker] --> D
    I --> E
```

## 📡 Endpoints da API

### 1. Listar Conteúdo

**GET** `/api/content`

Lista conteúdo com filtros e paginação.

#### Headers

```
Authorization: Bearer {accessToken}
```

#### Query Parameters

- `accountId` (opcional): Filtrar por conta social
- `platform` (opcional): Filtrar por plataforma (`instagram`)
- `mediaType` (opcional): Filtrar por tipo (`video`, `estatico`, `carousel`)
- `formato` (opcional): Filtrar por formato (`tutorial`, `dica-rapida`, `educativo`, etc)
- `visualStyle` (opcional): Filtrar por estilo (`dinamico`, `clean`, `cinematografico`, etc)
- `hookType` (opcional): Filtrar por tipo de hook
- `status` (opcional): Filtrar por status (`top-10`, `mediano`, `abaixo-media`)
- `hasCaptions` (opcional): Filtrar por presença de legendas (`true`, `false`)
- `dateFrom` (opcional): Data inicial (ISO 8601)
- `dateTo` (opcional): Data final (ISO 8601)
- `search` (opcional): Busca por título, caption ou tags
- `sortBy` (opcional): Ordenar por (`views`, `engagement`, `date`, `saves`, `shares`) - padrão: `date`
- `sortOrder` (opcional): Ordem (`asc`, `desc`) - padrão: `desc`
- `page` (opcional): Número da página - padrão: `1`
- `limit` (opcional): Itens por página - padrão: `20`, máximo: `100`

#### Response Success (200 OK)

```json
{
  "success": true,
  "data": {
    "content": [
      {
        "id": "v1",
        "platform": "instagram",
        "accountId": "660e8400-e29b-41d4-a716-446655440000",
        "platformContentId": "17841405309211844_123456789",
        "title": "5 Exercícios que Transformaram Meu Corpo",
        "caption": "Esses exercícios mudaram tudo para mim! 💪 Qual você vai tentar primeiro? #fitness #transformacao",
        "mediaType": "video",
        "formato": "tutorial",
        "visualStyle": "dinamico",
        "hookType": "pergunta-chocante",
        "durationSec": 45,
        "thumbnailUrl": "https://storage.example.com/thumbnails/v1.jpg",
        "colorDominants": ["#FF6B6B", "#4ECDC4"],
        "hasCaptions": true,
        "tags": ["movimento-rápido", "cortes-dinâmicos", "face-frontal", "texto-overlay"],
        "publishedAt": "2024-01-15T10:00:00Z",
        "status": "top-10",
        "metrics": {
          "views": 125000,
          "likes": 8900,
          "comments": 234,
          "shares": 234,
          "saves": 890,
          "followerDelta": 145,
          "avgWatchPct": 78,
          "ret3s": 85,
          "ret8s": 72,
          "ctr": 2.3
        },
        "createdAt": "2024-01-15T10:30:00Z"
      }
    ],
    "pagination": {
      "page": 1,
      "limit": 20,
      "total": 245,
      "totalPages": 13
    },
    "filters": {
      "applied": {
        "mediaType": "video",
        "status": "top-10"
      },
      "available": {
        "formats": ["tutorial", "dica-rapida", "educativo", "transformacao"],
        "visualStyles": ["dinamico", "clean", "cinematografico", "minimalista"],
        "hookTypes": ["pergunta-chocante", "dado-surpreendente", "autoridade", "transformacao"]
      }
    }
  }
}
```

---

### 2. Obter Detalhes de Conteúdo

**GET** `/api/content/:contentId`

Retorna detalhes completos de um conteúdo específico.

#### Headers

```
Authorization: Bearer {accessToken}
```

#### Response Success (200 OK)

```json
{
  "success": true,
  "data": {
    "id": "v1",
    "platform": "instagram",
    "accountId": "660e8400-e29b-41d4-a716-446655440000",
    "platformContentId": "17841405309211844_123456789",
    "title": "5 Exercícios que Transformaram Meu Corpo",
    "caption": "Esses exercícios mudaram tudo para mim! 💪 Qual você vai tentar primeiro? #fitness #transformacao",
    "mediaType": "video",
    "formato": "tutorial",
    "visualStyle": "dinamico",
    "hookType": "pergunta-chocante",
    "durationSec": 45,
    "thumbnailUrl": "https://storage.example.com/thumbnails/v1.jpg",
    "mediaUrl": "https://storage.example.com/media/v1.mp4",
    "colorDominants": ["#FF6B6B", "#4ECDC4"],
    "hasCaptions": true,
    "tags": ["movimento-rápido", "cortes-dinâmicos", "face-frontal", "texto-overlay"],
    "publishedAt": "2024-01-15T10:00:00Z",
    "status": "top-10",
    "metrics": {
      "current": {
        "views": 125000,
        "likes": 8900,
        "comments": 234,
        "shares": 234,
        "saves": 890,
        "followerDelta": 145,
        "avgWatchPct": 78,
        "ret3s": 85,
        "ret8s": 72,
        "ctr": 2.3,
        "engagementRate": 7.4,
        "collectedAt": "2024-01-15T12:00:00Z"
      },
      "history": [
        {
          "views": 100000,
          "likes": 7500,
          "shares": 200,
          "saves": 750,
          "collectedAt": "2024-01-15T10:00:00Z"
        }
      ]
    },
    "aiAnalysis": {
      "id": "ai-123",
      "recommendations": [
        "Hook inicial muito eficaz, mantém 85% de retenção nos primeiros 3 segundos",
        "Considerar adicionar mais transições dinâmicas no meio do vídeo"
      ],
      "insights": {
        "strengths": ["Hook forte", "Engajamento alto"],
        "weaknesses": ["Retenção cai após 8s"],
        "suggestions": ["Adicionar mais elementos visuais no meio"]
      },
      "createdAt": "2024-01-15T11:00:00Z"
    },
    "createdAt": "2024-01-15T10:30:00Z"
  }
}
```

---

### 3. Obter Métricas de Conteúdo

**GET** `/api/content/:contentId/metrics`

Retorna métricas detalhadas e histórico de um conteúdo.

#### Headers

```
Authorization: Bearer {accessToken}
```

#### Query Parameters

- `period` (opcional): Período do histórico (`7d`, `30d`, `90d`, `all`) - padrão: `30d`
- `granularity` (opcional): Granularidade (`hour`, `day`, `week`) - padrão: `day`

#### Response Success (200 OK)

```json
{
  "success": true,
  "data": {
    "contentId": "v1",
    "current": {
      "views": 125000,
      "likes": 8900,
      "comments": 234,
      "shares": 234,
      "saves": 890,
      "followerDelta": 145,
      "avgWatchPct": 78,
      "ret3s": 85,
      "ret8s": 72,
      "ctr": 2.3,
      "engagementRate": 7.4,
      "collectedAt": "2024-01-15T12:00:00Z"
    },
    "history": [
      {
        "date": "2024-01-15",
        "views": 125000,
        "likes": 8900,
        "shares": 234,
        "saves": 890,
        "engagement": 10268
      },
      {
        "date": "2024-01-14",
        "views": 120000,
        "likes": 8500,
        "shares": 220,
        "saves": 850,
        "engagement": 9800
      }
    ],
    "benchmarks": {
      "sector": "fitness",
      "avgReach": 42000,
      "avgEngagement": 11200,
      "avgShares": 980,
      "avgSaves": 2340,
      "performance": {
        "reach": "above_average",
        "engagement": "above_average",
        "shares": "below_average",
        "saves": "below_average"
      }
    }
  }
}
```

---

### 4. Analisar Conteúdo com IA

**POST** `/api/content/:contentId/analyze`

Solicita análise de um conteúdo específico com IA.

#### Headers

```
Authorization: Bearer {accessToken}
```

#### Request Body

```json
{
  "analysisType": "full",
  "includeRecommendations": true,
  "includeInsights": true
}
```

#### Validações

- `analysisType`: opcional, enum (`quick`, `full`) - padrão: `full`
- `includeRecommendations`: opcional, boolean - padrão: `true`
- `includeInsights`: opcional, boolean - padrão: `true`

#### Response Success (202 Accepted)

```json
{
  "success": true,
  "message": "Análise iniciada",
  "data": {
    "jobId": "analysis-job-123",
    "estimatedTime": 30
  }
}
```

**Nota**: A análise é processada de forma assíncrona. Use o endpoint de status para verificar o progresso.

---

### 5. Buscar Conteúdo

**GET** `/api/content/search`

Busca conteúdo por texto (título, caption, tags).

#### Headers

```
Authorization: Bearer {accessToken}
```

#### Query Parameters

- `q` (obrigatório): Termo de busca
- `accountId` (opcional): Filtrar por conta
- `page` (opcional): Número da página
- `limit` (opcional): Itens por página

#### Response Success (200 OK)

```json
{
  "success": true,
  "data": {
    "results": [
      {
        "id": "v1",
        "title": "5 Exercícios que Transformaram Meu Corpo",
        "caption": "Esses exercícios mudaram tudo...",
        "relevanceScore": 0.95,
        "matches": ["exercícios", "transformaram"]
      }
    ],
    "pagination": {
      "page": 1,
      "limit": 20,
      "total": 15
    }
  }
}
```

---

### 6. Obter Estatísticas Agregadas

**GET** `/api/content/stats`

Retorna estatísticas agregadas do conteúdo do usuário.

#### Headers

```
Authorization: Bearer {accessToken}
```

#### Query Parameters

- `accountId` (opcional): Filtrar por conta
- `period` (opcional): Período (`7d`, `30d`, `90d`, `all`) - padrão: `30d`

#### Response Success (200 OK)

```json
{
  "success": true,
  "data": {
    "totalContent": 245,
    "totalVideos": 180,
    "totalStatic": 65,
    "totalViews": 12500000,
    "totalEngagement": 1250000,
    "averageEngagementRate": 4.2,
    "top10Count": 25,
    "medianCount": 150,
    "belowAverageCount": 70,
    "byFormat": {
      "tutorial": 80,
      "dica-rapida": 60,
      "educativo": 45,
      "transformacao": 60
    },
    "byVisualStyle": {
      "dinamico": 120,
      "clean": 80,
      "cinematografico": 45
    },
    "byHookType": {
      "pergunta-chocante": 90,
      "dado-surpreendente": 70,
      "autoridade": 50,
      "transformacao": 35
    }
  }
}
```

---

## 📊 Modelo de Dados

### Tabela: content

```sql
CREATE TABLE content (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    social_account_id UUID NOT NULL REFERENCES social_accounts(id) ON DELETE CASCADE,
    platform_content_id VARCHAR(100) NOT NULL,
    title VARCHAR(255),
    caption TEXT,
    media_type VARCHAR(20) NOT NULL CHECK (media_type IN ('video', 'estatico', 'carousel')),
    formato VARCHAR(50),
    visual_style VARCHAR(50),
    hook_type VARCHAR(50),
    duration_sec INTEGER,
    thumbnail_url TEXT,
    media_url TEXT,
    color_dominants JSONB DEFAULT '[]',
    has_captions BOOLEAN DEFAULT false,
    tags TEXT[] DEFAULT '{}',
    published_at TIMESTAMP NOT NULL,
    status VARCHAR(20) CHECK (status IN ('top-10', 'mediano', 'abaixo-media')),
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW(),
    
    UNIQUE(social_account_id, platform_content_id)
);

CREATE INDEX idx_content_social_account_id ON content(social_account_id);
CREATE INDEX idx_content_media_type ON content(media_type);
CREATE INDEX idx_content_published_at ON content(published_at DESC);
CREATE INDEX idx_content_status ON content(status);
CREATE INDEX idx_content_tags ON content USING GIN(tags);
CREATE INDEX idx_content_title_caption ON content USING GIN(to_tsvector('portuguese', COALESCE(title, '') || ' ' || COALESCE(caption, '')));
```

### Tabela: content_metrics

```sql
CREATE TABLE content_metrics (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    content_id UUID NOT NULL REFERENCES content(id) ON DELETE CASCADE,
    views INTEGER DEFAULT 0,
    likes INTEGER DEFAULT 0,
    comments INTEGER DEFAULT 0,
    shares INTEGER DEFAULT 0,
    saves INTEGER DEFAULT 0,
    follower_delta INTEGER DEFAULT 0,
    avg_watch_pct FLOAT,
    ret3s FLOAT,
    ret8s FLOAT,
    ctr FLOAT,
    engagement_rate FLOAT,
    collected_at TIMESTAMP NOT NULL,
    created_at TIMESTAMP DEFAULT NOW(),
    
    UNIQUE(content_id, collected_at)
);

CREATE INDEX idx_content_metrics_content_id ON content_metrics(content_id);
CREATE INDEX idx_content_metrics_collected_at ON content_metrics(collected_at DESC);
```

### Tabela: content_tags

```sql
CREATE TABLE content_tags (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    content_id UUID NOT NULL REFERENCES content(id) ON DELETE CASCADE,
    tag VARCHAR(100) NOT NULL,
    created_at TIMESTAMP DEFAULT NOW(),
    
    UNIQUE(content_id, tag)
);

CREATE INDEX idx_content_tags_content_id ON content_tags(content_id);
CREATE INDEX idx_content_tags_tag ON content_tags(tag);
```

---

## 🔍 Filtros e Busca

### Filtros Disponíveis

1. **Por Tipo de Mídia**: `video`, `estatico`, `carousel`
2. **Por Formato**: `tutorial`, `dica-rapida`, `educativo`, `transformacao`
3. **Por Estilo Visual**: `dinamico`, `clean`, `cinematografico`, `minimalista`
4. **Por Tipo de Hook**: `pergunta-chocante`, `dado-surpreendente`, `autoridade`, `transformacao`
5. **Por Status**: `top-10`, `mediano`, `abaixo-media`
6. **Por Data**: Range de datas
7. **Por Legendas**: Com ou sem legendas
8. **Por Conta**: Filtrar por conta social específica

### Busca Full-Text

A busca utiliza PostgreSQL Full-Text Search com suporte a português:

- Busca em título e caption
- Busca em tags
- Ranking por relevância
- Suporte a múltiplos termos

---

## 📈 Cálculo de Status

O status do conteúdo é calculado automaticamente baseado em métricas:

- **top-10**: Top 10% de performance (views, engagement, shares)
- **mediano**: Entre 10% e 50%
- **abaixo-media**: Abaixo de 50%

Comparação feita com:
1. Histórico do próprio usuário
2. Benchmarks do setor (quando disponível)

---

## 🧪 Exemplos de Uso

### Listar Conteúdo com Filtros

```typescript
const listContent = async (filters: any) => {
  const params = new URLSearchParams({
    mediaType: 'video',
    status: 'top-10',
    sortBy: 'views',
    sortOrder: 'desc',
    page: '1',
    limit: '20'
  });
  
  const response = await fetch(`/api/content?${params}`, {
    headers: {
      'Authorization': `Bearer ${accessToken}`
    }
  });
  
  return await response.json();
};
```

### Buscar Conteúdo

```typescript
const searchContent = async (query: string) => {
  const response = await fetch(
    `/api/content/search?q=${encodeURIComponent(query)}`,
    {
      headers: {
        'Authorization': `Bearer ${accessToken}`
      }
    }
  );
  
  return await response.json();
};
```

### Analisar Conteúdo

```typescript
const analyzeContent = async (contentId: string) => {
  const response = await fetch(`/api/content/${contentId}/analyze`, {
    method: 'POST',
    headers: {
      'Authorization': `Bearer ${accessToken}`,
      'Content-Type': 'application/json'
    },
    body: JSON.stringify({
      analysisType: 'full',
      includeRecommendations: true,
      includeInsights: true
    })
  });
  
  const { jobId } = await response.json();
  
  // Verificar status da análise
  const checkAnalysis = async () => {
    const statusResponse = await fetch(
      `/api/content/${contentId}/analysis/${jobId}/status`,
      {
        headers: {
          'Authorization': `Bearer ${accessToken}`
        }
      }
    );
    
    const { status, result } = await statusResponse.json();
    
    if (status === 'completed') {
      console.log('Análise concluída:', result);
    } else {
      setTimeout(checkAnalysis, 2000);
    }
  };
  
  checkAnalysis();
};
```

---

## 📝 Códigos de Erro

| Código | Descrição |
|--------|-----------|
| `CONTENT_NOT_FOUND` | Conteúdo não encontrado |
| `INVALID_FILTER` | Filtro inválido |
| `ANALYSIS_IN_PROGRESS` | Análise já em andamento |
| `ANALYSIS_FAILED` | Falha na análise |
| `UNAUTHORIZED` | Sem permissão para acessar o conteúdo |

