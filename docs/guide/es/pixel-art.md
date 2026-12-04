# Pixel art: personajes, props, luz, viento y suelo

[← volver al README](../../../README.es.md)

### Pixel art (tamaño arcade)

<details><summary>cinco orientaciones de la chica de la lluvia lanzando una bola de niev…</summary>

![cinco orientaciones de la chica de la lluvia lanzando una bola de nieve, cada bola volando en su propia dirección sobre un suelo isométrico](../../../docs/pixel-throw.gif)

</details>

<p align="center"><img src="../../../docs/chibi-pixel.gif" alt="Cuatro personajes chibi en pixel art caminando hacia la cámara sobre un suelo isométrico, cada uno con su sombra: una maga con sombrero de bruja, un joven caballero con capa roja, un granjero con sombrero de paja y una comerciante con delantal" width="100%"><br><b>Chibi, como la mayoría de los juegos de píxeles.</b> Cada uno se diseñó sobre el maniquí chibi, luego se hizo sobre su propio modelo 3D (Tripo - el pixel art siempre lleva el suyo) y se dibujó en una orientación, todos con el mismo tamaño de cuerpo (<code>--body 68</code>, para que un sombrero no encoja a quien lo lleva): unos $0.37 y 75 créditos de Tripo cada uno.</p>

<p align="center"><img src="../../../docs/chibi-attack.gif" alt="El caballero chibi atacando con una espada corta y la maga chibi lanzando un hechizo con la mano abierta, con un barrido de espada y un destello arcano en sus dedos, de los efectos de píxel incluidos" width="70%"><br>Sus ataques, con movimientos gratuitos incluidos en SpriteCast: el ataque de espada de Quaternius para el caballero (en la mano, la espada corta CC0 incluida); para la maga, sus movimientos de hechizo (entrada, espera, disparo y salida) unidos en uno (<code>compose.py</code>), lanzado con la mano abierta. El barrido y el destello arcano son efectos de píxel incluidos. Unos $0.22 por movimiento.</p>

Para un juego dibujado en píxeles (un beat 'em up de scroll lateral, uno de lucha, un plataformas arcade), el mismo personaje como pixel art de verdad, de unos 100 px
de alto: un color por píxel, una paleta de unos 40, un contorno oscuro, sin desenfoque, y la sombra 3D de cada fotograma. No es un redimensionado de los fotogramas
pintados: el orden es al revés.

![un fotograma de cuatro maneras: el render 3D, la guía pixelada, el dibujo del modelo, el sprite](../../../docs/pixel-steps.es.png)

El render 3D se pixela para formar una guía, el modelo de imagen la vuelve a dibujar como pixel art, y el dibujo se **lee de nuevo sobre la cuadrícula en la que
el modelo lo dibujó** (la cabeza con líneas de cuadrícula propias, para que sobrevivan los ojos y la boca) y luego el render lo dimensiona y lo coloca.

```
$PYTHON skills/spritecast/scripts/pixelart.py hero.json                        # the plan and its cost - spends nothing
$PYTHON skills/spritecast/scripts/pixelart.py hero.json --clips walk,throw --yes
```
Unos $0.075 por hoja: una caminata en las ocho orientaciones son 18 hojas (unos $1.35); el lanzamiento de arriba, cinco orientaciones, fueron 14.

**Cuántos fotogramas van en una hoja se calcula solo:** `pixelart.py` mide los renders y pone los que caben - cuatro en una caminata, dos si lleva algo, uno en un golpe largo (por eso un ataque cuesta más que una caminata); el plan lo muestra antes de gastar nada.

- **Cosas que se sostienen y se lanzan.** `"hold": {"kind": "snowball", "until": "auto"}` lo pone en la mano y lo suelta cuando la mano
  se mueve más rápido. `pixel.json` dice entonces en qué fotograma, en qué punto del fotograma, en qué dirección y a qué velocidad (suficiente para que tu motor genere
  el proyectil), y recibes la bola, su forma en vuelo y un estallido de 4 fotogramas. La imagen de arriba son esos datos reproducidos.
- **Cualquier clip de animación** (FBX, GLB o BVH, también los movimientos gratuitos incluidos), llevada al rig como en [Más acciones](characters.md#más-acciones-correr-saltar-dar-tajos): el lanzamiento
  de arriba entró con `addclip.py hero.json Throw.fbx throw`.
- **Combos que enlazan.** `motion.py` une un ataque con el siguiente como lo hacen los juegos: el segundo empieza en la pose en que acaba el
  primero, sin tocar el golpe; además devuelve al suelo los pies de un clip importado y convierte un hachazo en un tajo de espada en arco. Gratis, sobre el rig - [la receta, de un clip al juego](../../../skills/spritecast/reference/character.md).
- **Se revisa a sí mismo.** Cada fotograma se compara con su render (la pose, el objeto en la mano); `--redraw` vuelve a dibujar las hojas marcadas
  y se queda con el mejor dibujo. Los 40 fotogramas del lanzamiento pasaron todos tras un redibujado.
- **Y luego un editor de píxeles para el último detalle.** No todo el pixel art se consigue con reglas. `pixeledit.py hero.json` abre cada fotograma en
  el navegador: borrado mágico de una mancha de blanco sobrante, lápiz, cambiar un color, mover una selección, copiar una cara buena en los otros
  fotogramas. Añade cualquier color a la paleta; y los propios fotogramas se pueden copiar (un intermedio sobre el que dibujar: de 8 fotogramas salieron 9),
  borrar y mover: la sombra y los datos del juego los siguen. Los retoques se guardan y se vuelven a aplicar en cada build posterior.
  Las animaciones que se reproducen una tras otra se pueden abrir como una sola, para ver el bucle entero y corregir donde salta:
  `pixeledit.py hero.json --join walk,ready,slash,recover --facing south-east`.

<details><summary>el editor de píxeles</summary>

![el editor de píxeles: un fotograma sobre una cuadrícula, el fotograma anterior mostrado tenue, las herramientas, y cuánto hizo la IA y cuánto se hizo a mano](../../../docs/pixel-edit.png)

</details>

Y el render 3D del que se dibujó el fotograma se puede mostrar al lado (tecla `3`) o tenue debajo, así puedes ver qué debería ser un píxel
dudoso antes de tocarlo:

<details><summary>el editor de píxeles con un personaje de 64 px a punto de lanzar una b…</summary>

![el editor de píxeles con un personaje de 64 px a punto de lanzar una bola de nieve, visto de lado, a la izquierda, y el render 3D del mismo fotograma a la derecha](../../../docs/pixel-edit-character.png)

</details>

Cuánto queda para hacer a mano: muy poco. Para los 40 fotogramas del lanzamiento, unos 6 minutos de dibujo con IA y 2 de recorte con IA; después, el único
trabajo a mano fue el borrador mágico: un clic en cada mota de blanco sobrante, en 10 de los 40 fotogramas (131 píxeles, el 0.15 % de los
sprites). No se tocó ninguna cara: están como las dejó el pipeline. El build imprime esas cifras cada vez.

**Un juego más difícil, y lo que hizo la mano.** Si el personaje lleva algo (un arma, un paraguas), los detalles de eso necesitan un
pequeño retoque a mano: unos pocos píxeles por fotograma, con un borrador y un lápiz, sin saber dibujar. El mismo bucle que el de "Unir
dos animaciones", en pixel art - cuatro animaciones
unidas, 23 fotogramas. Solo se retocó a mano el paraguas: la punta y el borde igualados de un fotograma a otro. El personaje no; solo se
borraron unas pocas motas blancas sobrantes. En total, 1,196 píxeles de 51,442 (2.3 %), por alguien que no dibuja, en unos minutos. Lo que lo hizo rápido, y lo que más importa en pixel art: ver los 23 fotogramas seguidos, en reproducción, no uno por uno; corregir es
lograr que ninguna parte cambie mucho de píxeles de un fotograma al siguiente. Sin corregir: en dos
fotogramas de la caminata el paraguas está dibujado con un ángulo y una longitud algo distintos de los del 3D.

- **El editor muestra dónde tiene las cosas el 3D** (tecla `4`): el objeto en la mano en rojo y el contorno del cuerpo en azul, sobre el fotograma que
  estás dibujando, así un paraguas dibujado demasiado largo o con el ángulo equivocado se ve al instante.

<details><summary>el editor de píxeles con el paraguas 3D en rojo y el contorno del cuer…</summary>

![el editor de píxeles con el paraguas 3D en rojo y el contorno del cuerpo 3D en azul sobre un fotograma de la caminata: el paraguas dibujado coincide con el rojo](../../../docs/pixel-edit-shapes.png)

</details>

**Cuántos colores.** Un juego sale con unos 40 colores. `--colours 16` le da 16 como máximo (8 es el mínimo), y
`--palette` le da a cada píxel su color más cercano en una paleta fija: una de las 15 que vienen con el skill, por nombre
(`--palette pico8`; `--palette list` las muestra), o tu propio archivo en un formato que lea Aseprite: `.png` `.gif` `.bmp` `.pcx`, `.hex`
(Lospec), `.gpl`, `.pal`, `.act`, `.col`, `.aseprite`. Las dos son gratis: no se vuelve a dibujar nada, los mismos dibujos se leen con
otra paleta. Los props aceptan las mismas dos opciones. Hasta 16 el personaje aguanta bien; a 8 los colores cercanos se funden (sus piernas azul marino
se vuelven negras), y una paleta sin nada parecido a uno de sus colores cambiará ese color: mira el resultado antes de quedártelo.

<details><summary>los mismos tres sprites con los 43 colores por defecto, con --colours …</summary>

![los mismos tres sprites con los 43 colores por defecto, con --colours 32, 16 y 8, y en la paleta PICO-8 de 16 colores](../../../docs/pixel-colours.es.png)

</details>

Las paletas que vienen incluidas, sobre los mismos dos sprites (un abrigo amarillo necesita un amarillo en la paleta; `c64`, `gameboy`,
`slso8` y `sweetie16` no tienen ninguno):

<details><summary>la chica de la lluvia y el carrito de ramen en cada una de las 15 pale…</summary>

![la chica de la lluvia y el carrito de ramen en cada una de las 15 paletas: aap64, apollo, c64, cga, db16, db32, endesga32, endesga64, gameboy, nes, pico8, resurrect64, slso8, sweetie16, zx](../../../docs/pixel-palettes.png)

</details>

*Las paletas son de sus autores: AAP-64 de Adigun A. Polack, Apollo de AdamCYounis, DawnBringer 16/32 de DawnBringer, Endesga 32/64
de ENDESGA, Resurrect 64 de Kerrie Lake, SLSO8 de Luis Miguel Maldonado, Sweetie 16 de GrafxKid; tomadas de
[Lospec](https://lospec.com/palette-list).*

**Tamaños.** 96 px es el tamaño para un personaje de proporciones normales. **64 px funciona para un personaje diseñado pequeño** (de unas tres
cabezas de alto, con su propio modelo 3D) y sale de unos 70 px. Por debajo de eso, nunca se le pide al modelo de imagen: no se ciñe a tan
pocos cuadros (se probó 32 px de cuatro maneras). `--px 32` dibuja a 64 y genera el juego de 32 a partir de él, gratis: el mismo movimiento y los mismos fotogramas, con
caras más toscas. 64 es el que sale bien.

<details><summary>el personaje pequeño caminando y lanzando en ocho orientaciones a 64 p…</summary>

![el personaje pequeño caminando y lanzando en ocho orientaciones a 64 px, y el juego de 32 px generado a partir de él](../../../docs/pixel-small.gif)

</details>

Los dos juegos están en [`examples/rain_chibi`](../../../examples/rain_chibi): el diseño de tres cabezas dibujado a partir de la chica de la lluvia, su turnaround, la
spec, `pixel64/` (caminata y lanzamiento en ocho orientaciones, 128 fotogramas, cada uno con su sombra; no se tocó ningún píxel a mano) y `pixel32/` generado a partir de él. Su lanzamiento es un clip añadido con `addclip.py --clear-head 55`; el clip y el
rig no están en el repo.

<details><summary>el mismo personaje pequeño de cinco maneras</summary>

![el mismo personaje pequeño de cinco maneras: dibujado a 64 px, un juego de 32 px generado a partir de él, y tres formas de pedirle 32 px al modelo de imagen](../../../docs/pixel-sizes.es.png)

</details>

**¿Por qué no pedir 32 px?** El modelo de imagen (GPT) dibuja sus "píxeles" a un tamaño
propio (al pedirle cuadros de 8 px los dibujó de entre 7.4 y 10.8) y con 32 cuadros, un cuadro desviado es un ojo perdido. Arriba: la fila superior
es lo que dibuja a 64; las tres filas rojas son 32 px pedidos directamente, cada una con una disposición de hoja distinta, todas de la misma caminata; la
fila verde es el set de 32 hecho a partir del de 64. Los detalles: [reference/pixel.md](../../../skills/spritecast/reference/pixel.md).

Los sprites de arriba están en [`examples/rain_girl/pixel`](../../../examples/rain_girl/pixel): el lanzamiento en cinco orientaciones, una caminata en dos y el
tajo con paraguas como tiras, sus sombras, la bola de nieve con su forma en vuelo y su estallido, y `pixel.json` con los datos del lanzamiento.

### Props en pixel art: cualquier objeto, desde cualquier lado

<details><summary>un carrito de ramen callejero como modelo 3D desde cuatro lados, y eso…</summary>

![un carrito de ramen callejero como modelo 3D desde cuatro lados, y esos mismos cuatro lados como sprites en pixel art](../../../docs/pixel-props.es.png)

</details>

Lo mismo que con un personaje, pero para una cosa: su guía 3D se pixela, el modelo de imagen la vuelve a dibujar como pixel art sobre la misma cuadrícula,
y el dibujo se lee de nuevo sobre esa cuadrícula y se lleva al tamaño de la guía. El ángulo es el de la cámara, así que una cosa girada de cuatro maneras son
cuatro sprites de UNA sola cosa: el mismo techo, las mismas ruedas, cada lado con lo que le corresponde.

```
$PYTHON skills/spritecast/scripts/isoprop.py model cart.json --yes    # Tripo makes the 3D model from the description (~20 credits)
$PYTHON skills/spritecast/scripts/isoprop.py render cart.json         # free: the guide from each side ("views": [0, 90, 180, 270])
$PYTHON skills/spritecast/scripts/proppixel.py cart.json --yes        # ~$0.08 a side → out-pixel/sprite-<side>.png
```

- **Un modelo 3D de verdad es lo que hace que los lados salgan bien.** Solo con bloques, el modelo de imagen no sabe qué cara tiene qué:
  una máquina recreativa salió con la pantalla en la cara equivocada en una de cuatro vistas. El carrito de arriba es un modelo de Tripo; los cuatro lados
  coincidieron con él en el primer dibujo. Una sola vista de algo simple (una silla, una caja) está bien a partir de bloques.
- **La misma escala que el personaje.** `--ppm` son píxeles por metro: la altura del personaje en píxeles dividida entre su altura en metros
  (54 para el personaje pequeño de ejemplo), así el prop y el personaje están en un mismo suelo con el mismo tamaño de píxel.
- **El recorte lo terminas tú.** El aire bajo un techo y entre radios lo limpia el recorte con IA; lo que deje, ábrelo en el
  mismo editor de píxeles que los personajes (`pixeledit.py cart.json`), los cuatro lados como cuatro fotogramas. Al carrito de arriba se le terminaron así 122 píxeles.
- El carrito está en [`examples/ramen_cart`](../../../examples/ramen_cart): la spec, el modelo de Tripo, las cuatro guías
  y los cuatro sprites.

<a name="light-shadow-wind"></a>
### Luz, sombra y viento desde el modelo 3D

El modelo que dio al objeto sus lados también sabe dónde se tapa la luz y dónde están sus ramas. Por eso su sombra, la luz de una
lámpara en el suelo y el viento en sus hojas se calculan a partir de él: gratis, en tu ordenador y sin dibujar.

- **Su sombra, horneada desde su modelo 3D** (gratis, unos segundos, sola): la luz del sol y la del cielo sobre el suelo, cada una
  según lo que el objeto deja ver - oscura de cerca (bajo el carrito, alrededor del pie de un tronco) y más pálida donde cae desde
  lo alto (la de una copa, con luz entre sus hojas), en cinco pasos de pixel art. El sol es la propia luz de la guía, así que el sombreado dibujado en el objeto
  y la sombra en el suelo concuerdan. `--shadow overcast` (o `"shadow": "overcast"` en la spec) para un día gris: sin sol, solo la
  penumbra suave alrededor. `out-pixel/shadow-<lado>.png` y dónde va en `pixel.json`; se dibuja debajo del sprite.

![el carrito desde cuatro lados, cada uno con su sombra horneada desde el modelo 3D; abajo, la sombra de un árbol al sol (oscura junto al tronco, suave bajo la copa) y en un día gris (solo suave, alrededor)](../../../docs/prop-shadows.png)

- **Cuánta fuerza tiene la sombra** (gratis): `"shadow_strength"` en la especificación, o `--shadow-strength` - la sombra como si se
  pusiera esa cantidad de veces sobre sí misma. Tal como la da la luz (1) la sombra es correcta pero floja: sobre suelo oscuro se pierde,
  y el sprite parece flotar en vez de estar de pie en el suelo. El pixel art dice las cosas un poco más fuerte de lo que son, así que
  **los sprites en pixel art usan 1.5 por defecto**, objetos y personajes por igual (71 % en lo más oscuro en lugar de 56 %). En un
  suelo claro donde pese demasiado, pide 1; en suelo muy oscuro, 2. El editor de luz tiene un control deslizante para esto.

<details><summary>el mismo árbol y la niña de la lluvia con sus sombras a fuerza 1, 1.5 …</summary>

![el mismo árbol y la niña de la lluvia con sus sombras a fuerza 1, 1.5 y 2: sobre hierba oscura y lluviosa la sombra a 1 casi se pierde y ambos parecen flotar, a 1.5 están de pie en el suelo; sobre un suelo claro 1 ya se ve bien y 2 pesa demasiado](../../../docs/shadow-strength.gif)

</details>

- **En interiores, una lámpara donde la pongas.** `--lamp -1,2.4,-0.2 --lamp-size 0.03` (metros desde el pie del objeto: a la
  derecha, hacia arriba, hacia quien mira; el tamaño de la propia lámpara) - la sombra cae lejos de ella, más larga cuanto más baja
  cuelga, nítida con una bombilla desnuda y suave con una pantalla grande, y se desvanece con la luz sobre el suelo. También sale su luz
  sobre el suelo: `light-<lado>.png`, más fuerte justo debajo, con la sombra del objeto recortada y los pasos tramados - se pone
  sobre el suelo en modo suma (ADD). La lámpara misma sale como pixel art (`lamp.png`) y su sitio en cada lado
  queda en `pixel.json`: un juego dibuja el suelo, su luz, la sombra, el objeto y la lámpara tal como los mostró el editor. Sin ella, el sol.
  **Las partes que dejan pasar luz** (un tejido de mimbre, hojas, una red) en el modelo están pintadas, no caladas:
  `"see_through": [{"colour": "#c8955a", "open": 0.35}]` deja pasar esa parte de la luz por lo que tiene ese color. Una silla
  pavo real de ratán ([`examples/rattan_peacock_chair`](../../../examples/rattan_peacock_chair)) bajo seis luces:

<details><summary>una silla pavo real de ratán en pixel art bajo el sol, un día gris, un…</summary>

![una silla pavo real de ratán en pixel art bajo el sol, un día gris, una bombilla desnuda, una lámpara delante y detrás y una luz grande arriba, sobre un suelo de roble iluminado por cada una - cada sombra horneada desde su modelo 3D, el tejido dejando pasar la luz](../../../docs/indoor-shadows.png)

</details>

- **Mueve la luz tú mismo**: `lightedit.py PROP.json` abre una página en tu ordenador: arrastra la lámpara por el suelo, súbela con
  la rueda, cambia su tamaño - la sombra y la luz de la lámpara en el suelo se redibujan al momento; Guardar hornea todos los lados con ella y la deja en la spec.
  **Tu propia lámpara**: carga su imagen (un PNG recortado a la escala del objeto), haz clic donde sale su luz - se queda donde la
  arrastres, delante o detrás del objeto como corresponde, y su luz sale de ahí. La sombra, el brillo y la luz del suelo, en pixel art
  (pasos, tramados) o suaves (degradados, para un juego en otro estilo: `"light_style": "smooth"`).

![el editor de luz en marcha: una lámpara de pie en pixel art arrastrada dando toda la vuelta a una silla de ratán sobre un suelo de baldosas - la sombra de la silla gira hacia el lado opuesto a la lámpara, más larga y más corta, la luz de la lámpara en el suelo va con ella, y la lámpara pasa por detrás y por delante de la silla](../../../docs/light-editor.gif)

<details><summary>una lámpara de pie en pixel art movida alrededor de la silla de ratán …</summary>

![una lámpara de pie en pixel art movida alrededor de la silla de ratán en el editor: delante a la derecha, detrás a la izquierda, y en suave](../../../docs/own-lamp.png)

</details>

- **El viento, también desde su modelo 3D** (`"sway": "leaves"` en la spec, o `propshade.py PROP.json --sway leaves`; gratis): una copa
  son ramas, no una lámina. Cada píxel de hoja toma el punto del modelo que muestra, los puntos se agrupan por su lugar en 3D - las
  ramas de delante aparte de las de detrás - y cada grupo se mueve entero, de píxel en píxel, los lejanos primero; el tronco no se
  mueve. Sin deformar el dibujo ni dibujar fotogramas a mano. Sale `sway-<lado>.png` (12 fotogramas x calma / brisa / ráfaga: una
  fila en bucle), `clumps-<lado>.png` con el lugar 3D de cada grupo para moverlos tú, y `preview-sway.gif`. El árbol está en
  [`examples/forest_tree`](../../../examples/forest_tree).

![un árbol en pixel art desde dos lados meciéndose con el viento - grupos de hojas moviéndose un píxel cada vez, el tronco quieto, una ráfaga inclinando la copa - y los mismos grupos en colores, sacados de su modelo 3D](../../../docs/sway.gif)

- **Dónde estorba, desde el mismo modelo** (gratis, horneado con la sombra): `solid-<side>.png` es donde un personaje no puede pisar:
  la huella del objeto, cortada del modelo cerca del suelo (el pie de un tronco, una mesa por sus cuatro patas). Con
  `"collide": {"cover": [0.55]}` sale además lo que detiene algo que vuela a esa altura: un tronco para una bola de fuego, la copa de
  arriba no. Cada una viene con su posición y un contorno para un polígono de colisión. Y **un personaje se oscurece a su sombra**:
  cada sombra dice cómo leerla para un punto sobre el suelo, así que sus pies, su cintura y su cabeza toman cada uno lo que hay entre
  ellos y el sol.
- **A tu motor**: `export.py PROP/out-pixel` escribe un módulo de Phaser 3 y una escena de Godot 4: la sombra, la luz de una lámpara,
  el viento, la huella como polígono de colisión y `shade()` / `cover()` para preguntar (abiertos y comprobados en Phaser 3.90 y
  Godot 4.7; Unity y Aseprite, por ahora solo para personajes). Lo pequeño también se mece: las setas cabecean
  (`"sway": "caps"`, [`examples/forest_mushrooms`](../../../examples/forest_mushrooms)).

<details><summary>dos árboles en pixel art y tres grupos de setas exportados a Phaser, s…</summary>

![dos árboles en pixel art y tres grupos de setas exportados a Phaser, sobre la hierba: sus sombras horneadas, las copas meciéndose al pasar una ráfaga, la niña del impermeable caminando y oscureciéndose a la sombra de un árbol, bolas que vuelan a la altura de la rodilla (una detenida por un tronco, otra pasando bajo la copa) y, al final, lo que el modelo dice que estorba: rojo donde no se puede pisar, azul lo que detiene algo en el aire](../../../docs/prop-scene.gif)

</details>

### Cosas que se transparentan y criaturas que se mueven

Una llama, un fantasma, una gota de agua deberían dejar ver el suelo: más en una punta delgada que en lo grueso. Con `"translucent": "fire" | "ghost" | "water"` en la especificación de un objeto, el alfa de cada píxel sale de **lo grueso que es ahí su propio modelo 3D** (la luz pasando como por un medio), en unos pocos pasos fijos para que siga siendo pixel art; los ojos y la boca se mantienen. Un `"pulse"` hace que las partes finas se desvanezcan de vez en cuando durante una animación, así la llama ondula en vez de parpadear. Gratis.

![un monstruo de fuego, un fantasma y una gota de agua tal como se dibujaron y con alfa según el grosor de su modelo 3D: las puntas de la llama, la cola y los brazos del fantasma y el borde del agua transparentes](../../../docs/translucent.png)

**Algo que se mueve sin esqueleto** (la cola de un fantasma, sus bracitos): `proprig.py` encuentra unos huesos en el propio modelo (una cadena a lo largo de la cola, los brazos donde salen del cuerpo) y renderiza un ciclo de poses con tu cámara (gratis; míralas primero); `propanim.py` las dibuja como pixel art **cuatro fotogramas por hoja**, para que coincidan (~$0.08 por hoja), y hornea el alfa pose a pose. Se exporta a Phaser y Godot como el viento en un árbol.

<details><summary>el ciclo del fantasma: la cola ondula como la de un caracol, los brazos se mueven, las partes finas se desvanecen a ratos</summary>

![el ciclo de 8 fotogramas del fantasma sobre la hierba](../../../docs/creature-loop.gif)

</details>

### El suelo: un prado, un camino, charcos

El suelo sobre el que están tus sprites, con la misma cámara y la misma luz - **gratis**, nada dibujado por un modelo de imagen: `ground.py meadow GROUND.json` planta un prado de **hierba, helechos, flores silvestres y trébol en 3D** (vienen con el skill: hechos con Tripo, MIT) según una densidad gaussiana - zonas espesas y ralas, no una alfombra uniforme - con un camino de tierra, dos rodadas y grava 3D, lo ilumina con el sol de los objetos (la sombra de cada planta sobre las otras) y lo convierte en pixel art **con la paleta de tus propios sprites**. Una sola imagen de todo el mapa: sin baldosa, así que sin repetición ni cuadrícula.

![el mismo suelo de tres maneras: una baldosa cuadrada repetida, con la cuadrícula a la vista; las matas de una baldosa esparcidas por una densidad gaussiana; el prado 3D con un camino de grava](../../../docs/ground.png)

- **Pies en la hierba.** Las plantas también vienen cortadas en tiras según sus raíces (`ground-front.png` / `.json`): dibuja una tira sobre quien esté detrás y los pies de tu personaje quedan en la hierba, y el pie de un árbol también ([cómo, con código Phaser](../../../skills/spritecast/reference/ground.md)).
- `ground.py terrain`: las suaves subidas y bajadas del suelo según un mapa de alturas 3D, iluminadas por el mismo sol, sobre todo lo que hay en el suelo.
- `ground.py puddles`: cinco charcos, de grande a casi seco (una forma que se encoge, para que se seque suave) - un hueco poco profundo de agua oscura con el cielo y la sombra de los árboles al ángulo de la cámara, y un borde mojado.
- `ground.py grass2d`: sin 3D - las matas de una baldosa de hierba sin costuras recortadas y esparcidas igual (un segundo).
- **¿No es pixel art?** `"style": "smooth"` en la especificación (y `--smooth` para `translucent.py` / `propanim.py`): el mismo suelo, transparencias y criaturas que se mueven con luz, color y alfa continuos, bordes suaves - para un juego ilustrado.

<details><summary>sus pies y el pie de un árbol en la hierba; los charcos</summary>

![sus botas tras las briznas que tiene delante, y las raíces de un árbol en la hierba](../../../docs/ground-feet.png)

![cinco charcos de grande a casi seco, hundidos en la hierba](../../../docs/ground-puddles.png)

</details>
