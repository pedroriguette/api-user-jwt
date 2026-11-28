## Api com autenticação e autorização

### Api Restful que retorna, cadastra, atualiza e deleta usuários caso eles estejam autenticados e sejam administradores.

## Funcionalidades:

- Apenas Admin pode criar, atualizar e deletar usuários.
- Gerar token JWT para autenticação.
- Validar token JWT para autorização.
- Validar se o usuário é admin para permitir a criação, atualização e deleção de usuários.
- Usar bcryptjs para criptografar a senha do usuário.
- Usa postgreSQL para armazenar os dados dos usuários (sem ORM).
- Swagger para documentação da API.

## Dependências:

- bcryptjs
- express
- jsonwebtoken
- uuid
- dotenv
- postgres
- swagger

### Instalacão de dependências:

```bash
npm install
```

### Crie um usuario admin para usar os endpoints:

```bash
npm run createsuperuser
```

### Comandos Disponíveis

```bash
# Desenvolvimento
npm run dev          # Inicia servidor Express com hot-reload
npm run start        # Inicia servidor Express de produção
npm run init-bd      # Cria as tabelas

# superuser
npm run createsuperuser # Cria um superuser
```

## 📁 Arquitetura do Projeto

```
api-user-hwt/
├── src/                         # Diretório principal da API 
│   ├── config/                  # Configurações do DB
│   ├── controllers/             # Lógica dos endpoints
|   ├── erros/                   # Controle de erros para os endpoints
│   ├── middleware/              # Middlewares (auth)
│   ├── models/                  # Modelos
│   ├── routes/                  # Definição das rotas
|   ├── validations/             # Validações de dados de entrada (email)
│   └── server.js                # Inicialização do servidor
├── .env                         # Variáveis de ambiente
├── .gitignore                   # Arquivos ignorados no Git
├── Dockerfile                   # Arquivo de inicialização de container
├── package.json                 # Configuração principal da API
└── README.md                    # Apresentação do projeto (Markdown)
```

## Documentação no postman:
[Documentação api-user-jwt](https://documenter.getpostman.com/view/32095562/2sBYPv2rs9)
