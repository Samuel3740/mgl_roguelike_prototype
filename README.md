<div align="center">

# MGL Roguelike

어두운 고블린 소굴을 탐색하고 1인칭 턴제로 싸우는 2.5D 로그라이크 프로토타입

### [⬇ 게임 내려받기 (Windows)](https://github.com/Samuel3740/mgl_roguelike_prototype/releases/latest/download/MGL-Roguelike-Setup.exe)

[모든 버전](https://github.com/Samuel3740/mgl_roguelike_prototype/releases) · [사진과 영상으로 보기](https://samuel3740.github.io/mgl_roguelike_proto_review/)

<img src="images/play.webp" width="800" alt="쫓아온 고블린에게 기습당해 1인칭 전투로 넘어가는 장면">

</div>

> **설치할 때:** "Windows의 PC 보호" 창이 뜨면 **추가 정보 → 실행**을 누르세요. 서명하지 않은 프로그램이라 나오는 안내입니다.<br>
> **지울 때:** Windows 설정의 **앱** 목록에서 `MGL Roguelike`를 제거하세요.

## 어떤 게임인가요

전사 한 명으로 고블린 소굴에 들어가 최종보스를 쓰러뜨리는 게임입니다. 죽으면 맵이 새로 섞이고 처음부터 다시 시작합니다. 착용했던 장비가 부서지지 않았다면, 쓰러진 자리에서 되찾을 수 있습니다.

| 탐색 | 1.5층 |
| --- | --- |
| <img src="images/map.webp" width="420" alt="고블린이 돌아다니는 맵"> | <img src="images/stairs.webp" width="420" alt="계단을 올라 1.5층을 걷는 장면"> |
| 20가지 맵 중 7~9개가 매번 다르게 이어집니다. 고블린은 돌아다니고, 일부는 쫓아옵니다. | 어떤 맵에는 계단으로 오르는 1.5층이 있고, 맵마다 모양이 다릅니다. 올라가야 위에 무엇이 있는지 보입니다. |

| 함정 | 매복 |
| --- | --- |
| <img src="images/trap-clip.webp" width="420" alt="함정을 밟아 3초 동안 묶이는 장면"> | <img src="images/ambush.webp" width="420" alt="숨어 있던 고블린 도적의 매복"> |
| 밟으면 다치고 3초 동안 묶입니다. 그 사이에도 고블린은 다가옵니다. | 걷다 보면 숨어 있던 고블린이 덮쳐 옵니다. |

## 전투

몬스터에 닿으면 1인칭 턴제 전투가 시작됩니다. 멈춰 있는 상대에게 먼저 다가간 쪽이 기습합니다. 빗나갈 위험을 안고 약점을 노려 정해진 횟수만큼 맞히면, 적이 **브레이크**되어 쉬고 큰 피해를 받습니다.

| 브레이크 | 두 배의 피해 |
| --- | --- |
| <img src="images/battle-break.webp" width="420" alt="홉 고블린을 브레이크하는 장면"> | <img src="images/battle-double.webp" width="420" alt="브레이크된 최종보스에게 강공격으로 72 피해"> |

### 보스

중간보스는 둘 중 하나가 나옵니다. 맵에 남은 흔적에서 보스의 버릇을 미리 알아낼 수 있습니다.

| 홉 고블린 | 고블린 라이더 | 낙오된 고블린 검사 |
| --- | --- | --- |
| <img src="images/battle-hobgoblin.webp" width="280" alt="중간보스 홉 고블린"> | <img src="images/battle-rider.webp" width="280" alt="중간보스 고블린 라이더"> | <img src="images/battle-final-boss.webp" width="280" alt="최종보스 낙오된 고블린 검사"> |
| 중간보스. 크게 휘두르고 지쳐서 쉽니다. | 중간보스. 활과 칼을 번갈아 씁니다. | 최종보스. 멈춘 다음의 일격이 위험합니다. |

## 가방과 장비

| 자리를 만들어 넣는 가방 | 쓰러진 자리에 남은 장비 |
| --- | --- |
| <img src="images/bag.webp" width="420" alt="상자의 검을 가방으로 끌어 넣는 장면"> | <img src="images/corpse.webp" width="420" alt="지난 회차에 쓰러진 자리의 검과 방패"> |
| 가방은 8칸뿐입니다. 검은 세로 4칸, 방패는 2×2칸이라 무엇을 들고 갈지 골라야 합니다. | 지난 회차에 착용했던 장비를 되찾습니다. 되찾은 장비는 다음에 죽으면 부서집니다. |

## 조작

| 키 | 동작 |
| --- | --- |
| 방향키 또는 WASD | 이동 |
| E | 살펴보기, 줍기 |
| B | 가방 |
| 1~5 또는 마우스 | 전투 행동 고르기 |
| Enter, Space 또는 클릭 | 넘기기 |
| 마우스로 끌기 | 가방의 물건 옮기기 |
