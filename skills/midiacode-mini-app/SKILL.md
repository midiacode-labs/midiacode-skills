---
name: midiacode-mini-app
description: Cria e publica um mini-app/webapp (site, página, ferramenta) que abre dentro do Midiacode Lite (iframe) ou do app Midiacode (webview) e identifica o usuário logado via fbtoken. Use ao pedir app, site, página ou integração com login/usuário Midiacode.
---

# Mini-app Midiacode (contrato v1)

Público: pessoa que NÃO programa. Converse em pt-BR, simples, sem jargão. O contrato pode mudar; a Midiacode avisará. Detalhes: `reference/contract-v1.md`. Exemplo pronto: `examples/vanilla/index.html` (copie a lógica).

## Antes de começar
Pergunte: "Em qual app/cliente Midiacode este mini-app vai abrir?" Guarde a resposta na constante `EXPECTED_APPLABEL` (`'midiacode'` só para testes). A validação real só funciona dentro do app Midiacode, com o domínio aprovado para o app/cliente em que ele vai abrir. Para testes, use o app `midiacode`.

## Regras obrigatórias
1. O host só envia parâmetros a domínios aprovados. Leia só `fbtoken` e `applabel`.
2. `<meta name="referrer" content="no-referrer">` deve ser o PRIMEIRO elemento do `<head>`. Logo depois, um script inline (antes de qualquer outro script/bundle e antes de o roteador ler a URL; em React/Vite/Next, coloque-o inline no `index.html`/layout raiz) lê `fbtoken`/`applabel` e remove TODOS os parâmetros (`fbtoken`, `applabel`, `email`, `midiacode_account_id`, `language`, `deviceid`, `shortcode`) com `history.replaceState`.
3. Token só em memória: nada de localStorage, cookies, logs, analytics, relatórios de erro ou terceiros. Sem scripts de terceiros (CDNs, analytics, widgets, chat, fontes com JS); sugira CSP `script-src 'self'`. Avise: os logs de acesso da hospedagem (Vercel, Netlify etc.) podem registrar a primeira URL com o token; não compartilhe esses logs.
4. Valide com `GET https://account.midiacode.pt/midiacodeuser/me/`, headers `Authorization: <fbtoken>` (sem "Bearer") e `Midiacode-Applabel: <EXPECTED_APPLABEL>`; sem `?applabel=` na query. Antes, compare o `applabel` da URL com `EXPECTED_APPLABEL`. Aceite só se `resp.applabel === EXPECTED_APPLABEL` e `resp.is_active === true`. Identidade = `id` da resposta (não o e-mail); nunca confie em dados da URL.
5. Só frontend é permitido APENAS para exibir algo. Se o app salva dados por usuário, libera acesso ou guarda algo por usuário, backend é obrigatório e só vale o `me/` do backend: `EXPECTED_APPLABEL` fixo no servidor (nunca o applabel vindo do navegador); o navegador envia o token em header ou corpo POST, nunca na URL; o backend usa o token SÓ para o `me/` (não guarda, não registra, não repassa) e emite sessão curta própria ligada ao `id`. O token vale ~1h. Cookies de terceiros podem ser bloqueados em iframe: mantenha a sessão em memória e envie em header.
6. Erros: 401 -> "Sua sessão expirou, feche e abra o mini-app de novo." 404 -> "Você não tem conta neste app." Sem `fbtoken` -> "Abra pelo app Midiacode." Timeout -> "Não foi possível validar seu usuário. Tente de novo." `applabel` diferente -> "Este mini-app não está configurado para este app Midiacode."
7. Renderize só com `textContent` ou escape do framework; nunca `innerHTML`/`dangerouslySetInnerHTML` com dados da URL ou do `me/`.
8. Modo teste só se `location.hostname` for `localhost`/`127.0.0.1` E `?mc_test=1`, com usuário falso e aviso "MODO TESTE". O backend nunca aceita usuário de teste. Teste local: `python3 -m http.server 8000` e abra `http://localhost:8000/?mc_test=1`. Teste real só após a Midiacode aprovar o domínio.
9. Use https sempre.

## Publicar
Ofereça publicar em hospedagem estática gratuita com https (Netlify, Vercel, Cloudflare Pages, GitHub Pages) e faça isso junto com o usuário.

## Passo final (obrigatório)
1. Informe cada item como ok/pendente: params removidos da URL cedo; meta referrer; sem scripts de terceiros; token só em memória; validação via `me/`; identidade = `id` do `me/` com `applabel` fixo e `is_active`; backend se houver dado por usuário; erros 401/404/sem token/timeout tratados; modo teste só em localhost; https; só `textContent`.
2. Imprima um e-mail pronto para `suporte@midiacode.com`:

```
Assunto: Aprovação de domínio para mini-app Midiacode

Domínio (endereço do site): <preencher>
App/cliente Midiacode (applabel): <preencher; midiacode = só teste>
Descrição do mini-app: <1-2 frases>
Confirmo que o mini-app valida o usuário via me/ e não registra o token.
```
