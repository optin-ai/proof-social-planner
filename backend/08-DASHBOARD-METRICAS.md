# Módulo de Dashboard e Métricas

## 📋 Visão Geral

Este módulo fornece dashboards com KPIs, gráficos, análises comparativas e relatórios agregados. Permite visualização de performance geral, comparação com benchmarks e identificação de tendências.

## 🏗️ Arquitetura do Módulo

```mermaid
graph TB
    A[Cliente] -->|GET /dashboard/overview| B[Dashboard Controller]
    A -->|GET /dashboard/kpis| B
    A -->|GET /dashboard/charts| B
    A -->|GET /dashboard/benchmarks| B
    
    B --> C[Dashboard Service]
    C --> D[Analytics Service]
    C --> E[Content Repository]
    C --> F[Metrics Repository]
    
    D --> G[(PostgreSQL)]
    E --> G
    F --> G
    C --> H[Redis Cache]
```

## 📡 Endpoints da API

### 1. Overview do Dashboard

**GET** `/api/dashboard/overview`

Retorna visão geral completa do dashboard com todos os KPIs principais.

#### Headers

```
Authorization: Bearer {accessToken}
```

#### Query Parameters

- `accountId` (opcional): Filtrar por conta (ou `all` para todas)
- `period` (opcional): Período (`7d`, `30d`, `90d`, `all`) - padrão: `30d`
- `compareWith` (opcional): Comparar com período anterior (`true`, `false`) - padrão: `true`

#### Response Success (200 OK)

```json
{
  "success": true,
  "data": {
    "period": {
      "from": "2023-12-16",
      "to": "2024-01-15",
      "label": "Últimos 30 dias"
    },
    "kpis": {
      "totalViews": {
        "value": 1250000,
        "change": "+28.4%",
        "changeType": "increase",
        "previousValue": 975000,
        "trend": "up"
      },
      "totalEngagement": {
        "value": 125000,
        "change": "+15.2%",
        "changeType": "increase",
        "previousValue": 108500,
        "trend": "up"
      },
      "totalShares": {
        "value": 5750,
        "change": "+38.5%",
        "changeType": "increase",
        "previousValue": 4150,
        "trend": "up"
      },
      "totalSaves": {
        "value": 23400,
        "change": "+12.3%",
        "changeType": "increase",
        "previousValue": 20850,
        "trend": "up"
      },
      "followerGrowth": {
        "value": 1250,
        "change": "+8.5%",
        "changeType": "increase",
        "previousValue": 1150,
        "trend": "up"
      },
      "averageEngagementRate": {
        "value": 4.2,
        "change": "+0.3%",
        "changeType": "increase",
        "previousValue": 3.9,
        "trend": "up"
      },
      "sharesPerThousandViews": {
        "value": 4.6,
        "change": "+38%",
        "changeType": "increase",
        "previousValue": 3.3,
        "trend": "up"
      },
      "savesPerThousandViews": {
        "value": 18.7,
        "change": "-5.2%",
        "changeType": "decrease",
        "previousValue": 19.7,
        "trend": "down"
      }
    },
    "topPerformers": {
      "byViews": [
        {
          "id": "v4",
          "title": "Transformação em 90 Dias",
          "views": 156000,
          "engagement": 1240
        }
      ],
      "byEngagement": [
        {
          "id": "v1",
          "title": "5 Exercícios que Transformaram",
          "engagement": 10268,
          "engagementRate": 8.2
        }
      ],
      "byShares": [
        {
          "id": "v4",
          "title": "Transformação em 90 Dias",
          "shares": 342,
          "sharesPerThousand": 2.2
        }
      ]
    },
    "insights": [
      {
        "type": "positive",
        "title": "Crescimento em Compartilhamentos",
        "message": "Compartilhamentos aumentaram 38.5% em relação ao período anterior, indicando maior valor percebido do conteúdo."
      },
      {
        "type": "warning",
        "title": "Taxa de Saves em Queda",
        "message": "Saves por mil views diminuíram 5.2%. Considere adicionar mais conteúdo educacional ou dicas práticas."
      }
    ]
  }
}
```

---

### 2. KPIs Detalhados

**GET** `/api/dashboard/kpis`

Retorna KPIs com mais detalhamento e histórico.

#### Headers

```
Authorization: Bearer {accessToken}
```

#### Query Parameters

- `accountId` (opcional): Filtrar por conta
- `period` (opcional): Período
- `metrics` (opcional): Lista de métricas específicas (separadas por vírgula)

#### Response Success (200 OK)

```json
{
  "success": true,
  "data": {
    "kpis": {
      "views": {
        "current": 1250000,
        "previous": 975000,
        "change": 28.4,
        "changeType": "increase",
        "history": [
          { "date": "2024-01-15", "value": 1250000 },
          { "date": "2024-01-14", "value": 1200000 }
        ]
      },
      "engagement": {
        "current": 125000,
        "previous": 108500,
        "change": 15.2,
        "changeType": "increase",
        "rate": 4.2
      }
    },
    "calculatedMetrics": {
      "engagementRate": 4.2,
      "sharesPerThousandViews": 4.6,
      "savesPerThousandViews": 18.7,
      "averageWatchTime": 78.5,
      "retention3s": 82.3,
      "retention8s": 68.5
    }
  }
}
```

---

### 3. Dados para Gráficos

**GET** `/api/dashboard/charts`

Retorna dados formatados para gráficos (linha, barra, pizza).

#### Headers

```
Authorization: Bearer {accessToken}
```

#### Query Parameters

- `accountId` (opcional): Filtrar por conta
- `period` (opcional): Período
- `chartType` (opcional): Tipo de gráfico (`views`, `engagement`, `shares`, `saves`, `formats`, `visualStyles`, `hookTypes`) - padrão: `views`
- `granularity` (opcional): Granularidade (`day`, `week`, `month`) - padrão: `day`

#### Response Success (200 OK) - Gráfico de Views

```json
{
  "success": true,
  "data": {
    "chartType": "views",
    "granularity": "day",
    "period": {
      "from": "2023-12-16",
      "to": "2024-01-15"
    },
    "data": [
      {
        "date": "2024-01-15",
        "views": 45000,
        "engagement": 4500,
        "shares": 135,
        "saves": 840
      },
      {
        "date": "2024-01-14",
        "views": 42000,
        "engagement": 4200,
        "shares": 126,
        "saves": 780
      }
    ],
    "totals": {
      "views": 1250000,
      "engagement": 125000,
      "shares": 5750,
      "saves": 23400
    }
  }
}
```

#### Response Success (200 OK) - Gráfico por Formato

```json
{
  "success": true,
  "data": {
    "chartType": "formats",
    "data": [
      {
        "format": "tutorial",
        "count": 80,
        "totalViews": 500000,
        "totalEngagement": 50000,
        "averageEngagementRate": 5.2
      },
      {
        "format": "dica-rapida",
        "count": 60,
        "totalViews": 400000,
        "totalEngagement": 35000,
        "averageEngagementRate": 4.1
      },
      {
        "format": "educativo",
        "count": 45,
        "totalViews": 200000,
        "totalEngagement": 25000,
        "averageEngagementRate": 3.8
      },
      {
        "format": "transformacao",
        "count": 60,
        "totalViews": 150000,
        "totalEngagement": 15000,
        "averageEngagementRate": 4.5
      }
    ]
  }
}
```

---

### 4. Comparação com Benchmarks

**GET** `/api/dashboard/benchmarks`

Compara performance do usuário com benchmarks do setor.

#### Headers

```
Authorization: Bearer {accessToken}
```

#### Query Parameters

- `accountId` (opcional): Filtrar por conta
- `period` (opcional): Período
- `sector` (opcional): Setor para comparação (usa setor da conta se não fornecido)

#### Response Success (200 OK)

```json
{
  "success": true,
  "data": {
    "sector": "fitness",
    "period": {
      "from": "2023-12-16",
      "to": "2024-01-15"
    },
    "comparisons": {
      "reach": {
        "user": 42000,
        "benchmark": 42000,
        "difference": 0,
        "percentage": 100,
        "status": "average"
      },
      "engagement": {
        "user": 11200,
        "benchmark": 11200,
        "difference": 0,
        "percentage": 100,
        "status": "average"
      },
      "shares": {
        "user": 980,
        "benchmark": 980,
        "difference": 0,
        "percentage": 100,
        "status": "average"
      },
      "sharesPerThousandViews": {
        "user": 4.6,
        "benchmark": 3.8,
        "difference": 0.8,
        "percentage": 121,
        "status": "above_average"
      },
      "savesPerThousandViews": {
        "user": 9.2,
        "benchmark": 9.2,
        "difference": 0,
        "percentage": 100,
        "status": "average"
      },
      "engagementRate": {
        "user": 4.2,
        "benchmark": 4.2,
        "difference": 0,
        "percentage": 100,
        "status": "average"
      },
      "followerGrowth": {
        "user": 285,
        "benchmark": 285,
        "difference": 0,
        "percentage": 100,
        "status": "average"
      }
    },
    "summary": {
      "aboveAverage": 1,
      "average": 6,
      "belowAverage": 0,
      "overallPerformance": "average"
    }
  }
}
```

---

### 5. Auditoria Visual (Insights Automáticos)

**GET** `/api/dashboard/audit`

Retorna análise automática e insights sobre performance geral.

#### Headers

```
Authorization: Bearer {accessToken}
```

#### Query Parameters

- `accountId` (opcional): Filtrar por conta
- `period` (opcional): Período

#### Response Success (200 OK)

```json
{
  "success": true,
  "data": {
    "verdict": {
      "overall": "positive",
      "score": 8.5,
      "summary": "O perfil demonstrou crescimento consistente em compartilhamentos (+28.4%), indicando que o conteúdo está gerando valor suficiente para os usuários distribuírem organicamente."
    },
    "keyFindings": [
      {
        "type": "positive",
        "title": "Crescimento em Compartilhamentos",
        "description": "A taxa de 4.6 compartilhamentos por mil visualizações está 38% acima da média do setor.",
        "impact": "high",
        "data": {
          "current": 4.6,
          "benchmark": 3.8,
          "difference": 0.8
        }
      },
      {
        "type": "insight",
        "title": "Reels Performam Melhor",
        "description": "Posts do tipo Reels apresentam 3.8x mais compartilhamentos que conteúdo estático.",
        "impact": "medium",
        "recommendation": "Aumentar frequência de Reels"
      },
      {
        "type": "pattern",
        "title": "Hooks Eficazes",
        "description": "Vídeos com hooks de 'pergunta-chocante' nos primeiros 3 segundos têm 2.3x mais probabilidade de serem compartilhados.",
        "impact": "high",
        "recommendation": "Manter e replicar este padrão"
      }
    ],
    "trends": {
      "views": "increasing",
      "engagement": "increasing",
      "shares": "increasing",
      "saves": "stable"
    },
    "basedOn": {
      "dataPoints": 2847,
      "lastUpdate": "2024-01-15T12:00:00Z"
    }
  }
}
```

---

### 6. Estatísticas por Conta (Agency View)

**GET** `/api/dashboard/agency`

Retorna estatísticas agregadas para todas as contas (visão de agência).

#### Headers

```
Authorization: Bearer {accessToken}
```

#### Query Parameters

- `period` (opcional): Período

#### Response Success (200 OK)

```json
{
  "success": true,
  "data": {
    "totalAccounts": 3,
    "totalContent": 735,
    "aggregated": {
      "totalViews": 3750000,
      "totalEngagement": 375000,
      "totalShares": 17250,
      "totalSaves": 70200,
      "followerGrowth": 3750
    },
    "byAccount": [
      {
        "accountId": "660e8400-e29b-41d4-a716-446655440000",
        "username": "@optin.ag",
        "views": 1250000,
        "engagement": 125000,
        "shares": 5750,
        "saves": 23400,
        "followerGrowth": 1250,
        "performance": "above_average"
      },
      {
        "accountId": "770e8400-e29b-41d4-a716-446655440001",
        "username": "@blok.agency",
        "views": 1500000,
        "engagement": 150000,
        "shares": 6750,
        "saves": 30000,
        "followerGrowth": 1500,
        "performance": "above_average"
      },
      {
        "accountId": "880e8400-e29b-41d4-a716-446655440002",
        "username": "@cliente.fit.equip",
        "views": 1000000,
        "engagement": 100000,
        "shares": 4750,
        "saves": 16800,
        "followerGrowth": 1000,
        "performance": "average"
      }
    ],
    "topPerformers": {
      "byViews": [
        {
          "accountId": "770e8400-e29b-41d4-a716-446655440001",
          "username": "@blok.agency",
          "views": 1500000
        }
      ],
      "byEngagement": [
        {
          "accountId": "770e8400-e29b-41d4-a716-446655440001",
          "username": "@blok.agency",
          "engagement": 150000
        }
      ]
    }
  }
}
```

---

## 📊 Cálculos e Métricas

### KPIs Calculados

1. **Engagement Rate**: `(likes + comments + shares + saves) / views * 100`
2. **Shares per Thousand Views**: `(shares / views) * 1000`
3. **Saves per Thousand Views**: `(saves / views) * 1000`
4. **Average Watch Time**: Média de `avgWatchPct` de todos os vídeos
5. **Retention 3s**: Média de `ret3s`
6. **Retention 8s**: Média de `ret8s`
7. **CTR**: Média de `ctr`

### Comparações Temporais

- Comparação com período anterior (mesmo tamanho)
- Cálculo de percentual de mudança
- Identificação de tendências (up, down, stable)

### Benchmarks do Setor

Benchmarks pré-definidos por setor:
- `fitness`: Fitness & Bem-Estar
- `lifestyle`: Lifestyle
- `negocios`: Negócios & Educação
- `agencia`: Agências & Marketing

---

## 🧪 Exemplos de Uso

### Obter Overview do Dashboard

```typescript
const getDashboardOverview = async (accountId?: string) => {
  const params = new URLSearchParams({
    period: '30d',
    compareWith: 'true'
  });
  
  if (accountId) {
    params.append('accountId', accountId);
  }
  
  const response = await fetch(`/api/dashboard/overview?${params}`, {
    headers: {
      'Authorization': `Bearer ${accessToken}`
    }
  });
  
  return await response.json();
};
```

### Obter Dados para Gráfico

```typescript
const getChartData = async (
  chartType: string,
  period: string = '30d'
) => {
  const response = await fetch(
    `/api/dashboard/charts?chartType=${chartType}&period=${period}`,
    {
      headers: {
        'Authorization': `Bearer ${accessToken}`
      }
    }
  );
  
  return await response.json();
};
```

### Comparar com Benchmarks

```typescript
const getBenchmarks = async (accountId?: string) => {
  const params = new URLSearchParams({
    period: '30d'
  });
  
  if (accountId) {
    params.append('accountId', accountId);
  }
  
  const response = await fetch(`/api/dashboard/benchmarks?${params}`, {
    headers: {
      'Authorization': `Bearer ${accessToken}`
    }
  });
  
  return await response.json();
};
```

---

## 📝 Códigos de Erro

| Código | Descrição |
|--------|-----------|
| `INVALID_PERIOD` | Período inválido |
| `INVALID_CHART_TYPE` | Tipo de gráfico inválido |
| `NO_DATA_AVAILABLE` | Não há dados disponíveis para o período |
| `ACCOUNT_NOT_FOUND` | Conta não encontrada |
| `INSUFFICIENT_DATA` | Dados insuficientes para análise |

---

## 🔄 Cache

Para melhorar performance, os dados do dashboard são cacheados:

- **Cache de KPIs**: 5 minutos
- **Cache de Gráficos**: 10 minutos
- **Cache de Benchmarks**: 1 hora
- **Cache de Auditoria**: 15 minutos

Cache invalidado quando:
- Nova sincronização de conteúdo é concluída
- Novo conteúdo é publicado
- Métricas são atualizadas

