# Pixel art: personagens, props, luz, vento e chão

[← voltar ao README](../../../README.pt-BR.md)

### Pixel art (tamanho de fliperama)

<details><summary>cinco direções da garota da chuva arremessando uma bola de neve, cada …</summary>

![cinco direções da garota da chuva arremessando uma bola de neve, cada bola voando para o seu lado sobre um chão isométrico](../../../docs/pixel-throw.gif)

</details>

<p align="center"><img src="../../../docs/chibi-pixel.gif" alt="Quatro personagens chibi em pixel art andando em direção à câmera sobre um piso isométrico, cada um com sua sombra: uma maga de chapéu de bruxa, um jovem cavaleiro de capa vermelha, um fazendeiro de chapéu de palha e uma comerciante de avental" width="100%"><br><b>Chibi, como a maioria dos jogos de pixel.</b> Cada um foi desenhado sobre o manequim chibi, depois feito sobre o próprio modelo 3D (Tripo - pixel art sempre usa o seu) e desenhado em uma direção, todos com o mesmo tamanho de corpo (<code>--body 68</code>, para que um chapéu não encolha quem o usa): uns $0.37 e 75 créditos da Tripo cada.</p>

<p align="center"><img src="../../../docs/chibi-attack.gif" alt="O cavaleiro chibi golpeando com uma espada curta e a maga chibi lançando um feitiço com a mão aberta, com um rastro de espada e um brilho arcano nos dedos, dos efeitos de pixel incluídos" width="70%"><br>Os ataques, com movimentos gratuitos que vêm com o SpriteCast: o ataque de espada do Quaternius para o cavaleiro (na mão, a espada curta CC0 incluída); para a maga, os movimentos de feitiço dele (entrada, espera, disparo e saída) unidos em um (<code>compose.py</code>), lançado com a mão aberta. O rastro e o brilho arcano são efeitos de pixel incluídos. Uns $0.22 por movimento.</p>

Para um jogo desenhado em pixels - um beat 'em up, um jogo de luta, um plataforma de fliperama - o mesmo personagem como pixel art de verdade, com cerca de 100 px
de altura: uma cor por pixel, uma paleta de umas 40, um contorno escuro, sem desfoque, e a sombra 3D de cada frame. Não é um redimensionamento dos
frames pintados: a ordem é ao contrário.

![um frame de quatro jeitos: o render 3D, o guia pixelizado, o desenho do modelo, o sprite](../../../docs/pixel-steps.pt-BR.png)

O render 3D é pixelizado num guia, o modelo de imagem o redesenha como pixel art, e o desenho é **lido de volta na grade em que o
modelo o desenhou** - a cabeça em linhas de grade próprias, para que os olhos e a boca sobrevivam - e então dimensionado e posicionado pelo render.

```
$PYTHON skills/spritecast/scripts/pixelart.py hero.json                        # the plan and its cost - spends nothing
$PYTHON skills/spritecast/scripts/pixelart.py hero.json --clips walk,throw --yes
```
Cerca de $0.075 por folha: uma caminhada nas oito direções são 18 folhas (cerca de $1.35); o arremesso acima, cinco direções, foram 14.

**Quantos quadros vão numa folha é calculado sozinho:** o `pixelart.py` mede os renders e põe quantos couberem - quatro numa caminhada, dois se segura algo, um num golpe longo (por isso um ataque custa mais que uma caminhada); o plano mostra antes de gastar qualquer coisa.

- **Coisas seguradas e arremessadas.** `"hold": {"kind": "snowball", "until": "auto"}` coloca o objeto na mão e o solta quando a mão
  se move mais rápido. O `pixel.json` então diz em qual frame, onde no frame, para que lado e a que velocidade - o bastante para sua engine criar
  o projétil - e você recebe a bola, seu formato em voo e uma explosão de 4 frames. A imagem acima são esses dados reproduzidos.
- **Qualquer clipe de animação** (FBX, GLB ou BVH - os movimentos gratuitos incluídos também), levada para o rig como em [Mais ações](characters.md#mais-ações-correr-pular-golpear): o arremesso
  acima entrou com `addclip.py hero.json Throw.fbx throw`.
- **Combos que se encadeiam.** `motion.py` liga um ataque ao seguinte como os jogos fazem: o segundo começa na pose em que o primeiro
  termina, sem mexer no golpe; também põe de volta no chão os pés de um clipe importado e transforma um golpe de machado num corte de espada em arco. Grátis, no rig - [a receita, de um clipe ao jogo](../../../skills/spritecast/reference/character.md).
- **Ele se revisa.** Cada frame é comparado com seu render (a pose, o objeto segurado); `--redraw` desenha de novo as folhas marcadas
  e fica com o melhor desenho. Os 40 frames do arremesso passaram todos depois de um redesenho.
- **Depois, um editor de pixel para o finzinho.** Nem toda pixel art sai por regra. `pixeledit.py hero.json` abre todos os frames
  no navegador: borracha mágica numa mancha de branco que sobrou, lápis, trocar uma cor, mover uma seleção, copiar um rosto bom para os outros
  frames. Adicione qualquer cor à paleta; e os próprios frames podem ser copiados (um intermediário para desenhar por cima - 8 frames viraram 9),
  apagados e movidos: a sombra e os dados do jogo acompanham. As edições são guardadas e aplicadas de novo em todo build seguinte.
  Animações que tocam uma depois da outra podem ser abertas como uma só, para ver o loop inteiro e corrigir onde pula:
  `pixeledit.py hero.json --join walk,ready,slash,recover --facing south-east`.

<details><summary>o editor de pixel</summary>

![o editor de pixel: um frame numa grade, o frame anterior mostrado bem fraco, as ferramentas, e quanto foi feito pela IA e à mão](../../../docs/pixel-edit.png)

</details>

E o render 3D a partir do qual o frame foi desenhado pode ser mostrado ao lado (tecla `3`) ou fraco por baixo - assim você vê o que um pixel
duvidoso deveria ser antes de mexer nele:

<details><summary>o editor de pixel com um personagem de 64 px prestes a arremessar uma …</summary>

![o editor de pixel com um personagem de 64 px prestes a arremessar uma bola de neve, visto de lado, à esquerda, e o render 3D do mesmo frame à direita](../../../docs/pixel-edit-character.png)

</details>

Quanto sobra para a mão: muito pouco. Nos 40 frames do arremesso, cerca de 6 minutos de desenho por IA e 2 de recorte por IA; depois o único
trabalho manual foi a borracha mágica - um clique em cada pontinho de branco que sobrou, em 10 dos 40 frames (131 pixels, 0.15 % dos
sprites). Nenhum rosto foi tocado: estão como o pipeline os fez. O build mostra esses números toda vez.

**Um conjunto mais difícil, e o que a mão fez.** Se o personagem segura algo (uma arma, um guarda-chuva), os detalhes disso precisam
de um pequeno ajuste à mão: poucos pixels por frame, com uma borracha e um lápis, sem saber desenhar. O mesmo loop daquele em "Juntando
duas animações", em pixel art - quatro animações
juntas, 23 frames. Só o guarda-chuva foi ajustado à mão: a ponta e a borda deixadas iguais de frame para frame. O personagem não; só foram
apagados alguns pontinhos brancos que sobraram. No total, 1,196 pixels de 51,442 (2.3 %), por alguém que não desenha, em poucos minutos. O que deixou rápido, e o que mais importa em pixel art: ver os 23 frames em sequência, tocando, não um por um; corrigir é fazer
com que nenhuma parte mude muitos pixels de um frame para o próximo. Não corrigido: em
dois frames da caminhada o guarda-chuva está desenhado um pouco fora do ângulo e do comprimento do 3D.

- **O editor mostra onde o 3D tem as coisas** (tecla `4`): o objeto segurado em vermelho e o contorno do corpo em azul, sobre o frame que você
  está desenhando - então um guarda-chuva desenhado comprido demais ou no ângulo errado é visto na hora.

<details><summary>o editor de pixel com o guarda-chuva 3D em vermelho e o contorno do co…</summary>

![o editor de pixel com o guarda-chuva 3D em vermelho e o contorno do corpo 3D em azul sobre um frame da caminhada: o guarda-chuva desenhado fica sobre o vermelho](../../../docs/pixel-edit-shapes.png)

</details>

**Quantas cores.** Um conjunto sai com umas 40 cores. `--colours 16` limita a no máximo 16 (8 é o mínimo), e
`--palette` dá a cada pixel a cor mais próxima numa paleta definida: uma das 15 que vêm com a skill, pelo nome
(`--palette pico8`; `--palette list` mostra todas), ou um arquivo seu num formato que o Aseprite lê - `.png` `.gif` `.bmp` `.pcx`, `.hex`
(Lospec), `.gpl`, `.pal`, `.act`, `.col`, `.aseprite`. As duas são grátis: nada é desenhado de novo, os mesmos desenhos são lidos com
outra paleta. Props aceitam as mesmas duas opções. Até 16 o personagem se sai bem; com 8 cores próximas se fundem (as pernas azul-marinho dela
ficam pretas), e uma paleta sem nada perto de uma das cores dela vai mudar essa cor - olhe o resultado antes de ficar com ele.

<details><summary>os mesmos três sprites com as 43 cores padrão, com --colours 32, 16 e …</summary>

![os mesmos três sprites com as 43 cores padrão, com --colours 32, 16 e 8, e na paleta PICO-8 de 16 cores](../../../docs/pixel-colours.pt-BR.png)

</details>

As paletas que vêm junto, nos mesmos dois sprites - uma capa amarela precisa de um amarelo na paleta (`c64`, `gameboy`,
`slso8` e `sweetie16` não têm):

<details><summary>a garota da chuva e o carrinho de lámen em cada uma das 15 paletas</summary>

![a garota da chuva e o carrinho de lámen em cada uma das 15 paletas: aap64, apollo, c64, cga, db16, db32, endesga32, endesga64, gameboy, nes, pico8, resurrect64, slso8, sweetie16, zx](../../../docs/pixel-palettes.png)

</details>

*As paletas são de seus autores: AAP-64 por Adigun A. Polack, Apollo por AdamCYounis, DawnBringer 16/32 por DawnBringer, Endesga 32/64
por ENDESGA, Resurrect 64 por Kerrie Lake, SLSO8 por Luis Miguel Maldonado, Sweetie 16 por GrafxKid - tiradas do
[Lospec](https://lospec.com/palette-list).*

**Tamanhos.** 96 px é o tamanho para um personagem de proporções normais. **64 px funciona para um personagem projetado pequeno** - com cerca de três
cabeças de altura, com seu próprio modelo 3D - e sai com cerca de 70 px. Abaixo disso, o modelo de imagem nunca é chamado: ele não se mantém em tão
poucos quadradinhos (32 px foi tentado de quatro jeitos). `--px 32` desenha em 64 e faz o conjunto de 32 a partir dele, de graça - o mesmo movimento e frames, com
rostos mais grosseiros. 64 é o que sai bem.

<details><summary>o personagem pequeno andando e arremessando em oito direções em 64 px,…</summary>

![o personagem pequeno andando e arremessando em oito direções em 64 px, e o conjunto de 32 px feito a partir dele](../../../docs/pixel-small.gif)

</details>

Os dois conjuntos estão em [`examples/rain_chibi`](../../../examples/rain_chibi): o design de três cabeças desenhado a partir da garota da chuva, seu turnaround, o
spec, `pixel64/` (caminhada e arremesso em oito direções, 128 frames, cada um com sua sombra; nenhum pixel foi tocado à mão) e `pixel32/` feito a partir dele. O arremesso dela é um clipe aplicado com `addclip.py --clear-head 55`; o clipe e o
rig não estão no repositório.

<details><summary>o mesmo personagem pequeno de cinco jeitos</summary>

![o mesmo personagem pequeno de cinco jeitos: desenhado em 64 px, um conjunto de 32 px feito a partir dele, e três jeitos de pedir 32 px ao modelo de imagem](../../../docs/pixel-sizes.pt-BR.png)

</details>

**Por que não pedir 32 px?** O modelo de imagem (GPT) desenha seus "pixels" num tamanho
próprio - quando pedimos quadrados de 8 px ele desenhou de 7.4 a 10.8 - e com 32 quadrados, um quadrado fora do lugar é um olho a menos. Acima: a fileira de cima
é o que ele desenha em 64; as três fileiras vermelhas são 32 px pedidos diretamente, cada uma com um layout de folha diferente, todas da mesma caminhada; a
fileira verde é o conjunto de 32 feito a partir do de 64. Os detalhes: [reference/pixel.md](../../../skills/spritecast/reference/pixel.md).

Os sprites acima estão em [`examples/rain_girl/pixel`](../../../examples/rain_girl/pixel): o arremesso em cinco direções, uma caminhada em duas e o
golpe com guarda-chuva como strips, suas sombras, a bola de neve com seu formato em voo e explosão, e o `pixel.json` com os dados de soltura.

### Props em pixel art: qualquer objeto, qualquer lado

<details><summary>um carrinho de lámen de rua como modelo 3D visto de quatro lados, e os…</summary>

![um carrinho de lámen de rua como modelo 3D visto de quatro lados, e os mesmos quatro lados como sprites em pixel art](../../../docs/pixel-props.pt-BR.png)

</details>

Do mesmo jeito que um personagem, só que para uma coisa: o guia 3D dela é pixelizado, o modelo de imagem o redesenha como pixel art na mesma grade,
e o desenho é lido de volta nessa grade e levado ao tamanho do guia. O ângulo é o da câmera, então uma coisa virada de quatro jeitos são
quatro sprites de UMA coisa - o mesmo teto, as mesmas rodas, cada lado com o que pertence a ele.

```
$PYTHON skills/spritecast/scripts/isoprop.py model cart.json --yes    # Tripo makes the 3D model from the description (~20 credits)
$PYTHON skills/spritecast/scripts/isoprop.py render cart.json         # free: the guide from each side ("views": [0, 90, 180, 270])
$PYTHON skills/spritecast/scripts/proppixel.py cart.json --yes        # ~$0.08 a side → out-pixel/sprite-<side>.png
```

- **Um modelo 3D de verdade é o que faz os lados saírem certos.** Só com blocos o modelo de imagem não sabe qual face tem o quê:
  um gabinete de fliperama saiu com a tela na face errada em uma das quatro vistas. O carrinho acima é um modelo da Tripo; os quatro lados
  bateram com ele no primeiro desenho. Uma vista de uma coisa simples (uma cadeira, um caixote) fica boa a partir de blocos.
- **A mesma escala do personagem.** `--ppm` é pixels por metro: a altura do personagem em pixel em pixels dividida pela altura dele em metros
  (54 para o personagem pequeno de exemplo), então o prop e o personagem ficam num mesmo chão com o mesmo tamanho de pixel.
- **O recorte é seu para finalizar.** O ar embaixo de um teto e entre os raios das rodas é limpo pelo recorte por IA; o que ele deixa, abra no
  mesmo editor de pixel dos personagens (`pixeledit.py cart.json`), os quatro lados como quatro frames. O carrinho acima teve 122 pixels finalizados assim.
- O carrinho está em [`examples/ramen_cart`](../../../examples/ramen_cart): o spec, o modelo da Tripo, os quatro guias
  e os quatro sprites.

<a name="light-shadow-wind"></a>
### Luz, sombra e vento a partir do modelo 3D

O modelo que deu ao objeto os seus lados também sabe onde a luz é bloqueada e onde ficam os galhos. Por isso a sombra, a luz de uma
luminária no chão e o vento nas folhas são calculados a partir dele: grátis, no seu computador e sem desenhar.

- **A sombra, assada do modelo 3D** (grátis, alguns segundos, sozinha): a luz do sol e a do céu no chão, cada uma conforme o que o
  objeto deixa passar - escura de perto (embaixo do carrinho, em volta do pé de um tronco) e mais clara onde cai do alto (a de uma
  copa, com luz entre as folhas), em cinco passos de pixel art. O sol é a própria luz do guia, então o sombreado desenhado no objeto e a sombra no chão
  combinam. `--shadow overcast` (ou `"shadow": "overcast"` no spec) para um dia nublado: sem sol, só a penumbra suave em volta.
  `out-pixel/shadow-<lado>.png` e onde fica no `pixel.json`; desenhe embaixo do sprite.

![o carrinho de quatro lados, cada um com a sombra assada do modelo 3D; abaixo, a sombra de uma árvore ao sol (escura junto ao tronco, suave sob a copa) e num dia nublado (só suave, em volta)](../../../docs/prop-shadows.png)

- **Quão forte é a sombra** (grátis): `"shadow_strength"` na especificação, ou `--shadow-strength` - a sombra como se fosse posta
  esse número de vezes sobre si mesma. Como a luz a dá (1) a sombra está certa, mas fraca: em chão escuro ela some, e o sprite parece
  flutuar em vez de estar de pé no chão. Pixel art diz as coisas um pouco mais alto do que elas são, então **sprites em pixel art usam
  1.5 por padrão**, objetos e personagens (71 % no ponto mais escuro em vez de 56 %). Em um piso claro onde isso pesar, peça 1; em
  chão muito escuro, 2. O editor de luz tem um controle deslizante para isso.

<details><summary>a mesma árvore e a menina da chuva com as sombras em força 1, 1.5 e 2</summary>

![a mesma árvore e a menina da chuva com as sombras em força 1, 1.5 e 2: na grama escura e chuvosa a sombra em 1 quase some e os dois parecem flutuar, em 1.5 eles ficam de pé no chão; em um piso claro 1 já aparece bem e 2 pesa demais](../../../docs/shadow-strength.gif)

</details>

- **Em ambientes internos, uma luminária onde você quiser.** `--lamp -1,2.4,-0.2 --lamp-size 0.03` (metros a partir do pé do objeto:
  para a direita, para cima, na direção de quem olha; o tamanho da própria luminária) - a sombra cai para longe dela, mais longa
  quanto mais baixa ela estiver, nítida com uma lâmpada nua e suave com uma cúpula grande, e some conforme a luz se espalha pelo chão. A luz no chão
  também sai: `light-<lado>.png`, mais forte logo abaixo, com a sombra do objeto recortada e os passos pontilhados - vai sobre o
  chão em modo soma (ADD). A própria luminária sai em pixel art (`lamp.png`) e seu lugar em cada lado fica no
  `pixel.json`: um jogo desenha o chão, a luz, a sombra, o objeto e a luminária como o editor mostrou.
  Sem ela, o sol. **Partes que deixam a luz passar** (um trançado de vime, folhas, uma rede) no modelo são pintadas, não vazadas:
  `"see_through": [{"colour": "#c8955a", "open": 0.35}]` deixa passar essa parte da luz pelo que tem essa cor. Uma cadeira pavão
  de rattan ([`examples/rattan_peacock_chair`](../../../examples/rattan_peacock_chair)) sob seis luzes:

<details><summary>uma cadeira pavão de rattan em pixel art sob o sol, num dia nublado, s…</summary>

![uma cadeira pavão de rattan em pixel art sob o sol, num dia nublado, sob uma lâmpada nua, uma luz na frente e atrás e uma luz grande no alto, num piso de carvalho iluminado por cada um - cada sombra assada do modelo 3D, o trançado deixando a luz passar](../../../docs/indoor-shadows.png)

</details>

- **Mova a luz você mesmo**: `lightedit.py PROP.json` abre uma página no seu computador: arraste a luminária pelo chão, suba com a
  roda do mouse, mude o tamanho - a sombra e a luz da luminária no chão são redesenhadas na hora; Salvar assa todos os lados com ela e guarda no spec.
  **Sua própria luminária**: carregue a imagem dela (um PNG recortado na escala do objeto), clique onde sai a luz - ela fica onde
  você arrastar, na frente ou atrás do objeto como deve, e a luz sai dali. A sombra, o brilho e a luz no chão, em pixel art
  (passos, pontilhados) ou suaves (degradês, para um jogo em outro estilo: `"light_style": "smooth"`).

![o editor de luz em ação: um abajur de chão em pixel art arrastado dando a volta inteira numa cadeira de rattan sobre um piso de ladrilhos - a sombra da cadeira gira para o lado oposto ao abajur, mais longa e mais curta, a luz do abajur no chão vai junto, e o abajur passa por trás e pela frente da cadeira](../../../docs/light-editor.gif)

<details><summary>um abajur de chão em pixel art movido em volta da cadeira de rattan no…</summary>

![um abajur de chão em pixel art movido em volta da cadeira de rattan no editor: na frente à direita, atrás à esquerda, e no modo suave](../../../docs/own-lamp.png)

</details>

- **O vento, também do modelo 3D** (`"sway": "leaves"` no spec, ou `propshade.py PROP.json --sway leaves`; grátis): uma copa são
  galhos, não uma folha só. Cada pixel de folha pega o ponto do modelo que ele mostra, os pontos são agrupados pelo lugar em 3D - os
  galhos da frente separados dos de trás - e cada grupo se move inteiro, um pixel por vez, os de longe primeiro; o tronco fica parado.
  Sem distorcer o desenho nem desenhar frames à mão. Sai `sway-<lado>.png` (12 frames x sem vento / brisa / rajada: uma linha em
  loop), `clumps-<lado>.png` com o lugar 3D de cada grupo para você mover, e `preview-sway.gif`. A árvore está em
  [`examples/forest_tree`](../../../examples/forest_tree).

![uma árvore em pixel art de dois lados balançando ao vento - grupos de folhas movendo um pixel por vez, o tronco parado, uma rajada inclinando a copa - e os mesmos grupos em cores, tirados do modelo 3D](../../../docs/sway.gif)

- **Onde ele atrapalha, a partir do mesmo modelo** (grátis, assado junto com a sombra): `solid-<side>.png` é onde um personagem não
  pode pisar: a pegada do objeto, cortada do modelo perto do chão (o pé de um tronco, uma mesa pelas quatro pernas). Com
  `"collide": {"cover": [0.55]}` sai também o que detém algo voando nessa altura: um tronco para uma bola de fogo, a copa acima não.
  Cada uma vem com sua posição e um contorno para um polígono de colisão. E **um personagem escurece na sombra dele**: cada sombra diz
  como lê-la para um ponto acima do chão, então os pés, a cintura e a cabeça pegam cada um o que há entre eles e o sol.
- **Para o seu motor**: `export.py PROP/out-pixel` escreve um módulo de Phaser 3 e uma cena de Godot 4: a sombra, a luz de uma
  luminária, o vento, a pegada como polígono de colisão e `shade()` / `cover()` para perguntar (abertos e conferidos no Phaser 3.90 e
  no Godot 4.7; Unity e Aseprite, por enquanto só para personagens). Coisa pequena também balança: os cogumelos acenam com o chapéu
  (`"sway": "caps"`, [`examples/forest_mushrooms`](../../../examples/forest_mushrooms)).

<details><summary>duas árvores em pixel art e três grupos de cogumelos exportados para o…</summary>

![duas árvores em pixel art e três grupos de cogumelos exportados para o Phaser, na grama: as sombras assadas, as copas balançando quando passa uma rajada, a menina da capa de chuva andando e escurecendo na sombra de uma árvore, bolas voando na altura do joelho (uma detida por um tronco, outra passando sob a copa) e, no fim, o que o modelo diz que atrapalha: vermelho onde não se pode pisar, azul o que detém algo no ar](../../../docs/prop-scene.gif)

</details>

### Coisas que deixam ver através e criaturas que se mexem

Uma chama, um fantasma, uma gota d'água deveriam deixar o chão aparecer - mais numa ponta fina do que na parte grossa. Com `"translucent": "fire" | "ghost" | "water"` na especificação de um objeto, o alfa de cada pixel vem de **quão grosso é ali o próprio modelo 3D** (a luz passando como por um meio), em poucos passos fixos para continuar pixel art; olhos e boca ficam nítidos. Um `"pulse"` faz as partes finas sumirem de vez em quando durante uma animação, então a chama tremula em vez de piscar. Grátis.

![um monstro de fogo, um fantasma e uma gota d'água como desenhados e com alfa pela espessura do modelo 3D: as pontas da chama, a cauda e os braços do fantasma e a borda da água transparentes](../../../docs/translucent.png)

**Algo que se mexe sem esqueleto** (a cauda de um fantasma, os bracinhos): `proprig.py` acha alguns ossos no próprio modelo (uma corrente ao longo da cauda, os braços onde saem do corpo) e renderiza um ciclo de poses com a sua câmera (grátis; veja primeiro); `propanim.py` as desenha em pixel art **quatro quadros por folha**, para combinarem (~$0.08 por folha), e assa o alfa pose a pose. Exporta para Phaser e Godot como o vento numa árvore.

<details><summary>o ciclo do fantasma: a cauda ondula como a de um caracol, os braços balançam, as partes finas somem de vez em quando</summary>

![o ciclo de 8 quadros do fantasma na grama](../../../docs/creature-loop.gif)

</details>

### O chão: um prado, um caminho, poças

O chão onde os seus sprites ficam, com a mesma câmera e a mesma luz - **grátis**, nada desenhado por um modelo de imagem: `ground.py meadow GROUND.json` planta um prado de **grama, samambaias, flores silvestres e trevo em 3D** (vêm com o skill: feitos com Tripo, MIT) por uma densidade gaussiana - trechos densos e ralos, não um tapete uniforme - com um caminho de terra, dois sulcos de roda e cascalho 3D, ilumina com o sol dos objetos (a sombra de cada planta nas outras) e transforma em pixel art **na paleta dos seus próprios sprites**. Uma imagem só do mapa inteiro: sem ladrilho, então sem repetição nem grade.

![o mesmo chão de três jeitos: um ladrilho quadrado repetido, com a grade aparecendo; os tufos de um ladrilho espalhados por uma densidade gaussiana; o prado 3D com um caminho de cascalho](../../../docs/ground.png)

- **Pés na grama.** As plantas também vêm cortadas em faixas pelas raízes (`ground-front.png` / `.json`): desenhe uma faixa sobre quem estiver atrás e os pés do personagem ficam na grama, e o pé de uma árvore também ([como, com código Phaser](../../../skills/spritecast/reference/ground.md)).
- `ground.py terrain`: as subidas e descidas suaves do chão a partir de um mapa de alturas 3D, iluminadas pelo mesmo sol, sobre tudo o que está no chão.
- `ground.py puddles`: cinco poças, de grande a quase seca (uma forma encolhendo, para secar suave) - uma cavidade rasa de água escura com o céu e a sombra das árvores no ângulo da câmera, e uma borda molhada.
- `ground.py grass2d`: sem 3D - os tufos de um ladrilho de grama sem emendas recortados e espalhados do mesmo jeito (um segundo).
- **Não é pixel art?** `"style": "smooth"` na especificação (e `--smooth` para `translucent.py` / `propanim.py`): o mesmo chão, transparências e criaturas que se movem com luz, cor e alfa contínuos, bordas suaves - para um jogo ilustrado.

<details><summary>os pés dela e o pé de uma árvore na grama; as poças</summary>

![as botas dela atrás das folhas à frente, e as raízes de uma árvore na grama](../../../docs/ground-feet.png)

![cinco poças de grande a quase seca, afundadas na grama](../../../docs/ground-puddles.png)

</details>
