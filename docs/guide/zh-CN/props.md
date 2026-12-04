# 道具与场景、摆姿势的角色、阴影与相机

[← 返回 README](../../../README.zh-CN.md)

## 道具与场景

![引导图 → 精灵图](../../../docs/showcase.png)

让图像模型画"一把等距扶手椅"，你会得到一张好看但角度略微不对的图。再要一次，你会得到
另一个不对的角度和另一个尺寸。把十个放在同一块地面上，没有一个对得齐。

SpriteCast 给模型一张难以看错的引导图（万一看错了，会告诉你）：
1. Claude 用简单的方块按**真实米制尺寸**搭出物体。
2. 方块用你游戏的**精确相机**渲染。
3. 图像模型只是把这张引导图重绘成你的**美术风格**。
4. 绘制被抠出来并**贴合到引导图的外框**，所以它的尺寸和占地就是引导图的；轮廓
   不符合引导图的绘制会被标记，而不是被强行套上。它还会得到烘焙好的阴影和供引擎使用的锚点。

道具出来是绘画风格的（`cozy` 风格：平滑的明暗、细描边），或者是你自己一张图的风格。

## 一次会话的流程

![一次会话的流程](../../../docs/session.png)

你描述道具。Claude 只问缺少的信息：尺寸、朝向、你游戏的视角、你的风格。它免费渲染
引导图并给你看。它告诉你费用并等你确认。然后你得到 `sprite.png`、`shadow.png` 和
`sprite.json`。

## 示例

都在 [`examples/`](../../../examples) 里，每个都有它的 spec 和生成的文件（原始绘制保存为 WebP，以保持仓库较小）。

| | | |
|---|---|---|
| ![](../../../examples/reading_armchair/preview.png) | ![](../../../examples/potted_monstera/preview.png) | ![](../../../examples/arcade_cabinet/preview.png) |
| `reading_armchair`：9 个方块：座面、靠背、扶手、腿 | `potted_monstera`：一个花盆，植物作为一个整体体积给出 | `arcade_cabinet`：正面朝左下 |

<details><summary>四个朝向和一个俯视图</summary>

![四个朝向和一个俯视图](../../../docs/views.png)

</details>
`armchair_four_ways`：`views: [0, 90, 180, 270]`。后面的视图以第一个为参考来画，所以始终是同一把
椅子。`arcade_cabinet_topdown`：`camera: "topdown"`。`reading_armchair_tripo`：同一把扶手椅，用 Tripo 模型（见下文）。

示例中的 3D 模型（`reading_armchair_tripo`，以及行走角色的网格和骨骼）由 [Tripo](https://www.tripo3d.ai) API 生成。

## 更多细节：先做 3D 模型（Tripo）

<details><summary>方块与 Tripo 模型作为引导图的对比</summary>

![方块与 Tripo 模型作为引导图的对比](../../../docs/tripo.png)

</details>

当重要的只是东西放在哪、有多大时，方块就够了。想要更多细节（弯曲的扶手、收窄的腿、纽扣、
雕花），就先让 [Tripo](https://www.tripo3d.ai) 根据描述生成一个真正的 3D 模型。它的高度按方块给定的来做，
保持自身比例（它实际覆盖的占地会写入 `sprite.json`；`"shape": "box"` 则把它压进方块的外框），
然后它就成为引导图。图像模型于是在真实的形状上绘制，3D
阴影也是模型自己的。

```
$PYTHON skills/spritecast/scripts/isoprop.py model  armchair.json --yes   # Tripo text-to-model (~20-40 Tripo credits, ~2 min); the spec now uses it
$PYTHON skills/spritecast/scripts/isoprop.py yaws   armchair.json         # free: the model turned four ways; set "model": {"yaw": ...} to the right one
$PYTHON skills/spritecast/scripts/isoprop.py render armchair.json         # then draw, finish as usual
```
需要 `TRIPO_API_KEY`。方块会以 `blocks_draft` 的形式保留在 spec 中。

## 摆姿势的角色（根据描述）

<details><summary>一个人偶引导图和两个四个朝向的角色</summary>

![一个人偶引导图和两个四个朝向的角色](../../../docs/characters.png)

</details>

只是站着的 NPC 不需要插画，也不需要骨骼：它的做法和道具一样。Claude 按这个人的真实身高摆一个素体人偶，在每个朝向上渲染（4 或
8 个）。图像模型按你的描述给它穿上衣服。先画第一个朝向，其他朝向以它为准，所以始终是同一个人。

```json
{ "name": "barista",
  "character": { "body": "woman", "height": 1.63, "build": "slim", "directions": ["south-east", "south-west", "north-east", "north-west"] },
  "description": "a cheerful young café barista: a short dark-brown bob, a cream cable-knit sweater under a forest-green apron, ..." }
```

`"body"` 是摆姿势用的素色人偶：`"man"`、`"woman"` 或 `"child"`，SpriteCast 自带这三个没有头发的人偶。（0.29 之前它是用方块搭的人偶，上面两个角色就是画在那上面的。）

锚点在两脚之间。第一个朝向约 $0.08，其他每个朝向 $0.09。

<details>
<summary><b>姿势、自定义角度，以及重画单个朝向</b></summary>

**姿势。** 人偶有关节。`"pose"` 可以是 `stand`（默认）、`wave`、`point`、`hold`（双手在身前合拢：杯子、
托盘、书）、`arms-crossed` 或 `walk`（迈步中）。描述与之相配的内容（"waving hello"、"holding a coffee cup"）。或者自己给出角度，Claude 可以帮你调整
（"把手臂抬高一点"），并在免费渲染中检查：

```json
"pose": { "base": "stand", "arm": { "left": [[150, 10], [170, 10]], "right": [[150, 10], [170, 10]] } }
```
每条肢体分为上下两段（每段 `[out, forward]` 度）：先向身体侧面转出，再向前摆。`left` 和
`right` 是人物自己的左右。

手掌的朝向也可以指定（`"palm": {"left": "front"}`，挥手时张开的手朝前）。手臂也不会穿过身体或另一只手臂：姿势摆好之后，重叠的地方会被推开，所以抱臂时一只手臂叠在另一只上面。

![男人、女人、孩子人偶的六种姿势：站立、挥手、指向、捧着、抱臂、行走](../../../docs/mannequin-poses.png)

![挥手的村里男孩：孩子人偶的引导图和完成的精灵，正面和背面](../../../docs/mannequin-figure.png)

**单张图片。** 这些摆姿势的人物每个朝向一张图；要行走，见[行走角色](characters.md#行走角色)。
每个朝向都要自己看一遍（轮廓检查看不出头转错了方向）；用
`draw <spec> --yes --again --only north-west` 重画其中一个。

</details>

## 与绘画相符的阴影

3D 引导图的阴影对家具这类实体是对的。但绘制中有方块没有的东西：头发、外套的兜帽、
从花盆里垂出来的叶子。

<details>
<summary><b>阴影是怎么算出来的</b></summary>

所以 SpriteCast 还会渲染引导图的**高度图**：每个像素离地面有多高。离地 h 米的点在屏幕上
投下的阴影偏移固定的距离（h 乘以光线的偏移量），与深度无关。于是绘制中的每个像素取它下面
引导图的高度，对于超出引导图的头发或叶子则取最近的引导图像素的高度，再按那个距离移动。

形状是绘制的。起始位置是 3D 模型的：每只脚开始自己的阴影，花盆的阴影从它的
底部开始。只有接触地面的部分需要精确。再往上（物体高度的 10 % 到 35 %），高度逐渐过渡为
从屏幕上读出的平滑高度，所以头发、帽子和叶子投下自然的阴影，而不是引导图的硬边。在它站立的地方
（引导图 12 cm 以下的部分：鞋、花盆底部）会加上引导图自己的 3D 阴影，这样阴影和物体的衔接就像真实的
阴影一样：在背光的一侧，绝不会在前面。摆姿势的人物和 `loose` 物体使用这种阴影；实体道具保留 3D
阴影，行走角色投射 3D 身体自己的阴影（见上文）。用 `"shadow": "drawn" | "guide"` 选择。

</details>

<details><summary>来自方块的阴影与来自绘制的阴影</summary>

![来自方块的阴影与来自绘制的阴影](../../../docs/shadows.png)

</details>

**行走角色的阴影,就是光落下来的样子**(自 0.20 起):把摆好姿势的 3D 身体沿太阳圆盘的 16 个方向和天空的 48 个方向压到地面上,
再把每个方向挡住的部分加起来 —— 和[道具烘焙阴影](pixel-art.md#light-shadow-wind)是同一种算法。所以脚下和身体下方最深,远处边缘最淡,
并随每一帧的姿势变化。阴影帧条按 character.json 的 `shadow_alpha`(0.56)显示;像素套图分五级。
在 spec 里写 `"shadow": "flat"` 可保留以前那种单一浓度的硬边阴影。

<details><summary>雨衣女孩走、跑、跳时和她的阴影 —— 左</summary>

![雨衣女孩走、跑、跳时和她的阴影 —— 左:以前,一种浓度的硬边形状;右:现在,脚下最深,边缘柔和而淡](../../../docs/character-shadow.png)

</details>

## 相机

2:1 等距（默认，俯视 30°）、真等距、3/4 俯视、正面，或用 `{"pitch": 40, "yaw": 30}` 指定任意角度 —— [表格](../../../docs/guide/zh-CN/props.md#相机)（英文）。
