<h1 align="center"><img src="docs/banner.gif" alt="SpriteCast" width="100%"></h1>

![上: GPT と Nano Banana だけ と SpriteCast の比較。単独だとフレームごとに向きが変わり、同じポーズを繰り返し、影なし、1方向だけ。SpriteCast は向きが一定で歩きが続き、3Dの影がある。下: 黄色いレインコートの女の子を説明する一文とその前・横・後ろのターンアラウンド、歩く3Dマネキン、その上に描いた女の子と、同じ歩きのまま Lv 5・Lv 10 の騎士になった姿、剣・稲妻の突進・拳銃で戦う姿、影つきで8方向に歩く女子大生、ちびキャラのピクセルアート4人、そして Godot・Unity・Phaser・Aseprite に書き出せる横スクロールゲームの画面](docs/hero.ja.gif)

<p align="center"><i>左上は GPT に歩きを頼んで出てきたそのまま。ほかはすべて SpriteCast が作ったものです。</i></p>

<p align="center"><b>イラスト1枚を入れれば、ゲームキャラクターが出てくる。</b><br>
2Dゲームのスプライトを作る Claude Code のスキルです。アイソメトリックでも横スクロールでも、手描き風でもピクセルアートでも。<br>
本当に歩き、戦い、魔法を放つキャラクターを、ゲームのカメラアングルで、フレームごとに影を付けて、そのままエンジンへ。</p>

<p align="center"><a href="https://github.com/Sunghwan0112/spritecast/stargazers"><img src="https://img.shields.io/github/stars/Sunghwan0112/spritecast?style=social" alt="GitHub stars"></a> <a href="https://www.tripo3d.ai"><img src="https://img.shields.io/badge/thanks%20to-Tripo-111111?style=flat" alt="Thanks to Tripo - API credits for the mannequins"></a></p>

<p align="center">
<a href="#作れるもの">作れるもの</a> ·
<a href="#ツール">ツール</a> ·
<a href="docs/guide/ja/characters.md">キャラクター</a> ·
<a href="docs/guide/ja/pixel-art.md">ピクセルアート</a> ·
<a href="docs/guide/ja/props.md">プロップ</a> ·
<a href="#cost">費用</a> ·
<a href="#インストール">インストール</a> ·
<a href="README.md">English</a> · <a href="README.ko.md">한국어</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.es.md">Español</a> · <a href="README.pt-BR.md">Português</a>
</p>

```
claude plugin marketplace add Sunghwan0112/spritecast
claude plugin install spritecast@spritecast
```

あとは頼むだけです: *「これが私のキャラクターです (hero.png)。8方向に歩かせてください。」*
**キーなしで無料で試すには**、Claude に *「SpriteCast を試して」* と頼んでください。

絵を描くのは画像モデル (OpenAI のもの、自分のキーで使います) です。体、動き、アングル、影は3Dから来ます。だから
どのフレームも同じ人物で、ちゃんと歩きます。

## 作れるもの

<p align="center"><img src="docs/fashion-show.gif" alt="同じ女性が上から見たレッドカーペットをカメラに向かって歩き、衣装が次々に変わる - 水色のワンピース、ベージュのトレンチコート、チャコールのオーバーサイズジャケット、黒のレザージャケット - ベルベットのロープの向こうでカメラマンがフラッシュをたく" width="100%"><br><b>服を替えても、動きはそのまま。</b> 彼女の3Dモデルはありません。どの衣装も SpriteCast の3Dマネキンの上に描いています。1ルック $0.12。</p>

<p align="center"><img src="docs/body-types.gif" alt="体型の違うマネキン15体が、それぞれの上に描いたキャラクターと並んで実際の比率で歩く: 幼児、ちびの女子学生、ドワーフの整備士、おばあさん、カフェの店主、K-POPアイドル、ジャズシンガー、おじいさん、アスリート、シェフ、男性アイドル、ドレスのモデル、パーソナルトレーナー、ロングコートのモデル、巨人の用心棒" width="100%"><br><b>20種類の体型。</b> キャラクターはそれぞれ自分のマネキンの歩きの上に描かれます。<i>「がっしりした宿屋の主人」</i>、<i>「ドワーフの鍛冶屋」</i>と言うだけで、その体つきがすべてのフレームに残ります。</p>

<p align="center"><img src="docs/mannequin-vs-tripo.gif" alt="かわいい女子大生が上から見た斜め4方向で歩く姿を2段で: 上はマネキンで描いたもの、下は彼女のTripo 3Dモデルの上に描いたもの" width="100%"><br><b>マネキンで、またはTripoで。</b> どちらもアイソメビューの8方向で歩きます。マネキン(上、約$0.75)は絵がより華やかですが、向きやフレームをより別々に描くので均一さは劣ります。向きによってスカートや体つきが変わったり、フレームごとに体が上下にがたついたりすることがあります。キャラクターのTripo 3Dモデルの上に描くと(下、約$3)、すべての向きとフレームがひとつの体に沿い、より均一です。マネキンで作るときは、頭の大きさエディタ <code>headedit.py</code> を使うと均一さを保ちやすくなります。向きごとに歩きのフレームがあごの下の首の線つきで並び、頭の大きさを向き全体または1フレームずつ目で見て合わせます。サイドビューならマネキンでもこうした問題は少なく、主人公でもたぶん大丈夫です。アイソメビューならTripoを使ってください。</p>

<p align="center"><img src="docs/tripo-process.png" alt="Tripoで作る4つのステップ: デザイン、Tripo 3Dモデル、ゲームのカメラでレンダリングした歩き、その上に描いたフレーム" width="80%"><br>Tripoで作るとき: デザイン → 3Dモデル → ゲームのカメラで見た歩き → その上に描く。</p>

| | |
|---|---|
| ![8方向の歩行](docs/character-walk.gif) | ![傘を持って走る、跳ぶ、斬る](docs/actions.gif) |
| **あなたの絵が8方向に歩く** - イラスト1枚から、すべてのフレームの下に影 | **無料の動きを86種内蔵** - 走る、跳ぶ、斬る、唱える、転がる、登る、手を振る |
| ![レインガールが構え、斬り、稲妻のように突進してから両手で拳銃を撃つ様子](docs/rain-girl-fight.gif) | ![ちびの騎士が短い剣で斬り、ちびの魔法使いが開いた手から魔法を放つ](docs/chibi-attack.gif) |
| **剣、銃、稲妻** - 手に持つ武器8種、本物の振りに沿う稲妻、ゲームが撃ち出す弾 | **攻撃と魔法** - 動きを1つにつなぎ、ピクセルエフェクト253種もすぐ使える |
| ![ちびのピクセルアートのキャラクター4人がアイソメの床の上を影とともにカメラに向かって歩く](docs/chibi-pixel.gif) | ![ラーメン屋台を四方から見た3Dモデルと、同じ4面のピクセルアート・スプライトを小さなピクセルキャラクターの横に並べたもの](docs/pixel-props.ja.png) |
| **ピクセルアート** - 身長約100pxのくっきりしたスプライト、全キャラクターが同じ大きさ | **どの面からでもピクセルのプロップ**、キャラクターと同じ縮尺で |
| ![横スクロールのゲーム: 城門で衛兵と薬草売りと一緒にいるレインガール、城壁の上の通路にいる石のオオカミ](docs/side-game.png) | ![それぞれの歩幅で歩く石のオオカミ、イノシシ、鹿](docs/creature-walk.gif) |
| **横スクロール** - 描くのは1方向、反対側は左右反転 | **モンスターと町の人が $0.18**、1体ずつの3Dモデルなし |
| ![黄色いレインコートを着た茶トラ猫が8方向に歩く](docs/animal-walk.gif) | ![雨の少女が10種類の座面に座っている](docs/seats.png) |
| **四足の動物**、リグを買わずに | **座る** - 自分の椅子に、手前には肘掛け |
| ![籐のピーコックチェアのピクセルアートを太陽、曇り、裸電球、前と後ろの照明の下に置いたもの](docs/indoor-shadows.png) | ![風にゆれるピクセルアートの木(2面)](docs/sway.gif) |
| **本物の影** - 太陽、曇り、ドラッグで動かす照明 | **葉にふく風**、枝ごとに |

![同じ場面: 左は以前のゲーム - 四角い草タイルとアイコンパックの正面向きのハートとポーション、右は今 - 3Dの草原と、3Dモデルからゲームの角度で作ったハートとポーションとその影](docs/one-angle.png)
<p align="center"><b>すべてを1台のカメラから</b> - 主人公も、木も、地面も、彼女が拾うポーションも。だから切り貼りしたゲームに見えません。</p>

## ツール

Claude に話しかけるだけ。裏で動くのはこれらのツールです。すべて自分のコンピューターで動き、外に出るのは描画 (OpenAI) だけです。

**作る**

| | |
|---|---|
| `creature.py` | **一文からキャラクター。** 20体のマネキンのどれかの上に描きます。3Dモデルなし、1枚 $0.06。 モンスターでも主人公でも：歩き、アクション、座りを横からも上からも。 |
| `charpipe.py` | **あなたのイラストに命を。** リグ付き3Dモデルにして、すべてのフレームをあなたの画風で描き戻します。 |
| `pixelart.py` | **どんな動きもピクセルアートに。** くっきりした輪郭、あなたのパレット、全キャラクター同じ体の大きさ。 |
| `isoprop.py` · `proppixel.py` | **言葉からどんなプロップでも。** 実寸で、ゲームの角度で。何か月も離れて作った物も同じ床に立ちます。 |
| `ground.py` | **すべての下にある地面。** 草原、道、水たまり。無料、描くものなし。 |
| `seat.py` | **座らせる。** 作ったどの椅子にも。手前に来るものも計算済み。 |

**動かす**

| | |
|---|---|
| `compose.py` | **動きを1つにつなぐ。** 構え → 斬り → 構え、溜め → 魔法。つなぎ目でポンと跳ねません。 |
| `addclip.py` · `motion.py` | **どんなクリップでも持ち込める。** FBX、GLB、BVH をキャラクターに。切り詰め、速度変更、打撃の瞬間で止めるのも。 |
| `dashfx.py` | **稲妻の突進。** 一瞬で間合いを詰め、稲妻を残します。 |
| `fxpack.py` | **ピクセルエフェクト253種** (CC0) - 炎、氷、稲妻、聖属性 - をスプライトに合わせて。 |
| `propanim.py` · `translucent.py` | **動くプロップ**と、透ける物: 炎の先、幽霊のしっぽ。 |

**直す - 無料、描き直しなし**

| | |
|---|---|
| `bodyedit.py` | **あなたのアニメーション机。** すべての動きをつなげて再生。フレームの削除・複製・並べ替え、頭の修正、エフェクトをフレームごとにオン/オフ。 |
| `headedit.py` | **頭の大きさを目で合わせる。** うさ耳、帽子、カチューシャ、長い髪を頭と取り違えて、頭が大きすぎ・小さすぎ、首の線が顔にかかったら、ここで直します。向きごとに歩きと立ちを別々に。各フレームのあごの下に首の線が出て、ずれたフレームはドラッグで直せます。別のキャラクターの横で歩かせて確認。 マネキンで描いた上から見たキャラクターにも使えます。マネキンのキャラクターは向きやフレームごとに頭の大きさがばらつきやすく、このツールで合わせるのが均一さを保ついちばん手軽な方法です。 |
| `pixeledit.py` | **全フレームを開くピクセルエディター。** あるフレームの顔を拾って次のフレームに貼り、少しずらして置く。 |
| `lightedit.py` | **照明をドラッグすれば、影がついてくる。** 3Dモデルから焼きます。 |
| `touchup.py` · `propedit.py` | **最後のひと筆を塗る**。銃口の位置はクリックで。 |

**書き出す**

| | |
|---|---|
| `export.py` | **Godot 4、Unity、Phaser 3、Aseprite へそのまま。** `play("walk", "south-east")` - 撃てば、ちょうどのフレームで弾が飛びます。 |
| `manualdraw.py` | **API キーがない?** すべての描画を ChatGPT アプリへのコピペ作業に。無料です。 |
| `doctor.py` | **10秒でセットアップ。** 専用の venv で、あなたの Python には触れません。 |

手順の詳細: [キャラクター](docs/guide/ja/characters.md)、[ピクセルアート](docs/guide/ja/pixel-art.md)、[プロップ](docs/guide/ja/props.md)、[エンジン](docs/guide/engines.md) (英語) の各ガイドと、[武器](skills/spritecast/props/README.md) (英語)。

<a name="cost"></a>
## 費用

無料、MIT ライセンスです。OpenAI と Tripo には直接支払い、作者には何も入りません。**有料のステップはすべて費用を表示し、OK を待ちます**。
マネキンの上で8方向に歩くキャラクターは約 **$0.75**、自分の3Dモデルなら約 **$3**、小物は数セントです。
3Dガイド、動き、影、地面、エディター、書き出しは無料です。

<details><summary>項目ごとの費用</summary>

| | 渡すもの | 得られるもの | 約 |
|---|---|---|---|
| **3Dマネキンの上に描く歩くキャラクター** | 説明と、自分のゲームの絵1枚 | 上から見た8方向の歩き (または横から)。キャラクターの3Dモデルは作らない | **$0.54** (デザイン $0.06 + 1方向ごとに $0.06) |
| **歩くキャラクター** | イラスト1枚 | 8方向の歩き、立ち姿、フレームごとの影 | **$2.9** (描画 $2.1 + Tripo $0.75) |
| **動作の追加** | 動作の名前、または同梱の無料の動き | 走る、跳ぶ、斬る、投げる… 8方向 | 1動作 **$0.8〜1.5** (同梱の動きなら Tripo なし) |
| **ピクセルアート** | 歩くキャラクター | 身長約100pxのピクセルスプライト | 8方向の歩き **$1.35** (1シート $0.075) |
| **動物** | イラスト1枚 | 四足歩行 8方向 | **$2.8** (描画 $2.5 + Tripo $0.30) |
| **横スクロールのゲームの主人公** | イラスト1枚 | 横から見た歩きと立ち姿、その動作 | **$1.1** (描画 $0.33 + Tripo $0.75)、動作ごとに約 $0.3 |
| **横スクロールのゲームのモンスター、町の人** | 説明と、自分のゲームの絵1枚 | デザイン、マネキンの上の歩き、4つの場面(殴られる、崩れる) | **$0.18** |
| **座る** | 歩くキャラクター | 8方向の座り姿、小物の上に配置 | **$0.22** (4方向: $0.11)、マネキンなら **$0.16** |
| **小物、ポーズを取ったNPC** | 説明 | スプライト、影、アンカー | **$0.08** (向きを足すごとに $0.09) |
| **ピクセルアートの小物** | 説明 | 全方向のピクセルスプライト、ピクセルキャラと同じ縮尺 | 1方向 **$0.28** |

これは各スクリプトがお金を使う前に表示する金額です (Tripo 1クレジット = $0.01)。実際の請求はこれより少し下回りました。

</details>

## うまくいく理由

画像モデルはフレームからフレームへ体とポーズを保てません。言葉で歩きを頼むと、きれいだけど歩いていない絵が8枚出てきます:

| GPT だけ | SpriteCast |
|---|---|
| 8フレームすべてで同じ脚が前 | 脚は3Dの歩行アニメーションから |
| 腕がランダムにぴくつく | 腕が脚と逆に振れる |
| カメラが目の高さ | ゲームのカメラ (デフォルトは30°見下ろし) |
| 影なし | 3Dの体そのものの影、フレームごと |

だから SpriteCast は画像モデルに動きを頼みません。**動かすのは3D、画像モデルは描き直すだけ**です。レンダリングした各フレームを
イラストの見た目で描き直させます。描いた絵はすべてレンダーに合わせて戻し、照合します。別のポーズで描かれたフレームは
フラグが立ち、描き直せます。無理に押し込んで合わせることはしません。プロップも同じ仕組みで、リグの代わりに実寸のブロックを使います。
だから別々の時に作ったプロップも1つの床にきちんと並び、すべて同じ光で照らされます。

## 作ったゲーム

例として作った小さなゲームが2つ。どちらも1日ほどで作り、中の絵はすべて SpriteCast で作りました。SpriteCast で何が作れるかを見せるためのものです。

### Rain Girl: アイソメトリックのピクセルアート

<p align="center"><a href="https://sunghwan0112.github.io/rain-girl/"><img src="docs/rain-girl-play.gif" alt="Rain Girl: 黄色いレインコートの少女と、ピクセルアートの木・岩・茂み、赤・緑・紫の炎モンスターと燃える地面" width="100%"></a></p>

<p align="center"><a href="https://sunghwan0112.github.io/rain-girl/"><b>▶ ブラウザですぐ遊ぶ</b></a> &nbsp;·&nbsp; <a href="https://github.com/Sunghwan0112/rain-girl">ゲームのコード</a><br>インストールも登録もいりません。</p>

<p align="center"><i>Rain Girl。黄色いレインコートの少女が傘の水で炎モンスターを消し、森が燃えるのを防ぐ小さなピクセル
アクションゲーム。</i></p>

- **少女と森:** Tripo のモデルをゲームのカメラ(2:1、30° 見下ろし)でレンダーし、96px のピクセルアートに描き直しました。少女の歩き・攻撃・水は 4 方向、7 つのプロップはそれぞれ 4 面から描き、すべて同じ側から光が当たります。
- **エフェクト**は SpriteCast に同梱の [PVFX Foundry](https://nerijs.itch.io/pvfx-foundry)(CC0)253 個から。`fxpack.py` でスプライトに合わせて書き出します。
- もっと - プロップ、コンボ、エフェクトの近景: [制作記](docs/guide/rain-girl.md)(英語)。

### The Castle Wall: 横スクロールのゲーム

<p align="center"><a href="https://sunghwan0112.github.io/rain-girl-castle-wall/"><img src="docs/castle-wall-play.gif" alt="The Castle Wall: 城門でレインガールが水たまりを2回斬り、レベル5に上がって騎士の鎧をまとい、さらに歩いてまた斬る - 門のそばに衛兵と薬草売り、城壁の上の通路に石のオオカミ、雨" width="100%"></a></p>

<p align="center"><a href="https://sunghwan0112.github.io/rain-girl-castle-wall/"><b>▶ ブラウザですぐ遊ぶ</b></a> &nbsp;·&nbsp; <a href="https://github.com/Sunghwan0112/rain-girl-castle-wall">ゲームのコードと、それぞれの絵の作り方</a><br>インストールも登録もいりません。</p>

同じ少女が、絵の具で塗った横スクロールの世界で、城壁の上で雨が目覚めさせたものを狩ります。レベルアップで 3 つの姿に変わる主人公、5 種のモンスター、3 人の町の人は、みな自分の 3D モデルなしで SpriteCast のマネキンの上に描き、マップは 2D で塗りました。方法: [横スクロールのゲーム](docs/guide/ja/characters.md#横スクロールのゲーム-1方向だけ描きモンスターは2dで)。

## 詳しいガイド

概要の先の内容を順に:

- **[キャラクター: 歩き、動き、エフェクト、座る、手で直す](docs/guide/ja/characters.md)** - マネキンか3Dモデルの上の8方向・横向きの歩き、動物、2Dで描くモンスター、動き・エフェクト・つなぎ、座る、手で直す
- **[ピクセルアート: キャラクター、プロップ、光、風、地面](docs/guide/ja/pixel-art.md)** - ピクセルアートのキャラクターとプロップ、色とパレット、ピクセルエディタ、3Dモデルからの光・影・風、地面
- **[プロップと背景物、ポーズ付きキャラクター、影、カメラ](docs/guide/ja/props.md)** - プロップと背景物、セッションの流れ、例、まず Tripo の3Dモデル、説明文からのポーズ付きキャラクター、絵に合った影、カメラ
- **[Engines (English)](docs/guide/engines.md)** - Godot、Phaser、Unity、Aseprite、仕組み、トラブル対応、送る情報 (英語)
- **[Rain Girl](docs/guide/rain-girl.md)** - Rain Girl ゲームの作り方 (英語)

## インストール

ターミナルで:
```
claude plugin marketplace add Sunghwan0112/spritecast
claude plugin install spritecast@spritecast
```
または Claude Code の中で: `/plugin marketplace add Sunghwan0112/spritecast`、続けて `/plugin install spritecast@spritecast`。

**他に必要なもの**は Python 3.9+ とブラウザ (Chrome、または Edge。どの Windows にも入っています) だけです。初回、Claude がセットアップ
チェック (`doctor.py --fix`) を実行します: `~/.cache/spritecast/` に専用の venv を作っていくつかのパッケージを入れ (約 10 秒)、あなたの Python には
手を付けず、それぞれが何のためのものかを伝えます。手で入れるものはありません。

| 何 | 用途 | 必要? |
|---|---|---|
| Python 3.9+ | スクリプトの実行 | はい |
| playwright + Chrome or Edge | 3Dガイドを手元のコンピューターでレンダリング (無料) | はい (自動でセットアップ。手持ちのブラウザを使用) |
| `OPENAI_API_KEY` | 描画 | 描画する場合 |
| `TRIPO_API_KEY` | 3Dモデル: 歩くキャラクターのモデル (リグと歩行付き)、またはより細かく作るプロップのモデル | 歩くキャラクターを作る場合。ブロックから作るプロップ、ポーズ付きキャラクター、`creature.py` には不要 |

**まずは無料で、キーなしで試す:** Claude に *「SpriteCast を試して」* と頼んでください。例の1つのガイドを手元のコンピューターでレンダリングし、
例に付属の絵で仕上げるので、何かにお金を払う前に全工程を見られます。

<details>
<summary><b>キー: 置き場所と OpenAI の認証</b></summary>

キーは**プラグインの設定に**入れます。SpriteCast を有効にすると Claude Code が尋ねてきます (後で変えるには `/plugin` → SpriteCast → configure):
OpenAI のキーと、歩くキャラクターを作るなら Tripo のキー。Tripo のキーは Tripo の API プラットフォームで取得し、そこで API クレジットを購入します
(キャラクター1体 75、動物 30)。これらはシステムの認証情報ストアにマスクされて保存され、セッション開始時に SpriteCast のスクリプトに渡されます。設定にキーがない場合は、
環境変数に入っているキーもそのまま使えます:

```bash
export OPENAI_API_KEY=sk-...          # macOS / Linux (add it to ~/.zshrc or ~/.bashrc to keep it)
```
```powershell
setx OPENAI_API_KEY "sk-..."          # Windows (then open a new terminal)
```
Windows では、Claude Code がコマンドを Git Bash で実行する場合 (Git が入っていればそれがデフォルト) にのみ、設定がスクリプトに届きます。
PowerShell では環境変数を使ってください。どちらの場合も、キーの設定や変更は Claude Code を起動する前にしてください。起動中に設定したキーは
再起動後に初めて認識されます。キーはあなたのコンピューターから出ません。送られるのは OpenAI だけです。

OpenAI は、キーで画像モデルを使う前に組織の認証を求めることがあります (platform.openai.com → Settings →
Organization)。最初の描画の前に一度済ませてください。

</details>

<details>
<summary><b>スクリプトを自分で実行する</b></summary>

Claude が代わりに実行します。このリポジトリのクローンから手で実行するには、
`doctor.py` が最後の行に表示する Python (`PYTHON=...`) を使ってください。`--fix` の後は `~/.cache/spritecast/venv/bin/python` です (Windows:
`%USERPROFILE%\.cache\spritecast\venv\Scripts\python.exe`)。普通の `python` にはパッケージが入っていないことがあります (`No module named ...`):
```bash
python3 skills/spritecast/scripts/doctor.py --fix
PYTHON=$(python3 skills/spritecast/scripts/doctor.py | sed -n 's/^PYTHON=//p')
$PYTHON skills/spritecast/scripts/isoprop.py --help
```
Windows の PowerShell では:
```powershell
python skills/spritecast/scripts/doctor.py --fix
$PYTHON = "$env:USERPROFILE\.cache\spritecast\venv\Scripts\python.exe"
& $PYTHON skills/spritecast/scripts/isoprop.py --help
```

</details>

描画 (OpenAI) と 3D モデル (Tripo、選べば Meshy) 以外はすべて自分のコンピューターで動きます。
[何をどこへ送り、何を取得するか](docs/guide/engines.md#what-it-sends-and-fetches) (英語)。

## ロードマップ

次に予定しているもの、おおよそこの順番です (日付はなし。フィードバック次第で変わります):
- **座面に合わせた姿勢、乗り物**: 座面ごとの姿勢、カートや乗り物に乗るキャラクター。
- **回転する物体**: 多くの角度で回した乗り物。8 方向の間で飛ばず、なめらかに回ります。
- **夜バージョン**: 光る部分 (窓、電球、ネオン) のマスク。夜にエンジンで光らせるためのものです。
- **通り抜けられるプロップを自動で**: 前景パーツを 3D ガイドから算出 (今は手直しページで塗ります)。
- **持てる物を増やす** (杖、弓) と、持ち物のないエフェクト (キック、足元の水しぶき)。
- **小さなスプライト**: 通常のデザインから小さなデザインを一度に、手直し不要の 32px の顔。
- **ピクセルセットのエンジン書き出し。**

各バージョンで何が変わったかは [CHANGELOG.md](CHANGELOG.md) を参照してください。

## フィードバック

次に何をやるかはフィードバックで決まり、それによって変わったものは変更履歴に記載しています。
- **何かが壊れた**: バグ用フォームで [issue](https://github.com/Sunghwan0112/spritecast/issues/new/choose) を開いてください。OS、Python のバージョン、
  コマンド、メッセージがあると一番助かります。
- **アイデアや足りない機能**: [issues](https://github.com/Sunghwan0112/spritecast/issues/new/choose) の機能要望フォームで。
- **作ったものを見せる、やり方を聞く**: [Discussions](https://github.com/Sunghwan0112/spritecast/discussions)。

## 注意事項
- 出力物はあなたのものです。
- 実在のブランド、ロゴ、既存ゲームのキャラクターは説明文に入れないでください。
- 存命のアーティストの作品を、本人の許可なくスタイル画像として使わないでください。
- キャラクターの似姿に使う `photo` は、同意した人のものだけにしてください。
- 設定: `SPRITECAST_MODEL` (デフォルトは `gpt-image-2.6-sunburst`。`gpt-image-2.5-sunburst` にすると一つ前のモデルで描きます) と `SPRITECAST_QUALITY` (`low` | `medium` | `high`)。`SPRITECAST_DRAW=nanobanana` にすると Google の Nano Banana 3 で描きます(プラグイン設定に Gemini キーが必要)。より良いと言われて試しましたが根拠はなく、まだ gpt-image-2.6 の方が良いです(歩きの後半のシートが弱く、ピクセルアートらしさがない)。そのためオプションとしてのみ残し、`pixelart.py` はその場合も OpenAI で描きます。

  ![同じキャラクターを gpt-image-2.6(左、デフォルト)と Nano Banana 3(右、オプション)で描いた比較: マネキン上のイラストの歩きはほぼ同じ、8方向の歩きは Nano Banana 3 が5〜8フレームでぶれ、ピクセルアートは gpt の方にピクセルアートらしさがあります](docs/gpt-vs-nanobanana.gif)

## よくある質問
- **費用は?** 冒頭近くの [項目ごとの費用](#cost) を見てください。
- **どのキーが必要?** 描画には `OPENAI_API_KEY`、歩くキャラクターと動物には `TRIPO_API_KEY` (Meshy は任意)。置き場所と
  OpenAI の認証: [キー](#インストール)。
- **これって AI アートでは?** はい。塗るのは画像モデルで、サイズ、カメラアングル、歩行、影は3Dから来ます
  ([うまくいく理由](#うまくいく理由))。自分の絵をスタイルとして渡すこともできますし、`"draw": false` にして3Dレンダーをそのままフレームにすることもできます
  ([描画を省く](docs/guide/ja/characters.md#描画を省く-3dレンダーをそのままフレームに))。
- **ピクセルアートを1フレームずつ描くのですか?** いいえ。画像モデルが 3D レンダーをもとに描き、後処理は自動です。
  残るのは [ピクセルエディター](docs/guide/ja/pixel-art.md#ピクセルアート-アーケードサイズ) でフレームあたり数ピクセルです。
- **できないことは?** 歩くキャラクターは正面向きでまっすぐ立ったイラストから始めます。ピクセルアートは 96 px と、小さく
  デザインしたキャラクター向けの 64 px で使えます。32 px のセットは 64 から作り、顔は粗くなります。結果は自分の目で確認してください:
  輪郭チェックでは頭が逆を向いていても分かりません。
- **どのエンジン?** PNG を扱えるものなら何でも: スプライト、その影、JSON のアンカーと、Godot、Unity、Phaser、Aseprite 用の
  ファイルがそのまま得られます ([エンジン](docs/guide/engines.md)、英語)。

## 謝辞

- **[Tripo](https://www.tripo3d.ai)** - SpriteCast のために API クレジットをいただきました。最新の15体のマネキンはそのクレジットでモデリングとリギングをしています。
- **[Quaternius](https://quaternius.com)** - 無料の Universal Animation Library 1・2 と中世の武器 (CC0) を同梱しています。役に立ったら [Patreon](https://www.patreon.com/quaternius) で Quaternius を応援してください。
- **[PVFX Foundry](https://nerijs.itch.io/pvfx-foundry)** と **[Kenney](https://kenney.nl)** - CC0 のエフェクトを使わせてもらっています。

## ライセンス
MIT。コードと例 (画像、ストリップ、雨の少女のリグ付きモデルも含む) が対象です。three.js (`skills/spritecast/scripts/vendor/three` に同梱) は MIT、© three.js authors。 `skills/spritecast/effects/pvfx` のエフェクトは Pixel VFX Studio の PVFX Foundry で、CC0 1.0 です (同じ場所の LICENSE.txt)。 `skills/spritecast/motions` の動きは CC0 1.0 です: Quaternius による Universal Animation Library 1・2(Standard)、Tomás Laulhé による RobotExpressive(three.js 向け変換: Don McCurdy) - ライセンスと説明は同じフォルダにあります。 `skills/spritecast/effects/smooth` のなめらかなエフェクト画像は Kenney の Particle Pack(kenney.nl)、CC0 1.0 です(同じ場所の License-Kenney.txt)。斬撃の帯はここで作りました。`skills/spritecast/props` の拳銃は Tripo で文章から作ったもので、ほかと同じく MIT です。そこにあるほかの武器は Quaternius の Low Poly Medieval Weapons で、CC0 1.0 です (同じ場所の README)。
