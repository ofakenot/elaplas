# Elaplas · site

Estrutura:

- `index.html` — página completa, com HTML, CSS e JS no mesmo arquivo
- `media/logo_elaplas.png` — logo do nav (46 px de altura no desktop, 26 px no celular; se faltar, aparece o texto "Elaplas")
- `media/servicios/*.webp` — fotos sem fundo das 6 peças (rodillo, rueda, polea, tolva, tope, placa)
- `media/hero/f/0001–0190.webp` — os 190 quadros do vídeo do hero (1040×720, tamanho real do vídeo sem as faixas pretas)

## Idioma

O site sempre abre em espanhol. Para abrir direto em outro idioma, use `?lang=pt` ou `?lang=en` na URL.
Novos textos entram no dicionário `dict` dentro do `<script>` e no HTML com `data-i18n="chave"`.

## Nav (liquid glass)

Port em JS puro do componente "Nimbus · Waterline" (React) para dentro do `index.html`:
pílula de vidro com água em WebGL (shader), gota com física de mola que segue o item ativo,
ondulação ao clicar e ícones animados (`data-fx`: pop, spin, wave). Sem WebGL, cai para uma gota em CSS.
A gota só aparece depois que uma seção é escolhida. O seletor de idioma é uma pílula de vidro no mesmo estilo.
Para trocar um ícone, substitua o `<svg>` dentro do `a.nimbus-item`; o texto vem de `data-i18n`.

## Serviços (#servicios)

Seção logo abaixo do hero, com 4 cards de serviços (barras, rodas, rodas de empilhadeira, revestimentos)
e 6 cards de peças que podem ser fabricadas ou revestidas. Os serviços usam ícones lucide embutidos;
as peças usam fotos sem fundo em `media/servicios/*.webp` (recortadas da imagem enviada, ampliadas 4× com EDSR
e sem fundo com rembg), alternando foto à esquerda / texto à direita e vice-versa (no celular a foto vem em cima).
Títulos e textos marcados com `data-reveal` ganham a animação de bloco (port em JS puro do
TextBlockAnimation, sem GSAP): cada linha é coberta por um bloco colorido que corre da esquerda
para a direita, o texto aparece por baixo e o bloco sai. Opções: `data-reveal-color`,
`data-reveal-duration`, `data-reveal-stagger`, `data-reveal-delay`. Toca quando o topo passa 85% da tela
e reinicia quando o elemento volta para baixo da tela. Com "reduzir movimento" o texto aparece direto.

## Contato (#contacto)

Formulário em 3 passos para os interessados (port em JS puro do MultiStepForm da PrequelUI, sem React):
peça e serviço → rubro, função/problema e medidas → dados de contato. Valida cada passo, mostra o erro
embaixo do campo, deixa voltar pelos marcadores e termina num resumo com os botões de envio.
O site é estático, então o envio acontece pelo WhatsApp ou pelo e-mail do visitante, com a mensagem já escrita.
Para ligar os canais, preencha no `<form id="lead-form">`:

- `data-whatsapp="595981000000"` — número com código do país, só dígitos
- `data-email="ventas@elaplas.com.py"` — e-mail que recebe as solicitações

Sem nenhum dos dois, o resumo avisa que os canais ainda não estão configurados.

## Vídeo do hero

Cada quadro do vídeo vira uma imagem WebP, pré-carregada e desenhada num canvas do tamanho do cartão
no centro da tela conforme o scroll, sem cartão: a curva `curves` deixa o fundo de estúdio branco puro,
então a roda flutua sobre a página. A área do vídeo nunca passa de 1040 px, então não há ampliação.
Para trocar o vídeo:

```
ffmpeg -i video.mp4 -vf cropdetect -f null -          # descobre o recorte das faixas pretas
ffmpeg -i video.mp4 -vf "crop=1040:720:120:0,curves=all='0/0 0.55/0.53 0.80/0.86 0.86/1 1/1'" -c:v libwebp -quality 92 -compression_level 6 -preset photo media/hero/f/%04d.webp
```

Depois ajuste `FRAME_COUNT` e o tamanho em `FRAME_SETS` no script, e `aspect-ratio`/`1040px` no CSS de `.hero__media`.
Com um vídeo 1080p ou 4K o cartão pode ficar maior sem perder nitidez.

## Rodar localmente

Basta abrir o `index.html` no navegador. Para testar no celular pela rede, `python3 -m http.server 8000`.
