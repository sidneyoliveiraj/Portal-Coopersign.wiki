# Arquitetura

Arquitetura cliente-servidor: SPA em React consumindo uma API REST em Node.js/Express, com dados no PostgreSQL. O tempo real da fila usa Socket.io no mesmo processo da API.

A arquitetura é descrita com o modelo C4, conforme a seção 5.1 do RFC. O RFC previa o backend em Python/FastAPI; a implementação usa Node.js + TypeScript, decisão registrada na ADR-001 ([[Decisões técnicas|Decisoes-Tecnicas]]).

## Nível 1: contexto

[![C4 nível 1: diagrama de contexto](https://raw.githubusercontent.com/wiki/sidneyoliveiraj/Portal-Coopersign/images/c4-nivel1-contexto.png)](https://raw.githubusercontent.com/wiki/sidneyoliveiraj/Portal-Coopersign/images/c4-nivel1-contexto.png)

Gestor, operador/finalizador e cliente acessam o sistema pelo navegador. O único e-mail enviado (SMTP) é o link de redefinição de senha; o convite do cliente é um link gerado em "Contas de clientes" e enviado pelo gestor por WhatsApp.

Os arquivos de arte não passam pelo servidor: o navegador lê as medidas localmente e o sistema armazena apenas a referência do arquivo (nome, link ou origem).

## Nível 2: containers

[![C4 nível 2: diagrama de containers](https://raw.githubusercontent.com/wiki/sidneyoliveiraj/Portal-Coopersign/images/c4-nivel2-containers.png)](https://raw.githubusercontent.com/wiki/sidneyoliveiraj/Portal-Coopersign/images/c4-nivel2-containers.png)

### Implantação em produção

Em produção, os containers rodam com Docker Compose numa máquina virtual Ubuntu 24.04 no Azure (região Chile Central). O envio de e-mail usa o SMTP do Gmail.

[![C4: diagrama de implantação em produção](https://raw.githubusercontent.com/wiki/sidneyoliveiraj/Portal-Coopersign/images/c4-implantacao.png)](https://raw.githubusercontent.com/wiki/sidneyoliveiraj/Portal-Coopersign/images/c4-implantacao.png)

| Container | Tecnologia | Papel |
|---|---|---|
| Caddy | Caddy 2.8 | Única porta pública (80/443). Emite e renova o certificado HTTPS e aplica os cabeçalhos de segurança |
| Frontend | React, Vite, Mantine, nginx sem root | Telas. O nginx entrega os arquivos estáticos e repassa `/api` e `/socket.io` para a API |
| API | Node.js 22, Express 5, Prisma 7, Socket.io | Regras de negócio, autenticação, eventos em tempo real e métricas |
| Banco | PostgreSQL 16 | Dados de todas as organizações, separados por `organizacao_id` |
| Backup | PostgreSQL 16 (`pg_dump`) | Copia o banco uma vez por dia para a pasta `backups` da máquina virtual e apaga as cópias com mais de 14 dias |
| Prometheus | Prometheus 2.55 | Lê as métricas da API pela rede interna. O `/metrics` não fica exposto na internet |
| Grafana | Grafana 11 | Painel com API no ar, requisições por rota, tempo de resposta, erros 5xx, memória e event loop |

## Nível 3: componentes da API

[![C4 nível 3: componentes da API](https://raw.githubusercontent.com/wiki/sidneyoliveiraj/Portal-Coopersign/images/c4-nivel3-componentes.png)](https://raw.githubusercontent.com/wiki/sidneyoliveiraj/Portal-Coopersign/images/c4-nivel3-componentes.png)

Responsabilidades das camadas:

- **Routes** (`backend/src/routes`): definem caminho, perfis permitidos e limites de tentativa.
- **Controllers** (`backend/src/controllers`): convertem erros de negócio em respostas HTTP (400, 404, 409), sem regra de negócio.
- **Services** (`backend/src/services`): regras de negócio em funções que recebem o cliente do banco por parâmetro, o que permite testá-las com um cliente falso, sem PostgreSQL.
- **Repositories** (`backend/src/repositories`): consultas ao banco. Ações concorrentes (iniciar, concluir, fechar conta) usam `updateMany` com o status esperado no `where` e conferem quantas linhas mudaram, para que duas requisições simultâneas não gravem a mesma transição.
- **`lib/prisma-tenant.ts`**: extensão do Prisma que aplica o `organizacao_id` do token em todas as consultas (RN15).
- **`lib/tempo-real.ts`**: cada conexão entra na sala da própria organização; quando um pedido muda, só essa sala recebe o aviso e as telas recarregam os dados pela API (ADR-007).

### Frontend

- `src/pages`: uma página por tela; `src/components`: partes reaproveitadas (layout, formulário de retrabalho, tabela de cadastro).
- `src/api.ts`: chamadas à API com o token; `src/auth.tsx`: sessão e perfil do usuário.
- Funções puras testadas separadamente: `formato.ts` (moeda, área, RN16), `medidasArquivo.ts` (medidas do PDF e de imagens), `nomeArquivo.ts` (dados do nome do arquivo), `filtroPedidos.ts`.

## Modelo de dados

[![Modelo de dados (DER)](https://raw.githubusercontent.com/wiki/sidneyoliveiraj/Portal-Coopersign/images/modelo-de-dados.png)](https://raw.githubusercontent.com/wiki/sidneyoliveiraj/Portal-Coopersign/images/modelo-de-dados.png)

O DER reflete o esquema atual (`backend/prisma/schema.prisma`). Alterações em relação ao DER do RFC (seção 5.2):

- os ids passaram a ser UUID;
- entrou a tabela `token_acesso`, para os links de convite e de nova senha;
- o retrabalho guarda o custo operacional e o status de onde o pedido saiu;
- a aprovação do cadastro feito pelo próprio cliente fica no usuário (`ativo`);
- o pedido ganhou os campos da validação e da fila: observação técnica, motivo da rejeição, posição na fila, início e conclusão.

Outros pontos do modelo:

- Status do pedido: `AGUARDANDO_VALIDACAO`, `NA_FILA`, `EM_PRODUCAO`, `CONCLUIDO`, `RETRABALHO`, `FATURADO`, `REJEITADO`.
- Pedido, cliente, material e máquina se ligam por chave estrangeira composta `(organizacao_id, id)`. Assim o banco também impede um pedido de apontar para o cliente de outra organização.
- Valores e medidas usam `DECIMAL`, não ponto flutuante, para evitar erro de arredondamento.
- O token de convite e de nova senha é armazenado apenas como hash, com validade e data de uso.
- O esquema completo está em `backend/prisma/schema.prisma` e as 20 migrations em `backend/prisma/migrations`.

## Atributos de qualidade

| Atributo | Como é atendido | Limitação atual |
|---|---|---|
| Robustez | Validação de entrada nos services; erros de negócio convertidos em 400, 404 e 409; tratador central de erros na API, que responde 500 sem expor detalhes internos; transações nas operações com várias gravações (fechamento de conta, fila, cadastro) | — |
| Disponibilidade | `restart: unless-stopped` em todos os containers; a API só inicia depois do healthcheck do PostgreSQL; o deploy confere `/api/health` após publicar | Instância única: manutenção da VM interrompe o sistema |
| Resiliência | Backup diário do banco com retenção de 14 dias; rollback pelo workflow Deploy com o commit anterior; migrations aplicadas na inicialização da API | O backup fica no disco da própria VM |
| Desempenho | Tempo de resposta (p95), erros 5xx e atraso do event loop monitorados no Grafana; o evento de tempo real carrega só o aviso, e cada tela busca apenas os dados da própria organização | — |
| Escalabilidade | API sem estado de sessão (JWT); várias organizações na mesma instalação (multi-tenant) | O Socket.io roda em uma instância; escalar horizontalmente exige um adapter compartilhado (ex.: Redis) |
| Extensibilidade | Camadas separadas, com o mesmo caminho para cada funcionalidade nova (route → controller → service → repository); esquema versionado por migrations | — |

**Consistência e disponibilidade (CAP).** Há um único PostgreSQL, sem réplicas. O sistema prioriza consistência: transações e concorrência otimista (ADR-008) impedem gravações conflitantes no fechamento de conta e na fila. Se o banco ficar indisponível, a API responde erro em vez de servir dados desatualizados.
