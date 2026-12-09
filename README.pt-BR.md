<h1 align="center"><img src="docs/banner.gif" alt="SpriteCast" width="100%"></h1>

![Em cima, só GPT e Nano Banana contra o SpriteCast: sozinhos, a direção muda a cada quadro e as poses se repetem, sem sombra, numa direção; o SpriteCast mantém a direção e um passo de verdade, com sombra 3D. Embaixo: uma frase descrevendo uma menina de capa de chuva amarela, com o turnaround dela - de frente, de lado e de costas; um manequim 3D andando; a menina desenhada por cima, e depois como cavaleira no Lv 5 e no Lv 10 com a mesma caminhada; lutando com espada, uma investida de raio e uma pistola; uma universitária andando em 8 direções com sombra; quatro personagens chibi em pixel art; e a menina num jogo de rolagem lateral, pronta para Godot, Unity, Phaser e Aseprite](docs/hero.pt-BR.gif)

<p align="center"><i>No alto à esquerda: o GPT, quando pedimos uma caminhada, do jeito que saiu. Todo o resto é saída do próprio SpriteCast.</i></p>

<p align="center"><b>Entra uma ilustração. Sai um personagem de jogo.</b><br>
Uma skill do Claude Code que faz sprites 2D de jogo - isométricos ou de rolagem lateral, pintados ou em pixel art -<br>
que andam, lutam e lançam feitiços de verdade, no ângulo de câmera do seu jogo, cada frame com sua sombra, prontos para a sua engine.</p>

<p align="center"><a href="https://github.com/Sunghwan0112/spritecast/stargazers"><img src="https://img.shields.io/github/stars/Sunghwan0112/spritecast?style=social" alt="GitHub stars"></a> <a href="https://www.tripo3d.ai"><img src="https://img.shields.io/badge/thanks%20to-Tripo-111111?style=flat" alt="Thanks to Tripo - API credits for the mannequins"></a></p>

<p align="center">
<a href="#o-que-você-pode-fazer">O que você pode fazer</a> ·
<a href="#as-ferramentas">As ferramentas</a> ·
<a href="docs/guide/pt-BR/characters.md">Personagens</a> ·
<a href="docs/guide/pt-BR/pixel-art.md">Pixel art</a> ·
<a href="docs/guide/pt-BR/props.md">Props</a> ·
<a href="#cost">Custo</a> ·
<a href="#instalação">Instalação</a> ·
<a href="README.md">English</a> · <a href="README.ko.md">한국어</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.es.md">Español</a>
</p>

```
claude plugin marketplace add Sunghwan0112/spritecast
claude plugin install spritecast@spritecast
```

Depois é só pedir: *"Aqui está minha personagem (hero.png). Faça ela andar em 8 direções."*
**Para testar de graça, sem chave**, peça ao Claude para *"testar o SpriteCast"*.

Um modelo de imagem (o da OpenAI, com a sua própria chave) faz o desenho. O corpo, o movimento, o ângulo e a sombra vêm do 3D - então
todo frame é a mesma pessoa, e ela anda de verdade.

## O que você pode fazer

<p align="center"><img src="docs/fashion-show.gif" alt="A mesma mulher andando por um tapete vermelho em direção à câmera, vista de cima, com quatro looks um após o outro - um vestido azul-claro, um trench coat bege, um blazer grafite oversized, uma jaqueta de couro preta - com fotógrafos disparando flashes atrás de cordões de veludo" width="100%"><br><b>Troque a roupa, os movimentos ficam.</b> Nenhum modelo 3D dela - cada look desenhado sobre o manequim 3D do SpriteCast. $0.12 por look.</p>

<p align="center"><img src="docs/body-types.gif" alt="Quinze manequins de corpos diferentes, cada um andando ao lado do personagem desenhado por cima, em escala: uma criança pequena, uma colegial chibi, um mecânico anão, uma avó, a dona de um café, uma idol de K-pop, uma cantora de jazz, um avô, uma atleta, um chef, um idol, uma modelo de vestido, um personal trainer, um modelo de casaco longo e um segurança gigante" width="100%"><br><b>20 tipos de corpo.</b> Cada personagem é desenhado sobre a caminhada do seu manequim. Diga <i>"a stout innkeeper"</i> ou <i>"a dwarf blacksmith"</i> e o corpo vai junto para cada frame.</p>

<p align="center"><img src="docs/mannequin-vs-tripo.gif" alt="Uma estudante universitária fofa andando vista de cima em quatro direções diagonais, duas vezes: em cima desenhada sobre o manequim, embaixo sobre um modelo 3D dela feito com Tripo" width="100%"><br><b>No manequim, ou com Tripo.</b> As duas andam em 8 direções em vista isométrica. No manequim (em cima, cerca de $0.75) o desenho é mais vistoso, mas cada direção e frame é desenhado mais por conta própria, então é menos uniforme: a saia e o corpo podem mudar entre direções e a figura pode dar trancos de um frame para outro. Sobre um modelo 3D dela feito com Tripo (embaixo, cerca de $3) todas as direções e frames seguem um só corpo, de forma mais uniforme. No manequim, o editor de cabeça <code>headedit.py</code> ajuda a manter mais uniforme: ele mostra os frames da caminhada de cada direção com uma linha do pescoço sob o queixo, e você ajusta o tamanho da cabeça no olho, para a direção inteira ou um frame por vez. Visto de lado, o manequim raramente tem esses problemas, e até um personagem principal provavelmente fica bem; para uma vista isométrica, use o Tripo.</p>

<p align="center"><img src="docs/tripo-process.png" alt="O caminho com Tripo em quatro passos: o design, o modelo 3D dela no Tripo, a caminhada renderizada na câmera do jogo e o frame desenhado por cima" width="80%"><br>Com Tripo: o design → o modelo 3D → a caminhada na câmera do jogo → desenhado por cima.</p>

| | |
|---|---|
| ![andando em 8 direções](docs/character-walk.gif) | ![correndo, pulando e golpeando com um guarda-chuva](docs/actions.gif) |
| **Sua arte, andando em 8 direções** - uma ilustração, uma sombra sob cada frame | **86 movimentos gratuitos incluídos** - correr, pular, golpear, lançar feitiços, rolar, escalar, acenar |
| ![A garota da chuva em guarda, cortando, uma investida de raio e um tiro com as duas mãos](docs/rain-girl-fight.gif) | ![O cavaleiro chibi golpeando com uma espada curta e a maga chibi lançando um feitiço com a mão aberta](docs/chibi-attack.gif) |
| **Espadas, armas de fogo e raios** - 8 armas na mão, um raio ao longo do golpe de verdade, balas que o seu jogo dispara | **Ataques e feitiços** - movimentos unidos em um só, 253 efeitos em pixel prontos |
| ![Quatro personagens chibi em pixel art andando em direção à câmera sobre um piso isométrico, cada um com sua sombra](docs/chibi-pixel.gif) | ![um carrinho de lámen de rua como modelo 3D visto de quatro lados, e os mesmos quatro lados como sprites em pixel art](docs/pixel-props.pt-BR.png) |
| **Pixel art** - sprites limpos com cerca de 100 px de altura, todos os personagens do mesmo tamanho | **Props em pixel de qualquer lado**, na escala do personagem |
| ![um jogo de rolagem lateral: a menina da chuva no portão do castelo com um guarda e uma herborista, um lobo de pedra no adarve](docs/side-game.png) | ![um lobo de pedra, um javali e um cervo andando, cada um no seu passo](docs/creature-walk.gif) |
| **Rolagem lateral** - uma direção desenhada, a outra espelhada | **Monstros e moradores por $0.18**, sem um modelo 3D de cada um |
| ![um gato laranja rajado com capa de chuva amarela andando em 8 direções](docs/animal-walk.gif) | ![a garota da chuva sentada em dez assentos diferentes](docs/seats.png) |
| **Animais de quatro patas**, sem rig comprado | **Sentar** nas suas próprias cadeiras, com o braço da poltrona na frente dela |
| ![uma cadeira pavão de rattan em pixel art sob o sol, num dia nublado, sob uma lâmpada nua, uma luz na frente e atrás](docs/indoor-shadows.png) | ![uma árvore em pixel art de dois lados balançando ao vento](docs/sway.gif) |
| **Sombras de verdade** - o sol, um dia nublado ou uma lâmpada que você arrasta | **Vento nas folhas**, galho a galho |

![a mesma cena: à esquerda o jogo antes - um ladrilho de grama quadrado e um coração e uma poção de frente de um pacote de ícones; à direita agora - um campo 3D, e o coração e a poção feitos com modelos 3D no ângulo do jogo, com suas sombras](docs/one-angle.png)
<p align="center"><b>Tudo de uma só câmera</b> - a heroína, as árvores, o chão, a poção que ela pega. É isso que impede um jogo de parecer colado.</p>

## As ferramentas

Você só conversa com o Claude; isto é o que ele roda para você. Tudo roda no seu computador - só o desenho vai para a OpenAI.

**Criar**

| | |
|---|---|
| `creature.py` | **Um personagem a partir de uma frase.** Desenhado sobre um dos 20 manequins - sem modelo 3D, $0.06 por imagem. Monstros ou o seu protagonista: caminhadas, ações e sentar, de lado ou de cima. |
| `charpipe.py` | **Sua ilustração, viva.** Vira um modelo 3D com rig, e cada frame é redesenhado no seu estilo. |
| `pixelart.py` | **Qualquer movimento, em pixel art.** Contornos limpos, a sua paleta, todo personagem com o mesmo tamanho de corpo. |
| `isoprop.py` · `proppixel.py` | **Qualquer prop a partir de palavras.** Em tamanho real e no ângulo do seu jogo, para que coisas feitas com meses de diferença fiquem no mesmo chão. |
| `ground.py` | **O chão sob tudo.** Um campo, um caminho, poças - grátis, nada para desenhar. |
| `seat.py` | **Ponha ela sentada.** Em qualquer cadeira que você fez, com o que fica na frente dela já calculado. |

**Mover**

| | |
|---|---|
| `compose.py` | **Junte movimentos em um só.** Guarda → corte → guarda, preparação → feitiço, sem pulo entre eles. |
| `addclip.py` · `motion.py` | **Traga qualquer clipe.** FBX, GLB ou BVH no seu personagem; corte, acelere, segure o golpe. |
| `dashfx.py` | **Uma investida de raio.** Um avanço que atravessa num instante, deixando um raio para trás. |
| `fxpack.py` | **253 efeitos em pixel** (CC0) - fogo, gelo, raio, sagrado - ajustados aos seus sprites. |
| `propanim.py` · `translucent.py` | **Props que se mexem**, e coisas transparentes: as pontas de uma chama, a cauda de um fantasma. |

**Corrigir - grátis, sem redesenhar**

| | |
|---|---|
| `bodyedit.py` | **Sua mesa de animação.** Cada movimento tocado no seguinte: corte, copie e reordene frames, conserte uma cabeça, ligue ou desligue cada efeito frame a frame. |
| `headedit.py` | **Ajuste a cabeça no olho.** Orelhas de coelho, chapéu, tiara ou cabelo comprido tomados por cabeça, e a cabeça saiu grande ou pequena, ou o pescoço no rosto? Conserte aqui. Direção por direção, andar e parado separados: a linha do pescoço sob o queixo em cada frame, arrastada onde estiver errada; a caminhada toca ao lado de outro personagem. Também funciona com um personagem desenhado sobre o manequim visto de cima, e ali é o jeito mais fácil de manter as cabeças iguais entre direções e frames. |
| `pixeledit.py` | **Um editor de pixels sobre todos os frames.** Pegue um rosto de um frame, cole no seguinte, ajuste um pouco, encaixe. |
| `lightedit.py` | **Arraste uma lâmpada e veja a sombra acompanhar.** Assada do modelo 3D. |
| `touchup.py` · `propedit.py` | **Pinte os últimos retoques**; clique onde fica a boca do cano de uma arma. |

**Publicar**

| | |
|---|---|
| `export.py` | **Direto para Godot 4, Unity, Phaser 3 ou Aseprite.** `play("walk", "south-east")` - e um tiro dispara a própria bala no frame certo. |
| `manualdraw.py` | **Sem chave de API?** Cada desenho vira uma tarefa de copiar e colar no app do ChatGPT - grátis. |
| `doctor.py` | **Pronto em 10 segundos.** Um venv próprio; o seu Python fica em paz. |

Passo a passo: os guias de [personagens](docs/guide/pt-BR/characters.md), [pixel art](docs/guide/pt-BR/pixel-art.md), [props](docs/guide/pt-BR/props.md) e [engines](docs/guide/engines.md) (em inglês), e as [armas](skills/spritecast/props/README.md) (em inglês).

<a name="cost"></a>
## Quanto custa

Grátis e MIT: você paga a OpenAI e a Tripo diretamente, nada vai para o autor, e **cada etapa paga mostra o custo e espera o seu OK**.
Um personagem no manequim andando em 8 direções custa uns **$0.75**; com o próprio modelo 3D, uns **$3**; um prop, alguns centavos. Os
guias 3D, os movimentos, as sombras, o chão, os editores e a exportação não custam nada.

<details><summary>quanto custa cada coisa</summary>

| | você dá | você recebe | aprox. |
|---|---|---|---|
| **Uma personagem que anda, sobre um manequim 3D** | uma descrição e uma imagem do seu jogo | uma caminhada em 8 direções vista de cima (ou de lado), sem fazer um modelo 3D dela | **$0.54** ($0.06 o design + $0.06 por direção) |
| **Uma personagem que anda** | uma ilustração | caminhada em 8 direções, poses paradas, uma sombra por quadro | **$2.9** (desenho $2.1 + Tripo $0.75) |
| **Outra ação** | um nome, ou um dos movimentos gratuitos incluídos | correr, pular, cortar, arremessar... em 8 direções | **$0.8-1.5** por ação (um movimento incluído: sem Tripo) |
| **Pixel art** | uma personagem que anda | sprites com cerca de 100 px de altura | **$1.35** uma caminhada em 8 direções ($0.075 por folha) |
| **Um animal** | uma ilustração | caminhada de quatro patas em 8 direções | **$2.8** (desenho $2.5 + Tripo $0.30) |
| **A protagonista de um jogo de rolagem lateral** | uma ilustração | um andar e a pose parada vistos de lado, as ações dela | **$1.1** (desenho $0.33 + Tripo $0.75), cada ação ~$0.3 |
| **Um monstro ou morador da vila de um jogo de rolagem lateral** | uma descrição e uma imagem do seu jogo | um design, um andar sobre um manequim, quatro momentos (levar um golpe, se desfazer) | **$0.18** |
| **Sentar** | uma personagem que anda | sentada em 8 direções, sobre os seus objetos | **$0.22** (quatro direções: $0.11); no manequim **$0.16** |
| **Um objeto ou um NPC posado** | uma descrição | um sprite, sua sombra, sua âncora | **$0.08** (+ $0.09 por direção extra) |
| **Um objeto em pixel art** | uma descrição | sprites de todos os lados, na escala da personagem pixel | **$0.28** por um lado |

Esses são os valores que cada script mostra antes de gastar (1 crédito da Tripo = $0.01); as contas vieram um pouco abaixo.

</details>

## Por que funciona

Um modelo de imagem não consegue manter um corpo e uma pose de um frame para o outro. Quando você pede uma caminhada em palavras, ele dá oito desenhos bonitos
que não andam:

| Só o GPT | SpriteCast |
|---|---|
| a mesma perna na frente nos oito frames | as pernas vêm de uma caminhada em 3D |
| os braços se mexem aleatoriamente | os braços balançam ao contrário das pernas |
| a câmera na altura dos olhos | a câmera do seu jogo (30° para baixo por padrão) |
| sem sombra | a sombra do próprio corpo 3D, frame a frame |

Então o SpriteCast nunca pede isso a ele. **O 3D faz o movimento; o modelo de imagem só redesenha** cada frame renderizado no visual
da sua ilustração. Cada desenho é encaixado de volta no seu render e comparado com ele: um frame desenhado em outra pose é sinalizado e pode
ser redesenhado, nunca espremido para caber. Os props funcionam do mesmo jeito, com blocos em tamanho real no lugar do rig - então props feitos
em momentos diferentes se alinham num mesmo chão, todos com a mesma luz.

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

<p align="center"><a href="https://sunghwan0112.github.io/rain-girl-castle-wall/"><img src="docs/castle-wall-play.gif" alt="The Castle Wall: a menina da chuva corta uma poça duas vezes no portão do castelo, sobe para o nível 5 e veste uma armadura de cavaleira, depois segue andando e corta de novo - um guarda e uma herborista junto ao portão, um lobo de pedra no adarve, chuva" width="100%"></a></p>

<p align="center"><a href="https://sunghwan0112.github.io/rain-girl-castle-wall/"><b>▶ Jogue no navegador</b></a> &nbsp;·&nbsp; <a href="https://github.com/Sunghwan0112/rain-girl-castle-wall">o código do jogo, e como cada imagem foi feita</a><br>Sem instalar nada e sem conta.</p>

A mesma garota num mundo pintado de rolagem lateral, caçando o que a chuva acordou numa muralha. Todos - a heroína em três visuais conforme sobe de nível, cinco monstros, três moradores - são desenhados no manequim do SpriteCast, sem modelo 3D próprio; o cenário é pintado em 2D. Como: [Um jogo de rolagem lateral](docs/guide/pt-BR/characters.md#um-jogo-de-rolagem-lateral-uma-direção-e-monstros-desenhados-em-2d).

## Os guias

Tudo o que vem depois do resumo, passo a passo:

- **[Personagens: andar, ações, efeitos, sentar, correções à mão](docs/guide/pt-BR/characters.md)** - andar em 8 direções ou de lado, no manequim ou num modelo 3D; animais; monstros desenhados em 2D; ações, efeitos e junções; sentar; correções à mão
- **[Pixel art: personagens, props, luz, vento e chão](docs/guide/pt-BR/pixel-art.md)** - personagens e props em pixel art, cores e paletas, o editor de pixels, luz, sombra e vento do modelo 3D, o chão
- **[Props e cenário, personagens posados, sombras e câmeras](docs/guide/pt-BR/props.md)** - props e cenário, uma sessão, exemplos, primeiro um modelo do Tripo, personagens posados a partir de palavras, sombras que combinam, câmeras
- **[Engines (English)](docs/guide/engines.md)** - Godot, Phaser, Unity, Aseprite; como funciona; problemas; o que envia (em inglês)
- **[Rain Girl](docs/guide/rain-girl.md)** - como o jogo Rain Girl foi feito (em inglês)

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

| o quê | para | obrigatório? |
|---|---|---|
| Python 3.9+ | roda os scripts | sim |
| playwright + Chrome ou Edge | renderiza o guia 3D no seu computador (grátis) | sim (configurado para você; um navegador que você já tem é usado) |
| `OPENAI_API_KEY` | desenho | para desenhar |
| `TRIPO_API_KEY` | um modelo 3D: o de um personagem que anda (com rig e caminhada), ou o de um prop para mais detalhe | para personagens que andam; não para props de blocos, personagens posados nem `creature.py` |

**Teste primeiro, de graça, sem chave:** peça ao Claude para *"testar o SpriteCast"*. Ele renderiza o guia de um dos exemplos no seu computador e
o finaliza com o desenho que veio com o exemplo, então você vê o caminho todo antes de pagar qualquer coisa.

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

<details>
<summary><b>Rodando os scripts você mesmo</b></summary>

O Claude roda para você. Para rodá-los à mão a partir de um clone deste repositório, use o Python que
o `doctor.py` mostra na última linha (`PYTHON=...`); depois de `--fix` ele é `~/.cache/spritecast/venv/bin/python` (Windows:
`%USERPROFILE%\.cache\spritecast\venv\Scripts\python.exe`). Um `python` comum pode não ter os pacotes (`No module named ...`):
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

</details>

Tudo roda no seu computador, exceto o desenho (OpenAI) e os modelos 3D (Tripo, ou Meshy se você escolher).
[O que é enviado para onde e o que é baixado](docs/guide/engines.md#what-it-sends-and-fetches) (em inglês).

## Roadmap

O que está planejado a seguir, mais ou menos nesta ordem (sem datas - muda conforme o feedback):
- **Poses ajustadas a cada assento, e montaria**: uma pose moldada para cada assento, e personagens andando em carrinhos e veículos.
- **Objetos que giram**: um veículo girado por muitos ângulos, para que vire suave em vez de pular entre 8 direções.
- **Versões noturnas**: uma máscara do que emite luz (janelas, lâmpadas, neon), para a sua engine acender quando escurece.
- **Objetos atravessáveis, automáticos**: a peça da frente calculada pelo guia 3D (hoje ela é pintada na página de retoque).
- **Mais coisas para segurar** (um cajado, um arco) e efeitos sem objeto (um chute, o respingo de um passo).
- **Sprites pequenos**: o design pequeno a partir do normal num passo, e um rosto a 32 px que não precisa de retoque.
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
- Configurações: `SPRITECAST_MODEL` (o padrão é `gpt-image-2.6-sunburst`; com `gpt-image-2.5-sunburst` desenha o modelo anterior) e `SPRITECAST_QUALITY` (`low` | `medium` | `high`). Com `SPRITECAST_DRAW=nanobanana` desenha o Nano Banana 3 do Google (com uma chave do Gemini nas configurações do plugin): dizem que é melhor, mas nos nossos testes o gpt-image-2.6 ainda é (mais fraco nas folhas seguintes de uma caminhada, sem cara de pixel art), então fica como opção e o `pixelart.py` continua com a OpenAI.

  ![Os mesmos personagens desenhados pelo gpt-image-2.6 (esquerda, padrão) e pelo Nano Banana 3 (direita, opção): as caminhadas ilustradas sobre o manequim, quase iguais; na caminhada em 8 direções o Nano Banana 3 se desvia nos quadros 5-8; no pixel art, o gpt mantém a cara de pixel art](docs/gpt-vs-nanobanana.gif)

## Perguntas frequentes
- **Quanto custa?** Veja [quanto custa cada coisa](#cost), perto do começo.
- **De quais chaves eu preciso?** `OPENAI_API_KEY` para desenhar, `TRIPO_API_KEY` para personagens que andam e animais (Meshy opcional). Onde
  ficam, e a verificação da OpenAI: [Chaves](#instalação).
- **Isso não é arte de IA?** Sim: um modelo de imagem faz a pintura; o tamanho, o ângulo da câmera, a caminhada e as sombras vêm do 3D
  ([Por que funciona](#por-que-funciona)). Você pode dar sua própria arte como estilo, ou usar `"draw": false` para que os renders 3D sejam os frames
  ([Pulando o desenho](docs/guide/pt-BR/characters.md#pulando-o-desenho-os-renders-3d-como-frames)).
- **Tenho que desenhar o pixel art quadro a quadro?** Não. Os quadros são desenhados pelo modelo de imagem a partir dos renders 3D e limpos
  automaticamente; o que sobra são alguns pixels por quadro no [editor de pixels](docs/guide/pt-BR/pixel-art.md#pixel-art-tamanho-de-fliperama).
- **O que ele não faz?** Personagens que andam começam de uma ilustração de frente, em pé e reto. Pixel art funciona em 96 px,
  e em 64 px para um personagem projetado pequeno; um conjunto de 32 px é feito a partir do de 64, com rostos mais grosseiros. Olhe os resultados você mesmo:
  a checagem de contorno não percebe uma cabeça virada para o lado errado.
- **Qual engine?** Qualquer uma que aceite PNGs: você recebe o sprite, sua sombra e a âncora em JSON, e arquivos prontos para Godot,
  Unity, Phaser e Aseprite ([engines](docs/guide/engines.md), em inglês).

## Agradecimentos

- **[Tripo](https://www.tripo3d.ai)**, pelos créditos de API que deu ao SpriteCast: os quinze manequins mais novos foram modelados e riggados com eles.
- **[Quaternius](https://quaternius.com)**, cuja Universal Animation Library 1 e 2 e cujas armas medievais, livres (CC0), vêm junto. Se ajudarem você, apoie a Quaternius no [Patreon](https://www.patreon.com/quaternius).
- **[PVFX Foundry](https://nerijs.itch.io/pvfx-foundry)** e **[Kenney](https://kenney.nl)**, pelos efeitos CC0.

## Licença
MIT - o código e os exemplos (imagens, strips e o modelo com rig da garota da chuva, igualmente). O three.js (incluído em `skills/spritecast/scripts/vendor/three`) é MIT, © autores do three.js. Os efeitos em `skills/spritecast/effects/pvfx` são o PVFX Foundry da Pixel VFX Studio, CC0 1.0 (o LICENSE.txt dele ali). Os movimentos em `skills/spritecast/motions` são CC0 1.0: a Universal Animation Library 1 e 2 (Standard) da Quaternius, e o RobotExpressive de Tomás Laulhé (convertido por Don McCurdy para o three.js) - a licença e o readme estão lá. As imagens dos efeitos suaves em `skills/spritecast/effects/smooth` são do Particle Pack da Kenney (kenney.nl), CC0 1.0 (License-Kenney.txt lá); as faixas de corte foram feitas aqui. A pistola em `skills/spritecast/props` foi feita com o Tripo a partir de palavras e é MIT como o resto; as outras armas ali são as Low Poly Medieval Weapons da Quaternius, CC0 1.0 (o README delas lá).
