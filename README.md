# Controle Financeiro

Personal finance app: add income and expenses, list them and delete them. Angular 17 on the front end, Express with SQLite on the API. Study project.

*Aplicativo de finanças pessoais: adicione, liste e apague entradas e saídas. Angular 17 na tela e Express com SQLite na API. Projeto de estudo.*

## Run / Como rodar

API, on port 3000 / na porta 3000:

```bash
cd api
npm install
npm start
```

Front end, on / em http://localhost:4200:

```bash
npm install
npm start
```

## Structure / Estrutura

| Path | |
| --- | --- |
| `src/app` | Angular components and the data service / componentes Angular e serviço de dados |
| `api/app.ts` | Routes to add, list and delete / rotas para adicionar, listar e apagar |
| `api/db` | SQLite database / banco SQLite |
