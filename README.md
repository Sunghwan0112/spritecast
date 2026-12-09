<h1 align="center"><img src="docs/banner.gif" alt="SpriteCast" width="100%"></h1>

![On top, GPT and Nano Banana alone against SpriteCast: drawn alone, the facing turns from frame to frame and the poses repeat, no shadow, one direction; SpriteCast keeps one facing and a real step, with a 3D shadow. Below, how SpriteCast works: a sentence describing a girl in a yellow raincoat, with her turnaround - front, side and back; a 3D mannequin walking; the girl drawn over it, then as a knight at Lv 5 and Lv 10 with the same walk; her fighting with a sword, a lightning dash and a pistol; a university student walking in 8 directions with shadows; four chibi pixel-art characters; and the girl in a side-scrolling game, ready for Godot, Unity, Phaser and Aseprite](docs/hero.gif)

<p align="center"><i>Top left: GPT asked for a walk, as it came out. Everything else: SpriteCast's own output.</i></p>

<p align="center"><b>One illustration in. A game character out.</b><br>
A Claude Code skill that makes 2D game sprites - isometric or side-scrolling, painted or pixel art -<br>
that really walk, fight and cast, at your game's camera angle, each frame with its shadow, ready for your engine.</p>

<p align="center"><a href="https://github.com/Sunghwan0112/spritecast/stargazers"><img src="https://img.shields.io/github/stars/Sunghwan0112/spritecast?style=social" alt="GitHub stars"></a> <a href="https://www.tripo3d.ai"><img src="https://img.shields.io/badge/thanks%20to-Tripo-111111?style=flat" alt="Thanks to Tripo - API credits for the mannequins"></a></p>

<p align="center">
<a href="#what-you-can-make">What you can make</a> ·
<a href="#the-tools">The tools</a> ·
<a href="docs/guide/characters.md">Characters</a> ·
<a href="docs/guide/pixel-art.md">Pixel art</a> ·
<a href="docs/guide/props.md">Props</a> ·
<a href="#cost">Cost</a> ·
<a href="#install">Install</a> ·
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

## What you can make

<p align="center"><img src="docs/fashion-show.gif" alt="The same woman walking down a red carpet toward the camera, seen from above, in four outfits one after another - a sky-blue summer dress, a beige trench coat, an oversized charcoal blazer, a black leather jacket - photographers flashing behind velvet ropes" width="100%"><br><b>Change the clothes, keep the moves.</b> No 3D model of her - every outfit drawn on SpriteCast's 3D mannequin. $0.12 a look.</p>

<p align="center"><img src="docs/body-types.gif" alt="Fifteen mannequins of different builds, each walking beside the character drawn over it, to scale: a toddler, a chibi schoolgirl, a dwarf mechanic, a grandmother, a café owner, a K-pop idol, a jazz singer, a grandfather, an athlete, a chef, a male idol, a model in a gown, a personal trainer, a model in a long coat and a giant bouncer" width="100%"><br><b>20 body types.</b> Each character is drawn over its own mannequin's walk - say <i>"a stout innkeeper"</i> or <i>"a dwarf blacksmith"</i> and the build carries into every frame.</p>

<p align="center"><img src="docs/mannequin-vs-tripo.gif" alt="A cute university student walking seen from above in four diagonal facings, twice: on top drawn on the mannequin, below drawn over a Tripo 3D model of her" width="100%"><br><b>On the mannequin, or with Tripo.</b> Both walk in 8 facings in an iso view. On the mannequin (top, about $0.75) the drawing is richer, but each facing and frame is drawn more on its own, so it is less even: the skirt and her build can shift between facings, and the figure can jitter from frame to frame. Over a Tripo 3D model of her (bottom, about $3) every facing and frame follows one body, more evenly. On the mannequin, the head editor <code>headedit.py</code> helps keep it more even: it shows each facing's walk frames with a neck line under the chin, and you set the head's size by eye, for a whole facing or one frame at a time. Seen from the side the mannequin rarely has these problems, and even a main character will most likely be fine on it; for an iso view, use Tripo.</p>

<p align="center"><img src="docs/tripo-process.png" alt="The Tripo path in four steps: her design, her Tripo 3D model, its walk rendered at the game's camera, and the frame drawn over it" width="80%"><br>With Tripo: the design → her 3D model → its walk at the game's camera → drawn over it.</p>

| | |
|---|---|
| ![walking in 8 facings](docs/character-walk.gif) | ![running, jumping and slashing with an umbrella](docs/actions.gif) |
| **Your art, walking in 8 directions** - one illustration, a shadow under every frame | **86 free moves built in** - run, jump, slash, cast, roll, climb, wave |
| ![Rain Girl in a ready stance, cutting, a lightning dash and a two-handed shot](docs/rain-girl-fight.gif) | ![The chibi knight slashing with a short sword and the chibi mage casting a spell from her open hand](docs/chibi-attack.gif) |
| **Swords, guns and lightning** - 8 weapons in hand, a bolt along the real swing, bullets your game fires | **Attacks and spells** - moves joined into one, 253 pixel effects ready |
| ![Four chibi pixel-art characters walking toward the camera on an isometric floor, each with its shadow](docs/chibi-pixel.gif) | ![a ramen street cart as a 3D model from four sides, and the same four sides as pixel-art sprites](docs/pixel-props.png) |
| **Pixel art** - clean sprites about 100 px tall, every character at one size | **Pixel props from any side**, at the character's scale |
| ![a side-scrolling game: the rain girl at the castle gate with a guard and a herbalist, a stone wolf on the wall-walk](docs/side-game.png) | ![a stone wolf, a boar and a stag walking, each at its own step](docs/creature-walk.gif) |
| **Side-scrollers** - one facing drawn, the other mirrored | **Monsters and townsfolk for $0.18**, no 3D model each |
| ![an orange tabby in a yellow raincoat walking in 8 facings](docs/animal-walk.gif) | ![the rain girl seated on ten different seats](docs/seats.png) |
| **Four-legged animals**, no bought rig | **Sitting** on your own chairs, the armrest in front of her |
| ![a rattan peacock chair as pixel art under the sun, on a grey day, under a bare bulb, a lamp in front and behind it](docs/indoor-shadows.png) | ![a pixel-art tree from two sides swaying in the wind](docs/sway.gif) |
| **Real shadows** - the sun, a grey day, or a lamp you drag | **Wind in the leaves**, bough by bough |

![the same scene: on the left the game before - a square grass tile and a front-on heart and potion from an icon pack; on the right now - a 3D meadow, and the heart and potion made from 3D models at the game's angle, with their shadows](docs/one-angle.png)
<p align="center"><b>Everything from one camera</b> - the hero, the trees, the ground, the potion she picks up. That is what stops a game looking pasted together.</p>

## The tools

You just talk to Claude; these are what it runs for you. All run on your computer - only the drawing goes out to OpenAI.

**Make**

| | |
|---|---|
| `creature.py` | **A character from a sentence.** Drawn on one of 20 mannequins - no 3D model, $0.06 a picture. Monsters or your main character: walks, actions and sitting, from the side or from above. |
| `charpipe.py` | **Your illustration, alive.** Turned into a rigged 3D model, then every frame drawn back in your style. |
| `pixelart.py` | **Any move, as pixel art.** Clean outlines, your palette, every character at one body size. |
| `isoprop.py` · `proppixel.py` | **Any prop from words.** At real size and your game's angle, so things made months apart stand on one floor. |
| `ground.py` | **The ground under it all.** A meadow, a path, puddles - free, nothing to draw. |
| `seat.py` | **Sit her down.** On any chair you made, with what stands in front of her worked out. |

**Move**

| | |
|---|---|
| `compose.py` | **Stitch moves into one.** Stance → cut → stance, wind-up → spell, with no pop between them. |
| `addclip.py` · `motion.py` | **Bring any clip.** FBX, GLB or BVH onto your character; trim, speed up, hold the hit. |
| `dashfx.py` | **A lightning dash.** A lunge carried across in an instant, a bolt left behind. |
| `fxpack.py` | **253 pixel effects** (CC0) - fire, ice, lightning, holy - fitted to your sprites. |
| `propanim.py` · `translucent.py` | **Props that move**, and see-through things: a flame's tips, a ghost's tail. |

**Fix - free, no redrawing**

| | |
|---|---|
| `bodyedit.py` | **Your animation desk.** Every move played into the next: cut, copy and reorder frames, fix a head, toggle each effect frame by frame. |
| `headedit.py` | **Size the head by eye.** Bunny ears, a hat, a headband or long hair taken for head - a head too big or too small, the neck in the face? Fix it here. Facing by facing, walk and standing apart: each frame's neck line under its chin, dragged where it is off; the walk plays beside another character. Works on a mannequin-drawn character seen from above too, and there it is the easiest way to keep the heads even across facings and frames. |
| `pixeledit.py` | **A pixel editor over every frame.** Pick up a face from one frame, paste it on the next, nudge it, place it. |
| `lightedit.py` | **Drag a lamp, watch the shadow follow.** Baked from the 3D model. |
| `touchup.py` · `propedit.py` | **Paint the last touches**; click where a gun's muzzle is. |

**Ship**

| | |
|---|---|
| `export.py` | **Straight into Godot 4, Unity, Phaser 3 or Aseprite.** `play("walk", "south-east")` - and a shot fires its own bullet on the right frame. |
| `manualdraw.py` | **No API key?** Every drawing becomes a copy-paste job for the ChatGPT app - free. |
| `doctor.py` | **Set up in 10 seconds.** Its own venv; your Python left alone. |

Step by step: the [characters](docs/guide/characters.md), [pixel art](docs/guide/pixel-art.md), [props](docs/guide/props.md) and [engines](docs/guide/engines.md) guides, and the [weapons](skills/spritecast/props/README.md).

<a name="cost"></a>
## What it costs

Free and MIT: you pay OpenAI and Tripo directly, nothing goes to the author, and **every paid step shows its cost and waits for your OK**.
A character on the mannequin walking in 8 directions is about **$0.75**; with its own 3D model about **$3**; a prop a few cents. The
3D guides, the moves, the shadows, the ground, the editors and the export cost nothing.

<details><summary>what each one costs</summary>

| | you give | you get | about |
|---|---|---|---|
| **A walking character on a 3D mannequin** | a description and a picture from your game | a walk in 8 facings seen from above (or a side view) - no 3D model made of it | **$0.54** ($0.06 the design + $0.06 a facing) |
| **A walking character** | one illustration | a walk in 8 facings, standing views, a shadow per frame | **$2.9** (drawing $2.1 + Tripo $0.75) |
| **Another action** | a name, or one of the bundled free moves | run, jump, slash, throw... in 8 facings | **$0.8-1.5** an action (a bundled move: no Tripo) |
| **Pixel art** | a character that walks | pixel sprites about 100 px tall | **$1.35** a walk in 8 facings ($0.075 a sheet) |
| **An animal** | one illustration | a four-legged walk in 8 facings | **$2.8** (drawing $2.5 + Tripo $0.30) |
| **A side-scroller's hero** | one illustration | a walk and standing seen from the side, her actions | **$1.1** (drawing $0.33 + Tripo $0.75), each action ~$0.3 |
| **A side-scroller's monster or townsperson** | a description and a picture from your game | a design, a walk on a mannequin, four moments (struck, falling apart) | **$0.18** |
| **Sitting** | a character that walks | seated in 8 facings, placed on your props | **$0.22** (four facings: $0.11); on the mannequin **$0.16** |
| **A prop, or a posed NPC** | a description | a sprite, its shadow, its anchor | **$0.08** (+ $0.09 a further facing) |
| **A pixel-art prop** | a description | pixel sprites from every side, at the pixel character's scale | **$0.28** for one side |

These are the figures each script prints before it spends (1 Tripo credit = $0.01); the bills have come in a little under.

</details>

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
- **More held things** (a staff, a bow) and effects with no held thing (a kick, a footstep's splash).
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
- Settings: `SPRITECAST_MODEL` (the default is `gpt-image-2.6-sunburst`; `gpt-image-2.5-sunburst` draws with the one before) and `SPRITECAST_QUALITY` (`low` | `medium` | `high`). `SPRITECAST_DRAW=nanobanana` draws with Google's Nano Banana 3 instead (a Gemini key in the plugin's settings): people say it is better, but in our tests gpt-image-2.6 still is (weaker on a walk's later sheets, no pixel-art feel), so it stays an option and `pixelart.py` keeps OpenAI.

  ![The same characters drawn by gpt-image-2.6 (left, the default) and Nano Banana 3 (right, an option): painted walks on the mannequin about the same; an 8-direction walk where Nano Banana 3 drifts on frames 5-8; pixel art where gpt keeps the pixel-art feel](docs/gpt-vs-nanobanana.gif)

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

## Thanks

- **[Tripo](https://www.tripo3d.ai)**, for the API credits it gave SpriteCast: the fifteen newest mannequins were modelled and rigged with them.
- **[Quaternius](https://quaternius.com)**, whose free Universal Animation Library 1 and 2 and medieval weapons (CC0) come bundled. If they help you, support Quaternius on [Patreon](https://www.patreon.com/quaternius).
- **[PVFX Foundry](https://nerijs.itch.io/pvfx-foundry)** and **[Kenney](https://kenney.nl)**, for the CC0 effects.

## License
MIT - the code and the examples (pictures, strips and the rain girl's rigged model alike). three.js (bundled in `skills/spritecast/scripts/vendor/three`) is MIT, © three.js authors. The effects in `skills/spritecast/effects/pvfx` are PVFX Foundry by Pixel VFX Studio, CC0 1.0 (its LICENSE.txt there). The moves in `skills/spritecast/motions` are CC0 1.0: Quaternius's Universal Animation Library 1 and 2 (Standard) by Quaternius, and RobotExpressive by Tomás Laulhé (converted by Don McCurdy for three.js) - their license and readme files there. The smooth effects' pictures in `skills/spritecast/effects/smooth` are from Kenney's Particle Pack (kenney.nl), CC0 1.0 (License-Kenney.txt there); the slash bands there were made here. The pistol in `skills/spritecast/props` was made with Tripo from words and is MIT with the rest; the other weapons there are Quaternius's Low Poly Medieval Weapons, CC0 1.0 (its README there).
