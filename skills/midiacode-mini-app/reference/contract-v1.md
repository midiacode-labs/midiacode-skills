# Contrato v1: mini-app Midiacode

Este contrato pode mudar. A Midiacode anunciará as mudanças.

## Abertura
O host (Midiacode Lite em iframe, ou app Midiacode em webview) abre a URL do mini-app e acrescenta query params somente se o domínio do mini-app estiver aprovado pela Midiacode.

| Parâmetro | Significado | Uso |
|---|---|---|
| `fbtoken` | Firebase ID token (~1h, não renovado com o app aberto) | Ler e validar |
| `applabel` | slug do app/cliente Midiacode onde o mini-app abre (ex.: `midiacode`, só para testes) | Comparar com `EXPECTED_APPLABEL` |
| `email`, `midiacode_account_id`, `language` | informativos | NÃO usar como identidade |
| `deviceid`, `shortcode` | só no app mobile, às vezes | Ignorar |

Remova todos eles da URL com `history.replaceState`, em script inline no topo do `<head>` (antes de qualquer outro script ou roteador), com `<meta name="referrer" content="no-referrer">` como primeiro elemento do `<head>`. Sem scripts de terceiros; sugestão de CSP: `script-src 'self'`. Os logs de acesso da hospedagem podem registrar a primeira URL com o token: não os compartilhe.

## Validação

```
GET https://account.midiacode.pt/midiacodeuser/me/
Authorization: <fbtoken>            (token puro, sem "Bearer")
Midiacode-Applabel: <EXPECTED_APPLABEL>
```

- CORS permite qualquer origem (chamada direta do navegador funciona).
- Não envie `?applabel=` na query: se divergir do header, a resposta é 400.

| Status | Significado | Mensagem ao usuário |
|---|---|---|
| 200 | válido. Corpo inclui `id`, `email`, `applabel`, `is_active` (outros campos: ignorar) | - |
| 401 | token inválido ou expirado | "Sua sessão expirou, feche e abra o mini-app de novo." |
| 404 | usuário sem conta ativa nesse app | "Você não tem conta neste app." |
| 400 | `applabel` da query difere do header | corrigir o código |

A identidade é somente o corpo do 200. Aceite só se `applabel === EXPECTED_APPLABEL` e `is_active === true`; identifique o usuário por `id` (não por e-mail).

## Arquiteturas
- Só frontend: permitido APENAS para exibir algo. O navegador compara o `applabel` da URL com `EXPECTED_APPLABEL`, chama `me/` e exige `is_active === true`.
- Backend obrigatório se o app salva dados por usuário, libera acesso ou guarda algo por usuário. Só vale o `me/` feito pelo backend:
  - `EXPECTED_APPLABEL` fixo no servidor (nunca o applabel enviado pelo navegador), enviado em `Midiacode-Applabel`.
  - O navegador envia o token em header ou corpo POST, nunca na URL.
  - O backend usa o token SÓ para o `me/`: não guarda, não registra, não repassa. Depois emite sessão curta própria, ligada ao `id`.
  - O token expira em ~1h. Cookies de terceiros podem ser bloqueados em iframe: mantenha a sessão em memória e envie em header.

## Segurança
Token só em memória; nunca em localStorage, cookies, logs, analytics, relatórios de erro ou terceiros. Somente https. Renderize só com `textContent` ou escape do framework; nunca `innerHTML`/`dangerouslySetInnerHTML` com dados da URL ou do `me/`.

## Modo teste
Só quando `location.hostname` for `localhost`/`127.0.0.1` E `?mc_test=1`, com usuário falso e rótulo "MODO TESTE". O backend nunca aceita usuário de teste. Local: `python3 -m http.server 8000` e `http://localhost:8000/?mc_test=1`. A validação real só funciona dentro do app Midiacode, com o domínio aprovado para o app/cliente em que ele vai abrir (para testes, use o app `midiacode`).

## Liberação de domínio
E-mail para suporte@midiacode.com com: domínio (endereço do site), app/cliente Midiacode (applabel), descrição curta, confirmação de que valida via `me/` e não registra o token.
