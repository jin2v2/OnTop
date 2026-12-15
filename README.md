<div align="center">

<img src="assets/logo.webp" width="210" alt="온탑 로고" />

# 온탑 · OnTop

**친구가 앉은 돌탁자가 게임방이 되는 3D 멀티플레이 공원**

🏆 **삼성 청년 SW · AI 아카데미(SSAFY) 15기 자율 프로젝트 우수상**<br>
2026.10 – 2026.11　·　6인 팀 밀레니엄 베이비 (B105)

| 누적 가입자 | 오픈 첫날 활성 이용자 | 평일 평균 DAU | 최대 동시 접속자 |
| :---: | :---: | :---: | :---: |
| **461명** | **216명** | **102명** | **68명** |

<sub>2026.11.20 오전 기준 · <a href="https://github.com/rudgh8182-oss/Ontop/blob/df2eca9070f29bea69531620065e0cc9c73994ef/README.md#L41-L43">팀원이 공개한 운영 DB 집계</a> · 사전 테스트 가입자와 팀 테스트 계정 포함</sub>

[**최상진의 역할**](#개인-기여)　프론트엔드 · 백엔드 · 데이터 처리

[서비스 소개](#서비스-소개) · [문제 해결](#문제-해결) · [시스템 아키텍처](#시스템-아키텍처) · [기술 스택](#기술-스택) · [팀 구성](#팀-구성) · [회고](#회고와-개선-방향) · [실행과 검증](#실행과-검증)

</div>

## 서비스 소개

친구가 공원에서 오목을 두고 있다면 빈자리에 앉아 한 판 겨루거나, 옆에서 구경하며 바둑판에 다음 수를 짚어 줄 수 있습니다. 광장에서는 친구와 함께 꼬치 가게를 운영하거나 혼자 미니게임을 즐길 수 있습니다.

**공원 입장 → 게임 참여 → 엽전 획득 → 캐릭터 꾸미기**

### 서비스 화면

| ① 광장 · 친구와 인사하기 | ② 돌탁자 · 오목 대국 준비 |
| :---: | :---: |
| [<img width="420" src="assets/readme/plaza.png" alt="공원 광장에서 두 캐릭터가 채팅으로 인사하는 모습" />](assets/readme/plaza.png) | [<img width="420" src="assets/readme/table.png" alt="돌탁자 양쪽에 앉아 오목을 준비하는 두 플레이어" />](assets/readme/table.png) |
| **③ 관전 · 함께 다음 수 읽기** | **④ 점프맵 · 구름 발판 오르기** |
| [<img width="420" src="assets/readme/spectate.png" alt="경기 중인 오목판과 관전자 채팅" />](assets/readme/spectate.png) | [<img width="420" src="assets/readme/jump.png" alt="구름 발판이 이어지는 점프맵" />](assets/readme/jump.png) |

<details>
<summary><strong>VR 공원과 미니게임 화면 보기 · 붕어빵, 꼬치왕</strong></summary>

| 헤드셋으로 바라본 공원 | 꼬치왕 역할 선택과 주방 입장 |
| :---: | :---: |
| [<img width="330" src="assets/park-vr.gif" alt="VR로 공원을 둘러보는 시점" />](assets/park-vr.gif) | [<img width="330" src="assets/kitchen-vr.gif" alt="협동 꼬치왕에서 역할을 선택하고 주방에 들어가는 장면" />](assets/kitchen-vr.gif) |

**붕어빵 조리대와 꼬치왕의 두 역할**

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

> **운영 중 접수한 의견 45건**　그중 점프맵에서 움직이는 발판 위의 캐릭터가 떨린다는 제보를 받고, [발판과 캐릭터의 위치를 같은 서버 시각에 맞춰 계산](frontend/src/features/jumpmap/renewalMotion.ts)하도록 바꿨습니다.

<details>
<summary><strong>운영 지표의 집계 기간과 채널 설정</strong></summary>

- **가입과 활동**　11월 3일 정식 오픈 당일 신규 가입자는 202명, 활동한 이용자는 216명이었습니다. 평일에는 하루 평균 102명이 활동했습니다.
- **공원 입장과 게임 참여**　입장·참여 통계는 10월 29일부터 11월 18일 13:39(한국 시간)까지의 기록을 집계했습니다. 이 기간에 공원에 입장한 고유 계정은 **428개**, 테이블 게임이나 미니게임에 참여한 고유 계정은 **315개**였습니다.
- **채널 운영**　최종 발표 당시 채널 정원은 30명이었고, 열린 채널마다 28명 이상이 접속하면 예비 채널을 열었습니다. [저장소의 설정 예시](infra/app/prod.app.env.example#L63-L68)는 채널당 20명, 예비 채널 생성 기준 18명, 최대 2개입니다. 이 값은 환경 변수로 조정합니다.

</details>

## 개인 기여

저는 공원에서 게임에 참여하고 보상을 받는 과정을 구현했습니다. 서비스 공개 후에는 두더지 게임에서 높은 점수가 어떻게 나왔는지 운영자가 확인할 수 있도록 타격 기록을 수집했습니다.

| 담당 영역 | 직접 구현한 기능 |
| --- | --- |
| [두더지 매크로 탐지](#두더지-매크로-탐지와-일별-통계-검증) | 타격 기록 수집, 의심 패턴 탐지, 운영자 검토 화면과 통계 검증 |
| [미니게임 보상 정산](#미니게임-보상-정산) | 일일 지급 한도 확인, 꼬치왕 협동 보상 지급과 재시도 처리 |
| [공원 이동과 렌더링](#공원-이동-동기화와-첫-화면-렌더링) | 공원·VR 조작, 이동 상태 전송, 첫 입력 지연 개선 |
| [붕어빵 미니게임](#붕어빵-미니게임) | 주문부터 조리, 점수 계산과 결과 화면 복구까지 구현 |

## 문제 해결

<a name="게임-매크로-탐지"></a>

### 두더지 매크로 탐지와 일별 통계 검증

**세 판 모두 최고점이라면 매크로일까요?** 팀이 두더지 출현 순서를 재현해 보니 검토한 세 판 모두 이론상 최고점과 일치했습니다. 점수만으로는 숙련된 플레이와 자동 입력을 구분하기 어려웠습니다. 그래서 표적이 나타난 뒤 **얼마나 빨리, 얼마나 정확하게 쳤는지**를 기록했습니다.

[![두더지 타격 로그 수집 → 반응 시간과 명중률로 의심 패턴 탐지 → 운영자 검토 → 확정 기록을 대조해 일별 통계에 반영](assets/readme/mole-audit.png)](assets/readme/mole-audit.png)

| 단계 | 구현한 기능 |
| --- | --- |
| [기록 수집](frontend/src/features/arcade/moleObservations.ts) | 일반·스피드 두더지의 타격 기록을 묶어 전송하고 [서버에서 판과 회원을 대조](backend/src/main/java/com/ssafy/ontop/minigame/telemetry/MoleAuditService.java)했습니다. |
| [패턴 탐지](backend/src/main/java/com/ssafy/ontop/minigame/telemetry/MoleTimingSignals.java) | 보이지 않는 함정 표적을 친 기록을 남겼습니다. 짧은 반응 시간이 여러 구간에서 반복되거나 스피드 모드에서 빠르고 정확한 타격이 이어지면 검토 대상으로 표시했습니다. |
| [운영자 검토](frontend/src/features/admin/MoleReviewPanel.tsx) | 최근 30일간의 의심 신호를 회원별로 모으고 [해당 판의 타격 내역](frontend/src/features/admin/AdminMacroAnalysisPage.tsx)을 시간순으로 보여 줬습니다. |

**통계 제외 기준**　의심 신호만으로 이용자를 제재하지 않습니다. 운영자가 확정한 함정 표적 기록의 **게임 종류·판 ID·회원 ID**가 서버 로그 및 정산 내역과 모두 일치할 때만 해당 회원을 [두더지 내부 일별 통계](analytics/scripts/mole_review.py)에서 제외했습니다.

<details>
<summary><strong>매크로 분석 화면과 판별 기준을 점검한 방법</strong></summary>

[![테스트 회원의 최근 의심 판, 함정 표적 기록과 타이밍 근거를 보여 주는 두더지 관리자 화면](assets/readme/mole-review.jpg)](assets/readme/mole-review.jpg)

**운영 기록으로 예비 검증**　위 화면은 테스트 계정 예시입니다. 실제 운영 중 [스피드 모드의 지속 고속 적중 기준](docs/mole-audit.md#L47-L50)을 의심 기록 1판과 비교 기록 6판으로 점검했습니다. 다음 날 키보드로 진행한 16판에서는 새 신호가 없었습니다. 입력 주체를 확인하지 못해 오탐률은 산출하지 않았습니다.

별도로 이경호 팀원은 붕어빵 최고점이 급상승했을 때 [빵을 뒤집기까지 걸린 시간](analytics/queries/39_bungeoppang_reaction.sql)도 분석했습니다.

[운영 검토 기준](docs/mole-audit.md) · [관리자 화면 테스트](frontend/tests/e2e/admin-mole-audit.spec.ts) · [판별 규칙 테스트](backend/src/test/java/com/ssafy/ontop/minigame/telemetry/MoleTimingSignalsTests.java) · [집계 제외 테스트](analytics/scripts/test_mole_review.py)

**운영자 조회가 겹칠 때의 집계 처리**

[서버](backend/src/main/java/com/ssafy/ontop/minigame/telemetry/MoleAuditService.java#L77-L98)는 같은 게임의 함정 표적 집계 결과를 인스턴스별로 **30초간** 재사용합니다. 동시에 요청해도 하나의 집계를 공유하며, 조회가 실패하면 [다음 요청에서 다시 조회](backend/src/test/java/com/ssafy/ontop/minigame/telemetry/MoleAuditServiceTests.java)합니다.

</details>

### 미니게임 보상 정산

점수는 엽전으로 바뀌어 지갑에 쌓입니다. 두더지와 틀린 그림 찾기 등 여러 게임이 하루 **1,000냥** 한도를 공유합니다. **5냥만 더 받을 수 있을 때 두 판의 정산 요청이 동시에 도착하면 어떻게 될까요?**

[정산 트랜잭션](backend/src/main/java/com/ssafy/ontop/game/spotdifference/SpotDifferenceRewards.java#L36-L58)에서 회원의 지갑을 먼저 잠그고, 판 ID로 기존 지급 내역을 확인했습니다. 새 보상은 남은 한도 안에서 지급하고 잔액과 원장을 함께 갱신합니다.

| MySQL 통합 테스트 조건 | 기대 결과 |
| --- | --- |
| 두더지로 995냥을 받은 뒤 틀린 그림 찾기 두 판에서 72냥과 108냥을 동시에 요청 | 두 판 합계 **5냥**만 지급하고, 지갑 잔액은 **1,000냥**, 추가 원장 기록은 **1건** |
| 같은 두 판의 정산을 다시 요청 | 각 판의 지급액은 그대로 유지되고 추가 지급은 **0냥** |

협동 게임 **꼬치왕**에서는 두 사람 중 한 명에게만 보상이 지급되는 상황도 막아야 했습니다. 경기 ID와 결과를 대조하고 두 사람의 보상을 한 트랜잭션으로 지급했습니다.

<details>
<summary><strong>지갑 원장 인덱스와 랭킹 캐시의 갱신 기준</strong></summary>

| 조회 대상 | 구현한 방식 | 기준을 정한 이유 |
| --- | --- | --- |
| [일일 보상 원장](backend/src/main/resources/db/migration/V134__add_wallet_transactions_daily_budget_index.sql) | MySQL에 `(wallet_id, created_at)` 복합 인덱스를 추가했습니다. | [지급액을 합산](backend/src/main/java/com/ssafy/ontop/minigame/service/MinigameRewardBudget.java#L15-L27)할 때 지갑을 먼저 특정하고 한국 시간 기준 하루 범위로 거래를 조회합니다. |
| [점프맵 랭킹](backend/src/main/java/com/ssafy/ontop/world/jumpmap/JumpmapRankingSnapshot.java) | 상위 50명과 회원별 순위를 최대 **2분**간 공유합니다. | 개인 최고 기록이 바뀌면 [저장 직후 캐시를 비워](backend/src/main/java/com/ssafy/ontop/world/jumpmap/JdbcJumpmapStore.java#L309-L313) 다음 조회에 새 순위를 반영합니다. |

[랭킹 테스트](backend/src/test/java/com/ssafy/ontop/world/jumpmap/JumpmapRankingSnapshotTests.java#L119-L148)에서는 최초 조회와 캐시 만료 직후에 각각 **32개 요청**을 동시에 보내고, 집계가 매번 **한 번씩만** 실행되는지 확인합니다.

[동시 요청·재시도 테스트](backend/src/test/java/com/ssafy/ontop/game/spotdifference/SpotDifferenceMySqlTests.java#L45-L68) · [게임별 합산 대상과 한국 날짜 경계 테스트](backend/src/test/java/com/ssafy/ontop/game/spotdifference/SpotDifferenceMySqlTests.java#L70-L118)

</details>

<details>
<summary><strong>꼬치왕 정산 복구와 흑백수사 기권 처리</strong></summary>

**꼬치왕 · 서버 재시작 후 미정산 경기 복구**

꼬치왕에서 요리사와 서빙 담당이 같은 주문을 보도록 [서버에서 주문 접수·조리·전달 상태](backend/src/main/java/com/ssafy/ontop/game/skewer/coop/domain/SkewerCoopMatch.java)를 관리했습니다.

경기 진행 중 저장 작업이 지연되면 다른 플레이어의 조작 처리까지 늦어질 수 있습니다. 반대로 결과를 메모리에만 두면 서버 재시작 시 정산 대상을 잃을 수 있습니다.

- **경기 진행과 저장 분리**　[게임 엔진](backend/src/main/java/com/ssafy/ontop/game/skewer/coop/service/SkewerCoopEngine.java)은 종료 결과를 큐에 넣고 별도 작업자가 [디스크에 정산 기록](backend/src/main/java/com/ssafy/ontop/game/skewer/coop/repository/SkewerCoopResultJournal.java)을 남깁니다. 서버가 재시작되면 디스크에 기록된 미정산 경기를 다시 불러옵니다.
- **재시도와 중복 방지**　[정산 서비스](backend/src/main/java/com/ssafy/ontop/game/skewer/coop/service/SkewerCoopSettlementService.java)는 정산 실패 후 5초가 지나면 재시도합니다. [DB 저장 단계](backend/src/main/java/com/ssafy/ontop/game/skewer/coop/repository/JdbcSkewerCoopResultStore.java#L80-L115)에서는 경기 ID와 결과 해시를 확인하고 지급 내역이 없으면 두 건을 한 트랜잭션으로 처리합니다. 이미 두 건이면 건너뛰고, 한 건만 있으면 불일치로 처리합니다.

[재시작 복구 테스트](backend/src/test/java/com/ssafy/ontop/game/skewer/SkewerCoopResultJournalTests.java) · [정산 저장 테스트](backend/src/test/java/com/ssafy/ontop/game/skewer/JdbcSkewerCoopResultStoreTests.java)

**흑백수사 · 마지막 상대가 기권하면 보상이 누락되는 문제**

마지막 상대가 기권하면 화면에는 승자가 표시됐지만 정산 검증에서 거절되는 경우가 있었습니다. 경기 종료와 기권 시각을 따로 읽으면서 **기권 시각이 경기 종료 시각보다 늦게** 기록될 수 있었습니다.

[기권 처리 시각을 한 번만 읽어](backend/src/main/java/com/ssafy/ontop/game/davinci/service/DavinciEngine.java#L150-L157) 두 기록에 함께 사용했습니다. [2~4인 경기 회귀 테스트](backend/src/test/java/com/ssafy/ontop/game/result/persistence/DavinciForfeitSettlementTests.java)에서는 기권 요청이 반복돼도 정산이 한 번만 이뤄지고 참가비로 묶인 금액이 모두 해제되는지 확인합니다.

> **4인 경기 테스트**　각자 100엽전에서 참가비 5엽전을 걸고 세 명이 기권하면, 승자는 **115엽전**, 기권자는 각각 **95엽전**을 보유해야 합니다. 네 사람의 잔액 합계는 경기 전과 같은 **400엽전**입니다.

</details>

<a name="실시간-공원-상태-전송"></a>

### 공원 이동 동기화와 첫 화면 렌더링

게임을 마치고 광장으로 돌아오면 같은 채널의 이용자들이 서로의 움직임을 봅니다. [서버](backend/src/main/java/com/ssafy/ontop/table/service/TableHub.java#L3057-L3086)는 한 번의 WebSocket 방송에 필요한 공통 상태를 JSON으로 한 번만 변환해 공유하고, 이동을 요청한 사람에게만 요청 ID를 담은 응답을 따로 보냅니다.

서버가 위치를 보내도 브라우저가 화면을 그리지 못하면 캐릭터는 멈춰 보입니다. 실제로 **공원이 보인 직후 첫걸음이 늦어지는 문제**가 있었습니다. CPU 실행 기록을 보니 표지판 8개의 모양과 글자 텍스처를 한꺼번에 만드는 데 약 280ms가 걸렸고, 첫 이동에 필요한 셰이더도 그때 준비됐습니다.

입구에서 가까운 표지판부터 만들고 첫 이동에 필요한 셰이더를 미리 준비했습니다.

**성능 검증**　모의 API와 WebSocket을 사용해 변경 전후 각각 3회 측정한 중앙값을 비교했습니다. **키 입력 후 첫 이동은 146ms에서 55ms로 빨라졌지만, 공원 첫 표시는 약 1초 늦어졌습니다.**

<details>
<summary><strong>채널 30명 전송 테스트와 네트워크 지연 시 경로 보존</strong></summary>

- **공통 상태 전송**　[WebSocket 방송](backend/src/main/java/com/ssafy/ontop/table/service/TableHub.java#L3057-L3086)에 쓸 공통 상태를 JSON으로 한 번만 변환해 같은 채널에 전달했습니다. 이동을 요청한 본인에게는 요청 ID를 담은 응답을 따로 보냅니다. [30명 접속을 가정한 테스트](backend/src/test/java/com/ssafy/ontop/table/WorldBroadcastTests.java#L57-L105)에서 같은 채널의 같은 방송에만 JSON을 재사용하는지 검증했습니다.
- **전송 지연 시 경로 보존**　마지막 위치만 보내면 서버가 중간 착지나 방향 전환을 확인할 수 없습니다. [아직 보내지 않은 경로가 64개 지점에 이르거나 물리 계산 시간이 100ms 쌓이면](frontend/src/network/localMovementPrediction.ts#L433-L445) 이동 예측을 잠시 멈춥니다. 전송을 재개하면 보존한 경로부터 보냅니다. [경로 보존 테스트](frontend/tests/unit/fenceMovementPaths.test.ts)

</details>

<details>
<summary><strong>첫 진입 성능 측정 조건과 로딩 시간 비교</strong></summary>

입구에서 **20 m 이내**에 있는 [표지판](frontend/park-renewal-preview/DirectionSigns.tsx)을 먼저 만들고 [먼 시설](frontend/park-renewal-preview/live/FacilityOnApproach.tsx)은 가까이 갈 때 생성했습니다. 첫 이동에 필요한 [재질의 셰이더](frontend/src/world/entryProgramProbes.ts)만 골라 공원을 표시하기 전에 준비했습니다.

| 첫 진입 시 측정 항목 | 변경 전 | 변경 후 |
| --- | ---: | ---: |
| **이동 키 입력 → 첫 이동 렌더링** | **146 ms** | **55 ms** |
| 입장 후 3초간 프레임 간격의 95백분위수 | 200.5 ms | 65.6 ms |
| 입장 후 3초간 프레임 간격이 100 ms를 넘은 횟수 | 7회 | 1회 |
| 채널 입장 요청 → 공원 표시 | 2.185초 | 3.160초 |
| 채널 입장 요청 → 첫 이동 렌더링 | 2.821초 | 3.405초 |

프로젝트 당시 Chrome 1440×900, DPR 1, Intel Arc 환경에서 실제 맵과 정적 파일, 모의 API와 WebSocket을 사용했습니다. HTTP 캐시를 끄고 버전별로 새 브라우저에서 3회 측정한 중앙값입니다. 프레임 간격은 회차별 95백분위수의 중앙값입니다.

이동 키를 누른 뒤 캐릭터가 수평으로 1 cm 이상 이동한 첫 렌더링이 끝날 때까지를 응답 시간으로 잡았습니다. 실제 인증·DB·외부 네트워크 지연은 포함하지 않았습니다.

[측정 기록과 변경 내역](docs/integration/park-entry-frame-budget-20261122.md) · [셰이더 준비 테스트](frontend/tests/unit/entryProgramProbes.test.ts)

</details>

## 시스템 아키텍처

[![Vercel과 S3·CloudFront에서 웹과 모델을 받은 PC·VR 브라우저가 Nginx를 통해 Spring Boot에 연결되고, 앱 서버는 WireGuard로 별도 MySQL 서버에 접근합니다.](assets/readme/architecture.png)](assets/readme/architecture.png)

**한 판의 오목이 끝나기까지**

1. **공원 입장** — 브라우저가 웹 앱과 3D 모델을 불러옵니다. 서버는 입장 시 정원을 다시 확인하고, 설정된 채널 수 한도 안에서 미리 [새 채널을 엽니다](docs/dynamic-channels.md).
2. **참가와 관전** — 이동과 착석, 착수 결과를 WebSocket으로 공유합니다. 관전자는 돌을 놓는 대신 [위치 표시와 채팅](frontend/src/game/omok/spectatorEvents.ts)으로 다음 수를 제안합니다.
3. **경기 종료** — 서버가 승패를 판정하고 경기 결과와 엽전 거래를 MySQL에 기록합니다. 팀은 [행동 로그](docs/behavior-log.md)를 따로 수집해 [이용 흐름을 분석](analytics/README.md)했습니다.

**설계 결정과 이유**

| 상황 | 선택한 방식 | 이유 |
| --- | --- | --- |
| 타격 로그 전송 실패 | 게임 진행·정산과 전송 분리 | 로그가 누락돼도 플레이와 보상을 유지합니다. |
| 보상 요청이 동시에 도착 | 지갑 잠금 후 판 ID로 지급 내역 확인 | 여러 게임이 공유하는 일일 한도를 지킵니다. |
| 같은 채널에 이동 상태 전송 | 공통 JSON을 한 번만 생성 | 동일한 상태를 이용자 수만큼 변환하는 비용을 줄입니다. |

[앱 서버 구성](infra/app/README.md) · [운영 DB 구성](infra/prod-db/README.md) · [빌드와 배포](infra/ci/README.md)

## 기술 스택

| 영역 | 주요 기술 | 사용한 곳 |
| --- | --- | --- |
| 웹 클라이언트 | <img src="assets/readme/react.png" height="22" alt="React" /> <img src="assets/readme/typescript.png" height="22" alt="TypeScript" /> | 공원 UI, 테이블 상호작용, 경기 상태 표시 |
| 3D · VR | <img src="assets/readme/threejs.png" height="22" alt="Three.js" /> <img src="assets/readme/blender.png" height="22" alt="Blender" /> | React Three Fiber로 장면 구성, WebXR 입력 처리, GLB 모델 제작과 애니메이션 |
| 게임 서버 | <img src="assets/readme/java.png" height="22" alt="Java 21" /> <img src="assets/readme/spring.png" height="22" alt="Spring Boot 3.5" /> | REST API, WebSocket 통신, 경기 진행과 승패 판정 |
| 데이터 | <img src="assets/readme/mysql.png" height="22" alt="MySQL 8.4" /> | 경기 결과, 지갑과 엽전 거래 내역 저장 |
| 배포 · 운영 | <img src="assets/readme/vercel.png" height="22" alt="Vercel" /> <img src="assets/readme/nginx.png" height="22" alt="Nginx" /> <img src="assets/readme/docker.png" height="22" alt="Docker" /> <img src="assets/readme/jenkins.png" height="22" alt="Jenkins" /> | 웹 배포, 요청 라우팅, 서버 빌드와 배포 자동화 |

## 팀 구성

| 팀원 | 역할 | 주요 담당 업무 |
| --- | --- | --- |
| 임건애 | 팀장 · Infra | 개발·운영 환경 구축, 채널 운영, 배포 검증과 복구 |
| 박재욱 | PM | 미니게임 규칙과 보상 기획, 타격 타이밍 분석, 공원 길 안내와 게임 검증 |
| **최상진** | **FE · BE 구현 병행** | **공원·VR, 렌더링 최적화, 두더지 매크로 탐지, 랭킹·보상 집계, 미니게임·협동 게임** |
| 장대산 | BE | 게임 엔진과 실시간 액션·정산 연결, 공원 이동 충돌 처리, 공지와 NPC 판단 로직 |
| 장미지 | BE | 게임 엔진, 참가비와 지갑 정산, 랭킹과 추첨 |
| 이경호 | Data | 행동 로그 수집과 분석, 공용 캐릭터 몸체, 옷장과 의상 |

### 붕어빵 미니게임

[6칸 조리대와 주문 화면](frontend/src/features/bungeoppang/BungeoppangHudV5.tsx)을 구현하고 재료 선택부터 굽기, 손님에게 전달하기, 결과 확인까지 [게임 상태와 서버 API](frontend/src/features/bungeoppang/store.ts)를 연결했습니다.

<details>
<summary><strong>손님 순서에 따른 감점, 서버 시각 보정, 정산 응답 유실 처리</strong></summary>

- **대기 순서와 감점**　예를 들어 첫 번째 손님보다 네 번째 손님에게 먼저 붕어빵을 주면 5점을 차감합니다. 첫 번째 손님이 계속 기다리더라도 같은 주문으로 다시 감점하지 않습니다. [화면](frontend/src/features/bungeoppang/rulesV5.ts#L86-L93)과 [서버](backend/src/main/java/com/ssafy/ontop/minigame/service/BungeoppangV5Rules.java#L132-L143)에서 같은 기준으로 도착 순서를 계산하고, 이미 감점한 주문 ID를 기록했습니다. [중복 감점 테스트](frontend/tests/unit/bungeoppangV5.test.ts#L29-L44)
- **종료 직전의 주문**　PC 시계가 서버와 다르면 화면에 시간이 남아도 주문 전달이 거절될 수 있었습니다. [서버 시각에 요청 왕복 시간의 절반을 더해](frontend/src/features/bungeoppang/serverTime.ts#L25-L29) 응답을 받은 시각을 추정하고, 카운트다운과 조리 기록에 같은 시간 기준을 적용했습니다.
- **결과 화면 복구**　게임 종료 응답을 받지 못하면 [서버에 확정된 결과를 다시 조회](frontend/src/features/bungeoppang/serviceV5.ts#L171-L183)합니다. [이전 버전의 개발 서버 검증](frontend/docs/BUNGEOPPANG_V4_DEV_VERIFICATION.md)에서는 종료 직전 주문을 전달한 뒤 응답을 끊어도 결과 화면과 지갑 잔액이 일치했고, 같은 완료 요청을 동시에 **3건** 다시 보내도 **추가 지급은 0냥**이었습니다.

</details>

### 추가 기여

<details>
<summary><strong>공원과 VR 조작 · 착석, 이동, 눈높이 보정</strong></summary>

- **참가와 관전**　정문과 시설의 배치를 조정하고 공원 지형과 서버의 이동 경계를 맞췄습니다. [테이블 상태에 따라](frontend/src/features/tableLobby/tableInteraction.ts) 참가와 관전을 구분하고, 캐릭터가 의자에 앉은 뒤 게임 선택 화면을 열도록 순서를 정했습니다.
- **이동과 회전**　[왼쪽 스틱 입력](frontend/src/features/parkXR/movement.ts)을 시선 기준으로 변환해 PC와 같은 이동 요청을 보냅니다. 스냅 회전 모드에서는 스틱을 중앙으로 되돌려야 다음 회전이 가능하도록 했습니다. [점프와 착지](frontend/src/features/jumpmap/xrFeedback.ts)는 진동으로 구분했습니다.
- **앉아서 하는 VR**　[처음 측정한 머리 높이](frontend/src/features/parkXR/comfort.ts#L53-L61)와 목표 눈높이의 차이만큼 시점을 보정했습니다. 예를 들어 앉은 상태의 헤드셋 높이가 1.0 m이면 0.65 m를 더하고, 이후 고개를 20 cm 숙이면 화면 속 눈높이도 1.65 m에서 1.45 m로 낮아집니다. [자세 보정 테스트](frontend/tests/unit/xrComfort.test.ts)

</details>

<details>
<summary><strong>보드게임과 미니게임</strong> · 수패마루, 주사위 한 판, 돌탑 생존전, 틀린 그림 찾기 등</summary>

| 게임 | 맡은 작업 |
| --- | --- |
| [틀린 그림 찾기](backend/src/main/java/com/ssafy/ontop/game/spotdifference/SpotDifferenceDuelService.java) | 초대 코드로 두 사람이 대결하는 방을 만들고 [화면](frontend/src/features/spotDifference/SpotDifferencePanel.tsx)과 서버를 연결했습니다. |
| [수패마루](backend/src/main/java/com/ssafy/ontop/game/rummikub/service/RummikubEngine.java) | 숫자 타일 규칙을 공통 게임 엔진에 연결하고 [타일 조합 편집과 되돌리기](docs/rummikub/README.md)를 구현했습니다. |
| [주사위 한 판](backend/src/main/java/com/ssafy/ontop/game/farkle/service/FarkleEngine.java) | 2~4인이 돌아가며 진행하는 턴과 기권 처리를 보상 정산에 연결했습니다. |
| [돌탑 생존전](backend/src/main/java/com/ssafy/ontop/game/stonerumble/service/StoneRumbleEngine.java) | 다층 발판을 구성하고 발사와 명중 표시를 서버의 판정 시각에 맞췄습니다. |
| [점프맵](backend/src/main/java/com/ssafy/ontop/world/jumpmap/JumpRun.java) | 개편한 10단계 코스의 통과 판정을 서버에 연결하고 [정산이 다음 날로 넘어갈 때 적용할 지급일](backend/src/test/java/com/ssafy/ontop/world/jumpmap/JumpmapMySqlTests.java#L466-L499)을 테스트했습니다. |
| [오목](frontend/src/game/omok/spectatorEvents.ts) | 관전자가 채팅하고 바둑판에 다음 수를 표시할 수 있도록 서버 이벤트를 화면에 연결했습니다. |
| [길목 한 수](backend/src/main/java/com/ssafy/ontop/game/quoridor/domain/QuoridorMatch.java) · [흑백수사](backend/src/main/java/com/ssafy/ontop/game/davinci/service/DavinciEngine.java) | 2인·4인 길목 한 수 규칙과 흑백수사의 숫자 추리 로직을 구현하고 기권 시 정산 오류를 수정했습니다. |

</details>

<details>
<summary><strong>공원 시설과 겨울 이벤트</strong> · 열기구, 운동 시설, 캐릭터 상호작용, 트리 편지</summary>

| 기능 | 맡은 작업 |
| --- | --- |
| [열기구](backend/src/main/java/com/ssafy/ontop/world/balloon/BalloonFlights.java) | 최대 4인이 탑승할 수 있도록 결제 전 좌석을 예약하고 조종 역할을 동기화했습니다. [같은 결제 요청이 다시 오면 탑승료를 중복 차감하지 않습니다.](backend/src/test/java/com/ssafy/ontop/world/balloon/BalloonFareServiceTests.java#L54-L80) |
| [운동 시설](backend/src/main/java/com/ssafy/ontop/world/fitness/FitnessRewardController.java) | 운동 시간에 따른 보상 처리와 본인의 당일 운동 수입을 조회하는 API를 구현했습니다. |
| [캐릭터 상호작용](frontend/docs/AVATAR_CARRY_THROW.md) | 다른 캐릭터를 들거나 던질 때의 움직임과 행동 제한을 [서버에서 처리](backend/src/test/java/com/ssafy/ontop/world/movement/WorldCarryPhysicsTests.java)했습니다. |
| [겨울 트리 편지](backend/src/main/java/com/ssafy/ontop/world/winter/community/JdbcWinterCommunityStore.java#L130-L139) | 편지 수를 SQL 한 문장으로 증가시키고 최초 점등 시각을 보존했습니다. [동시 등록·중복 요청 테스트](backend/src/test/java/com/ssafy/ontop/world/winter/community/WinterCommunityMySqlTests.java#L47-L94)에서 50번째 편지로 불이 켜지는 조건을 확인합니다. |
| [눈싸움](backend/src/main/java/com/ssafy/ontop/world/winter/SnowballService.java) · [루돌프 썰매](backend/src/main/java/com/ssafy/ontop/world/winter/SleighRoute.java) | 눈을 뭉쳐 던지고 맞으면 얼어붙는 상호작용과 공원을 자동으로 도는 썰매를 구현했습니다. |

</details>

<details>
<summary><strong>캐릭터 모델링 · 소리함과 NPC</strong></summary>

| 담당 영역 | 구현 내용 | 관련 코드 |
| --- | --- | --- |
| 꼬치왕 손님 | Blender로 **손님 8종**을 제작했습니다. 각 모델을 머리·몸통과 좌우 팔·손·다리·신발 등 10개 부위로 나누고 입장·착석·퇴장 동작에 맞췄습니다. | [제작 스크립트](frontend/scripts/skewer/build-guests.py) · [관절 연결](frontend/src/features/skewer/serviceHall/rendering/BlenderGuests.ts) |
| 요리사와 서빙 캐릭터 | Tripo로 제작한 GLB 모델을 적용하고, 서빙 담당이 걷고 음식을 운반하고 테이블을 닦을 때 팔과 다리의 움직임을 달리했습니다. | [서빙 동작](frontend/src/features/skewer/serviceHall/rendering/SculptedServer.ts) |

- **소리함과 한순경 NPC**　[의견 작성 중](frontend/src/features/feedback/FeedbackPanel.tsx)에는 캐릭터 이동을 막고 한글 조합을 처리했습니다. 팀의 AI 판단 로직에서 게임에 대한 불평과 다른 이용자를 향한 공격을 구분하도록 [경고 기준과 테스트](backend/src/test/java/com/ssafy/ontop/ai/PoliceAdvisoryPolicyTests.java)를 보완했습니다.

</details>

## 회고와 개선 방향

키 입력부터 재면 첫걸음은 91ms 빨라졌습니다. 하지만 입장 요청부터 첫 이동까지는 **2.821초에서 3.405초로 길어졌습니다.** 사용자가 실제로 기다린 시간을 보려면 측정을 더 일찍 시작해야 했습니다.

다음에는 저사양 PC와 VR 기기에서도 입장부터 첫 이동까지 구간별로 시간을 재고, 첫 조작의 반응성을 유지하면서 대기 시간을 줄이려 합니다. 매크로 탐지에서도 실제 입력 주체를 확인한 기록을 모아 숙련자의 플레이를 잘못 표시하는 비율을 측정하고 싶습니다.

## 실행과 검증

[포팅 매뉴얼](exec/포팅_매뉴얼.md) · [시연 시나리오](exec/시연_시나리오.md) · [프론트엔드 환경](frontend/package.json)

**코드 둘러보기**　[게임·VR 화면](frontend/src/features/) · [게임 판정과 정산](backend/src/main/java/com/ssafy/ontop/) · [로그 분석과 통계 검증](analytics/scripts/)

<details>
<summary>개발용 공원 실행과 관련 테스트 명령어</summary>

저장소 루트에서 각 명령을 시작합니다. 프론트엔드는 Node.js 24와 pnpm 11.25.0, 서버는 Java 21을 사용합니다. 서버와 외부 서비스 설정은 포팅 매뉴얼을 참고해 주세요.

**개발용 공원**

```sh
cd frontend
pnpm install --frozen-lockfile
pnpm dev:park
```

**공원 이동·VR·게임 조작·시설 테스트**

```sh
cd frontend
pnpm exec vitest run entryProgramProbes parkEntryScheduling parkXRMovement xrComfort jumpmap skewerXREntry skewerCoopResult skewerCharacterLoading omokSpectatorEvents publicTableSeat bungeoppang mole fenceMovementPaths balloon winter --maxWorkers=3
```

**두더지 운영자 검토 결과와 집계 제외 조건 테스트**

```sh
cd analytics/scripts
python -m unittest test_mole_review
```

**랭킹 캐시·탐지 집계·WebSocket 방송·정산 복구 테스트**

```sh
cd backend
./gradlew test --tests "*JumpmapRankingSnapshotTests" --tests "*MoleAuditServiceTests" --tests "*WorldBroadcastTests"
./gradlew test --tests "*DavinciForfeitSettlementTests" --tests "*SkewerCoopResultJournalTests" --tests "*MoleTimingSignalsTests"
```

**틀린 그림 찾기 동시 정산 테스트**

[테스트 전용 MySQL 설정](backend/src/test/java/com/ssafy/ontop/game/spotdifference/SpotDifferenceMySqlTests.java#L24-L43)에 맞춰 로컬 MySQL 8.4에 별도 DB를 준비합니다. 환경 변수 `TEST_SPOT_DIFFERENCE_DB_URL`, `TEST_SPOT_DIFFERENCE_DB_USERNAME`, `TEST_SPOT_DIFFERENCE_DB_PASSWORD`를 설정한 뒤 실행합니다.

```sh
cd backend
./gradlew mysqlTest --tests "*SpotDifferenceMySqlTests"
```

</details>
