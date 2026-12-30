# Tasks CRUD

Gerenciador de tarefas com frontend em **Angular 18** e API em **ASP.NET Core 8**: criar, editar, concluir, reabrir e excluir tarefas.

## Tecnologias

- **Frontend:** Angular 18, TypeScript, Bootstrap 5
- **Backend:** ASP.NET Core 8, Entity Framework Core 9, Swagger
- **Banco:** SQL Server (LocalDB)

## Estrutura

```
Backend/
├── tasks2API/   API: controllers, migrações e configuração
└── tasks3Rn/    Regras de negócio, modelo e DbContext
Frontend/
└── CrudAngular/ Aplicação Angular
```

## Como executar

Requisitos: [SDK do .NET 8](https://dotnet.microsoft.com/download/dotnet/8.0), [Node.js](https://nodejs.org/) e SQL Server LocalDB (instalado com o Visual Studio).

**Backend:** abra `Backend/tasks2API/MeuProjetoCrudAPI.sln` no Visual Studio e execute com o perfil **IIS Express**. A API sobe em `https://localhost:44367`, com o Swagger em `/swagger`, e aplica as migrações ao iniciar.

**Frontend:**

```bash
cd Frontend/CrudAngular
npm install
npm start
```

Acesse http://localhost:4200. O endereço da API fica em `src/environments/environment.ts`.

## Endpoints

| Método | Rota | Descrição |
|---|---|---|
| GET | `/api/Tasks` | Lista as tarefas |
| GET | `/api/Tasks/{id}` | Busca uma tarefa |
| POST | `/api/Tasks` | Cria uma tarefa |
| PUT | `/api/Tasks/{id}` | Atualiza uma tarefa |
| DELETE | `/api/Tasks/{id}` | Exclui uma tarefa |

Feito por Bruno Bueno · [LinkedIn](https://www.linkedin.com/in/051bruno)
