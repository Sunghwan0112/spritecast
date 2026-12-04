<h1 align="center"><img src="docs/banner.gif" alt="SpriteCast" width="100%"></h1>

![GPT alone: one direction, the same leg always in front, no shadow. SpriteCast: the same character walking in eight directions on the game's floor, each with its shadow; on the 3D mannequin, a cut with lightning, then a lightning dash and a shot; as pixel art; and for a side-scroller, a stone wolf, a stag, a guard, a herbalist, the heroine each walking beside the mannequin it was drawn on, and the heroine at Lv 10 as a knight](docs/hero.gif)

<p align="center"><i>The same image model, the same character sheet. Left: GPT asked for a walk, as it came out. Right: what the 3D adds.<br>Bottom: a side-scroller's creatures and people - the heroine too - each beside the plain mannequin whose walk it was drawn on.</i></p>

<p align="center"><b>One illustration in. A game character out.</b><br>
A 2D sprite generator for Claude Code, isometric or side-scrolling: 8-direction walks, actions and pixel art<br>
at your game's camera angle, a 3D shadow under every frame, the props to stand beside them -<br>
and, with no 3D model of each, characters, monsters and townspeople drawn over SpriteCast's own 3D mannequin.</p>

<p align="center"><a href="https://github.com/Sunghwan0112/spritecast/stargazers"><img src="https://img.shields.io/github/stars/Sunghwan0112/spritecast?style=social" alt="GitHub stars"></a> <a href="https://www.tripo3d.ai"><img src="https://img.shields.io/badge/thanks%20to-Tripo-111111?style=flat" alt="Thanks to Tripo - API credits for the mannequins"></a></p>

<p align="center">
<a href="#what-you-can-make">What you can make</a> ·
<a href="docs/guide/characters.md#walking-characters">Characters</a> ·
<a href="docs/guide/characters.md#mannequin-a-walk-on-spritecasts-3d-mannequin">Mannequin</a> ·
<a href="docs/guide/characters.md#a-side-scrolling-game-one-facing-and-monsters-drawn-in-2d">Side-scrollers</a> ·
<a href="docs/guide/pixel-art.md#pixel-art-arcade-size">Pixel art</a> ·
<a href="docs/guide/props.md#props-and-scenery">Props</a> ·
<a href="#install">Install</a> ·
<a href="#faq">FAQ</a> ·
<a href="README.ko.md">한국어</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.es.md">Español</a> · <a href="README.pt-BR.md">Português</a>
</p>

```
claude plugin marketplace add Sunghwan0112/spritecast
claude plugin install spritecast@spritecast
```

Then just ask: *"Here's my character (hero.png). Make her walk in 8 directions."*
**To try it free, with no key**, ask Claude to *"try SpriteCast"*.

An image model (OpenAI's, with your own key) does the drawing. The body, the motion, the angle and the shadow come from 3D - so
every frame is the same person, and she actually walks.

<h2 align="center">🆕 Now drawn on a 3D mannequin</h2>

<p align="center"><img src="docs/fashion-show.gif" alt="The same woman walking down a red carpet toward the camera, seen from above, in four outfits one after another - a sky-blue summer dress, a beige trench coat, an oversized charcoal blazer, a black leather jacket - photographers flashing behind velvet ropes" width="100%"><br><i>One woman, four looks, down a red carpet: every outfit drawn on the same walk of the woman mannequin, seen from above and coming toward us. A design and an 8-frame walk per look, $0.12 each - change the clothes, keep the moves.</i></p>

<p align="center"><b>The big update (0.32).</b> Every move is drawn over SpriteCast's own posed 3D mannequin - no 3D model of your character to make.<br>
The image model follows the mannequin's pose <b>and its proportions</b> - its height, the length of its limbs, its build - so the mannequin decides how your character is shaped and how it moves.<br>
That is why the mannequin matters most, and each one is made with care.<br>
A walk, any of the 86 free moves that come with the skill (attacks, a turn, a thumbs-up), a sword or a pistol in the hand, the poses between two moves, a swing's trail - out to Godot, Phaser, Unity and Aseprite.<br>
<b>One set of guides, any number of looks:</b> Rain Girl levels up - new armour, a longer sword - and every move stays the same.</p>

<p align="center"><img src="docs/levelup.gif" alt="A plain 3D mannequin walking and swinging a magenta stick, beside Rain Girl drawn on it three times as she levels up - a raincoat and umbrella, a knight, a grander knight - every move the same" width="100%"></p>

<p align="center"><b>Shoutout to <a href="https://quaternius.com">Quaternius</a></b>, whose free Universal Animation Library 1 and 2 (CC0) now come bundled in <code>skills/spritecast/motions</code> - walks, idles, combat, farming and more, ready to use. Thank you! If they help you, support Quaternius on <a href="https://www.patreon.com/quaternius">Patreon</a>.</p>

<p align="center"><b>Not among the 86?</b> Find the move on <a href="https://www.mixamo.com">Mixamo</a> (free with an Adobe account), download it as FBX (30 fps, Without Skin) and hand it to SpriteCast - it is carried onto the mannequin like the rest. Keep Mixamo files out of public repositories.</p>

<p align="center"><img src="docs/rain-girl-fight.gif" alt="Rain Girl in a ready stance, cutting, a lightning dash and a two-handed shot" width="72%"><br><i>Rain Girl fighting on free moves: a ready stance, Quaternius's sword attack baked with the stance by <code>compose.py</code> so the cut returns to it, a lightning dash (<code>dashfx.py</code>), then a shot with the bundled pistol (<code>props/pistol.glb</code>, made with Tripo) held in both hands. The cuts carry the lightning effect - a bolt along the blade, a ring round her on the sideways cut, an afterimage, her body lit up at the hit and a strike into the ground at the last one, each kind turned off or on frame by frame in <code>bodyedit.py</code> - and the shot the smooth muzzle flash and a copper bullet trailing an orange streak (its own small sprite, sent across by the game, with a burst for where it lands); the muzzle was marked on the drawn frames in <code>bodyedit.py</code>.</i></p>

<p align="center"><b>Check it by eye, fix it without redrawing.</b> An image model can now and then give one odd frame in a move. <code>bodyedit.py</code> plays the whole sequence, move into move, and lets you take a frame out, copy it, put frames in another order, set proportions, and erase leftover white - and watch the result at once.<br>Most of the time nothing needs fixing; when something does, you see it and mend it here instead of paying for another drawing. The pipeline already evens the heads from move to move automatically, to a degree; if one is still off, or the legs or the body come out a different length from the sheet before, set them right here too - it is not much work, and as GPT Image gets new versions the proportions will likely hold better from sheet to sheet.<br><img src="docs/bodyedit.png" alt="bodyedit.py: the walk's frames, the play order with move, copy and take out, and every move played as they join" width="80%"></p>

<p align="center"><img src="docs/mannequins.gif" alt="Twenty plain mannequins walking in place, side by side to scale on a height chart: a toddler, a chibi, a child, a dwarf, a girl, a boy, an old woman, a heavy woman, an idol woman, a woman, a curvy woman, an old man, a muscular woman, a heavy man, a man, an idol man, a tall woman, a muscular man, a tall man and a giant" width="100%"></p>

<p align="center"><img src="docs/people-drawn.gif" alt="Fifteen modern characters in anime style walking in place to scale, one drawn on each new mannequin: a toddler in a yellow raincoat, a chibi schoolgirl, a dwarf mechanic, a grandmother, a café owner, a K-pop idol, a jazz singer in red, a grandfather, an athlete, a chef, a male idol, a model in a green gown, a personal trainer, a model in a long coat and a giant bouncer" width="100%"><br><i>One character drawn on each new mannequin - a design and an 8-frame walk, $0.12 each. The build comes from the mannequin: the chef's belly, the grandparents' stoop, the dwarf's short stride.</i></p>

<p align="center"><img src="docs/wrong-mannequin.gif" alt="The same three designs - a dwarf mechanic, a stout chef, a chibi schoolgirl - each walked beside the mannequin it was drawn on: on the right one they keep their build; on the plain man or woman mannequin the dwarf grows long legs, the chef loses his belly and the chibi gets a small head and long legs" width="90%"><br><b>Why the right mannequin matters.</b> The same design, walked on two mannequins: the image model follows the mannequin's proportions over the design's - on the plain man the dwarf grows long legs and the chef loses his belly; on the woman the chibi gets a small head and long legs. Pick the build, or let the description pick it.</p>

<p align="center"><b>20 person mannequins now (0.37).</b> A man and a woman in many builds - muscular, heavy, old, tall, idol-slim, curvy - a boy, a girl, a child, a toddler, a dwarf, a giant and a chibi, besides the four-legged animal and the lizard.<br>The image model draws your character in the mannequin's build, so a stout innkeeper stays stout in every move. Say it in the description - "a stout innkeeper", "an old witch", "a dwarf blacksmith", "a K-pop idol" - and the right one is chosen, or give <code>"mannequin": "heavy_man"</code>.</p>

<p align="center"><b>Thanks to <a href="https://www.tripo3d.ai">Tripo</a></b> for the API credits it gave SpriteCast: the fifteen new mannequins were modelled and rigged with them. Thank you!</p>

<p align="center"><img src="docs/chibi-pixel.gif" alt="Four chibi pixel-art characters walking toward the camera on an isometric floor, each with its shadow: a mage girl in a witch hat, a young knight with a red cape, a farmer boy in a straw hat, a merchant woman in an apron" width="100%"><br><b>Chibi, as most pixel games are.</b> Each was designed on the chibi mannequin, then made over its own 3D model (Tripo - pixel art always gets its own) and drawn in one facing, all at one body size (<code>--body 68</code>, so a hat does not shrink the one under it): about $0.37 and 75 Tripo credits each.</p>

<p align="center"><img src="docs/chibi-attack.gif" alt="The chibi knight slashing with a short sword and the chibi mage casting a spell from her open hand, a bundled pixel slash smear and an arcane burst at her fingertips" width="70%"><br>Their attacks, on free moves that come with SpriteCast: Quaternius's sword attack for the knight (held: the bundled CC0 short sword); for the mage his spell enter, hold, shoot and exit joined into one cast (<code>compose.py</code>), cast from her open hand. The slash smear and the arcane burst are from the bundled pixel effects. About $0.22 a move.</p>

**Everything at one angle.** What makes an isometric game look AI-made is rarely one bad sprite - it is things seen from different cameras side by side: a character drawn from above, standing on a square tile laid flat, beside a front-on heart and potion from an icon pack. Draw everything at the same iso view and in the same light - the character, the trees and the ground, and also the heart and the potion she picks up, each from its own 3D model with its shadow - and the game stops looking pasted together. (What sits on the screen, like her hearts at the top, can stay front-on - drawn from the same 3D heart.)

![the same scene: on the left the game before - a square grass tile and a front-on heart and potion from an icon pack; on the right now - a 3D meadow, and the heart and potion made from 3D models at the game's angle, with their shadows](docs/one-angle.png)

<a name="cost"></a>Free and MIT: you pay OpenAI and Tripo directly (1 Tripo credit = $0.01), nothing goes to the author, and every paid step shows its cost and waits for your OK. A walking character is about **$3** with its own 3D model - or about **$0.55** drawn over SpriteCast's own 3D mannequin - a prop a few cents, a side-scroller's monster about **$0.18** - and the 3D guides, the finishing, the ground (a meadow, a path, puddles), the 3D shadows, see-through things, creatures' poses, the wind, the export to Phaser and Godot and the try cost nothing.

<details><summary>what each one costs</summary>

| | you give | you get | about |
|---|---|---|---|
| **A walking character** | one illustration | a walk in 8 facings, standing views, a shadow per frame | **$2.9** (drawing $2.1 + Tripo $0.75) |
| **A walking character on a 3D mannequin** | a description and a picture from your game | a walk in 8 facings seen from above (or a side view), drawn over SpriteCast's own 3D mannequin - no 3D model made of it | **$0.54** ($0.06 the design + $0.06 a facing) |
| **Another action** | a name (Tripo: quick), or one of the bundled free moves (more natural) | run, jump, slash, throw... in 8 facings | **$0.8-1.5** an action (drawing $0.7-1.4 + Tripo $0.10; a bundled move: free) |
| **Pixel art** | a character that walks | pixel sprites about 100 px tall | **$1.35** a walk in 8 facings ($0.075 a sheet) |
| **An animal** | one illustration | a four-legged walk in 8 facings | **$2.8** (drawing $2.5 + Tripo $0.30) |
| **A side-scroller's hero** | one illustration | a walk and standing seen from the side (one facing drawn, the other its mirror), her actions | **$1.1** (drawing $0.33 + Tripo $0.75), each action ~$0.3 |
| **A side-scroller's monster or townsperson** | a description and a picture from your game | a design, a walk drawn on a mannequin's poses, a sheet of four moments (struck, falling apart) | **$0.18** ($0.06 a picture; no 3D model of it) |
| **Sitting** | a character that walks | seated in 8 facings, placed on your props | **$0.22** (four facings: $0.11) |
| **A prop, or a posed NPC** | a description | a sprite, its shadow, its anchor | **$0.08** (+ $0.09 a further facing) |
| **A pixel-art prop** | a description | pixel sprites from every side, at the pixel character's scale | **$0.28** for one side (Tripo $0.20 + $0.08 a side) |

These are the figures each script prints before it spends; the bills have come in a little under (a prop's drawing: $0.068).

</details>

**No API key? Draw in the ChatGPT app by hand.** `pixelart.py CHAR.json --manual` (or `SPRITECAST_DRAW=manual` for any step) calls no API and costs nothing: each sheet becomes a job on a local page (127.0.0.1:8790) that shows what to send. In a new ChatGPT chat (the free plan works, within its limits) you send two messages: first the reference pictures, which it only answers "ready" to, then the guide with the prompt. Save the answer, and it is taken from your Downloads folder by itself. Tried on Rain Girl's walk: with the guide alone, the same character in all 8 frames; with the references sent first (3 frames), the coat's buttons came out too. Still a little plainer than through the API, and a frame or two may need drawing again.

## What you can make

![a castle guard walking in 8 facings seen from above, each beside the plain mannequin whose walk he was drawn on, each with its shadow](docs/mannequin-walk.gif)

<p align="center"><b><a href="docs/guide/characters.md#mannequin-a-walk-on-spritecasts-3d-mannequin">Mannequin</a></b>: a walk in 8 facings drawn over SpriteCast's own 3D mannequin, from one design - about $0.55, with no 3D model made of the character.</p>

| | |
|---|---|
| ![walking in 8 facings](docs/character-walk.gif) | ![running, jumping and slashing with an umbrella](docs/actions.gif) |
| **[A walk in 8 facings](docs/guide/characters.md#walking-characters)** from one illustration, a shadow per frame | **[Actions](docs/guide/characters.md#more-actions-run-jump-slash)**: run, jump, slash - or any of the 86 bundled free moves |
| ![pixel-art sprites throwing snowballs five ways on an isometric floor](docs/pixel-throw.gif) | ![an orange tabby in a yellow raincoat walking in 8 facings](docs/animal-walk.gif) |
| **[Pixel art](docs/guide/pixel-art.md)**, about 100 px tall, with things that are held and thrown | **[Four-legged animals](docs/guide/characters.md#four-legged-animals)**, with no bought rig |
| ![the rain girl seated on ten different seats](docs/seats.png) | ![a ramen street cart as a 3D model from four sides, and the same four sides as pixel-art sprites](docs/pixel-props.png) |
| **[Sitting](docs/guide/characters.md#sitting)** on your props, the armrest in front of her worked out in 3D | **[Pixel-art props](docs/guide/pixel-art.md#pixel-art-props-any-object-any-side)** from any side, at the character's scale |
| ![a rattan peacock chair as pixel art under the sun, on a grey day, under a bare bulb, a lamp in front and behind it, and a big light above](docs/indoor-shadows.png) | ![a pixel-art tree from two sides swaying in the wind, clumps of leaves moving a pixel at a time](docs/sway.gif) |
| **[Shadows baked from the 3D model](docs/guide/pixel-art.md#light-shadow-wind)**: the sun, a grey day, or a lamp you place | **[Wind in the leaves](docs/guide/pixel-art.md#light-shadow-wind)**, bough by bough, from the same model |
| ![a side-scrolling game: the rain girl at the castle gate with a guard and a herbalist, a stone wolf on the wall-walk, a storm cloud over a wooden ledge](docs/side-game.png) | ![a stone wolf, a boar and a stag walking, each at its own step](docs/creature-walk.gif) |
| **[A side-scrolling game](docs/guide/characters.md#a-side-scrolling-game-one-facing-and-monsters-drawn-in-2d)**: one facing drawn, the other its mirror | **[Monsters and people drawn in 2D](docs/guide/characters.md#a-side-scrolling-game-one-facing-and-monsters-drawn-in-2d)** on a mannequin's walk, no 3D model each |

## Things to ask for

- *"Here's my character (hero.png). Make her walk in 8 directions."*
- *"Add a run and a jump. And a throw - here's a clip (Throw.fbx); put a snowball in her hand."*
- *"Our game is pixel art. Make her walk and throw as pixel sprites, about 96 px tall."*
- *"Make her sit, and put her on this armchair."*
- *"Make a shopkeeper NPC, an old man in a brown cardigan, in four directions."* (a posed figure: a description is enough)
- *"Make an isometric bookshelf, 1.8 m tall, full of books, in the cozy style."*
- *"We're making a side-scroller. Make her walk and attack seen from the side."*
- *"Make a wolf, a boar and a town guard for it - no 3D model for each."*

## Why it works

An image model can't keep a body and a pose from one frame to the next. Asked for a walk in words, it gives eight nice drawings
that don't walk:

| GPT alone | SpriteCast |
|---|---|
| the same leg in front in all eight frames | the legs come from a 3D walk |
| the arms twitch at random | the arms swing against the legs |
| the camera at eye level | your game's camera (30° down by default) |
| no shadow | the 3D body's own shadow, frame by frame |

So SpriteCast never asks it to. **3D does the moving; the image model only redraws** each rendered frame in your illustration's
look. Every drawing is fitted back onto its render and checked against it: a frame drawn in another pose is flagged and can be
redrawn, never squeezed to fit. Props work the same way, with blocks at real size in place of the rig - so props made at different
times line up on one floor, all lit by the same light.

## Made with it

Two small games made as examples, each in about a day, with every picture from SpriteCast - to show what you can build with it.

### Rain Girl: isometric pixel art

<p align="center"><a href="https://sunghwan0112.github.io/rain-girl/"><img src="docs/rain-girl-play.gif" alt="Rain Girl: a girl in a yellow raincoat among pixel-art trees, rocks and bushes, with red, green and purple fire monsters and burning ground" width="100%"></a></p>

<p align="center"><a href="https://sunghwan0112.github.io/rain-girl/"><b>▶ Play it in your browser</b></a> &nbsp;·&nbsp; <a href="https://github.com/Sunghwan0112/rain-girl">the game's code</a><br>No install, no account.</p>

<p align="center"><i>Rain Girl, a small pixel action game: a girl in a yellow raincoat puts out fire monsters with her umbrella's
water before the forest burns.</i></p>

- **The girl and the forest:** Tripo models rendered at the game's camera (2:1, 30° down) and redrawn as 96 px pixel art - her walk, attacks and water in four facings, and seven props from four sides each, all lit from the same side.
- **The effects** are from [PVFX Foundry](https://nerijs.itch.io/pvfx-foundry) (CC0), which comes with SpriteCast: 253 of them, `fxpack.py` to fit one to your sprites.
- More - the props, the combo, the effects up close: [how it was made](docs/guide/rain-girl.md).

### The Castle Wall: a side-scroller

<p align="center"><a href="https://sunghwan0112.github.io/rain-girl-castle-wall/"><img src="docs/castle-wall-play.gif" alt="The Castle Wall: the rain girl cuts a puddle twice at the castle gate, levels up to 5 and puts on a knight's armour, then walks on and cuts again - a guard and a herbalist by the gate, a stone wolf on the wall-walk, rain" width="100%"></a></p>

<p align="center"><a href="https://sunghwan0112.github.io/rain-girl-castle-wall/"><b>▶ Play it in your browser</b></a> &nbsp;·&nbsp; <a href="https://github.com/Sunghwan0112/rain-girl-castle-wall">the game's code, and how each picture was made</a><br>No install, no account.</p>

The same girl in a painted side-scrolling world, hunting what the rain has woken on a castle wall. Everyone in it - the heroine in three looks as she levels up, five monsters, three townspeople - is drawn on SpriteCast's mannequin, with no 3D model of their own; the board is painted in 2D. How: [A side-scrolling game](docs/guide/characters.md#a-side-scrolling-game-one-facing-and-monsters-drawn-in-2d).

## The guides

Everything below the overview, step by step:

- **[Characters: walks, actions, effects, sitting, fixing by hand](docs/guide/characters.md)** - walks in 8 facings or a side view, on the mannequin or a 3D model; animals; monsters drawn in 2D; actions, effects and joins; sitting; fixing by hand
- **[Pixel art: characters, props, light, wind and the ground](docs/guide/pixel-art.md)** - pixel-art characters and props, colours and palettes, the pixel editor, light, shadow and wind from the 3D model, the ground
- **[Props, scenery, posed figures, shadows and cameras](docs/guide/props.md)** - props and scenery, a session, examples, a Tripo model first, posed figures from words, shadows that match the drawing, cameras
- **[Engines](docs/guide/engines.md)** - Godot, Phaser, Unity, Aseprite; how it works; troubleshooting; what it sends
- **[Rain Girl](docs/guide/rain-girl.md)** - how the Rain Girl game was made

## Putting it in your engine

`export.py <name>/out` (free) writes ready-made files for **Godot 4, Unity, Phaser 3 and Aseprite**: the body, its shadow and a
swing's effect, playing by name (`play("walk", "south-east")`). Props export to Phaser and Godot with their shadow, light, wind and
collision. Or read the numbers yourself from `sprite.json` / `character.json`.
**[docs/guide/engines.md](docs/guide/engines.md)** - also how it works step by step, fixes for common errors, and what is sent where.

## Install

In a terminal:
```
claude plugin marketplace add Sunghwan0112/spritecast
claude plugin install spritecast@spritecast
```
or inside Claude Code: `/plugin marketplace add Sunghwan0112/spritecast`, then `/plugin install spritecast@spritecast`.

**You also need** only Python 3.9+ and a browser (Chrome, or Edge - every Windows has it). The first time, Claude runs the setup
check (`doctor.py --fix`): it makes its own venv in `~/.cache/spritecast/` with the few packages (about 10 s), leaves your Python
alone, and tells you what each thing is for. Nothing to install by hand.

| what | for | needed? |
|---|---|---|
| Python 3.9+ | runs the scripts | yes |
| playwright + Chrome or Edge | renders the 3D guide on your computer (free) | yes (set up for you; a browser you have is used) |
| `OPENAI_API_KEY` | drawing | to draw |
| `TRIPO_API_KEY` | a 3D model: a walking character's (with its rig and walk), or a prop's for more detail | for walking characters; not for props from blocks, posed figures or `creature.py` |

**Try it first, free, no key:** ask Claude to *"try SpriteCast"*. It renders one of the examples' guides on your computer and
finishes it with the drawing that came with the example, so you see the whole way before paying for anything.

<details>
<summary><b>Keys: where they go, and OpenAI's verification</b></summary>

Keys: **in the plugin's settings.** When you enable SpriteCast, Claude Code asks for them (`/plugin` → SpriteCast → configure,
to change them later): the OpenAI key, and the Tripo key if you make walking characters - from Tripo's API platform, where API
credits are bought (75 a character, 30 an animal). They are kept in your system's credential store, masked, and handed to
SpriteCast's scripts when a session starts. A key already in your environment still works when the settings have none:

```bash
export OPENAI_API_KEY=sk-...          # macOS / Linux (add it to ~/.zshrc or ~/.bashrc to keep it)
```
```powershell
setx OPENAI_API_KEY "sk-..."          # Windows (then open a new terminal)
```
On Windows the settings reach the scripts only when Claude Code runs its commands in Git Bash (its default when Git is installed); in
PowerShell use the environment. Either way, set or change a key before you start Claude Code: one set while it runs is seen only
after a restart. Your key stays on your computer; it is only sent to OpenAI.

OpenAI may ask you to verify your organisation before a key can use image models (platform.openai.com → Settings →
Organization): do it once before your first drawing.

</details>

<details>
<summary><b>Running the scripts yourself</b></summary>

Claude runs them for you. To run them by hand from a clone of this repo, use the Python that `doctor.py` prints on its last line
(`PYTHON=...`); after `--fix` it is `~/.cache/spritecast/venv/bin/python` (Windows:
`%USERPROFILE%\.cache\spritecast\venv\Scripts\python.exe`). A plain `python` may not have the packages (`No module named ...`):
```bash
python3 skills/spritecast/scripts/doctor.py --fix
PYTHON=$(python3 skills/spritecast/scripts/doctor.py | sed -n 's/^PYTHON=//p')
$PYTHON skills/spritecast/scripts/isoprop.py --help
```
On Windows, in PowerShell:
```powershell
python skills/spritecast/scripts/doctor.py --fix
$PYTHON = "$env:USERPROFILE\.cache\spritecast\venv\Scripts\python.exe"
& $PYTHON skills/spritecast/scripts/isoprop.py --help
```

</details>

Everything runs on your computer except the drawing (OpenAI) and the 3D models (Tripo, or Meshy if you choose it).
[What is sent where, and what is downloaded](docs/guide/engines.md#what-it-sends-and-fetches).

## Roadmap

What is planned next, roughly in this order (no dates - it moves with feedback):
- **Seat-fitted poses, and riding**: a pose shaped to each seat, and characters riding in carts and vehicles.
- **Turning objects**: a vehicle rotated through many angles, so it turns smoothly instead of snapping between 8 facings.
- **Night versions**: a mask of what gives light (windows, bulbs, neon), for your engine to light after dark.
- **Walk-through props, automatic**: the front piece worked out from the 3D guide (today it is painted on the touch-up page).
- **More held things** (a sword, a staff) and effects with no held thing (a kick, a footstep's splash).
- **Small sprites**: the small design made from the ordinary one in one step, and a face at 32 px that needs no hand.
- **Engine exports for pixel sets.**

See [CHANGELOG.md](CHANGELOG.md) for what each version changed.

## Feedback

Feedback decides what comes next, and what changed because of it is marked in the changelog.
- **Something broke**: open an [issue](https://github.com/Sunghwan0112/spritecast/issues/new/choose) with the bug form - your OS, Python version,
  the command and the message help most.
- **An idea or a missing feature**: the feature form in [issues](https://github.com/Sunghwan0112/spritecast/issues/new/choose).
- **Show what you made, or ask how**: [Discussions](https://github.com/Sunghwan0112/spritecast/discussions).

## Notes
- The output is yours.
- Leave real brands, logos and characters from existing games out of descriptions.
- Don't use a living artist's work as your style picture without their permission.
- A `photo` for a character's likeness: only of someone who agreed to it.
- Settings: `SPRITECAST_MODEL` (the default is `gpt-image-2.6-sunburst`; `gpt-image-2.5-sunburst` draws with the one before) and `SPRITECAST_QUALITY` (`low` | `medium` | `high`).

## FAQ
- **What does it cost?** See [what each one costs](#cost), near the top.
- **Which keys do I need?** `OPENAI_API_KEY` to draw, `TRIPO_API_KEY` for walking characters and animals (Meshy optional). Where
  they go, and OpenAI's verification: [Keys](#install).
- **Isn't this AI art?** Yes: an image model does the painting; the size, the camera angle, the walk and the shadows come from 3D
  ([Why it works](#why-it-works)). You can give your own art as the style, or set `"draw": false` so the 3D renders are the frames
  ([Skipping the drawing](docs/guide/characters.md#skipping-the-drawing-the-3d-renders-as-the-frames)).
- **Do I draw pixel art frame by frame?** No. The frames are drawn by the image model from the 3D renders and cleaned up
  automatically; what is left is a few pixels a frame in the [pixel editor](docs/guide/pixel-art.md#pixel-art-arcade-size).
- **What doesn't it do?** Walking characters start from an illustration facing front, standing straight. Pixel art works at 96 px,
  and at 64 px for a character designed small; a 32-px set is made from the 64 one, with rougher faces. Look at the results yourself:
  the outline check can't see a head turned the wrong way.
- **Which engine?** Any that takes PNGs: you get the sprite, its shadow and the anchor in JSON, and ready-made files for Godot,
  Unity, Phaser and Aseprite ([engines](docs/guide/engines.md)).

## License
MIT - the code and the examples (pictures, strips and the rain girl's rigged model alike). three.js (bundled in `skills/spritecast/scripts/vendor/three`) is MIT, © three.js authors. The effects in `skills/spritecast/effects/pvfx` are PVFX Foundry by Pixel VFX Studio, CC0 1.0 (its LICENSE.txt there). The moves in `skills/spritecast/motions` are CC0 1.0: Quaternius's Universal Animation Library 1 and 2 (Standard) by Quaternius, and RobotExpressive by Tomás Laulhé (converted by Don McCurdy for three.js) - their license and readme files there. The smooth effects' pictures in `skills/spritecast/effects/smooth` are from Kenney's Particle Pack (kenney.nl), CC0 1.0 (License-Kenney.txt there); the slash bands there were made here. The pistol in `skills/spritecast/props` was made with Tripo from words and is MIT with the rest.
