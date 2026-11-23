# Decisões técnicas

Registro das decisões que mudaram o projeto, no formato contexto → decisão → consequências. Decisões menores ficam nas issues e nos pull requests.

## ADR-001: Node.js + TypeScript + Express no backend

**Contexto.** O RFC previa Python com FastAPI. Em agosto de 2026 o backend chegou a ser iniciado em NestJS e depois de novo em FastAPI, antes de qualquer regra de negócio pronta.

**Decisão (21/08/2026).** Node.js + TypeScript + Express, com React no frontend.

**Por quê.**
- Uma linguagem só (TypeScript) no frontend e no backend, sem troca de contexto entre linguagens.
- Express é pequeno e deixa a estrutura em camadas explícita (routes, controllers, services, repositories), sem a "mágica" de decorators do NestJS.
- Tipagem estática pega erro de campo e de tipo antes de rodar.

**Consequências.** As trocas anteriores não aproveitaram código, só a modelagem. A partir daqui a stack não mudou mais.

## ADR-002: Prisma como acesso ao banco

**Contexto.** Era preciso versionar o esquema do banco e garantir o filtro por organização em todas as consultas.

**Decisão (10/09/2026).** Prisma (hoje na versão 7) com PostgreSQL.

**Por quê.**
- O esquema fica num arquivo só (`schema.prisma`) e cada mudança vira uma migration versionada no Git.
- O cliente gerado é tipado: consultar um campo que não existe é erro de compilação.
- As *Client Extensions* permitem colocar o filtro de organização num lugar só (ADR-003).

**Consequências.** O cliente gerado não vai para o Git; o CI roda `prisma generate` antes de compilar. Migrations que o `migrate dev` não consegue gerar sozinho (remover valor de enum) foram escritas à mão e conferidas com `prisma migrate diff`.

## ADR-003: multi-tenant por coluna `organizacao_id`

**Contexto.** O RFC prevê várias organizações na mesma instalação (RF38), pensando em outras cooperativas ou em unidades da própria Coopersign no futuro.

**Opções.** Banco por organização, schema por organização, ou uma coluna em cada tabela.

**Decisão.** Coluna `organizacao_id` nas tabelas principais, com três travas:
1. o token JWT carrega a organização do usuário;
2. uma extensão do Prisma (`lib/prisma-tenant.ts`) acrescenta `organizacao_id` em toda leitura e escrita;
3. chaves estrangeiras compostas `(organizacao_id, id)` entre pedido, cliente, material e máquina, para o banco recusar uma ligação entre organizações.

**Consequências.** Um banco e uma migration servem para todas as organizações. O isolamento foi testado com duas organizações: o seed cria uma segunda organização só para isso. A terceira trava entrou depois de um code review de colega no PR #1.

## ADR-004: cobrança mínima de 1 m² por unidade (RN16)

**Contexto.** Ao lançar um pedido real de peças pequenas, o valor calculado pela fórmula do RFC (preço × área) ficou bem abaixo do que a Coopersign cobra. Na prática, cada peça é cobrada como no mínimo 1 m².

**Decisão (06/11/2026).** Nova regra RN16: metragem cobrada = maior valor entre (largura × altura) e 1, vezes a quantidade. A metragem real continua gravada e aparece nos relatórios ao lado da cobrada.

**Consequências.** O cálculo fica no service e no frontend (para mostrar o valor enquanto digita), com testes nos dois lados. As medidas na tela passaram a ser em centímetros, como a equipe já trabalha.

## ADR-005: medidas lidas do arquivo no navegador (RF06)

**Contexto.** O RF06 pedia obter as medidas "a partir do link do arquivo". Na prática a arte chega por WhatsApp, e-mail, WeTransfer ou pendrive, e os arquivos são pesados (centenas de MB).

**Decisão.**
- O botão "Ler dados do arquivo" abre o arquivo **no navegador** e lê as medidas de PDF, PNG, JPEG e TIFF. Nada é enviado ao servidor.
- O nome do arquivo também é lido (cliente, material, medida e quantidade), seguindo o padrão descrito no [[Manual de uso|Manual-de-Uso]].
- O campo "Link do arquivo" virou "Referência do arquivo" e aceita qualquer texto (link, nome do arquivo ou "WhatsApp do cliente").

**Consequências.** Não há armazenamento de arte nem custo de upload. Arquivos CDR não são lidos; as medidas são digitadas. O cliente e o material só são preenchidos quando batem com um único cadastro, para o sistema nunca escolher errado.

## ADR-006: um tipo só de retrabalho (muda RF21, RF27 e RN06)

**Contexto.** O RFC separava retrabalho de produção e de garantia. Validando com a Coopersign, apareceu que, para eles, retrabalho é sempre um erro da cooperativa: o cliente não paga de novo, e o que importa é saber quanto foi gasto. "Retrabalho" durante a produção era, na verdade, só desfazer um início por engano.

**Decisão (13/11/2026).**
- Em produção, o botão é **Voltar para a fila**.
- Retrabalho só existe para pedido concluído ou faturado, com motivo e custo obrigatórios. O pedido volta para a fila por prazo e, ao terminar, volta ao status anterior, sem nova cobrança.
- Os relatórios mostram um total de gasto com retrabalho e a lista dos retrabalhos do período.
- Retrabalho não ganha prioridade automática na fila: segundo a equipe, "às vezes passa na frente, depende da demanda". O gestor reposiciona quando precisa.

**Consequências.** Migration `retrabalho_unico` (sai a coluna `garantia`, entra `status_origem`). O RFC original não foi reescrito; a mudança fica registrada aqui e na página [[Requisitos]].

## ADR-007: tempo real com Socket.io avisando e a tela buscando de novo

**Contexto.** A fila precisa atualizar em todas as telas abertas sem recarregar (RF22).

**Decisão.** Socket.io no mesmo servidor da API. Cada usuário entra na sala da sua organização. Quando um pedido muda, a API emite só o aviso "pedidos atualizados" e cada tela busca os dados de novo pela API REST.

**Por quê.** O dado continua passando pelas mesmas regras de perfil da API REST, então o evento não precisa carregar dados nem repetir essas regras. O volume da cooperativa é baixo, então o custo da nova busca é pequeno.

## ADR-008: concorrência otimista nas ações da fila e no fechamento

**Contexto.** Dois operadores (ou um clique duplo) podiam iniciar ou concluir o mesmo pedido duas vezes, e um fechamento de conta podia pegar um pedido que mudou no meio.

**Decisão.** As ações gravam com `updateMany` filtrando pelo status lido antes e conferem se exatamente uma linha mudou. O fechamento de conta roda numa transação e é desfeito se a quantidade não bater.

**Consequências.** A segunda tentativa recebe erro 400 com mensagem clara e a tela atualiza. Não há travas no banco nem filas extras.

## ADR-009: hospedagem em máquina virtual no Azure, região Chile Central

**Contexto.** O Playbook proíbe plataformas que escondem a infraestrutura (Vercel, Netlify, Render) e pede produção estável até a divulgação das notas. A conta Azure for Students tem crédito de estudante e libera só algumas regiões.

**Decisão.** Uma VM Ubuntu 24.04 (`Standard_B2als_v2`, 2 vCPU e 4 GB) rodando tudo em Docker Compose: Caddy, frontend, API, PostgreSQL, Prometheus e Grafana.

**Por que Chile Central.** A política da conta de estudante só permite canadacentral, chilecentral, northcentralus, brazilsouth e italynorth, e em Brazil South nenhum tamanho de VM pequeno está liberado para a assinatura (`NotAvailableForSubscription`). Chile Central é a região liberada mais perto do Brasil, com cerca de 50 ms a mais de latência, imperceptível nas telas do sistema.

**Consequências.**
- Custo de cerca de US$ 47 por mês, coberto pelo crédito.
- Controle total do ambiente (portas, proxy, certificados e monitoramento), que é o que a disciplina pede.
- Os dados ficam fora do Brasil, o que a LGPD permite com as garantias adequadas (ver [[Segurança e LGPD|Seguranca-e-LGPD]]).
- Se a Coopersign tiver um domínio próprio, basta trocar a variável `DOMINIO` e o Caddy emite o novo certificado.

## ADR-010: deploy pelo GitHub Actions com imagens por commit

**Contexto.** Deploy manual por SSH ou FTP é proibido pelo Playbook, e era preciso conseguir voltar uma versão com segurança.

**Decisão.**
- Quando o CI passa na `main`, o workflow **Deploy** gera as imagens Docker com a tag do commit, publica no GitHub Container Registry e atualiza a VM. Ninguém entra na VM para publicar.
- Os segredos ficam no environment `producao` do GitHub; o `.env` da VM é montado pelo workflow.
- Para voltar uma versão, roda-se o mesmo workflow manualmente informando o commit. A imagem daquele commit já existe e não é gerada de novo.

**Consequências.** Tudo que vai para produção passou por lint, build, testes e SonarCloud. O workflow só roda para push na `main` do próprio repositório, nunca para código vindo de fork. Detalhes em [[Deploy e operação|Deploy-e-Operacao]].

## ADR-011: Biome como linter do backend

**Contexto.** O backend usa TypeScript 7, e o `typescript-eslint` ainda não suporta essa versão.

**Decisão.** Biome no backend (regras recomendadas, sem formatação automática) e ESLint no frontend, que está numa versão de TypeScript suportada. Os dois rodam no CI.

**Consequências.** A primeira execução corrigiu imports só de tipo (`import type`) e trocou as asserções `!` em `req.prisma!` por funções que falham com mensagem clara se o middleware faltar (`lib/requisicao.ts`).

## ADR-012: limite de tentativas no login e cabeçalhos de segurança

**Contexto.** Com o sistema na internet, o login fica exposto a tentativas de adivinhar senha.

**Decisão.**
- `express-rate-limit`: 10 erros de login a cada 15 minutos por IP (login certo não conta) e 20 pedidos a cada 15 minutos nas rotas de conta (cadastro, convite, nova senha).
- `trust proxy` só para endereços internos, para a API enxergar o IP real que o Caddy repassa sem aceitar um IP inventado por quem está de fora.
- `helmet` na API, cabeçalhos HSTS, nosniff e anti-iframe no Caddy, sem o cabeçalho que revela a tecnologia.

**Consequências.** Teste automatizado confere que a 11ª tentativa recebe 429. Nos demais testes o limite é desligado por variável de ambiente.
