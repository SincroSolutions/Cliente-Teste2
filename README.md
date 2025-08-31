# Sincro • Deep Link para Power Apps (GitHub Pages)

Este repositório publica uma página estática que abre aplicativos do **Power Apps Mobile** via `ms-apps://`.
Você pode usar **um HTML genérico** com parâmetro `?link=` ou **um HTML por cliente**.

## Como publicar no GitHub Pages
1. Crie um repositório público (ex.: `sincro-open-powerapps`).
2. Faça upload destes arquivos (`index.html`, `cliente-exemplo.html`).
3. No repositório → **Settings → Pages → Build and deployment → Source = Deploy from a branch**.
4. Branch: `main` (ou `master`), Folder: `/root`. Clique **Save**.
5. Seu site ficará em `https://<seu-usuario>.github.io/sincro-open-powerapps/`.

## Usar a página genérica (index.html)
Passe o link do Power Apps (ms-apps://...) **codificado** na URL:
```
https://<seu-usuario>.github.io/sincro-open-powerapps/?link=ms-apps%3A%2F%2Fapps.powerapps.com%2Fplay%2F...
```
- Para codificar, use `encodeURIComponent` ou qualquer encoder online.

## Criar uma página por cliente
- Duplique `cliente-exemplo.html` para `cliente-nome.html` e troque o `href="ms-apps://..."`
- Envie para o cliente o link direto, ex.:
```
https://<seu-usuario>.github.io/sincro-open-powerapps/cliente-nome.html
```

## Dicas
- Se o usuário abrir dentro do WhatsApp/Gmail, peça para **Abrir no navegador (Chrome/Safari)** antes de clicar.
- Se o app não estiver instalado, use o botão **Instalar Power Apps** da página ou as lojas oficiais.
