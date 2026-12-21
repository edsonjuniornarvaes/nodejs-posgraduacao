# nodejs-posgraduacao

Trabalho do curso de Pós-Graduação em Desenvolvimento Web e Dispositivos Móveis (2019): API REST de gerenciamento de tarefas com usuários, login JWT e CRUD de tarefas. Coleção do Postman incluída (`Gerenciamento de Tarefas.postman_collection.json`).

## Stack

- Node.js + Express 5
- Sequelize 6 + SQLite (`database.sqlite`, criado via `sequelize.sync()`)
- JWT (`jsonwebtoken`) no header `x-access-token`, senhas com `bcryptjs`
- Validação de CPF própria (`src/utils/customValidators.js`), datas com Day.js

## Como rodar

```bash
npm install
JWT_SECRET=um-segredo-forte npm start   # http://localhost:3001 (PORT sobrescreve)
npm run dev                             # nodemon
```

> A chave JWT era fixa no código original; agora vem de `JWT_SECRET` (sem a variável, usa um valor só de desenvolvimento). Trate a chave antiga como comprometida e não a reutilize.

## Rotas (base `/api`)

| Método e rota | Auth | Descrição |
| --- | --- | --- |
| `POST /usuarios/login` | não | Login, retorna token |
| `POST /usuarios` | sim | Cadastra usuário (valida CPF) |
| `PUT /usuarios/:usuarioId` | sim | Edita usuário |
| `GET /usuarios/:usuarioId` | sim | Busca usuário |
| `POST /tarefas` | sim | Cadastra tarefa |
| `GET /tarefas` | sim | Lista tarefas |
| `GET /tarefas/:tarefaId` | sim | Busca tarefa |
| `PUT /tarefas/:tarefaId` | sim | Edita tarefa |
| `DELETE /tarefas/:tarefaId` | sim | Remove tarefa |
| `PUT /tarefas/:tarefaId/concluida` | sim | Marca concluída |
| `DELETE /tarefas/:tarefaId/concluida` | sim | Desmarca concluída |

Modelos: `usuario` (nome, nascimento, email único, cpf, senha) 1—N `tarefa` (titulo, concluido). Observação do desenho original: cadastrar o primeiro usuário exige token, mas o login exige usuário existente — na prática é preciso inserir o primeiro usuário direto no banco.

## Estrutura

```
bin/www                  # sobe o servidor (PORT, padrão 3001) após sequelize.sync()
src/
  app.js                 # Express, middlewares, handler de erro JSON
  routes/                # index, usuarios, tarefas
  controllers/           # usuarios, tarefas
  models/index.js        # Sequelize + Usuario/Tarefa
  utils/token.js         # middleware JWT + geração de token
  utils/customValidators.js # CPF e data
```

## Scripts

| Script | O que faz |
| --- | --- |
| `npm start` | Sobe a API |
| `npm run dev` | Sobe com nodemon |

## Status

Projeto de estudo, sem deploy. Em 2026-12-21: Express 4.16 -> 5.3, Sequelize 5 -> 6, sqlite3 4 -> 6, jsonwebtoken 8 -> 9, bcryptjs 2 -> 3, nodemon 1 -> 3; removidos `express-validator` 5 (middleware legado, sem uso real), `moment` (-> Day.js) e `mysql2` (dialeto é SQLite); segredo JWT movido para `JWT_SECRET`. Validação local: `npm install`, subida do servidor com sync do SQLite, `401` sem token em rota privada, `404` JSON em rota inexistente e `401` em login inválido.
