# Joias de Autor — Landing Page do Curso

Página de vendas do **Curso de Pintura em Metal e Resinagem para Bijuterias**, com Patrícia Araujo.

Toda a página está em um único arquivo: **`index.html`**. Não precisa instalar nada — basta abrir o arquivo no navegador para ver, ou hospedar em qualquer serviço (GitHub Pages, Netlify, Hostinger etc.).

## Como trocar as fotos reais

1. Crie uma pasta chamada `imagens/` ao lado do `index.html` e coloque suas fotos nela.
2. Abra o `index.html` e procure pelos comentários **`TROCAR FOTO`** (há 8 no total: retrato da Patrícia, antes e depois, bancada, peças prontas, pintando, resinando, feira e clientes).
3. Cada comentário já mostra o código pronto. Apague o bloco `<div class="foto-placeholder">...</div>` logo abaixo do comentário e cole no lugar, por exemplo:

```html
<img src="imagens/patricia-pintando.jpg" alt="Patrícia pintando uma peça de metal" class="foto-real">
```

## Como colocar o vídeo de vendas (VSL)

Procure pelo comentário **`TROCAR VIDEO`** no topo do arquivo e cole dentro da `<div class="vsl">` o código de incorporação do YouTube, Vimeo ou Panda Video:

```html
<iframe src="https://www.youtube.com/embed/SEU_VIDEO" title="Vídeo de apresentação" allowfullscreen></iframe>
```

## Como colocar o link de compra (checkout)

Procure pelos comentários **`LINK-CHECKOUT`** (há 3 botões de compra: no topo, na oferta e na chamada final) e troque o `href` pelo link da sua plataforma de pagamento (Hotmart, Kiwify, Eduzz etc.).

## Como mudar as cores

Todas as cores da marca estão reunidas no início do CSS, no bloco `:root` — preto, dourado, nude, bege quente, rose queimado e verde suave. Basta trocar os códigos hexadecimais ali.

## Depoimentos

A seção de provas exibe o aviso "Depoimentos reais chegando em breve". Quando tiver depoimentos verdadeiros de alunas, eles podem ser adicionados nessa mesma seção — nunca use depoimentos inventados.
