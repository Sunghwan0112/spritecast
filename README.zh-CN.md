<h1 align="center"><img src="docs/banner.gif" alt="SpriteCast" width="100%"></h1>

![只用 GPT：只有一个方向，总是同一条腿在前，没有阴影。SpriteCast：同一个角色在游戏地面上朝八个方向行走，每个方向都有阴影；3D 人体模型上的闪电斩击、闪电突进和射击；像素画版本；以及横版卷轴游戏用的石狼、鹿、卫兵、草药商、主角，各自走在画它所依据的人偶旁边，还有 Lv 10 成为骑士的主角](docs/hero.zh-CN.gif)

<p align="center"><i>同一个图像模型，同一张角色设定图。左：让 GPT 画行走，原样输出的结果。右：3D 带来的东西。<br>下：横版卷轴游戏的生物和人，现在连主角也是，每个都画在旁边那个素色人偶的走路上。</i></p>

<p align="center"><b>放进一张插画，得到一个游戏角色。</b><br>
一个用于 Claude Code 的 2D 精灵图生成器，等距或横版卷轴都行：8 方向行走、动作和像素画，<br>
都按你游戏的相机角度生成，每一帧下面都有 3D 阴影，还有能摆在旁边的道具 ——<br>
以及不必每个都做 3D 模型、画在 SpriteCast 自带 3D 人偶走路姿势上的角色、怪物和镇民。</p>

<p align="center"><a href="https://github.com/Sunghwan0112/spritecast/stargazers"><img src="https://img.shields.io/github/stars/Sunghwan0112/spritecast?style=social" alt="GitHub stars"></a> <a href="https://www.tripo3d.ai"><img src="https://img.shields.io/badge/thanks%20to-Tripo-111111?style=flat" alt="Thanks to Tripo - API credits for the mannequins"></a></p>

<p align="center">
<a href="#能做什么">能做什么</a> ·
<a href="docs/guide/zh-CN/characters.md#行走角色">角色</a> ·
<a href="docs/guide/zh-CN/characters.md#人偶画在-spritecast-的-3d-人偶的走路上">人偶</a> ·
<a href="docs/guide/zh-CN/characters.md#横版卷轴游戏只画一个朝向怪物用-2d-画">横版卷轴</a> ·
<a href="docs/guide/zh-CN/pixel-art.md#像素画街机尺寸">像素画</a> ·
<a href="docs/guide/zh-CN/props.md#道具与场景">道具</a> ·
<a href="#安装">安装</a> ·
<a href="#常见问题">常见问题</a> ·
<a href="README.md">English</a> · <a href="README.ko.md">한국어</a> · <a href="README.ja.md">日本語</a> · <a href="README.es.md">Español</a> · <a href="README.pt-BR.md">Português</a>
</p>

![一辆拉面小摊车的 3D 模型的四个面，以及同样四个面的像素画精灵图，旁边是小小的像素角色](docs/pixel-props.zh-CN.png)

<p align="center"><i>不只是人，物体也行：任何物体都能做成像素画，任意一面，与角色同一比例。<a href="docs/guide/zh-CN/pixel-art.md#像素画道具任何物体任何一面">做法</a>。</i></p>

```
claude plugin marketplace add Sunghwan0112/spritecast
claude plugin install spritecast@spritecast
```

然后直接说：*"这是我的角色（hero.png）。让她朝 8 个方向走。"*
**想免费试用、不需要密钥**，就让 Claude *"try SpriteCast"*。

画图由图像模型完成（OpenAI 的，用你自己的密钥）。身体、动作、角度和阴影来自 3D，所以
每一帧都是同一个人，而且她真的在走。

<h2 align="center">🆕 现在画在 3D 人体模型上</h2>

<p align="center"><img src="docs/fashion-show.gif" alt="同一位女性在俯视的红毯上朝镜头走来，服装接连变换——天蓝色连衣裙、米色风衣、炭灰色宽松西装外套、黑色皮夹克——天鹅绒围绳后的摄影师闪光灯不断" width="100%"><br><i>一个人，四套造型，走在红毯上：每套衣服都画在女性人体模型的同一段走路上，俯视，朝我们走来。每套造型一张设计图加 8 帧走路，$0.12——换衣服，动作不变。</i></p>

<p align="center"><b>大更新 (0.32)。</b>每个动作都画在 SpriteCast 自己的 3D 人体模型上 - 不需要角色的 3D 模型。<br>
图像模型不仅跟随模型的姿势,还跟随它的<b>比例</b> - 身高、四肢长度、体型。所以角色的样子和动作由模型决定。<br>
这就是模型最重要的原因,每一个都精心制作。<br>
走路、技能自带的 86 个免费动作中的任意一个(攻击、转身、竖大拇指)、手中的剑或手枪、两个动作之间的姿势、挥动的轨迹 - 直接导出到 Godot、Phaser、Unity、Aseprite。<br>
<b>一套指引,任意多种外观:</b>雨女孩升级后换上盔甲和更长的剑,每个动作都保持不变。</p>

<p align="center"><img src="docs/levelup.gif" alt="素色 3D 人体模型在走路、挥动品红色的棒子,旁边是画在它上面的三次雨女孩 - 雨衣和伞、骑士、更高阶的骑士 - 每个动作都一样" width="100%"></p>

<p align="center"><b>感谢 <a href="https://quaternius.com">Quaternius</a>!</b> 他免费公开的 Universal Animation Library 1、2(CC0)现已随附在 <code>skills/spritecast/motions</code> 中 - 走路、待机、战斗、农活等动作拿来即用。如果对你有帮助,请在 <a href="https://www.patreon.com/quaternius">Patreon</a> 上支持 Quaternius。</p>

<p align="center"><b>想要的动作不在这 86 个里？</b>到 <a href="https://www.mixamo.com">Mixamo</a>（用 Adobe 账号免费）找，下载成 FBX（30 fps，Without Skin）交给 SpriteCast，它会像其他动作一样套到人体模型上。Mixamo 文件不要放进公开仓库。</p>

<p align="center"><img src="docs/rain-girl-fight.gif" alt="雨衣女孩摆出架势、挥砍、闪电突进、双手开枪" width="72%"><br><i>用免费动作战斗的雨衣女孩:架势、Quaternius 的剑击用 <code>compose.py</code> 和架势烘焙在一起,砍完回到架势;接着闪电突进(<code>dashfx.py</code>);再双手握住附带的手枪(<code>props/pistol.glb</code>,用 Tripo 制作)开枪。斩击用闪电特效(沿剑刃的闪电、横斩时环绕身体的光环、残影、击中瞬间发亮的身体、最后一击劈向地面的闪电 - 每种都能在 <code>bodyedit.py</code> 里逐帧开关),枪用平滑的枪口火光和拖着橙色尾迹的铜子弹(游戏单独发射的小图,附命中火花),枪口位置是在 <code>bodyedit.py</code> 里直接标在画好的帧上的。</i></p>

<p align="center"><b>用眼睛检查,不重画就能修。</b> 由于 AI 绘图的特性,动作中间偶尔会混进一帧别扭的画面。<code>bodyedit.py</code> 把所有动作连起来播放,可以去掉帧、复制帧、调整顺序、调整身体比例、擦掉残留的白边,结果立刻可见。<br>大多数情况下没有需要修的地方;有问题时,也不用多花钱重画,边用眼睛确认质量边修改。 流程里已经有在动作之间自动统一头部大小的功能(到一定程度);如果还是对不上,或者腿、躯干的比例和前一张图不一样,也在这里调整 - 工作量不大,而且随着 GPT Image 版本更新,各张图之间的比例一致性应该会更好。<br><img src="docs/bodyedit.png" alt="bodyedit.py:走路的各帧、可移动/复制/移除的播放顺序,以及所有动作连起来的播放" width="80%"></p>

<p align="center"><img src="docs/mannequins.gif" alt="二十个素色人偶按真实比例并排站在身高刻度前原地行走:幼儿、Q版、儿童、矮人、少女、少年、老奶奶、丰满的女人、偶像身材的女人、女人、性感身材的女人、老爷爷、肌肉女人、胖男人、男人、偶像身材的男人、高个女人、肌肉男人、高个男人、巨人" width="100%"></p>

<p align="center"><img src="docs/people-drawn.gif" alt="在每个新人偶上各画一个动漫风的现代角色,15 人按真实比例原地行走:穿黄雨衣的幼儿、Q 版女高中生、矮人修车工、奶奶、咖啡店老板、K-pop 偶像、红裙爵士歌手、爷爷、运动员、厨师、男偶像、绿裙模特、私人教练、长大衣模特和巨人保镖" width="100%"><br><i>每个新人偶画一个角色 —— 一张设计图加 8 帧行走,每个 $0.12。体型来自人偶:厨师的肚子、老人微驼的背、矮人短短的步子。</i></p>

<p align="center"><img src="docs/wrong-mannequin.gif" alt="同样三个设计 —— 矮人修车工、发福的厨师、Q 版女高中生 —— 各自在所依据的人偶旁行走:用对的人偶时体型不变;在普通男人或女人人偶上,矮人腿变长、厨师肚子变小、Q 版头变小腿变长" width="90%"><br><b>为什么要选对人偶。</b> 同一个设计在两个人偶上行走:图像模型更跟随人偶的比例而不是设计 —— 在普通男人人偶上矮人腿变长、厨师肚子变小;在女人人偶上 Q 版头变小、腿变长。选好体型,或者让描述替你选。</p>

<p align="center"><b>现在有 20 个人形人偶 (0.37)。</b> 多种体型的男人和女人 —— 肌肉、丰满、年长、高挑、偶像般纤瘦、性感 —— 还有少年、少女、儿童、幼儿、矮人、巨人和 Q 版,四足动物和蜥蜴照旧。<br>图像模型按人偶的体型画你的角色,所以发福的旅店老板在每个动作里都是发福的。在描述里写上 —— "a stout innkeeper"、"an old witch"、"a dwarf blacksmith"、"a K-pop idol" —— 就会选中对应的人偶,也可以直接写 <code>"mannequin": "heavy_man"</code>。</p>

<p align="center"><b>感谢 <a href="https://www.tripo3d.ai">Tripo</a>!</b> 感谢他们给 SpriteCast 的 API 额度,这 15 个新人偶就是用这些额度建模和绑定骨骼的。谢谢!</p>

<p align="center"><img src="docs/chibi-pixel.gif" alt="四个 Q 版像素角色在等距地面上带着影子朝镜头走来:戴巫师帽的魔法少女、披红斗篷的少年骑士、戴草帽的农家少年、系围裙的商人" width="100%"><br><b>像大多数像素游戏一样用 Q 版。</b> 先在 Q 版人偶上画设计图,再给每个角色做自己的 3D 模型(Tripo —— 像素画总是用自己的模型),以同一身体大小(<code>--body 68</code>,帽子不会把人缩小)画一个朝向:每个约 $0.37 加 75 Tripo 点。</p>

<p align="center"><img src="docs/chibi-attack.gif" alt="Q 版骑士挥短剑斩击,Q 版魔法师张开手施法,配上自带的像素斩击特效和指尖的奥术特效" width="70%"><br>用自带的免费动作做的攻击:骑士用 Quaternius 的剑击(手持自带的 CC0 短剑),魔法师把他的施法动作(起手、保持、发射、收回)连成一个(<code>compose.py</code>),从张开的手中施法。斩击和奥术特效来自自带的像素特效。每个动作约 $0.22。</p>

**所有东西用同一个角度。** 等距游戏看起来像 AI 做的，原因很少是某一张图画得差，而是不同机位看到的东西摆在一起：从斜上方画的角色站在平铺的方形贴图上，旁边放着图标包里正面的爱心和药水。不只是角色、树木和地面，连她捡起的爱心和药水，都用同样的等距视角、同样的光来画——每样都有自己的 3D 模型和影子——游戏就不再像拼贴出来的。（像顶部的生命爱心这类贴在屏幕上的 UI 可以保持正面，用同一个 3D 爱心从正面画即可。）

![同一场景：左边是以前的游戏——方形草地贴图和图标包里正面的爱心和药水；右边是现在——3D 草地，以及用 3D 模型按游戏角度做出的爱心和药水及其影子](docs/one-angle.png)

<a name="cost"></a>免费，MIT 许可：你直接付费给 OpenAI 和 Tripo（Tripo 1 点 = $0.01），作者不收任何钱，每个付费步骤都会显示费用并等你确认。一个会走路的角色用它自己的 3D 模型约 **$3**，画在 SpriteCast 自带的 3D 人偶上约 **$0.55**，道具只要几美分，横版卷轴游戏的一个怪物约 **$0.18**；3D 引导图、收尾、地面（草地、小路、水洼）、3D 影子、半透明、生物的姿势、风、导出到 Phaser 和 Godot 以及试用都免费。

<details><summary>各项费用</summary>

| | 你提供 | 你得到 | 约 |
|---|---|---|---|
| **会走路的角色** | 一张插画 | 8 方向行走、站立视图、每帧影子 | **$2.9**（绘制 $2.1 + Tripo $0.75） |
| **画在 3D 人偶上的会走路的角色** | 一段描述和一张你游戏里的图 | 从上方看的 8 方向走路（或侧面），画在 SpriteCast 自带的 3D 人偶上，不做角色的 3D 模型 | **$0.54**（设计图 $0.06 + 每个朝向 $0.06） |
| **更多动作** | 动作名称（Tripo：快），或自带的免费动作（更自然） | 跑、跳、斩、投掷……8 方向 | 每个动作 **$0.8–1.5**（绘制 $0.7–1.4 + Tripo $0.10；自带动作免费） |
| **像素画** | 会走路的角色 | 约 100 px 高的像素精灵 | 8 方向行走 **$1.35**（每张 $0.075） |
| **动物** | 一张插画 | 四足行走 8 方向 | **$2.8**（绘制 $2.5 + Tripo $0.30） |
| **横版卷轴游戏的主角** | 一张插画 | 从侧面看的走路和站立（只画一个朝向，另一个是它的镜像）、她的动作 | **$1.1**（绘制 $0.33 + Tripo $0.75），每个动作约 $0.3 |
| **横版卷轴游戏的怪物或镇民** | 一段描述和一张你游戏里的图 | 设计图、画在人偶姿势上的走路、一张四个瞬间的图（被击中、散开） | **$0.18**（每张图 $0.06；不做它的 3D 模型） |
| **坐下** | 会走路的角色 | 8 方向坐姿，放在你的道具上 | **$0.22**（四个朝向：$0.11） |
| **道具、摆好姿势的 NPC** | 一段描述 | 精灵、影子、锚点 | **$0.08**（每多一个朝向 $0.09） |
| **像素画道具** | 一段描述 | 各个方向的像素精灵，与像素角色同比例 | 一个方向 **$0.28**（Tripo $0.20 + 每个方向 $0.08） |

这些是每个脚本在花钱之前显示的数字；实际账单略低一些（一个道具的绘制：$0.068）。

</details>

**没有 API 密钥？在 ChatGPT 应用里手动绘制。** `pixelart.py CHAR.json --manual`（其他步骤用 `SPRITECAST_DRAW=manual`）不调用 API，不花钱：每张表都会成为本地页面（127.0.0.1:8790）上的一个任务，页面会显示要发送的内容。在 ChatGPT 的新对话里（免费方案也可以，在其次数限制内）发两条消息：先发参考图，它只回答“ready”；再发引导图和提示词，它才开始画。保存结果，它会自动从下载文件夹取走。用雨中女孩的行走测试过：只给引导图时，8 帧都是同一个角色；先发参考图时（3 帧），雨衣的纽扣也画出来了。结果仍比 API 的略朴素，可能有一两帧需要重画。

## 能做什么

![从上方看、朝 8 个方向走路的城堡卫兵，每个朝向旁边是画他时所依据的素色人偶的走路，两者都带影子](docs/mannequin-walk.gif)

<p align="center"><b><a href="docs/guide/zh-CN/characters.md#人偶画在-spritecast-的-3d-人偶的走路上">人偶</a></b>：由一张设计图画在 SpriteCast 的 3D 人偶上的 8 方向走路，约 $0.55，不做角色的 3D 模型。</p>

| | |
|---|---|
| ![8 个朝向的行走](docs/character-walk.gif) | ![拿着雨伞跑、跳和挥砍](docs/actions.gif) |
| **[8 个朝向的行走](docs/guide/zh-CN/characters.md#行走角色)**，只需一张插画，每帧一个阴影 | **[动作](docs/guide/zh-CN/characters.md#更多动作跑跳挥砍)**：跑、跳、挥砍，或 86 个自带免费动作中的任意一个 |
| ![像素画精灵图在等距地面上朝五个方向扔雪球](docs/pixel-throw.gif) | ![一只穿黄色雨衣的橘色虎斑猫朝 8 个方向行走](docs/animal-walk.gif) |
| **[像素画](docs/guide/zh-CN/pixel-art.md#像素画街机尺寸)**，高约 100 px，包括拿在手里和扔出去的东西 | **[四足动物](docs/guide/zh-CN/characters.md#四足动物)**，不用买骨骼绑定 |
| ![雨中女孩坐在十种不同的座位上](docs/seats.png) | ![引导图 → 精灵图](docs/showcase.png) |
| **[坐姿](docs/guide/zh-CN/characters.md#坐姿)**，坐在你的道具上，她前面的扶手由 3D 算出 | **[道具](docs/guide/zh-CN/props.md#道具与场景)**，按真实尺寸，全都在同一块地面上 |
| ![藤编孔雀椅的像素画,分别在太阳、阴天、裸灯泡、前后两处灯和高处的大灯下(橡木地板随灯光明暗) —— 阴影由 3D 模型烘焙,藤编处透光](docs/indoor-shadows.png) | ![像素风的树(两个面)在风中摇动 —— 叶团一次移动一个像素,树干不动,阵风时树顶倾斜 —— 以及从 3D 模型分出的叶团(着色显示)](docs/sway.gif) |
| **[从 3D 模型烘焙的阴影](docs/guide/zh-CN/pixel-art.md#light-shadow-wind)**:太阳、阴天,或你自己摆放的灯 | **[叶间的风](docs/guide/zh-CN/pixel-art.md#light-shadow-wind)**,来自同一个模型,一枝一枝地摇 |
| ![一款横版卷轴游戏：城门口的雨衣女孩，身边有一名卫兵和一名草药商，城墙顶的走道上一只石狼，木栈道上方一朵雨云](docs/side-game.png) | ![石狼、野猪和鹿各按自己的步幅行走](docs/creature-walk.gif) |
| **[横版卷轴游戏](docs/guide/zh-CN/characters.md#横版卷轴游戏只画一个朝向怪物用-2d-画)**：只画一个朝向，另一个是它的镜像 | **[用 2D 画的怪物和人](docs/guide/zh-CN/characters.md#横版卷轴游戏只画一个朝向怪物用-2d-画)**：画在人偶的走路姿势上，不必每个都做 3D 模型 |

## 可以这样提要求

- *"这是我的角色（hero.png）。让她朝 8 个方向走。"*
- *"加上跑和跳。再加一个投掷，这是片段（Throw.fbx）；在她手里放一个雪球。"*
- *"我们的游戏是像素画。把她的行走和投掷做成像素精灵图，高约 96 px。"*
- *"让她坐下，把她放到这张扶手椅上。"*
- *"做一个店主 NPC，穿棕色开衫的老人，四个方向。"*（摆姿势的人物：有描述就够了）
- *"做一个等距书架，高 1.8 m，摆满书，用 cozy 风格。"*
- *"我们在做横版卷轴游戏。做出她从侧面看的走路和攻击。"*
- *"再给它做一只狼、一头野猪和一个镇上的卫兵，不要每个都做 3D 模型。"*
- *"这是我游戏里的一个道具（props/barrel.png）。照这个风格做一个配套的木箱。"*

## 为什么可行

图像模型无法在帧与帧之间保持同一个身体和姿势。用文字让它画行走，它会给你八张好看但并不在走的图，
也就是最上面那张图的左边，原样输出：

| 只用 GPT | SpriteCast |
|---|---|
| 八帧都是同一条腿在前 | 腿的动作来自 3D 行走 |
| 手臂随机抽动 | 手臂与腿反向摆动 |
| 相机在视平线高度 | 你游戏的相机（默认俯视 30°） |
| 没有阴影 | 3D 身体自己的阴影，逐帧 |

所以 SpriteCast 从不让它干这件事。**动作由 3D 完成；图像模型只负责重绘**每一帧渲染图，画成你插画的
样子。每张画之后都会被贴合回它的渲染图并与之对照：画成别的姿势的帧会被标记出来，可以
重画，绝不会被硬挤进去。道具也是同样的做法，只是用真实尺寸的方块代替骨骼。

## 用它做的游戏

两个作为示例做的小游戏，各花了大约一天，里面的每一张图都出自 SpriteCast——用来展示你能用它做出什么。

### Rain Girl：等距像素画

<p align="center"><a href="https://sunghwan0112.github.io/rain-girl/"><img src="docs/rain-girl-play.gif" alt="Rain Girl:穿黄色雨衣的女孩,像素风的树、岩石、灌木,红、绿、紫色的火焰怪物和燃烧的地面" width="100%"></a></p>

<p align="center"><a href="https://sunghwan0112.github.io/rain-girl/"><b>▶ 在浏览器里直接玩</b></a> &nbsp;·&nbsp; <a href="https://github.com/Sunghwan0112/rain-girl">游戏代码</a><br>不用安装,不用注册。</p>

<p align="center"><i>Rain Girl,一个小型像素动作游戏:穿黄色雨衣的女孩用伞里的水扑灭火焰怪物,不让森林烧起来。</i></p>

- **女孩和森林:**用 Tripo 模型以游戏镜头(2:1、俯视 30°)渲染,再重画成 96px 像素画:她的行走、攻击和水是四个方向,七个道具各从四面画,光都从同一侧来。
- **特效**来自 SpriteCast 附带的 [PVFX Foundry](https://nerijs.itch.io/pvfx-foundry)(CC0)253 个,`fxpack.py` 按你的精灵尺寸导出。
- 更多 - 道具、连击、特效近景:[制作记录](docs/guide/rain-girl.md)(英文)。

### The Castle Wall：横版卷轴游戏

<p align="center"><a href="https://sunghwan0112.github.io/rain-girl-castle-wall/"><img src="docs/castle-wall-play.gif" alt="The Castle Wall：城门口的雨衣女孩，身边有一名卫兵和一名草药商，城墙顶的走道上一只石狼，木栈道上方一朵雨云，下着雨" width="100%"></a></p>

<p align="center"><a href="https://sunghwan0112.github.io/rain-girl-castle-wall/"><b>▶ 在浏览器里直接玩</b></a> &nbsp;·&nbsp; <a href="https://github.com/Sunghwan0112/rain-girl-castle-wall">游戏代码，以及每张图是怎么做的</a><br>不用安装,不用注册。</p>

同一个女孩来到手绘的横版世界,在城墙上猎杀被雨唤醒的东西。主人公(升级时换三种样子)、五种怪物、三个镇民,全都没有自己的 3D 模型,画在 SpriteCast 的人偶上;地图用 2D 绘制。方法:[横版卷轴游戏](docs/guide/zh-CN/characters.md#横版卷轴游戏只画一个朝向怪物用-2d-画)。

## 详细指南

概览之后的全部内容,一步步来:

- **[角色:行走、动作、特效、坐姿、手动修正](docs/guide/zh-CN/characters.md)** - 人偶或 3D 模型上的 8 方向与侧视行走、动物、2D 画的怪物、动作·特效·衔接、坐姿、手动修正
- **[像素画:角色、道具、光、风与地面](docs/guide/zh-CN/pixel-art.md)** - 像素画角色与道具、颜色与调色板、像素编辑器、来自 3D 模型的光·影·风、地面
- **[道具与场景、摆姿势的角色、阴影与相机](docs/guide/zh-CN/props.md)** - 道具与场景、会话流程、示例、先做 Tripo 3D 模型、根据描述摆姿势的角色、与绘画相符的阴影、相机
- **[Engines (English)](docs/guide/engines.md)** - Godot、Phaser、Unity、Aseprite,原理,排错,发送的数据(英文)
- **[Rain Girl](docs/guide/rain-girl.md)** - Rain Girl 游戏是怎么做的(英文)

## 放进你的引擎

`export.py <name>/out`（免费）直接生成 **Godot 4、Unity、Phaser 3、Aseprite** 用的文件：身体、阴影和挥动特效按名字播放（`play("walk", "south-east")`）。道具连同阴影、光、风和碰撞导出到 Phaser 和 Godot。也可以自己读 `sprite.json` / `character.json` 里的数值。**[docs/guide/engines.md](docs/guide/engines.md)**（英文）—— 还有逐步的工作原理、常见错误和发送内容。

## 安装

在终端中：
```
claude plugin marketplace add Sunghwan0112/spritecast
claude plugin install spritecast@spritecast
```
或者在 Claude Code 内：`/plugin marketplace add Sunghwan0112/spritecast`，然后 `/plugin install spritecast@spritecast`。

**另外只需要** Python 3.9+ 和一个浏览器（Chrome 或 Edge，每台 Windows 都有）。第一次使用时，Claude 会运行环境
检查（`doctor.py --fix`）：它在 `~/.cache/spritecast/` 中创建自己的 venv 并装上几个包（约 10 秒），不动你的
Python，并告诉你每样东西是做什么用的。不需要手动安装任何东西。

<details>
<summary><b>自己运行脚本</b></summary>

**自己运行脚本。** Claude 会替你运行它们。要在本仓库的克隆中手动运行，请使用
`doctor.py` 最后一行打印的 Python（`PYTHON=...`）；`--fix` 之后它是 `~/.cache/spritecast/venv/bin/python`（Windows：
`%USERPROFILE%\.cache\spritecast\venv\Scripts\python.exe`）。普通的 `python` 可能没有这些包（`No module named ...`）。下面的命令
把它写成 `$PYTHON`：
```bash
python3 skills/spritecast/scripts/doctor.py --fix
PYTHON=$(python3 skills/spritecast/scripts/doctor.py | sed -n 's/^PYTHON=//p')
$PYTHON skills/spritecast/scripts/isoprop.py --help
```
在 Windows 上，用 PowerShell：
```powershell
python skills/spritecast/scripts/doctor.py --fix
$PYTHON = "$env:USERPROFILE\.cache\spritecast\venv\Scripts\python.exe"
& $PYTHON skills/spritecast/scripts/isoprop.py --help
```
在那里，把下面的 `$PYTHON ...` 命令写成 `& $PYTHON ...` 来运行。

</details>

| 什么 | 用途 | 是否必需 |
|---|---|---|
| Python 3.9+ | 运行脚本 | 是 |
| numpy, pillow, scipy | 抠图、贴合、阴影 | 是（自动安装） |
| playwright + Chrome 或 Edge | 在你的电脑上渲染 3D 引导图（免费） | 是（自动安装；会使用你已有的浏览器） |
| onnxruntime + 一个 224 MB 的模型 | 仅限角色：在白纸上保住白鞋的 AI 抠图 | 角色需要（自动下载一次） |
| `OPENAI_API_KEY` | 绘制 | 绘制需要 |
| `TRIPO_API_KEY` | 3D 模型：行走角色的模型（带骨骼和行走），或为了更多细节而做的道具模型 | 行走角色需要；用方块做的道具、摆姿势的角色和 `creature.py` 不需要 |

**先免费试用，不需要密钥：** 让 Claude *"try SpriteCast"*。它会在你的电脑上渲染某个示例的引导图，并用
示例自带的绘制完成收尾（`isoprop.py try`），让你在付费之前看到完整流程。

<details>
<summary><b>密钥：放在哪里，以及 OpenAI 的验证</b></summary>

密钥：**放在插件的设置里。** 启用 SpriteCast 时，Claude Code 会要求你填写（之后要修改：`/plugin` → SpriteCast → configure）：
OpenAI 密钥，如果要做行走角色还有 Tripo 密钥——从 Tripo 的 API 平台获取，API 积分也在那里购买（每个角色 75，每个动物 30）。
它们保存在系统的凭据存储中，以掩码显示，并在会话开始时交给 SpriteCast 的脚本。如果设置里没有，
环境变量中已有的密钥仍然有效：

```bash
export OPENAI_API_KEY=sk-...          # macOS / Linux (add it to ~/.zshrc or ~/.bashrc to keep it)
```
```powershell
setx OPENAI_API_KEY "sk-..."          # Windows (then open a new terminal)
```
在 Windows 上，只有当 Claude Code 在 Git Bash 中运行命令时（安装了 Git 时的默认设置），设置才会传给脚本；在
PowerShell 中请使用环境变量。无论哪种方式，都请在启动 Claude Code 之前设置或修改密钥：运行期间设置的密钥
要重启后才能生效。你的密钥留在你的电脑上，只会发送给 OpenAI。

OpenAI 可能会要求你先验证组织，密钥才能使用图像模型（platform.openai.com → Settings →
Organization）：在第一次绘制前做一次即可。

</details>

除了绘制（OpenAI）和 3D 模型（Tripo，或选用的 Meshy），一切都在你的电脑上运行。[发送什么、下载什么](docs/guide/engines.md#what-it-sends-and-fetches)（英文）。

## 路线图

接下来的计划，大致按这个顺序（没有日期，会根据反馈调整）：
- **贴合座位的姿势与乘骑**：按座位调整的姿势，角色坐进推车和载具。
- **旋转的物体**：载具平滑转动，而不是在 8 个朝向间跳变。
- **夜间版本**：发光部分（窗户、灯泡、霓虹）的遮罩。
- **可穿过的道具，自动化**：从 3D 引导算出前景部分（目前在修图页面手绘）。
- **更多手持物**（剑、法杖）和不需要手持物的特效（踢腿、脚步溅水）。
- **小尺寸精灵**：一步从普通设计做出小设计，32px 的脸无需手修。
- **像素集的引擎导出。**

每个版本改了什么，见 [CHANGELOG.md](CHANGELOG.md)。

## 反馈

反馈决定接下来做什么，因反馈而做的改动会在更新日志中标注。
- **出了故障**：用 bug 表单提一个 [issue](https://github.com/Sunghwan0112/spritecast/issues/new/choose)，你的操作系统、Python 版本、
  命令和报错信息最有帮助。
- **一个想法或缺少的功能**：[issues](https://github.com/Sunghwan0112/spritecast/issues/new/choose) 中的功能请求表单。
- **展示你的作品，或询问怎么做**：[Discussions](https://github.com/Sunghwan0112/spritecast/discussions)。

## 说明
- 输出归你所有。
- 不要在描述中使用真实品牌、商标以及现有游戏中的角色。
- 未经在世艺术家许可，不要用他们的作品作为你的风格图片。
- 用于角色肖像的 `photo`：只能使用本人同意的照片。
- 实体道具得到方块的 3D 阴影；摆姿势的人物和 `loose` 物体得到绘制形状的阴影（见阴影）；
  行走角色得到 3D 身体的阴影。
- 设置：`SPRITECAST_MODEL`（默认是 `gpt-image-2.6-sunburst`；设为 `gpt-image-2.5-sunburst` 则用上一代模型绘制）和 `SPRITECAST_QUALITY`（`low` | `medium` | `high`）。

## 常见问题
- **要花多少钱？** 见靠近开头的[各项费用](#cost)。
- **我需要哪些密钥？** 绘制需要 `OPENAI_API_KEY`，行走角色和动物需要 `TRIPO_API_KEY`（Meshy 可选）。放在哪里，以及
  OpenAI 的验证：[密钥](#安装)。
- **这不就是 AI 绘画吗？** 是的：上色是图像模型做的；尺寸、相机角度、
  行走和阴影都来自 3D（[为什么可行](#为什么可行)）。你可以用自己的美术作为风格，或者设置 `"draw": false`，让图像模型不画行走
  角色的帧：3D 渲染图就是帧。转面图仍然要画，除非你带上自己绑好骨骼的模型
  （[跳过绘制](docs/guide/zh-CN/characters.md#跳过绘制直接用-3d-渲染作为帧)）。
- **像素画要一帧一帧自己画吗？** 不用。图像模型照着 3D 渲染来画，后续处理是自动的；一张图放几帧也是按渲染大小算出来的。剩下的只是在[像素编辑器](docs/guide/zh-CN/pixel-art.md#像素画街机尺寸)里每帧改几个像素。
- **它做不到什么？** 行走角色要从面朝前方、站直的插画开始。像素画适用于 96 px，以及专门设计成小个子的
  角色的 64 px；32 px 的一套由 64 的生成，脸更粗糙
  （[路线图](#路线图)）。摆姿势的单张图片（挥手、指向、拿着……）只需要描述。地毯这类又大又平的东西最好俯视绘制再斜贴到地面上
  （[技巧](skills/spritecast/reference/tips.md)）。结果要自己看一遍：轮廓检查看不出头转错了方向。
- **支持哪个引擎？** 任何能用 PNG 的引擎：你会得到精灵图、它的阴影和 JSON 中的锚点。Phaser、Godot 和 Unity 的用法见
  [放进你的引擎](#放进你的引擎)。

## 许可证
MIT：代码和示例（图片、帧条以及雨中女孩的骨骼模型都包括在内）。three.js（内置于 `skills/spritecast/scripts/vendor/three`）是 MIT，© three.js authors. `skills/spritecast/effects/pvfx` 中的特效是 Pixel VFX Studio 的 PVFX Foundry，CC0 1.0（见该处的 LICENSE.txt）。 `skills/spritecast/motions` 中的动作为 CC0 1.0:Quaternius 的 Universal Animation Library 1、2(Standard),以及 Tomás Laulhé 的 RobotExpressive(Don McCurdy 为 three.js 转换)- 许可证与说明文件在该文件夹中。 `skills/spritecast/effects/smooth` 中的平滑特效图片来自 Kenney 的 Particle Pack(kenney.nl),CC0 1.0(同目录的 License-Kenney.txt);斩击光带是在这里制作的。`skills/spritecast/props` 中的手枪由 Tripo 根据文字生成,与其余部分一样采用 MIT。
