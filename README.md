# Midiacode Skills

Habilidades (skills) que ensinam seu agente de código (Claude Code, Cursor, Codex etc.) a criar um **mini-app** integrado ao usuário logado na Midiacode. Você não precisa saber programar: basta descrever o que quer.

> Versão atual: **contrato v1**. O contrato pode mudar; a Midiacode avisará sobre mudanças.

## O que é um mini-app Midiacode

Uma página web (https) que abre dentro do Midiacode Lite ou do app Midiacode e sabe quem é o usuário logado. A Midiacode só repassa a identidade para domínios aprovados. "Domínio" = o endereço do seu site, ex.: meuapp.com.

## Instalar

No terminal, na pasta do seu projeto (precisa do Node.js instalado):

```bash
npx skills add midiacode-labs/midiacode-skills
```

Depois, reinicie o agente.

## Como usar

Peça ao seu agente, por exemplo:

> Crie um mini-app Midiacode que mostre uma mensagem de boas-vindas com o nome do usuário e um botão para ...

O agente pergunta em qual app/cliente Midiacode o mini-app vai abrir, segue a skill `midiacode-mini-app`, cria o app, valida o usuário do jeito certo, ajuda a publicar e gera um e-mail pronto para pedir a liberação do domínio.

## Liberar o domínio

Domínios novos precisam ser aprovados pela Midiacode. Envie o e-mail gerado pelo agente para **suporte@midiacode.com** com: domínio, app/cliente Midiacode (applabel), descrição curta e a confirmação de que o app valida o usuário e não registra o token.

A validação real só funciona dentro do app Midiacode, depois da aprovação. Antes disso, teste só no seu computador: `python3 -m http.server 8000` e abra `http://localhost:8000/?mc_test=1` (usuário falso, só em localhost).

## Conteúdo

- `skills/midiacode-mini-app/SKILL.md`: instruções para o agente.
- `skills/midiacode-mini-app/reference/contract-v1.md`: o contrato em detalhe.
- `skills/midiacode-mini-app/examples/vanilla/index.html`: exemplo completo em um único arquivo.

Licença: MIT.
