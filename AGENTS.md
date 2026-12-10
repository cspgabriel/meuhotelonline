# AGENTS.md — Meu Hotel Online

Instruções para agentes de IA que operam este repositório.

## Publicar o site (Cloudflare Pages)

| Item | Valor |
|---|---|
| Projeto Pages | `meuhotelonline` |
| Conta Cloudflare (comercial) | `8c4f3b0ccc2ee9001b6dd8322b8b6ca9` |
| Domínios | meuhotelonline.com.br · meuhotelonline.pages.dev · hoteis.criacaodesitesbr.com |
| Pasta publicada | `dist/` (gerada pelo build; não versionada) |
| Integração Git no Cloudflare | **não existe** — deploy é manual via wrangler |

### Passo a passo

```bash
# 1. Partir do GitHub, árvore limpa
git checkout main && git pull
git status            # deve estar limpo
git rev-list --left-right --count main...origin/main   # deve dar "0 0"

# 2. Conferir acesso à conta comercial (precisa listar a conta 8c4f3b0...)
npx wrangler whoami

# 3. Build limpo (o script não apaga arquivos antigos de dist/)
node -e "require('fs').rmSync('dist',{recursive:true,force:true})"
node scripts/build-demo.cjs

# 4. Publicar SÓ a pasta dist
CLOUDFLARE_ACCOUNT_ID=8c4f3b0ccc2ee9001b6dd8322b8b6ca9 \
  npx wrangler pages deploy dist --project-name=meuhotelonline --branch=main
```

PowerShell: troque o passo 4 por
`$env:CLOUDFLARE_ACCOUNT_ID='8c4f3b0ccc2ee9001b6dd8322b8b6ca9'; npx wrangler pages deploy dist --project-name=meuhotelonline --branch=main`.

### Conferir depois do deploy

1. `https://meuhotelonline.com.br/diagnostico-ia/` → `<title>` deve ser
   `Diagnóstico de IA para Hotéis e Pousadas | Meu Hotel Online` (antes do deploy essa URL devolve a home).
2. `https://meuhotelonline.com.br/demo/release.json` → `sha` igual ao `git rev-parse HEAD`.
3. Home carrega com a faixa "Onde a IA economiza tempo no seu hotel?" antes do FAQ.

### Proibido

- **Nunca** `wrangler pages deploy .` — publicaria `docs/` (documentação operacional, preços, estratégia).
- Nunca publicar com mudanças não commitadas/pushadas: produção não pode ficar à frente do GitHub.
- Nunca imprimir token/chave em log, commit ou resposta.

### Erros conhecidos

- `403 Authentication error [code 10000]` ou `Failed to automatically retrieve account IDs`:
  o token/login usado não tem acesso à conta comercial. O `CLOUDFLARE_API_TOKEN` do
  `hermes-agente-gabriel/hermes/credenciais/hermes.env` **não** serve para esta conta (testado em 2026-12-10).
  Correção: `npx wrangler login` com o usuário da conta comercial, ou um API token com
  permissão *Cloudflare Pages: Edit* na conta `8c4f3b0...`.

## Estrutura que entra no build

`index.html`, `assets/`, `mkt/`, `demo/`, `orcamento/`, `diagnostico-ia/` (lista em `scripts/build-demo.cjs`).
Página nova pública = criar a pasta e adicioná-la nessa lista.

## Diagnóstico de IA (`/diagnostico-ia/`)

- Quiz de 10 perguntas, 100% no navegador (estado em `localStorage`, chave `mho-diag-ia-v1`). Nada é enviado a servidor.
- CTA abre WhatsApp comercial `5521997316583` com o resumo do diagnóstico (`CONFIG.whatsapp` no fim do arquivo).
- Marca: Meu Hotel Online. Não citar ABIH-RJ/HotéisRIO sem autorização expressa do Gabriel.
