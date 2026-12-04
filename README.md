# Chaveiros Mini CD NFC

Site estático para mostrar os produtos da loja. Funciona direto no GitHub Pages.

## Publicar
1. Crie um repositório no GitHub (ex.: `minha-loja`).
2. Envie o `index.html`, o `README.md` e a pasta `img/` (Add file > Upload files).
3. Vá em **Settings > Pages**, escolha **Deploy from a branch**, branch `main`, pasta `/ (root)`, e salve.
4. Em alguns minutos o site fica em `https://SEU-USUARIO.github.io/minha-loja/`.

## Editar
Abra o `index.html` e procure o bloco `EDITE AQUI` no começo do `<script>`:
- `CONFIG`: nome da loja, WhatsApp (só números, com DDI e DDD), Instagram e endereço.
- `GENEROS`: um bloco por gênero. Mude título, texto, cor e a lista de `produtos`.

## Imagens dos CDs
Coloque os arquivos na pasta `img/` e use o caminho no campo `img` do produto:

    { nome: "Nome do álbum — Artista", preco: "29,90", img: "img/album.jpg", novo: true }

A imagem é recortada em formato de CD. Para mostrar a imagem inteira, use `formato: "capa"`.
