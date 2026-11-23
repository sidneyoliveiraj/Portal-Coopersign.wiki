# Segurança e LGPD

## Autenticação e acesso

- **Senhas:** guardadas só como hash bcrypt. Nem o administrador consegue ver uma senha.
- **Login:** gera um token JWT assinado com o segredo do ambiente, com o usuário, a organização e o perfil, válido por 8 horas.
- **Perfis:** cada rota da API declara quais perfis podem usá-la (`autorizar.middleware.ts`). Esconder um botão na tela não basta: a API recusa com 403.
- **Cliente:** as rotas do portal só devolvem pedidos ligados ao cliente do usuário logado (RN10).
- **Convite e nova senha:** links de uso único e com validade. No banco fica só o hash do token. "Esqueci minha senha" responde igual exista ou não o e-mail, para não revelar quem tem conta.
- **Cadastro público:** a conta do cliente nasce inativa e só entra depois da aprovação do gestor (RN14).

## XSS e CSRF

- **XSS:** o React escapa todo texto exibido e o código não usa `dangerouslySetInnerHTML`, então um nome de cliente com `<script>` aparece como texto.
- **CSRF:** o token vai no cabeçalho `Authorization` de cada chamada, não em cookie. Um site de fora não consegue fazer o navegador enviar o token sozinho, e o CORS só aceita o domínio do sistema.
- **Contrapartida:** o token fica no `localStorage` do navegador. Isso dispensa a proteção contra CSRF, mas exige o cuidado contra XSS acima; o token também expira em 8 horas.

## Isolamento entre organizações

Cada registro pertence a uma organização (RN15). Três camadas garantem o isolamento:

1. a organização vem do token, nunca de um campo que o usuário possa mandar;
2. a extensão do Prisma (`lib/prisma-tenant.ts`) acrescenta o filtro em toda consulta;
3. as chaves estrangeiras compostas fazem o banco recusar ligações entre organizações.

O tempo real segue a mesma regra: cada conexão do Socket.io entra só na sala da própria organização.

## Proteções da API e do servidor

| Proteção | Onde |
|---|---|
| HTTPS com certificado Let's Encrypt renovado sozinho, HSTS | Caddy |
| `X-Content-Type-Options`, `Referrer-Policy`, `X-Frame-Options`, sem cabeçalho `Server` | Caddy |
| `helmet`, sem `X-Powered-By`, corpo JSON de até 100 kb | API |
| Limite de 10 erros de login a cada 15 min por IP e de 20 pedidos a cada 15 min nas rotas de conta | API (`lib/limites.ts`) |
| CORS liberado só para o domínio do sistema | API |
| Validação de todos os dados de entrada nos services, com mensagens de erro claras | API |
| Containers sem root (API com o usuário `node`, nginx `unprivileged`) | Dockerfiles |
| Só as portas 80 e 443 abertas para o público; SSH só com chave | VM e Azure |
| `/metrics` acessível só pela rede interna do Docker | nginx e Compose |
| Segredos só no environment `producao` do GitHub, nunca no repositório | GitHub |
| Actions de terceiros fixadas por hash de commit e `npm ci --ignore-scripts` no CI e nas imagens | Workflows e Dockerfiles |
| Análise de segurança do SonarCloud em todo pull request | CI |

## LGPD (Lei 13.709/2018)

### Dados pessoais tratados

| Quem | Dados | Obrigatório |
|---|---|---|
| Cliente | Nome | Sim |
| Cliente | CPF/CNPJ, contato, endereço | Não |
| Usuário do sistema | Nome, e-mail, perfil e hash da senha | Sim |

O sistema pede o mínimo: para lançar pedidos, basta o nome do cliente (princípio da necessidade). Os arquivos de arte, que podem ter dados de terceiros, não são enviados ao sistema.

### Finalidade e base legal

Os dados servem para registrar, produzir, entregar e cobrar os serviços contratados, e para o cliente acompanhar os próprios pedidos. A base legal é a execução de contrato (art. 7º, V). O sistema não usa os dados para marketing nem os compartilha com terceiros.

### Quem acessa

Só usuários da própria organização, conforme o perfil. O cliente vê apenas os próprios dados.

### Direitos do titular

- **Acesso:** o cliente vê os pedidos e o histórico no portal; outros dados são fornecidos pela cooperativa a pedido.
- **Correção:** o gestor edita o cadastro.
- **Eliminação:** um cliente sem pedidos pode ser removido. Se houver pedidos, o sistema bloqueia a remoção (erro 409) para não apagar o histórico de produção e de cobrança. Nesse caso, o gestor apaga os dados opcionais (CPF/CNPJ, contato, endereço) editando o cadastro, e a conta de acesso pode ser desativada.

### Onde os dados ficam

Num servidor da Microsoft Azure na região Chile Central (ver ADR-009 em [[Decisões técnicas|Decisoes-Tecnicas]]). A transferência internacional é permitida pelo art. 33 da LGPD quando o operador oferece garantias de proteção. A Microsoft publica cláusulas contratuais de proteção de dados para os serviços Azure. O acesso é sempre por HTTPS e o banco não fica exposto na internet.
