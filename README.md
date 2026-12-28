# Para você

Um álbum em formato de stories, feito para abrir no celular. A pessoa passa uma tela de cada vez (fotos, frases, versículos, datas e uma carta), e no final aparece o pedido de namoro. Quando ela toca em **Sim!**, um contador mostra há quanto tempo vocês estão namorando.

O site inteiro está num único arquivo: `index.html`.

## Como editar

Tudo o que aparece na tela fica no bloco `CONFIG`, no começo do `<script>` do `index.html`:

- `nomeDela`, `seuNome`: os nomes.
- `capa`: o título, o subtítulo e a foto da capa.
- `telas`: a sequência de telas, na ordem em que aparecem. Os tipos são `foto`, `frase`, `versiculo`, `datas` e `carta`.
- `pedido`: os textos da pergunta e da resposta.
- `inicioNamoro`: deixe vazio para o contador começar quando ela tocar em "Sim!". Para fixar a data, use por exemplo `"2026-12-31T20:30"`.
- `musica`: o nome de um `.mp3` que está na mesma pasta (opcional).
- `exemplo`: mude para `false` antes de mostrar o site para ela.

## Fotos

Coloque as fotos numa pasta `fotos/` e informe o caminho em cada tela, por exemplo `foto: "fotos/primeiro-passeio.jpg"`. Se o campo ficar vazio, o site usa uma foto de exemplo.

> O repositório é público. Tudo o que for enviado para cá, como fotos, nomes e textos, fica visível para qualquer pessoa.
