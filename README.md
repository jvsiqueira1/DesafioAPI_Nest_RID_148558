# 🚀 API de Gerenciamento de Usuários

Uma API RESTful desenvolvida com NestJS para gerenciamento de usuários com autenticação JWT.

## 📋 Funcionalidades

- ✅ CRUD completo de usuários
- ✅ Autenticação JWT com Passport
- ✅ Criptografia de senhas com bcrypt
- ✅ Validação de dados e tratamento de erros
- ✅ Proteção de rotas sensíveis
- ✅ Integração com MySQL via TypeORM

## 🛠️ Tecnologias

- **NestJS** - Framework Node.js
- **TypeORM** - ORM para TypeScript
- **MySQL** - Banco de dados
- **JWT** - Autenticação
- **Passport** - Estratégia de autenticação
- **bcrypt** - Criptografia de senhas

## 🚀 Como Executar

### Pré-requisitos

- Node.js 18+
- Docker e Docker Compose
- npm

### Passos para Executar

1. **Instalar dependências:**

   ```bash
   npm install
   ```

2. **Configurar ambiente (se necessário):**

   ```bash
   cp env.example .env
   ```

3. **Iniciar banco de dados:**

   ```bash
   npm run docker:start
   ```

4. **Executar aplicação:**
   ```bash
   npm run start:dev
   ```

### 🐳 Comandos Docker Úteis

```bash
# Iniciar banco de dados
npm run docker:start

# Parar banco de dados
npm run docker:stop

# Ver logs do banco
npm run docker:logs

# Reiniciar banco
npm run docker:restart

# Limpar tudo (remove dados!)
npm run docker:clean
```

**📊 Acesso aos serviços:**

- **API**: http://localhost:3000
- **MySQL**: localhost:3306 (root/rootpassword)

## ⚙️ Variáveis de Ambiente

Configure as seguintes variáveis no arquivo `.env`:

```bash
# Banco de Dados
DB_HOST=localhost
DB_PORT=3306
DB_USERNAME=root
DB_PASSWORD=sua_senha_aqui
DB_DATABASE=user_management_db

# JWT
JWT_SECRET=seu-secret-super-seguro-aqui
JWT_EXPIRES_IN=1h

# Aplicação
PORT=3000
NODE_ENV=development
```

**⚠️ Importante:**

- Nunca commite o arquivo `.env` no Git
- Use o `env.example` como referência
- Em produção, use secrets seguros

## 📚 Endpoints

### Autenticação

- `POST /auth/login` - Login e obtenção de token JWT

### Usuários (Públicos)

- `POST /public/users/register` - Registro de novos usuários

### Usuários (Protegidos - Requer JWT)

- `GET /users` - Listar todos os usuários
- `GET /users/:id` - Buscar usuário específico
- `POST /users` - Criar usuário
- `PATCH /users/:id` - Atualizar usuário
- `DELETE /users/:id` - Remover usuário

## 🧪 Testando a API

### Collections (Recomendado)

Importe as collections para **Insomnia** ou **Postman**:

- **Insomnia**: `insomnia-collection.json`
- **Postman**: `postman-collection.json`

📋 **Como usar**: Importe o arquivo JSON no seu cliente HTTP preferido

**Vantagens das collections:**

- ✅ Interface visual amigável
- ✅ Variáveis automáticas (token JWT)
- ✅ Organização por rotas públicas/protegidas
- ✅ Exemplos de dados pré-configurados

## 🔒 Segurança

- Senhas criptografadas com bcrypt
- Tokens JWT com expiração de 1 hora
- Validação de unicidade para username e email
- Rotas protegidas por autenticação JWT

## 📁 Estrutura do Projeto

```
src/
├── auth/                    # Módulo de autenticação
│   ├── dto/
│   ├── auth.controller.ts
│   ├── auth.service.ts
│   ├── auth.module.ts
│   ├── jwt.strategy.ts
│   └── jwt-auth.guard.ts
├── user/                    # Módulo de usuários
│   ├── dto/
│   ├── entities/
│   ├── user.controller.ts
│   ├── public-user.controller.ts
│   ├── user.service.ts
│   └── user.module.ts
├── app.module.ts
└── main.ts
```

## 📝 Exemplo de Uso

### 1. Registrar usuário

```bash
curl -X POST http://localhost:3000/public/users/register \
  -H "Content-Type: application/json" \
  -d '{
    "name": "João Silva",
    "username": "joao123",
    "email": "joao@example.com",
    "password": "senha123"
  }'
```

### 2. Fazer login

```bash
curl -X POST http://localhost:3000/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "username": "joao123",
    "password": "senha123"
  }'
```

### 3. Usar token para acessar rotas protegidas

```bash
curl -X GET http://localhost:3000/users \
  -H "Authorization: Bearer SEU_TOKEN_AQUI"
```

## ✅ Pronto para Entrega!

O projeto está completo e atende a todos os requisitos do desafio:

- ✅ **API RESTful com NestJS**
- ✅ **Integração MySQL via TypeORM**
- ✅ **Operações CRUD de usuários**
- ✅ **Autenticação JWT com Passport**
- ✅ **Criptografia de senhas com bcrypt**
- ✅ **Variáveis de ambiente configuradas**
- ✅ **Banco de dados containerizado com Docker**
- ✅ **Script de start conforme solicitado**

### 🎯 Checklist de Entrega

- [x] `package.json` com script `"start": "nest start"`
- [x] `.env` com configurações (não commitado)
- [x] `env.example` como template
- [x] `docker-compose.yml` para banco de dados
- [x] Collections para Insomnia e Postman
- [x] Documentação completa no README

## 📄 Licença

Este projeto está sob a licença MIT.
