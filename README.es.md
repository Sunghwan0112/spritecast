<h1 align="center"><img src="docs/banner.gif" alt="SpriteCast" width="100%"></h1>

![Arriba, solo GPT y Nano Banana frente a SpriteCast: solos, la orientación cambia en cada fotograma y las poses se repiten, sin sombra, en una dirección; SpriteCast mantiene la orientación y un paso real, con sombra 3D. Abajo: una frase que describe a una niña con impermeable amarillo, con su turnaround - de frente, de lado y de espaldas; un maniquí 3D caminando; la niña dibujada encima, y luego como caballero en Lv 5 y Lv 10 con el mismo paso; peleando con espada, una embestida de rayo y una pistola; una estudiante universitaria caminando en 8 direcciones con sombra; cuatro personajes chibi en pixel art; y la niña en un juego de scroll lateral, lista para Godot, Unity, Phaser y Aseprite](docs/hero.es.gif)

<p align="center"><i>Arriba a la izquierda: lo que salió al pedirle a GPT una caminata. Todo lo demás sale de SpriteCast.</i></p>

<p align="center"><b>Entra una ilustración. Sale un personaje de juego.</b><br>
Una skill de Claude Code que crea sprites 2D para juegos - isométricos o de scroll lateral, pintados o en pixel art -<br>
que de verdad caminan, luchan y lanzan hechizos, con el ángulo de cámara de tu juego, cada fotograma con su sombra, listos para tu motor.</p>

<p align="center"><a href="https://github.com/Sunghwan0112/spritecast/stargazers"><img src="https://img.shields.io/github/stars/Sunghwan0112/spritecast?style=social" alt="GitHub stars"></a> <a href="https://www.tripo3d.ai"><img src="https://img.shields.io/badge/thanks%20to-Tripo-111111?style=flat" alt="Gracias a Tripo - créditos de API para los maniquíes"></a></p>

<p align="center">
<a href="#lo-que-puedes-hacer">Lo que puedes hacer</a> ·
<a href="#las-herramientas">Las herramientas</a> ·
<a href="docs/guide/es/characters.md">Personajes</a> ·
<a href="docs/guide/es/pixel-art.md">Pixel art</a> ·
<a href="docs/guide/es/props.md">Props</a> ·
<a href="#cost">Precio</a> ·
<a href="#instalación">Instalación</a> ·
<a href="README.md">English</a> · <a href="README.ko.md">한국어</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.pt-BR.md">Português</a>
</p>

```
claude plugin marketplace add Sunghwan0112/spritecast
claude plugin install spritecast@spritecast
```

Luego solo pide: *"Aquí está mi personaje (hero.png). Haz que camine en 8 direcciones."*
**Para probarlo gratis, sin clave**, pídele a Claude *"prueba SpriteCast"*.

Un modelo de imagen (el de OpenAI, con tu propia clave) hace el dibujo. El cuerpo, el movimiento, el ángulo y la sombra salen del 3D, así que
cada fotograma es la misma persona, y de verdad camina.

## Lo que puedes hacer

<p align="center"><img src="docs/fashion-show.gif" alt="La misma mujer camina por una alfombra roja hacia la cámara, vista desde arriba, con cuatro conjuntos uno tras otro - un vestido celeste, una gabardina beige, un blazer gris oscuro oversize, una chaqueta de cuero negra - con fotógrafos disparando flashes tras cordones de terciopelo" width="100%"><br><b>Cambia la ropa, conserva los movimientos.</b> Sin un modelo 3D de ella: cada conjunto se dibuja sobre el maniquí 3D de SpriteCast. $0.12 por look.</p>

<p align="center"><img src="docs/body-types.gif" alt="Quince maniquíes de complexiones distintas, cada uno caminando junto al personaje dibujado encima, a escala: un niño pequeño, una colegiala chibi, un mecánico enano, una abuela, la dueña de un café, una idol de K-pop, una cantante de jazz, un abuelo, una atleta, un chef, un idol masculino, una modelo con vestido, un entrenador personal, un modelo con abrigo largo y un portero gigante" width="100%"><br><b>20 complexiones.</b> Cada personaje se dibuja sobre la caminata de su maniquí. Di <i>"a stout innkeeper"</i> o <i>"a dwarf blacksmith"</i> y la complexión se mantiene en cada fotograma.</p>

<p align="center"><img src="docs/mannequin-vs-tripo.gif" alt="Una estudiante universitaria adorable caminando vista desde arriba en cuatro orientaciones diagonales, dos veces: arriba dibujada sobre el maniquí, abajo sobre un modelo 3D suyo hecho con Tripo" width="100%"><br><b>Sobre el maniquí, o con Tripo.</b> Las dos caminan en 8 orientaciones en vista isométrica. Sobre el maniquí (arriba, unos $0.75) el dibujo es más vistoso, pero cada orientación y fotograma se dibuja más por su cuenta, así que es menos uniforme: la falda y la complexión pueden cambiar entre orientaciones y la figura puede dar saltitos de un fotograma a otro. Sobre un modelo 3D suyo hecho con Tripo (abajo, unos $3) todas las orientaciones y fotogramas siguen un mismo cuerpo, de forma más uniforme. Con el maniquí, el editor de cabezas <code>headedit.py</code> ayuda a mantenerlo más uniforme: muestra los fotogramas del andar de cada orientación con una línea del cuello bajo la barbilla, y ajustas el tamaño de la cabeza a ojo, para toda la orientación o fotograma a fotograma. Vista de lado, el maniquí rara vez tiene estos problemas, y hasta un personaje principal probablemente quedará bien; para una vista isométrica, usa Tripo.</p>

<p align="center"><img src="docs/tripo-process.png" alt="El camino con Tripo en cuatro pasos: su diseño, su modelo 3D de Tripo, el andar renderizado con la cámara del juego y el fotograma dibujado encima" width="80%"><br>Con Tripo: el diseño → su modelo 3D → el andar con la cámara del juego → dibujado encima.</p>

| | |
|---|---|
| ![caminando en 8 orientaciones](docs/character-walk.gif) | ![corriendo, saltando y dando tajos con un paraguas](docs/actions.gif) |
| **Tu arte, caminando en 8 direcciones** - una ilustración, una sombra bajo cada fotograma | **86 movimientos gratuitos incluidos** - correr, saltar, dar tajos, lanzar hechizos, rodar, trepar, saludar |
| ![La chica de la lluvia en guardia, cortando, una embestida de rayo y un disparo a dos manos](docs/rain-girl-fight.gif) | ![El caballero chibi atacando con una espada corta y la maga chibi lanzando un hechizo con la mano abierta](docs/chibi-attack.gif) |
| **Espadas, pistolas y rayos** - 8 armas en la mano, un rayo que sigue el golpe real, balas que dispara tu juego | **Ataques y hechizos** - movimientos unidos en uno, 253 efectos de píxel listos |
| ![Cuatro personajes chibi en pixel art caminando hacia la cámara sobre un suelo isométrico, cada uno con su sombra](docs/chibi-pixel.gif) | ![un carrito de ramen callejero como modelo 3D desde cuatro lados, y esos mismos cuatro lados como sprites en pixel art](docs/pixel-props.es.png) |
| **Pixel art** - sprites limpios de unos 100 px de alto, todos los personajes del mismo tamaño | **Props en píxeles desde cualquier lado**, a la escala del personaje |
| ![un juego de scroll lateral: la chica de la lluvia en la puerta del castillo con un guardia y una herbolaria, un lobo de piedra en el adarve](docs/side-game.png) | ![un lobo de piedra, un jabalí y un ciervo andando, cada uno a su paso](docs/creature-walk.gif) |
| **Scroll lateral** - se dibuja una orientación, la otra es su espejo | **Monstruos y aldeanos por $0.18**, sin un modelo 3D para cada uno |
| ![un gato atigrado naranja con impermeable amarillo caminando en 8 orientaciones](docs/animal-walk.gif) | ![la chica de la lluvia sentada en diez asientos distintos](docs/seats.png) |
| **Animales de cuatro patas**, sin comprar un rig | **Sentarse** en tus propias sillas, con el reposabrazos delante de ella |
| ![una silla pavo real de ratán en pixel art bajo el sol, un día gris, una bombilla desnuda, una lámpara delante y detrás](docs/indoor-shadows.png) | ![un árbol en pixel art desde dos lados meciéndose con el viento](docs/sway.gif) |
| **Sombras reales** - el sol, un día gris o una lámpara que arrastras tú | **Viento en las hojas**, rama a rama |

![la misma escena: a la izquierda el juego antes - una baldosa de hierba cuadrada y un corazón y una poción de frente de un pack de iconos; a la derecha ahora - un prado 3D, y el corazón y la poción hechos con modelos 3D al ángulo del juego, con sus sombras](docs/one-angle.png)
<p align="center"><b>Todo desde una misma cámara</b>: la heroína, los árboles, el suelo, la poción que recoge. Eso es lo que evita que un juego parezca un collage.</p>

## Las herramientas

Tú solo hablas con Claude; esto es lo que ejecuta por ti. Todo corre en tu ordenador: solo el dibujo sale hacia OpenAI.

**Crear**

| | |
|---|---|
| `creature.py` | **Un personaje a partir de una frase.** Dibujado sobre uno de los 20 maniquíes: sin modelo 3D, $0.06 por imagen. Monstruos o tu protagonista: caminatas, acciones y sentarse, de lado o desde arriba. |
| `charpipe.py` | **Tu ilustración, con vida.** Convertida en un modelo 3D con rig, y cada fotograma redibujado con tu estilo. |
| `pixelart.py` | **Cualquier movimiento, en pixel art.** Contornos limpios, tu paleta, todos los personajes con el mismo tamaño de cuerpo. |
| `isoprop.py` · `proppixel.py` | **Cualquier prop a partir de palabras.** A tamaño real y con el ángulo de tu juego, para que cosas hechas con meses de diferencia pisen el mismo suelo. |
| `ground.py` | **El suelo bajo todo.** Un prado, un camino, charcos: gratis, nada que dibujar. |
| `seat.py` | **Siéntala.** En cualquier silla que hayas hecho, con lo que queda delante de ella ya resuelto. |

**Mover**

| | |
|---|---|
| `compose.py` | **Une movimientos en uno.** Guardia → corte → guardia, carga → hechizo, sin saltos entre ellos. |
| `addclip.py` · `motion.py` | **Trae cualquier clip.** FBX, GLB o BVH sobre tu personaje; recórtalo, acelera, congela el golpe. |
| `dashfx.py` | **Una embestida de rayo.** Una estocada que cruza en un instante y deja un rayo detrás. |
| `fxpack.py` | **253 efectos de píxel** (CC0) - fuego, hielo, rayo, sagrado - ajustados a tus sprites. |
| `propanim.py` · `translucent.py` | **Props que se mueven**, y cosas transparentes: las puntas de una llama, la cola de un fantasma. |

**Arreglar - gratis, sin redibujar**

| | |
|---|---|
| `bodyedit.py` | **Tu mesa de animación.** Cada movimiento enlazado con el siguiente: corta, copia y reordena fotogramas, arregla una cabeza, activa cada efecto fotograma a fotograma. |
| `headedit.py` | **Ajusta la cabeza a ojo.** ¿Orejas de conejo, un sombrero, una diadema o el pelo largo tomados por cabeza, y la cabeza sale grande o pequeña, o el cuello en la cara? Arréglalo aquí. Orientación por orientación, caminar y de pie por separado: la línea del cuello bajo la barbilla en cada fotograma, arrastrada donde se desvía; el andar se reproduce junto a otro personaje. También sirve para un personaje dibujado sobre el maniquí visto desde arriba, y ahí es la forma más fácil de mantener las cabezas iguales entre orientaciones y fotogramas. |
| `pixeledit.py` | **Un editor de píxeles sobre cada fotograma.** Toma una cara de un fotograma, pégala en el siguiente, muévela, colócala. |
| `lightedit.py` | **Arrastra una lámpara y la sombra la sigue.** Horneada desde el modelo 3D. |
| `touchup.py` · `propedit.py` | **Pinta los últimos retoques**; haz clic donde está la boca del cañón de una pistola. |

**Al juego**

| | |
|---|---|
| `export.py` | **Directo a Godot 4, Unity, Phaser 3 o Aseprite.** `play("walk", "south-east")` - y un disparo lanza su propia bala en el fotograma justo. |
| `manualdraw.py` | **¿Sin clave de API?** Cada dibujo se vuelve un copiar y pegar en la app de ChatGPT: gratis. |
| `doctor.py` | **Listo en 10 segundos.** Su propio venv; tu Python, intacto. |

Paso a paso: las guías de [personajes](docs/guide/es/characters.md), [pixel art](docs/guide/es/pixel-art.md), [props](docs/guide/es/props.md) y [motores](docs/guide/engines.md) (en inglés), y las [armas](skills/spritecast/props/README.md) (en inglés).

<a name="cost"></a>
## Lo que cuesta

Gratis y MIT: pagas a OpenAI y a Tripo directamente, al autor no le llega nada, y **cada paso de pago muestra su coste y espera tu OK**.
Un personaje sobre el maniquí caminando en 8 direcciones cuesta unos **$0.75**; con su propio modelo 3D, unos **$3**; un prop, unos centavos.
Las guías 3D, los movimientos, las sombras, el suelo, los editores y la exportación no cuestan nada.

<details><summary>lo que cuesta cada cosa</summary>

| | das | recibes | aprox. |
|---|---|---|---|
| **Un personaje que camina, sobre un maniquí 3D** | una descripción y una imagen de tu juego | un andar en 8 orientaciones visto desde arriba (o de lado), sin hacerle un modelo 3D propio | **$0.54** ($0.06 el diseño + $0.06 por orientación) |
| **Un personaje que camina** | una ilustración | un paseo en 8 direcciones, vistas de pie, una sombra por fotograma | **$2.9** (dibujo $2.1 + Tripo $0.75) |
| **Otra acción** | un nombre, o uno de los movimientos gratuitos incluidos | correr, saltar, cortar, lanzar... en 8 direcciones | **$0.8-1.5** por acción (un movimiento incluido: sin Tripo) |
| **Pixel art** | un personaje que camina | sprites de unos 100 px de alto | **$1.35** un paseo en 8 direcciones ($0.075 por hoja) |
| **Un animal** | una ilustración | un paseo a cuatro patas en 8 direcciones | **$2.8** (dibujo $2.5 + Tripo $0.30) |
| **El protagonista de un juego de scroll lateral** | una ilustración | un andar y la vista de pie vistos de lado, sus acciones | **$1.1** (dibujo $0.33 + Tripo $0.75), cada acción ~$0.3 |
| **Un monstruo o alguien del pueblo de un juego de scroll lateral** | una descripción y una imagen de tu juego | un diseño, un andar sobre un maniquí, cuatro momentos (recibir un golpe, deshacerse) | **$0.18** |
| **Sentarse** | un personaje que camina | sentado en 8 direcciones, sobre tus objetos | **$0.22** (cuatro direcciones: $0.11); sobre el maniquí **$0.16** |
| **Un objeto o un NPC en pose** | una descripción | un sprite, su sombra, su ancla | **$0.08** (+ $0.09 por dirección extra) |
| **Un objeto en pixel art** | una descripción | sprites desde cada lado, a la escala del personaje pixel | **$0.28** por un lado |

Son las cifras que cada script muestra antes de gastar (1 crédito de Tripo = $0.01); las facturas han salido un poco por debajo.

</details>

## Por qué funciona

Un modelo de imagen no puede mantener un cuerpo y una pose de un fotograma al siguiente. Si le pides una caminata con palabras, te da ocho dibujos bonitos
que no caminan:

| GPT solo | SpriteCast |
|---|---|
| la misma pierna delante en los ocho fotogramas | las piernas salen de una caminata 3D |
| los brazos se sacuden al azar | los brazos se balancean contra las piernas |
| la cámara a la altura de los ojos | la cámara de tu juego (30° hacia abajo por defecto) |
| sin sombra | la propia sombra del cuerpo 3D, fotograma a fotograma |

Así que SpriteCast nunca se lo pide. **El 3D hace el movimiento; el modelo de imagen solo vuelve a dibujar** cada fotograma renderizado con el aspecto
de tu ilustración. Después, cada dibujo se ajusta de nuevo sobre su render y se compara con él: un fotograma dibujado en otra pose se marca y se puede
volver a dibujar, nunca se fuerza para que encaje. Los props funcionan igual, con bloques a tamaño real en lugar del rig, así que props hechos en
momentos distintos encajan en un mismo suelo, todos con la misma luz.

## Hecho con SpriteCast

Dos juegos pequeños hechos como ejemplo, cada uno en más o menos un día, con todas sus imágenes hechas con SpriteCast: para mostrar lo que puedes construir con él.

### Rain Girl: pixel art isométrico

<p align="center"><a href="https://sunghwan0112.github.io/rain-girl/"><img src="docs/rain-girl-play.gif" alt="Rain Girl: una niña con impermeable amarillo entre árboles, rocas y arbustos en pixel art, con monstruos de fuego rojos, verdes y morados y suelo en llamas" width="100%"></a></p>

<p align="center"><a href="https://sunghwan0112.github.io/rain-girl/"><b>▶ Juégalo en el navegador</b></a> &nbsp;·&nbsp; <a href="https://github.com/Sunghwan0112/rain-girl">el código del juego</a><br>Sin instalar nada y sin cuenta.</p>

<p align="center"><i>Rain Girl, un pequeño juego de acción en pixel art: una niña con impermeable amarillo apaga monstruos de
fuego con el agua de su paraguas antes de que arda el bosque.</i></p>

- **La chica y el bosque:** modelos de Tripo renderizados con la cámara del juego (2:1, 30° hacia abajo) y redibujados como pixel art de 96 px: su caminar, sus ataques y el agua en cuatro direcciones, y siete props desde cuatro lados cada uno, todos con la luz del mismo lado.
- **Los efectos** son de [PVFX Foundry](https://nerijs.itch.io/pvfx-foundry) (CC0), que viene con SpriteCast: 253, y `fxpack.py` para ajustar uno a tus sprites.
- Más - los props, el combo, los efectos de cerca: [cómo se hizo](docs/guide/rain-girl.md) (en inglés).

### The Castle Wall: un juego de scroll lateral

<p align="center"><a href="https://sunghwan0112.github.io/rain-girl-castle-wall/"><img src="docs/castle-wall-play.gif" alt="The Castle Wall: la chica de la lluvia corta dos veces un charco en la puerta del castillo, sube al nivel 5 y se pone una armadura de caballera, luego sigue andando y vuelve a cortar - un guardia y una herbolaria junto a la puerta, un lobo de piedra en el adarve, lluvia" width="100%"></a></p>

<p align="center"><a href="https://sunghwan0112.github.io/rain-girl-castle-wall/"><b>▶ Juégalo en el navegador</b></a> &nbsp;·&nbsp; <a href="https://github.com/Sunghwan0112/rain-girl-castle-wall">el código del juego, y cómo se hizo cada imagen</a><br>Sin instalar nada y sin cuenta.</p>

La misma chica en un mundo pintado de desplazamiento lateral, cazando lo que la lluvia ha despertado en una muralla. Todos - la heroína en tres aspectos según sube de nivel, cinco monstruos, tres aldeanos - están dibujados sobre el maniquí de SpriteCast, sin modelo 3D propio; el escenario está pintado en 2D. Cómo: [Un juego de scroll lateral](docs/guide/es/characters.md#un-juego-de-scroll-lateral-una-orientación-y-monstruos-dibujados-en-2d).

## Las guías

Todo lo que va después del resumen, paso a paso:

- **[Personajes: caminar, acciones, efectos, sentarse, retoques a mano](docs/guide/es/characters.md)** - caminar en 8 orientaciones o de lado, sobre el maniquí o un modelo 3D; animales; monstruos dibujados en 2D; acciones, efectos y uniones; sentarse; retoques a mano
- **[Pixel art: personajes, props, luz, viento y suelo](docs/guide/es/pixel-art.md)** - personajes y props en pixel art, colores y paletas, el editor de píxeles, luz, sombra y viento del modelo 3D, el suelo
- **[Props y escenario, personajes en pose, sombras y cámaras](docs/guide/es/props.md)** - props y escenario, una sesión, ejemplos, primero un modelo de Tripo, personajes en pose a partir de palabras, sombras que coinciden, cámaras
- **[Engines (English)](docs/guide/engines.md)** - Godot, Phaser, Unity, Aseprite; cómo funciona; problemas; qué envía (en inglés)
- **[Rain Girl](docs/guide/rain-girl.md)** - cómo se hizo el juego Rain Girl (en inglés)

## Instalación

En una terminal:
```
claude plugin marketplace add Sunghwan0112/spritecast
claude plugin install spritecast@spritecast
```
o dentro de Claude Code: `/plugin marketplace add Sunghwan0112/spritecast`, y luego `/plugin install spritecast@spritecast`.

**Además solo necesitas** Python 3.9+ y un navegador (Chrome, o Edge: todo Windows lo trae). La primera vez, Claude ejecuta la comprobación
de instalación (`doctor.py --fix`): crea su propio venv en `~/.cache/spritecast/` con los pocos paquetes necesarios (unos 10 s), no toca tu Python
y te dice para qué sirve cada cosa. No hay nada que instalar a mano.

| qué | para qué | ¿necesario? |
|---|---|---|
| Python 3.9+ | ejecuta los scripts | sí |
| playwright + Chrome o Edge | renderiza la guía 3D en tu ordenador (gratis) | sí (se instala por ti; se usa un navegador que ya tengas) |
| `OPENAI_API_KEY` | dibujar | para dibujar |
| `TRIPO_API_KEY` | un modelo 3D: el de un personaje que camina (con su rig y su caminata), o el de un prop para más detalle | para personajes que caminan; no para props hechos con bloques, personajes en pose ni `creature.py` |

**Pruébalo primero, gratis, sin clave:** pídele a Claude *"prueba SpriteCast"*. Renderiza en tu ordenador la guía de uno de los ejemplos y
la termina con el dibujo que venía con el ejemplo, así ves todo el proceso antes de pagar nada.

<details>
<summary><b>Claves: dónde van, y la verificación de OpenAI</b></summary>

Claves: **en los ajustes del plugin.** Cuando activas SpriteCast, Claude Code te las pide (`/plugin` → SpriteCast → configure,
para cambiarlas más tarde): la clave de OpenAI, y la de Tripo si haces personajes que caminan - de la plataforma de API de Tripo, donde se compran los créditos de API
(75 por personaje, 30 por animal). Se guardan en el almacén de credenciales de tu sistema, enmascaradas, y se pasan a los scripts de SpriteCast cuando empieza una sesión. Una clave que ya esté en tu
entorno sigue funcionando cuando los ajustes no tienen ninguna:

```bash
export OPENAI_API_KEY=sk-...          # macOS / Linux (add it to ~/.zshrc or ~/.bashrc to keep it)
```
```powershell
setx OPENAI_API_KEY "sk-..."          # Windows (then open a new terminal)
```
En Windows, los ajustes solo llegan a los scripts cuando Claude Code ejecuta sus comandos en Git Bash (lo que hace por defecto si Git está instalado); en
PowerShell usa el entorno. En los dos casos, configura o cambia una clave antes de iniciar Claude Code: una configurada mientras se ejecuta solo se ve
tras reiniciar. Tu clave se queda en tu ordenador; solo se envía a OpenAI.

OpenAI puede pedirte que verifiques tu organización antes de que una clave pueda usar modelos de imagen (platform.openai.com → Settings →
Organization): hazlo una vez antes de tu primer dibujo.

</details>

<details>
<summary><b>Ejecutar los scripts tú mismo</b></summary>

Claude los ejecuta por ti. Para ejecutarlos a mano desde un clon de este repo, usa el Python que `doctor.py` imprime en su última línea
(`PYTHON=...`); después de `--fix` es `~/.cache/spritecast/venv/bin/python` (Windows:
`%USERPROFILE%\.cache\spritecast\venv\Scripts\python.exe`). Un `python` normal puede no tener los paquetes (`No module named ...`):
```bash
python3 skills/spritecast/scripts/doctor.py --fix
PYTHON=$(python3 skills/spritecast/scripts/doctor.py | sed -n 's/^PYTHON=//p')
$PYTHON skills/spritecast/scripts/isoprop.py --help
```
En Windows, en PowerShell:
```powershell
python skills/spritecast/scripts/doctor.py --fix
$PYTHON = "$env:USERPROFILE\.cache\spritecast\venv\Scripts\python.exe"
& $PYTHON skills/spritecast/scripts/isoprop.py --help
```

</details>

Todo se ejecuta en tu ordenador salvo el dibujo (OpenAI) y los modelos 3D (Tripo, o Meshy si lo eliges).
[Qué se envía adónde y qué se descarga](docs/guide/engines.md#what-it-sends-and-fetches) (en inglés).

## Hoja de ruta

Lo que está previsto a continuación, más o menos en este orden (sin fechas: cambia según los comentarios):
- **Poses ajustadas a cada asiento, y montar**: una pose por asiento, y personajes en carros y vehículos.
- **Objetos que giran**: un vehículo que gira suave en vez de saltar entre 8 orientaciones.
- **Versiones nocturnas**: una máscara de lo que da luz (ventanas, bombillas, neón), para que tu motor lo ilumine de noche.
- **Objetos atravesables, automáticos**: la pieza delantera calculada desde la guía 3D (hoy se pinta en la página de retoque).
- **Más cosas que sostener** (un bastón, un arco) y efectos sin objeto (una patada, el chapoteo de un paso).
- **Sprites pequeños**: el diseño pequeño desde el normal en un paso, y una cara a 32 px sin retoque.
- **Exportación a motores para los sets de píxeles.**

Consulta [CHANGELOG.md](CHANGELOG.md) para ver qué cambió en cada versión.

## Comentarios

Los comentarios deciden lo que viene después, y lo que cambió gracias a ellos se marca en el changelog.
- **Algo se rompió**: abre un [issue](https://github.com/Sunghwan0112/spritecast/issues/new/choose) con el formulario de bug: tu sistema operativo, la versión de Python,
  el comando y el mensaje son lo que más ayuda.
- **Una idea o una función que falta**: el formulario de funciones en [issues](https://github.com/Sunghwan0112/spritecast/issues/new/choose).
- **Enseña lo que has hecho, o pregunta cómo**: [Discussions](https://github.com/Sunghwan0112/spritecast/discussions).

## Notas
- El resultado es tuyo.
- Deja fuera de las descripciones las marcas reales, los logotipos y los personajes de juegos existentes.
- No uses la obra de un artista vivo como imagen de estilo sin su permiso.
- Una `photo` para el parecido de un personaje: solo de alguien que lo haya aceptado.
- Ajustes: `SPRITECAST_MODEL` (el valor por defecto es `gpt-image-2.6-sunburst`; con `gpt-image-2.5-sunburst` dibuja el modelo anterior) y `SPRITECAST_QUALITY` (`low` | `medium` | `high`). Con `SPRITECAST_DRAW=nanobanana` dibuja Nano Banana 3 de Google (con una clave de Gemini en los ajustes del plugin): se dice que es mejor, pero en nuestras pruebas gpt-image-2.6 todavía lo es (más débil en las hojas posteriores de un paseo, sin aspecto de pixel art), así que queda como opción y `pixelart.py` sigue con OpenAI.

  ![Los mismos personajes dibujados por gpt-image-2.6 (izquierda, por defecto) y Nano Banana 3 (derecha, opción): los paseos ilustrados sobre el maniquí, casi iguales; en el paseo en 8 direcciones Nano Banana 3 se desvía en los fotogramas 5-8; en pixel art, gpt conserva el aspecto de pixel art](docs/gpt-vs-nanobanana.gif)

## Preguntas frecuentes
- **¿Cuánto cuesta?** Mira [lo que cuesta cada cosa](#cost), cerca del principio.
- **¿Qué claves necesito?** `OPENAI_API_KEY` para dibujar, `TRIPO_API_KEY` para personajes que caminan y animales (Meshy opcional). Dónde
  van, y la verificación de OpenAI: [Claves](#instalación).
- **¿No es esto arte con IA?** Sí: un modelo de imagen hace la pintura; el tamaño, el ángulo de cámara, la caminata y las sombras salen del 3D
  ([Por qué funciona](#por-qué-funciona)). Puedes dar tu propio arte como estilo, o poner `"draw": false` para que los renders 3D sean los fotogramas
  ([Sin dibujo](docs/guide/es/characters.md#sin-dibujo-los-renders-3d-como-fotogramas)).
- **¿Tengo que dibujar el pixel art fotograma a fotograma?** No. El modelo de imagen dibuja los fotogramas a partir de los renders 3D y la limpieza es
  automática; lo que queda son unos pocos píxeles por fotograma en el [editor de píxeles](docs/guide/es/pixel-art.md#pixel-art-tamaño-arcade).
- **¿Qué no hace?** Los personajes que caminan parten de una ilustración de frente, erguidos. El pixel art funciona a 96 px, y a 64 px para un personaje
  diseñado pequeño; un juego de 32 px se genera a partir del de 64, con caras más toscas. Revisa tú los resultados:
  la comprobación del contorno no ve una cabeza girada hacia el lado equivocado.
- **¿Qué motor?** Cualquiera que acepte PNG: recibes el sprite, su sombra y el ancla en JSON, y archivos listos para Godot,
  Unity, Phaser y Aseprite ([motores](docs/guide/engines.md), en inglés).

## Agradecimientos

- **[Tripo](https://www.tripo3d.ai)**, por los créditos de API que dio a SpriteCast: los quince maniquíes más nuevos se modelaron y riggearon con ellos.
- **[Quaternius](https://quaternius.com)**, cuya Universal Animation Library 1 y 2 y armas medievales, libres (CC0), vienen incluidas. Si te sirven, apoya a Quaternius en [Patreon](https://www.patreon.com/quaternius).
- **[PVFX Foundry](https://nerijs.itch.io/pvfx-foundry)** y **[Kenney](https://kenney.nl)**, por los efectos CC0.

## Licencia
MIT: el código y los ejemplos (imágenes, tiras y el modelo con rig de la chica de la lluvia por igual). three.js (incluido en `skills/spritecast/scripts/vendor/three`) es MIT, © three.js authors. Los efectos de `skills/spritecast/effects/pvfx` son PVFX Foundry de Pixel VFX Studio, CC0 1.0 (su LICENSE.txt allí). Los movimientos de `skills/spritecast/motions` son CC0 1.0: la Universal Animation Library 1 y 2 (Standard) de Quaternius, y RobotExpressive de Tomás Laulhé (convertido por Don McCurdy para three.js) - su licencia y readme están allí. Las imágenes de los efectos suaves en `skills/spritecast/effects/smooth` son del Particle Pack de Kenney (kenney.nl), CC0 1.0 (License-Kenney.txt allí); las bandas de corte se hicieron aquí. La pistola en `skills/spritecast/props` se hizo con Tripo a partir de palabras y es MIT como el resto; las demás armas de allí son las Low Poly Medieval Weapons de Quaternius, CC0 1.0 (su README allí).
