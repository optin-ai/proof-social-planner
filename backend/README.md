# Documentação Completa do Backend - Proof Social App

## 📚 Índice da Documentação

Esta documentação completa descreve todos os aspectos do backend necessário para tornar o Proof Social App funcional.

### Documentos Principais

1. **[Arquitetura Geral](./00-ARQUITETURA-GERAL.md)**
   - Visão geral do sistema
   - Stack tecnológica
   - Arquitetura e diagramas
   - Modelo de dados principal
   - Fluxos de dados

2. **[Plano de Desenvolvimento](./01-PLANO-DESENVOLVIMENTO.md)**
   - Etapas de desenvolvimento
   - Cronograma e prioridades
   - Dependências entre módulos
   - Processo de desenvolvimento

### Módulos Funcionais

3. **[Autenticação e Autorização](./02-AUTENTICACAO-AUTORIZACAO.md)**
   - Sistema de login e registro
   - JWT tokens e refresh tokens
   - Middleware de autenticação
   - Recuperação de senha
   - APIs completas

4. **[Gerenciamento de Usuários](./03-GERENCIAMENTO-USUARIOS.md)**
   - CRUD de usuários
   - Perfis e configurações
   - Upload de avatar
   - Suporte a agências (multi-tenant)
   - APIs completas

5. **[Integração com Redes Sociais](./04-INTEGRACAO-SOCIAL.md)**
   - OAuth Instagram
   - Sincronização de contas
   - Gerenciamento de tokens
   - Sincronização automática
   - APIs completas

6. **[Biblioteca de Conteúdo](./05-BIBLIOTECA-CONTEUDO.md)**
   - Sincronização de conteúdo
   - Filtros avançados
   - Busca full-text
   - Métricas e analytics
   - APIs completas

7. **[Calendário Editorial](./06-CALENDARIO-EDITORIAL.md)**
   - Agendamento de posts
   - Visualização de calendário
   - Publicação automática
   - Gerenciamento de posts agendados
   - APIs completas

8. **[IA e Geração de Conteúdo](./07-IA-GERACAO-CONTEUDO.md)**
   - Análise de conteúdo com IA
   - Geração de variações
   - Recomendações personalizadas
   - Insights automáticos
   - APIs completas

9. **[Dashboard e Métricas](./08-DASHBOARD-METRICAS.md)**
   - KPIs e indicadores
   - Gráficos e visualizações
   - Comparação com benchmarks
   - Auditoria visual automática
   - APIs completas

## 🚀 Início Rápido

### Pré-requisitos

- Node.js 18+
- PostgreSQL 14+
- Redis 7+
- Conta no Facebook Developer (para Instagram API)
- Conta OpenAI ou Anthropic (para IA)

### Estrutura do Projeto

```
backend/
├── src/
│   ├── config/
│   ├── controllers/
│   ├── services/
│   ├── models/
│   ├── routes/
│   ├── middleware/
│   ├── utils/
│   ├── jobs/
│   ├── workers/
│   └── integrations/
├── prisma/
├── tests/
└── docs/
```

## 📋 Resumo das APIs

### Autenticação
- `POST /api/auth/register` - Registro de usuário
- `POST /api/auth/login` - Login
- `POST /api/auth/refresh` - Refresh token
- `POST /api/auth/forgot-password` - Recuperação de senha
- `POST /api/auth/reset-password` - Redefinição de senha
- `POST /api/auth/logout` - Logout

### Usuários
- `GET /api/users/me` - Perfil do usuário
- `PUT /api/users/me` - Atualizar perfil
- `POST /api/users/me/avatar` - Upload de avatar
- `PUT /api/users/me/password` - Alterar senha
- `GET /api/users/me/accounts` - Listar contas sociais
- `GET /api/users/me/stats` - Estatísticas do usuário

### Redes Sociais
- `GET /api/social/instagram/connect` - Iniciar conexão
- `GET /api/social/instagram/callback` - Callback OAuth
- `GET /api/social/accounts` - Listar contas
- `GET /api/social/accounts/:id` - Detalhes da conta
- `POST /api/social/accounts/:id/sync` - Sincronizar
- `GET /api/social/accounts/:id/sync/status` - Status da sincronização
- `DELETE /api/social/accounts/:id` - Desconectar

### Conteúdo
- `GET /api/content` - Listar conteúdo
- `GET /api/content/:id` - Detalhes do conteúdo
- `GET /api/content/:id/metrics` - Métricas do conteúdo
- `POST /api/content/:id/analyze` - Analisar com IA
- `GET /api/content/search` - Buscar conteúdo
- `GET /api/content/stats` - Estatísticas agregadas

### Calendário
- `GET /api/calendar/posts` - Listar posts agendados
- `GET /api/calendar/posts/:id` - Detalhes do post
- `POST /api/calendar/posts` - Criar post agendado
- `PUT /api/calendar/posts/:id` - Atualizar post
- `DELETE /api/calendar/posts/:id` - Deletar post
- `GET /api/calendar/view` - Visualização do calendário
- `POST /api/calendar/posts/:id/publish-now` - Publicar agora
- `GET /api/calendar/stats` - Estatísticas do calendário

### IA
- `POST /api/ai/analyze` - Analisar conteúdo
- `GET /api/ai/analyze/:jobId/status` - Status da análise
- `POST /api/ai/generate-variations` - Gerar variações
- `GET /api/ai/variations/:jobId` - Obter variações
- `GET /api/ai/recommendations` - Recomendações
- `POST /api/ai/analyze-url` - Analisar URL externa

### Dashboard
- `GET /api/dashboard/overview` - Overview completo
- `GET /api/dashboard/kpis` - KPIs detalhados
- `GET /api/dashboard/charts` - Dados para gráficos
- `GET /api/dashboard/benchmarks` - Comparação com benchmarks
- `GET /api/dashboard/audit` - Auditoria visual
- `GET /api/dashboard/agency` - Visão de agência

## 🔐 Segurança

- Autenticação JWT com refresh tokens
- Rate limiting por IP e usuário
- Validação de entrada em todas as rotas
- Criptografia de tokens armazenados
- HTTPS obrigatório em produção
- Sanitização de dados

## 📊 Banco de Dados

### Tabelas Principais

- `users` - Usuários do sistema
- `social_accounts` - Contas sociais conectadas
- `content` - Conteúdo sincronizado
- `content_metrics` - Métricas de conteúdo
- `calendar_posts` - Posts agendados
- `ai_analyses` - Análises de IA
- `ai_variations` - Variações geradas
- `agencies` - Agências (multi-tenant)
- `agency_members` - Membros de agências

## 🔄 Processamento Assíncrono

### Jobs e Workers

- **Sincronização de Conteúdo**: Busca posts do Instagram
- **Coleta de Métricas**: Atualiza métricas periodicamente
- **Publicação Agendada**: Publica posts no horário agendado
- **Análise com IA**: Processa análises de conteúdo
- **Renovação de Tokens**: Renova tokens expirados

## 📈 Performance

### Cache

- Redis para cache de dados frequentes
- Cache de KPIs: 5 minutos
- Cache de gráficos: 10 minutos
- Cache de benchmarks: 1 hora

### Otimizações

- Índices no banco de dados
- Paginação em todas as listagens
- Queries otimizadas
- Compressão de respostas

## 🧪 Testes

- Testes unitários para serviços
- Testes de integração para APIs
- Testes E2E para fluxos completos
- Cobertura mínima: 80%

## 📝 Convenções

### Códigos de Status HTTP

- `200 OK` - Sucesso
- `201 Created` - Recurso criado
- `202 Accepted` - Processamento assíncrono iniciado
- `400 Bad Request` - Dados inválidos
- `401 Unauthorized` - Não autenticado
- `403 Forbidden` - Sem permissão
- `404 Not Found` - Recurso não encontrado
- `500 Internal Server Error` - Erro do servidor

### Formato de Resposta

```json
{
  "success": true,
  "data": { ... },
  "message": "Mensagem opcional"
}
```

### Formato de Erro

```json
{
  "success": false,
  "error": {
    "code": "ERROR_CODE",
    "message": "Mensagem de erro",
    "details": [ ... ]
  }
}
```

## 🔗 Referências Externas

- [Instagram Graph API](https://developers.facebook.com/docs/instagram-api)
- [OpenAI API](https://platform.openai.com/docs)
- [Anthropic Claude API](https://docs.anthropic.com)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)
- [Redis Documentation](https://redis.io/docs/)

## 📞 Suporte

Para dúvidas ou problemas:
1. Consulte a documentação específica de cada módulo
2. Verifique os exemplos de uso
3. Revise os códigos de erro
4. Consulte os diagramas de fluxo

---

**Última atualização**: Janeiro 2024  
**Versão da Documentação**: 1.0

