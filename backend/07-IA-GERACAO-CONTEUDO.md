# Módulo de IA e Geração de Conteúdo

## 📋 Visão Geral

Este módulo utiliza Inteligência Artificial para analisar conteúdo, gerar variações de roteiros, fornecer recomendações e insights automáticos sobre performance de posts.

## 🏗️ Arquitetura do Módulo

```mermaid
graph TB
    A[Cliente] -->|POST /ai/analyze| B[AI Controller]
    A -->|POST /ai/generate-variations| B
    A -->|POST /ai/recommendations| B
    
    B --> C[AI Service]
    C --> D[OpenAI/Claude Client]
    C --> E[Content Repository]
    C --> F[Analysis Repository]
    
    D --> G[OpenAI/Claude API]
    E --> H[(PostgreSQL)]
    F --> H
    
    I[Background Worker] --> C
```

## 🔄 Fluxo de Análise com IA

```mermaid
sequenceDiagram
    participant U as Usuário
    participant FE as Frontend
    participant API as API Gateway
    participant AI as AI Service
    participant LLM as OpenAI/Claude
    participant DB as Database
    
    U->>FE: Solicitar análise
    FE->>API: POST /ai/analyze
    API->>AI: Processar análise
    AI->>DB: Buscar conteúdo e métricas
    DB-->>AI: Dados do conteúdo
    AI->>LLM: Enviar prompt de análise
    LLM-->>AI: Análise completa
    AI->>AI: Processar resposta
    AI->>DB: Salvar análise
    AI->>API: Retornar análise
    API->>FE: Análise completa
```

## 📡 Endpoints da API

### 1. Analisar Conteúdo

**POST** `/api/ai/analyze`

Analisa um conteúdo específico e retorna insights, recomendações e análise de performance.

#### Headers

```
Authorization: Bearer {accessToken}
```

#### Request Body

```json
{
  "contentId": "v1",
  "analysisType": "full",
  "includeRecommendations": true,
  "includeInsights": true,
  "includeBenchmarks": true
}
```

#### Validações

- `contentId`: obrigatório, UUID válido
- `analysisType`: opcional, enum (`quick`, `full`) - padrão: `full`
- `includeRecommendations`: opcional, boolean - padrão: `true`
- `includeInsights`: opcional, boolean - padrão: `true`
- `includeBenchmarks`: opcional, boolean - padrão: `true`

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

### 2. Obter Status da Análise

**GET** `/api/ai/analyze/:jobId/status`

Retorna o status de uma análise em andamento.

#### Headers

```
Authorization: Bearer {accessToken}
```

#### Response Success (200 OK)

```json
{
  "success": true,
  "data": {
    "jobId": "analysis-job-123",
    "status": "completed",
    "progress": 100,
    "result": {
      "id": "ai-123",
      "contentId": "v1",
      "recommendations": [
        {
          "type": "hook",
          "priority": "high",
          "title": "Hook inicial muito eficaz",
          "description": "O hook mantém 85% de retenção nos primeiros 3 segundos, indicando que o início do vídeo é muito eficaz em capturar atenção.",
          "action": "Manter este padrão de hook em futuros vídeos"
        },
        {
          "type": "retention",
          "priority": "medium",
          "title": "Melhorar retenção no meio do vídeo",
          "description": "A retenção cai de 85% para 72% após 8 segundos. Considere adicionar elementos visuais ou transições para manter o interesse.",
          "action": "Adicionar mais transições dinâmicas no meio do vídeo"
        }
      ],
      "insights": {
        "strengths": [
          "Hook inicial muito forte (85% retenção em 3s)",
          "Alta taxa de compartilhamento (4.6 por mil views)",
          "Engagement rate acima da média do setor (7.4% vs 4.2%)"
        ],
        "weaknesses": [
          "Retenção cai significativamente após 8 segundos",
          "Taxa de saves abaixo da média do setor"
        ],
        "opportunities": [
          "Adicionar mais elementos visuais no meio do vídeo",
          "Incluir call-to-action mais claro para saves",
          "Experimentar com diferentes horários de publicação"
        ],
        "threats": [
          "Conteúdo similar de concorrentes pode reduzir alcance"
        ]
      },
      "performanceAnalysis": {
        "overallScore": 8.5,
        "metrics": {
          "views": {
            "score": 9.0,
            "comparison": "above_average",
            "message": "Views 3.8x acima da média do setor"
          },
          "engagement": {
            "score": 8.5,
            "comparison": "above_average",
            "message": "Engagement rate 76% acima da média"
          },
          "retention": {
            "score": 7.5,
            "comparison": "average",
            "message": "Retenção inicial excelente, mas cai no meio"
          },
          "shares": {
            "score": 9.5,
            "comparison": "above_average",
            "message": "Taxa de compartilhamento 38% acima da média"
          }
        }
      },
      "benchmarks": {
        "sector": "fitness",
        "comparison": {
          "reach": "above_average",
          "engagement": "above_average",
          "shares": "above_average",
          "saves": "below_average"
        }
      },
      "createdAt": "2024-01-15T11:00:00Z"
    }
  }
}
```

**Status possíveis:**
- `queued`: Na fila, aguardando processamento
- `processing`: Sendo processada
- `completed`: Concluída com sucesso
- `failed`: Falhou

---

### 3. Gerar Variações de Roteiro

**POST** `/api/ai/generate-variations`

Gera variações de roteiro baseado em um conteúdo existente ou prompt.

#### Headers

```
Authorization: Bearer {accessToken}
```

#### Request Body

```json
{
  "contentId": "v1",
  "prompt": "Criar variações focadas em diferentes públicos",
  "numberOfVariations": 3,
  "tone": "conversational",
  "includeHooks": true
}
```

#### Validações

- `contentId`: opcional, UUID válido (se fornecido, usa como base)
- `prompt`: obrigatório, string, min 10 caracteres
- `numberOfVariations`: opcional, integer, min 1, max 5 - padrão: 3
- `tone`: opcional, enum (`conversational`, `professional`, `casual`, `energetic`) - padrão: `conversational`
- `includeHooks`: opcional, boolean - padrão: `true`

#### Response Success (202 Accepted)

```json
{
  "success": true,
  "message": "Geração de variações iniciada",
  "data": {
    "jobId": "variations-job-123",
    "estimatedTime": 45
  }
}
```

---

### 4. Obter Variações Geradas

**GET** `/api/ai/variations/:jobId`

Retorna as variações geradas por um job.

#### Headers

```
Authorization: Bearer {accessToken}
```

#### Response Success (200 OK)

```json
{
  "success": true,
  "data": {
    "jobId": "variations-job-123",
    "status": "completed",
    "variations": [
      {
        "id": "var-1",
        "title": "5 Exercícios que Vão Transformar Seu Corpo em 30 Dias",
        "hook": "Você sabia que apenas 5 exercícios podem mudar completamente seu físico?",
        "script": "Olá! Hoje vou te mostrar 5 exercícios que transformaram completamente meu corpo...",
        "keyPoints": [
          "Foco em exercícios compostos",
          "Progressão gradual",
          "Consistência é fundamental"
        ],
        "tone": "conversational",
        "estimatedDuration": 45,
        "createdAt": "2024-01-15T11:30:00Z"
      },
      {
        "id": "var-2",
        "title": "Os 5 Exercícios Mais Eficazes para Transformação Corporal",
        "hook": "Depois de testar centenas de exercícios, esses 5 foram os que realmente funcionaram",
        "script": "Oi pessoal! Depois de muito tempo testando diferentes treinos...",
        "keyPoints": [
          "Exercícios testados e aprovados",
          "Resultados reais em 30 dias",
          "Sem equipamentos caros"
        ],
        "tone": "energetic",
        "estimatedDuration": 50,
        "createdAt": "2024-01-15T11:30:00Z"
      }
    ]
  }
}
```

---

### 5. Obter Recomendações Personalizadas

**GET** `/api/ai/recommendations`

Retorna recomendações personalizadas baseadas no histórico do usuário.

#### Headers

```
Authorization: Bearer {accessToken}
```

#### Query Parameters

- `accountId` (opcional): Filtrar por conta
- `type` (opcional): Tipo de recomendação (`content`, `timing`, `format`, `hook`) - padrão: `all`
- `limit` (opcional): Número de recomendações - padrão: 10, máximo: 50

#### Response Success (200 OK)

```json
{
  "success": true,
  "data": {
    "recommendations": [
      {
        "id": "rec-1",
        "type": "content",
        "priority": "high",
        "title": "Experimentar formato 'Tutorial'",
        "description": "Seus tutoriais têm 2.3x mais compartilhamentos que outros formatos. Considere aumentar a frequência.",
        "data": {
          "currentFrequency": "2 por semana",
          "recommendedFrequency": "4 por semana",
          "expectedImpact": "+45% shares"
        }
      },
      {
        "id": "rec-2",
        "type": "timing",
        "priority": "medium",
        "title": "Publicar às 10h da manhã",
        "description": "Posts publicados entre 9h-11h têm 35% mais engagement que a média.",
        "data": {
          "bestTimes": ["10:00", "14:00", "18:00"],
          "currentAverage": "15:00",
          "expectedImpact": "+35% engagement"
        }
      },
      {
        "id": "rec-3",
        "type": "hook",
        "priority": "high",
        "title": "Usar mais hooks de 'Pergunta Chocante'",
        "description": "Hooks deste tipo têm 2.3x mais probabilidade de serem compartilhados.",
        "data": {
          "currentUsage": "30%",
          "recommendedUsage": "50%",
          "expectedImpact": "+60% shares"
        }
      }
    ],
    "generatedAt": "2024-01-15T12:00:00Z"
  }
}
```

---

### 6. Analisar URL Externa

**POST** `/api/ai/analyze-url`

Analisa um conteúdo do Instagram através de URL (para análise de concorrentes ou referências).

#### Headers

```
Authorization: Bearer {accessToken}
```

#### Request Body

```json
{
  "url": "https://www.instagram.com/p/ABC123/",
  "analysisType": "quick"
}
```

#### Validações

- `url`: obrigatório, URL válida do Instagram
- `analysisType`: opcional, enum (`quick`, `full`) - padrão: `quick`

#### Response Success (202 Accepted)

```json
{
  "success": true,
  "message": "Análise iniciada",
  "data": {
    "jobId": "url-analysis-job-123"
  }
}
```

---

## 🤖 Prompts e Templates de IA

### Template de Análise Completa

```
Analise o seguinte conteúdo do Instagram:

Título: {title}
Caption: {caption}
Tipo: {mediaType}
Formato: {formato}
Duração: {durationSec} segundos

Métricas:
- Views: {views}
- Likes: {likes}
- Comments: {comments}
- Shares: {shares}
- Saves: {saves}
- Retenção 3s: {ret3s}%
- Retenção 8s: {ret8s}%
- Watch Time Médio: {avgWatchPct}%

Benchmarks do Setor ({sector}):
- Média de Views: {avgViews}
- Média de Engagement: {avgEngagement}%
- Média de Shares: {avgShares}

Forneça:
1. Análise de pontos fortes
2. Análise de pontos fracos
3. Recomendações específicas e acionáveis
4. Comparação com benchmarks
5. Sugestões de melhorias
```

### Template de Geração de Variações

```
Baseado no seguinte conteúdo:

Título: {title}
Roteiro: {script}
Formato: {formato}
Público-alvo: {targetAudience}

Gere {numberOfVariations} variações do roteiro com:
- Tom: {tone}
- Hooks diferentes e impactantes
- Estrutura similar mas com abordagens distintas
- Foco em diferentes benefícios ou ângulos

Cada variação deve incluir:
- Título alternativo
- Hook inicial (primeiros 3 segundos)
- Roteiro completo
- Pontos-chave principais
```

---

## 📊 Modelo de Dados

### Tabela: ai_analyses

```sql
CREATE TABLE ai_analyses (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    content_id UUID REFERENCES content(id) ON DELETE CASCADE,
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    job_id VARCHAR(100) UNIQUE,
    status VARCHAR(20) NOT NULL DEFAULT 'queued' CHECK (status IN ('queued', 'processing', 'completed', 'failed')),
    analysis_type VARCHAR(20) DEFAULT 'full' CHECK (analysis_type IN ('quick', 'full')),
    recommendations JSONB DEFAULT '[]',
    insights JSONB DEFAULT '{}',
    performance_analysis JSONB DEFAULT '{}',
    benchmarks JSONB DEFAULT '{}',
    analysis_text TEXT,
    error_message TEXT,
    created_at TIMESTAMP DEFAULT NOW(),
    completed_at TIMESTAMP
);

CREATE INDEX idx_ai_analyses_content_id ON ai_analyses(content_id);
CREATE INDEX idx_ai_analyses_user_id ON ai_analyses(user_id);
CREATE INDEX idx_ai_analyses_job_id ON ai_analyses(job_id);
CREATE INDEX idx_ai_analyses_status ON ai_analyses(status);
```

### Tabela: ai_variations

```sql
CREATE TABLE ai_variations (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    job_id VARCHAR(100) NOT NULL,
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    content_id UUID REFERENCES content(id) ON DELETE SET NULL,
    title VARCHAR(255) NOT NULL,
    hook TEXT,
    script TEXT NOT NULL,
    key_points TEXT[] DEFAULT '{}',
    tone VARCHAR(50),
    estimated_duration INTEGER,
    created_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_ai_variations_job_id ON ai_variations(job_id);
CREATE INDEX idx_ai_variations_user_id ON ai_variations(user_id);
CREATE INDEX idx_ai_variations_content_id ON ai_variations(content_id);
```

---

## 🧪 Exemplos de Uso

### Analisar Conteúdo

```typescript
const analyzeContent = async (contentId: string) => {
  const response = await fetch('/api/ai/analyze', {
    method: 'POST',
    headers: {
      'Authorization': `Bearer ${accessToken}`,
      'Content-Type': 'application/json'
    },
    body: JSON.stringify({
      contentId,
      analysisType: 'full',
      includeRecommendations: true,
      includeInsights: true
    })
  });
  
  const { jobId } = await response.json();
  
  // Verificar status
  const checkStatus = async () => {
    const statusResponse = await fetch(`/api/ai/analyze/${jobId}/status`, {
      headers: {
        'Authorization': `Bearer ${accessToken}`
      }
    });
    
    const { status, result } = await statusResponse.json();
    
    if (status === 'completed') {
      console.log('Análise:', result);
    } else {
      setTimeout(checkStatus, 3000);
    }
  };
  
  checkStatus();
};
```

### Gerar Variações

```typescript
const generateVariations = async (contentId: string, prompt: string) => {
  const response = await fetch('/api/ai/generate-variations', {
    method: 'POST',
    headers: {
      'Authorization': `Bearer ${accessToken}`,
      'Content-Type': 'application/json'
    },
    body: JSON.stringify({
      contentId,
      prompt,
      numberOfVariations: 3,
      tone: 'conversational',
      includeHooks: true
    })
  });
  
  const { jobId } = await response.json();
  
  // Aguardar e obter variações
  const getVariations = async () => {
    const variationsResponse = await fetch(`/api/ai/variations/${jobId}`, {
      headers: {
        'Authorization': `Bearer ${accessToken}`
      }
    });
    
    const { status, variations } = await variationsResponse.json();
    
    if (status === 'completed') {
      return variations;
    } else {
      setTimeout(getVariations, 3000);
    }
  };
  
  return getVariations();
};
```

---

## 📝 Códigos de Erro

| Código | Descrição |
|--------|-----------|
| `CONTENT_NOT_FOUND` | Conteúdo não encontrado |
| `ANALYSIS_IN_PROGRESS` | Análise já em andamento |
| `ANALYSIS_FAILED` | Falha na análise |
| `INVALID_URL` | URL inválida |
| `AI_SERVICE_ERROR` | Erro no serviço de IA |
| `RATE_LIMIT_EXCEEDED` | Limite de requisições de IA excedido |
| `INVALID_PROMPT` | Prompt inválido ou muito curto |

