# JFK Pacotes Turísticos - Portal Profissional

Plataforma completa de vendas de pacotes turísticos com backend robusto, frontend moderno e integração de pagamento.

## 🎯 Características Principais

### Backend
- ✅ Node.js/Express com arquitetura modular
- ✅ PostgreSQL com migrations automáticas
- ✅ Autenticação JWT com bcryptjs
- ✅ Integração Stripe para pagamentos
- ✅ Serviço de Email com Nodemailer
- ✅ Rate limiting e segurança (Helmet, CORS)
- ✅ Validação de dados com Express-Validator
- ✅ Logging com Morgan

### Frontend
- ✅ React 18 com Vite
- ✅ Tailwind CSS 3 para styling
- ✅ Zustand para state management
- ✅ React Router para navegação
- ✅ Axios para requisições HTTP
- ✅ React Hot Toast para notificações
- ✅ Responsivo e acessível

### Funcionalidades
- ✅ Autenticação e Autorização
- ✅ Catálogo de Pacotes com Filtros
- ✅ Reservas de Pacotes
- ✅ Processamento de Pagamentos (Stripe)
- ✅ Painel do Cliente
- ✅ Histórico de Reservas
- ✅ Perfil do Usuário
- ✅ Email de Confirmação

## 📋 Pré-requisitos

- Node.js 16+
- PostgreSQL 12+
- npm ou yarn
- Conta Stripe (para pagamentos)

## 🚀 Instalação

### 1. Clonar o repositório

```bash
git clone <seu-repositorio>
cd jfk-professional
```

### 2. Configurar Backend

```bash
cd backend

# Instalar dependências
npm install

# Criar arquivo .env
cp .env.example .env

# Editar .env com suas configurações
nano .env

# Executar migrações
npm run migrate

# Iniciar servidor (desenvolvimento)
npm run dev
```

### 3. Configurar Frontend

```bash
cd ../frontend

# Instalar dependências
npm install

# Criar arquivo .env
cp .env.example .env

# Editar .env com suas configurações
nano .env

# Iniciar servidor (desenvolvimento)
npm run dev
```

## 📁 Estrutura do Projeto

```
jfk-professional/
├── backend/
│   ├── src/
│   │   ├── config/          # Configurações (DB, etc)
│   │   ├── controllers/     # Lógica de negócio
│   │   ├── middleware/      # Middlewares (auth, erro, etc)
│   │   ├── models/          # Modelos de dados
│   │   ├── routes/          # Rotas da API
│   │   ├── services/        # Serviços (Stripe, Email, etc)
│   │   └── index.js         # Entrada do servidor
│   ├── database/
│   │   └── migrate.js       # Script de migração
│   └── package.json
│
├── frontend/
│   ├── src/
│   │   ├── components/      # Componentes React
│   │   ├── pages/           # Páginas
│   │   ├── store/           # Zustand stores
│   │   ├── services/        # API client
│   │   ├── styles/          # CSS global
│   │   ├── App.jsx          # Componente raiz
│   │   └── main.jsx         # Entrada
│   ├── public/              # Assets estáticos
│   └── package.json
│
├── database/                # Scripts de banco de dados
├── docs/                    # Documentação
└── README.md
```

## 🔐 Variáveis de Ambiente

### Backend (.env)

```
NODE_ENV=development
PORT=5000
API_URL=http://localhost:5000

DB_HOST=localhost
DB_PORT=5432
DB_NAME=jfk_pacotes
DB_USER=postgres
DB_PASSWORD=seu_password

JWT_SECRET=sua_chave_secreta_muito_segura
JWT_EXPIRE=7d

STRIPE_SECRET_KEY=sk_test_...
STRIPE_PUBLIC_KEY=pk_test_...
STRIPE_WEBHOOK_SECRET=whsec_...

SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=seu_email@gmail.com
SMTP_PASSWORD=sua_senha_app
SMTP_FROM=noreply@jfkpacotes.com

FRONTEND_URL=http://localhost:3000
```

### Frontend (.env)

```
VITE_API_URL=http://localhost:5000/api
VITE_STRIPE_PUBLIC_KEY=pk_test_...
```

## 📚 API Endpoints

### Autenticação
- `POST /api/auth/register` - Registrar novo usuário
- `POST /api/auth/login` - Fazer login
- `GET /api/auth/me` - Obter usuário atual
- `PUT /api/auth/profile` - Atualizar perfil
- `POST /api/auth/change-password` - Alterar senha

### Pacotes
- `GET /api/packages` - Listar pacotes com filtros
- `GET /api/packages/:id` - Obter detalhes do pacote
- `GET /api/packages/search` - Buscar pacotes
- `POST /api/packages` - Criar pacote (admin)
- `PUT /api/packages/:id` - Atualizar pacote (admin)
- `DELETE /api/packages/:id` - Deletar pacote (admin)

### Reservas
- `POST /api/bookings` - Criar reserva
- `GET /api/bookings` - Listar reservas do usuário
- `GET /api/bookings/:id` - Obter detalhes da reserva
- `PUT /api/bookings/:id` - Atualizar status da reserva
- `POST /api/bookings/:id/cancel` - Cancelar reserva
- `GET /api/bookings/stats/all` - Estatísticas (admin)

## 🧪 Testes

```bash
# Backend
cd backend
npm test

# Frontend
cd ../frontend
npm test
```

## 📦 Build para Produção

### Backend

```bash
cd backend
npm run build
npm start
```

### Frontend

```bash
cd frontend
npm run build
npm run preview
```

## 🔄 Fluxo de Compra

1. **Explorar Pacotes**: Usuário navega pelos pacotes disponíveis
2. **Ver Detalhes**: Clica em um pacote para ver informações completas
3. **Fazer Reserva**: Seleciona datas e número de viajantes
4. **Autenticação**: Faz login ou cria conta
5. **Pagamento**: Processa pagamento via Stripe
6. **Confirmação**: Recebe email de confirmação
7. **Dashboard**: Acessa histórico de reservas

## 🛠️ Desenvolvimento

### Adicionar Nova Página

1. Criar arquivo em `frontend/src/pages/NovaPagina.jsx`
2. Adicionar rota em `frontend/src/App.jsx`
3. Atualizar navegação se necessário

### Adicionar Novo Endpoint

1. Criar controller em `backend/src/controllers/`
2. Criar rota em `backend/src/routes/`
3. Importar rota em `backend/src/index.js`

## 📞 Suporte

Para dúvidas ou sugestões:
- Email: support@jfkpacotes.com
- Telefone: (11) 3000-0000

## 📄 Licença

MIT License - Veja LICENSE para detalhes

## 👥 Autores

JFK Pacotes Turísticos

---

**Desenvolvido com ❤️ para oferecer as melhores experiências de viagem**
