# 소품과 배경, 포즈 잡은 인물, 그림자, 카메라

[← README로 돌아가기](../../../README.ko.md)

## 소품과 배경

![가이드 → 스프라이트](../../../docs/showcase.png)

이미지 모델에 "아이소메트릭 안락의자"를 그려 달라고 하면 예쁘긴 한데 각도가 조금씩 틀려요. 다시 그리면 또 다른 각도, 다른 크기로 나와요.
열 개를 한 바닥에 놓으면 하나도 맞지 않아요.

SpriteCast는 모델이 잘못 읽기 어려운 가이드를 줘요(잘못 읽으면 알려 줘요).
1. Claude가 물건을 **실제 크기(미터)**의 블록으로 짜요.
2. 블록을 게임의 **정확한 카메라**로 렌더해요.
3. 이미지 모델은 그 가이드를 **원하는 그림체**로 다시 그리기만 해요.
4. 그린 그림을 오려서 **가이드의 상자에 맞춰 놓아요.** 그래서 크기와 바닥 차지 면적은 가이드와 같아요. 윤곽이 가이드를 따르지 않는
   그림은 억지로 맞추지 않고 경고해요. 그림자와 엔진용 앵커도 같이 나와요.

소품은 일러스트로 나와요(`cozy`: 부드러운 명암, 가는 외곽선). 내 그림 한 장을 주면 그 그림체로 나와요.

## 사용 흐름

![사용 흐름](../../../docs/session.png)

소품을 설명하면 Claude는 빠진 것만 물어봐요(크기, 방향, 게임 시점, 그림체). 그다음 가이드를 무료로 렌더해서 보여 주고, 비용을 말한 뒤
승인을 기다려요. 결과로 `sprite.png`, `shadow.png`, `sprite.json`을 받아요.

## 예시

모두 [`examples/`](../../../examples)에 있고, 사양 파일과 만들어진 파일이 들어 있어요(원본 그림은 저장소를 가볍게 하려고 WebP로).

| | | |
|---|---|---|
| ![](../../../examples/reading_armchair/preview.png) | ![](../../../examples/potted_monstera/preview.png) | ![](../../../examples/arcade_cabinet/preview.png) |
| `reading_armchair`: 블록 9개(좌석, 등받이, 팔걸이, 다리) | `potted_monstera`: 화분, 그리고 식물은 덩어리 하나로 | `arcade_cabinet`: 정면이 왼쪽 아래를 향함 |

<details><summary>네 방향과 탑다운</summary>

![네 방향과 탑다운](../../../docs/views.png)

</details>
`armchair_four_ways`: `views: [0, 90, 180, 270]`. 두 번째 방향부터는 첫 그림을 레퍼런스로 그려서 같은 의자로 이어져요.
`arcade_cabinet_topdown`: `camera: "topdown"`. `reading_armchair_tripo`: 같은 안락의자를 Tripo 모델로(아래).

예제의 3D 모델(`reading_armchair_tripo`, 걷는 캐릭터들의 모델과 리그)은 [Tripo](https://www.tripo3d.ai) API로 만들었어요.

## 더 정교하게: 3D 모델을 먼저 (Tripo)

<details><summary>블록 가이드와 Tripo 모델 가이드 비교</summary>

![블록 가이드와 Tripo 모델 가이드 비교](../../../docs/tripo.png)

</details>

배치와 크기가 중요하면 블록으로 충분해요. 디테일(곡선 팔걸이, 가늘어지는 다리, 단추, 조각)을 더 살리고 싶으면
[Tripo](https://www.tripo3d.ai)로 설명에서 진짜 3D 모델을 먼저 만들어요. 그 모델을 블록이 정한 높이로 키우되 모델 자신의 비율은 그대로 두고 가이드로
써요(그때 차지하는 바닥 면적은 `sprite.json`에 적혀요. `"shape": "box"`를 쓰면 블록 상자에 눌러 맞춰요). 이미지 모델은 실제 형태 위에 그리고, 3D 그림자도 모델 자신의 것이 돼요.

```
$PYTHON skills/spritecast/scripts/isoprop.py model  armchair.json --yes   # Tripo로 3D 모델 만들기 (Tripo 크레딧 약 20-40, 약 2분). 사양이 이 모델을 쓰게 바뀌어요
$PYTHON skills/spritecast/scripts/isoprop.py yaws   armchair.json         # 무료: 모델을 네 방향으로 돌려 보여 줘요. 맞는 방향을 "model": {"yaw": ...}에 적어요
$PYTHON skills/spritecast/scripts/isoprop.py render armchair.json         # 그다음은 평소처럼 draw, finish
```
`TRIPO_API_KEY`가 필요해요. 블록은 사양에 `blocks_draft`로 남아요.

## 포즈 잡은 인물 (설명만으로)

<details><summary>마네킹 가이드와 네 방향 인물 두 명</summary>

![마네킹 가이드와 네 방향 인물 두 명](../../../docs/characters.png)

</details>

서 있는 인물도 같은 방식이에요. Claude가 실제 키의 마네킹을 세워서 방향마다(4 또는 8방향) 렌더하면, 이미지 모델이 설명대로 옷을 입혀
그려요. 첫 방향을 먼저 그리고 나머지는 그 그림을 따라 그려서 같은 사람으로 이어져요.

```json
{ "name": "barista",
  "character": { "body": "woman", "height": 1.63, "build": "slim", "directions": ["south-east", "south-west", "north-east", "north-west"] },
  "description": "a cheerful young café barista: a short dark-brown bob, a cream cable-knit sweater under a forest-green apron, ..." }
```

`"body"`는 자세를 잡는 민무늬 마네킹이에요. `"man"`, `"woman"`, `"child"` 중 하나이고, 머리카락 없는 세 인형이 SpriteCast에 들어 있어요. (0.29 전에는 블록으로 만든 인형이었고, 위의 두 인물은 그 위에 그린 그림이에요.)

앵커는 두 발 사이예요. 첫 방향은 약 $0.08, 나머지는 방향마다 약 $0.09예요.

<details>
<summary><b>자세, 각도 직접 주기, 한 방향만 다시 그리기</b></summary>

**자세.** 마네킹에 관절이 있어서 자세를 고를 수 있어요. `"pose"`는 다음 중 하나예요.
- `stand` (기본, 차렷)
- `wave` (손 흔들기)
- `point` (가리키기)
- `hold` (두 손을 앞에 모음: 컵, 쟁반, 책)
- `arms-crossed` (팔짱)
- `walk` (걷는 중)

설명에도 맞춰 적어 주세요("손 흔들며 인사", "커피잔을 두 손으로 들고"). 각도를 직접 적을 수도 있어요. 그러면 Claude가
"팔을 더 높이" 같은 요청을 숫자로 바꾸고, 무료 렌더로 확인하면서 고쳐 줘요.

```json
"pose": { "base": "stand", "arm": { "left": [[150, 10], [170, 10]], "right": [[150, 10], [170, 10]] } }
```
팔다리마다 위·아래 두 마디가 있고, 각 마디는 `[옆으로, 앞으로]` 각도예요. 먼저 옆으로 벌리고 그다음 앞으로 들어요. `left`, `right`는
캐릭터 자신의 왼쪽과 오른쪽이에요.

손바닥 방향도 정할 수 있어요(`"palm": {"left": "front"}`. 손 흔들기는 편 손이 앞을 봐요). 그리고 팔이 몸이나 다른 팔을 뚫고 지나가지 않아요. 자세를 잡은 뒤 겹친 곳을 서로 밀어내서, 팔짱은 한 팔이 다른 팔 위에 놓여요.

![남자·여자·아이 마네킹의 여섯 가지 자세: 서기, 손 흔들기, 가리키기, 들기, 팔짱, 걷기](../../../docs/mannequin-poses.png)

![손 흔드는 마을 소년: 아이 마네킹 가이드와 완성 스프라이트, 앞모습과 뒷모습](../../../docs/mannequin-figure.png)

**방향마다 한 장짜리 그림이에요.** 걷는 캐릭터는 [걷는 캐릭터](characters.md#걷는-캐릭터)를 보세요.
방향마다 직접 확인하세요(머리가 엉뚱한 쪽을 보는 건 윤곽 검사로 못 잡아요). 한 방향만 다시 그리려면
`draw <spec> --yes --again --only north-west`.

</details>

## 그림에 맞는 그림자

3D 가이드에서 계산한 그림자는 가구처럼 단단한 물건에는 잘 맞아요. 그런데 완성 그림에는 블록에 없던 것들이 있어요. 머리카락, 코트 모자,
화분 밖으로 뻗은 잎 같은 거예요.

<details>
<summary><b>그림자를 계산하는 방법</b></summary>

그래서 가이드의 **높이 지도**를 같이 렌더해요. 픽셀마다 바닥에서 몇 m 위에 있는지 기록한 거예요. 높이가 h인 점의 그림자는 깊이와
상관없이 화면에서 "h × 빛의 이동량"만큼 떨어진 곳에 떨어져요. 그래서 그림의 각 픽셀이 그 아래 가이드의 높이를 가져와서 그만큼
옮겨져요. 가이드 밖으로 나간 머리카락이나 잎은 가장 가까운 가이드 지점의 높이를 써요.

모양은 그림 그대로이고, 시작점은 3D 모델이 정해요. 양쪽 발이 각자 자기 그림자를 시작하고, 화분 그림자는 화분 바닥에서 시작해요.
정확해야 하는 건 바닥에 닿는 부분뿐이라, 위로 갈수록(물체 높이의 10%에서 35%까지) 화면에서 읽은 부드러운 높이로 서서히 넘어가요. 그래서
머리카락, 모자, 잎의 그림자가 가이드의 각진 모서리가 아니라 자연스럽게 나와요. 바닥에 닿는 부분(가이드의
아래 12cm, 즉 신발이나 화분 바닥)에는 가이드의 3D 그림자를 더해요. 그래서 그림자가 실제처럼 빛 반대쪽에서만 물체에 붙고, 앞쪽으로는 생기지
않아요. 포즈 잡은 인물과 `loose` 물건은 이 방식을 쓰고, 단단한 소품은 3D 그림자를, 걷는 캐릭터는 3D 몸의 그림자를(위)
써요. `"shadow": "drawn" | "guide"`로 직접 고를 수도 있어요.

</details>

<details><summary>블록 그림자와 그림 그림자 비교</summary>

![블록 그림자와 그림 그림자 비교](../../../docs/shadows.png)

</details>

**걷는 캐릭터의 그림자는 빛이 떨어지는 대로예요** (0.20부터): 자세를 잡은 3D 몸을 해의 원반 16방향과 하늘 48방향으로 땅에 눌러 찍고, 방향마다 가린
만큼을 더해요. [소품의 구운 그림자](pixel-art.md#light-shadow-wind)와 같은 계산이에요. 그래서 발이 닿은 곳과 몸 아래는 진하고 먼 가장자리는 옅으며,
프레임마다 자세에 따라 달라져요. 그림자 띠는 character.json의 `shadow_alpha`(0.56)로 표시하고, 픽셀 세트는 다섯 단계로 나와요.
사양에 `"shadow": "flat"`을 넣으면 이전의 한 가지 농도 그림자가 나와요.

<details><summary>우비소녀가 걷고, 달리고, 뛰는 모습과 그림자</summary>

![우비소녀가 걷고, 달리고, 뛰는 모습과 그림자 - 왼쪽은 이전: 한 가지 농도의 또렷한 모양, 오른쪽은 지금: 발밑은 진하고 가장자리는 부드럽고 옅음](../../../docs/character-shadow.png)

</details>

## 카메라

2:1 아이소메트릭(기본, 30° 내려다봄), 정 아이소메트릭, 3/4 탑다운, 정면, 또는 `{"pitch": 40, "yaw": 30}`처럼 원하는 각도 - [표](../../../docs/guide/ko/props.md#카메라) (영어).
