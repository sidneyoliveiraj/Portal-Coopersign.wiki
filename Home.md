# Portal Coopersign — Sistema de Orquestração de Produção

**Sistema web para gestão e orquestração da fila de produção da Coopersign, cooperativa de comunicação visual.**

---

## Identificação

| Campo | Descrição |
|-------|-----------|
| **Título do Projeto** | Sistema de Gestão e Orquestração de Produção para Comunicação Visual |
| **Linha de Projeto** | Web App |
| **Autor** | Sidney Cardoso de Oliveira Junior |
| **Parceiro Externo** | Coopersign — Cooperativa de Comunicação Visual, Impressão Digital e Recorte Eletrônico |
| **Data da Proposta** | 19/03/2026 |
| **Versão** | 1.0 |
| **Disciplina** | PAC Extensionista VII — Engenharia de Software — Católica SC |

---

## 1. Visão do Produto e Impacto

O projeto proposto resolve um problema real identificado em uma cooperativa de comunicação visual, não sendo apenas um exercício técnico. A necessidade surgiu a partir de dificuldades operacionais existentes no fluxo produtivo da organização.

### 1.1 Contexto e Problema

A Coopersign é uma cooperativa que atua com impressão digital de grandes formatos, recorte eletrônico e acabamentos gráficos. Sua operação envolve múltiplas máquinas (plotters, impressoras de grande formato, máquinas de recorte), diversos tipos de materiais (vinil, lona, adesivo, ACM) e um fluxo constante de pedidos de clientes recorrentes e pontuais.

**Quem sofre com o problema:** Os operadores de produção, o finalizador (responsável pela validação técnica dos arquivos), a gestão administrativa/financeira da cooperativa e, indiretamente, os clientes que dependem de prazos.

**Em que contexto ocorre:** No dia a dia operacional da cooperativa, desde a entrada de um novo pedido até a entrega final e o fechamento financeiro mensal com cada cliente.

**Como é resolvido atualmente:** Todo o controle de pedidos, a organização da fila de produção e o cálculo de faturamento são feitos de forma manual, por meio de planilhas eletrônicas e anotações informais. A fila de cada máquina é organizada verbalmente ou em anotações de papel. O cálculo de metragem (m²) consumida e o valor de cada serviço são feitos manualmente.

**Limitações da solução atual:**

- **Erros de cálculo:** O cálculo manual de metragem e valores está sujeito a falhas humanas, gerando cobranças incorretas e perda de receita.
- **Falta de visibilidade:** Não existe um painel que mostre o status de cada pedido em tempo real, dificultando a priorização e o cumprimento de prazos.
- **Retrabalho invisível:** Quando um trabalho precisa ser refeito (erro de arquivo, problema de impressão), não há registro formal, impossibilitando a análise de causas e custos do retrabalho.
- **Fechamento financeiro lento:** Ao final do mês, a consolidação do faturamento de cada cliente exige horas de trabalho cruzando planilhas manualmente.
- **Sem rastreabilidade:** O cliente não tem como acompanhar o andamento do seu pedido, gerando ligações e mensagens constantes para a cooperativa.
- **Gargalos não identificados:** Sem dados estruturados, a gestão não consegue identificar quais máquinas estão sobrecarregadas, quais materiais geram mais retrabalho ou quais períodos têm maior demanda.

### 1.2 Origem da Demanda e Evidências

**Demanda Externa — Projeto com Parceiro Externo**

O projeto foi solicitado diretamente pela **Coopersign — Cooperativa de Comunicação Visual, Impressão Digital e Recorte Eletrônico**, que atua como parceira externa formal do projeto.

- **Contexto da demanda:** A cooperativa busca digitalizar e automatizar seu fluxo de produção, eliminando a dependência de planilhas e controles manuais que geram erros, atrasos e perda de receita.
- **Descrição do problema relatado:** A gestão relatou dificuldades em organizar a fila de produção por máquina, calcular corretamente a metragem e os valores dos serviços, e consolidar o faturamento mensal dos clientes de forma confiável.

> O tema e a demanda foram validados em conversa com o professor orientador em 19/03/2026, conforme registro por e-mail.

### 1.3 Análise de Soluções Existentes (Benchmark)

Foram investigadas 5 soluções existentes no mercado de gestão para comunicação visual e gráficas:

#### 1. Mubisys — [mubisys.com](https://mubisys.com)

- **Público-alvo:** Empresas de comunicação visual e gráficas.
- **Funcionalidades principais:** Gestão completa do primeiro contato à entrega final, aplicativo mobile, controle financeiro e operacional.
- **Limitações:** Solução proprietária com custo mensal elevado; voltada para empresas de médio/grande porte; não oferece foco específico na orquestração da fila de produção por máquina; não é adequada ao modelo cooperativo.

#### 2. ClearView — [clearview.com.br](https://www.clearview.com.br)

- **Público-alvo:** Empresas de comunicação visual.
- **Funcionalidades principais:** Ordem de serviço inteligente, cálculo por m², acompanhamento de fases de produção, notificação automática ao cliente.
- **Limitações:** Sistema genérico que não permite personalização do fluxo de produção; não oferece separação de fila por máquina específica; foco maior em orçamentação do que em orquestração de produção.

#### 3. Calcme — [calcme.com.br](https://www.calcme.com.br)

- **Público-alvo:** Gráficas e empresas de comunicação visual.
- **Funcionalidades principais:** Cadastro de máquinas, automação de orçamentos, gestão de produção por Kanban, controle de compras e estoque, ordens de produção.
- **Limitações:** Sistema abrangente demais (ERP completo) para a necessidade da cooperativa; curva de aprendizado alta; custo mensal elevado; foco em orçamento e não na fila de produção em tempo real.

#### 4. Alfa Networks ERP — [alfanetworks.com.br](https://www.alfanetworks.com.br)

- **Público-alvo:** Gráficas e comunicação visual.
- **Funcionalidades principais:** Controle de produção por m², rastreabilidade de pedidos, centralização de arquivos, cálculos automáticos de orçamento, funil de vendas.
- **Limitações:** ERP completo com funcionalidades excessivas para uma cooperativa pequena; centraliza arquivos no sistema (problema para artes pesadas); alto custo de implantação.

#### 5. ClickManager — [clickmanager.com.br](https://clickmanager.com.br)

- **Público-alvo:** Gráficas rápidas e comunicação visual.
- **Funcionalidades principais:** Orçamento técnico automatizado (SmartCalc), gestão de pedidos, painel de acompanhamento, controle por função (comercial, produção, gestão).
- **Limitações:** Foco principal em orçamento, não em orquestração de produção; não oferece fila de produção separada por máquina; sistema fechado sem possibilidade de customização.

#### Comparação

| Solução | Fila por Máquina | Cálculo Automático m² | Acompanhamento Cliente | Registro de Retrabalho | Custo Adequado |
|---------|:---:|:---:|:---:|:---:|:---:|
| Mubisys | ❌ | ✅ | ✅ | ❌ | ❌ |
| ClearView | ❌ | ✅ | ✅ | ❌ | ⚠️ |
| Calcme | ⚠️ | ✅ | ❌ | ❌ | ❌ |
| Alfa Networks | ❌ | ✅ | ❌ | ❌ | ❌ |
| ClickManager | ❌ | ✅ | ❌ | ❌ | ⚠️ |

#### Diferencial do Projeto

As soluções existentes no mercado são ERPs genéricos para gráficas que focam em orçamentação e controle financeiro, mas **nenhuma oferece uma orquestração real da fila de produção separada por máquina, com status em tempo real e registro de retrabalho**. Além disso, todas possuem custo elevado e funcionalidades excessivas para o porte de uma cooperativa.

O projeto proposto preenche essa lacuna ao oferecer:

- **Fila de produção digital separada por máquina**, com priorização automática por prazo e tipo de serviço.
- **Cálculo automático de metragem e valor**, eliminando erros manuais.
- **Portal de acompanhamento para o cliente**, reduzindo a comunicação operacional.
- **Registro formal de retrabalho**, permitindo análise de causas e custos.
- **Consolidação automática de faturamento mensal**, eliminando horas de trabalho manual.
- **Gestão leve dos metadados dos arquivos** (sem armazenar as artes pesadas), respeitando a infraestrutura de rede da cooperativa.

### 1.4 Público-Alvo

O sistema atenderá três perfis principais de usuário:

**1. Operador de Produção / Finalizador**
- Profissional responsável pela validação técnica dos arquivos e pela operação das máquinas.
- Contexto de uso: consulta a fila de produção da sua máquina, atualiza o status dos trabalhos, registra retrabalhos.
- Nível técnico: básico (familiaridade com computador e navegador web).

**2. Gestor Administrativo / Financeiro**
- Responsável pela administração da cooperativa, precificação, faturamento e tomada de decisão.
- Contexto de uso: consulta painéis de indicadores, gera relatórios de faturamento, analisa gargalos e produtividade.
- Nível técnico: intermediário.

**3. Cliente da Cooperativa**
- Empresas ou pessoas que contratam serviços de comunicação visual.
- Contexto de uso: acompanha o status dos seus pedidos, consulta histórico de serviços.
- Nível técnico: básico.

### 1.5 Objetivos do Projeto

**Objetivo Geral**

Desenvolver uma plataforma web que digitalize e automatize o fluxo de produção da Coopersign, eliminando o controle manual por planilhas e oferecendo visibilidade em tempo real sobre pedidos, fila de produção e faturamento.

**Objetivos Específicos**

1. Automatizar o cálculo de metragem (m²) e valor dos serviços com base no tipo de material, máquina e dimensões informadas.
2. Implementar uma fila de produção digital organizada por máquina, com priorização por prazo e tipo de serviço.
3. Permitir o acompanhamento do status dos pedidos em tempo real, tanto para a equipe interna quanto para os clientes.
4. Consolidar automaticamente o faturamento mensal por cliente, gerando relatórios prontos para cobrança.
5. Registrar e analisar ocorrências de retrabalho, permitindo a identificação de causas recorrentes.

### 1.6 Métricas de Sucesso (KPIs)

| KPI | Meta |
|-----|------|
| Tempo de fechamento financeiro mensal | Redução de pelo menos 50% em relação ao processo manual |
| Erros de cálculo de metragem/valor | Zero erros após automação do cálculo |
| Tempo de resposta da aplicação | Latência inferior a 300ms nas operações principais |
| Disponibilidade do sistema | Uptime de 99% em ambiente de produção |
| Adoção pelos operadores | 100% dos operadores utilizando o sistema em até 30 dias após implantação |
| Redução de ligações do cliente sobre status | Redução de pelo menos 40% com o portal de acompanhamento |

---

## 5 Fluxos de Negócio do Sistema

O sistema contempla cinco fluxos de negócio completos:

1. **Cadastro e Entrada de Pedidos** — Registro do pedido com dados do cliente, especificações técnicas (material, dimensões, acabamento), prazo e referência ao arquivo de arte.
2. **Validação Técnica (Finalizador)** — O finalizador revisa as especificações, valida a viabilidade técnica e aprova ou solicita correções antes de enviar o pedido à fila de produção.
3. **Fila de Produção e Orquestração** — Os pedidos aprovados são distribuídos automaticamente na fila da máquina correspondente, priorizados por prazo e tipo de serviço. O operador atualiza o status (em produção, concluído, retrabalho).
4. **Cálculo Automático e Faturamento** — O sistema calcula automaticamente a metragem consumida e o valor do serviço. Ao final do período, consolida o faturamento de cada cliente recorrente.
5. **Acompanhamento e Histórico (Cliente)** — O cliente acessa um portal para visualizar o status dos seus pedidos em andamento e consultar o histórico completo de serviços realizados.

---

