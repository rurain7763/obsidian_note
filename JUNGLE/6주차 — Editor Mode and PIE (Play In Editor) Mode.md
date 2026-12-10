**주제** — Editor와 PIE 월드의 생명주기를 분리하고, World–Level–Actor–Component 구조를 사용한다.

## 과제

- LMS 과제 기간 종료 · 2026-10-08 10:00
- [팀 저장소](https://github.com/rurain7763/WEEK6TEAM6) · 로컬 폴더 `WEEK6TEAM6`

### 필수 조건

- 에디터 월드를 복제해 별도 PIE 월드를 생성하고, 실행·종료 시 월드의 생명주기를 관리한다.
- 공유 가능한 참조는 유지하고, 플레이 중 수정될 하위 오브젝트는 깊게 복제한다.
- World, Level, Actor, ActorComponent를 역할에 따라 구성하고 플레이 상태에서 필요한 액터를 갱신한다.

## 개인 구현

- 에디터 월드에서 런타임 월드를 복제해 PIE를 실행하고 종료할 수 있도록 연결했다.
- 메모리 아카이브를 이용한 씬 복제와 GUID 기반 씬 계층 저장·복원을 구현했다.
- 렌더 그래프 기반 후처리로 높이 안개, 깊이 미리보기, FXAA를 추가했다.
- **컴포넌트 편집과 실행** — 컴포넌트 단위 편집, 쿼터니언 회전, BeginPlay·EndPlay 훅을 추가했다. 포인트 라이트, 이동·텍스트 컴포넌트를 추가하고 텍스트 설정의 씬 저장·복원을 지원했다.

## 개인 구현 핵심 코드

원본→복제 객체 맵을 아카이브에서 공유하고, 복제된 액터를 새 PIE 월드에 등록한다. 원본 `WEEK6TEAM6/World.cpp`.

```cpp
UWorld* UWorld::DuplicateWorldForPIE(UWorld* SourceWorld)
{
    TMap<UObject*, UObject*> ObjectMap;
    for (AActor* Actor : SourceWorld->GetActors())
    {
        if (ObjectMap.Contains(Actor))
        {
            continue;
        }

        UObject* Duplicated = FObjectFactory::ConstructUnInitializedObject(Actor->GetClass());
        ObjectMap.Add(Actor, Duplicated);

        FDuplicatedDataWriter DuplicatedDataWriter(ObjectMap);
        Actor->Serialize(DuplicatedDataWriter);
        DuplicatedDataWriter.Commit();

        FDuplicatedDataReader DuplicatedDataReader(ObjectMap, DuplicatedDataWriter.GetSerializedObjects(), DuplicatedDataWriter.GetData());
        Duplicated->Deserialize(DuplicatedDataReader);
        DuplicatedDataReader.Commit();
    }

    UWorld* DuplicatedWorld = FObjectFactory::ConstructUnInitializedObject<UWorld>();
    DuplicatedWorld->mWorldType = EWorldType::PIE;

    for (const auto& [Original, Duplicated] : ObjectMap)
    {
        AActor* DuplicatedActor = Duplicated->Cast<AActor>();
        if (DuplicatedActor)
        {
            DuplicatedWorld->AddActor(DuplicatedActor);
        }
    }

    return DuplicatedWorld;
}
```

## 팀 구현

### PIE 중 씬 저장·불러오기 UI 제한

씬 관리 UI는 에디터 월드에서만 렌더링하므로 PIE 중에는 이 경로로 저장하거나 불러올 수 없다.

코드 출처 · `WEEK6TEAM6/FControlWindow.cpp` (현재 로컬 체크아웃)

```cpp
if (GuiReference.WorldContext->GetWorldType() == EWorldType::Editor)
{
	RenderSceneControl(GuiReference);
}
```

## 기능별 실행 스크린샷

### 편집 월드

큐브 액터를 배치한 뒤 Start PIE 버튼이 표시된 편집 상태를 캡처했다.

![[JUNGLE/프로젝트 스크린샷/week06-editor.jpg]]

### PIE 실행 월드

같은 씬을 PIE로 실행한 뒤 Stop PIE 버튼과 실행 중 뷰포트를 캡처했다.

![[JUNGLE/프로젝트 스크린샷/week06-pie.jpg]]
