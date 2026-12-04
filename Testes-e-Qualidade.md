# Testes e qualidade

## Cobertura

Medida com Vitest e `@vitest/coverage-v8` (`npm run test:coverage`) em 04/12/2026, na versão da `main`:

| Parte | Testes | Linhas | Ramos | Funções | Meta do Playbook |
|---|---|---|---|---|---|
| Backend | 288 | 94,6% | 87,6% | 95,8% | 75% |
| Frontend | 68 | 48,1% | 46,8% | 37,2% | 25% |

O CI publica os relatórios como artefatos (`cobertura-backend` e `cobertura-frontend`) e o SonarCloud mostra a cobertura do código novo em cada pull request.

## Como os testes estão organizados

**Backend**
- **Services** (`*.service.test.ts`): regras de negócio com um cliente do banco falso. Exemplos: cálculo da metragem cobrada (RN16), ordem da fila por prazo, retrabalho, fechamento de conta, aprovação de cadastro.
- **HTTP** (`cadastros.http.test.ts`, `fluxos.http.test.ts`, `limites.http.test.ts`): sobem o app Express com `supertest` e conferem status, perfis (401 e 403) e o limite de tentativas no login.
- **lib**: e-mail, métricas, tempo real e os ajudantes da requisição.

**Frontend**
- Funções puras: formatos de moeda e área, RN16, leitura das medidas do arquivo, leitura do nome do arquivo e filtros da lista de pedidos.
- Telas com Testing Library: Novo pedido (cálculo enquanto digita) e Relatórios.

## TDD

As regras de cálculo e da fila foram escritas a partir dos testes: primeiro o caso (ex.: "peça de 0,5 m² é cobrada como 1 m²"), depois o código para passar. Bugs encontrados no uso viraram teste antes da correção, como o pedido refeito que sumia da conta do cliente e o clique duplo na fila.

## Análise estática

- **SonarCloud:** roda em todo pull request e na `main`, com Quality Gate (bugs, vulnerabilidades, pontos de atenção de segurança, duplicação e cobertura do código novo). Os PRs de deploy e de segurança só foram integrados com o Gate aprovado.
- **Biome** no backend e **ESLint** no frontend, com falha no CI se houver erro.
- **TypeScript estrito** nos dois lados; o build falha com erro de tipo.

## Acessibilidade (WCAG 2.1)

A WCAG 2.1 é norma Core do Playbook. As 13 telas principais (login, pedidos, novo pedido, validação, fila, fechamento, relatórios e cadastros) foram verificadas com o **axe-core**, nas regras WCAG 2.1 A e AA, em 22/11/2026:

- **Primeira verificação:** só um tipo de problema, o contraste de cor. O texto cinza de apoio, os botões "Remover" e as etiquetas de status ficavam abaixo de 4,5:1.
- **Correção (issue #18, PR #19):** o tema escurece as cores de etiquetas e botões coloridos e usa um cinza mais escuro no texto de apoio. Resultado: **nenhuma violação** nas 13 telas.

O que já vinha dos componentes e do código:
- todo campo de formulário tem rótulo ligado ao campo;
- os botões só com ícone têm `aria-label` (ex.: "Abrir o menu", "Remover serviço");
- a página declara o idioma (`lang="pt-BR"`);
- a navegação funciona pelo teclado, com foco visível;
- os erros aparecem em texto, não só pela cor.

## Revisão por pares

Todo código entra por pull request, com o modelo `.github/PULL_REQUEST_TEMPLATE.md`. Os PRs das primeiras entregas receberam code review de colegas da disciplina, e os ajustes pedidos viraram commits no próprio PR. Exemplo: a chave estrangeira composta por organização (ADR-003) veio de um review no PR #1.

## Issues

Bugs e melhorias são registrados como issues e fechados pelo pull request que os resolve (`Closes #n`), inclusive os pedidos da Coopersign depois dos testes de uso.
