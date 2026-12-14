<div align="center">

<img src="assets/logo.webp" width="250" alt="온탑 로고" />

# 온탑 · OnTop

**친구가 앉은 돌탁자가 게임방이 되는 3D 멀티플레이 공원**

🏆 **삼성 청년 SW · AI 아카데미(SSAFY) 15기 자율 프로젝트 우수상**<br>
2026.10 – 2026.11　·　6인 팀 밀레니엄 베이비 (B105)

**누적 가입자 461명**　·　정식 오픈 첫날 활성 이용자 **216명**　·　최대 동시 접속자 **약 80명**

[서비스 소개](#서비스-소개) · [서비스 화면](#서비스-화면) · [기술 스택](#기술-스택) · [시스템 아키텍처](#시스템-아키텍처) · [팀 구성](#팀-구성) · [개인 기여](#개인-기여) · [문제 해결](#문제-해결) · [실행과 검증](#실행과-검증)

</div>

[**최상진의 담당 업무**](#개인-기여)　[게임 매크로 탐지](#게임-매크로-탐지) · [붕어빵 미니게임](#붕어빵-미니게임) · 공원·VR · [첫 이동 응답 146 ms → 55 ms](#문제-해결)

## 서비스 소개

**공원에서 오목을 두는 친구를 발견하면 어떻게 할까요?** 온탑에서는 빈자리에 앉아 한 판 두거나, 옆에서 구경하며 바둑판에 다음 수를 짚어 줄 수 있습니다. 탑골공원에서 사람들이 한 판의 대국을 둘러싸고 어울리는 모습을 PC와 VR 브라우저에 옮겼습니다.

| 공원에서 만나기 | 함께 게임하기 | 공원으로 돌아오기 |
| --- | --- | --- |
| 광장을 걸으며 채팅하고 망원경으로 친구를 찾습니다. | 돌탁자에서 오목과 원카드를 즐기고, 꼬치왕에서는 둘이서 가게를 운영합니다. | 경기에서 번 엽전으로 의상을 사고 옷장에서 캐릭터를 꾸밉니다. |

> **운영 중 접수한 의견 45건**　점프맵에서 움직이는 발판 위의 캐릭터가 떨린다는 제보를 받고, [발판과 캐릭터의 위치를 같은 서버 시각에 맞춰 계산](frontend/src/features/jumpmap/renewalMotion.ts)하도록 바꿨습니다.

<details>
<summary><strong>운영 지표의 집계 기간과 채널 설정</strong></summary>

- **가입과 활동**　461명은 프로젝트 누적 가입자입니다. 첫날 활성 이용자는 정식 오픈 당일에 활동한 이용자 수입니다.
- **공원 입장과 게임 참여**　1차 배포일은 11월 3일입니다. 입장·참여 통계는 10월 29일부터 11월 18일 13:39(한국 시간)까지의 기록을 집계했습니다. 이 기간에 공원에 입장한 고유 계정은 **428개**, 테이블 게임이나 미니게임에 참여한 고유 계정은 **315개**였습니다.
- **채널 운영**　최종 발표 당시 채널 정원은 30명이었고, 열린 채널마다 28명 이상이 접속하면 예비 채널을 열었습니다. 최대 동시 접속자 약 80명은 팀이 발표한 서비스 전체 수치입니다. [저장소의 설정 예시](infra/app/prod.app.env.example#L63-L68)는 채널당 20명, 예비 채널 생성 기준 18명, 최대 2개입니다. 이 값은 환경 변수로 조정합니다.

</details>

## 서비스 화면

### 광장에서 만나 테이블에 앉기까지

| ① 광장 · 친구와 인사하기 | ② 돌탁자 · 오목 대국 준비 |
| :---: | :---: |
| [<img width="420" src="assets/readme/plaza.png" alt="공원 광장에서 두 캐릭터가 채팅으로 인사하는 모습" />](assets/readme/plaza.png) | [<img width="420" src="assets/readme/table.png" alt="돌탁자 양쪽에 앉아 오목을 준비하는 두 플레이어" />](assets/readme/table.png) |
| **③ 관전 · 함께 다음 수 읽기** | **④ 점프맵 · 구름 발판 오르기** |
| [<img width="420" src="assets/readme/spectate.png" alt="경기 중인 오목판과 관전자 채팅" />](assets/readme/spectate.png) | [<img width="420" src="assets/readme/jump.png" alt="구름 발판이 이어지는 점프맵" />](assets/readme/jump.png) |

### VR로 공원을 둘러보고 꼬치왕에 입장하기

| 헤드셋으로 바라본 공원 | 꼬치왕 역할 선택과 주방 입장 |
| :---: | :---: |
| [<img width="330" src="assets/park-vr.gif" alt="VR로 공원을 둘러보는 시점" />](assets/park-vr.gif) | [<img width="330" src="assets/kitchen-vr.gif" alt="협동 꼬치왕에서 역할을 선택하고 주방에 들어가는 장면" />](assets/kitchen-vr.gif) |

<details>
<summary><strong>붕어빵 조리대와 꼬치왕의 두 역할 보기</strong></summary>

<table>
<tr>
<td width="53%" align="center"><a href="assets/readme/bungeoppang.png"><img src="assets/readme/bungeoppang.png" width="410" alt="2분 타이머와 여섯 개의 붕어빵 틀, 반죽과 네 가지 소가 놓인 조리대" /></a></td>
<td valign="middle">
<strong>붕어빵 · 여섯 개의 틀로 2분 동안 주문 받기</strong>
<p>손님이 주문한 팥·슈크림·피자·초코 붕어빵을 굽습니다. 틀마다 반죽을 붓고 소를 넣은 뒤 알맞게 익었을 때 뒤집습니다.</p>
완성된 빵을 모아 손님에게 건넵니다. 늦게 온 손님부터 계속 챙기면 먼저 온 손님이 불만을 표시하고 점수가 깎입니다.
</td>
</tr>
</table>

**꼬치왕 · 한 가게, 두 사람의 시점**

서빙 담당이 주문을 받으면 주방에 주문표가 뜹니다. 요리사가 재료를 순서대로 꽂아 구우면 서빙 담당이 완성된 꼬치를 손님에게 전달하고 자리를 정리합니다. **같은 주문**이 두 화면을 이어 줍니다.

| 요리사 · 주방에서 보는 주문표와 조리대 | 서빙 담당 · 홀에서 보는 손님과 테이블 |
| :---: | :---: |
| [<img width="420" src="frontend/src/features/skewer/coop/art/chef-vr-current-v2.webp" alt="꼬치왕 요리사의 VR 주방과 재료" />](frontend/src/features/skewer/coop/art/chef-vr-current-v2.webp) | [<img width="420" src="frontend/src/features/skewer/coop/art/service-hall-current-v2.webp" alt="서빙 담당이 보는 식당 홀과 손님" />](frontend/src/features/skewer/coop/art/service-hall-current-v2.webp) |

</details>

## 기술 스택

| 영역 | 주요 기술 | 사용한 곳 |
| --- | --- | --- |
| 웹 클라이언트 | <img src="assets/readme/react.png" height="22" alt="React" /> <img src="assets/readme/typescript.png" height="22" alt="TypeScript" /> | 공원 UI, 테이블 상호작용, 경기 상태 표시 |
| 3D · VR | <img src="assets/readme/threejs.png" height="22" alt="Three.js" /> <img src="assets/readme/blender.png" height="22" alt="Blender" /> | React Three Fiber로 장면 구성, WebXR 입력 처리, GLB 모델 제작과 애니메이션 |
| 게임 서버 | <img src="assets/readme/java.png" height="22" alt="Java 21" /> <img src="assets/readme/spring.png" height="22" alt="Spring Boot 3.5" /> | REST API, WebSocket 통신, 경기 진행과 승패 판정 |
| 데이터 | <img src="assets/readme/mysql.png" height="22" alt="MySQL 8.4" /> | 경기 결과, 지갑과 엽전 거래 내역 저장 |
| 배포 · 운영 | <img src="assets/readme/vercel.png" height="22" alt="Vercel" /> <img src="assets/readme/nginx.png" height="22" alt="Nginx" /> <img src="assets/readme/docker.png" height="22" alt="Docker" /> <img src="assets/readme/jenkins.png" height="22" alt="Jenkins" /> | 웹 배포, 요청 라우팅, 서버 빌드와 배포 자동화 |

## 시스템 아키텍처

[![Vercel과 S3·CloudFront에서 웹과 모델을 받은 PC·VR 브라우저가 Nginx를 통해 Spring Boot에 연결되고, 앱 서버는 WireGuard로 별도 MySQL 서버에 접근합니다.](assets/readme/architecture.png)](assets/readme/architecture.png)

**한 판의 오목이 끝나기까지**

1. **공원 입장** — 브라우저가 웹 앱과 3D 모델을 불러옵니다. 서버는 입장 시 정원을 다시 확인하고, 설정된 채널 수 한도 안에서 미리 [새 채널을 엽니다](docs/dynamic-channels.md).
2. **참가와 관전** — 이동과 착석, 착수 결과를 WebSocket으로 공유합니다. 관전자는 돌을 놓는 대신 [위치 표시와 채팅](frontend/src/game/omok/spectatorEvents.ts)으로 다음 수를 제안합니다.
3. **경기 종료** — 서버가 승패를 판정하고 경기 결과와 엽전 거래를 MySQL에 기록합니다. 팀은 [행동 로그](docs/behavior-log.md)를 따로 수집해 [이용 흐름을 분석](analytics/README.md)했습니다.

[앱 서버 구성](infra/app/README.md) · [운영 DB 구성](infra/prod-db/README.md) · [빌드와 배포](infra/ci/README.md)

## 팀 구성

| 팀원 | 역할 | 주요 담당 업무 |
| --- | --- | --- |
| 임건애 | 팀장 · Infra | 개발·운영 환경 구축, 채널 운영, 배포 검증과 복구 |
| 박재욱 | PM | 미니게임 규칙과 보상 기획, 타격 타이밍 분석, 공원 길 안내와 게임 검증 |
| **최상진** | **FE · 서버 구현 병행** | **공원·VR 조작, 렌더링 최적화, 두더지 매크로 탐지, 붕어빵과 꼬치왕 구현** |
| 장대산 | BE | 게임 엔진과 실시간 액션·정산 연결, 공원 이동 충돌 처리, 공지와 NPC 판단 로직 |
| 장미지 | BE | 게임 엔진, 참가비와 지갑 정산, 랭킹과 추첨 |
| 이경호 | Data | 행동 로그 수집과 분석, 공용 캐릭터 몸체, 옷장과 의상 |

## 개인 기여

**최상진 · 프런트엔드 담당**　공원과 VR 조작을 구현하고, 서버에서는 팀의 공통 게임 엔진과 지갑에 개별 게임의 종료·정산 처리를 연결했습니다. 운영 중에는 두더지 게임의 매크로 의심 기록을 수집하고 검토하는 기능을 맡았습니다.

### 게임 매크로 탐지

**빠른 플레이와 자동 입력을 어떻게 구분할까?** 붕어빵 최고점이 갑자기 오르자 팀은 [빵을 뒤집는 데 걸린 시간](analytics/queries/39_bungeoppang_reaction.sql)을 분석했습니다. 두더지 게임에서는 판마다 표적 출현 순서를 재현했고, 검토한 세 판 모두 가능한 최고점과 일치했습니다.

저는 **일반·스피드 두더지**에서 운영자가 점수와 함께 타격 시점과 반복 패턴을 확인할 수 있도록 했습니다.

| 단계 | 직접 구현한 내용 |
| --- | --- |
| [타격 기록 수집](frontend/src/features/arcade/moleObservations.ts) | 타격을 묶어 전송하고 [서버에서 판과 회원을 대조](backend/src/main/java/com/ssafy/ontop/minigame/telemetry/MoleAuditService.java)했습니다. 기록 전송에 실패해도 게임 진행과 점수 정산은 이어집니다. |
| [판별 기준 보완](backend/src/main/java/com/ssafy/ontop/minigame/telemetry/MoleTimingSignals.java) | 화면에 보이지 않는 표적을 친 기록을 남겼습니다. 팀의 분석 규칙에 여러 구간에서 반복되는 짧은 반응과 스피드 모드에서 빠르고 정확한 타격이 이어지는 패턴을 추가했습니다. |
| [관리자 화면](frontend/src/features/admin/MoleReviewPanel.tsx) | 최근 30일간의 신호를 회원별로 모았습니다. 운영자가 닉네임으로 검색해 [해당 판의 타격 기록](frontend/src/features/admin/AdminMacroAnalysisPage.tsx)을 시간순으로 확인할 수 있습니다. |

탐지 신호만으로 이용자를 자동 제재하지 않습니다. [두더지 일별 통계](analytics/scripts/mole_review.py)에서는 운영자가 확정한 함정 표적 기록의 게임·판·회원이 서버 로그 및 정산 기록과 모두 일치할 때만 해당 회원을 집계에서 제외했습니다.

<details>
<summary><strong>매크로 분석 관리자 화면과 검증 범위 보기</strong></summary>

[![테스트 회원의 최근 의심 판, 함정 표적 기록과 타이밍 근거를 보여 주는 두더지 관리자 화면](assets/readme/mole-review.jpg)](assets/readme/mole-review.jpg)

테스트 데이터로 회원 검색부터 의심 판 상세 조회까지 확인했습니다. 운영 환경에서 숙련자의 플레이를 얼마나 자주 잘못 표시하는지는 추가 검증 과제입니다.

[운영 검토 기준](docs/mole-audit.md) · [관리자 화면 테스트](frontend/tests/e2e/admin-mole-audit.spec.ts) · [판별 규칙 테스트](backend/src/test/java/com/ssafy/ontop/minigame/telemetry/MoleTimingSignalsTests.java) · [집계 제외 테스트](analytics/scripts/test_mole_review.py)

</details>

### 공원과 VR 조작

- **참가와 관전**　정문과 시설의 배치를 조정하고 공원 지형과 서버의 이동 경계를 맞췄습니다. [테이블 상태에 따라](frontend/src/features/tableLobby/tableInteraction.ts) 참가와 관전을 구분하고, 캐릭터가 의자에 앉은 뒤 게임 선택 화면을 열도록 순서를 정했습니다.
- **이동과 회전**　[왼쪽 스틱 입력](frontend/src/features/parkXR/movement.ts)을 시선 기준으로 변환해 PC와 같은 이동 요청을 보냅니다. 스냅 회전 모드에서는 스틱을 중앙으로 되돌려야 다음 회전이 가능하도록 했습니다. [점프와 착지](frontend/src/features/jumpmap/xrFeedback.ts)는 진동으로 구분했습니다.
- **앉아서 하는 VR**　[처음 측정한 머리 높이](frontend/src/features/parkXR/comfort.ts#L53-L61)와 목표 눈높이의 차이만큼 시점을 보정했습니다. 예를 들어 앉은 상태의 헤드셋 높이가 1.0 m이면 0.65 m를 더하고, 이후 고개를 20 cm 숙이면 화면 속 눈높이도 1.65 m에서 1.45 m로 낮아집니다. [자세 보정 테스트](frontend/tests/unit/xrComfort.test.ts)

### 붕어빵 미니게임

[6칸 조리대와 주문 화면](frontend/src/features/bungeoppang/BungeoppangHudV5.tsx)을 구현하고 재료 선택부터 굽기, 손님에게 전달하기, 결과 확인까지 [게임 상태와 서버 API](frontend/src/features/bungeoppang/store.ts)를 연결했습니다.

- **대기 순서와 감점**　예를 들어 첫 번째 손님보다 네 번째 손님에게 먼저 붕어빵을 주면 5점을 차감합니다. 첫 번째 손님이 계속 기다리더라도 같은 주문으로 다시 감점하지 않습니다. [화면](frontend/src/features/bungeoppang/rulesV5.ts#L86-L93)과 [서버](backend/src/main/java/com/ssafy/ontop/minigame/service/BungeoppangV5Rules.java#L132-L143)에서 같은 기준으로 도착 순서를 계산하고, 이미 감점한 주문 ID를 기록했습니다. [중복 감점 테스트](frontend/tests/unit/bungeoppangV5.test.ts#L29-L44)
- **종료 직전의 주문**　PC 시계가 서버와 다르면 화면에 시간이 남아도 주문 전달이 거절될 수 있었습니다. [서버 시각에 요청 왕복 시간의 절반을 더해](frontend/src/features/bungeoppang/serverTime.ts#L25-L29) 응답을 받은 시각을 추정하고, 카운트다운과 조리 기록에 같은 시간 기준을 적용했습니다.
- **결과 화면 복구**　게임 종료 응답을 받지 못하면 [서버에 확정된 결과를 다시 조회](frontend/src/features/bungeoppang/serviceV5.ts#L171-L183)합니다. [이전 버전의 개발 서버 검증](frontend/docs/BUNGEOPPANG_V4_DEV_VERIFICATION.md)에서는 종료 직전 주문을 전달한 뒤 응답을 끊어도 결과 화면과 지갑 잔액이 일치했고, 같은 완료 요청을 동시에 **3건** 다시 보내도 **추가 지급은 0냥**이었습니다.

### 협동 게임과 보상 정산

꼬치왕에서 요리사와 서빙 담당이 같은 주문을 보도록 [서버에서 주문 접수·조리·전달 상태](backend/src/main/java/com/ssafy/ontop/game/skewer/coop/domain/SkewerCoopMatch.java)를 관리했습니다. 경기 종료 후 두 사람의 보상을 한 번씩만 지급하도록 [정산과 재시도](#문제-해결)를 구현했습니다.

<details>
<summary><strong>추가 기여 · 캐릭터 모델링, 보드게임 판정, 소리함과 NPC</strong></summary>

| 담당 영역 | 구현 내용 | 관련 코드 |
| --- | --- | --- |
| 꼬치왕 손님 | Blender로 **손님 8종**을 제작했습니다. 각 모델을 머리·몸통과 좌우 팔·손·다리·신발 등 10개 부위로 나누고 입장·착석·퇴장 동작에 맞췄습니다. | [제작 스크립트](frontend/scripts/skewer/build-guests.py) · [관절 연결](frontend/src/features/skewer/serviceHall/rendering/BlenderGuests.ts) |
| 요리사와 서빙 캐릭터 | Tripo로 제작한 GLB 모델을 적용하고, 서빙 담당이 걷고 음식을 운반하고 테이블을 닦을 때 팔과 다리의 움직임을 달리했습니다. | [서빙 동작](frontend/src/features/skewer/serviceHall/rendering/SculptedServer.ts) |
| 보드게임 판정 | 길목 한 수의 2인·4인 규칙과 흑백수사의 숫자 추리 로직을 구현하고, 기권으로 끝난 경기의 정산 오류를 수정했습니다. | [코리도](backend/src/main/java/com/ssafy/ontop/game/quoridor/domain/QuoridorMatch.java) · [흑백수사](backend/src/main/java/com/ssafy/ontop/game/davinci/service/DavinciEngine.java) |

- **소리함과 한순경 NPC**　[의견 작성 중](frontend/src/features/feedback/FeedbackPanel.tsx)에는 캐릭터 이동을 막고 한글 조합을 처리했습니다. 팀의 AI 판단 로직에서 게임에 대한 불평과 다른 이용자를 향한 공격을 구분하도록 [경고 기준과 테스트](backend/src/test/java/com/ssafy/ontop/ai/PoliceAdvisoryPolicyTests.java)를 보완했습니다.

</details>

## 문제 해결

### 1. 공원은 보이는데 첫걸음이 늦어지는 문제

공원이 보인 직후 이동 키를 누르면 화면이 멈칫했습니다. CPU 실행 기록을 확인하니 **표지판 8개의 모양과 글자 텍스처를 한꺼번에 만드는 데 약 280 ms**가 걸렸고, 첫 이동에 필요한 일부 셰이더도 이때 처음 준비됐습니다.

입구에서 **20 m 이내의 [표지판](frontend/park-renewal-preview/DirectionSigns.tsx)**을 먼저 만들고 [먼 시설](frontend/park-renewal-preview/live/FacilityOnApproach.tsx)은 가까이 갈 때 생성했습니다. 첫 이동에 필요한 [재질의 셰이더](frontend/src/world/entryProgramProbes.ts)만 골라 공원을 표시하기 전에 준비했습니다.

| 첫 진입 시 측정 항목 | 변경 전 | 변경 후 |
| --- | ---: | ---: |
| **이동 키 입력 → 첫 이동 렌더링** | **146 ms** | **55 ms** |
| 입장 후 3초간 프레임 간격의 95백분위수 | 200.5 ms | 65.6 ms |
| 입장 후 3초간 프레임 간격이 100 ms를 넘은 횟수 | 7회 | 1회 |
| 채널 입장 요청 → 공원 표시 | 2.185초 | 3.160초 |
| 채널 입장 요청 → 첫 이동 렌더링 | 2.821초 | 3.405초 |

**키 입력 후 반응 시간은 약 62% 줄었고, 공원 첫 표시는 약 1초 늦어졌습니다.** 준비 작업 일부를 입장 단계로 옮긴 결과입니다. 다음 개선 과제는 첫 조작의 응답성을 유지하면서 입장 대기 시간을 줄이는 것입니다.

<details>
<summary>측정 조건과 지표 정의</summary>

프로젝트 당시 Chrome 1440×900, DPR 1, Intel Arc 환경에서 실제 맵과 정적 파일, 모의 API와 WebSocket을 사용했습니다. HTTP 캐시를 끄고 버전별로 새 브라우저에서 3회 측정한 중앙값입니다. 프레임 간격은 회차별 95백분위수의 중앙값입니다.

이동 키를 누른 뒤 캐릭터가 수평으로 1 cm 이상 이동한 첫 렌더링이 끝날 때까지를 응답 시간으로 잡았습니다. 실제 인증·DB·외부 네트워크 지연은 포함하지 않았습니다.

[측정 기록과 변경 내역](docs/integration/park-entry-frame-budget-20261122.md) · [셰이더 준비 테스트](frontend/tests/unit/entryProgramProbes.test.ts)

</details>

### 2. 꼬치왕 정산을 다시 시도해도 두 사람에게 한 번씩만 지급하기

경기 진행 중 저장 작업이 지연되면 다른 플레이어의 조작 처리까지 늦어질 수 있습니다. 반대로 결과를 메모리에만 두면 서버 재시작 시 정산 대상을 잃을 수 있습니다.

- **경기 진행과 저장 분리**　[게임 엔진](backend/src/main/java/com/ssafy/ontop/game/skewer/coop/service/SkewerCoopEngine.java)은 종료 결과를 큐에 넣고 별도 작업자가 [디스크에 정산 기록](backend/src/main/java/com/ssafy/ontop/game/skewer/coop/repository/SkewerCoopResultJournal.java)을 남깁니다. 서버가 재시작되면 디스크에 기록된 미정산 경기를 다시 불러옵니다.
- **재시도와 중복 방지**　[정산 서비스](backend/src/main/java/com/ssafy/ontop/game/skewer/coop/service/SkewerCoopSettlementService.java)는 정산 실패 후 5초가 지나면 재시도합니다. [DB 저장 단계](backend/src/main/java/com/ssafy/ontop/game/skewer/coop/repository/JdbcSkewerCoopResultStore.java#L80-L115)에서는 경기 ID와 결과 해시를 확인하고 지급 내역이 없으면 두 건을 한 트랜잭션으로 처리합니다. 이미 두 건이면 건너뛰고, 한 건만 있으면 불일치로 처리합니다.

[재시작 복구 테스트](backend/src/test/java/com/ssafy/ontop/game/skewer/SkewerCoopResultJournalTests.java) · [정산 저장 테스트](backend/src/test/java/com/ssafy/ontop/game/skewer/JdbcSkewerCoopResultStoreTests.java)

<details>
<summary><strong>3. 흑백수사에서 마지막 상대가 기권하면 보상이 누락되는 문제</strong></summary>

마지막 상대가 기권하면 화면에는 승자가 표시됐지만 정산 검증에서 거절되는 경우가 있었습니다. 경기 종료와 기권 시각을 따로 읽으면서 **기권 시각이 경기 종료 시각보다 늦게** 기록될 수 있었습니다.

[기권 처리 시각을 한 번만 읽어](backend/src/main/java/com/ssafy/ontop/game/davinci/service/DavinciEngine.java#L150-L157) 두 기록에 함께 사용했습니다. [2~4인 경기 회귀 테스트](backend/src/test/java/com/ssafy/ontop/game/result/persistence/DavinciForfeitSettlementTests.java)에서는 기권 요청이 반복돼도 정산이 한 번만 이뤄지고 참가비로 묶인 금액이 모두 해제되는지 확인합니다.

> **4인 경기 테스트**　각자 100엽전에서 참가비 5엽전을 걸고 세 명이 기권하면, 승자는 **115엽전**, 기권자는 각각 **95엽전**을 보유해야 합니다. 네 사람의 잔액 합계는 경기 전과 같은 **400엽전**입니다.

</details>

## 실행과 검증

[포팅 매뉴얼](exec/포팅_매뉴얼.md) · [시연 시나리오](exec/시연_시나리오.md) · [프런트엔드 환경](frontend/package.json)

<details>
<summary>개발용 공원 실행과 관련 테스트 명령어</summary>

저장소 루트에서 각 명령을 시작합니다. 프런트엔드는 Node.js 24와 pnpm 11.25.0, 서버는 Java 21을 사용합니다. 서버와 외부 서비스 설정은 포팅 매뉴얼을 참고해 주세요.

**개발용 공원**

```sh
cd frontend
pnpm install --frozen-lockfile
pnpm dev:park
```

**공원 진입·VR 조작·테이블·붕어빵·꼬치왕·두더지 테스트**

```sh
cd frontend
pnpm exec vitest run entryProgramProbes parkEntryScheduling parkXRMovement xrComfort jumpmapXR skewerXREntry skewerCoopResult skewerCharacterLoading omokSpectatorEvents publicTableSeat bungeoppang mole --maxWorkers=3
```

**두더지 운영자 검토 결과와 집계 제외 조건 테스트**

```sh
cd analytics/scripts
python -m unittest test_mole_review
```

**기권 정산·꼬치왕 기록 복구·두더지 타이밍 테스트**

```sh
cd backend
./gradlew test --tests "*DavinciForfeitSettlementTests" --tests "*SkewerCoopResultJournalTests" --tests "*MoleTimingSignalsTests"
```

</details>
