# Personagens: andar, ações, efeitos, sentar, correções à mão

[← voltar ao README](../../../README.pt-BR.md)

## Personagens que andam

Há dois jeitos de fazer uma caminhada: **sobre o manequim 3D do SpriteCast** - sem fazer um modelo 3D da personagem, uns $0.75 por 8
direções ([abaixo](#manequim-um-andar-sobre-o-manequim-3d-do-spritecast)) - ou **com o próprio modelo 3D** feito no Tripo, uns $3: o que precisa uma personagem que vai segurar uma arma e
atacar. Também é o caminho para uma personagem fotorrealista, ou quando precisão e imersão importam: o mesmo corpo, proporções e roupas em toda direção e frame, sem altura ou rosto oscilando entre frames. Visto de lado, o manequim raramente tem esses problemas, e até um personagem principal provavelmente fica bem; para uma vista isométrica, use o Tripo.

![uma ilustração → 3D → frames desenhados → uma caminhada em 8 direções](../../../docs/character.pt-BR.png)

![A mesma estudante dos dois jeitos: em vista isométrica o manequim (em cima) é mais vistoso mas menos uniforme: a saia e o corpo mudam entre direções e a figura pode dar trancos entre frames; sobre o modelo do Tripo (embaixo) todas as direções e frames seguem um só corpo](../../../docs/mannequin-vs-tripo.gif)

Dê a ele uma ilustração de um personagem (de frente, em pé e reto, sem pose) e você recebe uma caminhada em 8 direções (8 frames cada) e 8 poses paradas, no visual
dessa ilustração. O movimento vem do 3D ([por quê](../../../README.pt-BR.md#por-que-funciona)):
1. Um turnaround é desenhado a partir da ilustração.
2. A [Tripo](https://www.tripo3d.ai) faz o modelo 3D a partir dele, coloca o rig e dá a ele uma caminhada e um idle.
3. A caminhada é renderizada com a câmera do jogo (grátis), cada frame com a sombra do próprio corpo 3D, achatada no chão
   na direção da luz.
4. O modelo de imagem desenha por cima dos renders, 4 frames por chamada. A frente é desenhada primeiro e todas as outras direções seguem ela, para
   continuar sendo a mesma pessoa.
5. Cada frame é encaixado de volta no seu render, os tamanhos da cabeça são estabilizados e as bordas limpas. Você recebe strips, uma sombra por frame
   (os pés tocam nela, um pé levantado projeta a sua própria) e uma âncora.

```
$PYTHON skills/spritecast/scripts/charpipe.py turnaround hero.json --yes   # then 3d (model, rig, renders) and draw (then finish, preview by themselves)
```
As oito direções são desenhadas por padrão. Um design que é igual dos dois lados pode usar `"mirror": true` para espelhar as direções oeste
a partir das leste (cada uma mantendo sua própria sombra): cerca de $0.66 a menos, ~$1.4 de desenho em vez de $2.1.
Ou `"facings": 4`: só as quatro diagonais (sudeste, sudoeste, nordeste, noroeste), mais ou menos metade do desenho (uma caminhada: ~$1 em vez de ~$2; em pixel art ~$0.7 em vez de ~$1.35) - ou `"facings": "cardinal"`: só sul, leste, norte e oeste, para um jogo que se move para cima, para baixo e para os lados. Nos dois casos o personagem continua andando nas oito direções: o personagem exportado mostra a direção desenhada mais próxima em qualquer uma das oito e a mantém, então andar reto de lado não pisca.

Com seu próprio GLB com rig (`"rig_glb"`), pule direto para `render`. Quanto custa um personagem: [a tabela lá em cima](../../../README.pt-BR.md#cost).

Mais opções (várias roupas, o vídeo de prévia, Meshy, a personagem de exemplo com o esqueleto): [docs/guide/pt-BR/characters.md](../../../docs/guide/pt-BR/characters.md#personagens-que-andam) (em inglês).

### Manequim: um andar sobre o manequim 3D do SpriteCast

![um guarda do castelo andando em 8 direções visto de cima, cada uma ao lado do manequim liso sobre cujo andar ele foi desenhado, cada um com sua sombra](../../../docs/mannequin-walk.gif)

O SpriteCast vem com manequins 3D lisos: um homem, uma mulher, uma criança e um cachorro, e desde a 0.37 muitos outros corpos ([as 20 pessoas](../../../README.pt-BR.md#o-que-você-pode-fazer)), carecas e cinza, com o braço direito (no cachorro, a pata
dianteira direita) em vermelho e a perna direita em amarelo, o braço esquerdo em azul e a perna esquerda em verde. O `creature.py` renderiza andando, com a câmera do jogo, aquele que a sua descrição nomeia (grátis), e o
modelo de imagem desenha a sua personagem sobre as poses dele: um design e depois uma imagem por direção. Sem fazer um modelo 3D da
personagem: uma caminhada em 8 direções sai por uns $0.54. Uma pessoa vista de cima é desenhada primeiro como um turnaround - de frente, de lado e de costas
sobre o manequim em pé - e cada direção a partir da vista mais próxima: uns $0.75 (dê a imagem dela de frente, se tiver).

```
$PYTHON skills/spritecast/scripts/creature.py mannequin guard.json   # grátis: o manequim andando, um guia por direção; depois design e walk (primeiro uma direção: --only south-east)
```
- `"view": "above"`: 8 direções (ou 4) vistas de cima, para um jogo isométrico ou top-down. `"view": "side"` (o padrão): uma direção
  para um jogo de rolagem lateral ([abaixo](#um-jogo-de-rolagem-lateral-uma-direção-e-monstros-desenhados-em-2d)).
- Pixel art: não no manequim - faça o modelo 3D próprio da personagem no Tripo (abaixo).
- O guarda acima foi desenhado a partir de um único design visto de lado: o mesmo homem nas oito direções - a capa, as fivelas e as
  chaves -, as do norte de costas. Cada quadro vem com uma âncora (o chão sob ele) e quanto um passo o leva, para os pés não deslizarem - e a sua **sombra**: a sombra 3D do próprio manequim, renderizada
  com um sol maior (4,5°) para ser nítida nos pés e se abrir suave mais longe - a capa e o cabelo, que o manequim careca não tem, ficam dentro dessa suavidade. Ela é suave porque a forma
  da personagem não é a do manequim; para uma sombra mais nítida que siga a personagem exatamente, faça o modelo 3D próprio dela no Tripo desde
  o começo - embora não tenhamos certeza de que uma sombra importe tanto.
- **O tamanho do sol** (`"sun_disc"`, o raio em graus, **4,5° por padrão**): se a silhueta da personagem se parece com a do manequim (roupa justa, cabelo curto), um sol
  menor basta - `"sun_disc": 2`, ou o 0,27 do sol real - e a sombra fica mais nítida. Abaixo, a mesma sombra em quatro tamanhos: em cima
  a do manequim, embaixo o guarda de capa - a 0,27° a sombra é a do manequim careca; a 4,5° (o padrão) a capa fica dentro dela.

  ![a sombra do mesmo quadro da caminhada com um sol de 0,27, 2, 4,5 e 8 graus de raio: em cima sob o manequim, embaixo sob o guarda de capa - a sombra nítida do sol pequeno é a do manequim careca, a de 4,5 graus é suave o bastante para conter a capa](../../../docs/shadow-sun-sizes.png)

**Quando fazer o próprio modelo 3D: pixel art.** O manequim é para sprites pintados - de lado ou de cima, uma arma na mão, ataques dos
movimentos gratuitos incluídos. Para pixel art, de lado ou de cima, faça o modelo 3D próprio da personagem no Tripo ([acima](#personagens-que-andam)) e desenhe com
`pixelart.py` - o nosso jogo [Rain Girl](https://sunghwan0112.github.io/rain-girl/) foi feito exatamente assim. Reduzido a pixels de sprite,
o manequim deixa ao modelo de imagem pouco demais para seguir: o que ele segura vira uma linha de um pixel (num teste o 3D levantava o
guarda-chuva para a frente e três quadros de oito o desenharam pendurado), e as pernas de uma caminhada saíram erradas.

<details><summary>pixel art feito sobre o modelo 3D próprio da personagem: Rain Girl com o guarda-chuva em quatro direções</summary>

![Rain Girl andando em pixel art em quatro direções vistas de cima, com o guarda-chuva na mão e a sombra do próprio modelo 3D - desenhada sobre o modelo dela do Tripo, como no jogo](../../../docs/pixel-iso-tripo.gif)

</details>

### Animais de quatro patas

O rig da Tripo para animais de quatro patas anda mal (sem coluna, os ombros pendurados no pescoço), então um animal não recebe rig comprado.
Com `"kind": "animal"` basta o modelo 3D sozinho (Tripo, ~30 créditos): o esqueleto é encontrado a partir da malha (as patas, as
costas, a cabeça, a cauda e para que lado ele está virado), ele anda com o passo de um gato ou de um cachorro, e recebe o mesmo desenho, encaixe e
sombras 3D que uma pessoa.

O turnaround é desenhado com o animal sobre as quatro patas, cada pata separada das outras, a cauda para trás; roupas só justas (um colete de tricô, não uma
capa ou um cachecol - tudo o que fica pendurado se move com a pata mais próxima). Confira os renders antes de desenhar: quatro patas, a cabeça para a frente, a cauda
para trás. Se o modelo da Tripo ganhar uma pata a mais, gere de novo ou use a Meshy (`"modeler": "meshy"`).

<details><summary>um gato laranja rajado com capa de chuva amarela andando em 8 direções</summary>

![um gato laranja rajado com capa de chuva amarela andando em 8 direções](../../../docs/animal-walk.gif)

</details>

O gato está em [`examples/tabby_cat`](../../../examples/tabby_cat): um gato laranja rajado com uma capinha de chuva amarela (a da garota), o design dele,
o turnaround, o spec, as strips, as sombras e a folha - 30 créditos Tripo e cerca de $2.5 de desenho, contando redesenhos e tentativas de design. Seus
frames se encaixam nos renders com 0.76-0.97 (nordeste e noroeste misturados frame a frame com `"mix"`, veja reference/character.md).

### Um jogo de rolagem lateral: uma direção, e monstros desenhados em 2D

Para um jogo de plataforma ou um RPG visto de lado, `"view": "side"` põe a câmera na altura dos olhos, bem de lado. UMA direção é
desenhada - andando para a direita - e a outra é o espelho dela: um andar e a vista parada são 3 folhas (~$0.33), onde oito direções
pedem 18. Por padrão o corpo fica virado 45° para quem olha, assim os dois olhos aparecem e um golpe que cruza o corpo não fica escondido
atrás dele (`"turn": 0` para um perfil estrito). As ações funcionam como antes: um corte com a sua água, um pulo (`"air"`), uma escada subida de costas
(`"face": "away"`).

**Monstros, animais e moradores da vila não precisam de um modelo 3D cada um.** `creature.py` desenha um design com a cara de uma
imagem do seu jogo, e depois o andar dele sobre as poses de um **manequim** liso que vem com o SpriteCast - um cachorro cinza, ou
um homem, uma mulher ou uma criança carecas, com os membros de perto em vermelho e amarelo e os de longe em azul e verde - e qualquer outra coisa que
ele faça (levar um golpe, se desfazer, um pulo) como uma folha de quatro momentos ditos em palavras. Cerca de $0.06 por imagem.

- **Uma criatura de quatro patas.** Primeiro o manequim do cachorro é esticado até o comprimento de perna, a altura do corpo e o
  pescoço do próprio design (grátis). Desenhados no cachorro como ele era, um javali e um cervo saíram com pernas de cachorro;
  ajustado, cada um manteve o seu porte. Os 8 quadros de um lobo de pedra saíram a menos de 3 px do lugar do manequim.
- **Uma pessoa.** O design é desenhado em pé como o manequim está, e depois andando sobre as poses dele. Um guarda de capa e uma
  herborista de saia mantiveram fivelas, chaves e trança nos 8 quadros.
- **O pixel art** não é desenhado no manequim: faça o modelo 3D próprio da personagem no Tripo ([por quê](#manequim-um-andar-sobre-o-manequim-3d-do-spritecast)).
- **No jogo** o quadro do andar é lido da distância percorrida (`step` px por passo inteiro), assim patas e pés não escorregam.

<details><summary>um javali e um cervo: o design, o andar desenhado no cachorro como ele era, e no cachorro com as proporções deles</summary>

![um javali e um cervo: o design, o andar desenhado no cachorro como ele era (pernas de cachorro), e no cachorro com as proporções deles](../../../docs/creature-fit.png)

![um lobo de pedra, um javali e um cervo andando, cada um no seu passo](../../../docs/creature-walk.gif)

![um manequim careca de homem e outro de mulher andando, e um guarda de capa e uma herborista desenhados sobre as poses deles](../../../docs/people-mannequin.png)

</details>

O que se apoia com as pernas para os lados já tem manequim: um lagarto (`"mannequin": "lizard"`, ajustado ao comprimento de perna e à
altura do corpo do design, como o cachorro). As oito pernas de uma aranha, ainda não.

**Um manequim ou o próprio modelo 3D?** Como para qualquer personagem: [quando fazer o próprio modelo 3D](#manequim-um-andar-sobre-o-manequim-3d-do-spritecast).
Detalhes: [reference/creature.md](../../../skills/spritecast/reference/creature.md).

**O cenário visto de lado também é desenhado sobre um modelo 3D.** A muralha atrás deles é um prop: um modelo Tripo feito a partir
de palavras, renderizado de lado, na altura dos olhos (`"camera": {"pitch": 6, "yaw": 90}`), e iluminado, e depois desenhado por
cima. Desenhada sobre blocos cinza vistos de 12° acima, os topos dela viraram pisos largos - vistos de cima ao lado de personagens
vistos de lado; sobre blocos cinza a 6° ela saiu achatada (um guia sem luz não dá ao modelo de imagem nada com que modelar a pedra).
A partir do próprio modelo iluminado, ela tem as mísulas, os lados dos merlões e as sombras deles.

### Mais ações: correr, pular, golpear

Além da caminhada, um personagem pode correr, pular ou brandir alguma coisa. Liste no spec, `"actions": ["run", "jump", {"name": "slash",
"hold": "umbrella"}]`: o rig recebe essas animações da Tripo (cerca de 10 créditos cada; run, jump, slash, shoot, dive, climb, fall,
hurt e turn estão disponíveis), e cada uma é renderizada, desenhada e finalizada em 8 direções como a caminhada, em suas próprias strips com uma sombra por
frame. Um golpe precisa de algo na mão: `"hold"` monta o objeto a partir de formas simples e o coloca na mão, então ele se move em
todo frame (por enquanto um guarda-chuva, uma pistola ou uma pistola d'água; a mão direita, ou `"hand": "left"`). Com seu próprio modelo com rig, qualquer clipe dele pode ser uma ação. Um objeto segurado é descrito ao
modelo de imagem parte por parte - com mais cuidado a ponta que fica na mão (o cabo, o primeiro trecho da haste), que é pequena e fica contra
o corpo, e é onde ele chuta, se não for assim.

**Qual usar: Tripo para poupar tempo, os movimentos incluídos quando o resultado importa.** A Tripo dá os movimentos num passo, sem baixar nada, e andar, correr ou pular (de mãos vazias) saem bem com ela. Quando o resultado importa mais que o tempo, use os movimentos gratuitos que vêm com o SpriteCast (`skills/spritecast/motions`: Universal Animation Library 1 e 2 da Quaternius, CC0 - 86 movimentos: caminhadas, corridas, poses paradas, ataques de espada e de pistola, rolamentos, acenos e mais), sobretudo para ataques: parecem mais naturais, e os ataques de espada começam e terminam na mesma guarda, então se encadeiam em combos (`compose.py`, `motion.py link`). `addclip.py hero.json quaternius/UAL1_Standard.glb#Sword_Attack slash` passa um para o esqueleto do personagem, de graça. Um clipe seu (FBX, GLB ou BVH) é passado do mesmo jeito.

![a garota da chuva correndo, pulando e golpeando com o guarda-chuva - o golpe visto de lado](../../../docs/actions.gif)

**A maior parte sai de primeira.** A caminhada, a corrida e o pulo da garota da chuva se encaixam nos renders 3D com 0.78 ou mais em todo frame, todos
desenhados uma vez só. O golpe com guarda-chuva é mais difícil (uma coisa fina que gira em volta do corpo): uma arma desenhada no lugar errado é redesenhada
sozinha, e o que sobra se encaixa um pouco mais solto onde ela se curva muito - uma pose desenhada um pouco mais ereta, que fica bem em movimento.
Esses frames são listados para você olhar; mantenha ou redesenhe.

**Algo carregado o tempo todo, em qualquer mão** (vocês pediram). Coloque `"hold"` no próprio spec em vez de numa ação -
`"hold": {"kind": "watergun", "hand": "left"}` - e o personagem fica com o objeto durante a caminhada, as poses paradas e todas as ações.
Abaixo, uma pistola d'água na mão esquerda: o guia 3D em cima, os frames desenhados embaixo.

<details><summary>uma pistola d'água carregada na mão esquerda</summary>

![uma pistola d'água carregada na mão esquerda: andando para oeste, andando para leste e correndo, o guia 3D acima dos frames desenhados](../../../docs/carry-left-hand.pt-BR.gif)

</details>

- **Ele fica naquela mão.** Um personagem com algo numa mão não é igual dos dois lados, então nenhum frame é feito
  espelhando outro - espelhado, o objeto trocaria de mão. (`"mirror": "never"` pede o mesmo para qualquer personagem que não seja
  simétrico: um tapa-olho, uma manga só.) Cada folha é informada de qual mão e onde o render tem o objeto, e depois cada
  frame é comparado com seu render: dos 24 frames acima, um foi apontado para você olhar.
- **A mão fecha no cabo.** Os dedos de um rig ficam esticados, e um desenho por cima disso tem uma mão aberta ao lado de uma arma
  flutuando. Então o guia dobra a própria mão que segura: o cabo entra no punho, os quatro dedos dão a volta por um lado dele e
  o polegar pelo outro, cada dedo dobrado só até encostar. Um cabo grosso ganha uma mão mais solta; um grosso demais para a
  mão envolver fica mais fino.
- **Olhe a mão antes de desenhar qualquer coisa.** Num frame a empunhadura são poucos pixels, então a etapa grátis `render` também salva a mão
  de todos os lados, de perto (`render/hand-walk.png`), e mostra quão longe cada ponta de dedo está do cabo. Corrija ali, sem custo.
- Um objeto que já faz parte do seu próprio modelo com rig: `"hold": {"in_model": true, "words": "In the LEFT hand: a black pistol."}`.

O exemplo acima custou cerca de $0.7 para desenhar (8 folhas: a caminhada de três lados e a corrida de um).

<details>
<summary><b>Outros tamanhos: 512, 64 e 32 px a partir dos mesmos desenhos</b></summary>

**Qualquer tamanho que você precisar** (vocês pediram): os frames saem com 256 px de altura, e `charpipe.py pack CHAR.json --px 64` faz outro conjunto em
qualquer altura a partir dos mesmos desenhos - maior que 256 também fica nítido, os frames são guardados no nível de detalhe dos próprios desenhos - strips, sombras e `character.json` nesse tamanho, em `out-64px/`, com
nada redesenhado e `out/` deixado como está (`"frame_px"` no spec define o padrão). Abaixo, 512, 256 (o padrão), 64 e 32 px de altura, cada um mostrado no mesmo tamanho (ampliado pixel a pixel). Em 64 o cabelo, a capa de chuva,
as botas e o guarda-chuva são todos legíveis; em 32 a pose e as cores se mantêm, mas o rosto quase some - um redimensionamento simples, nada feito para esse tamanho
ainda (veja o [Roadmap](../../../README.pt-BR.md#roadmap)).

![a corrida, o pulo e o golpe com 512, 256 (padrão), 64 e 32 px de altura, mostrados no mesmo tamanho](../../../docs/actions-small.gif)

</details>

### Efeitos no golpe: água, fogo, folhas

Um golpe pode deixar algo no ar. Adicione `"trail"` à ação - `{"name": "slash", "hold": "umbrella", "trail": "water"}` - e
você recebe o efeito como um sprite próprio, sobreposto ao corpo. **É grátis e nada é desenhado de novo**: o rig 3D sabe onde está a
ponta do guarda-chuva em cada momento, então o efeito é calculado a partir dessa trajetória. Um golpe que você já tem ganha um sem mexer nos
frames dele.

<details><summary>o golpe com guarda-chuva da garota da chuva com oito efeitos</summary>

![o golpe com guarda-chuva da garota da chuva com oito efeitos: plain, wind, water, fire, leaves, petals, snow, sparkle](../../../docs/effects.gif)

</details>

- **Ele segue o movimento real.** Um modelo de imagem a quem se pede um golpe inventa um arco e o repete; um efeito pronto é uma forma colada
  em todo golpe. Aqui a faixa e os pedaços saem da trajetória que o guarda-chuva deste personagem faz nesta ação, vista de cada uma
  das 8 direções, e o corpo e o guarda-chuva escondem a parte que passa atrás deles. Mude o movimento e o efeito muda.
- **Onze visuais**: `plain`, `wind`, `water`, `fire`, `drops`, `flames`, `leaves`, `greenleaves`, `petals`, `snow`, `sparkle`. Cores,
  quantidades e velocidades podem ser alteradas, um visual novo é mais uma entrada num arquivo, e você pode dar suas próprias imagenzinhas para serem
  espalhadas (`"image": "mine.png"`).
- **Os pedaços continuam voando de frame para frame.** Uma folha é solta uma vez, é levada um pouco pelo golpe, gira, balança e pousa no
  chão - a mesma folha em todo frame, não um espalhamento novo a cada vez.
- **Água e fogo se movem como um corpo só** (vocês pediram). A água sai como uma lâmina, se estica em fios, se quebra em gotas e deixa
  névoa; a chama é branco-amarelada no centro, laranja, depois uma borda vermelha que escurece conforme esfria, com cinzas subindo.
- **A água parece água.** Água fina é clara e transparente, água funda mais escura, com uma borda brilhante e um reflexo da
  mesma luz do personagem; gotas rápidas são desenhadas alongadas na direção em que vão, e algumas estouram no chão num anel e num respingo.
- **Só o golpe em si.** Nada sai enquanto o guarda-chuva está sendo erguido: o trecho rápido do movimento é encontrado sozinho.
- **Mais frames que o corpo.** O corpo é desenhado 8 vezes, mas a água tem 24 frames de efeito (três para cada) e o fogo 16 (dois), tocados
  mais rápido por cima - com 8, a lâmina estava inteira num frame e já em gotas no seguinte. Eles ficam em volta de cada
  frame do corpo (um terço antes, nele, um terço depois), então a água acompanha o guarda-chuva desenhado em vez de ir na frente.
- **Também em pixel art**, no tamanho do sprite: coisas sólidas mantêm bordas duras, a névoa continua transparente.

![O combo de dois golpes da menina da chuva em pixel art de 96 px, com água e com fogo: o rastro do golpe e os anéis do pacote de efeitos (fxpack --set water-swing, fire-swing)](../../../docs/combo-water-fire.gif)

Um combo em pixel art - o corte para baixo e o revés giratório da Rain Girl em quatro direções, com a água e o anel do revés (`motion.py`, `fxpack.py`):

![O combo da Rain Girl em pixel art em quatro direções: o corte para baixo e depois o revés giratório com a espiral de água, um anel em volta dela e outro no chão](../../../docs/combo-pixel.gif)

**Sinceramente:** estes são calculados, não pintados, então são limpos em vez de desenhados à mão. A trajetória
é a do objeto segurado, então uma ação precisa de algo na mão. Feito e conferido só no golpe com guarda-chuva.

### Juntando duas animações: entrando no golpe e saindo dele

Uma caminhada não termina na primeira pose de um ataque, e um ataque não termina na da caminhada: tocados um depois do outro, o corpo pula.
O rig 3D faz os frames intermediários (vocês pediram): `{"name": "ready", "between": ["walk", "slash"], "frames": 3}` e
`{"name": "recover", "between": ["slash:end", "walk"], "frames": 4}`. Abaixo, tudo desenhado: ela anda com o guarda-chuva, desce para
a postura (3 frames do rig), golpeia com o efeito de água, volta a subir (mais 4) e segue andando.

<details><summary>a garota da chuva andando com o guarda-chuva, descendo para uma postur…</summary>

![a garota da chuva andando com o guarda-chuva, descendo para uma postura, brandindo-o com um respingo de água e névoa, voltando a subir e seguindo andando](../../../docs/loop-2d.gif)

</details>

- **Como.** O rig toca as duas animações ao mesmo tempo, cada uma parada num momento, e vai de uma para a outra, suavizando a entrada e
  a saída. `"slash:end"` começa da última pose de um ataque em vez da primeira.
- **Grátis para renderizar, desenhado como qualquer ação** - uma folha para três ou quatro frames, cerca de $0.08.
- **Veja tudo junto**: `charpipe.py loop hero.json --only walk,ready,slash,recover --facing south-east` (grátis) faz um GIF como o
  de cima a partir dos frames finalizados, para que um frame que pula seja visto antes de qualquer coisa ser desenhada de novo. Um conjunto
  em pixel art também pode ser corrigido assim, com todos os frames em sequência no [editor de pixel](pixel-art.md#pixel-art-tamanho-de-fliperama) (`--join`).
- **Um frame errado? Desenhe só ele.** `charpipe.py frame hero.json --only slash --facing south-east --frame 5 --yes` (~$0.08) desenha
  de novo só aquele frame; `"frame_words"` na ação diz ao modelo de imagem o que o render daquele frame não consegue. O frame 5 acima tinha o
  punho esquerdo flutuando sobre o guarda-chuva cinco vezes seguidas; quando foi dito que a mão fica quase toda escondida atrás da cabeça dela, saiu certo.
- **O objeto na mão continua na mão.** Para ele estar lá na caminhada também, a caminhada o carrega (aqui, uma ação sobre o clipe da
  caminhada com o guarda-chuva); senão ele surgiria do nada no primeiro intermediário.

### Pulando o desenho: os renders 3D como frames

Com `"draw": false` no spec, nenhum modelo de imagem desenha os frames: os próprios renders do modelo 3D (com toon shading, sua própria textura) são
os frames, com as mesmas sombras 3D e âncoras. O modelo de imagem desenha só o turnaround (~$0.09); com seu próprio GLB com rig
(`"rig_glb"`; um animal: seu modelo, `"model_glb"`) ele não desenha nada. Um personagem então custa o turnaround e o 3D
(75 créditos Tripo, um animal 30) - dois OKs, pronto assim que o `3d` termina. A contrapartida é a nitidez: sem traços desenhados, um rosto mais simples,
a textura do modelo como veio (pelos e dobras mais borrados).

<details><summary>a mesma garota e o mesmo gato andando</summary>

![a mesma garota e o mesmo gato andando: só os renders 3D contra os frames desenhados](../../../docs/render-vs-drawn.pt-BR.gif)

</details>

<details><summary>close nos próprios pixels das strips</summary>

![close nos próprios pixels das strips: só 3D contra desenhado](../../../docs/render-vs-drawn-zoom.pt-BR.png)

</details>

## Sentar

![A garota da chuva sentada em 8 direções, e na poltrona de exemplo sob a peça da frente](../../../docs/sitting.png)

Depois que um personagem anda, peça ao Claude para *"fazer ela sentar"*. O modelo 3D dela é dobrado na posição sentada (coxas na horizontal, joelhos dobrados, mãos nas
coxas) em 8 direções de graça; você olha esses renders, e depois eles são desenhados como as poses paradas (duas folhas, cerca de $0.22). Ela
senta sobre nada - a cadeira do seu jogo vai embaixo dela. O `character.json` ganha um bloco `sit`: para cada direção o arquivo, o **ponto do assento**
(coloque-o sobre o assento da cadeira; uma fração do frame, como `anchor`), a altura do assento e a sombra. Para colocá-la num dos
seus props, o `seat.py` a posiciona no assento dele e calcula a **peça da frente para ela** (um braço de poltrona, o encosto de um banco de igreja, o
encosto de um banco) a partir das alturas 3D dos dois - sem pintar nada:

<details><summary>A garota da chuva sentada em dez assentos</summary>

![A garota da chuva sentada em dez assentos: uma poltrona de quatro lados, a poltrona da Tripo, uma cadeira de jantar dos dois lados, um banco de igreja, um banco curvo dos dois lados](../../../docs/seats.png)

</details>

Ele encontra a altura do assento e para que lado ele está virado, e a senta para trás até os joelhos chegarem à borda do assento. Se ela ficar um pouco fora do lugar,
arraste-a na página de retoque (abaixo).
Os detalhes: [reference/sitting.md](../../../skills/spritecast/reference/sitting.md).

```
$PYTHON skills/spritecast/scripts/charpipe.py sit <name>.json            # free: the seated renders
$PYTHON skills/spritecast/scripts/charpipe.py sit <name>.json --draw     # ~$0.22: drawn and finished
$PYTHON skills/spritecast/scripts/seat.py <prop>.json <name>.json --height 1.3   # free: on a prop, its front piece worked out
# on a mannequin (creature.py, seen from above): "sit": true in its spec, then
$PYTHON skills/spritecast/scripts/creature.py mannequin <name>.json      # free: the mannequin seated too
$PYTHON skills/spritecast/scripts/creature.py sit <name>.json --yes      # ~$0.16: drawn, cut, into character.json
```

## Corrigindo à mão

![Três assentos: a peça da frente calculada automaticamente ao lado do mesmo assento pintado e ajustado à mão](../../../docs/touchup.png)

As etapas automáticas fazem a maior parte do caminho; o finzinho é melhor feito no olho. **Pintar à mão é mais preciso que qualquer uma das
etapas automáticas**: acima, o encosto do banco de igreja escondia a garota inteira até ser pintado e ela ser movida para cima, e os encostos da cadeira de jantar e da
poltrona a cortavam nos lugares errados. Os recortes também não são perfeitos: um pouco de papel que sobrou entre um braço e o corpo, uma camisa
branca que o recorte confundiu com o papel. Peça ao Claude para
abrir a página de retoque (ou rode `$PYTHON skills/spritecast/scripts/touchup.py <spec>.json`): todas as imagens finalizadas daquele prop ou
personagem, pintadas no navegador e salvas conforme você vai.

| cor | faz |
|---|---|
| vermelho | limpa: deixa transparente |
| verde | traz de volta: esses pixels são tirados do próprio desenho (ligue "drawing under" para vê-lo) |
| azul (props) | a **peça da frente**: o que fica na frente de um personagem dentro da coisa - os pilares da frente de um arco, o teto de um gazebo, o braço da frente de uma cadeira |
| ⬠ polígono (P) | clique nos cantos e feche (clique duplo, Enter, ou o primeiro canto): preenchido na cor que você está pintando, ou apagado |
| 🪑 (um assento) | arraste o personagem sentado (ou as setas do teclado); ao soltar, o assento e sua peça da frente são refeitos a partir dali |

Depois `touchup.py <spec>.json --apply` (as strips de um personagem são empacotadas de novo). Um prop com peça da frente ganha `sprite-front.png` e
`"front"` no `sprite.json`: desenhe o sprite atrás de quem estiver dentro dele e a peça da frente por cima. O `finish` aplica as pinturas
de novo sozinho; uma imagem desenhada de novo depois de pintada guarda a pintura à parte em vez de aplicá-la num desenho diferente.

**Sprites em pixel** têm um editor próprio, pixel a pixel - veja [Pixel art](pixel-art.md#pixel-art-tamanho-de-fliperama).

**O tamanho da cabeça, direção por direção** (uma personagem com o próprio modelo 3D): a cabeça é ajustada sozinha, mas orelhas de coelho, chapéu, tiara ou cabelo comprido podem ser tomados por cabeça: ela sai grande ou pequena demais, ou a linha do pescoço cai no rosto. Então use `$PYTHON skills/spritecast/scripts/headedit.py <spec>.json [--ref outro/out]` abre uma página com a vista parada e os 8 frames da caminhada de cada direção, cada um com sua linha do pescoço - sob o queixo que a detecção de rosto encontra, ou na altura do queixo daquela direção onde o rosto não aparece. Ajuste o tamanho da cabeça andando e parada, mova a linha do pescoço da direção inteira ou arraste a de um frame, e veja a caminhada ao lado de uma personagem de referência. Salvar grava `head_fit` e `neck_offsets` na spec e empacota as tiras de novo (grátis). Uma pessoa desenhada sobre o manequim vista de cima (`creature.py`) abre na mesma página: os frames da caminhada como estão agora, e as cabeças são salvas como mudanças do `bodyedit.py`, então o próximo `cut` as mantém; a imagem parada é um dos frames da caminhada e acompanha a cabeça dele. No manequim cada direção e frame é desenhado mais por conta própria, então as cabeças variam mais; esta página é o jeito mais fácil de mantê-las iguais. Feche antes a página do `bodyedit.py`. `"even_heads": false` deixa as cabeças como desenhadas em vez de igualá-las antes ao modelo 3D.
