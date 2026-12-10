**주제** — FBX 애니메이션의 본 포즈를 재생·블렌딩하고, 상태 머신, Anim Notify, 시퀀스 뷰어와 GPU 스키닝을 구현한다.

## 과제

- LMS 과제 기간 종료 · 2026-11-12 10:00
- [팀 저장소](https://github.com/rurain7763/WEEK11TEAM3) · 로컬 폴더 `WEEK11TEAM3`

### 필수 조건

- FBX 애니메이션 데이터를 읽고 시퀀스 뷰어에서 타임라인과 재생 제어를 제공한다.
- BlendSpace1D에서 속도에 따라 Idle·Walk·Run을 블렌딩하고, 상태 머신으로 이동·공격·피격을 전환한다.
- Any State에서 피격 동작으로 전환하고 클립 종료 후 이동 상태로 돌아온다.
- Anim Notify를 구현하고 CPU 스키닝과 GPU 스키닝을 다룬다.

## 개인 구현

- 애니메이션 상태 전이에 Trigger와 Exit Time 조건을 추가했다.
- NotifyState의 시작·진행·종료, 타임라인 편집 및 직렬화, Lua 콜백을 구현했다.
- BlendSpace 플레이어에 Notify를 연결하고 스켈레탈 메시의 그림자 패스에 GPU 스키닝을 추가했다.
- **에디터와 경로 처리** — 에디터에서 애니메이션 그래프를 수정할 때 반영되지 않는 문제를 고쳤다. 11월 13일에는 한글 파일 경로 처리와 씬 머티리얼 참조를 수정했다.
- **애니메이션 그래프 기반** — 11월 10일 이전 저장소에서 구현한 그래프와 BlendSpace1D 기반은 [[10주차 — More Than Just Weight#마감 후 후속 구현 · 애니메이션 그래프와 BlendSpace1D]]에 기록했다.

## 개인 구현 핵심 코드

현재 상태로 되돌아가는 전이는 건너뛰고, 파라미터 조건과 최소 재생 시점을 통과한 첫 전이를 반환한다. 원본 `Source/Runtime/Animation/AnimNodes/AnimNode_StateMachine.cpp`.

```cpp
FAnimStateTransition* FAnimNode_StateMachine::EvaluateTransitions(const TArray<FAnimStateTransition>& Transitions, const FAnimParameterTable& ParameterTable, bool& OutIsTriggerTransition) const
{
    float NormalizedTime = GetNormalizedTime();

    for (int32 i = 0; i < Transitions.Num(); i++)
    {
        const FAnimStateTransition& Transition = Transitions[i];
        if (Transition.NextState == CurrentStateIndex)
        {
            continue;
        }

        OutIsTriggerTransition = false;
        if (ParameterTable.HasParameter(Transition.Condition.ParameterName))
        {
            const FAnimParameter& Param = ParameterTable.FindParameter(Transition.Condition.ParameterName);
            if (!Transition.Condition.Evaluate(Param))
            {
                continue;
            }

            OutIsTriggerTransition = Param.Type == EAnimParameterType::Trigger;
        }

        if (Transition.bHasExitTime && NormalizedTime < Transition.ExitTime)
        {
            continue;
        }

        return const_cast<FAnimStateTransition*>(&Transitions[i]);
    }

    return nullptr;
}
```

## 마감 후 후속 구현 · 파티클 런타임

11월 14일, 같은 저장소에 모듈 기반 파티클 런타임과 스프라이트 렌더링을 추가했다. 파티클 회전과 회전 속도 모듈도 연결했다. 12주차 저장소에서는 이 기반 위에서 에셋 직렬화와 추가 모듈을 작업했다.

## 팀 구현

### CPU 스키닝 렌더 경로

CPU 스키닝 버퍼가 준비된 경우 본 행렬 업로드를 건너뛴다. 개인 기여의 그림자 패스 GPU 스키닝과 연결되는 렌더 경로다.

코드 출처 · `Source/Runtime/Engine/PrimitiveSceneProxy.cpp` (현재 로컬 체크아웃)

```cpp
const bool bCPUSkin = ActualComponent->IsCPUSkinningEnabled()
    && ActualComponent->GetCPUSkinVertexBuffer();

// CPU 스킨이면 본 행렬 업로드를 건너뛴다
if (!bCPUSkin && !UpdateBoneMatrixBuffer())
{
    RenderState.reset();
    return;
}
```

### 애니메이션 역재생 중 NotifyState 판정

역재생에서는 이전 프레임과 현재 프레임이 NotifyState 구간과 겹치는지 검사해 수집 대상을 정한다.

코드 출처 · `Source/Runtime/Animation/AnimSequenceBase.cpp` (현재 로컬 체크아웃)

```cpp
const bool bOverlapsState =	PreviousPosition > StartTime && CurrentPosition <= EndTime;

if (!bOverlapsState)
{
	continue;
}
```

### 루트 모션 역재생

재생 위치가 클립 시작을 지나면 우선 0초까지 이동 변환을 누적한다. 반복이 꺼져 있거나 시작을 넘지 않았으면 누적 변환을 반환한다.

코드 출처 · `Source/Runtime/Animation/AnimSequence.cpp` (현재 로컬 체크아웃)

```cpp
const float NextTime = StartTime + DeltaTime;
const bool bCrossedStart = NextTime < 0.f;
const float EndTime = bCrossedStart ? 0.f : NextTime;

if (EndTime < StartTime)
{
	const FTransform DeltaTransform = ExtractRootMotionFromRange(ExtractionContext, StartTime, EndTime);
	Combined = DeltaTransform * Combined;
}

if (!bCrossedStart || !ExtractionContext.bLooping)
{
	return Combined;
}
```

## 기능별 실행 스크린샷

### 루트 모션과 벽 충돌

애니메이션 데모는 같은 조깅 클립을 메시만 이동하는 방식과 액터를 이동하는 루트 모션 방식으로 비교한다. 주황색 벽과 청록색 발판이 충돌과 액터 위치를 확인하는 기준이다.

![[JUNGLE/프로젝트 스크린샷/week11-root-motion-demo.jpg]]

### 실행 중 루트 모션과 애니메이션 블렌딩

PIE에서 왼쪽은 루트 모션 충돌 비교, 오른쪽은 블렌딩 시연이다.

![[JUNGLE/프로젝트 스크린샷/week11-root-motion-play.jpg]]
