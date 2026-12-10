**주제** — 자체 엔진으로 대형 스크린 시연용 게임을 만든다. Lua 게임 로직, 게임패드, 조작 안내, 크레딧과 Editor·Standalone 빌드를 요구한다.

## 과제

- LMS 과제 기간 종료 · 2026-12-07 10:00
- [팀 저장소](https://github.com/tiresomenist/GTLWeek15Team3) · 로컬 폴더 `GTLWeek15Team3`

### 필수 조건

- 자체 엔진의 기존 컴포넌트를 활용하고 게임 규칙과 로직은 가능한 한 Lua로 작성한다.
- 시작·종료·재시작·점수를 구현하고, 키보드·마우스와 게임패드를 지원한다.
- 조작 안내 화면을 만들고 게임 내에 정글, 테크랩 기수, 팀원 크레딧을 표시한다.
- 시연용 게임의 Editor·Standalone 빌드를 모두 제출한다.

## 개인 구현

- Behavior Tree와 StateTree 실행 기반을 추가하고 보스 추격·회피·연계 공격 패턴을 구현했다.
- Anim Notify State를 무기 타격 구간에 연동하고 피격 방향, 검 충돌 범위, 잡기·흡혈·출혈을 처리했다.
- 보스 인트로 스킵과 전용 메시·천 시뮬레이션, 전투 사운드, 리본 트레일을 추가했다.
- **콘텐츠 임포트와 공격 튜닝** — 보스 테스트 레벨을 추가하며 FBX 임포트 경로를 개선했다. 루트 모션과 피해 적용 문제를 수정하고, 물새난격 이펙트와 공격 판정을 조정했다.

## 개인 구현 핵심 코드

현재 프레임에서 계속 감지된 상태는 Tick으로, 감지되지 않은 상태는 End로 예약한다. 큐의 Begin·Tick·End를 메시 컴포넌트로 전달한다. 원본 `Source/Engine/Private/Animation/UAnimInstance.cpp`.

```cpp
void UAnimInstance::DispatchNotifyStates(float DeltaSeconds) {
    for (const FActiveNotifyState& State : mActiveNotifyStates) {
        mNotifyStateCalls.push_back({State, State.Seen ? ENotifyStatePhase::Tick : ENotifyStatePhase::End});
    }
    std::erase_if(mActiveNotifyStates, [](const FActiveNotifyState& State) { return !State.Seen; });

    const auto Calls = std::exchange(mNotifyStateCalls, {});
    Engine::USkeletalMeshComponent* Mesh = mOwner;
    if (Mesh == nullptr) return;
    for (const FNotifyStateCall& Call : Calls) {
        const FActiveNotifyState& State = Call.State;
        switch (Call.Phase) {
        case ENotifyStatePhase::Begin: State.Instance->NotifyBegin(*Mesh, State.Name, State.Duration); break;
        case ENotifyStatePhase::Tick: State.Instance->NotifyTick(*Mesh, State.Name, DeltaSeconds); break;
        case ENotifyStatePhase::End: State.Instance->NotifyEnd(*Mesh, State.Name); break;
        }
    }
}
```

## 팀 구현

### 게임 시작 맵의 점진 로딩

시간 예산에 맞춰 맵을 나눠 불러오며 타이틀을 다시 그린다. 로딩 중 닫기 요청이 들어오면 작업을 취소한다.

코드 출처 · `Source/Game/FGameApplication.cpp` (현재 로컬 체크아웃)

```cpp
while (Job.IsActive()) {
    if (!mPlatform.PumpMessages()) {
        // 로딩 중 창을 닫으면 오류 없이 종료
        Job.Cancel();
        mQuitDuringStartup = true;

        return false;
    }

    Job.Step(StartupLoadBudgetMilliseconds);
    DrawStartupScreen();
}
```

## 기능별 실행 스크린샷

### Soul Carver 타이틀

Standalone Release 빌드의 타이틀 화면.

![[JUNGLE/프로젝트 스크린샷/week15-title.jpg]]

### 오프닝 컷신

New Game 시작 후 마을과 자막이 표시되는 오프닝 장면.

![[JUNGLE/프로젝트 스크린샷/week15-intro.jpg]]

### 실제 플레이와 조작 안내

납골당에서 플레이어 캐릭터, 체력·스태미나, 회복약, 무기, 진행 목표와 조작 안내가 표시된다.

![[JUNGLE/프로젝트 스크린샷/week15-gameplay.jpg]]
