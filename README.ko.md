<h1 align="center"><img src="docs/banner.gif" alt="SpriteCast" width="100%"></h1>

![GPT만으로: 한 방향, 늘 같은 다리가 앞에, 그림자 없음. SpriteCast: 같은 캐릭터가 게임 바닥 위에서 8방향으로 걷고 프레임마다 그림자가 있음. 3D 마네킹 위의 번개 베기, 번개 돌진과 사격. 픽셀아트로도 나옴. 횡스크롤 게임용으로는 돌늑대, 사슴, 경비병, 약초 상인, 주인공이 각자 자기를 그린 마네킹 옆에서 걷고, Lv 10 기사가 된 주인공도 걸음](docs/hero.ko.gif)

<p align="center"><i>같은 이미지 모델, 같은 캐릭터 시트. 왼쪽: GPT에 걸음을 부탁해서 나온 그대로. 오른쪽: 3D가 더해 주는 것.<br>아래: 횡스크롤 게임의 생물과 사람, 이제 주인공까지. 각각 옆에 있는 민무늬 마네킹의 걷기 위에 그렸어요.</i></p>

<p align="center"><b>일러스트 한 장이 게임 캐릭터가 돼요.</b><br>
Claude Code용 2D 스프라이트 생성기, 아이소메트릭이든 횡스크롤이든: 8방향 걷기, 동작, 픽셀아트를<br>
내 게임의 카메라 각도로, 프레임마다 3D 그림자와 함께 만들어요. 옆에 놓을 소품도요.<br>
하나하나 3D 모델을 만들지 않고 SpriteCast의 3D 마네킹 위에 캐릭터와 몬스터와 마을 사람을 그리기도 해요.</p>

<p align="center"><a href="https://github.com/Sunghwan0112/spritecast/stargazers"><img src="https://img.shields.io/github/stars/Sunghwan0112/spritecast?style=social" alt="GitHub stars"></a> <a href="https://www.tripo3d.ai"><img src="https://img.shields.io/badge/thanks%20to-Tripo-111111?style=flat" alt="Thanks to Tripo - API credits for the mannequins"></a></p>

<p align="center">
<a href="#만들-수-있는-것">만들 수 있는 것</a> ·
<a href="docs/guide/ko/characters.md#걷는-캐릭터">캐릭터</a> ·
<a href="docs/guide/ko/characters.md#마네킹-spritecast의-3d-마네킹-위에서-걷기">마네킹</a> ·
<a href="docs/guide/ko/characters.md#횡스크롤-게임-한-방향만-그리고-몬스터는-2d로">횡스크롤</a> ·
<a href="docs/guide/ko/pixel-art.md#픽셀아트-아케이드-크기">픽셀아트</a> ·
<a href="docs/guide/ko/props.md#소품과-배경">소품</a> ·
<a href="#설치">설치</a> ·
<a href="#자주-묻는-질문">자주 묻는 질문</a> ·
<a href="README.md">English</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.es.md">Español</a> · <a href="README.pt-BR.md">Português</a>
</p>

![라멘 포장마차의 3D 모델 네 방향과, 같은 네 방향의 픽셀아트 스프라이트. 옆에 작은 픽셀 캐릭터](docs/pixel-props.ko.png)

<p align="center"><i>사람만이 아니에요. 어떤 물건이든, 어느 방향이든, 캐릭터와 같은 축척의 픽셀아트로. <a href="docs/guide/ko/pixel-art.md#픽셀아트-소품-어떤-물건이든-어느-방향이든">방법</a>.</i></p>

```
claude plugin marketplace add Sunghwan0112/spritecast
claude plugin install spritecast@spritecast
```

그다음엔 부탁만 하면 돼요: *"내 캐릭터야(hero.png). 8방향으로 걷게 해 줘."*
**키 없이 무료로 해 보려면** Claude에게 *"SpriteCast 체험해 줘"*라고 하세요.

그림은 이미지 모델(OpenAI, 내 키로)이 그려요. 몸, 움직임, 각도, 그림자는 3D에서 나와요. 그래서 모든 프레임이 같은 사람이고,
정말로 걸어요.

<h2 align="center">🆕 이제 3D 마네킹 위에 그립니다</h2>

<p align="center"><img src="docs/fashion-show.gif" alt="같은 여성이 위에서 내려다본 레드카펫을 카메라 쪽으로 걸어오며 옷이 차례로 바뀜 - 하늘색 원피스, 베이지 트렌치코트, 차콜 오버사이즈 블레이저, 블랙 가죽 재킷 - 벨벳 로프 뒤에서 사진기자들이 플래시를 터뜨림" width="100%"><br><i>한 사람, 네 가지 룩, 레드카펫 위: 옷마다 여성 마네킹의 같은 걷기 위에 그렸습니다. 위에서 내려다보며 우리 쪽으로 걸어옵니다. 룩마다 디자인 1장과 8프레임 걷기, $0.12 - 옷은 바꾸고 동작은 그대로.</i></p>

<p align="center"><b>큰 업데이트 (0.32).</b> 모든 동작을 SpriteCast의 3D 마네킹 위에 그립니다 - 캐릭터의 3D 모델은 필요 없습니다.<br>
그림 모델은 마네킹의 자세뿐 아니라 <b>비율</b>까지 따라갑니다 - 키, 팔다리 길이, 체형. 그래서 캐릭터의 생김새와 움직임을 마네킹이 정합니다.<br>
마네킹이 가장 중요한 이유이고, 하나하나 공들여 만듭니다.<br>
걷기, 스킬에 딸려 오는 무료 동작 86개 중 아무거나(공격, 돌아서기, 엄지 척), 손에 든 검이나 권총, 두 동작 사이의 자세, 휘두른 궤적 - 그리고 Godot, Phaser, Unity, Aseprite로 바로.<br>
<b>가이드 한 세트로 외형은 몇 개든:</b> 레인걸이 레벨업하면 갑옷과 더 긴 검으로 바뀌고, 동작은 모두 그대로입니다.</p>

<p align="center"><img src="docs/levelup.gif" alt="민무늬 3D 마네킹이 걷고 분홍 막대를 휘두르는 옆에, 그 위에 세 번 그린 레인걸 - 우비와 우산, 기사, 진화한 기사 - 모든 동작이 똑같이" width="100%"></p>

<p align="center"><b><a href="https://quaternius.com">Quaternius</a>에게 감사를!</b> 무료로 공개한 Universal Animation Library 1·2편(CC0)이 이제 <code>skills/spritecast/motions</code>에 들어 있어요 - 걷기, 대기, 전투, 농사 등을 바로 쓸 수 있어요. 도움이 됐다면 <a href="https://www.patreon.com/quaternius">Patreon</a>에서 Quaternius를 후원해 주세요.</p>

<p align="center"><b>원하는 동작이 86개 안에 없나요?</b> <a href="https://www.mixamo.com">Mixamo</a>(Adobe 계정으로 무료)에서 찾아 FBX(30 fps, Without Skin)로 내려받아 SpriteCast에 주면, 다른 동작처럼 마네킹에 입혀져요. Mixamo 파일은 공개 저장소에 올리지 마세요.</p>

<p align="center"><img src="docs/rain-girl-fight.gif" alt="비옷 소녀가 자세를 잡고 베고, 번개처럼 돌진한 뒤 두 손으로 총을 쏘는 모습" width="72%"><br><i>무료 동작으로 싸우는 비옷 소녀: 준비 자세, Quaternius의 칼 공격을 <code>compose.py</code>로 준비 자세와 함께 구워 베고 나면 준비 자세로 돌아오게 했고, 번개 돌진(<code>dashfx.py</code>) 뒤 동봉한 권총(<code>props/pistol.glb</code>, Tripo로 제작)을 두 손으로 쥐고 쏴요. 베기에는 번개 이펙트(칼을 따라가는 번개, 가로 베기 때 몸을 감싸는 고리, 잔상, 일격 순간 환하게 빛나는 몸, 마지막 일격의 땅으로 치는 번개 - 종류마다 <code>bodyedit.py</code>에서 프레임별로 켜고 끔)를, 총에는 부드러운 총구 불꽃과 주황 꼬리를 끄는 구리 총알(게임이 따로 날려 보내는 작은 그림, 맞는 자리 불꽃 포함)을 썼고, 총구 위치는 <code>bodyedit.py</code>에서 그려진 프레임에 직접 찍었어요.</i></p>

<p align="center"><b>눈으로 확인하고, 다시 그리지 않고 고칩니다.</b> AI 그림의 특성상 동작 중간에 어색한 프레임이 하나쯤 섞일 수 있어요. <code>bodyedit.py</code>는 모든 동작을 이어서 재생하고, 프레임을 빼고 복사하고 순서를 바꾸고, 비율을 맞추고 남은 흰 부분을 지우면서 결과를 바로 보여줘요.<br>대부분은 고칠 게 없지만, 문제가 있을 때도 돈을 더 들여 다시 그리지 않고 품질을 눈으로 확인하며 고칠 수 있어요. 파이프라인에 머리 크기를 동작 사이에서 어느 정도 자동으로 맞추는 기능이 이미 있지만, 그래도 안 맞거나 다리나 몸통 비율이 앞 시트와 다르게 나오면 여기서 조정하면 돼요. 손이 많이 가는 일은 아니고, GPT Image 버전이 오르면 시트 사이 비율 일관성도 더 좋아질 거예요.<br><img src="docs/bodyedit.png" alt="bodyedit.py: 걷기의 프레임들, 옮기기·복사·빼기가 있는 재생 순서, 모든 동작을 이어서 재생하는 화면" width="80%"></p>

<p align="center"><img src="docs/mannequins.gif" alt="맨 마네킹 20개가 키 눈금 앞에 실제 비율로 나란히 서서 제자리에서 걷는다: 아기, 치비, 아이, 드워프, 소녀, 소년, 할머니, 통통한 여자, 아이돌 여자, 여자, 글래머 여자, 할아버지, 근육질 여자, 뚱뚱한 남자, 남자, 아이돌 남자, 키 큰 여자, 근육질 남자, 키 큰 남자, 거인" width="100%"></p>

<p align="center"><img src="docs/people-drawn.gif" alt="새 마네킹마다 하나씩 그린 애니메이션풍 현대 캐릭터 15명이 실제 비율로 제자리에서 걷는다: 노란 우비 아기, 치비 여고생, 드워프 정비공, 할머니, 카페 주인, K-pop 아이돌, 빨간 드레스의 재즈 가수, 할아버지, 운동선수, 셰프, 남자 아이돌, 초록 드레스 모델, 헬스 트레이너, 롱코트 모델, 거인 경호원" width="100%"><br><i>새 마네킹마다 캐릭터 하나씩 - 디자인과 8프레임 걷기, 하나에 $0.12. 체형은 마네킹에서 와요: 셰프의 배, 할머니·할아버지의 굽은 등, 드워프의 짧은 보폭.</i></p>

<p align="center"><img src="docs/wrong-mannequin.gif" alt="같은 디자인 셋 - 드워프 정비공, 배 나온 셰프, 치비 여고생 - 이 각자 따라 그린 마네킹 옆에서 걷는다: 맞는 마네킹에서는 체형이 그대로이고, 기본 남자·여자 마네킹에서는 드워프 다리가 길어지고 셰프의 배가 줄고 치비는 머리가 작아지고 다리가 길어진다" width="90%"><br><b>왜 맞는 마네킹이 중요한지.</b> 같은 디자인을 두 마네킹 위에서 걷게 했어요. 이미지 모델은 디자인보다 마네킹의 비율을 따라가요 - 기본 남자 마네킹에서는 드워프의 다리가 길어지고 셰프의 배가 줄고, 여자 마네킹에서는 치비의 머리가 작아지고 다리가 길어져요. 체형을 고르거나, 설명 글에 맡기세요.</p>

<p align="center"><b>이제 사람 마네킹이 20개예요 (0.37).</b> 남자와 여자를 여러 체형으로 - 근육질, 통통한, 나이 든, 키 큰, 아이돌처럼 마른, 글래머 - 그리고 소년, 소녀, 아이, 아기, 드워프, 거인, 치비. 네발 동물과 도마뱀은 그대로예요.<br>이미지 모델은 캐릭터를 마네킹의 체형대로 그려요. 그래서 배 나온 여관 주인은 어느 동작에서도 배가 나와 있어요. 설명에 쓰면 - "a stout innkeeper", "an old witch", "a dwarf blacksmith", "a K-pop idol" - 맞는 마네킹이 골라지고, <code>"mannequin": "heavy_man"</code>처럼 직접 줄 수도 있어요.</p>

<p align="center"><b><a href="https://www.tripo3d.ai">Tripo</a>에게 감사를!</b> SpriteCast를 위해 API 크레딧을 받았어요. 새 마네킹 15개는 그 크레딧으로 모델링하고 리깅했어요. 감사합니다!</p>

<p align="center"><img src="docs/chibi-pixel.gif" alt="치비 픽셀아트 캐릭터 넷이 아이소 바닥 위에서 그림자와 함께 카메라 쪽으로 걷는다: 마녀 모자를 쓴 마법사 소녀, 빨간 망토의 기사 소년, 밀짚모자를 쓴 농부 소년, 앞치마를 두른 상인" width="100%"><br><b>픽셀 게임에 많은 치비로.</b> 치비 마네킹 위에 디자인을 그리고, 캐릭터마다 자기 3D 모델(Tripo - 픽셀아트는 항상 자기 모델로)을 만들어 한 방향으로, 모두 같은 몸 크기(<code>--body 68</code> - 모자가 몸을 작게 만들지 않게)로 그렸어요. 하나에 약 $0.37과 Tripo 75크레딧.</p>

<p align="center"><img src="docs/chibi-attack.gif" alt="치비 기사가 짧은 검으로 베고, 치비 마법사가 편 손으로 마법을 쓴다. 함께 들어 있는 픽셀 베기 궤적과 손끝의 비전 마법 이펙트" width="70%"><br>함께 들어 있는 무료 동작으로 만든 공격: 기사는 Quaternius의 검 공격(쥔 것은 함께 들어 있는 CC0 짧은 검), 마법사는 그의 마법 동작(모으기·유지·쏘기·거두기)을 하나로 이어 붙이고(<code>compose.py</code>) 편 손으로 쏴요. 베기 궤적과 비전 마법은 함께 들어 있는 픽셀 이펙트예요. 동작 하나에 약 $0.22.</p>

**모든 것을 같은 각도로.** 아이소 게임이 AI가 만든 것처럼 보이는 이유는 그림 하나가 못나서인 경우가 드물어요. 서로 다른 카메라에서 본 것들이 나란히 있어서예요. 위에서 비스듬히 그린 캐릭터가 납작하게 깐 사각 타일 위에 서 있고, 그 옆에 아이콘 팩의 정면 하트와 물약이 놓이는 식이죠. 캐릭터와 나무와 바닥뿐 아니라 그녀가 줍는 하트와 물약까지, 모든 것을 같은 아이소 각도와 같은 빛으로 그리세요. 각각 자기 3D 모델과 그림자를 갖고요. 그러면 게임이 오려 붙인 것처럼 보이지 않아요. (화면 위 체력 하트처럼 화면에 붙은 UI는 정면이어도 괜찮아요. 같은 3D 하트를 정면에서 그리면 돼요.)

![같은 장면: 왼쪽은 예전 게임 - 사각 풀 타일과 아이콘 팩의 정면 하트와 물약, 오른쪽은 지금 - 3D 풀밭과 3D 모델로 게임 각도에 맞춰 만든 하트와 물약과 그 그림자](docs/one-angle.png)

<a name="cost"></a>무료, MIT예요. 비용은 OpenAI와 Tripo에 직접 내고(Tripo 1크레딧 = $0.01), 만든 사람에게 가는 돈은 없어요. 돈이 드는 단계는 비용을 먼저 보여 주고 OK를 기다려요. 걷는 캐릭터 하나에 자기 3D 모델로 약 **$3**, SpriteCast의 3D 마네킹 위에 그리면 약 **$0.55**, 소품은 몇 센트, 횡스크롤 게임의 몬스터는 약 **$0.18**예요. 3D 가이드, 마무리, 바닥(풀밭, 길, 웅덩이), 3D 그림자, 반투명, 생물의 포즈, 바람, Phaser·Godot 내보내기, 체험은 무료예요.

<details><summary>항목별 비용</summary>

| | 주는 것 | 받는 것 | 약 |
|---|---|---|---|
| **걷는 캐릭터** | 일러스트 한 장 | 8방향 걷기, 서 있는 모습, 프레임마다 그림자 | **$2.9** (그리기 $2.1 + Tripo $0.75) |
| **3D 마네킹 위에 그린 걷는 캐릭터** | 설명과 내 게임 그림 한 장 | 위에서 본 8방향 걷기(또는 옆모습), SpriteCast의 3D 마네킹 위에 그림. 캐릭터의 3D 모델은 만들지 않음 | **$0.54** (디자인 $0.06 + 방향마다 $0.06) |
| **동작 추가** | 동작 이름(Tripo: 빠름), 또는 함께 들어 있는 무료 동작(더 자연스러움) | 달리기, 점프, 베기, 던지기... 8방향 | 동작 하나 **$0.8~1.5** (그리기 $0.7~1.4 + Tripo $0.10, 함께 든 동작은 무료) |
| **픽셀아트** | 걷는 캐릭터 | 키 약 100px 픽셀 스프라이트 | 8방향 걷기 **$1.35** (시트 한 장 $0.075) |
| **동물** | 일러스트 한 장 | 네발 걷기 8방향 | **$2.8** (그리기 $2.5 + Tripo $0.30) |
| **횡스크롤 게임의 주인공** | 일러스트 한 장 | 옆에서 본 걷기와 서 있는 모습(한 방향만 그리고 반대쪽은 좌우 반전), 동작들 | **$1.1** (그리기 $0.33 + Tripo $0.75), 동작마다 약 $0.3 |
| **횡스크롤 게임의 몬스터, 마을 사람** | 설명과 내 게임 그림 한 장 | 디자인, 마네킹 자세 위에 그린 걷기, 네 장면 시트(맞기, 흩어지기) | **$0.18** (그림 한 장 $0.06, 3D 모델 없음) |
| **앉기** | 걷는 캐릭터 | 8방향 앉은 모습, 내 소품 위에 앉히기 | **$0.22** (4방향: $0.11) |
| **소품, 포즈 잡은 NPC** | 설명 | 스프라이트, 그림자, 앵커 | **$0.08** (방향 추가마다 $0.09) |
| **픽셀아트 소품** | 설명 | 모든 방향의 픽셀 스프라이트, 픽셀 캐릭터와 같은 축척 | 한 방향 **$0.28** (Tripo $0.20 + 방향마다 $0.08) |

각 스크립트가 돈을 쓰기 전에 보여 주는 금액이에요. 실제 청구액은 이보다 조금 덜 나왔어요(소품 하나 그리기: $0.068).

</details>

**API 키가 없다면: ChatGPT 앱에서 직접 그리기.** `pixelart.py CHAR.json --manual`(다른 단계는 `SPRITECAST_DRAW=manual`)은 API를 부르지 않아서 비용이 없어요. 시트마다 로컬 페이지(127.0.0.1:8790)에 보낼 것이 떠요. ChatGPT 새 대화에서(무료 요금제도 돼요, 횟수 제한 안에서) 메시지를 두 번 보내요. 먼저 참고 그림을 보내면 "ready"라고만 답하고, 이어서 가이드 그림과 프롬프트를 보내면 그려 줘요. 결과를 저장하면 다운로드 폴더에서 알아서 가져가요. 비옷 소녀의 걷기로 시험해 보니 가이드만 줬을 때 8프레임 내내 같은 캐릭터였고, 참고 그림을 먼저 보내니(3프레임) 비옷 단추까지 그려졌어요. 그래도 API보다 조금 단순하고, 한두 프레임은 다시 그려야 할 수 있어요.

## 만들 수 있는 것

![위에서 본 8방향으로 걷는 성 경비병, 방향마다 그를 그린 바탕인 맨 마네킹의 걷기와 나란히, 둘 다 그림자와 함께](docs/mannequin-walk.gif)

<p align="center"><b><a href="docs/guide/ko/characters.md#마네킹-spritecast의-3d-마네킹-위에서-걷기">마네킹</a></b>: 디자인 한 장으로 SpriteCast의 3D 마네킹 위에 그린 8방향 걷기, 약 $0.55. 캐릭터의 3D 모델은 만들지 않아요.</p>

| | |
|---|---|
| ![8방향 걷기](docs/character-walk.gif) | ![달리기, 점프, 우산으로 베기](docs/actions.gif) |
| **[8방향 걷기](docs/guide/ko/characters.md#걷는-캐릭터)**: 일러스트 한 장에서, 프레임마다 그림자까지 | **[동작](docs/guide/ko/characters.md#동작-추가-달리기-점프-베기)**: 달리기, 점프, 베기, 또는 함께 들어 있는 무료 동작 86개 중 아무거나 |
| ![아이소메트릭 바닥에서 다섯 방향으로 눈덩이를 던지는 픽셀아트 스프라이트](docs/pixel-throw.gif) | ![노란 비옷을 입은 치즈 고양이의 8방향 걷기](docs/animal-walk.gif) |
| **[픽셀아트](docs/guide/ko/pixel-art.md#픽셀아트-아케이드-크기)**: 키 약 100px, 쥐고 던지는 물건까지 | **[네발 동물](docs/guide/ko/characters.md#네발-동물)**: 리그를 사지 않고 |
| ![비 오는 소녀가 열 가지 좌석에 앉은 모습](docs/seats.png) | ![가이드 → 스프라이트](docs/showcase.png) |
| **[앉기](docs/guide/ko/characters.md#앉기)**: 내 소품 위에, 앞을 가리는 팔걸이는 3D로 계산 | **[소품](docs/guide/ko/props.md#소품과-배경)**: 실제 크기로, 전부 한 바닥에 |
| ![라탄 공작 의자 픽셀 아트를 해, 흐린 날, 맨전구, 앞과 뒤의 조명, 높은 큰 조명 아래 오크 마루에 둔 모습 - 그림자는 3D 모델에서 구웠고 짜임으로 빛이 새요](docs/indoor-shadows.png) | ![바람에 흔들리는 픽셀 아트 나무 두 면 - 잎 뭉치가 1px씩 움직이고 줄기는 가만히, 돌풍에 꼭대기가 기울어요 - 그리고 3D 모델에서 나눈 뭉치를 색으로 보인 모습](docs/sway.gif) |
| **[3D 모델에서 구운 그림자](docs/guide/ko/pixel-art.md#light-shadow-wind)**: 해, 흐린 날, 또는 직접 놓는 조명 | **[나뭇잎의 바람](docs/guide/ko/pixel-art.md#light-shadow-wind)**: 같은 모델에서, 가지 단위로 |
| ![횡스크롤 게임: 성문 앞에서 경비병, 약초 상인과 함께 있는 레인걸, 성벽 위 통로의 돌늑대, 나무 발판 위의 비구름](docs/side-game.png) | ![각자 자기 보폭으로 걷는 돌늑대, 멧돼지, 사슴](docs/creature-walk.gif) |
| **[횡스크롤 게임](docs/guide/ko/characters.md#횡스크롤-게임-한-방향만-그리고-몬스터는-2d로)**: 한 방향만 그리고 반대쪽은 좌우 반전 | **[2D로 그리는 몬스터와 사람](docs/guide/ko/characters.md#횡스크롤-게임-한-방향만-그리고-몬스터는-2d로)**: 마네킹의 걷기 위에, 하나하나 3D 모델 없이 |

## 이렇게 부탁해 보세요

- *"내 캐릭터야(hero.png). 8방향으로 걷게 해 줘."*
- *"달리기와 점프도 넣어 줘. 던지기도. 클립(Throw.fbx) 줄게, 손에 눈덩이를 쥐여 줘."*
- *"우리 게임은 픽셀아트야. 걷기와 던지기를 키 96px쯤 되는 픽셀 스프라이트로 만들어 줘."*
- *"앉게 해 주고, 이 안락의자에 앉혀 줘."*
- *"상점 주인 NPC 만들어 줘. 갈색 카디건 입은 할아버지, 네 방향으로."* (포즈 잡은 인물: 설명만 있으면 돼요)
- *"아이소메트릭 책장 만들어 줘. 높이 1.8m, 책 가득, cozy 스타일로."*
- *"횡스크롤 게임을 만들고 있어. 옆에서 본 걷기랑 공격을 만들어 줘."*
- *"거기에 나올 늑대, 멧돼지, 마을 경비병도 만들어 줘. 하나하나 3D 모델 없이."*
- *"이건 우리 게임 소품이야(props/barrel.png). 같은 그림체로 나무 상자 만들어 줘."*

## 왜 되나요

이미지 모델은 프레임이 바뀌면 같은 몸과 자세를 유지하지 못해요. 걸음을 글로 부탁하면 예쁜 그림 여덟 장이 나오지만 걷지는
않아요. 맨 위 그림의 왼쪽이 그거예요. 나온 그대로 보여 줘요.

| GPT만으로 | SpriteCast |
|---|---|
| 여덟 프레임 모두 같은 다리가 앞에 | 다리는 3D 걸음에서 나와요 |
| 팔이 제멋대로 움찔거림 | 팔이 다리와 반대로 흔들려요 |
| 눈높이 카메라 | 내 게임의 카메라 (기본은 30° 내려다보기) |
| 그림자 없음 | 프레임마다 3D 몸의 그림자 |

그래서 SpriteCast는 그걸 맡기지 않아요. **움직임은 3D가 하고, 이미지 모델은** 렌더된 프레임을 내 일러스트의 그림체로 **다시
그리기만** 해요. 그린 그림은 전부 렌더 위에 다시 맞추고 렌더와 비교해요. 다른 자세로 그린 프레임은 억지로 맞추지 않고 표시해서
다시 그릴 수 있어요. 소품도 같은 방식이고, 리그 대신 실제 크기의 블록을 써요.

## 만든 게임

예시로 만든 작은 게임 두 개예요. 각각 하루쯤 걸렸고, 안에 든 그림은 전부 SpriteCast로 만들었어요. SpriteCast로 무엇을 만들 수 있는지 보여 주려고 만들었어요.

### 우비소녀의 여행: 아이소메트릭 픽셀아트

<p align="center"><a href="https://sunghwan0112.github.io/rain-girl/"><img src="docs/rain-girl-play.gif" alt="우비소녀의 여행: 노란 우비 소녀와 픽셀 아트 나무, 바위, 덤불, 빨강·초록·보라 불꽃 몬스터와 타는 땅" width="100%"></a></p>

<p align="center"><a href="https://sunghwan0112.github.io/rain-girl/"><b>▶ 브라우저에서 바로 플레이</b></a> &nbsp;·&nbsp; <a href="https://github.com/Sunghwan0112/rain-girl">게임 코드</a><br>설치도 가입도 필요 없어요.</p>

<p align="center"><i>우비소녀의 여행 · Rain Girl. 노란 우비를 입은 소녀가 우산의 물로 불꽃 몬스터를 꺼서 숲이 타기 전에 지키는 작은 픽셀 액션
게임이에요.</i></p>

- **소녀와 숲:** Tripo 모델을 게임 카메라(2:1, 30° 내려다봄)로 렌더하고 96px 픽셀 아트로 다시 그렸어요. 소녀의 걷기, 공격, 물은 네 방향으로, 소품 일곱 개는 각각 네 면에서 그렸고, 모두 같은 쪽에서 빛을 받아요.
- **이펙트**는 SpriteCast에 같이 들어 있는 [PVFX Foundry](https://nerijs.itch.io/pvfx-foundry)(CC0) 253개 중에서 썼어요. `fxpack.py`로 스프라이트에 맞춰 내보내요.
- 더 보기 - 소품, 콤보, 이펙트를 가까이: [제작기](docs/guide/rain-girl.md) (영어).

### The Castle Wall: 횡스크롤 게임

<p align="center"><a href="https://sunghwan0112.github.io/rain-girl-castle-wall/"><img src="docs/castle-wall-play.gif" alt="The Castle Wall: 성문 앞에서 경비병, 약초 상인과 함께 있는 레인걸, 성벽 위 통로의 돌늑대, 나무 발판 위의 비구름, 비" width="100%"></a></p>

<p align="center"><a href="https://sunghwan0112.github.io/rain-girl-castle-wall/"><b>▶ 브라우저에서 바로 플레이</b></a> &nbsp;·&nbsp; <a href="https://github.com/Sunghwan0112/rain-girl-castle-wall">게임 코드와 그림마다 만든 방법</a><br>설치도 가입도 필요 없어요.</p>

같은 소녀가 물감으로 칠한 횡스크롤 세계에서 성벽 위에 비가 깨운 것들을 사냥해요. 레벨이 오르며 세 가지 모습으로 바뀌는 주인공, 몬스터 다섯 종, 마을 사람 세 명 모두 자기 3D 모델 없이 SpriteCast 마네킹 위에 그렸고, 맵은 2D로 칠했어요. 방법: [횡스크롤 게임](docs/guide/ko/characters.md#횡스크롤-게임-한-방향만-그리고-몬스터는-2d로).

## 자세한 안내

소개 다음의 모든 내용을 단계별로:

- **[캐릭터: 걷기, 동작, 이펙트, 앉기, 손으로 다듬기](docs/guide/ko/characters.md)** - 마네킹이나 3D 모델 위의 8방향·측면 걷기, 동물, 2D로 그린 몬스터, 동작·이펙트·동작 잇기, 앉기, 손으로 다듬기
- **[픽셀아트: 캐릭터, 소품, 빛, 바람, 바닥](docs/guide/ko/pixel-art.md)** - 픽셀아트 캐릭터와 소품, 색과 팔레트, 픽셀 에디터, 3D 모델에서 온 빛·그림자·바람, 바닥
- **[소품과 배경, 포즈 잡은 인물, 그림자, 카메라](docs/guide/ko/props.md)** - 소품과 배경, 사용 흐름, 예시, Tripo 3D 모델 먼저, 설명으로 만드는 포즈 인물, 그림에 맞는 그림자, 카메라
- **[Engines (English)](docs/guide/engines.md)** - Godot, Phaser, Unity, Aseprite, 동작 원리, 문제 해결, 보내는 정보 (영어)
- **[Rain Girl](docs/guide/rain-girl.md)** - Rain Girl 게임을 만든 과정 (영어)

## 엔진에 넣는 법

`export.py <name>/out`(무료)이 **Godot 4, Unity, Phaser 3, Aseprite**용 파일을 바로 만들어요: 몸, 그림자, 휘두를 때의 이펙트가 이름으로 재생돼요(`play("walk", "south-east")`). 소품은 그림자, 빛, 바람, 충돌과 함께 Phaser와 Godot로 나가요. `sprite.json` / `character.json`의 숫자를 직접 읽어도 돼요. **[docs/guide/engines.md](docs/guide/engines.md)** (영어) - 단계별 작동 방식, 자주 나는 오류, 무엇을 어디로 보내는지도 있어요.

## 설치

터미널에서:
```
claude plugin marketplace add Sunghwan0112/spritecast
claude plugin install spritecast@spritecast
```
Claude Code 안에서 할 수도 있어요: `/plugin marketplace add Sunghwan0112/spritecast` 다음 `/plugin install spritecast@spritecast`.

**함께 필요한 건** Python 3.9 이상과 브라우저(Chrome, 또는 Edge - 윈도우에는 늘 있어요)뿐이에요. 처음 쓸 때 Claude가 설치 점검
(`doctor.py --fix`)을 돌려요: `~/.cache/spritecast/`에 전용 가상환경을 만들어 몇 가지 패키지를 넣고(10초쯤), 원래 Python은 건드리지
않고, 각각 무엇에 쓰는지 알려 줘요. 손으로 설치할 건 없어요.

<details>
<summary><b>스크립트를 직접 돌릴 때</b></summary>

**스크립트를 직접 돌릴 때.** 보통은 Claude가 대신 돌려요. 이 저장소를 받아서 손으로 돌리려면 `doctor.py`가 마지막 줄에 찍는
Python(`PYTHON=...`)을 쓰세요. `--fix` 뒤에는 `~/.cache/spritecast/venv/bin/python`이에요(Windows:
`%USERPROFILE%\.cache\spritecast\venv\Scripts\python.exe`). 그냥 `python`에는 패키지가 없을 수 있어요(`No module named ...`). 아래
명령들은 이걸 `$PYTHON`으로 적어요.
```bash
python3 skills/spritecast/scripts/doctor.py --fix
PYTHON=$(python3 skills/spritecast/scripts/doctor.py | sed -n 's/^PYTHON=//p')
$PYTHON skills/spritecast/scripts/isoprop.py --help
```
Windows PowerShell에서는:
```powershell
python skills/spritecast/scripts/doctor.py --fix
$PYTHON = "$env:USERPROFILE\.cache\spritecast\venv\Scripts\python.exe"
& $PYTHON skills/spritecast/scripts/isoprop.py --help
```
거기서는 아래의 `$PYTHON ...` 명령을 `& $PYTHON ...`로 돌리세요.

</details>

| 무엇 | 하는 일 | 꼭 필요? |
|---|---|---|
| Python 3.9 이상 | 스크립트 실행 | 네 |
| numpy, pillow, scipy | 오려내기, 맞추기, 그림자 | 네 (자동 설치) |
| playwright + Chrome 또는 Edge | 3D 가이드를 내 컴퓨터에서 렌더 (무료) | 네 (자동 설치, 있는 브라우저를 씀) |
| onnxruntime + 224 MB 모델 | 캐릭터만: 흰 종이 위 흰 신발도 남기는 AI 오려내기 | 캐릭터 (처음 한 번 저절로 받음) |
| `OPENAI_API_KEY` | 그리기 | 그릴 때 |
| `TRIPO_API_KEY` | 3D 모델: 걷는 캐릭터의 모델(리그와 걷기까지), 또는 더 정교하게 만들 소품의 모델 | 걷는 캐릭터. 블록으로 만드는 소품, 포즈 잡은 인물, `creature.py`에는 필요 없어요 |

**먼저 무료로, 키 없이 해 보기:** Claude에게 *"SpriteCast 체험해 줘"*라고 하면 예시 하나의 가이드를 내 컴퓨터에서 렌더하고, 예시에
들어 있는 그림으로 마무리해서(`isoprop.py try`) 돈을 쓰기 전에 전 과정을 볼 수 있어요.

<details>
<summary><b>키: 어디에 넣는지, OpenAI 조직 인증</b></summary>

키: **플러그인 설정에 넣어요.** SpriteCast를 켤 때 Claude Code가 물어봐요(나중에 바꾸려면 `/plugin` → SpriteCast → 설정). OpenAI
키, 그리고 걷는 캐릭터를 만들면 Tripo 키요. Tripo 키는 Tripo API 플랫폼에서 받고, 거기서 API 크레딧을 사요(캐릭터 75, 동물 30).
입력은 가려지고 시스템의 자격 증명 저장소에 보관되며, 세션이 시작될 때 SpriteCast 스크립트에 전달돼요. 설정에 키가 없으면 환경 변수의 키도 그대로 쓸 수 있어요:

```bash
export OPENAI_API_KEY=sk-...          # macOS / Linux (계속 쓰려면 ~/.zshrc 나 ~/.bashrc 에 추가)
```
```powershell
setx OPENAI_API_KEY "sk-..."          # Windows (설정 후 새 터미널을 열어요)
```
Windows에서는 Claude Code가 명령을 Git Bash로 돌릴 때만(Git이 깔려 있으면 기본) 설정의 키가 스크립트에 전달돼요. PowerShell이면
환경 변수를 쓰세요. 어느 쪽이든 키는 Claude Code를 켜기 전에 넣거나 바꾸세요. 켜 둔 채 넣은 키는 다시 켜야 보여요.
키는 내 컴퓨터에만 있고 OpenAI로만 보내져요.

OpenAI는 키로 이미지 모델을 쓰기 전에 조직 인증(platform.openai.com → Settings → Organization)을 요구할 수 있어요. 첫 그림 전에
한 번 해 두세요.

</details>

그리기(OpenAI)와 3D 모델(Tripo, 원하면 Meshy)만 빼면 모두 내 컴퓨터에서 돌아가요. [무엇을 어디로 보내고 무엇을 받는지](docs/guide/engines.md#what-it-sends-and-fetches) (영어).

## 로드맵

다음에 할 일이에요. 대략 이 순서지만 날짜는 정하지 않았고, 피드백에 따라 바뀌어요.
- **의자에 맞춘 자세, 탈것**: 의자마다 맞춘 자세, 카트와 탈것에 탄 캐릭터.
- **돌아가는 물체**: 8방향 사이를 튀지 않고 부드럽게 도는 탈것.
- **밤 버전**: 빛나는 부분(창문, 전구, 네온) 마스크.
- **지나갈 수 있는 소품, 자동으로**: 앞 조각을 3D 가이드에서 계산(지금은 다듬기 페이지에서 칠해요).
- **더 많은 쥘 것**(검, 지팡이)과 쥔 물건 없는 이펙트(발차기, 발걸음의 물 튀김).
- **작은 스프라이트**: 보통 디자인에서 작은 디자인을 한 번에, 손이 필요 없는 32px 얼굴.
- **픽셀 세트용 엔진 내보내기.**

버전마다 무엇이 바뀌었는지는 [CHANGELOG.md](CHANGELOG.md)에 있어요.

## 피드백

다음에 무엇을 할지는 피드백으로 정해요. 피드백으로 바뀐 것은 변경 기록에 표시해요.
- **고장 났을 때**: [이슈](https://github.com/Sunghwan0112/spritecast/issues/new/choose)에서 버그 양식으로 알려 주세요. OS, Python 버전, 실행한 명령,
  오류 메시지가 있으면 가장 빨리 고칠 수 있어요.
- **아이디어나 없는 기능**: [이슈](https://github.com/Sunghwan0112/spritecast/issues/new/choose)의 기능 요청 양식.
- **만든 것 보여 주기, 사용법 질문**: [Discussions](https://github.com/Sunghwan0112/spritecast/discussions).

## 참고
- 만든 결과물은 사용자 것이에요.
- 실제 브랜드, 로고, 기존 게임 캐릭터는 설명에 넣지 마세요.
- 살아 있는 작가의 그림은 허락 없이 스타일 그림으로 쓰지 마세요.
- 캐릭터 얼굴을 닮게 하는 `photo`는 동의한 사람의 사진만 쓰세요.
- 단단한 소품은 블록의 3D 그림자, 포즈 잡은 인물과 `loose` 물건은 그림 모양 그대로의 그림자(그림자 항목 참고), 걷는 캐릭터는
  3D 몸의 그림자를 받아요.
- 설정: `SPRITECAST_MODEL`(기본값은 `gpt-image-2.6-sunburst`예요. `gpt-image-2.5-sunburst`로 두면 이전 모델로 그려요), `SPRITECAST_QUALITY` (`low` | `medium` | `high`).

## 자주 묻는 질문
- **얼마 드나요?** 위쪽의 [항목별 비용](#cost)을 보세요.
- **어떤 키가 필요하나요?** 그리려면 `OPENAI_API_KEY`, 걷는 캐릭터와 동물은 `TRIPO_API_KEY`(Meshy는 선택)예요. 어디에 넣는지,
  OpenAI 조직 인증은 [키](#설치)에 있어요.
- **AI 그림 아닌가요?** 맞아요. 그림은 이미지 모델이 그리고, 크기, 카메라 각도, 걸음, 그림자는
  3D에서 나와요([왜 되나요](#왜-되나요)). 내 그림을 스타일로 줄 수도 있고, `"draw": false`로 걷는 캐릭터의 프레임을 이미지 모델 없이 3D 렌더로 쓸
  수도 있어요. 턴어라운드는 여전히 이미지 모델이 그려요(리깅된 모델을 직접 주면 빼고요)
  ([그리기 건너뛰기](docs/guide/ko/characters.md#그리기-건너뛰기-3d-렌더를-그대로-프레임으로)).
- **픽셀아트를 한 프레임씩 직접 그려야 하나요?** 아니요. 이미지 모델이 3D 렌더를 보고 그리고, 정리는 자동이에요. 시트 한 장에 몇 프레임을 넣을지도 렌더 크기로 계산돼요. 남는 건 [픽셀 에디터](docs/guide/ko/pixel-art.md#픽셀아트-아케이드-크기)에서 프레임마다 몇 픽셀 정도예요.
- **못 하는 건 뭔가요?** 걷는 캐릭터는 정면을 보고 똑바로 선 일러스트에서 시작해요. 픽셀아트는 96px에서, 그리고 작게 디자인한 캐릭터는 64px에서 돼요.
  32px 세트는 64에서 줄여 만들고 얼굴이 더 거칠어요([로드맵](#로드맵)). 포즈 잡은 한 장짜리 인물(손 흔들기, 가리키기, 들기...)은 설명만 있으면 돼요. 러그처럼 크고 납작한 건 위에서 그려서 바닥에 기울여 붙이는 게 나아요
  ([요령](skills/spritecast/reference/tips.md)). 결과는 직접 보세요: 머리가 엉뚱한 쪽을 보는 건 윤곽 검사로 못 잡아요.
- **어떤 엔진에서 쓰나요?** PNG를 받는 엔진이면 다 돼요. 스프라이트, 그림자, 앵커(JSON)를 받아요. Phaser, Godot, Unity는
  [엔진에 넣는 법](#엔진에-넣는-법) 참고.

## 라이선스
MIT - 코드와 예시(그림, 스트립, 비옷 소녀의 리그 모델까지) 모두요. 동봉한 three.js(`skills/spritecast/scripts/vendor/three`)도 MIT이고 © three.js authors예요. `skills/spritecast/effects/pvfx`의 이펙트는 Pixel VFX Studio의 PVFX Foundry이고 CC0 1.0이에요(같은 곳의 LICENSE.txt). `skills/spritecast/motions`의 동작은 CC0 1.0이에요: Quaternius의 Universal Animation Library 1·2편(Standard), Tomás Laulhé의 RobotExpressive(three.js용 변환: Don McCurdy) - 라이선스와 설명 파일이 같은 폴더에 있어요. `skills/spritecast/effects/smooth`의 부드러운 이펙트 그림은 Kenney의 Particle Pack(kenney.nl)이고 CC0 1.0이에요(같은 곳의 License-Kenney.txt). 베기 띠 그림은 여기서 만들었어요. `skills/spritecast/props`의 권총은 Tripo로 글에서 만들었고 나머지와 같이 MIT예요.
