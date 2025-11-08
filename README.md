# 📝 Task Manager API

> API RESTful robusta para gerenciamento de tarefas com autenticação JWT, desenvolvida com Node.js, Express e MongoDB.

[![Node.js](https://img.shields.io/badge/Node.js-18+-green.svg)](https://nodejs.org/)
[![Express](https://img.shields.io/badge/Express-4.x-blue.svg)](https://expressjs.com/)
[![MongoDB](https://img.shields.io/badge/MongoDB-6.0+-green.svg)](https://www.mongodb.com/)
[![JWT](https://img.shields.io/badge/JWT-Auth-orange.svg)](https://jwt.io/)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

## 🚀 Features

- ✅ **Autenticação JWT** - Sistema seguro com tokens
- ✅ **CRUD Completo** - Criar, ler, atualizar e deletar tarefas
- ✅ **Validação** - Validação robusta de dados
- ✅ **Paginação** - Listagem eficiente com paginação
- ✅ **Filtros** - Busca por status, prioridade e data
- ✅ **Testes** - Cobertura de testes automatizados
- ✅ **Segurança** - Hash de senhas com bcrypt
- ✅ **Documentação** - API bem documentada

## 📋 Endpoints da API

### Autenticação

| Método | Endpoint | Descrição | Auth |
|--------|----------|-----------|------|
| POST | `/api/auth/register` | Registrar novo usuário | ❌ |
| POST | `/api/auth/login` | Login de usuário | ❌ |
| GET | `/api/auth/me` | Dados do usuário | ✅ |

### Tarefas

| Método | Endpoint | Descrição | Auth |
|--------|----------|-----------|------|
| POST | `/api/tasks` | Criar tarefa | ✅ |
| GET | `/api/tasks` | Listar tarefas | ✅ |
| GET | `/api/tasks/:id` | Ver tarefa específica | ✅ |
| PUT | `/api/tasks/:id` | Atualizar tarefa | ✅ |
| DELETE | `/api/tasks/:id` | Deletar tarefa | ✅ |
| GET | `/api/tasks/stats` | Estatísticas | ✅ |

## 🛠️ Tecnologias Utilizadas

- **Node.js** - Runtime JavaScript
- **Express.js** - Framework web minimalista
- **MongoDB** - Banco de dados NoSQL
- **Mongoose** - ODM para MongoDB
- **JWT** - Autenticação via tokens
- **Bcrypt** - Hash de senhas
- **Jest** - Framework de testes
- **Supertest** - Testes de API

## ⚙️ Instalação

### Pré-requisitos

- Node.js 18+ instalado
- MongoDB instalado e rodando
- npm ou yarn

### Passos

1. **Clone o repositório**
```bash
git clone https://github.com/godinmmg/task-manager-api.git
cd task-manager-api
```

2. **Instale as dependências**
```bash
npm install
```

3. **Configure as variáveis de ambiente**
```bash
cp .env.example .env
```

Edite o arquivo `.env`:
```env
PORT=3000
MONGODB_URI=mongodb://localhost:27017/taskmanager
JWT_SECRET=seu_secret_super_secreto_aqui_2024
NODE_ENV=development
```

4. **Inicie o servidor**
```bash
# Desenvolvimento
npm run dev

# Produção
npm start
```

## 🧪 Testes

Executar todos os testes:
```bash
npm test
```

Executar testes com watch mode:
```bash
npm run test:watch
```

## 📚 Exemplos de Uso

### Registrar usuário
```bash
curl -X POST http://localhost:3000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "name": "João Silva",
    "email": "joao@example.com",
    "password": "senha123"
  }'
```

**Resposta:**
```json
{
  "success": true,
  "data": {
    "user": {
      "id": "507f1f77bcf86cd799439011",
      "name": "João Silva",
      "email": "joao@example.com",
      "role": "user"
    },
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
  }
}
```

### Criar tarefa
```bash
curl -X POST http://localhost:3000/api/tasks \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer SEU_TOKEN_AQUI" \
  -d '{
    "title": "Estudar Node.js",
    "description": "Completar curso de Node.js",
    "priority": "high",
    "status": "in-progress"
  }'
```

### Listar tarefas com filtros
```bash
# Filtrar por status
curl -X GET "http://localhost:3000/api/tasks?status=completed" \
  -H "Authorization: Bearer SEU_TOKEN_AQUI"

# Paginação
curl -X GET "http://localhost:3000/api/tasks?page=1&limit=10" \
  -H "Authorization: Bearer SEU_TOKEN_AQUI"
```

## 📁 Estrutura do Projeto

```
task-manager-api/
├── src/
│   ├── config/
│   │   └── database.js       # Configuração MongoDB
│   ├── controllers/
│   │   ├── authController.js # Lógica de autenticação
│   │   └── taskController.js # Lógica de tarefas
│   ├── middleware/
│   │   └── auth.js           # Middleware de autenticação
│   ├── models/
│   │   ├── User.js           # Model de usuário
│   │   └── Task.js           # Model de tarefa
│   ├── routes/
│   │   ├── auth.js           # Rotas de autenticação
│   │   └── tasks.js          # Rotas de tarefas
│   ├── app.js                # Configuração Express
│   └── server.js             # Entrada da aplicação
├── tests/
│   └── auth.test.js          # Testes de autenticação
├── .env.example              # Exemplo de variáveis
├── .gitignore
├── package.json
└── README.md
```

## 🔒 Segurança

- ✅ Senhas hasheadas com bcrypt (10 salt rounds)
- ✅ Tokens JWT com expiração de 7 dias
- ✅ Validação de dados em todas as rotas
- ✅ Proteção contra NoSQL injection
- ✅ CORS configurado
- ✅ Senhas nunca retornadas em responses

## 📊 Modelos de Dados

### User
```javascript
{
  name: String (required, min: 3),
  email: String (required, unique, lowercase),
  password: String (required, min: 6, hashed),
  role: String (enum: ['user', 'admin'], default: 'user'),
  createdAt: Date,
  updatedAt: Date
}
```

### Task
```javascript
{
  title: String (required, max: 100),
  description: String (max: 500),
  status: String (enum: ['pending', 'in-progress', 'completed', 'archived']),
  priority: String (enum: ['low', 'medium', 'high', 'urgent']),
  dueDate: Date,
  tags: [String],
  user: ObjectId (ref: 'User'),
  completedAt: Date,
  createdAt: Date,
  updatedAt: Date
}
```

## 🚀 Deploy

### Heroku
```bash
heroku create seu-app
heroku addons:create mongolab
git push heroku main
```

### Docker
```bash
docker build -t task-manager-api .
docker run -p 3000:3000 task-manager-api
```

## 🤝 Contribuindo

1. Fork o projeto
2. Crie uma branch (`git checkout -b feature/MinhaFeature`)
3. Commit suas mudanças (`git commit -m 'Adiciona MinhaFeature'`)
4. Push para a branch (`git push origin feature/MinhaFeature`)
5. Abra um Pull Request

## 📝 Roadmap

- [ ] Adicionar websockets para notificações em tempo real
- [ ] Implementar upload de arquivos anexos
- [ ] Criar sistema de tags avançado
- [ ] Adicionar compartilhamento de tarefas
- [ ] Implementar notificações por email

## 📄 Licença

Este projeto está sob a licença MIT. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.

## 👨‍💻 Autor

**Marcos (godinmmg)**

- GitHub: [@godinmmg](https://github.com/godinmmg)
- LinkedIn: [Seu LinkedIn](https://www.linkedin.com/in/seu-perfil)
- Email: contato@eletronicammg.cloud

## 🙏 Agradecimentos

- Inspirado em melhores práticas da comunidade Node.js
- Desenvolvido para demonstrar habilidades em desenvolvimento backend

---

⭐ Se este projeto te ajudou, considere dar uma estrela!

Desenvolvido com ❤️ por [godinmmg](https://github.com/godinmmg)

