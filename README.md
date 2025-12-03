# Proof Social Planner - Documentação do Backend

Repositório com a documentação completa do backend necessário para o **Proof Social App** - uma plataforma de gestão e análise de performance para criadores de conteúdo e agências.

## 📚 Sobre

Este repositório contém toda a especificação técnica, arquitetura, APIs e planos de desenvolvimento do backend do Proof Social App. A documentação foi criada para servir como guia completo para a implementação do sistema.

## 📁 Estrutura

```
.
└── backend/
    ├── README.md                          # Índice geral e guia rápido
    ├── 00-ARQUITETURA-GERAL.md            # Arquitetura do sistema
    ├── 01-PLANO-DESENVOLVIMENTO.md        # Plano em etapas
    ├── 02-AUTENTICACAO-AUTORIZACAO.md     # Módulo de autenticação
    ├── 03-GERENCIAMENTO-USUARIOS.md       # Módulo de usuários
    ├── 04-INTEGRACAO-SOCIAL.md            # Integração Instagram
    ├── 05-BIBLIOTECA-CONTEUDO.md          # Biblioteca de conteúdo
    ├── 06-CALENDARIO-EDITORIAL.md         # Calendário editorial
    ├── 07-IA-GERACAO-CONTEUDO.md          # IA e geração de conteúdo
    └── 08-DASHBOARD-METRICAS.md           # Dashboard e métricas
```

## 🚀 Início Rápido

1. **Leia primeiro**: [Arquitetura Geral](./backend/00-ARQUITETURA-GERAL.md)
2. **Planejamento**: [Plano de Desenvolvimento](./backend/01-PLANO-DESENVOLVIMENTO.md)
3. **Implementação**: Siga os módulos na ordem sugerida

## 📋 Módulos Documentados

### Core
- ✅ **Autenticação e Autorização** - Sistema completo de login, JWT, refresh tokens
- ✅ **Gerenciamento de Usuários** - CRUD, perfis, agências (multi-tenant)

### Integrações
- ✅ **Redes Sociais** - OAuth Instagram, sincronização, tokens
- ✅ **Biblioteca de Conteúdo** - Sincronização, filtros, busca, métricas

### Funcionalidades
- ✅ **Calendário Editorial** - Agendamento, publicação automática
- ✅ **IA e Geração** - Análise com IA, variações, recomendações
- ✅ **Dashboard** - KPIs, gráficos, benchmarks, auditoria

## 🛠️ Stack Tecnológica

- **Backend**: Node.js + TypeScript + Express.js
- **Banco de Dados**: PostgreSQL + Redis
- **ORM**: Prisma ou TypeORM
- **Autenticação**: JWT + OAuth2
- **IA**: OpenAI ou Anthropic Claude
- **Fila de Jobs**: Bull + Redis
- **Storage**: AWS S3 / Google Cloud Storage

## 📊 Características da Documentação

- ✅ **Diagramas Mermaid** - Arquitetura, fluxos, sequências, ER
- ✅ **APIs Completas** - Todos os endpoints documentados
- ✅ **Exemplos de Código** - TypeScript para cada funcionalidade
- ✅ **Modelos de Dados** - Schemas SQL completos
- ✅ **Segurança** - Autenticação, autorização, rate limiting
- ✅ **Processamento Assíncrono** - Jobs, workers, filas

## 📖 Documentação Completa

Consulte o [README do backend](./backend/README.md) para o índice completo e detalhes de cada módulo.

## 🔗 Links Úteis

- [Instagram Graph API](https://developers.facebook.com/docs/instagram-api)
- [OpenAI API](https://platform.openai.com/docs)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)

## 📝 Licença

Este repositório contém documentação técnica. Consulte os termos de uso do projeto Proof Social App.

---

**Última atualização**: Janeiro 2024  
**Versão**: 1.0

