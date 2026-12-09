<h1 align="center"><img src="docs/banner.gif" alt="SpriteCast" width="100%"></h1>

![上方：只用 GPT / Nano Banana 对比 SpriteCast。单独画时每帧朝向都在变、姿势重复，没有影子，只有一个方向；SpriteCast 保持同一朝向、步伐连贯，带 3D 影子。下方：一句描述穿黄色雨衣女孩的话和她的正面、侧面、背面三视图；走路的 3D 人偶；在它上面画出的女孩，以及同样走法的 Lv 5、Lv 10 骑士造型；用剑、闪电突进和手枪战斗；带影子朝 8 个方向行走的女大学生；四个 Q 版像素角色；还有可导出到 Godot、Unity、Phaser、Aseprite 的横版游戏画面](docs/hero.zh-CN.gif)

<p align="center"><i>左上是让 GPT 画走路、原样输出的结果。其余每一张都是 SpriteCast 自己生成的。</i></p>

<p align="center"><b>放进一张插画，得到一个游戏角色。</b><br>
一个 Claude Code 技能，专做 2D 游戏精灵图——等距或横版卷轴，手绘风或像素画——<br>
真的会走、会打、会放技能，按你游戏的相机角度，每一帧都带阴影，直接放进你的引擎。</p>

<p align="center"><a href="https://github.com/Sunghwan0112/spritecast/stargazers"><img src="https://img.shields.io/github/stars/Sunghwan0112/spritecast?style=social" alt="GitHub stars"></a> <a href="https://www.tripo3d.ai"><img src="https://img.shields.io/badge/thanks%20to-Tripo-111111?style=flat" alt="Thanks to Tripo - API credits for the mannequins"></a></p>

<p align="center">
<a href="#能做什么">能做什么</a> ·
<a href="#工具">工具</a> ·
<a href="docs/guide/zh-CN/characters.md">角色</a> ·
<a href="docs/guide/zh-CN/pixel-art.md">像素画</a> ·
<a href="docs/guide/zh-CN/props.md">道具</a> ·
<a href="#cost">费用</a> ·
<a href="#安装">安装</a> ·
<a href="README.md">English</a> · <a href="README.ko.md">한국어</a> · <a href="README.ja.md">日本語</a> · <a href="README.es.md">Español</a> · <a href="README.pt-BR.md">Português</a>
</p>

```
claude plugin marketplace add Sunghwan0112/spritecast
claude plugin install spritecast@spritecast
```

然后直接说：*"这是我的角色（hero.png）。让她朝 8 个方向走。"*
**想免费试用、不需要密钥**，就让 Claude *"try SpriteCast"*。

画图由图像模型完成（OpenAI 的，用你自己的密钥）。身体、动作、角度和阴影来自 3D，所以
每一帧都是同一个人，而且她真的在走。

## 能做什么

<p align="center"><img src="docs/fashion-show.gif" alt="同一位女性在俯视的红毯上朝镜头走来，服装接连变换——天蓝色连衣裙、米色风衣、炭灰色宽松西装外套、黑色皮夹克——天鹅绒围绳后的摄影师闪光灯不断" width="100%"><br><b>换衣服，动作不变。</b> 不用给她做 3D 模型——每套衣服都画在 SpriteCast 的 3D 人偶上。每套造型 $0.12。</p>

<p align="center"><img src="docs/body-types.gif" alt="十五个不同体型的人偶，各自和画在它上面的角色并排按真实比例行走：幼儿、Q 版女学生、矮人技师、奶奶、咖啡店老板、K-pop 偶像、爵士歌手、爷爷、运动员、厨师、男偶像、穿礼服的模特、私人教练、穿长大衣的模特、巨人保镖" width="100%"><br><b>20 种体型。</b> 每个角色都画在自己人偶的走路动作上。说一句 <i>"a stout innkeeper"</i> 或 <i>"a dwarf blacksmith"</i>，这副身材就会延续到每一帧。</p>

<p align="center"><img src="docs/mannequin-vs-tripo.gif" alt="一个可爱的女大学生从上方看、朝四个斜向行走，两行：上面画在人体模型上，下面画在她的 Tripo 3D 模型上" width="100%"><br><b>用人体模型，或用 Tripo。</b>两种都能在等距视角下朝 8 个方向行走。人体模型（上，约 $0.75）画面更华丽，但各朝向和各帧更多是分开画的，均匀度较差：各朝向之间裙子和体型可能不同，帧与帧之间身体可能上下抖动。画在角色自己的 Tripo 3D 模型上（下，约 $3），所有朝向和帧都跟着同一个身体，更加均匀。用人体模型时，用头部大小编辑器 <code>headedit.py</code> 能比较容易保持均匀：每个朝向的行走帧都带着下巴下方的颈线，可以按整个朝向或逐帧用眼睛调头部大小。侧视角下人体模型很少出这些问题，主角大概也没问题；等距视角则请用 Tripo。</p>

<p align="center"><img src="docs/tripo-process.png" alt="用 Tripo 的四步：设计图、Tripo 3D 模型、按游戏镜头渲染的行走、在上面画出的帧" width="80%"><br>用 Tripo 时：设计图 → 3D 模型 → 游戏镜头下的行走 → 在上面重画。</p>

| | |
|---|---|
| ![8 个朝向的行走](docs/character-walk.gif) | ![拿着雨伞跑、跳和挥砍](docs/actions.gif) |
| **你的画，朝 8 个方向走**——只要一张插画，每帧下面都有阴影 | **内置 86 个免费动作**——跑、跳、挥砍、施法、翻滚、攀爬、挥手 |
| ![雨衣女孩摆出架势、挥砍、闪电突进、双手开枪](docs/rain-girl-fight.gif) | ![Q 版骑士挥短剑斩击，Q 版魔法师张开手施法](docs/chibi-attack.gif) |
| **剑、枪和闪电**——8 种武器拿在手里，闪电沿着真实的挥砍轨迹，子弹由你的游戏发射 | **攻击和法术**——多个动作连成一个，253 个像素特效现成可用 |
| ![四个 Q 版像素角色在等距地面上带着影子朝镜头走来](docs/chibi-pixel.gif) | ![一辆拉面小摊车的 3D 模型的四个面，以及同样四个面的像素画精灵图](docs/pixel-props.zh-CN.png) |
| **像素画**——约 100 px 高的干净精灵图，所有角色同一身高 | **任意一面的像素道具**，与角色同一比例 |
| ![一款横版卷轴游戏：城门口的雨衣女孩，身边有一名卫兵和一名草药商，城墙顶的走道上一只石狼](docs/side-game.png) | ![石狼、野猪和鹿各按自己的步幅行走](docs/creature-walk.gif) |
| **横版卷轴**——只画一个朝向，另一个是镜像 | **怪物和镇民只要 $0.18**，不必每个都做 3D 模型 |
| ![一只穿黄色雨衣的橘色虎斑猫朝 8 个方向行走](docs/animal-walk.gif) | ![雨中女孩坐在十种不同的座位上](docs/seats.png) |
| **四足动物**，不用买骨骼绑定 | **坐下**，坐在你自己的椅子上，扶手挡在她前面 |
| ![藤编孔雀椅的像素画，分别在太阳、阴天、裸灯泡、前后两处灯下](docs/indoor-shadows.png) | ![像素风的树（两个面）在风中摇动](docs/sway.gif) |
| **真实的阴影**——太阳、阴天，或你拖动的灯 | **叶间的风**，一枝一枝地摇 |

![同一场景：左边是以前的游戏——方形草地贴图和图标包里正面的爱心和药水；右边是现在——3D 草地，以及用 3D 模型按游戏角度做出的爱心和药水及其影子](docs/one-angle.png)
<p align="center"><b>一切出自同一台相机</b>——主角、树、地面、她捡起的药水。游戏不再像拼贴出来的，靠的就是这个。</p>

## 工具

你只管跟 Claude 说话；下面这些是它替你运行的。全部在你的电脑上运行——只有绘制会发给 OpenAI。

**制作**

| | |
|---|---|
| `creature.py` | **一句话，一个角色。** 画在 20 个人偶之一上——不做 3D 模型，每张图 $0.06。 怪物也好，主角也好：走路、动作、坐下，侧视、俯视都行。 |
| `charpipe.py` | **让你的插画活过来。** 先变成绑好骨骼的 3D 模型，再把每一帧按你的画风画回来。 |
| `pixelart.py` | **任何动作，都能变像素画。** 干净的轮廓、你的调色板、所有角色同一身高。 |
| `isoprop.py` · `proppixel.py` | **用文字做任何道具。** 真实尺寸、你游戏的角度，隔了几个月做的东西也站在同一块地面上。 |
| `ground.py` | **脚下的地面。** 草地、小路、水洼——免费，什么都不用画。 |
| `seat.py` | **让她坐下。** 坐在你做的任何椅子上，挡在她前面的部分自动算好。 |

**动起来**

| | |
|---|---|
| `compose.py` | **把动作缝成一个。** 架势 → 斩击 → 架势，蓄力 → 法术，中间不跳帧。 |
| `addclip.py` · `motion.py` | **任何动作片段都能带来。** FBX、GLB 或 BVH 套到你的角色上；裁剪、加速、在命中时定格。 |
| `dashfx.py` | **闪电突进。** 一瞬间冲过去，身后留下一道闪电。 |
| `fxpack.py` | **253 个像素特效**（CC0）——火、冰、雷、圣光——按你的精灵图尺寸配好。 |
| `propanim.py` · `translucent.py` | **会动的道具**，还有半透明的东西：火焰的尖、幽灵的尾巴。 |

**修正——免费，不用重画**

| | |
|---|---|
| `bodyedit.py` | **你的动画台。** 所有动作连起来播放：剪切、复制、调整帧序，修头部，每种特效逐帧开关。 |
| `headedit.py` | **用眼睛调头部大小。** 兔耳、帽子、发箍或长发被当成了头，头太大或太小、颈线落在脸上？在这里修。按朝向分别调行走和站立：每帧下巴下方显示颈线，偏了的帧直接拖动；在另一个角色旁边播放行走来对比。用人体模型画的俯视角色也可以；人体模型角色各朝向、各帧的头部大小容易不一致，用这个工具调是保持均匀最省事的办法。 |
| `pixeledit.py` | **覆盖每一帧的像素编辑器。** 从一帧拿起一张脸，贴到下一帧，微调，放好。 |
| `lightedit.py` | **拖动灯，看阴影跟着走。** 由 3D 模型烘焙。 |
| `touchup.py` · `propedit.py` | **画上最后几笔**；点一下枪口的位置。 |

**发布**

| | |
|---|---|
| `export.py` | **直接导入 Godot 4、Unity、Phaser 3 或 Aseprite。** `play("walk", "south-east")`——开枪时子弹会在正确的那一帧自己飞出去。 |
| `manualdraw.py` | **没有 API 密钥？** 每张图都变成在 ChatGPT 应用里复制粘贴的任务——免费。 |
| `doctor.py` | **10 秒装好。** 自己的 venv；不动你的 Python。 |

一步步来：[角色](docs/guide/zh-CN/characters.md)、[像素画](docs/guide/zh-CN/pixel-art.md)、[道具](docs/guide/zh-CN/props.md)和 [引擎](docs/guide/engines.md)（英文）指南，以及[武器](skills/spritecast/props/README.md)（英文）。

<a name="cost"></a>
## 费用

免费，MIT 许可：你直接付费给 OpenAI 和 Tripo，作者不收任何钱，**每个付费步骤都会显示费用并等你确认**。
画在人偶上、朝 8 个方向走的角色约 **$0.75**；用它自己的 3D 模型约 **$3**；道具只要几美分。
3D 引导图、动作、阴影、地面、编辑器和导出都免费。

<details><summary>各项费用</summary>

| | 你提供 | 你得到 | 约 |
|---|---|---|---|
| **画在 3D 人偶上的会走路的角色** | 一段描述和一张你游戏里的图 | 从上方看的 8 方向走路（或侧面）——不做角色的 3D 模型 | **$0.54**（设计图 $0.06 + 每个朝向 $0.06） |
| **会走路的角色** | 一张插画 | 8 方向行走、站立视图、每帧影子 | **$2.9**（绘制 $2.1 + Tripo $0.75） |
| **更多动作** | 动作名称，或自带的免费动作 | 跑、跳、斩、投掷……8 方向 | 每个动作 **$0.8-1.5**（自带动作：不用 Tripo） |
| **像素画** | 会走路的角色 | 约 100 px 高的像素精灵 | 8 方向行走 **$1.35**（每张 $0.075） |
| **动物** | 一张插画 | 四足行走 8 方向 | **$2.8**（绘制 $2.5 + Tripo $0.30） |
| **横版卷轴游戏的主角** | 一张插画 | 从侧面看的走路和站立、她的动作 | **$1.1**（绘制 $0.33 + Tripo $0.75），每个动作约 $0.3 |
| **横版卷轴游戏的怪物或镇民** | 一段描述和一张你游戏里的图 | 设计图、画在人偶上的走路、四个瞬间（被击中、散开） | **$0.18** |
| **坐下** | 会走路的角色 | 8 方向坐姿，放在你的道具上 | **$0.22**（四个朝向：$0.11）；在人偶上 **$0.16** |
| **道具、摆好姿势的 NPC** | 一段描述 | 精灵、影子、锚点 | **$0.08**（每多一个朝向 $0.09） |
| **像素画道具** | 一段描述 | 各个方向的像素精灵，与像素角色同比例 | 一个方向 **$0.28** |

这些是每个脚本在花钱之前显示的数字（Tripo 1 点 = $0.01）；实际账单略低一些。

</details>

## 为什么可行

图像模型无法在帧与帧之间保持同一个身体和姿势。用文字让它画行走，它会给你八张好看但并不在走的图：

| 只用 GPT | SpriteCast |
|---|---|
| 八帧都是同一条腿在前 | 腿的动作来自 3D 行走 |
| 手臂随机抽动 | 手臂与腿反向摆动 |
| 相机在视平线高度 | 你游戏的相机（默认俯视 30°） |
| 没有阴影 | 3D 身体自己的阴影，逐帧 |

所以 SpriteCast 从不让它干这件事。**动作由 3D 完成；图像模型只负责重绘**每一帧渲染图，画成你插画的
样子。每张画之后都会被贴合回它的渲染图并与之对照：画成别的姿势的帧会被标记出来，可以
重画，绝不会被硬挤进去。道具也是同样的做法，只是用真实尺寸的方块代替骨骼——所以不同时候做的道具
都能对齐在同一块地面上，被同一束光照亮。

## 用它做的游戏

两个作为示例做的小游戏，各花了大约一天，里面的每一张图都出自 SpriteCast——用来展示你能用它做出什么。

### Rain Girl：等距像素画

<p align="center"><a href="https://sunghwan0112.github.io/rain-girl/"><img src="docs/rain-girl-play.gif" alt="Rain Girl：穿黄色雨衣的女孩，像素风的树、岩石、灌木，红、绿、紫色的火焰怪物和燃烧的地面" width="100%"></a></p>

<p align="center"><a href="https://sunghwan0112.github.io/rain-girl/"><b>▶ 在浏览器里直接玩</b></a> &nbsp;·&nbsp; <a href="https://github.com/Sunghwan0112/rain-girl">游戏代码</a><br>不用安装，不用注册。</p>

<p align="center"><i>Rain Girl，一个小型像素动作游戏：穿黄色雨衣的女孩用伞里的水扑灭火焰怪物，不让森林烧起来。</i></p>

- **女孩和森林：**用 Tripo 模型以游戏镜头（2:1、俯视 30°）渲染，再重画成 96 px 像素画：她的行走、攻击和水是四个方向，七个道具各从四面画，光都从同一侧来。
- **特效**来自 SpriteCast 附带的 [PVFX Foundry](https://nerijs.itch.io/pvfx-foundry)（CC0）：一共 253 个，用 `fxpack.py` 按你的精灵图配好。
- 更多——道具、连击、特效近景：[制作记录](docs/guide/rain-girl.md)（英文）。

### The Castle Wall：横版卷轴游戏

<p align="center"><a href="https://sunghwan0112.github.io/rain-girl-castle-wall/"><img src="docs/castle-wall-play.gif" alt="The Castle Wall：雨衣女孩在城门口两次斩开水洼怪，升到 5 级换上骑士盔甲，再往前走又斩一次——城门边有一名卫兵和一名草药商，城墙顶的走道上一只石狼，下着雨" width="100%"></a></p>

<p align="center"><a href="https://sunghwan0112.github.io/rain-girl-castle-wall/"><b>▶ 在浏览器里直接玩</b></a> &nbsp;·&nbsp; <a href="https://github.com/Sunghwan0112/rain-girl-castle-wall">游戏代码，以及每张图是怎么做的</a><br>不用安装，不用注册。</p>

同一个女孩来到手绘的横版世界，在城墙上猎杀被雨唤醒的东西。里面的每个人——升级时换三种样子的主角、五种怪物、三个镇民——全都画在 SpriteCast 的人偶上，没有自己的 3D 模型；地图用 2D 绘制。方法：[横版卷轴游戏](docs/guide/zh-CN/characters.md#横版卷轴游戏只画一个朝向怪物用-2d-画)。

## 详细指南

概览之后的全部内容，一步步来：

- **[角色：行走、动作、特效、坐姿、手动修正](docs/guide/zh-CN/characters.md)** - 人偶或 3D 模型上的 8 方向与侧视行走、动物、2D 画的怪物、动作·特效·衔接、坐姿、手动修正
- **[像素画：角色、道具、光、风与地面](docs/guide/zh-CN/pixel-art.md)** - 像素画角色与道具、颜色与调色板、像素编辑器、来自 3D 模型的光·影·风、地面
- **[道具与场景、摆姿势的角色、阴影与相机](docs/guide/zh-CN/props.md)** - 道具与场景、会话流程、示例、先做 Tripo 3D 模型、根据描述摆姿势的角色、与绘画相符的阴影、相机
- **[Engines (English)](docs/guide/engines.md)** - Godot、Phaser、Unity、Aseprite，原理，排错，发送的数据（英文）
- **[Rain Girl](docs/guide/rain-girl.md)** - Rain Girl 游戏是怎么做的（英文）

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

| 什么 | 用途 | 是否必需 |
|---|---|---|
| Python 3.9+ | 运行脚本 | 是 |
| playwright + Chrome 或 Edge | 在你的电脑上渲染 3D 引导图（免费） | 是（自动安装；会使用你已有的浏览器） |
| `OPENAI_API_KEY` | 绘制 | 绘制需要 |
| `TRIPO_API_KEY` | 3D 模型：行走角色的模型（带骨骼和行走），或为了更多细节而做的道具模型 | 行走角色需要；用方块做的道具、摆姿势的角色和 `creature.py` 不需要 |

**先免费试用，不需要密钥：** 让 Claude *"try SpriteCast"*。它会在你的电脑上渲染某个示例的引导图，并用
示例自带的绘制完成收尾，让你在付费之前看到完整流程。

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

<details>
<summary><b>自己运行脚本</b></summary>

Claude 会替你运行它们。要在本仓库的克隆中手动运行，请使用 `doctor.py` 最后一行打印的 Python
（`PYTHON=...`）；`--fix` 之后它是 `~/.cache/spritecast/venv/bin/python`（Windows：
`%USERPROFILE%\.cache\spritecast\venv\Scripts\python.exe`）。普通的 `python` 可能没有这些包（`No module named ...`）：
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

</details>

除了绘制（OpenAI）和 3D 模型（Tripo，或选用的 Meshy），一切都在你的电脑上运行。
[发送什么、下载什么](docs/guide/engines.md#what-it-sends-and-fetches)（英文）。

## 路线图

接下来的计划，大致按这个顺序（没有日期，会根据反馈调整）：
- **贴合座位的姿势与乘骑**：按座位调整的姿势，角色坐进推车和载具。
- **旋转的物体**：载具平滑转动，而不是在 8 个朝向间跳变。
- **夜间版本**：发光部分（窗户、灯泡、霓虹）的遮罩，让你的引擎在入夜后点亮。
- **可穿过的道具，自动化**：从 3D 引导算出前景部分（目前在修图页面手绘）。
- **更多手持物**（法杖、弓）和不需要手持物的特效（踢腿、脚步溅水）。
- **小尺寸精灵**：一步从普通设计做出小设计，32 px 的脸无需手修。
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
- 设置：`SPRITECAST_MODEL`（默认是 `gpt-image-2.6-sunburst`；设为 `gpt-image-2.5-sunburst` 则用上一代模型绘制）和 `SPRITECAST_QUALITY`（`low` | `medium` | `high`）。设为 `SPRITECAST_DRAW=nanobanana` 则改用 Google 的 Nano Banana 3 绘制（需在插件设置中填 Gemini 密钥）：有人说它更好，我们试过后没有找到依据，gpt-image-2.6 仍然更好（步行的后续图集较弱，像素画没有像素感），所以只作为选项保留，此时 `pixelart.py` 仍用 OpenAI 绘制。

  ![同一批角色分别用 gpt-image-2.6（左，默认）和 Nano Banana 3（右，可选）绘制：人偶上的插画步行几乎一样；8 方向步行中 Nano Banana 3 在第 5-8 帧走样；像素画则是 gpt 更有像素感](docs/gpt-vs-nanobanana.gif)

## 常见问题
- **要花多少钱？** 见靠近开头的[各项费用](#cost)。
- **我需要哪些密钥？** 绘制需要 `OPENAI_API_KEY`，行走角色和动物需要 `TRIPO_API_KEY`（Meshy 可选）。放在哪里，以及
  OpenAI 的验证：[密钥](#安装)。
- **这不就是 AI 绘画吗？** 是的：上色是图像模型做的；尺寸、相机角度、行走和阴影都来自 3D
  （[为什么可行](#为什么可行)）。你可以用自己的美术作为风格，或者设置 `"draw": false`，让 3D 渲染图直接作为帧
  （[跳过绘制](docs/guide/zh-CN/characters.md#跳过绘制直接用-3d-渲染作为帧)）。
- **像素画要一帧一帧自己画吗？** 不用。图像模型照着 3D 渲染来画，并自动清理；剩下的只是在[像素编辑器](docs/guide/zh-CN/pixel-art.md#像素画街机尺寸)里每帧改几个像素。
- **它做不到什么？** 行走角色要从面朝前方、站直的插画开始。像素画适用于 96 px，以及专门设计成小个子的
  角色的 64 px；32 px 的一套由 64 的生成，脸更粗糙。结果要自己看一遍：轮廓检查看不出头转错了方向。
- **支持哪个引擎？** 任何能用 PNG 的引擎：你会得到精灵图、它的阴影和 JSON 中的锚点，还有给 Godot、
  Unity、Phaser 和 Aseprite 现成的文件（[引擎](docs/guide/engines.md)，英文）。

## 致谢

- **[Tripo](https://www.tripo3d.ai)**，感谢它给 SpriteCast 的 API 额度：最新的 15 个人偶就是用这些额度建模和绑定骨骼的。
- **[Quaternius](https://quaternius.com)**，他免费公开的 Universal Animation Library 1、2 和中世纪武器（CC0）都随附在内。如果对你有帮助，请在 [Patreon](https://www.patreon.com/quaternius) 上支持 Quaternius。
- **[PVFX Foundry](https://nerijs.itch.io/pvfx-foundry)** 和 **[Kenney](https://kenney.nl)**，感谢 CC0 特效。

## 许可证
MIT：代码和示例（图片、帧条以及雨中女孩的骨骼模型都包括在内）。three.js（内置于 `skills/spritecast/scripts/vendor/three`）是 MIT，© three.js authors。`skills/spritecast/effects/pvfx` 中的特效是 Pixel VFX Studio 的 PVFX Foundry，CC0 1.0（见该处的 LICENSE.txt）。`skills/spritecast/motions` 中的动作为 CC0 1.0：Quaternius 的 Universal Animation Library 1、2（Standard），以及 Tomás Laulhé 的 RobotExpressive（Don McCurdy 为 three.js 转换）——许可证与说明文件在该文件夹中。`skills/spritecast/effects/smooth` 中的平滑特效图片来自 Kenney 的 Particle Pack（kenney.nl），CC0 1.0（同目录的 License-Kenney.txt）；斩击光带是在这里制作的。`skills/spritecast/props` 中的手枪由 Tripo 根据文字生成，与其余部分一样采用 MIT；那里的其他武器是 Quaternius 的 Low Poly Medieval Weapons，CC0 1.0（见该处的 README）。
