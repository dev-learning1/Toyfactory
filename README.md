<div align="center">

# 🏭 ToyFactory

**주문 카드 한 장으로 키팅 → 패킹 → 운반 → 물품 인식 → 꼬챙이 꿰기까지 처리하는 키팅·조립 물류 서비스**

FR5 매니퓰레이터와 AgileX LIMO, 뎁스 카메라 인식, 관제 대시보드, Unity 디지털트윈으로 구성합니다.

</div>

**프로젝트 기간 · 2026년 11월 18일 ~ 2026년 12월 4일 (팀 hyuma)**

> **카드를 읽고, 재료를 담고, 뚜껑을 덮고, LIMO로 옮겨 꼬챙이에 꿰는 공정 전체를 사람 개입 없이 한 셀에서 수행합니다.**

카드 1장에는 꼬챙이 그림이 2개 있고, 그림마다 물품이 5개입니다. FR5가 손목 뎁스 카메라로 카드를 읽어 순서를 저장하고, 키트박스에 물품을 담아 뚜껑을 덮은 뒤 LIMO 적재함에 올립니다. LIMO는 PID 라인 주행으로 ArUco 마커 앞까지 가서 멈추고, FR5가 뚜껑을 열어 물품을 인식한 다음 카드 순서대로 꼬챙이에 꿰습니다. 이 과정을 2라운드 돌아 꼬챙이 2개를 완성합니다.

---

<details>
<summary><strong>프로젝트 목차</strong></summary>

- [1. 프로젝트 개요](#1-프로젝트-개요)
- [2. 팀 구성 및 역할](#2-팀-구성-및-역할)
- [3. 운영 시나리오](#3-운영-시나리오)
- [4. 시스템 요구사항](#4-시스템-요구사항)
- [5. 시스템 구조](#5-시스템-구조)
- [6. 핵심 기술과 문제 해결](#6-핵심-기술과-문제-해결)
- [7. 관제 대시보드](#7-관제-대시보드)
- [8. Unity 디지털트윈](#8-unity-디지털트윈)
- [9. 실패 원인 분석](#9-실패-원인-분석)
- [10. 프로젝트 기술 스택](#10-프로젝트-기술-스택)
- [11. 소스 구성](#11-소스-구성)
- [12. 빠른 시작](#12-빠른-시작)
- [13. 문서](#13-문서)
- [14. 협업 규칙](#14-협업-규칙)

</details>

## 1. 프로젝트 개요

### 프로젝트 소개

주문 카드에 그려진 꼬챙이 구성에 맞춰 과일 모형을 골라 담고, 옮기고, 꿰는 일을 로봇 두 대(FR5, LIMO)가 나눠 합니다. 실물 로봇과 같은 토픽 이름을 쓰는 Unity 디지털트윈으로 실물 없이도 주행·인식·상태 전이를 검증하고, 관제 대시보드로 공정 진행과 이상 원인을 한눈에 봅니다.

### 개발 목표

- **카드 인식** : 시작할 때 한 번만 카드를 읽어 그림 2개의 물품 5개와 순서를 저장합니다. 신뢰도가 낮으면 진행하지 않고 `CARD_UNCLEAR`를 보고합니다.
- **키팅 · 패킹** : 라운드별 물품 5개를 키트박스에 담고, 뚜껑을 덮은 뒤 틈 5mm · 기울기 4° 이하인지 뎁스 카메라로 확인합니다.
- **적재 · 운반** : 박스를 LIMO에 올리고 안전 자세로 물러난 뒤, 2초 뒤 LIMO가 출발해 배송지 마커(ID 2) 앞에 0.05m 이내로 정지합니다.
- **물품 인식 · 꼬챙이 꿰기** : 객체 인식(모양)과 색상 인식으로 물품을 구분해 저장한 그림과 대조하고, 하나 꽂을 때마다 다시 인식합니다.
- **정지 · 재개** : 일시정지는 중단된 단계부터 이어서, 비상정지는 해제 후 초기화해 처음부터 다시 시작합니다.
- **관제 · 기록** : 12단계 진행, 라운드, 경과 시간, 이상 원인 코드를 대시보드에 표시하고 공정을 기록·재생합니다.
- **실패 원인 분석** : rosbag과 FR5 로그를 요약해 로컬 LLM이 원인 가설을 리포트로 남깁니다.

### 운영 환경

<table>
<thead>
<tr><th align="left">항목</th><th align="left">내용</th></tr>
</thead>
<tbody><tr><td align="left">목적</td><td align="left">카드 주문 기반 키팅·꼬챙이 꿰기 공정의 실물 구현과 디지털트윈 검증</td></tr></tbody>
<tbody><tr><td align="left">로봇</td><td align="left">FR5 6축 매니퓰레이터(손목 뎁스 카메라, 그리퍼), AgileX LIMO(아커만 조향)</td></tr></tbody>
<tbody><tr><td align="left">로봇 소프트웨어</td><td align="left">ROS 2 Humble, 제어 노드 C++, 인식 노드 Python</td></tr></tbody>
<tbody><tr><td align="left">시뮬레이션</td><td align="left">Unity 6000.6.0f1 (URP), ROS-TCP-Connector, MuJoCo</td></tr></tbody>
<tbody><tr><td align="left">관제</td><td align="left">React + TypeScript + Vite 대시보드</td></tr></tbody>
<tbody><tr><td align="left">팀</td><td align="left">hyuma (4인)</td></tr></tbody>
<tbody><tr><td align="left">요구사항</td><td align="left">시스템 요구사항 명세서 v1.3 — 코드와 문서의 <code>SR-xxx</code>, <code>UR-xxx</code>는 이 명세서의 ID</td></tr></tbody>
</table>

## 2. 팀 구성 및 역할

커밋 이력 기준으로 정리한 담당 영역입니다. 세부 역할은 팀 합의에 맞게 고쳐 주세요.

<table>
<thead>
<tr><th align="center">담당자</th><th align="center">담당 파트</th><th align="left">주요 기여</th></tr>
</thead>
<tbody><tr><td align="center">postwo</td><td align="center">FR5 팔 제어 ·<br>인식 · 꼬챙이 꿰기 ·<br>대시보드</td><td align="left">• FR5 실물 제어와 티칭 자세, 꼬챙이 꿰기(라운드 2, 이어 하기, 삽입 기록)<br>• 카드 읽기와 과일 인식, 카메라 보정<br>• 대시보드 기능과 음성(토톡), 주문 순서 변경</td></tr></tbody>
<tbody><tr><td align="center">dev-learning1</td><td align="center">키팅 · 인식 ·<br>Unity 트윈 ·<br>실패 원인 분석</td><td align="left">• 작업박스 재료 집기와 키트박스 담기, 과일 위치 인식(핸드아이)<br>• Unity 작업대·FR5·LIMO 트윈과 집기·적재·꼬챙이 로그<br>• rosbag·FR5 로그 요약과 로컬 LLM 원인 분석, 상태 전이 기록</td></tr></tbody>
<tbody><tr><td align="center">jjh94710</td><td align="center">패킹 · 손동작 ·<br>Unity</td><td align="left">• 뚜껑 덮기 자세 티칭과 손목 카메라 기반 틈·기울기 판정<br>• 손동작 인식과 적재 감지(이전 시나리오)<br>• Unity 씬 구성</td></tr></tbody>
<tbody><tr><td align="center">yuna</td><td align="center">문서 · Unity 관제 ·<br>대시보드</td><td align="left">• 사용자·시스템 요구사항 명세서와 소프트웨어 설계서 작성<br>• Unity 중앙 관제 화면<br>• 대시보드 화면과 패킹 합격 기준 반영</td></tr></tbody>
</table>

## 3. 운영 시나리오

### Scenario 1. 정상 라운드 (카드 → 꼬챙이 1개)

1. 작업자가 대시보드의 **동작 버튼**을 누른다.
2. FR5가 **카드를 읽어** 그림 2개의 물품 5개와 순서를 저장한다. (그림 1 → 꼬챙이 1, 그림 2 → 꼬챙이 2)
3. FR5가 이번 라운드 물품 5개를 **키트박스에 담고 뚜껑을 덮는다.** 틈 5mm · 기울기 4° 이하여야 통과한다.
4. FR5가 박스를 **LIMO에 올리고 안전 자세로 물러난다.**
5. 2초 뒤 LIMO가 **라인을 따라 출발**해 마커 ID 2 앞에서 정지한다.
6. FR5가 **뚜껑을 열어 내려놓고**, 물품을 인식해 저장한 그림과 대조한다.
7. 그림 순서대로 **꼬챙이에 꿰며** 하나 꽂을 때마다 다시 인식한다.
8. 빈 박스에 뚜껑을 덮어 돌려놓으면 2초 뒤 LIMO가 **키팅 구역(마커 ID 1)으로 복귀**한다.

### Scenario 2. 2라운드와 완료

1. 라운드 1이 끝나면 카드를 다시 읽지 않고 저장된 **그림 2**로 3~8을 한 번 더 수행한다.
2. 꼬챙이 2개가 모두 완성되면 `DONE` 상태로 전이하고 **완료 음성**을 한 번 낸다.

### Scenario 3. 정지와 이상 처리

1. **일시정지**: 진행 중인 동작을 안전하게 멈추고 `PAUSED`로 전환, 재개를 누르면 중단된 단계부터 이어간다.
2. **비상정지**: LIMO와 FR5를 즉시 멈추고, 사람이 해제하면 공정을 초기화한다. 동작 버튼 전까지 자동으로 시작하지 않는다.
3. **이상 보고**: 카드가 불분명하면 `CARD_UNCLEAR`, 물품이 모자라면 `ITEM_MISSING`, 라인을 놓치면 탐색 후 `LINE_LOST`, 카메라가 끊기면 `CAMERA_TIMEOUT`을 원인과 함께 대시보드에 표시한다.

### 12단계 공정

| 단계 | 내용 |
| --- | --- |
| 1 시작 | 작업자가 대시보드의 동작 버튼을 누름 |
| 2 카드 인식 | FR5 손목 뎁스 카메라가 카드를 읽어 그림 2개의 물품 5개와 순서를 저장 |
| 3 키팅 | FR5가 이번 라운드 그림의 물품 5개를 키트박스에 담음 |
| 4 패킹 | 뚜껑을 덮고 뎁스 카메라로 틈 5mm·기울기 4° 이하인지 확인 |
| 5 적재 | FR5가 박스를 LIMO 적재함에 올리고 안전 자세로 물러남 |
| 6 출발·주행 | 적재 완료 2초 뒤 LIMO가 PID 라인 주행으로 배송지로 이동 |
| 7 도착 정지 | ArUco 마커 ID 2 앞에서 정지, 정지 위치 오차 0.05m 이하 |
| 8 뚜껑 열기 | FR5가 뚜껑을 뚜껑 거치 자리에 내려놓음 |
| 9 물품 인식 | 객체 인식(모양)과 색상 인식으로 구분해 저장한 그림 데이터와 대조 |
| 10 꼬챙이 꿰기 | 그림 순서대로 배정된 꼬챙이에 꿰고, 하나 꽂을 때마다 다시 인식 |
| 11 반납·복귀 | 빈 박스에 뚜껑을 덮어 돌려놓으면 2초 뒤 LIMO가 키팅 구역으로 복귀 |
| 12 2라운드·완료 | 그림 2로 3~11을 한 번 더 하고, 꼬챙이 2개가 끝나면 완료 음성 |

## 4. 시스템 요구사항

시스템 요구사항 명세서 v1.3 기준입니다. 전체 목록은 `docs/`의 명세서를 보세요.

<details>
<summary><strong>기능 요구사항 (SR-F) 주요 항목</strong></summary>

<table>
<thead>
<tr><th align="left">ID</th><th align="left">기능 요구사항</th><th align="left">우선순위</th></tr>
</thead>
<tbody><tr><td align="left">SR-F-003~007</td><td align="left">시작 후 카드를 한 번 촬영해 그림 2개의 물품 5개와 순서를 저장하고, 신뢰도 미달이면 <code>CARD_UNCLEAR</code>로 멈춘다. 2라운드는 저장값을 재사용한다.</td><td align="left">필수</td></tr></tbody>
<tbody><tr><td align="left">SR-F-008~009</td><td align="left">FR5가 라운드 그림의 물품 5개를 키트박스에 담고 담은 목록을 <code>/cell_status</code>에 기록한다.</td><td align="left">필수</td></tr></tbody>
<tbody><tr><td align="left">SR-F-010~012</td><td align="left">뚜껑을 덮고 틈 5mm · 기울기 4° 이하를 확인하며, 실패하면 다시 덮고 통과 전에는 적재하지 않는다.</td><td align="left">필수</td></tr></tbody>
<tbody><tr><td align="left">SR-F-013~016</td><td align="left">박스를 LIMO에 올리고 안전 자세 도달 후 <code>LOADED</code>를 발행, 2초 뒤 LIMO가 PID 라인 주행으로 출발한다.</td><td align="left">필수</td></tr></tbody>
<tbody><tr><td align="left">SR-F-017~018</td><td align="left">ArUco 마커 ID 2를 인식해 정지하고, 마커 기준으로 정지 위치를 추정한다.</td><td align="left">필수</td></tr></tbody>
<tbody><tr><td align="left">SR-F-019~021</td><td align="left">뚜껑을 내려놓고 객체 인식 + 색상 인식으로 물품을 구분해 그림과 대조한다. 맞지 않으면 <code>ITEM_MISSING</code>.</td><td align="left">필수</td></tr></tbody>
<tbody><tr><td align="left">SR-F-022~024</td><td align="left">그림 순서대로 꼬챙이에 꿰고, 하나마다 재인식하며, 놓치면 재인식 후 재시도한다.</td><td align="left">필수</td></tr></tbody>
<tbody><tr><td align="left">SR-F-025~028</td><td align="left">빈 박스를 돌려놓고(<code>BOX_RETURNED</code>) 2초 뒤 복귀, 2라운드를 수행하고 완료 시 <code>DONE</code>과 완료 음성을 낸다.</td><td align="left">필수</td></tr></tbody>
<tbody><tr><td align="left">SR-F-029~034</td><td align="left">비상정지·일시정지·재개를 각각 다른 상태로 처리한다.</td><td align="left">필수</td></tr></tbody>
<tbody><tr><td align="left">SR-F-035~036</td><td align="left">경로 앞 사람·물건을 감지하면 정지하고 음성으로 안내, 사라지면 재출발한다.</td><td align="left">권장</td></tr></tbody>
<tbody><tr><td align="left">SR-F-037~041</td><td align="left">라인 분실 시 <code>LINE_LOST</code>, 이상 원인 표시, 12단계 진행·라운드·경과 시간 표시, 상태 이벤트 기록.</td><td align="left">필수</td></tr></tbody>
<tbody><tr><td align="left">SR-F-042~043</td><td align="left">기록한 공정 재생, 엔지니어 모드에서 상태 전이 이력과 토픽 끊김 표시.</td><td align="left">권장</td></tr></tbody>
</table>

</details>

<details>
<summary><strong>성능 · 안전 요구사항 주요 기준</strong></summary>

<table>
<thead>
<tr><th align="left">ID</th><th align="left">항목</th><th align="left">기준</th></tr>
</thead>
<tbody><tr><td align="left">SR-P-001</td><td align="left">카드 인식 시간</td><td align="left">촬영 후 2초 이내, 신뢰도 0.8 미만이면 출력하지 않음</td></tr></tbody>
<tbody><tr><td align="left">SR-P-003</td><td align="left">키팅 시간</td><td align="left">120초 이내, 박스 밖으로 떨어지는 물품 없음</td></tr></tbody>
<tbody><tr><td align="left">SR-P-004</td><td align="left">패킹 시간</td><td align="left">30초 이내(재시도 포함 60초), 틈 5mm 이하 · 기울기 4° 이하</td></tr></tbody>
<tbody><tr><td align="left">SR-P-005</td><td align="left">LIMO 출발 지연</td><td align="left">적재 완료 후 2.0±0.5초</td></tr></tbody>
<tbody><tr><td align="left">SR-P-006</td><td align="left">배송지 정지 위치 오차</td><td align="left">0.05m 이내</td></tr></tbody>
<tbody><tr><td align="left">SR-P-007</td><td align="left">라인 이탈</td><td align="left">라인 중심선에서 0.10m 넘게 0.5초 이상 벗어나지 않음</td></tr></tbody>
<tbody><tr><td align="left">SR-P-009~010</td><td align="left">물품 인식</td><td align="left">종류 정확도 95% 이상, 3D 위치 오차 평균 5mm · 최대 10mm 이하</td></tr></tbody>
<tbody><tr><td align="left">SR-P-011</td><td align="left">꼬챙이 꽂기</td><td align="left">꽂힌 순서가 그림과 100% 일치, 물품당 40초 이내</td></tr></tbody>
<tbody><tr><td align="left">SR-P-013</td><td align="left">라운드 소요 시간</td><td align="left">키팅~복귀 450초 이내</td></tr></tbody>
<tbody><tr><td align="left">SR-P-014</td><td align="left">비상정지 응답</td><td align="left">입력 후 0.5초 이내 정지, 정지 중 이동 0.02m 이하</td></tr></tbody>
<tbody><tr><td align="left">SR-S-001~003</td><td align="left">정지 우선순위</td><td align="left">비상정지가 모든 명령보다 우선, 재개 입력으로는 해제할 수 없음</td></tr></tbody>
<tbody><tr><td align="left">SR-S-004~006</td><td align="left">입력 끊김</td><td align="left">버튼 노드 2.5초, 안전 인식 1.5초, 뎁스 카메라 1.0초 안에 안전 정지</td></tr></tbody>
<tbody><tr><td align="left">SR-S-007~008</td><td align="left">적재 · 작업 중 이동</td><td align="left">안전 자세 도달 전 LIMO 출발 금지, 뚜껑 열기·꼬챙이 작업 중 LIMO 이동 0.01m 이하</td></tr></tbody>
</table>

</details>

## 5. 시스템 구조

### 구성 원칙

- **명령을 내리는 곳은 둘** : LIMO 상태 머신은 LIMO 속도와 음성을, 셀 작업 관리는 FR5의 키팅·패킹·꼬챙이 명령을 보냅니다. 비상정지는 둘 다 즉시 따릅니다.
- **이벤트로만 연결** : `KIT_READY`, `LOADED`, `BOX_RETURNED` 같은 이벤트로만 이어지고 서로의 내부 상태를 직접 건드리지 않습니다.
- **판단 이력은 토픽으로 기록** : 상태가 바뀔 때마다 원인과 그 순간의 입력값을 `/state_event`, `/cell_status`로 발행하고 rosbag에 남겨 자동 판정과 원인 분석에 씁니다.
- **실물과 같은 토픽 이름** : Unity 트윈이 실물과 같은 토픽을 발행해 코드를 바꾸지 않고 실물로 넘어갈 수 있습니다.

### 공정 흐름

```text
카드 → FR5 키팅 → 패킹(틈·기울기 확인) → LIMO 적재 → 라인 주행 → ArUco 마커 정지
     → 뚜껑 열기 → 물품 인식 → 꼬챙이 꿰기 → 박스 반납 → LIMO 복귀 → (2라운드) → 완료
```

### 구성 요소

| 폴더 | 내용 |
| --- | --- |
| [`dashboard/`](dashboard) | 관제 대시보드 (React + TypeScript + Vite). 공정 진행, 이상 표시, 기록·재현, 음성 |
| [`unity/`](unity/README.md) | Unity 6 디지털트윈 (FR5·LIMO·작업대, ROS 연결, 관제 화면) |
| [`ros/src/`](ros/src) | ROS 2 패키지. `glr_*`(메인 서버, 카메라 서버, 제어, 카드 읽기, 팔) 와 `limo_*`(상태 머신, 라인 트레이서, 마커 정지) |
| [`ros/manipulator/`](ros/manipulator/README.md) | FR5 실물 제어 도구 (C++, Fairino SDK), 티칭 자세, 패킹 |
| [`ros/fr5_bridge/`](ros/fr5_bridge/README.md) | 실물 FR5 관절값·그리퍼를 Unity로 보내는 읽기 전용 브리지 |
| [`ros/vision/`](ros/vision/README.md) | D435 깊이 측정, 핸드아이 보정, 과일 위치 인식, 카드 읽기 |
| [`ros/sim/`](ros/sim/fr5_mujoco/README.md) | MuJoCo 시뮬레이션과 공용 모형 (과일 10개, 꼬챙이, 키트박스) |
| [`server/`](server/README.md) | 멀티 로봇 중앙 서버 설명과 AI 서버(`ai_server`) |
| [`analysis/`](analysis) | rosbag 요약과 실패 원인 분석 (로컬 LLM) |
| [`gesture/`](gesture/README.md) | 손동작 인식과 적재 감지. 이전 시나리오용이며 지금 흐름에서는 쓰지 않음 |
| [`tools/`](tools) | 실물 시험용 보조 스크립트 |
| [`docs/`](docs) | 계획안, 시험 시나리오, 요구사항 명세서, 대시보드 명세, 트러블슈팅 |

## 6. 핵심 기술과 문제 해결

실물에서 겪은 문제는 영역별 트러블슈팅 문서에 원인·해결·근거까지 기록했습니다. ([`docs/troubleshooting/`](docs/troubleshooting))

<table>
<thead>
<tr><th align="left">과제 · 문제</th><th align="left">적용 기술 · 해결</th><th align="left">기록</th></tr>
</thead>
<tbody><tr><td align="left">카드·물품 위치를 로봇 좌표로 변환</td><td align="left">D435 깊이 + 핸드아이 보정으로 카메라 좌표를 FR5 좌표로 변환, 과일 위치 인식</td><td align="left"><a href="docs/troubleshooting/PERCEPTION_postwo.md">PERCEPTION</a></td></tr></tbody>
<tbody><tr><td align="left">그리퍼가 잡았는데 "놓쳤다"고 판단</td><td align="left">그리퍼를 닫은 직후 값은 갱신 전 값이라, 100ms 간격으로 두 번 연속 같은 값이 나올 때까지 기다리는 <code>ReadSettled()</code> 추가</td><td align="left"><a href="docs/troubleshooting/KITTING_dev-learning1.md">KITTING</a></td></tr></tbody>
<tbody><tr><td align="left">공 모양 재료를 놓을 때 떨어뜨림</td><td align="left">그리퍼 열림 폭을 100으로 하고, 잡았던 높이까지 내려간 뒤 열고 올라가도록 순서 수정</td><td align="left"><a href="docs/troubleshooting/KITTING_dev-learning1.md">KITTING</a></td></tr></tbody>
<tbody><tr><td align="left">LIMO 라인 주행과 마커 도킹 오차</td><td align="left">OpenCV 라인 검출 + PID 조향, ArUco 마커 기준 정지 위치 추정</td><td align="left"><a href="docs/issue/line-tracer-debug-log.md">라인</a> · <a href="docs/issue/aruco-docking-debug-log.md">도킹</a></td></tr></tbody>
<tbody><tr><td align="left">상태 전이 원인을 알 수 없음</td><td align="left">전이마다 원인과 입력값을 이벤트로 발행하고 rosbag에 기록</td><td align="left"><a href="docs/troubleshooting/STATE_dev-learning1.md">STATE</a></td></tr></tbody>
<tbody><tr><td align="left">시뮬레이션과 실물의 인터페이스 차이</td><td align="left">Unity가 발행하는 토픽 이름과 메시지를 실물과 똑같이 맞춤</td><td align="left"><a href="docs/troubleshooting/SIM_postwo.md">SIM</a></td></tr></tbody>
</table>

영역별 전체 기록: [팔](docs/troubleshooting/ARM_postwo.md) · [인프라](docs/troubleshooting/INFRA_postwo.md) · [키팅](docs/troubleshooting/KITTING_dev-learning1.md) · [인식](docs/troubleshooting/PERCEPTION_recognition_postwo.md) · [시뮬레이션](docs/troubleshooting/SIM_postwo.md) · [상태](docs/troubleshooting/STATE_dev-learning1.md)

## 7. 관제 대시보드

React + TypeScript + Vite로 만든 관제 화면입니다. 명세는 [`docs/dashboard/DASHBOARD_SPEC.md`](docs/dashboard/DASHBOARD_SPEC.md)에 있습니다.

| 기능 | 내용 |
| --- | --- |
| 공정 진행 | 12단계 진행 바, 라운드, 경과 시간, 키트박스 담긴 물품, 주문 순서 |
| 제어 | 동작 · 일시정지 · 재개 · 비상정지 버튼, 상태 배너 |
| 이상 표시 | 원인 코드와 사유 표시, 엔지니어 모드의 전이 이력과 토픽 끊김 |
| 라이브 | LIMO·로봇 카메라 영상, Unity 화면, 시점 전환 |
| 기록·재현 | 공정 기록 재생 (재생 중에는 새 기록을 만들지 않음) |
| 음성 · LLM | 음성 안내와 대화, 분석 결과 카드 |

## 8. Unity 디지털트윈

Unity 6 (URP)에서 작업대, FR5, LIMO, 주행 라인을 배치하고 ROS 2와 연결합니다. 실물 없이 주행·인식·매니퓰레이터·상태 머신을 검증하고, 집기·적재·하역·꼬챙이 꽂기를 과일 이름과 함께 로그로 남깁니다. 메뉴(`ToyFactory →`)로 관제 화면, LIMO, URDF 로봇, 테이블을 만들 수 있습니다. 자세한 내용은 [`unity/README.md`](unity/README.md)를 보세요.

## 9. 실패 원인 분석

시험이 실패하면 rosbag과 FR5 로그를 코드로 요약하고, 로컬 LLM(Ollama)이 원인 가설과 권장 조치를 리포트로 남깁니다. 자신 없을 때만 Claude Code가 2차 진단을 합니다. 코드는 사람이 요청하고 승인했을 때만 고칩니다.

```text
rosbag / FR5 로그 → 요약(수 KB) → Ollama 1차 원인 분석 → (자신 없으면) Claude Code 2차 진단 → 리포트
```

실행 방법과 예시 데이터는 [`analysis/`](analysis)와 [`analysis/samples/README.md`](analysis/samples/README.md)에 있습니다.

## 10. 프로젝트 기술 스택

| 분류 | 기술 | 용도 |
| --- | --- | --- |
| 언어 | C++17 | FR5 실물 제어(`ros/manipulator`), LIMO 상태 머신·라인 트레이서·마커 정지, 메인 제어 노드 |
|  | Python 3 | 카메라·카드 읽기·과일 인식, 메인 서버, AI 서버, 분석 스크립트, MuJoCo 시뮬레이션 |
|  | C# (Unity 6) | 디지털트윈 로봇 구동, ROS 연결, 관제 화면 |
|  | TypeScript | 관제 대시보드 |
| 로봇 미들웨어 | ROS 2 Humble | `rclcpp` · `rclpy` · `rclcpp_action`, `colcon` 빌드, `ros2 bag` 기록, 공용 msg·action(`glr_interfaces`, `limo_msgs`) |
|  | ROS-TCP-Connector v0.7.1 / ROS-TCP-Endpoint | Unity ↔ ROS 2 연결 |
| 매니퓰레이터 | FR5 + Fairino C++ SDK (`libfairino`) | 관절·TCP 제어, 그리퍼, 티칭 자세 |
|  | MoveIt 2 | FR5 과일 집기 경로 계획 (`glr_arm`, 계획까지만 구현) |
|  | Boost.Program_options, yaml-cpp | 도구 명령줄 옵션, 설정 파일 |
| 인식 | Intel RealSense D435 | 손목 뎁스 카메라, 깊이 측정과 노이즈 분석 |
|  | OpenCV (ArUco 포함) | 라인 검출, 마커 인식과 위치 추정, 카드·과일 인식, 패킹 틈·기울기 판정 |
|  | Ultralytics YOLO · PyTorch | 과일 인식 모델 학습·추론 (`train_yolo.py`, `locate_yolo.py`) |
|  | SciPy · NumPy | 핸드아이 보정(`least_squares`), 좌표 변환 |
|  | MediaPipe · scikit-learn · pandas | 손동작 인식과 적재 감지 (이전 시나리오, `gesture/`) |
| 시뮬레이션 | Unity 6000.6.0f1 · URP 17.6 | 작업대·FR5·LIMO 디지털트윈 |
|  | URDF Importer v0.5.2 | FR5·LIMO를 URDF로 불러옴 |
|  | Unity Input System · uGUI · Test Framework | 입력, 관제 화면, 시험 |
|  | MuJoCo 3.17 · Gymnasium · Stable-Baselines3 | FR5 시뮬레이션과 강화학습 환경 (`ros/sim/fr5_mujoco`) |
| 서버 | FastAPI · httpx | 메인 서버(`glr_main_server`), AI 서버(`server/ai_server`) |
|  | Whisper | 음성 입력 전사 (AI 서버 `transcriber.py`) |
|  | Ollama (`qwen2.5:7b-instruct`) | 로컬 LLM — 대시보드 대화, 실패 원인 1차 분석 |
|  | Claude Code (`claude -p`) | 원인 분석 2차 진단 (읽기 전용, 사람이 승인할 때만 코드 수정) |
| 대시보드 | React 18 · TypeScript 5 · Vite 5 | 관제 화면, YAML 설정(`yaml`) |
|  | Vitest | 단위 테스트 |
|  | Web Speech(음성 합성) | 음성 안내 출력 |
| 분석 | NumPy · OpenCV · requests · pytest | rosbag·FR5 로그 요약, 프롬프트 생성, 리포트 (`analysis/`) |
| 테스트 | pytest · GoogleTest · CTest · Vitest | Python, C++, 대시보드 단위·통합 시험 |
| 협업 | Git · GitHub | `dev` 기반 브랜치, [커밋 규칙](COMMIT_RULES.md), [코드 컨벤션](CONVENTIONS.md) |

버전은 `package.json`, `requirements.txt`, Unity `manifest.json`의 값입니다. ROS 2 패키지와 Fairino SDK 버전은 설치 환경에 따라 달라집니다.

## 11. 소스 구성

```
ToyFactory/
├── README.md
├── CONVENTIONS.md · COMMIT_RULES.md   # 코드 컨벤션, 커밋 규칙
│
├── dashboard/                  # 관제 대시보드 (React + TypeScript + Vite)
│   └── src/                    #   app · config · features(live, llm, process, replay, voice) · shared · styles
│
├── unity/                      # Unity 6 디지털트윈
│   └── Packing_MediaPipe/      #   Unity 프로젝트 (6000.6.0f1 · URP)
│       └── Assets/ToyFactory/  #     Scripts · Control · Editor · URDF · Perception · Arm · Twin · Streaming 등
│
├── ros/                        # 로봇 쪽
│   ├── src/                    #   ROS 2 패키지
│   │   ├── glr_interfaces/     #     공용 msg·action
│   │   ├── glr_main_server/    #     메인 서버 (Python, FastAPI + rclpy)
│   │   ├── glr_camera_server/  #     카메라 서버 (영상 처리)
│   │   ├── glr_control/        #     제어 (C++)
│   │   ├── glr_card_reader/    #     카드 읽기
│   │   ├── glr_arm/            #     FR5 MoveIt 2 경로 계획
│   │   ├── glr_bringup/        #     launch·설정
│   │   ├── limo_msgs/          #     LIMO 메시지
│   │   ├── limo_state_machine/ #     LIMO 상태 머신 (C++)
│   │   ├── limo_line_tracer/   #     라인 검출 + PID 조향 (C++)
│   │   ├── limo_station/       #     ArUco 마커 정지 위치 추정 (C++)
│   │   └── limo_bringup/       #     LIMO launch·설정
│   ├── manipulator/            #   FR5 실물 제어 도구 (C++, Fairino SDK)
│   ├── fr5_bridge/             #   실물 FR5 관절값 → Unity (읽기 전용)
│   ├── vision/                 #   D435 깊이·핸드아이 보정·과일 위치 인식
│   └── sim/                    #   MuJoCo 시뮬레이션 (fr5_mujoco, shared_models)
│
├── server/                     # 중앙 서버 설명, AI 서버 (ai_server)
├── analysis/                   # rosbag 요약 + 로컬 LLM 실패 원인 분석
├── gesture/                    # 손동작·적재 감지 (이전 시나리오용)
├── tools/                      # 실물 시험 보조 스크립트
└── docs/                       # 계획안, 시험 시나리오, 요구사항 명세서
    ├── dashboard/              #   대시보드 구현 명세
    ├── troubleshooting/        #   영역별 트러블슈팅
    └── issue/                  #   디버그 기록
```

## 12. 빠른 시작

각 구성 요소의 자세한 실행 방법은 해당 폴더의 README를 따릅니다.

**대시보드**

```bash
cd dashboard
npm install
npm run dev        # 개발 서버
npm run test       # 단위 테스트
```

**ROS 2 서버** (Humble, mock 모드로 실제 로봇 없이 시험)

```bash
colcon build --packages-up-to glr_bringup
source install/setup.bash
ros2 launch glr_bringup all.launch.py mock:=true
```

**Unity**: `unity/Packing_MediaPipe`를 Unity 6000.6.0f1로 열고, `Robotics → ROS Settings`에서 프로토콜을 ROS2로, 주소를 ROS-TCP-Endpoint가 도는 PC 주소로 설정합니다.

```bash
ros2 run ros_tcp_endpoint default_server_endpoint --ros-args -p ROS_IP:=0.0.0.0
```

자세한 순서는 [`unity/README.md`](unity/README.md)를 보세요.

## 13. 문서

| 문서 | 내용 |
| --- | --- |
| [사용자 요구사항 명세서](docs) | 사용자 관점 요구사항 18개와 인수 시험 추적표 (`docs/*사용자요구사항명세서*.docx`) |
| [시스템 요구사항 명세서](docs) | 기능·성능·안전·데이터 요구사항 (`docs/*시스템요구사항명세서*.docx`) |
| [시스템 아키텍처 및 소프트웨어 설계서](docs) | 구조·노드·인터페이스·상태 머신·안전·배포 설계 (`docs/*시스템아키텍처및소프트웨어설계서*.docx`) |
| [`docs/plan.md`](docs/plan.md) | 최종 계획안. 흡착 매니퓰레이터가 있던 이전 판이라 새 시나리오와 다른 부분이 있음 |
| [`docs/test-scenarios.md`](docs/test-scenarios.md) | 시험 시나리오와 합격 기준. 이전 판 기준 |
| [`docs/dashboard/DASHBOARD_SPEC.md`](docs/dashboard/DASHBOARD_SPEC.md) | 관제 대시보드 구현 명세 |
| [`docs/troubleshooting/`](docs/troubleshooting) | 영역별 트러블슈팅 기록 |
| [`docs/issue/`](docs/issue) | 라인 트레이서 · ArUco 도킹 디버그 기록 |
| [`CONVENTIONS.md`](CONVENTIONS.md) · [`COMMIT_RULES.md`](COMMIT_RULES.md) | 코드 컨벤션과 커밋 규칙 |

## 14. 협업 규칙

- 브랜치는 `dev`에서 따서 작업하고, 커밋 메시지는 [`COMMIT_RULES.md`](COMMIT_RULES.md)를 따릅니다.
- 코드 스타일과 제외 대상 파일은 [`CONVENTIONS.md`](CONVENTIONS.md)를 따릅니다.
