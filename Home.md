# Portal Coopersign

Sistema web de gestão e orquestração da produção da **Coopersign**, cooperativa de comunicação visual (impressão digital de grandes formatos e recorte eletrônico) de Santa Catarina.

O sistema substitui as planilhas e os controles em papel no caminho de um pedido: entrada, validação técnica do arquivo, fila de produção por máquina, conclusão, fechamento de conta do cliente e relatórios.

- **Aplicação em produção:** https://coopersign.chilecentral.cloudapp.azure.com
- **Código:** https://github.com/sidneyoliveiraj/Portal-Coopersign
- **Autor:** Sidney Cardoso de Oliveira Junior. Trabalho de Portfólio / PAC, Engenharia de Software, Católica SC (2026)

## Páginas

- [[Visão do produto|Visao-do-Produto]]: problema, origem da demanda, benchmark, público-alvo, objetivos e KPIs (do RFC)
- [[Requisitos]]: requisitos funcionais e não funcionais, regras de negócio e o que ficou fora do escopo
- [[Casos de uso e fluxos|Casos-de-Uso-e-Fluxos]]: perfis de usuário, casos de uso e os fluxos de negócio completos
- [[Arquitetura]]: diagramas C4 (contexto, containers, componentes e implantação), camadas do backend, modelo de dados e atributos de qualidade
- [[Decisões técnicas|Decisoes-Tecnicas]]: registro das decisões (ADRs) sobre stack, banco, multi-tenant, mudanças de requisito, deploy
- [[Deploy e operação|Deploy-e-Operacao]]: pipeline CI/CD, como publicar, como voltar uma versão, monitoramento
- [[Execução local|Execucao-Local]]: como rodar o projeto na sua máquina e rodar os testes
- [[Segurança e LGPD|Seguranca-e-LGPD]]: autenticação, isolamento entre organizações, proteções da API e tratamento de dados pessoais
- [[Testes e qualidade|Testes-e-Qualidade]]: TDD, cobertura, linters, SonarCloud e revisão por pares
- [[Manual de uso|Manual-de-Uso]]: como usar o sistema no dia a dia e o padrão de nome dos arquivos de arte

## Resumo técnico

- **Frontend:** React + TypeScript (Vite) com Mantine; tempo real com Socket.io.
- **Backend:** Node.js + TypeScript + Express 5, em camadas (routes → controllers → services → repositories), Prisma 7.
- **Banco:** PostgreSQL 16, multi-tenant por `organizacao_id`.
- **Infra:** Docker, GitHub Actions (CI e deploy), máquina virtual no Azure com Caddy (HTTPS), Prometheus e Grafana.
- **Qualidade:** Vitest (backend com mais de 94% de cobertura de linhas, frontend acima de 45%), Biome e ESLint, SonarCloud com Quality Gate no PR.
