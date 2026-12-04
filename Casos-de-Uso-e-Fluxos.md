# Casos de uso e fluxos

## Perfis de usuário

| Perfil | Quem é na Coopersign | O que pode fazer |
|---|---|---|
| Administrador | Responsável pelo sistema | Tudo o que o gestor faz |
| Gestor | Administração e financeiro | Cadastros, pedidos, ajustes de valor, validação, fila, retrabalho, fechamento de conta, relatórios, usuários e aprovação de clientes |
| Operador / finalizador | Valida os arquivos e opera as máquinas | Ver pedidos, validar (aprovar ou rejeitar), trabalhar na fila e registrar retrabalho |
| Cliente | Empresa ou pessoa que encomenda serviços | Ver só os próprios pedidos, em andamento e no histórico |

Cada perfil é conferido na API, rota por rota (middleware `autorizar`), e não só escondendo botões na tela.

## Personas

- **Gestor:** perde horas no fim de cada período cruzando planilhas para fechar o faturamento e tem medo de cobrar errado. Quer saber o que está em produção e fechar contas sem erro.
- **Operador / finalizador:** organiza a fila de cabeça ou em papel, com prioridades que mudam o tempo todo e retrabalho sem registro. Quer saber o que imprimir primeiro.
- **Cliente:** liga ou manda mensagem para saber se o pedido está pronto. Quer acompanhar sem precisar perguntar.

## Casos de uso

Os diagramas são os do RFC (seção 2.2, Figura 1), feitos em PlantUML, um por ator. Clique numa imagem para abrir em tamanho real.

**Gestor e administrador** (o administrador herda tudo o que o gestor faz)

[![Casos de uso do gestor e do administrador](https://raw.githubusercontent.com/wiki/sidneyoliveiraj/Portal-Coopersign/images/casos-de-uso-gestor.png)](https://raw.githubusercontent.com/wiki/sidneyoliveiraj/Portal-Coopersign/images/casos-de-uso-gestor.png)

**Operador / finalizador**

[![Casos de uso do operador e finalizador](https://raw.githubusercontent.com/wiki/sidneyoliveiraj/Portal-Coopersign/images/casos-de-uso-operador.png)](https://raw.githubusercontent.com/wiki/sidneyoliveiraj/Portal-Coopersign/images/casos-de-uso-operador.png)

**Cliente**

[![Casos de uso do cliente](https://raw.githubusercontent.com/wiki/sidneyoliveiraj/Portal-Coopersign/images/casos-de-uso-cliente.png)](https://raw.githubusercontent.com/wiki/sidneyoliveiraj/Portal-Coopersign/images/casos-de-uso-cliente.png)

No sistema entregue, três pontos ficaram diferentes do diagrama:

- O gestor também valida pedidos e registra retrabalho. A API libera os dois perfis, porque na cooperativa quem faz isso depende do dia.
- "Ajustar pedido" virou ajuste de valor com justificativa e troca da forma de pagamento. As medidas não mudam depois que o pedido é salvo.
- O retrabalho devolve o pedido para a fila da máquina, e não para a validação.

| Caso de uso | Ator | Requisitos |
|---|---|---|
| Entrar no sistema e recuperar a senha | Todos | RF32, RF33 |
| Gerenciar cadastros | Gestor | RF01 a RF04 |
| Gerenciar usuários, convidar e aprovar clientes | Gestor | RF34 a RF37 |
| Registrar pedido (com leitura das medidas do arquivo) | Gestor | RF05 a RF10 |
| Ajustar valor | Gestor | RF11, RN13 |
| Validar pedido | Operador / finalizador e gestor | RF12 a RF15 |
| Trabalhar na fila | Operador e gestor | RF16 a RF19, RF22, RF23 |
| Registrar retrabalho | Operador e gestor | RF20, RF21 |
| Fechar conta e imprimir comprovante | Gestor | RF24, RF26 |
| Ver relatórios e indicadores | Gestor | RF25, RF27, RF28 |
| Cadastrar-se e acompanhar pedidos | Cliente | RF29 a RF31, RF36 |

## Fluxos de negócio completos

A linha Web Apps do Playbook pede ao menos três fluxos de negócio completos. Os quatro abaixo seguem o fluxo principal e os fluxos alternativos do RFC (seções 3.1 e 3.2), do jeito que funcionam no sistema.

### 1. Do pedido à entrega

```mermaid
flowchart TB
    A[Gestor registra o pedido] --> B{Finalizador valida}
    B -- rejeita com motivo --> R[Rejeitado]
    B -- aprova e escolhe a máquina --> F[Na fila da máquina]
    F --> P[Em produção]
    P -- voltar para a fila --> F
    P --> C[Concluído]
```

1. O gestor escolhe cliente e material, informa as medidas (ou lê do arquivo), a quantidade, o prazo e a forma de pagamento. O sistema calcula a metragem e o valor na hora (RN03, RN04, RN16).
2. O pedido aparece em **Validação técnica**. O finalizador confere o arquivo, anota observações e aprova, escolhendo uma máquina ativa (RN12), ou rejeita com o motivo.
3. Aprovado, o pedido entra na fila da máquina, na posição do seu prazo (RN11). O gestor pode mudar a posição.
4. O operador inicia e conclui o pedido. Todas as telas abertas atualizam na hora, sem recarregar.
5. O cliente acompanha o status no portal.

### 2. Conta do cliente e fechamento

1. Pedidos com pagamento **em conta** concluídos acumulam na conta do cliente (RN08).
2. O gestor abre **Fechamento de conta**, escolhe o período e vê todos os clientes com conta em aberto, ou busca um cliente.
3. Ao fechar, os pedidos passam para **faturado** numa única transação: se outro usuário mudou a conta no meio, nada é gravado e o sistema pede para buscar de novo.
4. O comprovante do fechamento sai pronto para imprimir.

### 3. Cadastro e acompanhamento do cliente

1. O cliente preenche o cadastro público. O sistema cria o cliente e a conta de acesso, que nasce inativa (RN14).
2. O gestor aprova o cadastro em **Contas de clientes** e a conta passa a entrar.
3. Outra opção: o gestor cria a conta em **Contas de clientes** e o sistema gera um link de convite, de uso único e com validade. O gestor manda o link pelo WhatsApp e o cliente cria a própria senha (RF35). O RFC previa o convite por e-mail. Mudou porque a cooperativa já conversa com os clientes pelo WhatsApp.
4. Já com acesso, o cliente vê os pedidos em andamento e o histórico, só os dele (RN10).

### 4. Retrabalho

1. Um pedido concluído ou já faturado volta com problema causado pela cooperativa.
2. O operador ou o gestor registra o retrabalho com motivo e custo (material e tinta perdidos). O pedido volta para a fila por prazo.
3. O cliente não paga de novo (RN06). Ao terminar, o pedido volta ao status anterior.
4. O custo aparece nos relatórios como gasto com retrabalho, com a lista dos retrabalhos do período.

### Fluxos alternativos

- **Máquina em manutenção:** não aparece como opção na aprovação.
- **Clique duplo ou duas pessoas na mesma ação da fila:** só a primeira vale; a segunda recebe erro e a tela atualiza.
- **Esqueci minha senha:** o sistema envia um link por e-mail, válido por tempo limitado e de uso único. A resposta é a mesma exista ou não o e-mail, para não revelar quem tem conta.
