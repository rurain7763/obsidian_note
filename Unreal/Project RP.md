---
date: 2026-12-15
tags: [Unreal, ProjectRP, 게임개발]
---
# Project RP

[[Unreal]] · 1인 개발 · 첫 4주 계획 · M0 준비 전

> [!abstract] 가장 먼저 만들어 볼 순간
> 인간형 보스가 강하게 내리치는 순간에 맞춰 패링한다. 보스가 균형을 잃는 모습을 보고 직접 공격 버튼을 눌러 결정적인 반격을 가한다.

## 프로젝트 목표

- **우선순위** — 직접 즐기고 싶은 전투를 구현하면서 언리얼을 배운다. 상업 출시는 장기적으로 열어 둔다.
- **첫 달** — 주 14시간씩 약 56시간. 한 공간에서 한 가지 무기로 인간형 보스 한 명과 싸우는 3인칭 프로토타입을 목표로 한다.
- **학습 범위** — UE5 C++과 Blueprint의 책임 분리, Gameplay Ability System(GAS), 애니메이션과 보스 AI의 동기화.
- **출발점** — 게임 개발 경력 약 2년. Unity 전투·AI와 C++ 기반 자체 엔진(Vulkan, DX11)의 렌더링·물리·애니메이션·ECS·리소스 관리 구현 경험이 있다. 언리얼은 처음이다. 모델링과 애니메이션 제작 경험이 적어 무료 에셋을 우선 검토한다. 필요한 경우 구매도 고려한다.

## 전투 방향

| 레퍼런스 | 구현하고 싶은 경험 |
| --- | --- |
| 엘든 링의 말레니아 | 웅장한 인간형 보스와 검을 맞대고, 처음엔 어려웠던 공격을 숙련으로 극복한다. |
| P의 거짓 | 정확한 타이밍에 방어했을 때 손끝으로 성공을 느낀다. |
| 세키로 | 공격과 받아치기로 주도권을 주고받는다. 움직임은 현실적인 동작에 초인적인 속도와 가속을 더한다. |

### 확정한 혼합형 패링과 반격

| 상황 | 성공 결과 |
| --- | --- |
| 일반 공격을 패링 | 보스에게 자세 피해가 누적된다. |
| 연속 공격을 패링 | 받아낸 타격마다 자세 피해가 쌓인다. |
| 보스의 자세 붕괴 | 치명적인 공격 기회가 열린다. |
| 강공격을 패링 | 자세 수치와 관계없이 즉시 특수 반격 기회가 열린다. |

반격은 플레이어가 직접 입력한다. 먼저 강공격 한 번을 받아치고 반격하는 흐름을 검증한 뒤 일반 공방과 자세 누적을 붙인다.

### 첫 플레이에서 검증할 가설

- 방어 버튼을 누른 직후 0.15~0.2초는 패링, 계속 누르면 가드로 처리해 본다. 판정 시간은 테스트용 초깃값이다.
- 강공격의 준비 동작은 길게, 실제 타격은 빠르게 구성한다. 실패한 사람이 다음 시도에서 타이밍을 조절할 수 있는지 본다.
- 짧은 히트 스톱, 금속음, 불꽃, 보스의 경직을 조합한다. 성공 여부와 반격 기회가 화면에서 바로 읽히는지 확인한다.

## 4주 개발 일정

2026-12-15 ~ 2027-01-11 · 총 56시간 · 에픽 7개 · 작업 29개  
첫날은 1시간짜리 작업 두 개, 이후에는 하루 2시간을 배정했다. Jira에서 상태를 관리하고 이 노트에는 설계 근거와 플레이 결과를 기록한다.

| 주차 | 기간 | 작업 배분 | 합계 |
| --- | --- | --- | --- |
| W1 | 12/15~12/21 | M0 4h · M1 8h · M2 2h | 14h |
| W2 | 12/22~12/28 | M2 10h · M3 4h | 14h |
| W3 | 12/29~01/04 | M3 6h · M4 8h | 14h |
| W4 | 01/05~01/11 | M5 6h · M6 8h | 14h |

> [!important] 12월 31일 · M3 검증
> 보스 AI를 붙이기 전에 같은 강공격을 반복 재생한다. 실패했을 때 입력이 빨랐는지 늦었는지 알 수 있는가? 성공하면 반격 기회가 보이는가? 다시 도전하고 싶은가? 불분명하면 M4에 앞서 수정한다.

### 설계 검토 기준

- **소유권** — Character와 Controller의 수명을 비교해 ASC의 OwnerActor와 AvatarActor를 정한다. 재빙의 때 초기화와 해제가 대칭인지 확인한다.
- **전투 상태** — 수치는 AttributeSet, 행동 조건은 Gameplay Tags, 수치 변화는 Gameplay Effect로 표현한다. 입력 버퍼를 누가 소비하고 취소 시 누가 비우는지 정한다.
- **애니메이션** — Montage 종료, 피격 취소, AI 중단이 겹쳐도 판정과 태그가 남지 않아야 한다. Root Motion과 Motion Warping은 전후 결과를 비교해 채택한다.
- **AI** — Behavior Tree에서 행동을 고르고 GAS에서 실행한다. 일반 공격과 연속 공격의 차이는 Data Asset으로 실험한다.
- **분석 범위** — 예상과 실제 동작이 다를 때 엔진 소스와 Unreal Insights로 원인을 좁힌다. 첫 달은 싱글 플레이에 집중하고 네트워크 복제와 예측은 제외한다.

일정이 밀리면 시각 효과, AI 패턴 수, Motion Warping, 자세 회복 규칙 순으로 단순화한다. 패링과 직접 반격의 플레이 테스트 시간은 남겨 둔다.

## 에픽별 작업

### [M0 · 프로젝트 기반과 클래스 책임](https://rurain7763-1797157189435.atlassian.net/browse/PROJ-1) · 4h

- 12/15 · [모듈과 플러그인 구성](https://rurain7763-1797157189435.atlassian.net/browse/PROJ-8) · 1h
- 12/15 · [Gameplay Framework 책임 설계](https://rurain7763-1797157189435.atlassian.net/browse/PROJ-27) · 1h
- 12/16 · [무료 모션 호환성 검증](https://rurain7763-1797157189435.atlassian.net/browse/PROJ-9) · 2h

### [M1 · 캐릭터 조작과 GAS 초기화](https://rurain7763-1797157189435.atlassian.net/browse/PROJ-2) · 8h

- 12/17 · [Enhanced Input과 시점 이동](https://rurain7763-1797157189435.atlassian.net/browse/PROJ-13) · 2h
- 12/18 · [락온과 회전 정책](https://rurain7763-1797157189435.atlassian.net/browse/PROJ-11) · 2h
- 12/19 · [ASC 초기화와 Ability 부여](https://rurain7763-1797157189435.atlassian.net/browse/PROJ-10) · 2h
- 12/20 · [AttributeSet과 Gameplay Tags 설계](https://rurain7763-1797157189435.atlassian.net/browse/PROJ-28) · 2h

### [M2 · 애니메이션과 공격 처리](https://rurain7763-1797157189435.atlassian.net/browse/PROJ-3) · 12h

- 12/21 · [IK 리타기팅](https://rurain7763-1797157189435.atlassian.net/browse/PROJ-29) · 2h
- 12/22 · [AnimInstance와 Montage 전환](https://rurain7763-1797157189435.atlassian.net/browse/PROJ-12) · 2h
- 12/23 · [Attack Ability와 입력 버퍼](https://rurain7763-1797157189435.atlassian.net/browse/PROJ-30) · 2h
- 12/24 · [Notify State와 Sweep Trace](https://rurain7763-1797157189435.atlassian.net/browse/PROJ-14) · 2h
- 12/25 · [Gameplay Effect로 피해 적용](https://rurain7763-1797157189435.atlassian.net/browse/PROJ-31) · 2h
- 12/26 · [피격과 Ability 인터럽트](https://rurain7763-1797157189435.atlassian.net/browse/PROJ-16) · 2h

### [M3 · 강공격 패링과 수동 반격](https://rurain7763-1797157189435.atlassian.net/browse/PROJ-4) · 10h

- 12/27 · [Guard Ability와 패링 구간](https://rurain7763-1797157189435.atlassian.net/browse/PROJ-15) · 2h
- 12/28 · [Gameplay Event로 패링 성공 전달](https://rurain7763-1797157189435.atlassian.net/browse/PROJ-18) · 2h
- 12/29 · [Root Motion과 Motion Warping 실험](https://rurain7763-1797157189435.atlassian.net/browse/PROJ-34) · 2h
- 12/30 · [Counter Ability와 상태 전환](https://rurain7763-1797157189435.atlassian.net/browse/PROJ-17) · 2h
- 12/31 · [패링과 반격 조작감 검증](https://rurain7763-1797157189435.atlassian.net/browse/PROJ-19) · 2h

### [M4 · 보스 AI와 공격 연계](https://rurain7763-1797157189435.atlassian.net/browse/PROJ-5) · 8h

- 01/01 · [AIController와 Behavior Tree 구성](https://rurain7763-1797157189435.atlassian.net/browse/PROJ-33) · 2h
- 01/02 · [거리와 각도에 따른 행동 선택](https://rurain7763-1797157189435.atlassian.net/browse/PROJ-20) · 2h
- 01/03 · [Data Asset 기반 공격 연계](https://rurain7763-1797157189435.atlassian.net/browse/PROJ-24) · 2h
- 01/04 · [AI와 GAS의 인터럽트 처리](https://rurain7763-1797157189435.atlassian.net/browse/PROJ-32) · 2h

### [M5 · 자세 붕괴와 전투 밸런스](https://rurain7763-1797157189435.atlassian.net/browse/PROJ-6) · 6h

- 01/05 · [자세 Attribute와 회복](https://rurain7763-1797157189435.atlassian.net/browse/PROJ-21) · 2h
- 01/06 · [자세 붕괴와 치명타 Ability](https://rurain7763-1797157189435.atlassian.net/browse/PROJ-22) · 2h
- 01/07 · [공방 루프와 밸런싱](https://rurain7763-1797157189435.atlassian.net/browse/PROJ-35) · 2h

### [M6 · 전투 피드백과 재도전](https://rurain7763-1797157189435.atlassian.net/browse/PROJ-7) · 8h

- 01/08 · [Gameplay Cue와 Niagara·사운드](https://rurain7763-1797157189435.atlassian.net/browse/PROJ-26) · 2h
- 01/09 · [Hit Stop과 카메라 피드백](https://rurain7763-1797157189435.atlassian.net/browse/PROJ-36) · 2h
- 01/10 · [HUD와 사망·재도전](https://rurain7763-1797157189435.atlassian.net/browse/PROJ-23) · 2h
- 01/11 · [통합 플레이 테스트와 회고](https://rurain7763-1797157189435.atlassian.net/browse/PROJ-25) · 2h

## 협업 방식

직접 설계하고 구현하는 것을 기본으로 한다. 막히거나 복잡한 부분은 함께 구현하고 코드 리뷰와 디버깅을 진행한다.

1. 기능의 목적과 필요한 정보를 먼저 확인한다.
2. 문제와 대안을 검토하고 구현 계획을 함께 정한다.
3. 필요한 엔진 개념은 자체 엔진과 Unity의 구현 방식에 비춰 설계 의도와 비용을 검토한다.
4. 구현 후 직접 실행하고 화면을 확인한다. 사람이 플레이하기 전까지 완료로 처리하지 않는다.
5. 반복을 막기 위해 실수와 해결책을 AGENTS.md에 한 줄씩 기록한다.

## 보류한 결정

- 세계관과 캐릭터 외형은 미정이다. 서양 중세 다크 판타지를 선호하며 한국 설화 활용은 선택지로 남겨 둔다.
- 패링 판정 시간, 반격 입력 가능 시간, 자세 회복 규칙, 회피 도입 여부는 플레이하며 결정한다.
- 첫 달 범위에서 장비 교체, 인벤토리, 레벨업, 필드 탐험, 퀘스트와 긴 시네마틱은 제외한다.