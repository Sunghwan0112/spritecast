<h1 align="center"><img src="docs/banner.gif" alt="SpriteCast" width="100%"></h1>

![Só o GPT: uma direção, sempre a mesma perna na frente, sem sombra. SpriteCast: o mesmo personagem andando em oito direções no chão do jogo, cada uma com sua sombra; no manequim 3D, um corte com raio, uma investida de raio e um tiro; em pixel art; e, para um jogo de rolagem lateral, um lobo de pedra, um cervo, um guarda, uma herborista, a heroína, cada um andando ao lado do manequim sobre o qual foi desenhado, e a heroína no nível 10 como cavaleira](docs/hero.pt-BR.gif)

<p align="center"><i>O mesmo modelo de imagem, a mesma folha de personagem. À esquerda: o GPT, quando pedimos uma caminhada, do jeito que saiu. À direita: o que o 3D acrescenta.<br>Embaixo: as criaturas e as pessoas de um jogo de rolagem lateral - a heroína também -, cada uma ao lado do manequim liso sobre cujo andar foi desenhada.</i></p>

<p align="center"><b>Entra uma ilustração. Sai um personagem de jogo.</b><br>
Um gerador de sprites 2D para o Claude Code, isométrico ou de rolagem lateral: caminhadas em 8 direções, ações e pixel art<br>
no ângulo de câmera do seu jogo, uma sombra 3D sob cada frame, os props para ficar ao lado deles -<br>
e, sem um modelo 3D de cada um, personagens, monstros e moradores da vila desenhados sobre o manequim 3D do SpriteCast.</p>

<p align="center"><a href="https://github.com/Sunghwan0112/spritecast/stargazers"><img src="https://img.shields.io/github/stars/Sunghwan0112/spritecast?style=social" alt="GitHub stars"></a> <a href="https://www.tripo3d.ai"><img src="https://img.shields.io/badge/thanks%20to-Tripo-111111?style=flat" alt="Thanks to Tripo - API credits for the mannequins"></a></p>

<p align="center">
<a href="#o-que-você-pode-fazer">O que você pode fazer</a> ·
<a href="docs/guide/pt-BR/characters.md#personagens-que-andam">Personagens</a> ·
<a href="docs/guide/pt-BR/characters.md#manequim-um-andar-sobre-o-manequim-3d-do-spritecast">Manequim</a> ·
<a href="docs/guide/pt-BR/characters.md#um-jogo-de-rolagem-lateral-uma-direção-e-monstros-desenhados-em-2d">Rolagem lateral</a> ·
<a href="docs/guide/pt-BR/pixel-art.md#pixel-art-tamanho-de-fliperama">Pixel art</a> ·
<a href="docs/guide/pt-BR/props.md#props-e-cenário">Props</a> ·
<a href="#instalação">Instalação</a> ·
<a href="#perguntas-frequentes">Perguntas frequentes</a> ·
<a href="README.md">English</a> · <a href="README.ko.md">한국어</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.es.md">Español</a>
</p>

![um carrinho de lámen de rua como modelo 3D visto de quatro lados, e os mesmos quatro lados como sprites em pixel art ao lado do pequeno personagem em pixel](docs/pixel-props.pt-BR.png)

<p align="center"><i>E coisas, não só pessoas: qualquer objeto em pixel art, de qualquer lado, na escala do personagem. <a href="docs/guide/pt-BR/pixel-art.md#props-em-pixel-art-qualquer-objeto-qualquer-lado">Como</a>.</i></p>

```
claude plugin marketplace add Sunghwan0112/spritecast
claude plugin install spritecast@spritecast
```

Depois é só pedir: *"Aqui está minha personagem (hero.png). Faça ela andar em 8 direções."*
**Para testar de graça, sem chave**, peça ao Claude para *"testar o SpriteCast"*.

Um modelo de imagem (o da OpenAI, com a sua própria chave) faz o desenho. O corpo, o movimento, o ângulo e a sombra vêm do 3D - então
todo frame é a mesma pessoa, e ela anda de verdade.

<h2 align="center">🆕 Agora desenhado sobre um manequim 3D</h2>

<p align="center"><img src="docs/fashion-show.gif" alt="A mesma mulher andando por um tapete vermelho em direção à câmera, vista de cima, com quatro looks um após o outro - um vestido azul-claro, um trench coat bege, um blazer grafite oversized, uma jaqueta de couro preta - com fotógrafos disparando flashes atrás de cordões de veludo" width="100%"><br><i>Uma mulher, quatro looks, num tapete vermelho: cada roupa desenhada sobre a mesma caminhada do manequim feminino, vista de cima e vindo em nossa direção. Um design e uma caminhada de 8 quadros por look, $0.12 cada - troque a roupa, os movimentos ficam.</i></p>

<p align="center"><b>A grande atualização (0.32).</b> Todo movimento é desenhado sobre o próprio manequim 3D do SpriteCast - sem fazer um modelo 3D do seu personagem.<br>
O modelo de imagem segue a pose do manequim <b>e as suas proporções</b> - a altura, o comprimento dos membros, o corpo - então é o manequim que decide a forma do seu personagem e como ele se move.<br>
Por isso o manequim é o mais importante, e cada um é feito com cuidado.<br>
Uma caminhada, qualquer um dos 86 movimentos gratuitos que vêm com a skill (ataques, um giro, um joinha), uma espada ou uma pistola na mão, as poses entre dois movimentos, o rastro de um golpe - direto para Godot, Phaser, Unity e Aseprite.<br>
<b>Um conjunto de guias, quantas aparências quiser:</b> a Rain Girl sobe de nível - armadura nova, espada mais longa - e todo movimento continua igual.</p>

<p align="center"><img src="docs/levelup.gif" alt="Um manequim 3D liso andando e brandindo um bastão magenta, ao lado da Rain Girl desenhada três vezes sobre ele ao subir de nível - capa de chuva e guarda-chuva, cavaleira, cavaleira superior - todo movimento igual" width="100%"></p>

<p align="center"><b>Valeu, <a href="https://quaternius.com">Quaternius</a>!</b> A Universal Animation Library 1 e 2, livre (CC0), agora vem junto em <code>skills/spritecast/motions</code>: caminhadas, idles, combate, fazenda e mais, prontos para usar. Se ajudar, apoie a Quaternius no <a href="https://www.patreon.com/quaternius">Patreon</a>.</p>

<p align="center"><b>Não está entre os 86?</b> Procure o movimento no <a href="https://www.mixamo.com">Mixamo</a> (grátis com uma conta Adobe), baixe em FBX (30 fps, Without Skin) e entregue ao SpriteCast: ele passa o movimento para o manequim como os outros. Não coloque arquivos do Mixamo em repositórios públicos.</p>

<p align="center"><img src="docs/rain-girl-fight.gif" alt="A garota da chuva em guarda, cortando, uma investida de raio e um tiro com as duas mãos" width="72%"><br><i>A garota da chuva lutando com movimentos gratuitos: uma guarda, o ataque de espada do Quaternius assado com a guarda no <code>compose.py</code> para que o corte volte a ela, uma investida de raio (<code>dashfx.py</code>), depois um tiro com a pistola incluída (<code>props/pistol.glb</code>, feita com o Tripo) segurada com as duas mãos. Os cortes levam o efeito de raio - um raio ao longo da lâmina, um anel em volta dela no corte lateral, um rastro do corpo, o corpo aceso no golpe e um raio no chão no último, cada tipo ligado ou não quadro a quadro no <code>bodyedit.py</code> - e o tiro, o clarão suave do cano e uma bala de cobre com um rastro laranja (seu próprio sprite pequeno, lançado pelo jogo, com um estouro para onde acerta); a boca do cano foi marcada nos quadros desenhados no <code>bodyedit.py</code>.</i></p>

<p align="center"><b>Confira a olho e corrija sem redesenhar.</b> Um modelo de imagem pode, de vez em quando, dar um quadro estranho no meio de um movimento. <code>bodyedit.py</code> toca a sequência inteira, um movimento após o outro, e deixa tirar um quadro, copiá-lo, mudar a ordem, ajustar as proporções e apagar o branco que sobrou, vendo o resultado na hora.<br>Na maioria das vezes não há nada a corrigir; quando há, você vê e conserta aqui em vez de pagar por outro desenho. O processo já iguala automaticamente, até certo ponto, as cabeças entre os movimentos; se uma ainda não bater, ou as pernas ou o tronco saírem de outro tamanho que na folha anterior, ajuste aqui também: não dá muito trabalho, e com as novas versões do GPT Image as proporções devem se manter melhor de uma folha para outra.<br><img src="docs/bodyedit.png" alt="bodyedit.py: os quadros da caminhada, a ordem de reprodução com mover, copiar e tirar, e todos os movimentos encadeados" width="80%"></p>

<p align="center"><img src="docs/mannequins.gif" alt="Vinte manequins lisos andando no lugar, lado a lado em escala diante de uma régua de alturas: um bebê, um chibi, uma criança, um anão, uma menina, um menino, uma senhora, uma mulher robusta, uma mulher idol, uma mulher, uma mulher curvilínea, um senhor, uma mulher musculosa, um homem robusto, um homem, um homem idol, uma mulher alta, um homem musculoso, um homem alto e um gigante" width="100%"></p>

<p align="center"><img src="docs/people-drawn.gif" alt="Quinze personagens modernos em estilo anime andando no lugar em escala, um desenhado sobre cada manequim novo: um bebê de capa de chuva amarela, uma colegial chibi, um mecânico anão, uma avó, a dona de um café, uma idol de K-pop, uma cantora de jazz de vermelho, um avô, uma atleta, um chef, um idol, uma modelo de vestido verde, um personal trainer, um modelo de casaco longo e um segurança gigante" width="100%"><br><i>Um personagem desenhado sobre cada manequim novo - um design e uma caminhada de 8 quadros, $0.12 cada. O corpo vem do manequim: a barriga do chef, as costas curvadas dos avós, o passo curto do anão.</i></p>

<p align="center"><img src="docs/wrong-mannequin.gif" alt="Os mesmos três designs - um mecânico anão, um chef barrigudo, uma colegial chibi - andando ao lado do manequim sobre o qual foram desenhados: no certo mantêm o corpo; no homem ou na mulher básicos o anão ganha pernas longas, o chef perde a barriga e a chibi fica de cabeça pequena e pernas longas" width="90%"><br><b>Por que o manequim certo importa.</b> O mesmo design, andando sobre dois manequins: o modelo de imagem segue as proporções do manequim mais que as do design - no homem básico o anão ganha pernas longas e o chef perde a barriga; na mulher a chibi fica de cabeça pequena e pernas longas. Escolha o corpo, ou deixe a descrição escolher.</p>

<p align="center"><b>Agora 20 manequins de pessoas (0.37).</b> Um homem e uma mulher em muitos tipos de corpo - musculoso, robusto, idoso, alto, magro de idol, curvilíneo - e um menino, uma menina, uma criança, um bebê, um anão, um gigante e um chibi, além do animal de quatro patas e do lagarto.<br>O modelo de imagem desenha seu personagem no corpo do manequim: um estalajadeiro barrigudo continua barrigudo em cada movimento. Diga na descrição - "a stout innkeeper", "an old witch", "a dwarf blacksmith", "a K-pop idol" - e o certo é escolhido, ou dê <code>"mannequin": "heavy_man"</code>.</p>

<p align="center"><b>Valeu, <a href="https://www.tripo3d.ai">Tripo</a>!</b> Obrigado pelos créditos de API que deu ao SpriteCast: os quinze manequins novos foram modelados e riggados com eles. Obrigado!</p>

<p align="center"><img src="docs/chibi-pixel.gif" alt="Quatro personagens chibi em pixel art andando em direção à câmera sobre um piso isométrico, cada um com sua sombra: uma maga de chapéu de bruxa, um jovem cavaleiro de capa vermelha, um fazendeiro de chapéu de palha e uma comerciante de avental" width="100%"><br><b>Chibi, como a maioria dos jogos de pixel.</b> Cada um foi desenhado sobre o manequim chibi, depois feito sobre o próprio modelo 3D (Tripo - pixel art sempre usa o seu) e desenhado em uma direção, todos com o mesmo tamanho de corpo (<code>--body 68</code>, para que um chapéu não encolha quem o usa): uns $0.37 e 75 créditos da Tripo cada.</p>

<p align="center"><img src="docs/chibi-attack.gif" alt="O cavaleiro chibi golpeando com uma espada curta e a maga chibi lançando um feitiço com a mão aberta, com um rastro de espada e um brilho arcano nos dedos, dos efeitos de pixel incluídos" width="70%"><br>Os ataques, com movimentos gratuitos que vêm com o SpriteCast: o ataque de espada do Quaternius para o cavaleiro (na mão, a espada curta CC0 incluída); para a maga, os movimentos de feitiço dele (entrada, espera, disparo e saída) unidos em um (<code>compose.py</code>), lançado com a mão aberta. O rastro e o brilho arcano são efeitos de pixel incluídos. Uns $0.22 por movimento.</p>

**Tudo no mesmo ângulo.** O que faz um jogo isométrico parecer feito por IA raramente é um sprite ruim: são coisas vistas de câmeras diferentes, lado a lado. Uma personagem desenhada de cima, em pé sobre um ladrilho quadrado posto plano, ao lado de um coração e uma poção de frente, tirados de um pacote de ícones. Desenhe tudo na mesma vista iso e com a mesma luz - a personagem, as árvores e o chão, e também o coração e a poção que ela pega, cada um a partir do seu próprio modelo 3D com sua sombra - e o jogo deixa de parecer colado. (O que fica preso à tela, como os corações dela no topo, pode continuar de frente: desenhado a partir do mesmo coração 3D.)

![a mesma cena: à esquerda o jogo antes - um ladrilho de grama quadrado e um coração e uma poção de frente de um pacote de ícones; à direita agora - um campo 3D, e o coração e a poção feitos com modelos 3D no ângulo do jogo, com suas sombras](docs/one-angle.png)

<a name="cost"></a>Grátis e MIT: você paga a OpenAI e a Tripo diretamente (1 crédito da Tripo = $0.01), nada vai para o autor, e cada etapa paga mostra o custo e espera o seu OK. Uma personagem que anda custa uns **$3** com o próprio modelo 3D - ou uns **$0.55** desenhada sobre o manequim 3D do SpriteCast -, um objeto alguns centavos e um monstro de um jogo de rolagem lateral uns **$0.18**; os guias 3D, a finalização, o chão (um campo, um caminho, poças), as sombras 3D, as transparências, as poses de criaturas, o vento, a exportação para Phaser e Godot e o teste não custam nada.

<details><summary>quanto custa cada coisa</summary>

| | você dá | você recebe | aprox. |
|---|---|---|---|
| **Uma personagem que anda** | uma ilustração | caminhada em 8 direções, poses paradas, uma sombra por quadro | **$2.9** (desenho $2.1 + Tripo $0.75) |
| **Uma personagem que anda, sobre um manequim 3D** | uma descrição e uma imagem do seu jogo | uma caminhada em 8 direções vista de cima (ou de lado), desenhada sobre o manequim 3D do SpriteCast, sem fazer um modelo 3D dela | **$0.54** ($0.06 o design + $0.06 por direção) |
| **Outra ação** | um nome (Tripo: rápido) ou um dos movimentos gratuitos incluídos (mais natural) | correr, pular, cortar, arremessar... em 8 direções | **$0.8-1.5** por ação (desenho $0.7-1.4 + Tripo $0.10; um movimento incluído: grátis) |
| **Pixel art** | uma personagem que anda | sprites com cerca de 100 px de altura | **$1.35** uma caminhada em 8 direções ($0.075 por folha) |
| **Um animal** | uma ilustração | caminhada de quatro patas em 8 direções | **$2.8** (desenho $2.5 + Tripo $0.30) |
| **A protagonista de um jogo de rolagem lateral** | uma ilustração | um andar e a pose parada vistos de lado (uma direção desenhada, a outra é o espelho dela), as ações dela | **$1.1** (desenho $0.33 + Tripo $0.75), cada ação ~$0.3 |
| **Um monstro ou morador da vila de um jogo de rolagem lateral** | uma descrição e uma imagem do seu jogo | um design, um andar desenhado sobre as poses de um manequim, uma folha de quatro momentos (levar um golpe, se desfazer) | **$0.18** ($0.06 por imagem; sem modelo 3D dele) |
| **Sentar** | uma personagem que anda | sentada em 8 direções, sobre os seus objetos | **$0.22** (quatro direções: $0.11) |
| **Um objeto ou um NPC posado** | uma descrição | um sprite, sua sombra, sua âncora | **$0.08** (+ $0.09 por direção extra) |
| **Um objeto em pixel art** | uma descrição | sprites de todos os lados, na escala da personagem pixel | **$0.28** por um lado (Tripo $0.20 + $0.08 por lado) |

Esses são os valores que cada script mostra antes de gastar; as contas vieram um pouco abaixo (o desenho de um objeto: $0.068).

</details>

**Sem chave de API? Desenhe à mão no app do ChatGPT.** `pixelart.py CHAR.json --manual` (ou `SPRITECAST_DRAW=manual` para qualquer etapa) não chama a API e não custa nada: cada folha vira uma tarefa numa página local (127.0.0.1:8790) que mostra o que enviar. Num chat novo do ChatGPT (o plano gratuito serve, dentro dos limites dele) você envia duas mensagens: primeiro as imagens de referência, às quais ele só responde "ready", depois o guia com o prompt. Você salva a resposta e ela é pega sozinha da sua pasta de Downloads. Testado na caminhada da garota da chuva: só com o guia, a mesma personagem nos 8 quadros; enviando antes as referências (3 quadros), os botões da capa também saíram. Ainda fica um pouco mais simples que pela API, e talvez um ou dois quadros precisem ser desenhados de novo.

## O que você pode fazer

![um guarda do castelo andando em 8 direções visto de cima, cada uma ao lado do manequim liso sobre cujo andar ele foi desenhado, cada um com sua sombra](docs/mannequin-walk.gif)

<p align="center"><b><a href="docs/guide/pt-BR/characters.md#manequim-um-andar-sobre-o-manequim-3d-do-spritecast">Manequim</a></b>: uma caminhada em 8 direções desenhada sobre o manequim 3D do SpriteCast a partir de um design, uns $0.55, sem fazer um modelo 3D da personagem.</p>

| | |
|---|---|
| ![andando em 8 direções](docs/character-walk.gif) | ![correndo, pulando e golpeando com um guarda-chuva](docs/actions.gif) |
| **[Uma caminhada em 8 direções](docs/guide/pt-BR/characters.md#personagens-que-andam)** a partir de uma ilustração, uma sombra por frame | **[Ações](docs/guide/pt-BR/characters.md#mais-ações-correr-pular-golpear)**: correr, pular, golpear - ou qualquer um dos 86 movimentos gratuitos incluídos |
| ![sprites em pixel art arremessando bolas de neve de cinco jeitos num chão isométrico](docs/pixel-throw.gif) | ![um gato laranja rajado com capa de chuva amarela andando em 8 direções](docs/animal-walk.gif) |
| **[Pixel art](docs/guide/pt-BR/pixel-art.md#pixel-art-tamanho-de-fliperama)**, com cerca de 100 px de altura, com coisas que são seguradas e arremessadas | **[Animais de quatro patas](docs/guide/pt-BR/characters.md#animais-de-quatro-patas)**, sem rig comprado |
| ![a garota da chuva sentada em dez assentos diferentes](docs/seats.png) | ![guia → sprite](docs/showcase.png) |
| **[Sentar](docs/guide/pt-BR/characters.md#sentar)** nos seus props, com o braço da poltrona na frente dela calculado em 3D | **[Props](docs/guide/pt-BR/props.md#props-e-cenário)** no tamanho real, todos num mesmo chão |
| ![uma cadeira pavão de rattan em pixel art sob o sol, num dia nublado, sob uma lâmpada nua, uma luz na frente e atrás e uma luz grande no alto, num piso de carvalho iluminado por cada um - cada sombra assada do modelo 3D, o trançado deixando a luz passar](docs/indoor-shadows.png) | ![uma árvore em pixel art de dois lados balançando ao vento - grupos de folhas movendo um pixel por vez, o tronco parado, uma rajada inclinando a copa - e os mesmos grupos em cores, tirados do modelo 3D](docs/sway.gif) |
| **[Sombras assadas do modelo 3D](docs/guide/pt-BR/pixel-art.md#light-shadow-wind)**: o sol, um dia nublado ou uma luz que você posiciona | **[Vento nas folhas](docs/guide/pt-BR/pixel-art.md#light-shadow-wind)**, galho a galho, do mesmo modelo |
| ![um jogo de rolagem lateral: a menina da chuva no portão do castelo com um guarda e uma herborista, um lobo de pedra no adarve, uma nuvem de tempestade sobre uma passarela de madeira](docs/side-game.png) | ![um lobo de pedra, um javali e um cervo andando, cada um no seu passo](docs/creature-walk.gif) |
| **[Um jogo de rolagem lateral](docs/guide/pt-BR/characters.md#um-jogo-de-rolagem-lateral-uma-direção-e-monstros-desenhados-em-2d)**: uma direção é desenhada, a outra é o espelho dela | **[Monstros e pessoas desenhados em 2D](docs/guide/pt-BR/characters.md#um-jogo-de-rolagem-lateral-uma-direção-e-monstros-desenhados-em-2d)** sobre o andar de um manequim, sem um modelo 3D para cada um |

## O que pedir

- *"Aqui está minha personagem (hero.png). Faça ela andar em 8 direções."*
- *"Adicione uma corrida e um pulo. E um arremesso - aqui está um clipe (Throw.fbx); coloque uma bola de neve na mão dela."*
- *"Nosso jogo é em pixel art. Faça ela andar e arremessar como sprites em pixel, com cerca de 96 px de altura."*
- *"Faça ela sentar, e coloque ela nesta poltrona."*
- *"Faça um NPC lojista, um senhor de cardigã marrom, em quatro direções."* (uma figura posada: uma descrição basta)
- *"Faça uma estante isométrica, de 1,8 m de altura, cheia de livros, no estilo cozy."*
- *"Estamos fazendo um jogo de rolagem lateral. Faça ela andar e atacar vista de lado."*
- *"Faça um lobo, um javali e um guarda da vila para ele, sem um modelo 3D para cada um."*
- *"Aqui está um prop do meu jogo (props/barrel.png). Faça um caixote que combine, nesse estilo."*

## Por que funciona

Um modelo de imagem não consegue manter um corpo e uma pose de um frame para o outro. Quando você pede uma caminhada em palavras, ele dá oito desenhos bonitos
que não andam - o lado esquerdo da imagem lá em cima, do jeito que saiu:

| Só o GPT | SpriteCast |
|---|---|
| a mesma perna na frente nos oito frames | as pernas vêm de uma caminhada em 3D |
| os braços se mexem aleatoriamente | os braços balançam ao contrário das pernas |
| a câmera na altura dos olhos | a câmera do seu jogo (30° para baixo por padrão) |
| sem sombra | a sombra do próprio corpo 3D, frame a frame |

Então o SpriteCast nunca pede isso a ele. **O 3D faz o movimento; o modelo de imagem só redesenha** cada frame renderizado no visual
da sua ilustração. Depois, cada desenho é encaixado de volta no seu render e comparado com ele: um frame desenhado em outra pose é sinalizado e pode
ser redesenhado, nunca espremido para caber. Os props funcionam do mesmo jeito, com blocos em tamanho real no lugar do rig.

## Feito com SpriteCast

Dois jogos pequenos feitos como exemplo, cada um em mais ou menos um dia, com todas as imagens feitas com o SpriteCast: para mostrar o que você pode construir com ele.

### Rain Girl: pixel art isométrica

<p align="center"><a href="https://sunghwan0112.github.io/rain-girl/"><img src="docs/rain-girl-play.gif" alt="Rain Girl: uma menina de capa de chuva amarela entre árvores, pedras e arbustos em pixel art, com monstros de fogo vermelhos, verdes e roxos e chão em chamas" width="100%"></a></p>

<p align="center"><a href="https://sunghwan0112.github.io/rain-girl/"><b>▶ Jogue no navegador</b></a> &nbsp;·&nbsp; <a href="https://github.com/Sunghwan0112/rain-girl">o código do jogo</a><br>Sem instalar nada e sem conta.</p>

<p align="center"><i>Rain Girl, um pequeno jogo de ação em pixel art: uma menina de capa de chuva amarela apaga monstros de
fogo com a água do guarda-chuva antes que a floresta queime.</i></p>

- **A garota e a floresta:** modelos do Tripo renderizados com a câmera do jogo (2:1, 30° para baixo) e redesenhados como pixel art de 96 px: o andar, os ataques e a água em quatro direções, e sete props de quatro lados cada, todos com a luz do mesmo lado.
- **Os efeitos** são do [PVFX Foundry](https://nerijs.itch.io/pvfx-foundry) (CC0), que vem com o SpriteCast: 253, e `fxpack.py` para ajustar um aos seus sprites.
- Mais - os props, o combo, os efeitos de perto: [como foi feito](docs/guide/rain-girl.md) (em inglês).

### The Castle Wall: um jogo de rolagem lateral

<p align="center"><a href="https://sunghwan0112.github.io/rain-girl-castle-wall/"><img src="docs/castle-wall-play.gif" alt="The Castle Wall: a menina da chuva no portão do castelo com um guarda e uma herborista, um lobo de pedra no adarve, uma nuvem de tempestade sobre uma passarela de madeira, chuva" width="100%"></a></p>

<p align="center"><a href="https://sunghwan0112.github.io/rain-girl-castle-wall/"><b>▶ Jogue no navegador</b></a> &nbsp;·&nbsp; <a href="https://github.com/Sunghwan0112/rain-girl-castle-wall">o código do jogo, e como cada imagem foi feita</a><br>Sem instalar nada e sem conta.</p>

A mesma garota num mundo pintado de rolagem lateral, caçando o que a chuva acordou numa muralha. Todos - a heroína em três visuais conforme sobe de nível, cinco monstros, três moradores - são desenhados no manequim do SpriteCast, sem modelo 3D próprio; o cenário é pintado em 2D. Como: [Um jogo de rolagem lateral](docs/guide/pt-BR/characters.md#um-jogo-de-rolagem-lateral-uma-direção-e-monstros-desenhados-em-2d).

## Os guias

Tudo o que vem depois do resumo, passo a passo:

- **[Personagens: andar, ações, efeitos, sentar, correções à mão](docs/guide/pt-BR/characters.md)** - andar em 8 direções ou de lado, no manequim ou num modelo 3D; animais; monstros desenhados em 2D; ações, efeitos e junções; sentar; correções à mão
- **[Pixel art: personagens, props, luz, vento e chão](docs/guide/pt-BR/pixel-art.md)** - personagens e props em pixel art, cores e paletas, o editor de pixels, luz, sombra e vento do modelo 3D, o chão
- **[Props e cenário, personagens posados, sombras e câmeras](docs/guide/pt-BR/props.md)** - props e cenário, uma sessão, exemplos, primeiro um modelo do Tripo, personagens posados a partir de palavras, sombras que combinam, câmeras
- **[Engines (English)](docs/guide/engines.md)** - Godot, Phaser, Unity, Aseprite; como funciona; problemas; o que envia (em inglês)
- **[Rain Girl](docs/guide/rain-girl.md)** - como o jogo Rain Girl foi feito (em inglês)

## Colocando na sua engine

`export.py <name>/out` (grátis) gera arquivos prontos para **Godot 4, Unity, Phaser 3 e Aseprite**: o corpo, a sombra e o efeito do golpe, tocados pelo nome (`play("walk", "south-east")`). Os objetos vão para Phaser e Godot com sombra, luz, vento e colisão. Ou leia você mesmo os números em `sprite.json` / `character.json`. **[docs/guide/engines.md](docs/guide/engines.md)** (em inglês) - também como funciona passo a passo, soluções para erros comuns e o que é enviado para onde.

## Instalação

Num terminal:
```
claude plugin marketplace add Sunghwan0112/spritecast
claude plugin install spritecast@spritecast
```
ou dentro do Claude Code: `/plugin marketplace add Sunghwan0112/spritecast`, depois `/plugin install spritecast@spritecast`.

**Você também precisa** só de Python 3.9+ e de um navegador (Chrome, ou Edge - todo Windows tem). Na primeira vez, o Claude roda a checagem
de configuração (`doctor.py --fix`): ela cria seu próprio venv em `~/.cache/spritecast/` com os poucos pacotes (cerca de 10 s), deixa o seu Python
em paz, e diz para que serve cada coisa. Nada para instalar à mão.

<details>
<summary><b>Rodando os scripts você mesmo</b></summary>

**Rodando os scripts você mesmo.** O Claude roda para você. Para rodá-los à mão a partir de um clone deste repositório, use o Python que
o `doctor.py` mostra na última linha (`PYTHON=...`); depois de `--fix` ele é `~/.cache/spritecast/venv/bin/python` (Windows:
`%USERPROFILE%\.cache\spritecast\venv\Scripts\python.exe`). Um `python` comum pode não ter os pacotes (`No module named ...`). Os comandos abaixo
o escrevem como `$PYTHON`:
```bash
python3 skills/spritecast/scripts/doctor.py --fix
PYTHON=$(python3 skills/spritecast/scripts/doctor.py | sed -n 's/^PYTHON=//p')
$PYTHON skills/spritecast/scripts/isoprop.py --help
```
No Windows, no PowerShell:
```powershell
python skills/spritecast/scripts/doctor.py --fix
$PYTHON = "$env:USERPROFILE\.cache\spritecast\venv\Scripts\python.exe"
& $PYTHON skills/spritecast/scripts/isoprop.py --help
```
Lá, rode os comandos `$PYTHON ...` abaixo como `& $PYTHON ...`.

</details>

| o quê | para | obrigatório? |
|---|---|---|
| Python 3.9+ | roda os scripts | sim |
| numpy, pillow, scipy | recorte, encaixe, sombras | sim (configurado para você) |
| playwright + Chrome ou Edge | renderiza o guia 3D no seu computador (grátis) | sim (configurado para você; um navegador que você já tem é usado) |
| onnxruntime + um modelo de 224 MB | só personagens: o recorte por IA que mantém sapatos brancos sobre papel branco | personagens (baixado uma vez, sozinho) |
| `OPENAI_API_KEY` | desenho | para desenhar |
| `TRIPO_API_KEY` | um modelo 3D: o de um personagem que anda (com rig e caminhada), ou o de um prop para mais detalhe | para personagens que andam; não para props de blocos, personagens posados nem `creature.py` |

**Teste primeiro, de graça, sem chave:** peça ao Claude para *"testar o SpriteCast"*. Ele renderiza o guia de um dos exemplos no seu computador e
o finaliza com o desenho que veio com o exemplo (`isoprop.py try`), então você vê o caminho todo antes de pagar qualquer coisa.

<details>
<summary><b>Chaves: onde ficam, e a verificação da OpenAI</b></summary>

Chaves: **nas configurações do plugin.** Quando você ativa o SpriteCast, o Claude Code pede por elas (`/plugin` → SpriteCast → configure,
para trocá-las depois): a chave da OpenAI, e a da Tripo se você fizer personagens que andam - da plataforma de API da Tripo, onde os créditos de API são comprados
(75 por personagem, 30 por animal). Elas ficam guardadas no armazenamento de credenciais do seu sistema, mascaradas, e são passadas aos scripts do SpriteCast quando uma sessão começa. Uma chave que já está no seu
ambiente continua funcionando quando as configurações não têm nenhuma:

```bash
export OPENAI_API_KEY=sk-...          # macOS / Linux (add it to ~/.zshrc or ~/.bashrc to keep it)
```
```powershell
setx OPENAI_API_KEY "sk-..."          # Windows (then open a new terminal)
```
No Windows as configurações chegam aos scripts só quando o Claude Code roda seus comandos no Git Bash (o padrão dele quando o Git está instalado); no
PowerShell use o ambiente. Nos dois casos, defina ou troque uma chave antes de iniciar o Claude Code: uma definida com ele rodando só é vista
depois de reiniciar. Sua chave fica no seu computador; ela só é enviada à OpenAI.

A OpenAI pode pedir que você verifique sua organização antes que uma chave possa usar modelos de imagem (platform.openai.com → Settings →
Organization): faça isso uma vez antes do seu primeiro desenho.

</details>

Tudo roda no seu computador, exceto o desenho (OpenAI) e os modelos 3D (Tripo, ou Meshy se você escolher). [O que é enviado para onde e o que é baixado](docs/guide/engines.md#what-it-sends-and-fetches) (em inglês).

## Roadmap

O que está planejado a seguir, mais ou menos nesta ordem (sem datas - muda conforme o feedback):
- **Poses ajustadas a cada assento, e montaria**: uma pose por assento, e personagens em carrinhos e veículos.
- **Objetos que giram**: um veículo que gira suave em vez de pular entre 8 direções.
- **Versões noturnas**: uma máscara do que emite luz (janelas, lâmpadas, neon).
- **Objetos atravessáveis, automáticos**: a peça da frente calculada pelo guia 3D (hoje pintada na página de retoque).
- **Mais coisas para segurar** (uma espada, um cajado) e efeitos sem objeto (um chute, o respingo de um passo).
- **Sprites pequenos**: o design pequeno a partir do normal num passo, e um rosto a 32 px sem retoque.
- **Exportação para engines dos sets de pixel.**

Veja o [CHANGELOG.md](CHANGELOG.md) para o que cada versão mudou.

## Feedback

O feedback decide o que vem a seguir, e o que mudou por causa dele é marcado no changelog.
- **Algo quebrou**: abra uma [issue](https://github.com/Sunghwan0112/spritecast/issues/new/choose) com o formulário de bug - seu SO, a versão do Python,
  o comando e a mensagem são o que mais ajuda.
- **Uma ideia ou um recurso que falta**: o formulário de recurso em [issues](https://github.com/Sunghwan0112/spritecast/issues/new/choose).
- **Mostre o que você fez, ou pergunte como**: [Discussions](https://github.com/Sunghwan0112/spritecast/discussions).

## Observações
- O resultado é seu.
- Deixe marcas reais, logos e personagens de jogos existentes fora das descrições.
- Não use o trabalho de um artista vivo como sua imagem de estilo sem a permissão dele.
- Uma `photo` para a semelhança de um personagem: só de alguém que concordou com isso.
- Props sólidos recebem a sombra 3D dos seus blocos; figuras posadas e coisas `loose`, uma sombra no formato do próprio desenho (veja Sombras);
  personagens que andam, a do próprio corpo 3D.
- Configurações: `SPRITECAST_MODEL` (o padrão é `gpt-image-2.6-sunburst`; com `gpt-image-2.5-sunburst` desenha o modelo anterior) e `SPRITECAST_QUALITY` (`low` | `medium` | `high`).

## Perguntas frequentes
- **Quanto custa?** Veja [quanto custa cada coisa](#cost), perto do começo.
- **De quais chaves eu preciso?** `OPENAI_API_KEY` para desenhar, `TRIPO_API_KEY` para personagens que andam e animais (Meshy opcional). Onde
  ficam, e a verificação da OpenAI: [Chaves](#instalação).
- **Isso não é arte de IA?** Sim: um modelo de imagem faz a pintura; o tamanho, o ângulo da câmera, a
  caminhada e as sombras vêm do 3D ([Por que funciona](#por-que-funciona)). Você pode dar sua própria arte como estilo, ou usar `"draw": false` para que nenhum modelo de imagem desenhe os frames
  de um personagem que anda: os renders 3D são os frames. O turnaround ainda é desenhado, a menos que você traga seu próprio modelo com rig
  ([Pulando o desenho](docs/guide/pt-BR/characters.md#pulando-o-desenho-os-renders-3d-como-frames)).
- **Tenho que desenhar o pixel art quadro a quadro?** Não. O modelo de imagem desenha a partir dos renders 3D e a limpeza é automática; quantos quadros vão numa folha também é calculado pelo tamanho dos renders. O que sobra são alguns pixels por quadro no [editor de pixels](docs/guide/pt-BR/pixel-art.md#pixel-art-tamanho-de-fliperama).
- **O que ele não faz?** Personagens que andam começam de uma ilustração de frente, em pé e reto. Pixel art funciona em 96 px, e em 64 px para um personagem
  projetado pequeno; um conjunto de 32 px é feito a partir do de 64, com rostos mais grosseiros
  ([Roadmap](#roadmap)). Imagens únicas posadas (acenar, apontar, segurar...) precisam só de uma descrição. Coisas grandes e planas como tapetes ficam melhores desenhadas top-down e inclinadas sobre o chão
  ([dicas](skills/spritecast/reference/tips.md)). Olhe os resultados você mesmo: a checagem de contorno não percebe uma cabeça virada para o lado errado.
- **Qual engine?** Qualquer uma que aceite PNGs: você recebe o sprite, sua sombra e a âncora em JSON. Veja
  [Colocando na sua engine](#colocando-na-sua-engine) para Phaser, Godot e Unity.

## Licença
MIT - o código e os exemplos (imagens, strips e o modelo com rig da garota da chuva, igualmente). O three.js (incluído em `skills/spritecast/scripts/vendor/three`) é MIT, © autores do three.js. Os efeitos em `skills/spritecast/effects/pvfx` são o PVFX Foundry da Pixel VFX Studio, CC0 1.0 (o LICENSE.txt dele ali). Os movimentos em `skills/spritecast/motions` são CC0 1.0: a Universal Animation Library 1 e 2 (Standard) da Quaternius, e o RobotExpressive de Tomás Laulhé (convertido por Don McCurdy para o three.js) - a licença e o readme estão lá. As imagens dos efeitos suaves em `skills/spritecast/effects/smooth` são do Particle Pack da Kenney (kenney.nl), CC0 1.0 (License-Kenney.txt lá); as faixas de corte foram feitas aqui. A pistola em `skills/spritecast/props` foi feita com o Tripo a partir de palavras e é MIT como o resto.
