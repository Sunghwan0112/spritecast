# Props y escenario, personajes en pose, sombras y cámaras

[← volver al README](../../../README.es.md)

## Props y escenario

![guía → sprite](../../../docs/showcase.png)

Pídele a un modelo de imagen "un sillón isométrico" y obtienes una imagen bonita con un ángulo un poco equivocado. Pídelo otra vez y obtienes un
ángulo equivocado distinto y un tamaño distinto. Pon diez en un mismo suelo y nada encaja.

SpriteCast le da al modelo una guía difícil de malinterpretar (y cuando la malinterpreta, se te avisa):
1. Claude construye el objeto con bloques simples a su **tamaño real en metros**.
2. Los bloques se renderizan con la **cámara exacta** de tu juego.
3. El modelo de imagen solo vuelve a dibujar esa guía en tu **estilo artístico**.
4. El dibujo se recorta y se **ajusta a la caja de la guía**, así su tamaño y su huella son los de la guía; un dibujo cuyo contorno
   no sigue la guía se marca, no se fuerza. También recibe una sombra horneada y un punto de anclaje para tu motor.

Los props salen pintados (el aspecto `cozy`: sombreado suave, contornos finos), o en el estilo de una imagen tuya.

## Cómo va una sesión

![cómo va una sesión](../../../docs/session.png)

Describes el prop. Claude solo pregunta lo que falta: el tamaño, la orientación, la vista de tu juego, tu estilo. Renderiza la
guía gratis y te la muestra. Te dice el coste y espera tu OK. Luego recibes `sprite.png`, `shadow.png` y
`sprite.json`.

## Ejemplos

Todos en [`examples/`](../../../examples), cada uno con su spec y los archivos que produjo (los dibujos en bruto como WebP, para que el repo sea pequeño).

| | | |
|---|---|---|
| ![](../../../examples/reading_armchair/preview.png) | ![](../../../examples/potted_monstera/preview.png) | ![](../../../examples/arcade_cabinet/preview.png) |
| `reading_armchair`: 9 bloques: asiento, respaldo, brazos, patas | `potted_monstera`: una maceta, y la planta dada como un solo volumen | `arcade_cabinet`: su frente mira abajo a la izquierda |

<details><summary>cuatro orientaciones y una vista cenital</summary>

![cuatro orientaciones y una vista cenital](../../../docs/views.png)

</details>
`armchair_four_ways`: `views: [0, 90, 180, 270]`. Las vistas posteriores se dibujan con la primera como referencia, así sigue siendo el mismo
sillón. `arcade_cabinet_topdown`: `camera: "topdown"`. `reading_armchair_tripo`: el mismo sillón a partir de un modelo de Tripo (abajo).

Los modelos 3D de los ejemplos (`reading_armchair_tripo`, y las mallas y rigs de los personajes que caminan) se generaron con la API de [Tripo](https://www.tripo3d.ai).

## Más detalle: primero un modelo 3D (Tripo)

<details><summary>bloques frente a un modelo de Tripo como guía</summary>

![bloques frente a un modelo de Tripo como guía](../../../docs/tripo.png)

</details>

Los bloques bastan cuando lo que importa es dónde están las cosas y qué tamaño tienen. Para más detalle (brazos curvos, patas cónicas, botones,
tallas), deja que [Tripo](https://www.tripo3d.ai) haga primero un modelo 3D de verdad a partir de la descripción. Se hace tan alto como dicen los bloques y
mantiene sus propias proporciones (la huella que entonces ocupa se escribe en `sprite.json`; `"shape": "box"` lo comprime en la caja de los bloques
en su lugar), y se convierte en la guía. El modelo de imagen dibuja entonces sobre una forma real, y la sombra
3D es la del propio modelo.

```
$PYTHON skills/spritecast/scripts/isoprop.py model  armchair.json --yes   # Tripo text-to-model (~20-40 Tripo credits, ~2 min); the spec now uses it
$PYTHON skills/spritecast/scripts/isoprop.py yaws   armchair.json         # free: the model turned four ways; set "model": {"yaw": ...} to the right one
$PYTHON skills/spritecast/scripts/isoprop.py render armchair.json         # then draw, finish as usual
```
Necesita `TRIPO_API_KEY`. Los bloques se quedan en la spec como `blocks_draft`.

## Personajes en pose (a partir de una descripción)

<details><summary>una guía de maniquí y dos personajes en cuatro orientaciones</summary>

![una guía de maniquí y dos personajes en cuatro orientaciones](../../../docs/characters.png)

</details>

Un NPC que solo está de pie no necesita ilustración ni rig: funciona como un prop. Claude pone en pose un maniquí liso a la altura real de la persona y lo renderiza en cada orientación (4 u
8). El modelo de imagen lo viste como lo describas. La primera orientación se dibuja primero y las demás la siguen, así sigue siendo la misma persona.

```json
{ "name": "barista",
  "character": { "body": "woman", "height": 1.63, "build": "slim", "directions": ["south-east", "south-west", "north-east", "north-west"] },
  "description": "a cheerful young café barista: a short dark-brown bob, a cream cable-knit sweater under a forest-green apron, ..." }
```

`"body"` es el maniquí liso que se pone en la pose: `"man"`, `"woman"` o `"child"` - tres figuras calvas que vienen con SpriteCast. (Antes de 0.29 era una figura de bloques; los dos personajes de arriba se dibujaron sobre ella.)

El ancla está entre los pies. Unos $0.08 por la primera orientación y $0.09 por cada una de las demás.

<details>
<summary><b>Poses, tus propios ángulos, y volver a dibujar una orientación</b></summary>

**Poses.** El maniquí tiene articulaciones. `"pose"` es una de `stand` (por defecto), `wave`, `point`, `hold` (manos juntas delante: una taza,
una bandeja, un libro), `arms-crossed` o `walk` (a media zancada). Describe lo que va con ella ("waving hello", "holding a coffee cup"). O da los ángulos tú mismo, y Claude puede ajustarlos
por ti ("sube más el brazo") y comprobarlos en el render gratuito:

```json
"pose": { "base": "stand", "arm": { "left": [[150, 10], [170, 10]], "right": [[150, 10], [170, 10]] } }
```
Cada extremidad son dos partes, superior e inferior (`[out, forward]` grados cada una): girada hacia su lado y luego llevada hacia delante. `left` y
`right` son los de la propia figura.

Se puede girar una palma (`"palm": {"left": "front"}` - la mano abierta de un saludo mira al frente). Y un brazo no puede atravesar el cuerpo ni el otro brazo: una vez puesta la pose, lo que se solapa se separa a empujones, así los brazos cruzados quedan uno sobre el otro.

![seis poses en el maniquí de hombre, de mujer y de niño: de pie, saludar, señalar, sostener, brazos cruzados, andar](../../../docs/mannequin-poses.png)

![un niño del pueblo saludando: la guía del maniquí de niño y el sprite terminado, de frente y de espaldas](../../../docs/mannequin-figure.png)

**Imágenes sueltas.** Estas figuras en pose son una imagen por orientación; para una caminata, ver [Personajes que caminan](characters.md#personajes-que-caminan).
Revisa tú cada orientación (la comprobación del contorno no ve una cabeza girada hacia el lado equivocado); vuelve a dibujar una con
`draw <spec> --yes --again --only north-west`.

</details>

## Sombras que coinciden con el dibujo

La sombra de la guía 3D es correcta para cosas sólidas como los muebles. Pero un dibujo tiene cosas que los bloques no tienen: pelo, la capucha de un abrigo,
hojas que se salen de una maceta.

<details>
<summary><b>Cómo se calcula la sombra</b></summary>

Así que SpriteCast también renderiza un **mapa de alturas** de la guía: a qué altura del suelo está cada píxel. Un punto a h metros de altura proyecta su
sombra a un paso fijo en pantalla (h por el desplazamiento de la luz), sea cual sea su profundidad. Así, cada píxel del dibujo toma la altura de
la guía que tiene debajo, o del píxel de guía más cercano para el pelo o las hojas que sobresalen de la guía, y se desplaza ese paso.

La forma es la del dibujo. Dónde empieza es cosa del modelo 3D: cada pie empieza su propia sombra, y la sombra de una maceta empieza en su
base. Solo lo que toca el suelo tiene que ser exacto. Más arriba (del 10 % al 35 % de la altura del objeto) la altura pasa suavemente a una
altura suave leída de la pantalla, así el pelo, los sombreros y las hojas proyectan una sombra natural en lugar de los bordes duros de la guía. Donde se apoya
(la guía hasta 12 cm: zapatos, la base de una maceta) se añade la propia sombra 3D de la guía, así la sombra se une al objeto como lo haría una real:
del lado opuesto a la luz, nunca delante. Las figuras en pose y las cosas `loose` la reciben; los props sólidos mantienen la sombra
3D, y los personajes que caminan proyectan la de su propio cuerpo 3D (arriba). Elige con `"shadow": "drawn" | "guide"`.

</details>

<details><summary>sombras a partir de los bloques y a partir del dibujo</summary>

![sombras a partir de los bloques y a partir del dibujo](../../../docs/shadows.png)

</details>

**La sombra de un personaje que camina es la luz tal como cae** (desde 0.20): el cuerpo 3D en su pose se aplasta contra el suelo en 16 direcciones del disco
del sol y 48 del cielo, y se suma lo que tapa cada una: la misma cuenta que [la sombra horneada de un objeto](pixel-art.md#light-shadow-wind). Por eso es
profunda donde pisan los pies y bajo el cuerpo y pálida en su borde lejano, y cambia con la pose de cada fotograma. Las tiras se muestran con el
`shadow_alpha` de character.json (0,56); los sets en pixel art la reciben en cinco pasos. `"shadow": "flat"` en la spec conserva la forma dura de antes.

<details><summary>la niña del impermeable caminando, corriendo y saltando sobre su sombra</summary>

![la niña del impermeable caminando, corriendo y saltando sobre su sombra: a la izquierda, como era, una forma dura de una sola intensidad; a la derecha, como cae la luz, profunda bajo los pies y suave y pálida en el borde](../../../docs/character-shadow.png)

</details>

## Cámaras

Isométrico 2:1 (por defecto, 30° hacia abajo), isométrico real, cenital 3/4, frontal, o `{"pitch": 40, "yaw": 30}` para tu propio ángulo - [la tabla](../../../docs/guide/es/props.md#cámaras) (en inglés).
