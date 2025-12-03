# Módulo de Autenticação e Autorização

## 📋 Visão Geral

Este módulo é responsável por gerenciar a autenticação de usuários, autorização de acesso e segurança da aplicação. Implementa JWT tokens, refresh tokens e controle de permissões.

## 🏗️ Arquitetura do Módulo

```mermaid
graph LR
    A[Cliente] -->|POST /auth/login| B[Auth Controller]
    A -->|POST /auth/register| B
    A -->|POST /auth/refresh| B
    A -->|POST /auth/forgot-password| B
    
    B --> C[Auth Service]
    C --> D[User Repository]
    C --> E[JWT Service]
    C --> F[Email Service]
    
    D --> G[(PostgreSQL)]
    E --> H[Redis Cache]
    
    I[Middleware Auth] --> E
    I --> J[Protected Routes]
```

## 🔐 Fluxo de Autenticação

```mermaid
sequenceDiagram
    participant C as Cliente
    participant API as API Gateway
    participant Auth as Auth Service
    participant DB as Database
    participant Redis as Redis Cache
    
    Note over C,Redis: Registro de Usuário
    C->>API: POST /auth/register
    API->>Auth: Criar usuário
    Auth->>DB: Verificar email único
    Auth->>DB: Hash senha (bcrypt)
    Auth->>DB: Salvar usuário
    Auth->>API: Usuário criado
    API->>C: 201 Created
    
    Note over C,Redis: Login
    C->>API: POST /auth/login
    API->>Auth: Validar credenciais
    Auth->>DB: Buscar usuário por email
    DB-->>Auth: Dados do usuário
    Auth->>Auth: Verificar senha (bcrypt)
    Auth->>Auth: Gerar JWT access token
    Auth->>Auth: Gerar refresh token
    Auth->>Redis: Armazenar refresh token
    Auth->>API: Tokens + User data
    API->>C: 200 OK + Tokens
    
    Note over C,Redis: Requisição Autenticada
    C->>API: GET /api/protected + Access Token
    API->>Auth: Validar token
    Auth->>Auth: Verificar assinatura
    Auth->>Auth: Verificar expiração
    Auth->>API: Token válido
    API->>API: Processar requisição
    API->>C: 200 OK + Dados
    
    Note over C,Redis: Refresh Token
    C->>API: POST /auth/refresh
    API->>Auth: Validar refresh token
    Auth->>Redis: Verificar refresh token
    Redis-->>Auth: Token válido
    Auth->>Auth: Gerar novo access token
    Auth->>API: Novo access token
    API->>C: 200 OK + Novo token
```

## 📡 Endpoints da API

### 1. Registro de Usuário

**POST** `/api/auth/register`

Registra um novo usuário no sistema.

#### Request Body

```json
{
  "name": "João Silva",
  "email": "joao@example.com",
  "password": "SenhaSegura123!",
  "agencyName": "Minha Agência",
  "acceptTerms": true
}
```

#### Validações

- `name`: obrigatório, string, min 3 caracteres, max 100
- `email`: obrigatório, email válido, único no sistema
- `password`: obrigatório, string, min 8 caracteres, deve conter letra maiúscula, minúscula, número e caractere especial
- `agencyName`: opcional, string, max 100 caracteres
- `acceptTerms`: obrigatório, boolean, deve ser `true`

#### Response Success (201 Created)

```json
{
  "success": true,
  "data": {
    "user": {
      "id": "550e8400-e29b-41d4-a716-446655440000",
      "name": "João Silva",
      "email": "joao@example.com",
      "agencyName": "Minha Agência",
      "role": "user",
      "createdAt": "2024-01-15T10:30:00Z"
    },
    "tokens": {
      "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
      "refreshToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
      "expiresIn": 3600
    }
  }
}
```

#### Response Error (400 Bad Request)

```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Dados inválidos",
    "details": [
      {
        "field": "email",
        "message": "Email já está em uso"
      },
      {
        "field": "password",
        "message": "Senha deve ter no mínimo 8 caracteres"
      }
    ]
  }
}
```

---

### 2. Login

**POST** `/api/auth/login`

Autentica um usuário e retorna tokens de acesso.

#### Request Body

```json
{
  "email": "joao@example.com",
  "password": "SenhaSegura123!",
  "rememberMe": false
}
```

#### Validações

- `email`: obrigatório, email válido
- `password`: obrigatório, string
- `rememberMe`: opcional, boolean (afeta expiração do refresh token)

#### Response Success (200 OK)

```json
{
  "success": true,
  "data": {
    "user": {
      "id": "550e8400-e29b-41d4-a716-446655440000",
      "name": "João Silva",
      "email": "joao@example.com",
      "agencyName": "Minha Agência",
      "role": "user",
      "avatar": "https://storage.example.com/avatars/user.jpg"
    },
    "tokens": {
      "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
      "refreshToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
      "expiresIn": 3600
    }
  }
}
```

#### Response Error (401 Unauthorized)

```json
{
  "success": false,
  "error": {
    "code": "INVALID_CREDENTIALS",
    "message": "Email ou senha incorretos"
  }
}
```

---

### 3. Refresh Token

**POST** `/api/auth/refresh`

Renova o access token usando um refresh token válido.

#### Request Body

```json
{
  "refreshToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

#### Response Success (200 OK)

```json
{
  "success": true,
  "data": {
    "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "expiresIn": 3600
  }
}
```

#### Response Error (401 Unauthorized)

```json
{
  "success": false,
  "error": {
    "code": "INVALID_REFRESH_TOKEN",
    "message": "Refresh token inválido ou expirado"
  }
}
```

---

### 4. Recuperação de Senha

**POST** `/api/auth/forgot-password`

Envia um email com link para redefinição de senha.

#### Request Body

```json
{
  "email": "joao@example.com"
}
```

#### Response Success (200 OK)

```json
{
  "success": true,
  "message": "Email de recuperação enviado com sucesso"
}
```

**Nota**: Sempre retorna sucesso, mesmo se o email não existir (segurança).

---

### 5. Redefinição de Senha

**POST** `/api/auth/reset-password`

Redefine a senha usando um token de redefinição.

#### Request Body

```json
{
  "token": "reset-token-from-email",
  "newPassword": "NovaSenhaSegura123!",
  "confirmPassword": "NovaSenhaSegura123!"
}
```

#### Validações

- `token`: obrigatório, string válido e não expirado
- `newPassword`: obrigatório, mesma validação de senha do registro
- `confirmPassword`: obrigatório, deve ser igual a `newPassword`

#### Response Success (200 OK)

```json
{
  "success": true,
  "message": "Senha redefinida com sucesso"
}
```

---

### 6. Logout

**POST** `/api/auth/logout`

Invalida o refresh token atual.

#### Headers

```
Authorization: Bearer {accessToken}
```

#### Response Success (200 OK)

```json
{
  "success": true,
  "message": "Logout realizado com sucesso"
}
```

---

## 🔒 Middleware de Autenticação

### Uso

```typescript
import { authenticate } from '@/middleware/auth';

router.get('/protected', authenticate, (req, res) => {
  // req.user contém os dados do usuário autenticado
  res.json({ user: req.user });
});
```

### Comportamento

1. Extrai o token do header `Authorization: Bearer {token}`
2. Valida a assinatura do token
3. Verifica se o token não expirou
4. Busca o usuário no banco de dados
5. Adiciona `req.user` com os dados do usuário
6. Continua para o próximo middleware/controller

### Erros

- **401 Unauthorized**: Token ausente, inválido ou expirado
- **403 Forbidden**: Token válido mas usuário sem permissão

---

## 🛡️ Middleware de Autorização

### Uso

```typescript
import { authorize } from '@/middleware/auth';

// Apenas admins
router.delete('/users/:id', authenticate, authorize(['admin']), deleteUser);

// Admins ou o próprio usuário
router.put('/users/:id', authenticate, authorize(['admin'], true), updateUser);
```

---

## 📊 Modelo de Dados

### Tabela: users

```sql
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    name VARCHAR(100) NOT NULL,
    agency_name VARCHAR(100),
    role VARCHAR(20) DEFAULT 'user' CHECK (role IN ('user', 'admin', 'agency')),
    avatar_url TEXT,
    email_verified BOOLEAN DEFAULT false,
    email_verification_token VARCHAR(255),
    password_reset_token VARCHAR(255),
    password_reset_expires TIMESTAMP,
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_role ON users(role);
```

### Tabela: refresh_tokens

```sql
CREATE TABLE refresh_tokens (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    token VARCHAR(500) NOT NULL,
    expires_at TIMESTAMP NOT NULL,
    created_at TIMESTAMP DEFAULT NOW(),
    
    CONSTRAINT fk_user FOREIGN KEY (user_id) REFERENCES users(id)
);

CREATE INDEX idx_refresh_tokens_user_id ON refresh_tokens(user_id);
CREATE INDEX idx_refresh_tokens_token ON refresh_tokens(token);
```

---

## 🔐 Segurança

### JWT Tokens

- **Access Token**: Expira em 1 hora
- **Refresh Token**: Expira em 7 dias (ou 30 dias se `rememberMe = true`)
- **Algoritmo**: HS256
- **Secret**: Armazenado em variável de ambiente

### Senhas

- Hash com bcrypt (10 salt rounds)
- Nunca retornar senha em respostas
- Validação de força de senha

### Rate Limiting

- Login: 5 tentativas por 15 minutos por IP
- Registro: 3 tentativas por hora por IP
- Recuperação de senha: 3 tentativas por hora por email

### Tokens de Redefinição

- Expiração: 1 hora
- Uso único (invalidado após uso)
- Armazenado com hash no banco

---

## 🧪 Exemplos de Uso

### Registro e Login

```typescript
// Registro
const registerResponse = await fetch('/api/auth/register', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    name: 'João Silva',
    email: 'joao@example.com',
    password: 'SenhaSegura123!',
    agencyName: 'Minha Agência',
    acceptTerms: true
  })
});

// Login
const loginResponse = await fetch('/api/auth/login', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    email: 'joao@example.com',
    password: 'SenhaSegura123!'
  })
});

const { accessToken, refreshToken } = await loginResponse.json();

// Requisição autenticada
const protectedResponse = await fetch('/api/content', {
  headers: {
    'Authorization': `Bearer ${accessToken}`
  }
});
```

### Refresh Token

```typescript
// Quando o access token expirar
const refreshResponse = await fetch('/api/auth/refresh', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    refreshToken: refreshToken
  })
});

const { accessToken: newAccessToken } = await refreshResponse.json();
```

---

## 📝 Códigos de Erro

| Código | Descrição |
|--------|-----------|
| `VALIDATION_ERROR` | Dados de entrada inválidos |
| `EMAIL_ALREADY_EXISTS` | Email já cadastrado |
| `INVALID_CREDENTIALS` | Email ou senha incorretos |
| `INVALID_TOKEN` | Token inválido ou malformado |
| `EXPIRED_TOKEN` | Token expirado |
| `INVALID_REFRESH_TOKEN` | Refresh token inválido ou expirado |
| `PASSWORD_RESET_TOKEN_EXPIRED` | Token de redefinição expirado |
| `UNAUTHORIZED` | Não autenticado |
| `FORBIDDEN` | Sem permissão para a ação |

