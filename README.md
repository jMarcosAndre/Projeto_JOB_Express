# JOB Express

Portal simples de vagas para programadores. Permite cadastrar vagas e pesquisá-las pelo título, com página de detalhes para cada uma.

## Funcionalidades

- Listagem das vagas mais recentes na página inicial
- Busca de vagas por título
- Cadastro de nova vaga (título, empresa, descrição, salário, e-mail de contato, indicação de vaga nova)
- Página de detalhes da vaga

## Tecnologias

Node.js, Express, Handlebars, Sequelize, SQLite

## Estrutura

- `app.js`: servidor Express e rotas principais
- `routes/jobs.js`: rotas de cadastro e visualização de vagas
- `models/Job.js`: modelo da vaga no Sequelize
- `db/`: conexão e banco SQLite
- `views/`: templates Handlebars

## Como executar

```bash
npm install
npm run dev
```

Acessar `http://localhost:3000`.
