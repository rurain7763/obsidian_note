**주제** — 자체 엔진으로 대형 스크린 시연용 게임을 만든다. Lua 게임 로직, 게임패드, 조작 안내, 크레딧과 Editor·Standalone 빌드를 요구한다.

## 과제

- LMS 과제 기간 종료 · 2026-12-07 10:00
- [LMS 과제 원문](https://jungle-lms.krafton.com/learning/1860)
- [팀 저장소](https://github.com/tiresomenist/GTLWeek15Team3) · 로컬 폴더 `GTLWeek15Team3`

## 개인 구현

- Behavior Tree와 StateTree 실행 기반을 추가하고 보스 추격·회피·연계 공격 패턴을 구현했다.
- Anim Notify State를 무기 타격 구간에 연동하고 피격 방향, 검 충돌 범위, 잡기·흡혈·출혈을 처리했다.
- 보스 인트로 스킵과 전용 메시·천 시뮬레이션, 전투 사운드, 리본 트레일을 추가했다.

## 핵심 코드

애니메이션 구간 이벤트를 Begin·Tick·End로 나누어 디스패치한다. 원본 `Source/Engine/Private/Animation/UAnimInstance.cpp`.

```cpp
for (const FNotifyStateCall& Call : Calls) {
    const FActiveNotifyState& State = Call.State;
    switch (Call.Phase) {
    case ENotifyStatePhase::Begin: State.Instance->NotifyBegin(*Mesh, State.Name, State.Duration); break;
    case ENotifyStatePhase::Tick: State.Instance->NotifyTick(*Mesh, State.Name, DeltaSeconds); break;
    case ENotifyStatePhase::End: State.Instance->NotifyEnd(*Mesh, State.Name); break;
    }
}
```
