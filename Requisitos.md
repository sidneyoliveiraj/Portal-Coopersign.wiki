# Requisitos

Os requisitos vêm do RFC aprovado no 7º semestre (v2.0). A coluna **Situação** mostra o que está implementado na versão em produção. Quando um requisito mudou durante o desenvolvimento, a mudança aparece aqui e o motivo está em [[Decisões técnicas|Decisoes-Tecnicas]].

## Requisitos funcionais

### Fluxo 1: cadastro e entrada de pedidos

| # | Requisito | Situação |
|---|---|---|
| RF01 | Cadastro de clientes: só o nome é obrigatório; CPF/CNPJ, contato e endereço são opcionais | Feito |
| RF02 | Cadastro de máquinas com nome, tipo e situação (ativa, em manutenção, inativa) | Feito |
| RF03 | Cadastro de materiais com tipo e preço por m² | Feito |
| RF04 | Cadastro de serviços adicionais (ilhós, solda, instalação etc.) com valor padrão | Feito |
| RF05 | Registrar pedido com cliente, material, medidas, quantidade, acabamento, prazo, forma de pagamento e referência ao arquivo de arte | Feito |
| RF06 | Obter as medidas do pedido a partir do arquivo | Feito, com mudança (ADR-005): as medidas são lidas do arquivo no navegador (PDF, PNG, JPEG, TIFF) e do nome do arquivo; o arquivo não é enviado ao servidor |
| RF07 | Informar as medidas manualmente quando o arquivo não as tiver | Feito |
| RF08 | Calcular a metragem total (medidas × quantidade) | Feito |
| RF09 | Calcular o valor base: preço do material × metragem cobrada, com mínimo de 1 m² por unidade (RN16) | Feito |
| RF10 | Adicionar serviços adicionais ao pedido como itens com valor próprio | Feito |
| RF11 | Ajustar o valor total com justificativa obrigatória | Feito |

### Fluxo 2: validação técnica (finalizador)

| # | Requisito | Situação |
|---|---|---|
| RF12 | Finalizador vê os pedidos pendentes de validação | Feito |
| RF13 | Aprovar o pedido envia para a fila da máquina escolhida | Feito |
| RF14 | Rejeitar o pedido exige justificativa | Feito |
| RF15 | Registrar observações técnicas antes da aprovação | Feito |

### Fluxo 3: fila de produção

| # | Requisito | Situação |
|---|---|---|
| RF16 | Filas separadas por máquina | Feito |
| RF17 | Priorizar a fila pelo prazo de entrega | Feito |
| RF18 | Operador vê a fila da sua máquina | Feito |
| RF19 | Atualizar o status: na fila → em produção → concluído | Feito; também existe "Voltar para a fila" para desfazer um início por engano |
| RF20 | Motivo obrigatório ao registrar retrabalho | Feito |
| RF21 | Retrabalho de garantia (pedido entregue que volta sem custo ao cliente) | Mudou (ADR-006): há um tipo só de retrabalho, sempre sem nova cobrança ao cliente, com custo obrigatório |
| RF22 | Atualização da fila em tempo real para todos os usuários (WebSocket) | Feito |
| RF23 | Gestor reposiciona um pedido na fila | Feito |

### Fluxo 4: faturamento e relatórios

| # | Requisito | Situação |
|---|---|---|
| RF24 | Fechar a conta de um cliente em qualquer período, somando os pedidos "em conta" concluídos | Feito; também lista todos os clientes com conta em aberto no período |
| RF25 | Relatório de receita por período | Feito, com resumo mês a mês (pedidos, m² rodados, m² cobrados e receita) |
| RF26 | Comprovante imprimível do pedido e do fechamento | Feito |
| RF27 | Custos de retrabalho de produção e de garantia separados | Mudou (ADR-006): um total único de gasto com retrabalho e a lista dos retrabalhos do período |
| RF28 | Painel de indicadores: receita total e por forma de pagamento, pedidos por máquina, taxa de retrabalho, tempo médio de produção | Feito, com gráficos |

### Fluxo 5: acompanhamento pelo cliente

| # | Requisito | Situação |
|---|---|---|
| RF29 | Cliente vê o status dos pedidos em andamento | Feito |
| RF30 | Cliente consulta o histórico dos seus pedidos | Feito |
| RF31 | Cliente vê apenas os próprios dados | Feito |

### Transversais

| # | Requisito | Situação |
|---|---|---|
| RF32 | Login com e-mail e senha | Feito, com "Esqueci minha senha" por e-mail |
| RF33 | Perfis de acesso: administrador, gestor, operador/finalizador e cliente | Feito |
| RF34 | Gestor cadastra usuários e define perfis | Feito |
| RF35 | Gestor cria a conta do cliente e envia convite por e-mail | Feito, com ajuste: o sistema gera um link de convite de uso único e com validade, e o gestor manda pelo WhatsApp, que é como a cooperativa fala com os clientes |
| RF36 | Cliente se cadastra por formulário público | Feito |
| RF37 | Cadastro feito pelo cliente fica inativo até a aprovação do gestor | Feito |
| RF38 | Várias organizações com dados isolados (multi-tenant) | Feito |

## Requisitos não funcionais

| # | Requisito | Como foi atendido |
|---|---|---|
| RNF01 | Resposta das operações principais abaixo de 300 ms | Tempo de resposta (p95) acompanhado no painel do Grafana |
| RNF02 | Disponibilidade de 99% | Containers com reinício automático; o deploy confere `/api/health` depois de publicar |
| RNF03 | 50 usuários simultâneos | API sem estado (JWT) e Postgres com pool de conexões |
| RNF04 | Autenticação com JWT | Token assinado com segredo do ambiente, válido por 8 horas |
| RNF05 | HTTPS | Caddy com certificado Let's Encrypt e HSTS |
| RNF06 | Interface responsiva | Menu recolhível e tabelas com rolagem lateral no celular |
| RNF07 | Hospedagem em nuvem pública | Máquina virtual no Azure |
| RNF08 | Deploy automatizado por CI/CD | GitHub Actions (ver [[Deploy e operação|Deploy-e-Operacao]]) |
| RNF09 | Containerização | Docker e Docker Compose |
| RNF10 | 75% de cobertura no backend com TDD | Acima de 94% de linhas |
| RNF11 | 25% de cobertura no frontend | Acima de 40% de linhas |
| RNF12 | Análise estática com SonarCloud no CI | Quality Gate em todo PR |
| RNF13 | Monitoramento com Prometheus e Grafana | Endpoint de métricas interno e painel "API Coopersign" |
| RNF14 | PostgreSQL | PostgreSQL 16 |
| RNF15 | SOLID e Clean Code | Camadas separadas, injeção do cliente do banco nos services, linters no CI |
| RNF16 | LGPD | Ver [[Segurança e LGPD|Seguranca-e-LGPD]] |
| RNF17 | Isolamento de dados entre organizações | Filtro automático por organização e chaves estrangeiras compostas |

## Regras de negócio

| Regra | Descrição |
|---|---|
| RN01 | Só pedidos aprovados pelo finalizador entram na fila de produção |
| RN02 | Um pedido fica na fila de uma única máquina |
| RN03 | Valor base = preço do material (m²) × metragem cobrada |
| RN04 | Valor total = valor base + serviços adicionais + ajustes manuais |
| RN05 | Retrabalho exige motivo e custo registrados |
| RN06 | Retrabalho não gera nova cobrança ao cliente; o custo entra como gasto da cooperativa (alterada, ver ADR-006) |
| RN07 | A forma de pagamento padrão é "à vista"; o gestor pode mudar para "em conta" |
| RN08 | Pedidos "em conta" acumulam na conta do cliente até o gestor fechar a conta |
| RN09 | Os relatórios de receita consideram todos os pedidos concluídos, à vista ou em conta |
| RN10 | O cliente só vê os pedidos ligados ao próprio cadastro |
| RN11 | A fila é ordenada pelo prazo de entrega |
| RN12 | Máquina em manutenção ou inativa não recebe pedidos |
| RN13 | Ajuste manual de valor exige justificativa (auditoria) |
| RN14 | Cadastro feito pelo próprio cliente fica inativo até a aprovação do gestor |
| RN15 | Todo usuário e todo registro pertencem a uma única organização; nada é compartilhado entre organizações |
| RN16 | Cobrança mínima de 1 m² por unidade: metragem cobrada = maior valor entre (largura × altura) e 1, vezes a quantidade. A metragem real continua registrada (adicionada em novembro, ver ADR-004) |

## Fora do escopo

- Guardar os arquivos de arte: eles são pesados e continuam na rede da cooperativa; o sistema guarda só a referência.
- Emissão de nota fiscal.
- Controle de estoque de material.
- Pagamento online.
