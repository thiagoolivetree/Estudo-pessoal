# Estudo Pessoal

App de estudo pessoal para celular (PWA). Leitura da Bíblia no ritmo de cada pessoa, texto diário,
Vida e Ministério, A Sentinela e JW Broadcasting, com uma linha de progresso da semana.

- Os dados ficam só no aparelho (localStorage, chave `ep:v2`). Nada é enviado para servidor.
- No Android, os links da Bíblia, A Sentinela e Vida e Ministério abrem primeiro no JW Library; se o app não estiver instalado, abrem no site jw.org.
- Funciona sem internet depois da primeira abertura (os links precisam de internet).

## Publicar no GitHub Pages

1. Crie um repositório (ex.: `estudo-pessoal`) e envie todos os arquivos desta pasta, mantendo a pasta `icons/`.
2. No repositório: **Settings → Pages → Build and deployment**.
3. Em **Source** escolha **Deploy from a branch**, branch `main` e pasta `/ (root)`. Salve.
4. Em 1 a 2 minutos o site fica em `https://SEU-USUARIO.github.io/estudo-pessoal/`.

## Instalar no celular (Android)

Abra o link no Chrome, toque nos três pontinhos e escolha **Instalar app** (ou **Adicionar à tela inicial**).

## Atualizar

Troque os arquivos no repositório. Se mudar a lista de arquivos em `sw.js`, aumente o número em
`CACHE` (ex.: `estudo-pessoal-v2`) para o celular baixar a versão nova.

## Se não aparecer "Instalar app"

1. Abra o endereço no **Chrome** (não dentro do WhatsApp, Instagram etc.) e confira que começa com `https://` e termina com `.github.io/...`.
2. Teste estes endereços no navegador (troque pelo seu): `.../manifest.webmanifest`, `.../sw.js` e `.../icons/icon-512.png`. Se algum der "404", o arquivo ou a pasta `icons/` não foi enviado.
3. Espere 1 a 2 minutos depois de ativar o Pages, feche a aba e abra de novo.
4. No menu do Chrome, "Instalar app" é diferente de "Adicionar à tela inicial" (que só cria um atalho).
