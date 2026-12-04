# Deploy e operação

## Ambientes

| Ambiente | Onde | Para quê |
|---|---|---|
| Desenvolvimento | Máquina do desenvolvedor, com PostgreSQL no Docker e dados do seed (ver [[Execução local|Execucao-Local]]) | Desenvolvimento e testes, isolados da produção |
| CI | GitHub Actions, a cada pull request e a cada push na `main` | Lint, build, testes com cobertura e SonarCloud |
| Produção | VM no Azure, https://coopersign.chilecentral.cloudapp.azure.com | Operação da Coopersign |

## Pipeline

```mermaid
flowchart LR
    pr[Pull request] --> ci[CI<br/>lint, build, testes,<br/>SonarCloud]
    ci --> rev[Revisão e merge<br/>na main]
    rev --> ci2[CI na main]
    ci2 -->|passou| img[Deploy: gera as imagens<br/>com a tag do commit<br/>e publica no GHCR]
    img --> pub[Deploy: atualiza a VM<br/>e confere /api/health]
```

### CI (`.github/workflows/ci.yml`)

Roda em todo pull request e em todo push na `main`:

- **backend:** `npm ci --ignore-scripts` → `prisma generate` → Biome → `tsc` → testes com cobertura;
- **frontend:** `npm ci --ignore-scripts` → ESLint → build → testes com cobertura;
- **sonarcloud:** análise estática com os relatórios de cobertura dos dois lados. O Quality Gate aparece no pull request.

### Deploy (`.github/workflows/deploy.yml`)

Inicia automaticamente quando o CI termina com sucesso num push na `main` deste repositório. Não roda para código vindo de fork.

1. **imagens:** gera as imagens `portal-coopersign-backend` e `portal-coopersign-frontend` com a tag do commit e publica no GitHub Container Registry. Se a imagem daquele commit já existe, não gera de novo.
2. **publicar** (environment `producao`):
   - monta o `.env` de produção a partir dos secrets, sem gravar nada no repositório;
   - copia para a VM o `docker-compose.yml`, o `Caddyfile`, a configuração do Prometheus e do Grafana e o `.env`;
   - na VM: `docker compose pull` e `docker compose up -d`, recarrega a configuração do Caddy e do Prometheus e apaga imagens velhas;
   - chama `https://<domínio>/api/health` por até 150 segundos. Se a API não responder, o workflow falha e aparece em vermelho.

Ao subir, o container da API aplica as migrations pendentes (`prisma migrate deploy`) e cria o primeiro administrador se ainda não existir nenhum (`prisma/producao-inicial.ts`). O `seed.ts` de desenvolvimento, com senhas de teste, nunca roda em produção.

### Voltar para uma versão anterior

1. No GitHub, abra **Actions → Deploy → Run workflow**.
2. Em "Commit a publicar", informe o hash do commit que estava bom.
3. Rode. As imagens daquele commit já estão no registro, então a troca leva cerca de um minuto.

Migrations não são desfeitas automaticamente. Antes de voltar uma versão que tenha mudado o banco, confira se a versão antiga funciona com o esquema novo.

## Configuração do environment `producao`

Os valores ficam só no GitHub (**Settings → Environments → producao**). O modelo está em `deploy/.env.example`.

| Tipo | Nome | Para quê |
|---|---|---|
| Secret | `POSTGRES_SENHA` | Senha do banco |
| Secret | `JWT_SECRET` | Assinatura dos tokens de login |
| Secret | `GRAFANA_SENHA` | Senha do usuário `admin` do Grafana |
| Secret | `ADMIN_EMAIL`, `ADMIN_SENHA` | Primeiro administrador (a senha precisa ter pelo menos 12 caracteres) |
| Secret | `SMTP_USUARIO`, `SMTP_SENHA` | Conta de e-mail que envia os links de nova senha |
| Secret | `VM_HOST`, `VM_USUARIO`, `VM_CHAVE_SSH` | Acesso do workflow à VM |
| Variable | `DOMINIO` | Endereço do site; o Caddy emite o certificado para ele |
| Variable | `ORGANIZACAO_CADASTRO_ID`, `ORGANIZACAO_NOME` | Organização que recebe os cadastros públicos |
| Variable | `SMTP_HOST`, `SMTP_PORT`, `SMTP_REMETENTE` | Servidor de e-mail |

## Preparar uma VM nova

Só é preciso numa instalação nova (outra cooperativa, outra nuvem ou recuperação de desastre).

1. Criar uma VM Ubuntu 24.04 com pelo menos 2 vCPU e 4 GB, liberando só as portas 22, 80 e 443, e login SSH somente por chave.
2. Instalar o Docker e o Compose plugin e colocar o usuário da VM no grupo `docker`.
3. Apontar o domínio (ou o rótulo DNS do IP público) para a VM.
4. Cadastrar os secrets e as variables acima no environment `producao`.
5. Rodar **Actions → Deploy → Run workflow** com o campo de commit vazio.

## Monitoramento

- **Grafana:** `https://<domínio>/grafana`, usuário `admin` e a senha do secret `GRAFANA_SENHA`. O painel **API Coopersign** já vem configurado: API no ar, tempo desde o último início, erros 5xx na última hora, memória, requisições por minuto por rota, tempo de resposta (p95), respostas por status e atraso do event loop.
- **Prometheus:** coleta `/metrics` da API a cada 15 segundos pela rede interna do Docker. O `/metrics` não é acessível pela internet.
- **Saúde:** `GET /api/health` responde `{"status":"OK"}` e é usado pelo deploy.

## Backup do banco

O serviço `backup` do compose de produção roda `pg_dump` ao subir e depois uma vez por dia. Os arquivos ficam em `~/coopersign/backups` na VM (`coopersign-AAAA-MM-DD.dump`, data em UTC) e os arquivos com mais de 14 dias são removidos automaticamente.

A cópia fica no disco da própria VM: ela protege contra exclusão por engano e banco corrompido, mas não contra a perda da VM. Por isso, o arquivo mais recente deve ser copiado periodicamente para fora da VM (com `scp`) e guardado em local seguro.

Para restaurar um arquivo (sobrescreve os dados atuais):

```bash
docker compose cp backups/coopersign-AAAA-MM-DD.dump postgres:/tmp/restaurar.dump
docker compose exec -T postgres pg_restore --clean --if-exists -U coopersign -d coopersign /tmp/restaurar.dump
```

## Rotina na VM

Comandos para diagnóstico, rodados na pasta `~/coopersign` da VM. Publicar versão nova é sempre pelo workflow.

```bash
docker compose ps                 # containers e situação
docker compose logs -f backend    # logs da API
ls -lh backups/                   # cópias do banco
```
