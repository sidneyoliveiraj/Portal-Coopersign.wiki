# Execução local

## Pré-requisitos

- Node.js 22
- Docker com Docker Compose, para o PostgreSQL. No Windows e no Mac, o Docker Desktop precisa estar aberto.
- Git

Passo a passo testado do zero em 04/12/2026: clone novo numa pasta com espaço e acento no caminho, Windows 11 com PowerShell, Node.js 22.20 e Docker Desktop. Todos os passos e os comandos de teste desta página funcionaram sem ajuste.

## Passo a passo

```bash
git clone https://github.com/sidneyoliveiraj/Portal-Coopersign.git
cd Portal-Coopersign

# 1. Banco de dados (PostgreSQL 16 na porta 5432)
docker compose up -d

# 2. Backend (API em http://localhost:3000)
cd backend
npm install
npm run prisma:generate       # gera o cliente do Prisma (não vai para o Git)
cp .env.example .env          # os valores padrão já funcionam com o banco do passo 1
npx prisma migrate deploy     # cria as tabelas
npx tsx prisma/seed.ts        # organização e usuários de teste
npm run dev

# 3. Frontend (em outro terminal, aberto na pasta Portal-Coopersign; abre em http://localhost:5173)
cd frontend
npm install
npm run dev
```

Depois abra `http://localhost:5173` e entre com `admin@coopersign.dev` e a senha `senha123`. O seed também cria um cliente, materiais, máquinas e serviços adicionais, então dá para registrar um pedido e seguir o fluxo completo.

Os comandos funcionam no PowerShell, no Git Bash e no terminal do Linux e do Mac. No Prompt de Comando (cmd) do Windows, troque `cp` por `copy`.

O frontend chama a API em `http://localhost:3000/api`. Para usar outro endereço, copie `frontend/.env.example` para `frontend/.env` e mude `VITE_API_URL`.

## Usuários de teste (só em desenvolvimento)

O seed cria, todos com a senha `senha123`:

| E-mail | Perfil |
|---|---|
| `admin@coopersign.dev` | Administrador |
| `operador@coopersign.dev` | Operador |
| `cliente@coopersign.dev` | Cliente |
| `admin@concorrente.dev` | Administrador de outra organização, para conferir o isolamento entre organizações |

## E-mail em desenvolvimento

Sem `SMTP_HOST` no `.env`, a API não envia e-mail: o link de nova senha aparece no terminal do backend. O link de convite de cliente não depende de e-mail, porque aparece na própria tela de **Contas de clientes**.

## Problemas comuns

- **A porta 5432 já está em uso:** já existe um PostgreSQL instalado na máquina. Pare esse serviço ou troque a porta: no `docker-compose.yml`, mude para `"5433:5432"`, e no `backend/.env` use `localhost:5433` na `DATABASE_URL`.
- **O `migrate deploy` não conecta no banco:** o Docker não está aberto ou o banco ainda está subindo. Confira com `docker ps` e rode o comando de novo depois de alguns segundos.
- **Erro dizendo que não encontra `src/generated/prisma`:** faltou rodar `npm run prisma:generate` dentro de `backend`.

## Testes e verificações

A partir da pasta Portal-Coopersign:

```bash
# backend
cd backend
npm test                 # testes
npm run test:coverage    # testes com cobertura (relatório em backend/coverage)
npm run lint             # Biome
npm run build            # compilação TypeScript

# frontend
cd ../frontend
npm test
npm run test:coverage
npm run lint             # ESLint
npm run build
```

Os testes do backend não precisam do banco: os services recebem um cliente do banco falso, e os testes HTTP usam `supertest` sobre o app Express.

## Mudando o banco

1. Altere `backend/prisma/schema.prisma`.
2. Rode `npx prisma migrate dev --name descricao_da_mudanca`. A migration é criada em `prisma/migrations` e aplicada no banco local.
3. Faça commit da migration junto com o código. Em produção ela é aplicada sozinha quando a nova versão sobe.

## Como contribuir

1. Crie uma issue descrevendo o problema ou a melhoria.
2. Crie uma branch a partir da `main` (`feature/...` ou `fix/...`).
3. Escreva o teste primeiro, depois o código (TDD).
4. Abra um pull request usando o modelo do repositório. O CI e o SonarCloud precisam passar antes do merge.
