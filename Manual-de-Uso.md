# Manual de uso

Endereço: https://coopersign.chilecentral.cloudapp.azure.com. Funciona no computador e no celular; no celular, o menu abre pelo botão ☰ no canto de cima.

## Primeiro acesso

- **Equipe:** o gestor cria o usuário em **Usuários**, escolhe o perfil e define uma senha inicial. Se a pessoa esquecer, o gestor gera um "Link de nova senha" (vale 24 horas).
- **Cliente:** pode se cadastrar em "Sou cliente e quero criar uma conta", na tela de login; o gestor aprova em **Contas de clientes**. O gestor também pode criar a conta: o sistema gera um link de convite e o gestor manda pelo WhatsApp.
- **Esqueceu a senha:** "Esqueci minha senha" na tela de login. O link chega por e-mail e vale uma vez.

## Gestor

1. **Cadastros:** antes do primeiro pedido, cadastre clientes, materiais (com preço por m²), serviços adicionais e máquinas.
2. **Novo pedido:** escolha o cliente e o material, informe medidas em centímetros, quantidade, prazo e forma de pagamento. O valor aparece enquanto você digita, já com a cobrança mínima de 1 m² por peça.
   - **Ler dados do arquivo:** escolha o arquivo de arte. O sistema lê as medidas do PDF ou da imagem e, pelo nome do arquivo, preenche cliente, material e quantidade. O arquivo não sai do computador.
   - Instruções de produção (centralizar, unidirecional, perfil de cor) vão no campo **Acabamento**.
3. **Pedidos:** lista com filtros por status, cliente e data. No detalhe, dá para ajustar o valor (com justificativa), mudar a forma de pagamento e imprimir o comprovante.
4. **Fila de produção:** escolha a máquina. Para mudar a ordem, digite a nova posição do pedido no campo de posição da fila.
5. **Fechamento de conta:** escolha o período, clique em "Buscar contas em aberto" e feche a conta do cliente. O comprovante sai pronto para imprimir.
6. **Relatórios:** receita, pedidos por máquina e material, retrabalho, tempo médio de produção e o resumo mês a mês.

## Operador / finalizador

1. **Validação técnica:** confira o arquivo, anote observações e aprove escolhendo a máquina, ou rejeite explicando o motivo.
2. **Fila de produção:** escolha a sua máquina, clique em "Iniciar" e depois em "Concluir". Se iniciou por engano, use "Voltar para a fila".
3. **Retrabalho:** em um pedido concluído que voltou com problema, clique em "Retrabalho" e informe o motivo e o custo do material perdido. O cliente não paga de novo.

A fila atualiza sozinha em todas as telas abertas.

## Cliente

Em **Meus pedidos** aparecem os pedidos em andamento e o histórico, com o status de cada um.

## Padrão de nome dos arquivos de arte

Com o nome no padrão abaixo, o "Ler dados do arquivo" preenche tudo sozinho:

```
Cliente NOME_MATERIAL_Medida LARGURA x ALTURAcm_Quantidade N.pdf
```

Exemplo: `Cliente Savio_Adesivo fosco 127_Medida 120 x 78cm_Quantidade 1.pdf`

| Parte | Regra |
|---|---|
| Separador | `_` (underline) entre as partes |
| Cliente | `Cliente` seguido do nome igual ao cadastro |
| Material | Igual ao cadastro, com a largura do rolo sem "cm": `Adesivo fosco 127`, `Lona Fosca 140`. Maiúsculas não importam |
| Medida | `Medida` + largura `x` altura em cm. Aceita vírgula: `Medida 119,7 x 35,6cm` |
| Quantidade | `Quantidade` + número: `Quantidade 3` (não `3x`) |

- Data e nome da cooperativa não precisam ir no nome; o sistema registra a data do pedido.
- Texto a mais no fim do nome (ex.: `_centralizar_UNIDIRECIONAL`) é ignorado.
- Se o material do nome servir para dois cadastros (ex.: só "Adesivo brilho", sem a largura), o sistema não escolhe e deixa o campo para você preencher.
- Confira sempre os campos antes de salvar.
