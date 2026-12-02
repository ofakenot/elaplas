# Elaplas · site

Estrutura:

- `index.html` — página completa, com HTML, CSS e JS no mesmo arquivo
- `media/logo_elaplas.svg` — logo vetorial do nav e do rodapé (`media/logo_elaplas.png` é o original enviado)
- `privacidad.html`, `cookies.html`, `terminos.html` — páginas legais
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

## Nosotros (#nosotros)

Um único painel de vidro, sem ícones: 4 destaques só em texto (desde 2020, coração do Paraguai, América do Sul,
mundo todo); em duas colunas, "Quem somos" (frase grande e, embaixo, uma fileira com fotos de 4 peças: roda, polia, batente, rolo) e "Tudo o que fazemos em poliuretano" (6 linhas curtas +
link para o formulário); embaixo, os setores em lista com um ✓ laranja ao lado (3 colunas no desktop, 1 no celular). Textos nas chaves `about.*`.

Fecha com "Nuestra evolución": barras ano a ano desde 2020 (toneladas de poliuretano processadas), em 3D com
botão 2D. As barras sobem quando o gráfico aparece; passar o mouse, tocar ou usar as setas mostra o ano e a variação
sobre o ano anterior. Embaixo: crescimento desde 2020, total do último ano fechado e crescimento médio anual
(calculados sozinhos).

Os números ficam no bloco `<script type="application/json" id="growth-data">`. **Os valores atuais são de exemplo;
troque pelos reais.** Um item por ano; `"partial": true` marca o ano em andamento (barra tracejada e nota "*"):

```json
[{"year":2020,"t":42},{"year":2021,"t":61},{"year":2026,"t":231,"partial":true}]
```

## Serviços (#servicios)

Lista única com 8 peças: as 6 de serviço e dois produtos, 07 "Barras de poliuretano" (tarugos maciços
vermelhos, matéria-prima para usinar) e 08 "Bujes de barra estabilizadora" (par de buchas para caminhonetes como a
Toyota Hilux). As fichas dos produtos trazem material, formato/medidas, temperatura ou veículos, aplicações e
modelos 3D próprios (material vermelho `puRed`). Medidas, dureza exata e veículos compatíveis ainda são
referências: confirmar com a fábrica e trocar nas chaves `sheet.p7.*` e `sheet.p8.*`. Cada linha alterna foto sem fundo (`media/servicios/*.webp`, recortadas da imagem
do catálogo) e texto curto. O botão laranja "Solicitar presupuesto" (ícone de conversa, seta) abre um card de vidro (`<dialog id="part-sheet">`) com:
título e frase de abertura; lado a lado, o modelo 3D e um painel com a dureza de referência em destaque
(número grande + barra de macia a dura; faixa definida em `build_sheets2.py`, texto curto em `sheet.pN.hardd`),
base, revestimento e zona de trabalho; embaixo, os componentes em grade de 2 colunas (ligados aos números no 3D),
"Como fazemos" (texto da peça + 5 etapas em linha), uma faixa laranja com o que enviar para orçar e o que
avaliamos e, no fim, o formulário "Pedí tu presupuesto" (nome e telefone obrigatórios; empresa, cidade, o que
precisa, quantidade, medidas, função). Ao enviar, abre o WhatsApp +44 7902 868914 com a mensagem pronta, já com
o nome da peça e no idioma da página. O número fica na variável `WA` do script "quote form inside each part sheet".
O desenho técnico em SVG só aparece se o navegador não tiver WebGL.
Fecha com Esc, clique fora ou no X; no celular abre como folha de baixo para cima.
Modelo 3D: cada card mostra a peça em 3D (three.js r128 em `media/vendor/three.min.js`, licença MIT em
`media/vendor/three.LICENSE.txt`, carregado só ao abrir o primeiro card). A peça tem um corte para ver as camadas,
gira com o dedo/mouse, separa e junta as peças sozinha (ou pelo botão) e mostra o uso: rolo e tambor girando,
pedras caindo na tolva, o tope recebendo golpes, material deslizando na placa. Números sobre o modelo e a lista
"Componentes" explicam cada parte (chaves `sheet.m.pN.cK.*`); tocar num número destaca a parte.
Sem WebGL, aparece o desenho SVG antigo.
Os textos ficam nas chaves `sheet.*` (ES/PT/EN). As durezas são valores de referência do setor, com aviso no card.
Títulos com `data-reveal` ganham a animação de bloco.

## Onde estamos + certificações (#ubicacion)

Entre Serviços e Contato. Card de mapa da América do Sul: começa plano (vista de cima, países em cores suaves com
bordas brancas) e, quando aparece na tela, vira 3D: inclina e os países sobem (three.js de `media/vendor`). Botão 2D/3D
no topo. Lista "Elegí un país" ao lado com a distância em linha reta de Assunção até cada capital; ao escolher um país
(na lista ou no mapa) ele sobe e a linha de baixo explica o envio. Pino fixo em Assunción. Formas do world-atlas 50m
(Natural Earth, domínio público), guardadas no SVG que serve de reserva sem WebGL.
O card "Asunción, Paraguay" cresce ao passar o mouse (ou ao tocar no
celular) e vira um mapa de ruas estilizado com coordenadas e link para o Google Maps. Ao lado: fábrica em Assunção,
clientes na América do Sul, logística própria para qualquer país. Embaixo, selos ISO 9001, 14001 e 45001
(confirmar com a Elaplas quais certificações valem). Textos nas chaves `loc.*` e `iso.*`.

## Contato (#contacto)

Formulário em 3 passos para os interessados (port em JS puro do MultiStepForm da PrequelUI, sem React):
peça e serviço → rubro, função/problema e medidas → dados de contato. Valida cada passo, mostra o erro
embaixo do campo, deixa voltar pelos marcadores e termina num resumo com os botões de envio.
O site é estático, então o envio acontece pelo WhatsApp ou pelo e-mail do visitante, com a mensagem já escrita.
Para ligar os canais, preencha no `<form id="lead-form">`:

- `data-whatsapp="595981000000"` — número com código do país, só dígitos
- `data-email="ventas@elaplas.com.py"` — e-mail que recebe as solicitações

Sem nenhum dos dois, o resumo avisa que os canais ainda não estão configurados.

## Estilo vidro

Fundo com manchas suaves de cor (laranja, azul-marinho, pêssego) fixas atrás da página, e cada bloco das seções
(linhas do Nosotros, gráfico, cards das peças, formulário, rodapé) é um painel de vidro arredondado
(`backdrop-filter`). Botões em pílula de vidro; o principal é laranja translúcido. Variáveis `--glass-*` no `:root`.

## Rodapé

Cartão de vidro. No desktop: logo à esquerda, links e ícones à direita, © à esquerda e links legais à direita; no celular, tudo centralizado. Conteúdo: logo, links (Nosotros, Servicios, Contacto), botões redondos de telefone, e-mail e Instagram
(única rede social); embaixo copyright (© 2020), RUC e os links para as páginas legais. Os textos estão direto no HTML, no `<footer class="foot">`.

A logo é vetorial (`media/logo_elaplas.svg`, traçada a partir do PNG enviado, que fica em `media/logo_elaplas.png`),
então fica nítida em qualquer tamanho. É usada no topo, no rodapé e nas páginas legais.

## Páginas legais

`privacidad.html`, `cookies.html` e `terminos.html`, cada uma em ES/PT/EN (seletor no topo ou `?lang=pt|en`).
O link do rodapé leva o idioma atual. Os textos são um modelo padrão para o Paraguai, baseado no que o site faz
hoje (sem cookies, formulário que abre WhatsApp/e-mail): vale uma revisão do advogado da empresa.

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

## Telas grandes

A largura do conteúdo vem da variável `--wrap`: 1180px até 1600px de tela e até 1360px acima disso.
Os tamanhos de texto não mudam.

## Botão flutuante de WhatsApp

Botão verde pequeno fixo no canto inferior direito (`#wa-fab`), em todas as páginas e tamanhos de tela. Abre o
WhatsApp +44 7902 868914 com uma saudação no idioma da página (`wa.msg`). Some enquanto uma ficha de peça está
aberta. Para trocar o número, edite `data-wa` e `href` no `<a id="wa-fab">`.
