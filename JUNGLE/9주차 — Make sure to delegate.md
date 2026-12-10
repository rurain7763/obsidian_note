**주제** — LuaJIT, 델리게이트, 코루틴, 충돌 이벤트를 이용해 시작·종료·재시작·점수가 있는 게임을 만든다.

## 과제

- LMS 과제 기간 종료 · 2026-10-27 10:00
- [팀 저장소](https://github.com/HyeokJo/Week09_Team3) · 로컬 폴더 `Week09_Team3`

### 필수 조건

- LuaJIT를 엔진에 연결하고 BeginPlay·EndPlay·Tick·OnOverlap 등을 스크립트에서 처리한다.
- 템플릿에서 액터 스크립트를 생성하며 편집과 핫 리로드를 지원한다.
- Hit·Overlap 이벤트, 델리게이트, 코루틴을 사용하고 게임 규칙과 로직은 가능한 한 Lua로 작성한다.
- 게임의 시작, 종료, 재시작, 점수를 구현한다.

## 개인 구현

- 멀티캐스트 델리게이트와 TSparseArray를 구현했다.
- Lua 코루틴 스케줄러를 에디터에 연결하고 대기 조건, 재개 및 중단을 처리했다.
- Lua 입력, 레벨 전환, 액터 스폰과 컴포넌트 검색을 바인딩하고 체력 HUD를 연결했다.
- **게임 UI와 전투 스크립트** — JSON에서 UI 위젯을 읽고 Lua에서 레이아웃을 제어하도록 연결했다. 적 체력 HUD를 갱신하고, 적 탄환을 생성하는 스폰 경로도 추가했다.

## 개인 구현 핵심 코드

중단 예정인 작업과 대기 중인 작업을 건너뛴다. 재개한 작업이 값을 반환하며 yield하면 새 대기 조건을 설정한다. 원본 `Source/Runtime/Lua/LuaCoroutineScheduler.cpp`.

```cpp
for (int32 i = 0; i < Tasks.Num(); i++)
{
    FCoroutineTask* Task = Tasks[i];

    if (PendingStopped.Contains(Task->Handle))
    {
        continue;
    }

    if (Task->Condition && !Task->Condition->IsComplete(DeltaTime))
    {
        continue;
    }

    sol::protected_function_result Result = Task->Coroutine();
    if (Task->Coroutine.status() == sol::call_status::yielded && Result.return_count() > 0)
    {
        // Yield가 호출이 되었고 리턴값이 있는 상황.
        GenerateConditonFromResult(Result, Task->Condition);
    }
    else
    {
        StopCoroutine(Task->Handle);
    }
}
```

## 개인 구현 · 레벨 시퀀스

9주차 게임잼 마감(10월 27일) 직후인 10월 28~29일에 같은 `Week09_Team3` 저장소에서 추가한 작업이다.

- **타임라인과 에셋** — 레벨 시퀀스 에셋을 씬 바인딩, 트랙, 섹션, 채널로 구성했다. 콘텐츠 브라우저에서 시퀀스 에셋을 열고 시퀀서에서 트랜스폼 키프레임, 카메라 컷 구간, 페이드 커브를 편집할 수 있게 했다.
- **런타임 평가** — 재생 시간을 프레임 시간으로 변환하고, 액터 이름으로 바인딩을 찾은 다음 활성 섹션에서 평가한 트랜스폼을 적용했다.
- **카메라 컷과 페이드** — 현재 구간의 카메라를 플레이어의 뷰 타깃으로 전환하고, 페이드 커브와 색상을 카메라 매니저로 넘겼다. 상태 복원 모드에서는 기존 트랜스폼과 뷰 타깃을 저장해 재생 종료 시 복원했다.

### 레벨 시퀀스 재생 코드

`Source/Runtime/Sequence/MovieSceneSequencePlayer.cpp`의 `SetPlaybackPosition()`은 한 시점의 트랜스폼, 페이드, 카메라 컷을 순서대로 평가한다.

```cpp
void UMovieSceneSequencePlayer::SetPlaybackPosition(float InTime)
{
    if (!MovieScene)
    {
        return;
    }

    FFrameTime CurrentFrameTime = FFrameTime::FromDecimal((InTime / MovieScene->GetDuration()) * MovieScene->GetFrameCount());

    UWorld* World = GetPlaybackWorld();
    APlayerController* PC = World->GetPlayerController();

    for (const FMovieSceneBinding& Binding : MovieScene->GetBindings())
    {
        AActor* Actor = FindActor(Binding.GetObjectName());
        if (!Actor)
        {
            continue;
        }

        for (const auto& Track : Binding.GetTracks())
        {
            UMovieSceneSection* Section = Track->FindSection(CurrentFrameTime.FrameNumber);
            if (UMovieScene3DTransformSection* TransformSection = Cast<UMovieScene3DTransformSection>(Section))
            {
                FTransform Transform = Actor->GetActorTransform();

                if (CompletionMode == EMovieSceneCompletionMode::RestoreState && !OriginalTransforms.Contains(Binding.GetObjectName()))
                {
                    OriginalTransforms[Binding.GetObjectName()] = Transform;
                }

                if (TransformSection->EvaluateTransform(CurrentFrameTime, Transform))
                {
                    Actor->SetActorTransform(Transform);
                }
            }
        }
    }

    for (UMovieScenePropertyTrack* Track : MovieScene->GetTracks())
    {
        UMovieSceneSection* Section = Track->FindSection(CurrentFrameTime.FrameNumber);
        if (UMovieSceneFadeSection* FadeSection = Cast<UMovieSceneFadeSection>(Section))
        {
            float FadeCurve;
            if (PC && PC->PlayerCameraManager && FadeSection->EvaluateFadeCurve(CurrentFrameTime, FadeCurve))
            {
                PC->PlayerCameraManager->SetManualCameraFade(FadeCurve, FadeSection->GetFadeColor());
            }
        }
    }

    UMovieSceneCameraCutTrack* CameraCutTrack = MovieScene->GetCameraCutTrack();
    if (CameraCutTrack)
    {
        UMovieSceneCameraCutSection* Section = Cast<UMovieSceneCameraCutSection>(CameraCutTrack->FindSection(CurrentFrameTime.FrameNumber));
        if (Section)
        {
            ACameraActor* CameraActor = Cast<ACameraActor>(FindActor(Section->GetCameraName()));
            if (CameraActor && PC)
            {
                AActor* PrevViewTarget = PC->GetViewTarget();
                if (CompletionMode == EMovieSceneCompletionMode::RestoreState && !bStoreOriginalViewTarget && PrevViewTarget)
                {
                    OriginalViewTarget = PrevViewTarget->GetName();
                    bStoreOriginalViewTarget = true;
                }

                PC->SetViewTarget(CameraActor);
            }
        }
    }

    ElapsedTime = FMath::Clamp(InTime, 0.f, MovieScene->GetDuration());
}
```

## 마감 후 후속 구현 · FBX와 모델 캐시

11월 1~2일, 같은 저장소에 FBX 임포트와 스켈레탈 메시 렌더링을 추가했다. 이후 FBX 임포터를 별도 모듈로 분리하고 정점·인덱스·본·정점별 영향 정보를 바이너리 모델 캐시에 저장하도록 했다. 10주차 과제 주제와 이어지는 작업이다.

**모델 직렬화 · `Source/Runtime/Asset/ModelBake.cpp`**

```cpp
void FModelBake::SerializeModelData(FStructuredArchive::FRecord& Record, FModelData& ModelData)
{
    Record << SA_VALUE("IsSkeletal", ModelData.IsSkeletal);

    SerializeArray<FVertexPNCT>(Record, "Vertices", ModelData.MeshData.Vertices, SerializeVertex);
    SerializeArray<uint32>(Record, "Indices", ModelData.MeshData.Indices, [](FStructuredArchive::FRecord& Record, uint32& Value) { Record << SA_VALUE("Index", Value); });
    SerializeArray<FMeshSection>(Record, "Sections", ModelData.MeshData.Sections, SerializeMeshSection);
    SerializeArray<FMeshMaterialSlot>(Record, "MaterialSlots", ModelData.MeshData.MaterialSlots, SerializeMaterialSlot);
    SerializeArray<FModelNode>(Record, "Nodes", ModelData.Nodes, SerializeModelNode);
    SerializeArray<FModelBone>(Record, "Bones", ModelData.Bones, SerializeModelBone);
    SerializeArray<FModelMesh>(Record, "Meshs", ModelData.Meshs, SerializeModelMesh);
    SerializeArray<FModelVertexInfluences>(Record, "VertexInfluencesList", ModelData.VertexInfluencesList, SerializeModelVertexInfluences);
}
```

## 팀 구현

### 코인 자석 획득

범위 내 코인의 시뮬레이션을 깨우고, 현재 속도와 플레이어 방향의 목표 속도 차이로 힘을 계산한다.

코드 출처 · `Source/Runtime/GameFramework/Actor/PlayerActor.cpp` (팀 구현 당시 이력)

```cpp
const FVector Direction = ToPlayer / Distance;

// 바닥에서 정지한 코인도 다시 움직이도록 깨운다.
Movement->bSimulationEnabled = true;
Movement->MaxSpeed = MagnetMaxSpeed;

// 현재 속도를 원하는 속도로 부드럽게 유도한다.
const FVector DesiredVelocity = Direction * MagnetMaxSpeed;
const FVector Steering = (DesiredVelocity - Movement->Velocity) * MagnetAcceleration;
Movement->AddForce(Steering);
```

## 기능별 실행 스크린샷

### 카메라 컷과 페이드 타임라인

SequencerCameraCutTest 에셋을 열어 두 카메라의 컷 구간과 Fade 트랙을 표시했다. 타임라인 영역을 발췌했다.

![[JUNGLE/프로젝트 스크린샷/week09-camera-cut-fade.png]]
