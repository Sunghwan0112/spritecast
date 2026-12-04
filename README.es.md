<h1 align="center"><img src="docs/banner.gif" alt="SpriteCast" width="100%"></h1>

![GPT solo: una dirección, siempre la misma pierna delante, sin sombra. SpriteCast: el mismo personaje caminando en ocho direcciones sobre el suelo del juego, cada una con su sombra; sobre el maniquí 3D, un corte con rayo, una embestida de rayo y un disparo; en pixel art; y para un juego de scroll lateral, un lobo de piedra, un ciervo, un guardia, una herbolaria, la heroína, cada uno andando junto al maniquí sobre el que se dibujó, y la heroína en el nivel 10 como caballera](docs/hero.es.gif)

<p align="center"><i>El mismo modelo de imagen, la misma hoja de personaje. Izquierda: lo que salió al pedirle a GPT una caminata. Derecha: lo que aporta el 3D.<br>Abajo: las criaturas y la gente de un juego de scroll lateral - la heroína también -, cada una junto al maniquí liso sobre cuyo andar se dibujó.</i></p>

<p align="center"><b>Entra una ilustración. Sale un personaje de juego.</b><br>
Un generador de sprites 2D para Claude Code, isométricos o de scroll lateral: caminatas en 8 direcciones, acciones y pixel art<br>
con el ángulo de cámara de tu juego, una sombra 3D bajo cada fotograma, los props que van a su lado -<br>
y, sin un modelo 3D de cada uno, personajes, monstruos y gente del pueblo dibujados sobre el maniquí 3D de SpriteCast.</p>

<p align="center"><a href="https://github.com/Sunghwan0112/spritecast/stargazers"><img src="https://img.shields.io/github/stars/Sunghwan0112/spritecast?style=social" alt="GitHub stars"></a> <a href="https://www.tripo3d.ai"><img src="https://img.shields.io/badge/thanks%20to-Tripo-111111?style=flat" alt="Thanks to Tripo - API credits for the mannequins"></a></p>

<p align="center">
<a href="#lo-que-puedes-hacer">Lo que puedes hacer</a> ·
<a href="docs/guide/es/characters.md#personajes-que-caminan">Personajes</a> ·
<a href="docs/guide/es/characters.md#maniquí-un-andar-sobre-el-maniquí-3d-de-spritecast">Maniquí</a> ·
<a href="docs/guide/es/characters.md#un-juego-de-scroll-lateral-una-orientación-y-monstruos-dibujados-en-2d">Scroll lateral</a> ·
<a href="docs/guide/es/pixel-art.md#pixel-art-tamaño-arcade">Pixel art</a> ·
<a href="docs/guide/es/props.md#props-y-escenario">Props</a> ·
<a href="#instalación">Instalación</a> ·
<a href="#preguntas-frecuentes">Preguntas frecuentes</a> ·
<a href="README.md">English</a> · <a href="README.ko.md">한국어</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.pt-BR.md">Português</a>
</p>

![un carrito de ramen callejero como modelo 3D desde cuatro lados, y esos mismos cuatro lados como sprites en pixel art junto al pequeño personaje en píxeles](docs/pixel-props.es.png)

<p align="center"><i>Y cosas, no solo personas: cualquier objeto en pixel art, desde cualquier lado, a la escala del personaje. <a href="docs/guide/es/pixel-art.md#props-en-pixel-art-cualquier-objeto-desde-cualquier-lado">Cómo</a>.</i></p>

```
claude plugin marketplace add Sunghwan0112/spritecast
claude plugin install spritecast@spritecast
```

Luego solo pide: *"Aquí está mi personaje (hero.png). Haz que camine en 8 direcciones."*
**Para probarlo gratis, sin clave**, pídele a Claude *"prueba SpriteCast"*.

Un modelo de imagen (el de OpenAI, con tu propia clave) hace el dibujo. El cuerpo, el movimiento, el ángulo y la sombra salen del 3D, así que
cada fotograma es la misma persona, y de verdad camina.

<h2 align="center">🆕 Ahora se dibuja sobre un maniquí 3D</h2>

<p align="center"><img src="docs/fashion-show.gif" alt="La misma mujer camina por una alfombra roja hacia la cámara, vista desde arriba, con cuatro conjuntos uno tras otro - un vestido celeste, una gabardina beige, un blazer gris oscuro oversize, una chaqueta de cuero negra - con fotógrafos disparando flashes tras cordones de terciopelo" width="100%"><br><i>Una mujer, cuatro looks, sobre una alfombra roja: cada conjunto dibujado sobre la misma caminata del maniquí de mujer, vista desde arriba y viniendo hacia nosotros. Un diseño y una caminata de 8 fotogramas por look, $0.12 cada uno: cambia la ropa, los movimientos se quedan.</i></p>

<p align="center"><b>La gran actualización (0.32).</b> Cada movimiento se dibuja sobre el propio maniquí 3D de SpriteCast - sin hacer un modelo 3D de tu personaje.<br>
El modelo de imagen sigue la pose del maniquí <b>y sus proporciones</b> - su altura, el largo de sus extremidades, su complexión - así que el maniquí decide la forma de tu personaje y cómo se mueve.<br>
Por eso el maniquí es lo más importante, y cada uno se hace con cuidado.<br>
Un paseo, cualquiera de los 86 movimientos gratuitos que vienen con la skill (ataques, un giro, un pulgar arriba), una espada o una pistola en la mano, las poses entre dos movimientos, la estela de un golpe - directo a Godot, Phaser, Unity y Aseprite.<br>
<b>Un juego de guías, tantos aspectos como quieras:</b> Rain Girl sube de nivel - armadura nueva, espada más larga - y cada movimiento sigue igual.</p>

<p align="center"><img src="docs/levelup.gif" alt="Un maniquí 3D liso camina y blande un palo magenta, junto a Rain Girl dibujada tres veces sobre él al subir de nivel - impermeable y paraguas, caballera, caballera superior - cada movimiento igual" width="100%"></p>

<p align="center"><b>¡Gracias a <a href="https://quaternius.com">Quaternius</a>!</b> Su Universal Animation Library 1 y 2, libre (CC0), viene ahora incluida en <code>skills/spritecast/motions</code>: paseos, esperas, combate, granja y más, lista para usar. Si te sirve, apoya a Quaternius en <a href="https://www.patreon.com/quaternius">Patreon</a>.</p>

<p align="center"><b>¿No está entre los 86?</b> Busca el movimiento en <a href="https://www.mixamo.com">Mixamo</a> (gratis con una cuenta de Adobe), descárgalo en FBX (30 fps, Without Skin) y dáselo a SpriteCast: lo pasa al maniquí como los demás. No subas archivos de Mixamo a repositorios públicos.</p>

<p align="center"><img src="docs/rain-girl-fight.gif" alt="La chica de la lluvia en guardia, cortando, una embestida de rayo y un disparo a dos manos" width="72%"><br><i>La chica de la lluvia luchando con movimientos gratuitos: una guardia, el ataque de espada de Quaternius horneado con la guardia en <code>compose.py</code> para que el corte vuelva a ella, una embestida de rayo (<code>dashfx.py</code>) y luego un disparo con la pistola incluida (<code>props/pistol.glb</code>, hecha con Tripo) sujeta con las dos manos. Los cortes llevan el efecto de rayo - un rayo a lo largo de la hoja, un anillo a su alrededor en el corte lateral, una estela del cuerpo, el cuerpo encendido en el golpe y un rayo al suelo en el último, cada tipo activado o no fotograma a fotograma en <code>bodyedit.py</code> - y el disparo, el fogonazo suave y una bala de cobre con una estela naranja (su propio sprite pequeño, que el juego lanza, con un estallido para donde impacta); la boca del cañón se marcó en los fotogramas dibujados en <code>bodyedit.py</code>.</i></p>

<p align="center"><b>Revísalo a ojo y arréglalo sin volver a dibujar.</b> Un modelo de imagen puede dar de vez en cuando un fotograma raro en un movimiento. <code>bodyedit.py</code> reproduce toda la secuencia, un movimiento tras otro, y te deja quitar un fotograma, copiarlo, cambiar el orden, ajustar las proporciones y borrar el blanco sobrante, viendo el resultado al instante.<br>Casi siempre no hay nada que arreglar; cuando lo hay, lo ves y lo corriges aquí en lugar de pagar otro dibujo. El proceso ya iguala automáticamente, hasta cierto punto, las cabezas entre movimientos; si una sigue sin cuadrar, o las piernas o el torso salen de otro largo que en la hoja anterior, también se ajustan aquí: no es mucho trabajo, y con las nuevas versiones de GPT Image las proporciones probablemente se mantendrán mejor de una hoja a otra.<br><img src="docs/bodyedit.png" alt="bodyedit.py: los fotogramas del paseo, el orden de reproducción con mover, copiar y quitar, y todos los movimientos encadenados" width="80%"></p>

<p align="center"><img src="docs/mannequins.gif" alt="Veinte maniquíes lisos caminando en el sitio, uno junto a otro a escala ante una regla de alturas: un bebé, un chibi, un niño, un enano, una niña, un niño, una anciana, una mujer robusta, una mujer idol, una mujer, una mujer curvilínea, un anciano, una mujer musculosa, un hombre robusto, un hombre, un hombre idol, una mujer alta, un hombre musculoso, un hombre alto y un gigante" width="100%"></p>

<p align="center"><img src="docs/people-drawn.gif" alt="Quince personajes modernos de estilo anime caminando en el sitio a escala, uno dibujado sobre cada maniquí nuevo: un bebé con impermeable amarillo, una colegiala chibi, un mecánico enano, una abuela, la dueña de un café, una idol de K-pop, una cantante de jazz de rojo, un abuelo, una atleta, un chef, un idol, una modelo con vestido verde, un entrenador personal, un modelo con abrigo largo y un portero gigante" width="100%"><br><i>Un personaje dibujado sobre cada maniquí nuevo - un diseño y un paseo de 8 cuadros, $0.12 cada uno. La complexión viene del maniquí: la barriga del chef, la espalda encorvada de los abuelos, el paso corto del enano.</i></p>

<p align="center"><img src="docs/wrong-mannequin.gif" alt="Los mismos tres diseños - un mecánico enano, un chef barrigón, una colegiala chibi - caminando junto al maniquí sobre el que se dibujaron: en el adecuado conservan su complexión; en el hombre o la mujer básicos al enano le crecen las piernas, el chef pierde la barriga y la chibi queda con cabeza pequeña y piernas largas" width="90%"><br><b>Por qué importa el maniquí adecuado.</b> El mismo diseño, caminando sobre dos maniquíes: el modelo de imagen sigue las proporciones del maniquí más que las del diseño - sobre el hombre básico al enano le crecen las piernas y el chef pierde la barriga; sobre la mujer la chibi queda con cabeza pequeña y piernas largas. Elige la complexión, o deja que la descripción la elija.</p>

<p align="center"><b>Ahora 20 maniquíes de personas (0.37).</b> Un hombre y una mujer en muchas complexiones - musculosa, robusta, mayor, alta, delgada de idol, curvilínea - y un niño, una niña, un niño pequeño, un bebé, un enano, un gigante y un chibi, además del animal de cuatro patas y el lagarto.<br>El modelo de imagen dibuja tu personaje con la complexión del maniquí: un posadero barrigón sigue barrigón en cada movimiento. Dilo en la descripción - "a stout innkeeper", "an old witch", "a dwarf blacksmith", "a K-pop idol" - y se elige el adecuado, o da <code>"mannequin": "heavy_man"</code>.</p>

<p align="center"><b>¡Gracias a <a href="https://www.tripo3d.ai">Tripo</a>!</b> Gracias por los créditos de API que dio a SpriteCast: los quince maniquíes nuevos se modelaron y riggearon con ellos. ¡Gracias!</p>

<p align="center"><img src="docs/chibi-pixel.gif" alt="Cuatro personajes chibi en pixel art caminando hacia la cámara sobre un suelo isométrico, cada uno con su sombra: una maga con sombrero de bruja, un joven caballero con capa roja, un granjero con sombrero de paja y una comerciante con delantal" width="100%"><br><b>Chibi, como la mayoría de los juegos de píxeles.</b> Cada uno se diseñó sobre el maniquí chibi, luego se hizo sobre su propio modelo 3D (Tripo - el pixel art siempre lleva el suyo) y se dibujó en una orientación, todos con el mismo tamaño de cuerpo (<code>--body 68</code>, para que un sombrero no encoja a quien lo lleva): unos $0.37 y 75 créditos de Tripo cada uno.</p>

<p align="center"><img src="docs/chibi-attack.gif" alt="El caballero chibi atacando con una espada corta y la maga chibi lanzando un hechizo con la mano abierta, con un barrido de espada y un destello arcano en sus dedos, de los efectos de píxel incluidos" width="70%"><br>Sus ataques, con movimientos gratuitos incluidos en SpriteCast: el ataque de espada de Quaternius para el caballero (en la mano, la espada corta CC0 incluida); para la maga, sus movimientos de hechizo (entrada, espera, disparo y salida) unidos en uno (<code>compose.py</code>), lanzado con la mano abierta. El barrido y el destello arcano son efectos de píxel incluidos. Unos $0.22 por movimiento.</p>

**Todo con el mismo ángulo.** Lo que hace que un juego isométrico parezca hecho por IA rara vez es un sprite malo: son cosas vistas desde cámaras distintas, una al lado de otra. Un personaje dibujado desde arriba, de pie sobre una baldosa cuadrada puesta plana, junto a un corazón y una poción de frente sacados de un pack de iconos. Dibuja todo con la misma vista iso y la misma luz - el personaje, los árboles y el suelo, y también el corazón y la poción que recoge, cada uno desde su propio modelo 3D con su sombra - y el juego deja de parecer un collage. (Lo que va pegado a la pantalla, como sus corazones arriba, puede quedar de frente: dibujado desde el mismo corazón 3D.)

![la misma escena: a la izquierda el juego antes - una baldosa de hierba cuadrada y un corazón y una poción de frente de un pack de iconos; a la derecha ahora - un prado 3D, y el corazón y la poción hechos con modelos 3D al ángulo del juego, con sus sombras](docs/one-angle.png)

<a name="cost"></a>Gratis y MIT: pagas a OpenAI y a Tripo directamente (1 crédito de Tripo = $0.01), al autor no le llega nada, y cada paso de pago muestra su coste y espera tu OK. Un personaje que camina cuesta unos **$3** con su propio modelo 3D - o unos **$0.55** dibujado sobre el maniquí 3D de SpriteCast -, un objeto unos centavos y un monstruo de un juego de scroll lateral unos **$0.18**; las guías 3D, el acabado, el suelo (un prado, un camino, charcos), las sombras 3D, las transparencias, las poses de criaturas, el viento, la exportación a Phaser y Godot y la prueba no cuestan nada.

<details><summary>lo que cuesta cada cosa</summary>

| | das | recibes | aprox. |
|---|---|---|---|
| **Un personaje que camina** | una ilustración | un paseo en 8 direcciones, vistas de pie, una sombra por fotograma | **$2.9** (dibujo $2.1 + Tripo $0.75) |
| **Un personaje que camina, sobre un maniquí 3D** | una descripción y una imagen de tu juego | un andar en 8 orientaciones visto desde arriba (o de lado), dibujado sobre el maniquí 3D de SpriteCast, sin hacerle un modelo 3D propio | **$0.54** ($0.06 el diseño + $0.06 por orientación) |
| **Otra acción** | un nombre (Tripo: rápido) o uno de los movimientos gratuitos incluidos (más natural) | correr, saltar, cortar, lanzar... en 8 direcciones | **$0.8-1.5** por acción (dibujo $0.7-1.4 + Tripo $0.10; un movimiento incluido: gratis) |
| **Pixel art** | un personaje que camina | sprites de unos 100 px de alto | **$1.35** un paseo en 8 direcciones ($0.075 por hoja) |
| **Un animal** | una ilustración | un paseo a cuatro patas en 8 direcciones | **$2.8** (dibujo $2.5 + Tripo $0.30) |
| **El protagonista de un juego de scroll lateral** | una ilustración | un andar y la vista de pie vistos de lado (se dibuja una orientación, la otra es su espejo), sus acciones | **$1.1** (dibujo $0.33 + Tripo $0.75), cada acción ~$0.3 |
| **Un monstruo o alguien del pueblo de un juego de scroll lateral** | una descripción y una imagen de tu juego | un diseño, un andar dibujado sobre las poses de un maniquí, una hoja de cuatro momentos (recibir un golpe, deshacerse) | **$0.18** ($0.06 por imagen; sin modelo 3D propio) |
| **Sentarse** | un personaje que camina | sentado en 8 direcciones, sobre tus objetos | **$0.22** (cuatro direcciones: $0.11) |
| **Un objeto o un NPC en pose** | una descripción | un sprite, su sombra, su ancla | **$0.08** (+ $0.09 por dirección extra) |
| **Un objeto en pixel art** | una descripción | sprites desde cada lado, a la escala del personaje pixel | **$0.28** por un lado (Tripo $0.20 + $0.08 por lado) |

Son las cifras que cada script muestra antes de gastar; las facturas han salido un poco por debajo (el dibujo de un objeto: $0.068).

</details>

**¿Sin clave de API? Dibuja a mano en la app de ChatGPT.** `pixelart.py CHAR.json --manual` (o `SPRITECAST_DRAW=manual` para cualquier paso) no llama a la API y no cuesta nada: cada hoja se vuelve una tarea en una página local (127.0.0.1:8790) que muestra qué enviar. En un chat nuevo de ChatGPT (el plan gratuito sirve, dentro de sus límites) envías dos mensajes: primero las imágenes de referencia, a las que solo responde «ready», y luego la guía con el prompt. Guardas la respuesta y se toma sola de tu carpeta de Descargas. Probado con el paseo de la chica de la lluvia: con la guía sola, el mismo personaje en los 8 fotogramas; enviando antes las referencias (3 fotogramas) salieron también los botones del impermeable. Sigue siendo algo más sencillo que con la API, y puede que haya que redibujar uno o dos fotogramas.

## Lo que puedes hacer

![un guardia del castillo caminando en 8 orientaciones visto desde arriba, cada una junto al maniquí liso sobre cuyo andar se dibujó, cada uno con su sombra](docs/mannequin-walk.gif)

<p align="center"><b><a href="docs/guide/es/characters.md#maniquí-un-andar-sobre-el-maniquí-3d-de-spritecast">Maniquí</a></b>: un andar en 8 orientaciones dibujado sobre el maniquí 3D de SpriteCast a partir de un diseño, unos $0.55, sin hacer un modelo 3D del personaje.</p>

| | |
|---|---|
| ![caminando en 8 orientaciones](docs/character-walk.gif) | ![corriendo, saltando y dando tajos con un paraguas](docs/actions.gif) |
| **[Una caminata en 8 orientaciones](docs/guide/es/characters.md#personajes-que-caminan)** a partir de una ilustración, una sombra por fotograma | **[Acciones](docs/guide/es/characters.md#más-acciones-correr-saltar-dar-tajos)**: correr, saltar, dar un tajo, o cualquiera de los 86 movimientos gratuitos incluidos |
| ![sprites en pixel art lanzando bolas de nieve en cinco direcciones sobre un suelo isométrico](docs/pixel-throw.gif) | ![un gato atigrado naranja con impermeable amarillo caminando en 8 orientaciones](docs/animal-walk.gif) |
| **[Pixel art](docs/guide/es/pixel-art.md#pixel-art-tamaño-arcade)**, de unos 100 px de alto, con cosas que se sostienen y se lanzan | **[Animales de cuatro patas](docs/guide/es/characters.md#animales-de-cuatro-patas)**, sin comprar un rig |
| ![la chica de la lluvia sentada en diez asientos distintos](docs/seats.png) | ![guía → sprite](docs/showcase.png) |
| **[Sentarse](docs/guide/es/characters.md#sentarse)** en tus props, con el reposabrazos que queda delante de ella calculado en 3D | **[Props](docs/guide/es/props.md#props-y-escenario)** a su tamaño real, todos en un mismo suelo |
| ![una silla pavo real de ratán en pixel art bajo el sol, un día gris, una bombilla desnuda, una lámpara delante y detrás y una luz grande arriba, sobre un suelo de roble iluminado por cada una - cada sombra horneada desde su modelo 3D, el tejido dejando pasar la luz](docs/indoor-shadows.png) | ![un árbol en pixel art desde dos lados meciéndose con el viento - grupos de hojas moviéndose un píxel cada vez, el tronco quieto, una ráfaga inclinando la copa - y los mismos grupos en colores, sacados de su modelo 3D](docs/sway.gif) |
| **[Sombras horneadas desde el modelo 3D](docs/guide/es/pixel-art.md#light-shadow-wind)**: el sol, un día gris o una lámpara que colocas tú | **[Viento en las hojas](docs/guide/es/pixel-art.md#light-shadow-wind)**, rama a rama, desde el mismo modelo |
| ![un juego de scroll lateral: la niña de la lluvia en la puerta del castillo con un guardia y una herbolaria, un lobo de piedra en el adarve, una nube de tormenta sobre una pasarela de madera](docs/side-game.png) | ![un lobo de piedra, un jabalí y un ciervo andando, cada uno a su paso](docs/creature-walk.gif) |
| **[Un juego de scroll lateral](docs/guide/es/characters.md#un-juego-de-scroll-lateral-una-orientación-y-monstruos-dibujados-en-2d)**: se dibuja una orientación, la otra es su espejo | **[Monstruos y personas dibujados en 2D](docs/guide/es/characters.md#un-juego-de-scroll-lateral-una-orientación-y-monstruos-dibujados-en-2d)** sobre el andar de un maniquí, sin un modelo 3D para cada uno |

## Cosas que puedes pedir

- *"Aquí está mi personaje (hero.png). Haz que camine en 8 direcciones."*
- *"Añade correr y saltar. Y un lanzamiento: aquí tienes un clip (Throw.fbx); ponle una bola de nieve en la mano."*
- *"Nuestro juego es pixel art. Haz que camine y lance como sprites en píxeles, de unos 96 px de alto."*
- *"Haz que se siente, y ponla en este sillón."*
- *"Haz un NPC tendero, un anciano con una chaqueta de punto marrón, en cuatro direcciones."* (una figura en pose: basta con una descripción)
- *"Haz una estantería isométrica, de 1.8 m de alto, llena de libros, en el estilo cozy."*
- *"Estamos haciendo un juego de scroll lateral. Haz que camine y ataque vista de lado."*
- *"Haz un lobo, un jabalí y un guardia del pueblo para él, sin un modelo 3D para cada uno."*
- *"Aquí tienes un prop de mi juego (props/barrel.png). Haz una caja a juego en ese estilo."*

## Por qué funciona

Un modelo de imagen no puede mantener un cuerpo y una pose de un fotograma al siguiente. Si le pides una caminata con palabras, te da ocho dibujos bonitos
que no caminan: la parte izquierda de la imagen de arriba, tal como salió:

| GPT solo | SpriteCast |
|---|---|
| la misma pierna delante en los ocho fotogramas | las piernas salen de una caminata 3D |
| los brazos se sacuden al azar | los brazos se balancean contra las piernas |
| la cámara a la altura de los ojos | la cámara de tu juego (30° hacia abajo por defecto) |
| sin sombra | la propia sombra del cuerpo 3D, fotograma a fotograma |

Así que SpriteCast nunca se lo pide. **El 3D hace el movimiento; el modelo de imagen solo vuelve a dibujar** cada fotograma renderizado con el aspecto
de tu ilustración. Después, cada dibujo se ajusta de nuevo sobre su render y se compara con él: un fotograma dibujado en otra pose se marca y se puede
volver a dibujar, nunca se fuerza para que encaje. Los props funcionan igual, con bloques a tamaño real en lugar del rig.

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

<p align="center"><a href="https://sunghwan0112.github.io/rain-girl-castle-wall/"><img src="docs/castle-wall-play.gif" alt="The Castle Wall: la niña de la lluvia en la puerta del castillo con un guardia y una herbolaria, un lobo de piedra en el adarve, una nube de tormenta sobre una pasarela de madera, lluvia" width="100%"></a></p>

<p align="center"><a href="https://sunghwan0112.github.io/rain-girl-castle-wall/"><b>▶ Juégalo en el navegador</b></a> &nbsp;·&nbsp; <a href="https://github.com/Sunghwan0112/rain-girl-castle-wall">el código del juego, y cómo se hizo cada imagen</a><br>Sin instalar nada y sin cuenta.</p>

La misma chica en un mundo pintado de desplazamiento lateral, cazando lo que la lluvia ha despertado en una muralla. Todos - la heroína en tres aspectos según sube de nivel, cinco monstruos, tres aldeanos - están dibujados sobre el maniquí de SpriteCast, sin modelo 3D propio; el escenario está pintado en 2D. Cómo: [Un juego de scroll lateral](docs/guide/es/characters.md#un-juego-de-scroll-lateral-una-orientación-y-monstruos-dibujados-en-2d).

## Las guías

Todo lo que va después del resumen, paso a paso:

- **[Personajes: caminar, acciones, efectos, sentarse, retoques a mano](docs/guide/es/characters.md)** - caminar en 8 orientaciones o de lado, sobre el maniquí o un modelo 3D; animales; monstruos dibujados en 2D; acciones, efectos y uniones; sentarse; retoques a mano
- **[Pixel art: personajes, props, luz, viento y suelo](docs/guide/es/pixel-art.md)** - personajes y props en pixel art, colores y paletas, el editor de píxeles, luz, sombra y viento del modelo 3D, el suelo
- **[Props y escenario, personajes en pose, sombras y cámaras](docs/guide/es/props.md)** - props y escenario, una sesión, ejemplos, primero un modelo de Tripo, personajes en pose a partir de palabras, sombras que coinciden, cámaras
- **[Engines (English)](docs/guide/engines.md)** - Godot, Phaser, Unity, Aseprite; cómo funciona; problemas; qué envía (en inglés)
- **[Rain Girl](docs/guide/rain-girl.md)** - cómo se hizo el juego Rain Girl (en inglés)

## Llevarlo a tu motor

`export.py <name>/out` (gratis) escribe archivos listos para **Godot 4, Unity, Phaser 3 y Aseprite**: el cuerpo, su sombra y el efecto del golpe, reproducidos por nombre (`play("walk", "south-east")`). Los objetos se exportan a Phaser y Godot con su sombra, luz, viento y colisión. O lee tú mismo los números de `sprite.json` / `character.json`. **[docs/guide/engines.md](docs/guide/engines.md)** (en inglés) - también cómo funciona paso a paso, soluciones a errores comunes y qué se envía adónde.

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

<details>
<summary><b>Ejecutar los scripts tú mismo</b></summary>

**Ejecutar los scripts tú mismo.** Claude los ejecuta por ti. Para ejecutarlos a mano desde un clon de este repo, usa el Python que
`doctor.py` imprime en su última línea (`PYTHON=...`); después de `--fix` es `~/.cache/spritecast/venv/bin/python` (Windows:
`%USERPROFILE%\.cache\spritecast\venv\Scripts\python.exe`). Un `python` normal puede no tener los paquetes (`No module named ...`). Los comandos de abajo
lo escriben como `$PYTHON`:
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
Ahí, ejecuta los comandos `$PYTHON ...` de abajo como `& $PYTHON ...`.

</details>

| qué | para qué | ¿necesario? |
|---|---|---|
| Python 3.9+ | ejecuta los scripts | sí |
| numpy, pillow, scipy | recorte, ajuste, sombras | sí (se instala por ti) |
| playwright + Chrome o Edge | renderiza la guía 3D en tu ordenador (gratis) | sí (se instala por ti; se usa un navegador que ya tengas) |
| onnxruntime + un modelo de 224 MB | solo personajes: el recorte con IA que conserva zapatos blancos sobre papel blanco | personajes (se descarga una vez, solo) |
| `OPENAI_API_KEY` | dibujar | para dibujar |
| `TRIPO_API_KEY` | un modelo 3D: el de un personaje que camina (con su rig y su caminata), o el de un prop para más detalle | para personajes que caminan; no para props hechos con bloques, personajes en pose ni `creature.py` |

**Pruébalo primero, gratis, sin clave:** pídele a Claude *"prueba SpriteCast"*. Renderiza en tu ordenador la guía de uno de los ejemplos y
la termina con el dibujo que venía con el ejemplo (`isoprop.py try`), así ves todo el proceso antes de pagar nada.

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

Todo se ejecuta en tu ordenador salvo el dibujo (OpenAI) y los modelos 3D (Tripo, o Meshy si lo eliges). [Qué se envía adónde y qué se descarga](docs/guide/engines.md#what-it-sends-and-fetches) (en inglés).

## Hoja de ruta

Lo que está previsto a continuación, más o menos en este orden (sin fechas: cambia según los comentarios):
- **Poses ajustadas a cada asiento, y montar**: una pose por asiento, y personajes en carros y vehículos.
- **Objetos que giran**: un vehículo que gira suave en vez de saltar entre 8 orientaciones.
- **Versiones nocturnas**: una máscara de lo que da luz (ventanas, bombillas, neón).
- **Objetos atravesables, automáticos**: la pieza delantera calculada desde la guía 3D (hoy se pinta en la página de retoque).
- **Más cosas que sostener** (una espada, un bastón) y efectos sin objeto (una patada, el chapoteo de un paso).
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
- Los props sólidos reciben la sombra 3D de sus bloques; las figuras en pose y las cosas `loose`, una sombra con la forma del propio dibujo (ver Sombras);
  los personajes que caminan, la de su cuerpo 3D.
- Ajustes: `SPRITECAST_MODEL` (el valor por defecto es `gpt-image-2.6-sunburst`; con `gpt-image-2.5-sunburst` dibuja el modelo anterior) y `SPRITECAST_QUALITY` (`low` | `medium` | `high`).

## Preguntas frecuentes
- **¿Cuánto cuesta?** Mira [lo que cuesta cada cosa](#cost), cerca del principio.
- **¿Qué claves necesito?** `OPENAI_API_KEY` para dibujar, `TRIPO_API_KEY` para personajes que caminan y animales (Meshy opcional). Dónde
  van, y la verificación de OpenAI: [Claves](#instalación).
- **¿No es esto arte con IA?** Sí: un modelo de imagen hace la pintura; el tamaño, el ángulo de cámara, la
  caminata y las sombras salen del 3D ([Por qué funciona](#por-qué-funciona)). Puedes dar tu propio arte como estilo, o poner `"draw": false` para que ningún modelo de imagen dibuje los fotogramas
  de un personaje que camina: los renders 3D son los fotogramas. El turnaround se sigue dibujando, a menos que traigas tu propio modelo con rig
  ([Sin dibujo](docs/guide/es/characters.md#sin-dibujo-los-renders-3d-como-fotogramas)).
- **¿Tengo que dibujar el pixel art fotograma a fotograma?** No. El modelo de imagen dibuja a partir de los renders 3D y la limpieza es automática; cuántos fotogramas van en una hoja también se calcula por el tamaño de los renders. Lo que queda son unos pocos píxeles por fotograma en el [editor de píxeles](docs/guide/es/pixel-art.md#pixel-art-tamaño-arcade).
- **¿Qué no hace?** Los personajes que caminan parten de una ilustración de frente, erguidos. El pixel art funciona a 96 px, y a 64 px para un personaje
  diseñado pequeño; un juego de 32 px se genera a partir del de 64, con caras más toscas
  ([Hoja de ruta](#hoja-de-ruta)). Las imágenes sueltas en pose (saludar, señalar, sostener...) solo necesitan una descripción. Las cosas grandes y planas como las alfombras quedan mejor dibujadas en vista cenital y sesgadas sobre el suelo
  ([consejos](skills/spritecast/reference/tips.md)). Revisa tú los resultados: la comprobación del contorno no ve una cabeza girada hacia el lado equivocado.
- **¿Qué motor?** Cualquiera que acepte PNG: recibes el sprite, su sombra y el ancla en JSON. Ver
  [Llevarlo a tu motor](#llevarlo-a-tu-motor) para Phaser, Godot y Unity.

## Licencia
MIT: el código y los ejemplos (imágenes, tiras y el modelo con rig de la chica de la lluvia por igual). three.js (incluido en `skills/spritecast/scripts/vendor/three`) es MIT, © three.js authors. Los efectos de `skills/spritecast/effects/pvfx` son PVFX Foundry de Pixel VFX Studio, CC0 1.0 (su LICENSE.txt allí). Los movimientos de `skills/spritecast/motions` son CC0 1.0: la Universal Animation Library 1 y 2 (Standard) de Quaternius, y RobotExpressive de Tomás Laulhé (convertido por Don McCurdy para three.js) - su licencia y readme están allí. Las imágenes de los efectos suaves en `skills/spritecast/effects/smooth` son del Particle Pack de Kenney (kenney.nl), CC0 1.0 (License-Kenney.txt allí); las bandas de corte se hicieron aquí. La pistola en `skills/spritecast/props` se hizo con Tripo a partir de palabras y es MIT como el resto.
