<h1 align="center"><img src="docs/banner.gif" alt="SpriteCast" width="100%"></h1>

![GPT だけの場合: 1方向のみ、いつも同じ脚が前、影なし。SpriteCast の場合: 同じキャラクターがゲームの床の上を8方向に歩き、それぞれに影がある。3Dマネキンの上で、稲妻の斬り、稲妻の突進と射撃。ピクセルアート版。そして横スクロール用に、描くもとになったマネキンの横をそれぞれ歩く石のオオカミ、鹿、衛兵、薬草売り、主人公、そして Lv 10 で騎士になった主人公](docs/hero.ja.gif)

<p align="center"><i>同じ画像モデル、同じキャラクターシート。左: GPT に歩きを頼んで出てきたそのまま。右: 3D が加えるもの。<br>下: 横スクロールのゲームの生き物と人、そして主人公も。それぞれ、横にある無地のマネキンの歩きの上に描いたものです。</i></p>

<p align="center"><b>イラスト1枚を入れれば、ゲームキャラクターが出てくる。</b><br>
Claude Code 用の2Dスプライトジェネレーターです。アイソメトリックにも横スクロールにも使えます。8方向の歩行、アクション、ピクセルアートを<br>
ゲームのカメラアングルで作り、すべてのフレームの下に3Dの影を付けます。その横に置くプロップも作れます。<br>
1体ずつの3Dモデルを作らず、SpriteCast の3Dマネキンの上にキャラクター、モンスター、町の人を描くこともできます。</p>

<p align="center"><a href="https://github.com/Sunghwan0112/spritecast/stargazers"><img src="https://img.shields.io/github/stars/Sunghwan0112/spritecast?style=social" alt="GitHub stars"></a> <a href="https://www.tripo3d.ai"><img src="https://img.shields.io/badge/thanks%20to-Tripo-111111?style=flat" alt="Thanks to Tripo - API credits for the mannequins"></a></p>

<p align="center">
<a href="#作れるもの">作れるもの</a> ·
<a href="docs/guide/ja/characters.md#歩くキャラクター">キャラクター</a> ·
<a href="docs/guide/ja/characters.md#マネキン-spritecast-の3dマネキンの上の歩き">マネキン</a> ·
<a href="docs/guide/ja/characters.md#横スクロールのゲーム-1方向だけ描きモンスターは2dで">横スクロール</a> ·
<a href="docs/guide/ja/pixel-art.md#ピクセルアート-アーケードサイズ">ピクセルアート</a> ·
<a href="docs/guide/ja/props.md#プロップと背景物">プロップ</a> ·
<a href="#インストール">インストール</a> ·
<a href="#よくある質問">よくある質問</a> ·
<a href="README.md">English</a> · <a href="README.ko.md">한국어</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.es.md">Español</a> · <a href="README.pt-BR.md">Português</a>
</p>

![ラーメン屋台を四方から見た3Dモデルと、同じ4面のピクセルアート・スプライトを小さなピクセルキャラクターの横に並べたもの](docs/pixel-props.ja.png)

<p align="center"><i>人だけでなく物も作れます。どんな物でも、どの面からでも、キャラクターと同じ縮尺のピクセルアートにします。<a href="docs/guide/ja/pixel-art.md#ピクセルアートのプロップ-どんな物でもどの面でも">方法</a>。</i></p>

```
claude plugin marketplace add Sunghwan0112/spritecast
claude plugin install spritecast@spritecast
```

あとは頼むだけです: *「これが私のキャラクターです (hero.png)。8方向に歩かせてください。」*
**キーなしで無料で試すには**、Claude に *「SpriteCast を試して」* と頼んでください。

絵を描くのは画像モデル (OpenAI のもの、自分のキーで使います) です。体、動き、アングル、影は3Dから来ます。だから
どのフレームも同じ人物で、ちゃんと歩きます。

<h2 align="center">🆕 3D マネキンの上に描くようになりました</h2>

<p align="center"><img src="docs/fashion-show.gif" alt="同じ女性が上から見たレッドカーペットをカメラに向かって歩き、衣装が次々に変わる - 水色のワンピース、ベージュのトレンチコート、チャコールのオーバーサイズジャケット、黒のレザージャケット - ベルベットのロープの向こうでカメラマンがフラッシュをたく" width="100%"><br><i>ひとりの女性、4つのルック、レッドカーペットの上で：どの衣装も女性マネキンの同じ歩きの上に描いています。上から見て、こちらへ歩いてきます。ルックごとにデザイン1枚と8フレームの歩き、$0.12 - 服を替えても、動きはそのまま。</i></p>

<p align="center"><b>大型アップデート (0.32)。</b>すべての動きを SpriteCast の 3D マネキンの上に描きます - キャラクターの 3D モデルは要りません。<br>
画像モデルはマネキンのポーズだけでなく<b>プロポーション</b>まで写します - 身長、手足の長さ、体つき。だからキャラクターの形と動きはマネキンが決めます。<br>
マネキンがいちばん大事なのはそのためで、一体ずつ丁寧に作っています。<br>
歩き、スキルに付いてくる無料の 86 の動きのどれでも(攻撃、振り向き、親指を立てる)、手に持つ剣や拳銃、二つの動きのあいだのポーズ、振った軌跡 - そして Godot、Phaser、Unity、Aseprite へそのまま。<br>
<b>ガイド一式で、見た目はいくつでも:</b>レインガールはレベルアップで鎧と長い剣に変わり、動きはすべてそのままです。</p>

<p align="center"><img src="docs/levelup.gif" alt="無地の 3D マネキンが歩き、マゼンタの棒を振る横に、その上に三度描いたレインガール - レインコートと傘、騎士、さらに上の騎士 - どの動きも同じ" width="100%"></p>

<p align="center"><b><a href="https://quaternius.com">Quaternius</a> に感謝!</b> 無料で公開されている Universal Animation Library 1・2(CC0)が <code>skills/spritecast/motions</code> に同梱されました - 歩き、待機、戦闘、農作業などをすぐに使えます。役に立ったら <a href="https://www.patreon.com/quaternius">Patreon</a> で Quaternius を応援してください。</p>

<p align="center"><b>欲しい動きが86個の中にない?</b> <a href="https://www.mixamo.com">Mixamo</a>(Adobe アカウントで無料)で探して FBX(30 fps、Without Skin)でダウンロードし、SpriteCast に渡せば、ほかの動きと同じようにマネキンに乗せます。Mixamo のファイルは公開リポジトリに置かないでください。</p>

<p align="center"><img src="docs/rain-girl-fight.gif" alt="レインガールが構え、斬り、稲妻のように突進してから両手で拳銃を撃つ様子" width="72%"><br><i>無料モーションで戦うレインガール: 構え、Quaternius の剣攻撃を <code>compose.py</code> で構えと一緒に焼き、斬った後に構えに戻るようにしました。稲妻の突進(<code>dashfx.py</code>)の後、同梱の拳銃(<code>props/pistol.glb</code>、Tripo で作成)を両手で持って撃ちます。斬撃には稲妻のエフェクト(刃に沿う稲妻、横斬りで体を囲む輪、残像、打撃の瞬間に明るく光る体、最後の一撃の地面への落雷 - 種類ごとに <code>bodyedit.py</code> でフレーム単位にオン/オフ)、銃にはなめらかなマズルフラッシュとオレンジの尾を引く銅の弾(ゲームが別に飛ばす小さな絵、着弾の火花つき)を使い、銃口の位置は <code>bodyedit.py</code> で描かれたフレームに直接打ちました。</i></p>

<p align="center"><b>目で確かめ、描き直さずに直す。</b> AIの絵の性質上、動きの途中にぎこちないフレームが1枚まじることがあります。<code>bodyedit.py</code> はすべての動きをつなげて再生し、フレームを外す・複製する・順番を変える、体のバランスを合わせる、残った白を消す、をしながら結果をすぐ見せます。<br>たいていは直すところはありませんが、あっても描き直しにお金をかけず、品質を目で確かめながら直せます。 パイプラインには動きの間で頭の大きさをある程度自動でそろえる機能がすでにありますが、それでも合わない時や、脚や胴の長さが前のシートと違って出た時も、ここで調整できます。手間はそれほどかからず、GPT Image のバージョンが上がればシート間のバランスもそろいやすくなるでしょう。<br><img src="docs/bodyedit.png" alt="bodyedit.py: 歩きのフレーム、移動・複製・外すができる再生の順番、すべての動きをつなげた再生" width="80%"></p>

<p align="center"><img src="docs/mannequins.gif" alt="無地のマネキン20体が身長の目盛りの前に実際の比率で並び、その場で歩く: 幼児、ちび、子ども、ドワーフ、少女、少年、おばあさん、ふくよかな女性、アイドル体型の女性、女性、グラマーな女性、おじいさん、筋肉質の女性、太った男性、男性、アイドル体型の男性、背の高い女性、筋肉質の男性、背の高い男性、巨人" width="100%"></p>

<p align="center"><img src="docs/people-drawn.gif" alt="新しいマネキンそれぞれに描いたアニメ調の現代のキャラクター15人が実際の比率でその場で歩く: 黄色いレインコートの幼児、ちびの女子高生、ドワーフの整備士、おばあさん、カフェの店主、K-POPアイドル、赤いドレスのジャズ歌手、おじいさん、アスリート、シェフ、男性アイドル、緑のドレスのモデル、パーソナルトレーナー、ロングコートのモデル、巨人の用心棒" width="100%"><br><i>新しいマネキンごとにキャラクターを1人ずつ - デザインと8フレームの歩き、1人 $0.12。体型はマネキンから: シェフのお腹、祖父母の丸い背中、ドワーフの短い歩幅。</i></p>

<p align="center"><img src="docs/wrong-mannequin.gif" alt="同じ3つのデザイン - ドワーフの整備士、太ったシェフ、ちびの女子高生 - がそれぞれ描かれたマネキンの横で歩く: 合うマネキンでは体型がそのまま、基本の男性・女性マネキンではドワーフの脚が伸び、シェフのお腹が消え、ちびは頭が小さく脚が長くなる" width="90%"><br><b>合うマネキンが大事な理由。</b> 同じデザインを2つのマネキンで歩かせました。画像モデルはデザインよりマネキンの比率に従います - 基本の男性マネキンではドワーフの脚が伸びシェフのお腹が消え、女性マネキンではちびの頭が小さく脚が長くなります。体型を選ぶか、説明文に任せてください。</p>

<p align="center"><b>人のマネキンが20体に (0.37)。</b> 男性と女性をいろいろな体型で - 筋肉質、ふくよか、年配、長身、アイドルのように細身、グラマー - そして少年、少女、子ども、幼児、ドワーフ、巨人、ちび。四足の動物とトカゲもそのままです。<br>画像モデルはキャラクターをマネキンの体型で描きます。太った宿屋の主人はどの動きでも太ったまま。説明に書けば - "a stout innkeeper"、"an old witch"、"a dwarf blacksmith"、"a K-pop idol" - 合うマネキンが選ばれ、<code>"mannequin": "heavy_man"</code> のように直接指定もできます。</p>

<p align="center"><b><a href="https://www.tripo3d.ai">Tripo</a> に感謝!</b> SpriteCast のために API クレジットをいただきました。新しい15体のマネキンはそのクレジットでモデリングとリギングをしています。ありがとうございます!</p>

<p align="center"><img src="docs/chibi-pixel.gif" alt="ちびのピクセルアートのキャラクター4人がアイソメの床の上を影とともにカメラに向かって歩く: 魔女帽子の魔法使いの少女、赤いマントの少年騎士、麦わら帽子の農家の少年、エプロンの商人" width="100%"><br><b>ピクセルゲームに多いちびで。</b> ちびのマネキンの上でデザインを描き、キャラクターごとに自分の3Dモデル (Tripo - ピクセルアートは必ず自分のモデルで) を作り、1方向を全員同じ体の大きさ (<code>--body 68</code> - 帽子で体が小さくならないように) で描きました。1人あたり約 $0.37 と Tripo 75クレジット。</p>

<p align="center"><img src="docs/chibi-attack.gif" alt="ちびの騎士が短い剣で斬り、ちびの魔法使いが開いた手から魔法を放つ。同梱のピクセルの斬撃エフェクトと指先のアーケインエフェクト" width="70%"><br>同梱の無料の動きで作った攻撃: 騎士は Quaternius の剣攻撃 (持つのは同梱の CC0 ショートソード)、魔法使いは彼の魔法の動き (構え・保持・発射・戻し) を1つにつなぎ (<code>compose.py</code>)、開いた手から放ちます。斬撃とアーケインは同梱のピクセルエフェクトです。1動作あたり約 $0.22。</p>

**すべてを同じ角度で。** アイソメトリックのゲームがAI製っぽく見える理由は、一枚の絵の出来であることはまれです。違うカメラから見たものが並んでいるからです。斜め上から描いたキャラクターが平らに敷いた四角いタイルの上に立ち、その隣にアイコンパックの正面向きのハートとポーションが置かれる、というように。キャラクターや木や地面だけでなく、彼女が拾うハートやポーションまで、すべてを同じアイソ視点・同じ光で描きましょう。それぞれ自分の3Dモデルと影を持たせて。そうすれば、切り貼りしたようには見えなくなります。(画面上部のハートのように画面に貼り付くUIは正面でかまいません。同じ3Dのハートを正面から描けばOKです。)

![同じ場面: 左は以前のゲーム - 四角い草タイルとアイコンパックの正面向きのハートとポーション、右は今 - 3Dの草原と、3Dモデルからゲームの角度で作ったハートとポーションとその影](docs/one-angle.png)

<a name="cost"></a>無料、MIT ライセンスです。OpenAI と Tripo には直接支払い(Tripo 1クレジット = $0.01)、作者には何も入りません。有料のステップはすべて費用を表示し、OK を待ちます。歩くキャラクター1体で、自分の3Dモデルなら約 **$3**、SpriteCast の3Dマネキンの上に描けば約 **$0.55**、小物は数セント、横スクロールのゲームのモンスターは約 **$0.18** です。3Dガイド、仕上げ、地面(草原、道、水たまり)、3Dの影、半透明、生き物のポーズ、風、Phaser・Godot への書き出し、お試しは無料です。

<details><summary>項目ごとの費用</summary>

| | 渡すもの | 得られるもの | 約 |
|---|---|---|---|
| **歩くキャラクター** | イラスト1枚 | 8方向の歩き、立ち姿、フレームごとの影 | **$2.9** (描画 $2.1 + Tripo $0.75) |
| **3Dマネキンの上に描く歩くキャラクター** | 説明と、自分のゲームの絵1枚 | 上から見た8方向の歩き (または横から)、SpriteCast の3Dマネキンの上に描く。キャラクターの3Dモデルは作らない | **$0.54** (デザイン $0.06 + 1方向ごとに $0.06) |
| **動作の追加** | 動作の名前(Tripo: 手早い)、または同梱の無料の動き(より自然) | 走る、跳ぶ、斬る、投げる… 8方向 | 1動作 **$0.8〜1.5** (描画 $0.7〜1.4 + Tripo $0.10、同梱の動きは無料) |
| **ピクセルアート** | 歩くキャラクター | 身長約100pxのピクセルスプライト | 8方向の歩き **$1.35** (1シート $0.075) |
| **動物** | イラスト1枚 | 四足歩行 8方向 | **$2.8** (描画 $2.5 + Tripo $0.30) |
| **横スクロールのゲームの主人公** | イラスト1枚 | 横から見た歩きと立ち姿(1方向だけ描き、反対側は左右反転)、その動作 | **$1.1** (描画 $0.33 + Tripo $0.75)、動作ごとに約 $0.3 |
| **横スクロールのゲームのモンスター、町の人** | 説明と、自分のゲームの絵1枚 | デザイン、マネキンのポーズの上に描いた歩き、4つの場面のシート(殴られる、崩れる) | **$0.18** (1枚 $0.06、3Dモデルは作らない) |
| **座る** | 歩くキャラクター | 8方向の座り姿、小物の上に配置 | **$0.22** (4方向: $0.11) |
| **小物、ポーズを取ったNPC** | 説明 | スプライト、影、アンカー | **$0.08** (向きを足すごとに $0.09) |
| **ピクセルアートの小物** | 説明 | 全方向のピクセルスプライト、ピクセルキャラと同じ縮尺 | 1方向 **$0.28** (Tripo $0.20 + 1方向ごとに $0.08) |

これは各スクリプトがお金を使う前に表示する金額です。実際の請求はこれより少し下回りました (小物1つの描画: $0.068)。

</details>

**API キーがなければ: ChatGPT アプリで手作業で描く。** `pixelart.py CHAR.json --manual`(ほかのステップは `SPRITECAST_DRAW=manual`)は API を呼ばず、費用はかかりません。シートごとにローカルページ(127.0.0.1:8790)に、送るものが出ます。ChatGPT の新しいチャットで(無料プランでも可、回数の上限内で)メッセージを2回送ります。まず参考画像を送ると「ready」とだけ返ってきて、次にガイド画像とプロンプトを送ると描いてくれます。結果を保存すると、ダウンロードフォルダから自動で取り込みます。雨の少女の歩きで試したところ、ガイドだけでも8フレームとも同じキャラクターで、参考画像を先に送ると(3フレーム)レインコートのボタンまで描かれました。それでも API より少し素朴で、1〜2フレームは描き直しが要ることがあります。

## 作れるもの

![上から見た8方向に歩く城の衛兵。各方向で、描く元になった無地のマネキンの歩きと並んで、どちらも影つき](docs/mannequin-walk.gif)

<p align="center"><b><a href="docs/guide/ja/characters.md#マネキン-spritecast-の3dマネキンの上の歩き">マネキン</a></b>: デザイン1枚から SpriteCast の3Dマネキンの上に描いた8方向の歩き、約 $0.55。キャラクターの3Dモデルは作りません。</p>

| | |
|---|---|
| ![8方向の歩行](docs/character-walk.gif) | ![傘を持って走る、跳ぶ、斬る](docs/actions.gif) |
| **[8方向の歩行](docs/guide/ja/characters.md#歩くキャラクター)**: イラスト1枚から、フレームごとの影付き | **[アクション](docs/guide/ja/characters.md#アクションを増やす-走る跳ぶ斬る)**: 走る、跳ぶ、斬る、または同梱の無料の動き 86 種のどれでも |
| ![アイソメトリックの床の上で5方向に雪玉を投げるピクセルアート・スプライト](docs/pixel-throw.gif) | ![黄色いレインコートを着た茶トラ猫が8方向に歩く](docs/animal-walk.gif) |
| **[ピクセルアート](docs/guide/ja/pixel-art.md#ピクセルアート-アーケードサイズ)**: 高さ約 100 px、持つ物や投げる物も | **[四足の動物](docs/guide/ja/characters.md#四足の動物)**: リグを買わずに |
| ![雨の少女が10種類の座面に座っている](docs/seats.png) | ![ガイド → スプライト](docs/showcase.png) |
| **[座り](docs/guide/ja/characters.md#座る)**: 自分のプロップの上に。手前の肘掛けは3Dで計算 | **[プロップ](docs/guide/ja/props.md#プロップと背景物)**: 実寸で、すべて1つの床に |
| ![籐のピーコックチェアのピクセルアートを太陽、曇り、裸電球、前と後ろの照明、高い大きな照明の下(オークの床が光で明るくなる)に置いたもの - 影は3Dモデルから焼き、編み目から光がもれる](docs/indoor-shadows.png) | ![風にゆれるピクセルアートの木(2面) - 葉のかたまりが1pxずつ動き、幹は動かず、突風で上が傾く - と、3Dモデルから分けたかたまりの色分け](docs/sway.gif) |
| **[3Dモデルから焼いた影](docs/guide/ja/pixel-art.md#light-shadow-wind)**: 太陽、曇り、自分で置く照明 | **[葉にふく風](docs/guide/ja/pixel-art.md#light-shadow-wind)**: 同じモデルから、枝ごとに |
| ![横スクロールのゲーム: 城門で衛兵と薬草売りと一緒にいるレインガール、城壁の上の通路にいる石のオオカミ、木の足場の上の雨雲](docs/side-game.png) | ![それぞれの歩幅で歩く石のオオカミ、イノシシ、鹿](docs/creature-walk.gif) |
| **[横スクロールのゲーム](docs/guide/ja/characters.md#横スクロールのゲーム-1方向だけ描きモンスターは2dで)**: 1方向だけ描き、反対側は左右反転 | **[2Dで描くモンスターと人](docs/guide/ja/characters.md#横スクロールのゲーム-1方向だけ描きモンスターは2dで)**: マネキンの歩きの上に、1体ずつの3Dモデルなしで |

## 頼み方の例

- *「これが私のキャラクターです (hero.png)。8方向に歩かせてください。」*
- *「走りとジャンプを追加して。それと投げ。クリップはこれ (Throw.fbx)。手に雪玉を持たせて。」*
- *「うちのゲームはピクセルアートです。歩きと投げを高さ約 96 px のピクセルスプライトにしてください。」*
- *「座らせて、このアームチェアに乗せてください。」*
- *「店主の NPC を4方向で作って。茶色のカーディガンを着たおじいさん。」* (ポーズ付きの人物なら説明文だけで十分です)
- *「高さ 1.8 m の本でいっぱいのアイソメトリックの本棚を、cozy スタイルで作って。」*
- *「横スクロールのゲームを作っています。横から見た歩きと攻撃を作って。」*
- *「そこに出るオオカミ、イノシシ、町の衛兵も作って。1体ずつ3Dモデルは作らずに。」*
- *「これはうちのゲームのプロップです (props/barrel.png)。同じスタイルで合う木箱を作って。」*

## うまくいく理由

画像モデルはフレームからフレームへ体とポーズを保てません。言葉で歩きを頼むと、きれいだけど歩いていない絵が8枚出てきます。
冒頭の画像の左側が、出てきたそのままのものです:

| GPT だけ | SpriteCast |
|---|---|
| 8フレームすべてで同じ脚が前 | 脚は3Dの歩行アニメーションから |
| 腕がランダムにぴくつく | 腕が脚と逆に振れる |
| カメラが目の高さ | ゲームのカメラ (デフォルトは30°見下ろし) |
| 影なし | 3Dの体そのものの影、フレームごと |

だから SpriteCast は画像モデルに動きを頼みません。**動かすのは3D、画像モデルは描き直すだけ**です。レンダリングした各フレームを
イラストの見た目で描き直させます。描いた絵はすべてレンダーに合わせて戻し、照合します。別のポーズで描かれたフレームは
フラグが立ち、描き直せます。無理に押し込んで合わせることはしません。プロップも同じ仕組みで、リグの代わりに実寸のブロックを使います。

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

<p align="center"><a href="https://sunghwan0112.github.io/rain-girl-castle-wall/"><img src="docs/castle-wall-play.gif" alt="The Castle Wall: 城門で衛兵と薬草売りと一緒にいるレインガール、城壁の上の通路にいる石のオオカミ、木の足場の上の雨雲、雨" width="100%"></a></p>

<p align="center"><a href="https://sunghwan0112.github.io/rain-girl-castle-wall/"><b>▶ ブラウザですぐ遊ぶ</b></a> &nbsp;·&nbsp; <a href="https://github.com/Sunghwan0112/rain-girl-castle-wall">ゲームのコードと、それぞれの絵の作り方</a><br>インストールも登録もいりません。</p>

同じ少女が、絵の具で塗った横スクロールの世界で、城壁の上で雨が目覚めさせたものを狩ります。レベルアップで 3 つの姿に変わる主人公、5 種のモンスター、3 人の町の人は、みな自分の 3D モデルなしで SpriteCast のマネキンの上に描き、マップは 2D で塗りました。方法: [横スクロールのゲーム](docs/guide/ja/characters.md#横スクロールのゲーム-1方向だけ描きモンスターは2dで)。

## 詳しいガイド

概要の先の内容を順に:

- **[キャラクター: 歩き、動き、エフェクト、座る、手で直す](docs/guide/ja/characters.md)** - マネキンか3Dモデルの上の8方向・横向きの歩き、動物、2Dで描くモンスター、動き・エフェクト・つなぎ、座る、手で直す
- **[ピクセルアート: キャラクター、プロップ、光、風、地面](docs/guide/ja/pixel-art.md)** - ピクセルアートのキャラクターとプロップ、色とパレット、ピクセルエディタ、3Dモデルからの光・影・風、地面
- **[プロップと背景物、ポーズ付きキャラクター、影、カメラ](docs/guide/ja/props.md)** - プロップと背景物、セッションの流れ、例、まず Tripo の3Dモデル、説明文からのポーズ付きキャラクター、絵に合った影、カメラ
- **[Engines (English)](docs/guide/engines.md)** - Godot、Phaser、Unity、Aseprite、仕組み、トラブル対応、送る情報 (英語)
- **[Rain Girl](docs/guide/rain-girl.md)** - Rain Girl ゲームの作り方 (英語)

## エンジンに組み込む

`export.py <name>/out` (無料) が **Godot 4、Unity、Phaser 3、Aseprite** 用のファイルをそのまま作ります: 体、影、振りのエフェクトが名前で再生されます (`play("walk", "south-east")`)。プロップは影、光、風、当たり判定ごと Phaser と Godot へ。`sprite.json` / `character.json` の数値を自分で読んでも構いません。**[docs/guide/engines.md](docs/guide/engines.md)** (英語) - 仕組み、よくあるエラー、何をどこへ送るかも。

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

<details>
<summary><b>スクリプトを自分で実行する</b></summary>

**スクリプトを自分で実行する。** Claude が代わりに実行します。このリポジトリのクローンから手で実行するには、
`doctor.py` が最後の行に表示する Python (`PYTHON=...`) を使ってください。`--fix` の後は `~/.cache/spritecast/venv/bin/python` です (Windows:
`%USERPROFILE%\.cache\spritecast\venv\Scripts\python.exe`)。普通の `python` にはパッケージが入っていないことがあります (`No module named ...`)。以下のコマンドでは
これを `$PYTHON` と書きます:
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
その場合、以下の `$PYTHON ...` コマンドは `& $PYTHON ...` として実行してください。

</details>

| 何 | 用途 | 必要? |
|---|---|---|
| Python 3.9+ | スクリプトの実行 | はい |
| numpy, pillow, scipy | 切り抜き、フィッティング、影 | はい (自動でセットアップ) |
| playwright + Chrome or Edge | 3Dガイドを手元のコンピューターでレンダリング (無料) | はい (自動でセットアップ。手持ちのブラウザを使用) |
| onnxruntime + a 224 MB model | キャラクターのみ: 白い紙の上の白い靴を残す AI 切り抜き | キャラクター (初回に1回、自動で取得) |
| `OPENAI_API_KEY` | 描画 | 描画する場合 |
| `TRIPO_API_KEY` | 3Dモデル: 歩くキャラクターのモデル (リグと歩行付き)、またはより細かく作るプロップのモデル | 歩くキャラクターを作る場合。ブロックから作るプロップ、ポーズ付きキャラクター、`creature.py` には不要 |

**まずは無料で、キーなしで試す:** Claude に *「SpriteCast を試して」* と頼んでください。例の1つのガイドを手元のコンピューターでレンダリングし、
例に付属の絵で仕上げるので (`isoprop.py try`)、何かにお金を払う前に全工程を見られます。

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

描画 (OpenAI) と 3D モデル (Tripo、選べば Meshy) 以外はすべて自分のコンピューターで動きます。[何をどこへ送り、何を取得するか](docs/guide/engines.md#what-it-sends-and-fetches) (英語)。

## ロードマップ

次に予定しているもの、おおよそこの順番です (日付はなし。フィードバック次第で変わります):
- **座面に合わせた姿勢、乗り物**: 座面ごとの姿勢、カートや乗り物に乗るキャラクター。
- **回転する物体**: 8 方向の間で飛ばずになめらかに回る乗り物。
- **夜バージョン**: 光る部分 (窓、電球、ネオン) のマスク。
- **通り抜けられるプロップを自動で**: 前景パーツを 3D ガイドから算出 (今は手直しページで塗ります)。
- **持てる物を増やす** (剣、杖) と、持ち物のないエフェクト (キック、足元の水しぶき)。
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
- 硬いプロップはブロックの3Dの影、ポーズ付きの人物と `loose` の物は絵そのものの形の影 (「絵に合った影」参照)、
  歩くキャラクターは3Dの体の影が付きます。
- 設定: `SPRITECAST_MODEL` (デフォルトは `gpt-image-2.6-sunburst`。`gpt-image-2.5-sunburst` にすると一つ前のモデルで描きます) と `SPRITECAST_QUALITY` (`low` | `medium` | `high`)。

## よくある質問
- **費用は?** 冒頭近くの [項目ごとの費用](#cost) を見てください。
- **どのキーが必要?** 描画には `OPENAI_API_KEY`、歩くキャラクターと動物には `TRIPO_API_KEY` (Meshy は任意)。置き場所と
  OpenAI の認証: [キー](#インストール)。
- **これって AI アートでは?** はい。塗るのは画像モデルで、サイズ、カメラアングル、
  歩行、影は3Dから来ます ([うまくいく理由](#うまくいく理由))。自分の絵をスタイルとして渡すこともできますし、`"draw": false` にして歩く
  キャラクターのフレームを画像モデルに描かせないこともできます: 3Dレンダーがそのままフレームになります。ターンアラウンドは描きますが、自分のリグ付きモデルを持ち込めばそれも不要です
  ([描画を省く](docs/guide/ja/characters.md#描画を省く-3dレンダーをそのままフレームに))。
- **ピクセルアートを1フレームずつ描くのですか?** いいえ。画像モデルが 3D レンダーをもとに描き、後処理は自動です。1シートに何フレーム入れるかもレンダーの大きさから計算されます。残るのは [ピクセルエディター](docs/guide/ja/pixel-art.md#ピクセルアート-アーケードサイズ) でフレームあたり数ピクセルです。
- **できないことは?** 歩くキャラクターは正面向きでまっすぐ立ったイラストから始めます。ピクセルアートは 96 px と、小さく
  デザインしたキャラクター向けの 64 px で使えます。32 px のセットは 64 から作り、顔は粗くなります
  ([ロードマップ](#ロードマップ))。ポーズ付きの1枚絵 (手を振る、指差す、持つ…) は説明文だけで作れます。ラグのような大きく平たい物は、トップダウンで描いて床に斜めに貼る方が向いています
  ([tips](skills/spritecast/reference/tips.md))。結果は自分の目で確認してください: 輪郭チェックでは頭が逆を向いていても分かりません。
- **どのエンジン?** PNG を扱えるものなら何でも: スプライト、その影、JSON のアンカーが得られます。Phaser、Godot、Unity については
  [エンジンに組み込む](#エンジンに組み込む) を参照してください。

## ライセンス
MIT。コードと例 (画像、ストリップ、雨の少女のリグ付きモデルも含む) が対象です。three.js (`skills/spritecast/scripts/vendor/three` に同梱) は MIT、© three.js authors。 `skills/spritecast/effects/pvfx` のエフェクトは Pixel VFX Studio の PVFX Foundry で、CC0 1.0 です (同じ場所の LICENSE.txt)。 `skills/spritecast/motions` の動きは CC0 1.0 です: Quaternius による Universal Animation Library 1・2(Standard)、Tomás Laulhé による RobotExpressive(three.js 向け変換: Don McCurdy) - ライセンスと説明は同じフォルダにあります。 `skills/spritecast/effects/smooth` のなめらかなエフェクト画像は Kenney の Particle Pack(kenney.nl)、CC0 1.0 です(同じ場所の License-Kenney.txt)。斬撃の帯はここで作りました。`skills/spritecast/props` の拳銃は Tripo で文章から作ったもので、ほかと同じく MIT です。
