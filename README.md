# CRUD de Usuários - Projeto Web com Docker

Este é um projeto de exemplo que implementa um sistema CRUD (Create, Read, Update, Delete) para gerenciamento de usuários, utilizando uma arquitetura com Docker, Node.js, PostgreSQL e frontend em HTML/JavaScript.

## 🏗️ Arquitetura

O projeto é composto por três serviços principais:

- **Frontend**: Interface web servida pelo Nginx
- **Backend**: API REST em Node.js com Express
- **Database**: Banco de dados PostgreSQL

## 🛠️ Tecnologias Utilizadas

### Backend
- **Node.js** - Runtime JavaScript
- **Express.js** - Framework web
- **PostgreSQL** - Banco de dados relacional
- **CORS** - Middleware para Cross-Origin Resource Sharing
- **dotenv** - Gerenciamento de variáveis de ambiente
- **pg** - Driver PostgreSQL para Node.js

### Frontend
- **HTML5** - Estrutura da página
- **CSS3** - Estilização
- **JavaScript (Vanilla)** - Lógica do cliente
- **Nginx** - Servidor web

### DevOps
- **Docker** - Containerização
- **Docker Compose** - Orquestração de containers
- **Nodemon** - Auto-reload em desenvolvimento

## 📁 Estrutura do Projeto

```
projeto_web_aula_27/
├── backend/
│   ├── Dockerfile
│   ├── package.json
│   └── server.js
├── frontend/
│   ├── Dockerfile
│   ├── index.html
│   └── app.js
├── db/
│   └── init.sql
├── docker-compose.yml
└── README.md
```

## 🚀 Como Executar

### Pré-requisitos
- Docker
- Docker Compose

### Passos para execução

1. **Clone o repositório** (se aplicável):
   ```bash
   git clone <url-do-repositorio>
   cd projeto_web_aula_27
   ```

2. **Configure as variáveis de ambiente**:
   Crie um arquivo `.env` na raiz do projeto com as seguintes variáveis:
   ```env
   # Database
   POSTGRES_USER=
   POSTGRES_PASSWORD=
   POSTGRES_DB=
   
   # Backend
   PORT=
   CORS_ORIGIN=
   DB_HOST=
   DB_PORT=
   DB_USER=
   DB_PASSWORD=
   DB_NAME=
   ```

3. **Execute o projeto**:
   ```bash
   docker-compose up --build
   ```

4. **Acesse a aplicação**:
   - **Frontend**: http://localhost:8080
   - **Backend API**: http://localhost:3000/api
   - **Database**: localhost:5433 (porta externa)

## 📡 API Endpoints

### Health Check
- `GET /api/health` - Verifica o status da API e conexão com o banco

### Usuários
- `GET /api/users` - Lista todos os usuários
- `GET /api/users/:id` - Busca usuário por ID
- `POST /api/users` - Cria novo usuário
- `PUT /api/users/:id` - Atualiza usuário existente
- `DELETE /api/users/:id` - Remove usuário

### Exemplo de payload para criação/atualização:
```json
{
  "name": "João Silva",
  "email": "joao@email.com"
}
```

## 🗄️ Banco de Dados

### Tabela `users`
```sql
CREATE TABLE IF NOT EXISTS users (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(120) NOT NULL UNIQUE
);
```

## 💻 Funcionalidades do Frontend

- Listar usuários em tabela
- Adicionar novos usuários
- Editar usuários inline
- Excluir usuários
- Status da conexão com a API
- Interface responsiva e moderna

## 🔧 Desenvolvimento

### Executar em modo de desenvolvimento
O backend já está configurado com `nodemon` para auto-reload:

```bash
docker-compose up
```

### Acessar logs dos serviços
```bash
# Todos os serviços
docker-compose logs -f

# Serviço específico
docker-compose logs -f backend
docker-compose logs -f frontend
docker-compose logs -f db
```

### Parar os serviços
```bash
docker-compose down
```

### Limpar volumes (dados do banco)
```bash
docker-compose down -v
```

## 🐳 Detalhes dos Containers

### Backend Container
- **Base**: node:20-alpine
- **Porta**: 3000
- **Volume**: Código fonte mapeado para desenvolvimento
- **Comando**: `npm run dev` (com nodemon)

### Frontend Container
- **Base**: nginx:alpine
- **Porta**: 8080 (mapeada para 80 interno)
- **Conteúdo**: Arquivos estáticos servidos pelo Nginx

### Database Container
- **Base**: postgres:16-alpine
- **Porta**: 5433 (mapeada para 5432 interno)
- **Volume**: Dados persistentes + script de inicialização
- **Health Check**: Verificação automática de saúde

## 🔍 Validações

### Backend
- Nome deve ter pelo menos 2 caracteres
- Email deve conter "@"
- IDs são validados como números inteiros

### Frontend
- Campos obrigatórios para criação
- Feedback visual do status da API
- Tratamento de erros básico

## 📝 Notas Importantes

1. **Porta do PostgreSQL**: Configurada na porta 5433 externamente para evitar conflitos com instalações locais
2. **CORS**: Configurado para aceitar requisições do frontend
3. **Health Check**: O backend aguarda o banco estar saudável antes de iniciar
4. **Volumes**: Dados do PostgreSQL são persistidos entre execuções
5. **Desenvolvimento**: Código do backend é mapeado para auto-reload

## 📄 Licença

Este projeto é para fins educacionais e está disponível sob licença MIT.
