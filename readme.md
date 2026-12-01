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

## Instalacão de dependências:

```bash
npm install
```


## Comandos Disponíveis


### Antes de iniciar a API, crie o banco de dados e configure as variáveis de ambiente no arquivo .env

1 - Use o comando no psql para criar o banco de dados
```sql
CREATE DATABASE apiuserjwt;
```
2 - Crie as tabelas
```bash
npm run init-bd
```
3 - Crie um superuser
```bash
npm run create-superuser
```

### Iniciando a API
- Inicia servidor Express com nodemon
```bash
npm run dev
```
- Inicia servidor Express de produção
```bash
npm run start
```

### Docker
- Cria a imagem da API
```bash
docker build -t [seu-usuario]/apiuserjwt:[versão] .
```

- Inicia o container da API e do banco de dados postgreSQL
```bash
docker-compose up -d
```


## 📁 Arquitetura do Projeto

```
api-user-jwt/
├── scripts/                     # Script para criação de superuser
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
├── docker-compose.yml           # Configuração do docker-compose
├── package.json                 # Configuração principal da API
└── README.md                    # Apresentação do projeto (Markdown)
```

## Documentação no postman:
[Documentação api-user-jwt](https://documenter.getpostman.com/view/32095562/2sBYPv2rs9)
