# Arquitetura

A arquitetura é cliente-servidor: uma SPA em React conversa com uma API REST em Node.js/Express, que guarda os dados no PostgreSQL. O tempo real da fila usa Socket.io no mesmo servidor da API.

Os diagramas seguem o modelo C4, no mesmo padrão do RFC (seção 5.1), feitos no Structurizr. O RFC assinado mostra a API em Python/FastAPI. A troca para Node.js + TypeScript está registrada na ADR-001, em [[Decisões técnicas|Decisoes-Tecnicas]], e os diagramas abaixo mostram o sistema como foi construído. Clique numa imagem para abrir em tamanho real.

## Nível 1: contexto

[![C4 nível 1: diagrama de contexto](https://raw.githubusercontent.com/wiki/sidneyoliveiraj/Portal-Coopersign/images/c4-nivel1-contexto.png)](https://raw.githubusercontent.com/wiki/sidneyoliveiraj/Portal-Coopersign/images/c4-nivel1-contexto.png)

Gestor, operador/finalizador e cliente usam o sistema pelo navegador. Por e-mail (SMTP) o sistema envia só o link de nova senha. O convite do cliente é um link gerado na tela "Contas de clientes", que o gestor manda pelo WhatsApp.

Os arquivos de arte não passam pelo servidor. O navegador lê as medidas do arquivo localmente e o sistema guarda só a referência (nome, link ou origem).

## Nível 2: containers

[![C4 nível 2: diagrama de containers](https://raw.githubusercontent.com/wiki/sidneyoliveiraj/Portal-Coopersign/images/c4-nivel2-containers.png)](https://raw.githubusercontent.com/wiki/sidneyoliveiraj/Portal-Coopersign/images/c4-nivel2-containers.png)

### Implantação em produção

Em produção, os containers rodam numa máquina virtual do Azure com Docker Compose:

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

[![C4 nível 3: componentes da API](https://raw.githubusercontent.com/wiki/sidneyoliveiraj/Portal-Coopersign/images/c4-nivel3-componentes.png)](https://raw.githubusercontent.com/wiki/sidneyoliveiraj/Portal-Coopersign/images/c4-nivel3-componentes.png)

### O caminho de uma requisição dentro da API

O diagrama abaixo detalha o nível 3 com as peças que o C4 resume: os middlewares, o tempo real e as métricas.

```mermaid
flowchart TB
    req([Requisição HTTP]) --> mw
    subgraph API
        mw[Middlewares<br/>helmet, limite de tentativas,<br/>autenticar JWT, autorizar perfil,<br/>injetar organização]
        routes[Routes<br/>uma por recurso]
        ctrl[Controllers<br/>leem a requisição e devolvem<br/>o status HTTP certo]
        svc[Services<br/>regras de negócio: cálculo,<br/>fila, fechamento de conta, acesso]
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

[![Modelo de dados (DER)](https://raw.githubusercontent.com/wiki/sidneyoliveiraj/Portal-Coopersign/images/modelo-de-dados.png)](https://raw.githubusercontent.com/wiki/sidneyoliveiraj/Portal-Coopersign/images/modelo-de-dados.png)

O DER segue o padrão do RFC (seção 5.2), com as tabelas e colunas do banco como está hoje (`backend/prisma/schema.prisma`). Em relação ao DER do RFC, mudou o seguinte:

- os ids passaram a ser UUID;
- entrou a tabela `token_acesso`, para os links de convite e de nova senha;
- o retrabalho guarda o custo operacional e o status de onde o pedido saiu;
- a aprovação do cadastro feito pelo próprio cliente fica no usuário (`ativo`);
- o pedido ganhou os campos da validação e da fila: observação técnica, motivo da rejeição, posição na fila, início e conclusão.

Outros pontos do modelo:

- Status do pedido: `AGUARDANDO_VALIDACAO`, `NA_FILA`, `EM_PRODUCAO`, `CONCLUIDO`, `RETRABALHO`, `FATURADO`, `REJEITADO`.
- Pedido, cliente, material e máquina se ligam por chave estrangeira composta `(organizacao_id, id)`. Assim o banco também impede um pedido de apontar para o cliente de outra organização.
- Valores e medidas usam `DECIMAL`, não ponto flutuante, para não errar centavos.
- O token de convite e de nova senha é salvo só como hash, com validade e data de uso.
- O esquema completo está em `backend/prisma/schema.prisma` e as 20 migrations em `backend/prisma/migrations`.
