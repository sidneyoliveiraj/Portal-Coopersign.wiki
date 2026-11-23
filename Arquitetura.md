# Arquitetura

A arquitetura é cliente-servidor: uma SPA em React conversa com uma API REST em Node.js/Express, que guarda os dados no PostgreSQL. O tempo real da fila usa Socket.io no mesmo servidor da API. Os diagramas seguem o modelo C4.

## Nível 1: contexto

```mermaid
flowchart TB
    gestor([Gestor / Administrador<br/>cadastra pedidos, fecha contas, vê relatórios])
    operador([Operador / Finalizador<br/>valida arquivos e trabalha na fila])
    cliente([Cliente<br/>acompanha os próprios pedidos])

    sistema[[Portal Coopersign<br/>pedidos, validação, fila por máquina,<br/>faturamento e acompanhamento]]

    email[(Gmail SMTP<br/>convites e recuperação de senha)]
    rede[(Rede da cooperativa<br/>arquivos de arte)]

    gestor --> sistema
    operador --> sistema
    cliente --> sistema
    sistema -->|envia e-mails| email
    sistema -. guarda só a referência .-> rede
```

Os arquivos de arte não passam pelo servidor. O navegador lê as medidas do arquivo localmente e o sistema guarda só a referência (nome, link ou origem).

## Nível 2: containers

```mermaid
flowchart LR
    usuario([Navegador])

    subgraph VM[Máquina virtual no Azure - Docker Compose]
        caddy[Caddy<br/>HTTPS e proxy reverso]
        front[Frontend<br/>React + Vite servido por nginx]
        api[API<br/>Node.js + TypeScript + Express 5<br/>REST e Socket.io]
        db[(PostgreSQL 16)]
        prom[Prometheus<br/>coleta métricas a cada 15 s]
        graf[Grafana<br/>painel API Coopersign]
    end

    usuario -->|HTTPS 443| caddy
    caddy -->|/| front
    caddy -->|/grafana| graf
    front -->|/api e /socket.io| api
    api -->|SQL via Prisma| db
    prom -->|/metrics, rede interna| api
    graf --> prom
    api -->|SMTP 587| gmail[(Gmail)]
```

| Container | Tecnologia | Papel |
|---|---|---|
| Caddy | Caddy 2.8 | Única porta pública (80/443). Emite e renova o certificado HTTPS e aplica os cabeçalhos de segurança |
| Frontend | React, Vite, Mantine, nginx sem root | Telas. O nginx entrega os arquivos estáticos e repassa `/api` e `/socket.io` para a API |
| API | Node.js 22, Express 5, Prisma 7, Socket.io | Regras de negócio, autenticação, eventos em tempo real e métricas |
| Banco | PostgreSQL 16 | Dados de todas as organizações, separados por `organizacao_id` |
| Prometheus | Prometheus 2.55 | Lê as métricas da API pela rede interna. O `/metrics` não fica exposto na internet |
| Grafana | Grafana 11 | Painel com API no ar, requisições por rota, tempo de resposta, erros 5xx, memória e event loop |

## Nível 3: componentes da API

```mermaid
flowchart TB
    req([Requisição HTTP]) --> mw
    subgraph API
        mw[Middlewares<br/>helmet, limite de tentativas,<br/>autenticar JWT, autorizar perfil,<br/>injetar organização]
        routes[Routes<br/>uma por recurso]
        ctrl[Controllers<br/>leem a requisição e devolvem<br/>o status HTTP certo]
        svc[Services<br/>regras de negócio: cálculo,<br/>fila, faturamento, acesso]
        repo[Repositories<br/>consultas Prisma]
        rt[Tempo real<br/>Socket.io por organização]
        met[Métricas<br/>prom-client]
    end
    mw --> routes --> ctrl --> svc --> repo --> db[(PostgreSQL)]
    ctrl -. depois de alterar pedido .-> rt
    mw -. conta requisições .-> met
```

- **Routes** (`backend/src/routes`): definem caminho, perfis permitidos e limites de tentativa.
- **Controllers** (`backend/src/controllers`): convertem erros de negócio em respostas HTTP (400, 404, 409). Não têm regra de negócio.
- **Services** (`backend/src/services`): regras de negócio em funções que recebem o cliente do banco por parâmetro. Nos testes, recebem um banco falso, então a regra é testada sem PostgreSQL.
- **Repositories** (`backend/src/repositories`): as consultas. Ações concorrentes (iniciar, concluir, fechar conta) usam `updateMany` com o status esperado no `where` e conferem quantas linhas mudaram, para dois cliques não gravarem duas vezes.
- **`lib/prisma-tenant.ts`**: extensão do Prisma que acrescenta `organizacao_id` do token em toda consulta, para nenhum código esquecer o filtro (RN15).
- **`lib/tempo-real.ts`**: cada usuário entra na sala da própria organização. Quando um pedido muda, só a organização dele é avisada e as telas buscam os dados de novo.

### Frontend

- `src/pages`: uma página por tela; `src/components`: partes reaproveitadas (layout, formulário de retrabalho, tabela de cadastro).
- `src/api.ts`: chamadas à API com o token; `src/auth.tsx`: sessão e perfil do usuário.
- Funções puras testadas separadamente: `formato.ts` (moeda, área, RN16), `medidasArquivo.ts` (medidas do PDF e de imagens), `nomeArquivo.ts` (dados do nome do arquivo), `filtroPedidos.ts`.

## Modelo de dados

```mermaid
erDiagram
    ORGANIZACAO ||--o{ USUARIO : tem
    ORGANIZACAO ||--o{ CLIENTE : tem
    ORGANIZACAO ||--o{ MAQUINA : tem
    ORGANIZACAO ||--o{ MATERIAL : tem
    ORGANIZACAO ||--o{ SERVICO_ADICIONAL : tem
    ORGANIZACAO ||--o{ PEDIDO : tem
    CLIENTE ||--o{ PEDIDO : faz
    CLIENTE |o--o{ USUARIO : "acessa como"
    MATERIAL ||--o{ PEDIDO : usa
    MAQUINA |o--o{ PEDIDO : produz
    PEDIDO ||--o{ PEDIDO_SERVICO : inclui
    SERVICO_ADICIONAL ||--o{ PEDIDO_SERVICO : "é cobrado em"
    PEDIDO ||--o{ RETRABALHO : tem
    PEDIDO ||--o{ AJUSTE_VALOR : tem
    USUARIO ||--o{ TOKEN_ACESSO : recebe

    PEDIDO {
        uuid id
        uuid organizacao_id
        enum status
        decimal largura
        decimal altura
        int quantidade
        string arquivo_url
        enum forma_pagamento
        datetime prazo_entrega
        decimal metragem_total
        decimal valor_base
        decimal valor_total
        int posicao_fila
        datetime iniciado_em
        datetime concluido_em
    }
    RETRABALHO {
        uuid id
        string motivo
        decimal custo_operacional
        enum status_origem
    }
    TOKEN_ACESSO {
        uuid id
        enum tipo
        string token_hash
        datetime expira_em
        datetime usado_em
    }
```

- Status do pedido: `AGUARDANDO_VALIDACAO`, `NA_FILA`, `EM_PRODUCAO`, `CONCLUIDO`, `RETRABALHO`, `FATURADO`, `REJEITADO`.
- Pedido, cliente, material e máquina se ligam por chave estrangeira composta `(organizacao_id, id)`. Assim o banco também impede um pedido de apontar para o cliente de outra organização.
- Valores e medidas usam `DECIMAL`, não ponto flutuante, para não errar centavos.
- O token de convite e de nova senha é salvo só como hash, com validade e data de uso.
- O esquema completo está em `backend/prisma/schema.prisma` e as 20 migrations em `backend/prisma/migrations`.
