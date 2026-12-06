# Personajes: caminar, acciones, efectos, sentarse, retoques a mano

[← volver al README](../../../README.es.md)

## Personajes que caminan

Hay dos formas de hacer un andar: **sobre el maniquí 3D de SpriteCast** - sin hacer un modelo 3D del personaje, unos $0.75 por 8
orientaciones ([abajo](#maniquí-un-andar-sobre-el-maniquí-3d-de-spritecast)) - o **con su propio modelo 3D** hecho con Tripo, unos $3: lo que necesita un personaje que va a llevar un
arma y atacar. También es el camino para un personaje fotorrealista, o cuando importan la precisión y la inmersión: el mismo cuerpo, proporciones y ropa en cada orientación y fotograma, sin que la altura o la cara bailen entre fotogramas. Vista de lado, el maniquí rara vez tiene estos problemas, y hasta un personaje principal probablemente quedará bien; para una vista isométrica, usa Tripo.

![una ilustración → 3D → fotogramas dibujados → una caminata en 8 orientaciones](../../../docs/character.es.png)

![La misma estudiante de las dos maneras: en vista isométrica el maniquí (arriba) es más vistoso pero menos uniforme: la falda y la complexión cambian entre orientaciones y la figura puede dar saltitos entre fotogramas; sobre su modelo de Tripo (abajo) todas las orientaciones y fotogramas siguen un mismo cuerpo](../../../docs/mannequin-vs-tripo.gif)

Dale una ilustración de un personaje (de frente, erguido, sin pose) y obtienes una caminata en 8 orientaciones (8 fotogramas cada una) y 8 vistas en reposo, con el aspecto de esa
ilustración. El movimiento sale del 3D ([por qué](../../../README.es.md#por-qué-funciona)):
1. Se dibuja un turnaround a partir de la ilustración.
2. [Tripo](https://www.tripo3d.ai) hace el modelo 3D a partir de él, le pone un rig y le da una caminata y un idle.
3. La caminata se renderiza con la cámara del juego (gratis), cada fotograma con la propia sombra del cuerpo 3D, aplastada contra el suelo
   en la dirección de la luz.
4. El modelo de imagen dibuja sobre los renders, 4 fotogramas por llamada. Primero se dibuja el frente y todas las demás orientaciones lo siguen, así
   sigue siendo la misma persona.
5. Cada fotograma se ajusta de nuevo sobre su render, se estabiliza el tamaño de la cabeza y se limpian los bordes. Obtienes tiras, una sombra por fotograma
   (los pies la tocan, un pie levantado proyecta la suya) y un ancla.

```
$PYTHON skills/spritecast/scripts/charpipe.py turnaround hero.json --yes   # then 3d (model, rig, renders) and draw (then finish, preview by themselves)
```
Por defecto se dibujan las ocho orientaciones. Un diseño que es igual por ambos lados puede usar `"mirror": true` para voltear las orientaciones oeste
a partir de las este (cada una con su propia sombra): unos $0.66 menos, ~$1.4 de dibujo en vez de $2.1.
O `"facings": 4`: solo las cuatro diagonales (sureste, suroeste, noreste, noroeste), más o menos la mitad del dibujo (un paseo: ~$1 en vez de ~$2; en pixel art ~$0.7 en vez de ~$1.35) - o `"facings": "cardinal"`: solo sur, este, norte y oeste, para un juego que se mueve arriba, abajo, a izquierda y derecha. En los dos casos el personaje sigue caminando en las ocho direcciones: el personaje exportado muestra la orientación dibujada más cercana en cualquiera de las ocho y la mantiene, así que caminar en línea recta de lado no parpadea.

Con tu propio GLB con rig (`"rig_glb"`), salta directamente a `render`. Lo que cuesta un personaje: [la tabla de arriba](../../../README.es.md#cost).

Más opciones (varios atuendos, el vídeo de vista previa, Meshy, el personaje de ejemplo con su esqueleto): [docs/guide/es/characters.md](../../../docs/guide/es/characters.md#personajes-que-caminan) (en inglés).

### Maniquí: un andar sobre el maniquí 3D de SpriteCast

![un guardia del castillo caminando en 8 orientaciones visto desde arriba, cada una junto al maniquí liso sobre cuyo andar se dibujó, cada uno con su sombra](../../../docs/mannequin-walk.gif)

SpriteCast trae maniquíes 3D lisos: un hombre, una mujer, un niño y un perro, y desde la 0.37 muchas más complexiones ([las 20 personas](../../../README.es.md#lo-que-puedes-hacer)), calvos y grises, con el brazo derecho (en el perro, la pata
delantera derecha) en rojo y la pierna derecha en amarillo, el brazo izquierdo en azul y la pierna izquierda en verde. `creature.py` renderiza caminando, con la cámara del juego, el que nombra tu descripción (gratis), y el modelo de
imagen dibuja tu personaje sobre sus poses: un diseño y luego una imagen por orientación. Sin hacer un modelo 3D del personaje: un andar
en 8 orientaciones cuesta unos $0.54. Una persona vista desde arriba se dibuja primero como un turnaround - de frente, de lado y de espaldas
sobre el maniquí de pie - y cada orientación desde la vista más cercana: unos $0.75 (da su propia imagen de frente si la tienes).

```
$PYTHON skills/spritecast/scripts/creature.py mannequin guard.json   # gratis: el maniquí caminando, una guía por orientación; luego design y walk (primero una orientación: --only south-east)
```
- `"view": "above"`: 8 orientaciones (o 4) vistas desde arriba, para un juego isométrico o cenital. `"view": "side"` (por defecto): una
  orientación para un juego de scroll lateral ([abajo](#un-juego-de-scroll-lateral-una-orientación-y-monstruos-dibujados-en-2d)).
- Pixel art: no sobre el maniquí - haz el modelo 3D propio del personaje con Tripo (abajo).
- El guardia de arriba se dibujó a partir de un solo diseño visto de lado: el mismo hombre en las ocho orientaciones - su capa, sus hebillas
  y sus llaves -, las del norte de espaldas. Cada fotograma trae un ancla (el suelo bajo él) y cuánto avanza en un paso, así que los pies
  no resbalan - y su **sombra**: la sombra 3D del propio maniquí, renderizada con un sol más grande (4,5°) para que sea nítida a sus
  pies y se abra suave más lejos - su capa y su pelo, que el maniquí calvo no tiene, quedan dentro de esa suavidad. Es suave porque la forma del
  personaje no es la del maniquí; para una sombra más nítida que siga al personaje exactamente, haz su propio modelo 3D con Tripo desde el
  principio - aunque no estamos seguros de que una sombra importe tanto.
- **El tamaño del sol** (`"sun_disc"`, su radio en grados, **4,5° por defecto**): si la silueta del personaje se parece a la del maniquí (ropa ceñida, pelo corto), basta un sol
  más pequeño - `"sun_disc": 2`, o el 0,27 del sol real - y la sombra sale más nítida. Abajo, una misma sombra en cuatro tamaños: arriba
  la del maniquí, debajo el guardia con su capa - a 0,27° la sombra es la del maniquí calvo; a 4,5° (por defecto) la capa queda dentro.

  ![la sombra del mismo fotograma de andar con un sol de 0,27, 2, 4,5 y 8 grados de radio: arriba bajo el maniquí, abajo bajo el guardia con capa - la sombra nítida del sol pequeño es la del maniquí calvo, la de 4,5 grados es lo bastante suave para contener la capa](../../../docs/shadow-sun-sizes.png)

**Cuándo hacer su propio modelo 3D: pixel art.** El maniquí es para sprites pintados - de lado o desde arriba, un arma en la mano, ataques
de los movimientos gratuitos incluidos. Para pixel art, de lado o desde arriba, haz el modelo 3D propio del personaje con Tripo ([arriba](#personajes-que-caminan)) y
dibújalo con `pixelart.py` - nuestro juego [Rain Girl](https://sunghwan0112.github.io/rain-girl/) se hizo exactamente así. Reducido a
píxeles de sprite, el maniquí le deja al modelo de imagen demasiado poco que seguir: lo que sostiene queda en una línea de un píxel (en una
prueba el 3D levantaba el paraguas hacia delante y tres fotogramas de ocho lo dibujaron colgando), y las piernas de un andar salieron mal.

<details><summary>pixel art hecho sobre el modelo 3D propio del personaje: Rain Girl con su paraguas en cuatro orientaciones</summary>

![Rain Girl caminando en pixel art en cuatro orientaciones vistas desde arriba, con el paraguas en la mano y la sombra de su propio modelo 3D - dibujada sobre su modelo de Tripo, como en el juego](../../../docs/pixel-iso-tripo.gif)

</details>

### Animales de cuatro patas

El rig de Tripo para animales de cuatro patas camina mal (sin columna, con los hombros colgando del cuello), así que un animal no lleva un rig comprado.
Con `"kind": "animal"` basta con el modelo 3D (Tripo, ~30 créditos): su esqueleto se deduce de la malla (las patas, el
lomo, la cabeza, la cola y hacia dónde mira), camina con el paso de un gato o de un perro, y recibe el mismo dibujo, ajuste y
sombras 3D que una persona.

El turnaround se dibuja a cuatro patas, cada pata separada de las demás, la cola estirada hacia atrás; ropa, solo ajustada (un chaleco de punto, no una
capa ni una bufanda: todo lo que cuelga se mueve con la pata más cercana). Revisa los renders antes de dibujar: cuatro patas, la cabeza hacia delante, la cola
detrás. Si al modelo de Tripo le sale una pata de más, hazlo de nuevo o usa Meshy (`"modeler": "meshy"`).

<details><summary>un gato atigrado naranja con impermeable amarillo caminando en 8 orien…</summary>

![un gato atigrado naranja con impermeable amarillo caminando en 8 orientaciones](../../../docs/animal-walk.gif)

</details>

El gato está en [`examples/tabby_cat`](../../../examples/tabby_cat): un atigrado naranja con un pequeño impermeable amarillo (el de la chica), su diseño,
turnaround, spec, tiras, sombras y hoja: 30 créditos de Tripo y unos $2.5 de dibujo, incluidos los redibujados y las pruebas de diseño. Sus
fotogramas se ajustan a sus renders con 0.76-0.97 (noreste y noroeste mezclados fotograma a fotograma con `"mix"`, ver reference/character.md).

### Un juego de scroll lateral: una orientación, y monstruos dibujados en 2D

Para un juego de plataformas o un RPG visto de lado, `"view": "side"` pone la cámara a la altura de los ojos, justo de lado. Se dibuja
UNA orientación - caminando hacia la derecha - y la otra es su espejo: un andar y la vista de pie son 3 hojas (~$0.33) donde ocho
orientaciones piden 18. Por defecto el cuerpo está girado 45° hacia quien mira, así se ven los dos ojos y un golpe que cruza el cuerpo no
queda escondido detrás (`"turn": 0` para un perfil estricto). Las acciones funcionan como antes: un corte con su agua, un salto (`"air"`), una escalera que se sube de
espaldas (`"face": "away"`).

**Los monstruos, los animales y la gente del pueblo no necesitan un modelo 3D cada uno.** `creature.py` dibuja un diseño con el
aspecto de una imagen de tu juego, y luego su andar sobre las poses de un **maniquí** liso que viene con SpriteCast - un perro
gris, o un hombre, una mujer o un niño calvos, con las extremidades cercanas en rojo y amarillo y las lejanas en azul y verde - y cualquier otra cosa
que haga (recibir un golpe, deshacerse, un salto) como una hoja de cuatro momentos dichos con palabras. Unos $0.06 por imagen.

- **Una criatura de cuatro patas.** Primero se estira el maniquí del perro hasta el largo de pata, el fondo de cuerpo y el cuello
  del propio diseño (gratis). Dibujados sobre el perro tal cual, un jabalí y un ciervo salieron con patas de perro; ajustado, cada
  uno conservó su complexión. Los 8 fotogramas de un lobo de piedra salieron a menos de 3 px del lugar del maniquí.
- **Una persona.** El diseño se dibuja de pie como está el maniquí, y luego andando sobre sus poses. Un guardia con capa y una
  herbolaria con falda conservaron hebillas, llaves y trenza en los 8 fotogramas.
- **El pixel art** no se dibuja sobre el maniquí: haz el modelo 3D propio del personaje con Tripo ([por qué](#maniquí-un-andar-sobre-el-maniquí-3d-de-spritecast)).
- **En el juego** el fotograma del andar se lee de la distancia recorrida (`step` px por paso completo), así las patas y los pies
  no resbalan.

<details><summary>un jabalí y un ciervo: el diseño, el andar dibujado sobre el perro tal cual, y sobre el perro con sus proporciones</summary>

![un jabalí y un ciervo: el diseño, el andar dibujado sobre el perro tal cual (patas de perro), y sobre el perro con sus proporciones](../../../docs/creature-fit.png)

![un lobo de piedra, un jabalí y un ciervo andando, cada uno a su paso](../../../docs/creature-walk.gif)

![un maniquí calvo de hombre y otro de mujer andando, y un guardia con capa y una herbolaria dibujados sobre sus poses](../../../docs/people-mannequin.png)

</details>

Lo que se apoya con las patas hacia los lados ya tiene maniquí: un lagarto (`"mannequin": "lizard"`, ajustado al largo de pata y al
fondo de cuerpo del diseño, como el perro). Las ocho patas de una araña, todavía no.

**¿Un maniquí o su propio modelo 3D?** Como con cualquier personaje: [cuándo hacer su propio modelo 3D](#maniquí-un-andar-sobre-el-maniquí-3d-de-spritecast).
Detalles: [reference/creature.md](../../../skills/spritecast/reference/creature.md).

**El escenario visto de lado también se dibuja sobre un modelo 3D.** La muralla que hay detrás es un prop: un modelo de Tripo hecho
con palabras, renderizado de lado y a nivel (`"camera": {"pitch": 6, "yaw": 90}`) e iluminado, y luego dibujado encima. Dibujada sobre
bloques grises vistos desde 12° de altura, sus partes de arriba salieron como suelos anchos - vistas desde arriba junto a personajes
vistos de lado; sobre bloques grises a 6° salió plana (una guía sin luz no le da al modelo de imagen nada con qué modelar la piedra).
Desde su propio modelo iluminado tiene las ménsulas, los lados de los merlones y sus sombras.

### Más acciones: correr, saltar, dar tajos

Además de caminar, un personaje puede correr, saltar o blandir algo. Enuméralas en la spec, `"actions": ["run", "jump", {"name": "slash",
"hold": "umbrella"}]`: el rig recibe esas animaciones de Tripo (unos 10 créditos cada una; están run, jump, slash, shoot, dive, climb, fall,
hurt y turn), y cada una se renderiza, se dibuja y se termina en 8 orientaciones como la caminata, en sus propias tiras con una sombra por
fotograma. Un tajo necesita algo en la mano: `"hold"` lo construye con formas simples y lo pone en la mano, así que se mueve en
cada fotograma (por ahora un paraguas, una pistola o una pistola de agua; la mano derecha, o `"hand": "left"`). Con tu propio modelo con rig, cualquier clip que tenga puede ser una acción. Un objeto en la mano se le describe al
modelo de imagen pieza a pieza, con más cuidado el extremo de la mano (el mango, el primer tramo del palo), que es pequeño y queda pegado
al cuerpo, y es donde, si no, el modelo se lo inventa.

**Cuál usar: Tripo para ahorrar tiempo, los movimientos incluidos cuando importa el resultado.** Tripo da los movimientos en un paso, sin descargar nada, y caminar, correr o saltar (con las manos vacías) salen bien con él. Cuando el resultado importa más que el tiempo, usa los movimientos gratuitos que vienen con SpriteCast (`skills/spritecast/motions`: Universal Animation Library 1 y 2 de Quaternius, CC0 - 86 movimientos: caminatas, carreras, reposos, ataques de espada y de pistola, volteretas, saludos y más), sobre todo para ataques: se ven más naturales, y los ataques de espada empiezan y terminan en la misma guardia, así que se enlazan en combos (`compose.py`, `motion.py link`). `addclip.py hero.json quaternius/UAL1_Standard.glb#Sword_Attack slash` pasa uno al esqueleto del personaje, gratis. Un clip propio (FBX, GLB o BVH) se pasa de la misma forma.

![la chica de la lluvia corriendo, saltando y dando un tajo con su paraguas; el tajo visto de lado](../../../docs/actions.gif)

**Casi todo sale a la primera.** La caminata, la carrera y el salto de la chica de la lluvia se ajustan a sus renders 3D con 0.78 o más en todos los fotogramas, todo
dibujado una sola vez. El tajo con el paraguas es más difícil (algo fino que gira alrededor del cuerpo): un arma dibujada en el sitio equivocado se vuelve a dibujar
sola, y lo que queda se ajusta un poco menos donde ella se agacha mucho: una pose dibujada algo más erguida, que en movimiento se lee bien.
Esos fotogramas se te listan para que los mires; guárdalos o vuelve a dibujarlos.

**Algo que se lleva todo el tiempo, en cualquiera de las dos manos** (lo pediste). Pon `"hold"` en la propia spec en lugar de en una acción,
`"hold": {"kind": "watergun", "hand": "left"}`, y el personaje lo lleva durante la caminata, las vistas en reposo y cada acción.
Abajo, una pistola de agua en la mano izquierda: la guía 3D arriba, los fotogramas dibujados debajo.

<details><summary>una pistola de agua llevada en la mano izquierda</summary>

![una pistola de agua llevada en la mano izquierda: caminando al oeste, caminando al este y corriendo, la guía 3D encima de los fotogramas dibujados](../../../docs/carry-left-hand.es.gif)

</details>

- **Se queda en esa mano.** Un personaje con algo en una mano no es igual por ambos lados, así que ningún fotograma se hace nunca
  volteando otro: al voltearlo, el objeto cambiaría de mano. (`"mirror": "never"` pide lo mismo para cualquier personaje que no sea
  simétrico: un parche en el ojo, una sola manga.) A cada hoja se le dice qué mano y dónde tiene el objeto su render, y después cada
  fotograma se compara con su render: de los 24 fotogramas de arriba, se te señaló uno para que lo revisaras.
- **La mano se cierra sobre el mango.** Los dedos de un rig están estirados, y un dibujo encima de eso tiene una mano abierta junto a una pistola
  flotando. Así que la guía dobla la propia mano que sujeta: el mango entra en el puño, los cuatro dedos lo rodean por un lado y
  el pulgar por el otro, cada dedo doblado solo hasta que toca. Un mango grueso lleva una mano más abierta; uno demasiado grueso para
  rodearlo con la mano se adelgaza.
- **Mira la mano antes de dibujar nada.** En un fotograma el agarre son unos pocos píxeles, así que el paso gratuito `render` también guarda la mano
  desde todos los lados, de cerca (`render/hand-walk.png`), e imprime a qué distancia del mango queda cada yema. Corrígelo ahí, sin coste.
- Un objeto que ya forma parte de tu propio modelo con rig: `"hold": {"in_model": true, "words": "In the LEFT hand: a black pistol."}`.

El ejemplo de arriba costó unos $0.7 de dibujo (8 hojas: la caminata desde tres lados y la carrera desde uno).

<details>
<summary><b>Otros tamaños: 512, 64 y 32 px a partir de los mismos dibujos</b></summary>

**Cualquier tamaño que necesites** (lo pediste): los fotogramas salen de 256 px de alto, y `charpipe.py pack CHAR.json --px 64` genera otro juego a
cualquier altura a partir de los mismos dibujos (por encima de 256 también queda nítido, los fotogramas se guardan con el detalle propio de los dibujos): tiras, sombras y `character.json` a ese tamaño, en `out-64px/`, sin
volver a dibujar nada y dejando `out/` como está (`"frame_px"` en la spec fija el valor por defecto). Abajo, 512, 256 (por defecto), 64 y 32 px de alto, cada uno mostrado al mismo tamaño (ampliado píxel a píxel). A 64 se leen el pelo, el impermeable,
las botas y el paraguas; a 32 la pose y los colores se mantienen, pero la cara casi desaparece: un simple redimensionado, nada hecho para ese tamaño
todavía (ver la [Hoja de ruta](../../../README.es.md#hoja-de-ruta)).

![la carrera, el salto y el tajo a 512, 256 (por defecto), 64 y 32 px de alto, mostrados al mismo tamaño](../../../docs/actions-small.gif)

</details>

### Efectos en un golpe: agua, fuego, hojas

Un golpe puede dejar algo en el aire. Añade `"trail"` a la acción, `{"name": "slash", "hold": "umbrella", "trail": "water"}`, y
obtienes el efecto como un sprite propio, superpuesto al cuerpo. **Es gratis y no se vuelve a dibujar nada**: el rig 3D sabe dónde está la
punta del paraguas en cada momento, así que el efecto se calcula a partir de esa trayectoria. A un tajo que ya tienes se le puede añadir sin tocar
sus fotogramas.

<details><summary>el tajo con paraguas de la chica de la lluvia con ocho efectos</summary>

![el tajo con paraguas de la chica de la lluvia con ocho efectos: plain, wind, water, fire, leaves, petals, snow, sparkle](../../../docs/effects.gif)

</details>

- **Sigue el movimiento real.** Un modelo de imagen al que se le pide un tajo se inventa un arco y lo repite; un efecto de stock es una forma pegada
  en cada golpe. Aquí la banda y las piezas salen de la trayectoria que sigue el paraguas de este personaje en esta acción, vista desde cada una
  de las 8 orientaciones, y el cuerpo y el paraguas tapan la parte que pasa por detrás. Cambia el movimiento y el efecto cambia.
- **Once aspectos**: `plain`, `wind`, `water`, `fire`, `drops`, `flames`, `leaves`, `greenleaves`, `petals`, `snow`, `sparkle`. Los colores,
  las cantidades y las velocidades se pueden cambiar, un aspecto nuevo es una entrada más en un archivo, y puedes dar tus propias imágenes pequeñas para que se
  esparzan (`"image": "mine.png"`).
- **Las piezas siguen volando de un fotograma a otro.** Una hoja se suelta una vez, el golpe la arrastra un poco, gira, se mece y se posa en el
  suelo: la misma hoja en cada fotograma, no una dispersión nueva cada vez.
- **El agua y el fuego se mueven como un solo cuerpo** (lo pediste). El agua sale como una lámina, se estira en hilos, se rompe en gotas y deja
  bruma; la llama es blanca amarillenta en el centro, naranja, y luego un borde rojo que se oscurece al enfriarse, con ceniza que sube flotando.
- **El agua parece agua.** El agua fina es pálida y transparente, la profunda más oscura, con un borde brillante y un reflejo de la
  misma luz que el personaje; las gotas rápidas se dibujan alargadas en su dirección, y unas cuantas revientan en el suelo en un anillo y una salpicadura.
- **Solo el golpe en sí.** No sale nada mientras se levanta el paraguas: el tramo rápido del movimiento se detecta solo.
- **Más fotogramas que el cuerpo.** El cuerpo se dibuja 8 veces, pero el agua tiene 24 fotogramas de efecto (tres por cada uno) y el fuego 16 (dos), reproducidos
  más rápido encima: a 8, la lámina estaba entera en un fotograma y ya eran gotas en el siguiente. Se reparten alrededor de cada
  fotograma del cuerpo (un tercio antes, en él, un tercio después), así el agua acompaña al paraguas dibujado en vez de adelantarse.
- **También en pixel art**, al tamaño del sprite: lo sólido mantiene bordes duros, la bruma sigue siendo transparente.

![El combo de dos golpes de la niña de la lluvia en pixel art de 96 px, con agua y con fuego: la estela del golpe y los anillos del pack de efectos (fxpack --set water-swing, fire-swing)](../../../docs/combo-water-fire.gif)

Un combo en pixel art - el tajo hacia abajo y el revés giratorio de Rain Girl en cuatro direcciones, con su agua y el anillo del revés (`motion.py`, `fxpack.py`):

![El combo de Rain Girl en pixel art en cuatro direcciones: el tajo hacia abajo y luego el revés giratorio con su espiral de agua, un anillo a su alrededor y otro en el suelo](../../../docs/combo-pixel.gif)

**Siendo sinceros:** estos efectos se calculan, no se pintan, así que son limpios más que dibujados a mano. La trayectoria
es la del objeto en la mano, así que una acción necesita algo en la mano. Hechos y revisados solo en el tajo con paraguas.

### Unir dos animaciones: entrar en un golpe y salir de él

Una caminata no termina en la primera pose de un ataque, y un ataque no termina en la de la caminata: si se reproducen una tras otra, el cuerpo salta.
El rig 3D genera los fotogramas intermedios (lo pediste): `{"name": "ready", "between": ["walk", "slash"], "frames": 3}` y
`{"name": "recover", "between": ["slash:end", "walk"], "frames": 4}`. Abajo, todo dibujado: camina con su paraguas, baja a
la postura (3 fotogramas del rig), golpea con el efecto de agua, vuelve a subir (4 más) y sigue caminando.

<details><summary>la chica de la lluvia caminando con su paraguas, bajando a una postura…</summary>

![la chica de la lluvia caminando con su paraguas, bajando a una postura, blandiéndolo con una salpicadura de agua y bruma, volviendo a subir y siguiendo su camino](../../../docs/loop-2d.gif)

</details>

- **Cómo.** El rig reproduce las dos animaciones a la vez, cada una detenida en un momento, y pasa de una a otra, suavizando la entrada y
  la salida. `"slash:end"` empieza desde la última pose de un ataque en lugar de la primera.
- **Gratis de renderizar, se dibuja como cualquier acción**: una hoja para tres o cuatro fotogramas, unos $0.08.
- **Míralas unidas**: `charpipe.py loop hero.json --only walk,ready,slash,recover --facing south-east` (gratis) genera un GIF como el
  de arriba con los fotogramas terminados, así se ve un fotograma que salta antes de volver a dibujar nada. Un set en
  pixel art se puede corregir así también, con todos los fotogramas seguidos en el [editor de píxeles](pixel-art.md#pixel-art-tamaño-arcade) (`--join`).
- **¿Un fotograma mal? Dibújalo solo.** `charpipe.py frame hero.json --only slash --facing south-east --frame 5 --yes` (~$0.08) vuelve a dibujar
  solo ese fotograma; `"frame_words"` en la acción le dice al modelo de imagen lo que el render de ese fotograma no puede. El fotograma 5 de arriba tenía el
  puño izquierdo flotando sobre el paraguas cinco veces seguidas; tras decirle que la mano queda casi oculta detrás de la cabeza, salió bien.
- **El objeto en la mano se queda en la mano.** Para que también esté en la caminata, la caminata lo lleva (aquí, una acción sobre el clip de la
  caminata con el paraguas); si no, aparecería de la nada en el primer fotograma intermedio.

### Sin dibujo: los renders 3D como fotogramas

Con `"draw": false` en la spec, ningún modelo de imagen dibuja los fotogramas: los propios renders del modelo 3D (con sombreado toon, con su propia textura) son
los fotogramas, con las mismas sombras 3D y anclas. El modelo de imagen solo dibuja el turnaround (~$0.09); con tu propio GLB con rig
(`"rig_glb"`; un animal: su modelo, `"model_glb"`) no dibuja nada en absoluto. Un personaje cuesta entonces el turnaround y el 3D
(75 créditos de Tripo, un animal 30): dos OK, y listo en cuanto termina `3d`. Lo que pierdes es nitidez: sin líneas dibujadas, una cara más simple,
la textura del modelo tal como vino (pelaje y pliegues más borrosos).

<details><summary>la misma chica y el mismo gato caminando</summary>

![la misma chica y el mismo gato caminando: solo los renders 3D frente a los fotogramas dibujados](../../../docs/render-vs-drawn.es.gif)

</details>

<details><summary>primer plano a los píxeles propios de las tiras</summary>

![primer plano a los píxeles propios de las tiras: solo 3D frente a dibujado](../../../docs/render-vs-drawn-zoom.es.png)

</details>

## Sentarse

![La chica de la lluvia sentada en 8 orientaciones, y en el sillón de ejemplo bajo su pieza delantera](../../../docs/sitting.png)

Una vez que un personaje camina, pídele a Claude *"haz que se siente"*. Su modelo 3D se dobla en postura sentada (muslos horizontales, rodillas dobladas, manos sobre los
muslos) en 8 orientaciones gratis; revisas esos renders y luego se dibujan como las vistas en reposo (dos hojas, unos $0.22). Se
sienta sobre nada: la silla de tu juego va debajo de ella. `character.json` recibe un bloque `sit`: para cada orientación, el archivo, el **punto de asiento**
(ponlo sobre el asiento de la silla; una fracción del fotograma, como `anchor`), la altura del asiento y la sombra. Para ponerla en uno de
tus props, `seat.py` la coloca sobre su asiento y calcula la **pieza delantera del prop para ella** (un reposabrazos, el respaldo de un banco de iglesia, el
respaldo de un banco) a partir de las alturas 3D de ambos, sin pintar nada:

<details><summary>La chica de la lluvia sentada en diez asientos</summary>

![La chica de la lluvia sentada en diez asientos: un sillón desde cuatro lados, el sillón de Tripo, una silla de comedor desde ambos lados, un banco de iglesia, un banco curvo desde ambos lados](../../../docs/seats.png)

</details>

Encuentra la altura del asiento y hacia dónde mira, y la echa hacia atrás hasta que sus rodillas llegan al borde del asiento. Si queda un poco desplazada,
arrástrala en la página de retoque (abajo).
Los detalles: [reference/sitting.md](../../../skills/spritecast/reference/sitting.md).

```
$PYTHON skills/spritecast/scripts/charpipe.py sit <name>.json            # free: the seated renders
$PYTHON skills/spritecast/scripts/charpipe.py sit <name>.json --draw     # ~$0.22: drawn and finished
$PYTHON skills/spritecast/scripts/seat.py <prop>.json <name>.json --height 1.3   # free: on a prop, its front piece worked out
# on a mannequin (creature.py, seen from above): "sit": true in its spec, then
$PYTHON skills/spritecast/scripts/creature.py mannequin <name>.json      # free: the mannequin seated too
$PYTHON skills/spritecast/scripts/creature.py sit <name>.json --yes      # ~$0.16: drawn, cut, into character.json
```

## Retoques a mano

![Tres asientos: la pieza delantera calculada automáticamente junto al mismo asiento pintado y movido a mano](../../../docs/touchup.png)

Los pasos automáticos te llevan casi hasta el final; el último tramo se hace mejor a ojo. **Pintar a mano es más preciso que cualquiera de los
pasos automáticos**: arriba, el respaldo del banco de iglesia tapaba a la chica entera hasta que se pintó y se la subió, y los respaldos de la silla de comedor y del
sillón la cortaban por donde no era. Los recortes tampoco son perfectos: un poco de papel que queda entre un brazo y el cuerpo, una camisa
blanca que el recorte tomó por el papel. Pídele a Claude que
abra la página de retoque (o ejecuta `$PYTHON skills/spritecast/scripts/touchup.py <spec>.json`): todas las imágenes terminadas de ese prop o
personaje, pintadas en el navegador y guardadas sobre la marcha.

| color | hace |
|---|---|
| rojo | borra: lo vuelve transparente |
| verde | restaura: esos píxeles se toman del propio dibujo (activa "drawing under" para verlo) |
| azul (props) | la **pieza delantera**: lo que queda delante de un personaje dentro del objeto: los postes cercanos de un arco, el techo de un cenador, el reposabrazos cercano de una silla |
| ⬠ polígono (P) | haz clic en las esquinas y ciérralo (doble clic, Enter, o la primera esquina): se rellena con el color con el que pintas, o se borra |
| 🪑 (un asiento) | arrastra al personaje sentado (o usa las flechas); al soltar se rehacen el asiento y su pieza delantera desde ahí |

Luego `touchup.py <spec>.json --apply` (las tiras de un personaje se vuelven a empaquetar). Un prop con pieza delantera recibe `sprite-front.png` y
`"front"` en `sprite.json`: dibuja el sprite detrás de quien esté dentro y la pieza delantera por encima. `finish` vuelve a aplicar lo pintado
solo; una imagen que se ha vuelto a dibujar después de pintarla guarda lo pintado aparte en lugar de aplicarlo sobre un dibujo distinto.

**Los sprites en píxeles** tienen su propio editor, píxel a píxel: ver [Pixel art](pixel-art.md#pixel-art-tamaño-arcade).

**El tamaño de la cabeza, orientación por orientación** (un personaje con su propio modelo 3D): la cabeza se ajusta sola, pero unas orejas de conejo, un sombrero, una diadema o el pelo largo pueden tomarse por cabeza: sale demasiado grande o pequeña, o la línea del cuello cae en la cara. Entonces usa `$PYTHON skills/spritecast/scripts/headedit.py <spec>.json [--ref otro/out]` abre una página con la vista de pie y los 8 fotogramas del andar de cada orientación, cada uno con su línea del cuello: bajo la barbilla que encuentra la detección de caras, o a la altura de la barbilla de esa orientación donde no se ve la cara. Ajusta el tamaño de la cabeza al caminar y de pie, mueve la línea del cuello de toda la orientación o arrastra la de un fotograma, y mira el andar junto a un personaje de referencia. Al guardar se escriben `head_fit` y `neck_offsets` en la spec y se vuelven a empaquetar las tiras (gratis). Una persona dibujada sobre el maniquí vista desde arriba (`creature.py`) se abre en la misma página: sus fotogramas del andar tal como están, y las cabezas se guardan como cambios de `bodyedit.py`, así el siguiente `cut` las conserva; la imagen de pie es uno de los fotogramas del andar y toma su cabeza. Sobre el maniquí cada orientación y fotograma se dibuja más por su cuenta, así que las cabezas varían más; esta página es la forma más fácil de mantenerlas iguales. Cierra antes la página de `bodyedit.py`. `"even_heads": false` deja las cabezas como se dibujaron en vez de igualarlas antes al modelo 3D.
