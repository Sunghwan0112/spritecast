# Props e cenário, personagens posados, sombras e câmeras

[← voltar ao README](../../../README.pt-BR.md)

## Props e cenário

![guia → sprite](../../../docs/showcase.png)

Peça a um modelo de imagem "uma poltrona isométrica" e você recebe uma imagem bonita num ângulo um pouco errado. Peça de novo e recebe um
ângulo errado diferente e um tamanho diferente. Coloque dez delas num mesmo chão e nada se alinha.

O SpriteCast dá ao modelo um guia difícil de interpretar errado (e quando ele interpreta errado, você fica sabendo):
1. O Claude monta o objeto a partir de blocos simples no seu **tamanho real em metros**.
2. Os blocos são renderizados com a **câmera exata** do seu jogo.
3. O modelo de imagem só redesenha esse guia no seu **estilo de arte**.
4. O desenho é recortado e **encaixado na caixa do guia**, então o tamanho e a área ocupada no chão são os do guia; um desenho cujo contorno
   não segue o guia é sinalizado, não forçado. Ele também ganha uma sombra embutida e um ponto de âncora para sua engine.

Os props saem pintados (o visual `cozy`: sombreamento suave, contornos finos), ou no estilo de uma imagem sua.

## Como é uma sessão

![como é uma sessão](../../../docs/session.png)

Você descreve o prop. O Claude pergunta só o que falta: o tamanho, a direção, a visão do seu jogo, o seu estilo. Ele renderiza o
guia de graça e mostra para você. Ele diz o custo e espera o seu OK. Aí você recebe `sprite.png`, `shadow.png` e
`sprite.json`.

## Exemplos

Todos em [`examples/`](../../../examples), cada um com seu spec e os arquivos que gerou (os desenhos brutos em WebP, para manter o repositório pequeno).

| | | |
|---|---|---|
| ![](../../../examples/reading_armchair/preview.png) | ![](../../../examples/potted_monstera/preview.png) | ![](../../../examples/arcade_cabinet/preview.png) |
| `reading_armchair`: 9 blocos: assento, encosto, braços, pernas | `potted_monstera`: um vaso, e a planta dada como um único volume | `arcade_cabinet`: a frente virada para baixo e para a esquerda |

<details><summary>quatro direções e uma vista top-down</summary>

![quatro direções e uma vista top-down](../../../docs/views.png)

</details>
`armchair_four_ways`: `views: [0, 90, 180, 270]`. As vistas seguintes são desenhadas com a primeira como referência, então continua sendo a mesma
poltrona. `arcade_cabinet_topdown`: `camera: "topdown"`. `reading_armchair_tripo`: a mesma poltrona a partir de um modelo da Tripo (abaixo).

Os modelos 3D dos exemplos (`reading_armchair_tripo`, e as malhas e rigs dos personagens que andam) foram gerados com a API da [Tripo](https://www.tripo3d.ai).

## Mais detalhes: primeiro um modelo 3D (Tripo)

<details><summary>blocos vs um modelo da Tripo como guia</summary>

![blocos vs um modelo da Tripo como guia](../../../docs/tripo.png)

</details>

Blocos bastam quando o que importa é onde as coisas ficam e qual o tamanho delas. Para mais detalhes (braços curvos, pernas afuniladas, botões,
entalhes), deixe a [Tripo](https://www.tripo3d.ai) fazer primeiro um modelo 3D de verdade a partir da descrição. Ele é feito com a altura que os blocos dizem e
mantém suas próprias proporções (a área que ele passa a ocupar no chão é escrita no `sprite.json`; `"shape": "box"` o comprime para a caixa dos blocos
em vez disso), e vira o guia. O modelo de imagem então desenha sobre uma forma real, e a sombra
3D é a do próprio modelo.

```
$PYTHON skills/spritecast/scripts/isoprop.py model  armchair.json --yes   # Tripo text-to-model (~20-40 Tripo credits, ~2 min); the spec now uses it
$PYTHON skills/spritecast/scripts/isoprop.py yaws   armchair.json         # free: the model turned four ways; set "model": {"yaw": ...} to the right one
$PYTHON skills/spritecast/scripts/isoprop.py render armchair.json         # then draw, finish as usual
```
Precisa de `TRIPO_API_KEY`. Os blocos ficam no spec como `blocks_draft`.

## Personagens posados (a partir de uma descrição)

<details><summary>um guia de manequim e dois personagens em quatro direções</summary>

![um guia de manequim e dois personagens em quatro direções](../../../docs/characters.png)

</details>

Um NPC que só fica parado não precisa de ilustração nem de rig: ele funciona como um prop. O Claude posiciona um manequim liso na altura real da pessoa e o renderiza em cada direção (4 ou
8). O modelo de imagem o veste como você descrever. A primeira direção é desenhada primeiro e as outras seguem ela, para continuar sendo a mesma pessoa.

```json
{ "name": "barista",
  "character": { "body": "woman", "height": 1.63, "build": "slim", "directions": ["south-east", "south-west", "north-east", "north-west"] },
  "description": "a cheerful young café barista: a short dark-brown bob, a cream cable-knit sweater under a forest-green apron, ..." }
```

`"body"` é o manequim liso que é posto na pose: `"man"`, `"woman"` ou `"child"` - três figuras carecas que vêm com o SpriteCast. (Antes da 0.29 era uma figura de blocos; os dois personagens acima foram desenhados sobre ela.)

A âncora fica entre os pés. Cerca de $0.08 para a primeira direção e $0.09 para cada uma das outras.

<details>
<summary><b>Poses, seus próprios ângulos, e redesenhar uma direção</b></summary>

**Poses.** O manequim tem articulações. `"pose"` é uma de `stand` (padrão), `wave`, `point`, `hold` (mãos juntas na frente: uma xícara,
uma bandeja, um livro), `arms-crossed` ou `walk` (no meio da passada). Descreva o que combina com ela ("acenando", "segurando uma xícara de café"). Ou dê os ângulos você mesmo, e o Claude pode ajustá-los
para você ("levante mais o braço") e conferi-los no render grátis:

```json
"pose": { "base": "stand", "arm": { "left": [[150, 10], [170, 10]], "right": [[150, 10], [170, 10]] } }
```
Cada membro tem duas partes, superior e inferior (`[out, forward]` em graus cada): girado para o seu lado, depois balançado para a frente. `left` e
`right` são os da própria figura.

Dá para virar uma palma (`"palm": {"left": "front"}` - a mão aberta de um aceno fica virada para a frente). E um braço não atravessa o corpo nem o outro braço: depois de posta a pose, o que se sobrepõe é empurrado para fora, assim os braços cruzados ficam um sobre o outro.

![seis poses no manequim de homem, de mulher e de criança: em pé, acenar, apontar, segurar, braços cruzados, andar](../../../docs/mannequin-poses.png)

![um menino da vila acenando: o guia do manequim de criança e o sprite pronto, de frente e de costas](../../../docs/mannequin-figure.png)

**Imagens únicas.** Essas figuras posadas são uma imagem por direção; para uma caminhada, veja [Personagens que andam](characters.md#personagens-que-andam).
Olhe cada direção você mesmo (a checagem de contorno não percebe uma cabeça virada para o lado errado); redesenhe uma com
`draw <spec> --yes --again --only north-west`.

</details>

## Sombras que combinam com o desenho

A sombra do guia 3D é certa para coisas sólidas como móveis. Mas um desenho tem coisas que os blocos não têm: cabelo, o capuz de um casaco,
folhas transbordando de um vaso.

<details>
<summary><b>Como a sombra é calculada</b></summary>

Então o SpriteCast também renderiza um **mapa de altura** do guia: a que altura do chão cada pixel está. Um ponto a h metros de altura projeta sua
sombra a um passo fixo na tela (h vezes o deslocamento da luz), seja qual for sua profundidade. Então cada pixel do desenho pega a altura do
guia embaixo dele, ou do pixel de guia mais próximo para cabelo ou folhas que passam do guia, e é movido por esse passo.

O formato é o do desenho. Onde ela começa é o do modelo 3D: cada pé começa sua própria sombra, e a sombra de um vaso começa na
base. Só o que toca o chão precisa ser exato. Mais para cima (de 10 % a 35 % da altura do objeto) a altura passa suavemente para uma
altura suave lida da tela, então cabelo, chapéus e folhas projetam uma sombra natural em vez das bordas duras do guia. Onde ele está apoiado
(o guia até 12 cm: sapatos, a base de um vaso) a própria sombra 3D do guia é somada, então a sombra encontra o objeto como uma real
encontraria: do lado oposto à luz, nunca na frente dele. Figuras posadas e coisas `loose` recebem isso; props sólidos mantêm a sombra
3D, e personagens que andam projetam a do próprio corpo 3D (acima). Escolha com `"shadow": "drawn" | "guide"`.

</details>

<details><summary>sombras a partir dos blocos e a partir do desenho</summary>

![sombras a partir dos blocos e a partir do desenho](../../../docs/shadows.png)

</details>

**A sombra de um personagem andando é a luz como ela cai** (desde 0.20): o corpo 3D na pose é pressionado contra o chão em 16 direções do disco do sol
e 48 do céu, e soma-se o que cada uma esconde: a mesma conta da [sombra assada de um objeto](pixel-art.md#light-shadow-wind). Por isso ela é
profunda onde os pés pisam e sob o corpo e pálida na borda distante, e muda com a pose de cada quadro. As tiras são mostradas com o
`shadow_alpha` do character.json (0,56); os sets em pixel art a recebem em cinco degraus. `"shadow": "flat"` no spec mantém a forma dura de antes.

<details><summary>a menina da capa de chuva andando, correndo e pulando sobre a sombra</summary>

![a menina da capa de chuva andando, correndo e pulando sobre a sombra: à esquerda, como era, uma forma dura de uma só intensidade; à direita, como a luz cai, profunda sob os pés e suave e pálida na borda](../../../docs/character-shadow.png)

</details>

## Câmeras

Isométrico 2:1 (padrão, 30° para baixo), isométrico verdadeiro, 3/4 de cima, frontal, ou `{"pitch": 40, "yaw": 30}` para o seu ângulo - [a tabela](../../../docs/guide/pt-BR/props.md#câmeras) (em inglês).
