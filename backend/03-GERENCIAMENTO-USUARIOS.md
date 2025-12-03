# Módulo de Gerenciamento de Usuários

## 📋 Visão Geral

Este módulo gerencia operações CRUD de usuários, perfis, configurações e suporte a agências (multi-tenant). Permite que usuários gerenciem suas informações pessoais e preferências.

## 🏗️ Arquitetura do Módulo

```mermaid
graph TB
    A[Cliente] -->|GET /users/me| B[User Controller]
    A -->|PUT /users/me| B
    A -->|POST /users/avatar| B
    A -->|GET /users/accounts| B
    
    B --> C[User Service]
    C --> D[User Repository]
    C --> E[Storage Service]
    C --> F[Validation Service]
    
    D --> G[(PostgreSQL)]
    E --> H[Cloud Storage]
```

## 📡 Endpoints da API

### 1. Obter Perfil do Usuário Atual

**GET** `/api/users/me`

Retorna os dados do usuário autenticado.

#### Headers

```
Authorization: Bearer {accessToken}
```

#### Response Success (200 OK)

```json
{
  "success": true,
  "data": {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "name": "João Silva",
    "email": "joao@example.com",
    "agencyName": "Minha Agência",
    "role": "user",
    "avatar": "https://storage.example.com/avatars/user.jpg",
    "preferences": {
      "theme": "light",
      "language": "pt-BR",
      "notifications": {
        "email": true,
        "push": true
      }
    },
    "createdAt": "2024-01-15T10:30:00Z",
    "updatedAt": "2024-01-15T10:30:00Z"
  }
}
```

---

### 2. Atualizar Perfil

**PUT** `/api/users/me`

Atualiza os dados do perfil do usuário autenticado.

#### Headers

```
Authorization: Bearer {accessToken}
```

#### Request Body

```json
{
  "name": "João Silva Santos",
  "agencyName": "Nova Agência",
  "preferences": {
    "theme": "dark",
    "language": "pt-BR",
    "notifications": {
      "email": true,
      "push": false
    }
  }
}
```

#### Validações

- `name`: opcional, string, min 3 caracteres, max 100
- `agencyName`: opcional, string, max 100 caracteres
- `preferences`: opcional, objeto com estrutura válida

#### Response Success (200 OK)

```json
{
  "success": true,
  "data": {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "name": "João Silva Santos",
    "email": "joao@example.com",
    "agencyName": "Nova Agência",
    "role": "user",
    "avatar": "https://storage.example.com/avatars/user.jpg",
    "preferences": {
      "theme": "dark",
      "language": "pt-BR",
      "notifications": {
        "email": true,
        "push": false
      }
    },
    "updatedAt": "2024-01-15T11:00:00Z"
  }
}
```

---

### 3. Upload de Avatar

**POST** `/api/users/me/avatar`

Faz upload de uma imagem de avatar para o usuário.

#### Headers

```
Authorization: Bearer {accessToken}
Content-Type: multipart/form-data
```

#### Request Body (Form Data)

```
avatar: [arquivo de imagem]
```

#### Validações

- Arquivo deve ser uma imagem (JPEG, PNG, WebP)
- Tamanho máximo: 5MB
- Dimensões recomendadas: 400x400px
- Será redimensionado automaticamente

#### Response Success (200 OK)

```json
{
  "success": true,
  "data": {
    "avatar": "https://storage.example.com/avatars/550e8400-e29b-41d4-a716-446655440000.jpg",
    "updatedAt": "2024-01-15T11:00:00Z"
  }
}
```

---

### 4. Alterar Senha

**PUT** `/api/users/me/password`

Altera a senha do usuário autenticado.

#### Headers

```
Authorization: Bearer {accessToken}
```

#### Request Body

```json
{
  "currentPassword": "SenhaAtual123!",
  "newPassword": "NovaSenhaSegura123!",
  "confirmPassword": "NovaSenhaSegura123!"
}
```

#### Validações

- `currentPassword`: obrigatório, deve ser a senha atual
- `newPassword`: obrigatório, mesma validação de senha do registro
- `confirmPassword`: obrigatório, deve ser igual a `newPassword`

#### Response Success (200 OK)

```json
{
  "success": true,
  "message": "Senha alterada com sucesso"
}
```

#### Response Error (400 Bad Request)

```json
{
  "success": false,
  "error": {
    "code": "INVALID_CURRENT_PASSWORD",
    "message": "Senha atual incorreta"
  }
}
```

---

### 5. Listar Contas Sociais do Usuário

**GET** `/api/users/me/accounts`

Retorna todas as contas sociais conectadas do usuário.

#### Headers

```
Authorization: Bearer {accessToken}
```

#### Query Parameters

- `platform` (opcional): Filtrar por plataforma (`instagram`, `tiktok`, etc)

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
        "connectedAt": "2024-01-10T10:00:00Z",
        "lastSyncAt": "2024-01-15T09:30:00Z"
      }
    ],
    "total": 1
  }
}
```

---

### 6. Obter Estatísticas do Usuário

**GET** `/api/users/me/stats`

Retorna estatísticas agregadas do usuário.

#### Headers

```
Authorization: Bearer {accessToken}
```

#### Query Parameters

- `period` (opcional): Período (`7d`, `30d`, `90d`, `all`) - padrão: `30d`

#### Response Success (200 OK)

```json
{
  "success": true,
  "data": {
    "totalAccounts": 3,
    "totalContent": 245,
    "totalViews": 1250000,
    "totalEngagement": 125000,
    "averageEngagementRate": 4.2,
    "followerGrowth": 1250,
    "topPerformingContent": 12,
    "period": "30d"
  }
}
```

---

### 7. Deletar Conta

**DELETE** `/api/users/me`

Deleta permanentemente a conta do usuário.

#### Headers

```
Authorization: Bearer {accessToken}
```

#### Request Body

```json
{
  "password": "SenhaAtual123!",
  "confirm": true
}
```

#### Validações

- `password`: obrigatório, deve ser a senha atual
- `confirm`: obrigatório, deve ser `true`

#### Response Success (200 OK)

```json
{
  "success": true,
  "message": "Conta deletada com sucesso"
}
```

**Nota**: Esta ação é irreversível e deletará todos os dados do usuário.

---

## 🏢 Suporte a Agências (Multi-Tenant)

### 8. Criar Agência

**POST** `/api/agencies`

Cria uma nova agência (apenas para usuários com role `agency` ou `admin`).

#### Headers

```
Authorization: Bearer {accessToken}
```

#### Request Body

```json
{
  "name": "Minha Agência Digital",
  "description": "Agência especializada em marketing digital",
  "website": "https://minhaagencia.com"
}
```

#### Response Success (201 Created)

```json
{
  "success": true,
  "data": {
    "id": "770e8400-e29b-41d4-a716-446655440000",
    "name": "Minha Agência Digital",
    "description": "Agência especializada em marketing digital",
    "website": "https://minhaagencia.com",
    "ownerId": "550e8400-e29b-41d4-a716-446655440000",
    "createdAt": "2024-01-15T12:00:00Z"
  }
}
```

---

### 9. Listar Membros da Agência

**GET** `/api/agencies/:agencyId/members`

Lista todos os membros de uma agência.

#### Headers

```
Authorization: Bearer {accessToken}
```

#### Permissões

- Usuário deve ser owner ou admin da agência

#### Response Success (200 OK)

```json
{
  "success": true,
  "data": {
    "members": [
      {
        "id": "550e8400-e29b-41d4-a716-446655440000",
        "name": "João Silva",
        "email": "joao@example.com",
        "role": "owner",
        "joinedAt": "2024-01-15T10:00:00Z"
      },
      {
        "id": "880e8400-e29b-41d4-a716-446655440000",
        "name": "Maria Santos",
        "email": "maria@example.com",
        "role": "member",
        "joinedAt": "2024-01-16T10:00:00Z"
      }
    ],
    "total": 2
  }
}
```

---

## 📊 Modelo de Dados

### Tabela: users (extensão)

```sql
-- Campos adicionais para o módulo de usuários
ALTER TABLE users ADD COLUMN IF NOT EXISTS preferences JSONB DEFAULT '{}';
ALTER TABLE users ADD COLUMN IF NOT EXISTS avatar_url TEXT;
ALTER TABLE users ADD COLUMN IF NOT EXISTS last_login TIMESTAMP;
```

### Tabela: agencies

```sql
CREATE TABLE agencies (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(100) NOT NULL,
    description TEXT,
    website VARCHAR(255),
    owner_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_agencies_owner_id ON agencies(owner_id);
```

### Tabela: agency_members

```sql
CREATE TABLE agency_members (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    agency_id UUID NOT NULL REFERENCES agencies(id) ON DELETE CASCADE,
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    role VARCHAR(20) DEFAULT 'member' CHECK (role IN ('owner', 'admin', 'member')),
    joined_at TIMESTAMP DEFAULT NOW(),
    
    UNIQUE(agency_id, user_id)
);

CREATE INDEX idx_agency_members_agency_id ON agency_members(agency_id);
CREATE INDEX idx_agency_members_user_id ON agency_members(user_id);
```

---

## 🔐 Permissões e Autorização

### Roles

- **user**: Usuário padrão, pode gerenciar apenas seu próprio perfil
- **agency**: Usuário de agência, pode gerenciar agência e membros
- **admin**: Administrador do sistema, acesso total

### Regras de Acesso

1. Usuários só podem editar seu próprio perfil
2. Owners de agência podem gerenciar membros
3. Admins podem gerenciar qualquer usuário
4. Deleção de conta requer confirmação com senha

---

## 🧪 Exemplos de Uso

### Atualizar Perfil

```typescript
const updateProfile = async (accessToken: string) => {
  const response = await fetch('/api/users/me', {
    method: 'PUT',
    headers: {
      'Authorization': `Bearer ${accessToken}`,
      'Content-Type': 'application/json'
    },
    body: JSON.stringify({
      name: 'João Silva Santos',
      agencyName: 'Nova Agência',
      preferences: {
        theme: 'dark',
        language: 'pt-BR'
      }
    })
  });
  
  return await response.json();
};
```

### Upload de Avatar

```typescript
const uploadAvatar = async (accessToken: string, file: File) => {
  const formData = new FormData();
  formData.append('avatar', file);
  
  const response = await fetch('/api/users/me/avatar', {
    method: 'POST',
    headers: {
      'Authorization': `Bearer ${accessToken}`
    },
    body: formData
  });
  
  return await response.json();
};
```

### Alterar Senha

```typescript
const changePassword = async (
  accessToken: string,
  currentPassword: string,
  newPassword: string
) => {
  const response = await fetch('/api/users/me/password', {
    method: 'PUT',
    headers: {
      'Authorization': `Bearer ${accessToken}`,
      'Content-Type': 'application/json'
    },
    body: JSON.stringify({
      currentPassword,
      newPassword,
      confirmPassword: newPassword
    })
  });
  
  return await response.json();
};
```

---

## 📝 Códigos de Erro

| Código | Descrição |
|--------|-----------|
| `VALIDATION_ERROR` | Dados de entrada inválidos |
| `UNAUTHORIZED` | Não autenticado |
| `FORBIDDEN` | Sem permissão para a ação |
| `USER_NOT_FOUND` | Usuário não encontrado |
| `INVALID_CURRENT_PASSWORD` | Senha atual incorreta |
| `FILE_TOO_LARGE` | Arquivo excede tamanho máximo |
| `INVALID_FILE_TYPE` | Tipo de arquivo não permitido |
| `AGENCY_NOT_FOUND` | Agência não encontrada |
| `ALREADY_MEMBER` | Usuário já é membro da agência |

