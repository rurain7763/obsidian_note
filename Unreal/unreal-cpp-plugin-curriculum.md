---
tags:
  - unreal-engine
  - cpp
  - plugin
---

# 언리얼 C++ 플러그인 입문

UE5 C++ 프로젝트에서 **선택 액터 확인 창(Selection Inspector)**을 만든다. 에디터에서 액터를 선택하고 **새로고침**을 누르면 선택 개수와 이름이 표시된다. 액터는 레벨에 배치할 수 있는 오브젝트다. 이 도구는 레벨 데이터를 읽기만 하므로 별도의 에셋 없이 테스트할 수 있다.

## 준비

- UE5 C++ 프로젝트와 해당 UE 버전에서 사용할 수 있는 C++ 빌드 환경을 준비한다. 기존 프로젝트가 없다면 C++ Third Person 템플릿으로 시작한다.
- 기존 C++ 프로젝트를 처음 빌드하는 경우 에디터를 닫고 Visual Studio에서 프로젝트의 솔루션을 연다. 빌드 구성을 `Development Editor`, 플랫폼을 `Win64`로 설정하고 빌드한다. 성공하면 `.uproject`를 열어 에디터가 실행되는지 확인한다. 이미 같은 구성으로 빌드하고 에디터를 열었다면 플러그인 생성부터 시작한다.
- 실습은 4회차로 나눈다. 각 회차의 완료 조건을 확인한 뒤 다음 단계로 넘어간다.

## 전체 순서

| 회차 | 실습 | 관련 파일 또는 API | 완료 조건 |
| --- | --- | --- | --- |
| 1 | 템플릿으로 플러그인을 만들고 에디터에서 창 열기 | `.uplugin`, `.Build.cs`, 생성된 모듈 | 에디터 재시작 후 메뉴에서 창을 열 수 있다. |
| 2 | 창의 기본 내용을 Slate 버튼과 텍스트로 바꾸기 | `OnSpawnPluginTab()`, `SButton`, `STextBlock` | 버튼을 누를 때 텍스트가 바뀐다. |
| 3 | 선택한 액터의 개수와 이름을 표시하기 | `UEditorActorSubsystem::GetSelectedLevelActors()`, `AActor::GetActorLabel()` | 0개, 1개, 2개 이상을 선택했을 때 결과가 맞다. |
| 4 | 다른 팀원의 환경에서 사용 가능하게 정리하기 | `.uplugin`, `Source/`, 프로젝트의 `.uproject` | 같은 UE 버전의 팀원이 소스에서 빌드하고 창을 열 수 있다. |

## 1회차 · 플러그인 생성과 구조 읽기

플러그인은 프로젝트에서 켜고 끌 수 있는 기능 묶음이다. 하나의 플러그인에는 여러 **모듈**이 들어갈 수 있다. 모듈은 언리얼이 별도로 빌드하고 로드하는 코드 단위다. 이번에는 에디터 전용 모듈 하나로 시작한다.

1. 에디터에서 **Edit → Plugins → Add**를 연다. **Editor Standalone Window** 템플릿을 선택하고 이름을 `SelectionInspector`로 지정한다. 메뉴 이름은 UE 버전이나 에디터 언어 설정에 따라 다르게 표시될 수 있다.
2. 생성 대화상자가 프로젝트 폴더를 가리키는지 확인하고 생성한다. 생성 후에는 `.uproject`가 있는 폴더 아래 `Plugins/SelectionInspector/`를 확인한다.
3. Plugins 창에서 플러그인이 활성화되어 있는지 확인한다. 재시작 안내가 뜨면 따른다. 컴파일이 필요하면 에디터를 닫고 IDE에서 프로젝트의 Editor 타깃을 `Development Editor` 구성으로 빌드한 뒤 다시 연다. IDE에 새 파일이 보이지 않으면 프로젝트 파일을 다시 생성한다.
4. 에디터의 **Window** 메뉴에서 생성한 플러그인 항목을 열고 기본 탭이 나타나는지 확인한다. 메뉴가 보이지 않으면 생성된 모듈의 `RegisterMenus()`에서 실제 등록 위치를 확인한다.
5. 아래 표를 기준으로 생성된 파일을 하나씩 열어 본다.

| 파일 또는 함수 | 확인할 내용 |
| --- | --- |
| `SelectionInspector.uplugin` | 플러그인 설명자 파일이다. `Modules`에서 모듈의 이름과 `Type`이 `Editor`인지 확인한다. `Editor` 타입은 에디터에서 쓰는 모듈을 뜻한다. |
| `Source/SelectionInspector/SelectionInspector.Build.cs` | Unreal Build Tool이 읽는 빌드 규칙이다. Slate 등 이 모듈이 사용하는 다른 모듈의 목록을 확인한다. |
| 모듈의 `StartupModule()` / `ShutdownModule()` | 탭과 메뉴 관련 등록이 어디서 시작되고, 모듈 종료 시 어떻게 정리되는지 확인한다. |
| 모듈의 `OnSpawnPluginTab()` | 메뉴 명령으로 탭이 열릴 때 실제 창 내용을 만드는 곳이다. 다음 회차에서 여기부터 수정한다. |

- [x] 에디터 재시작 후 플러그인 창이 열린다.
- [x] `.uplugin`의 모듈 이름과 소스 폴더 이름이 일치한다.
- [x] 창이 열릴 때 실행되는 함수와 거기서 만들어지는 위젯을 찾았다.

여기서 멈추고, 메뉴를 눌렀을 때 어느 코드가 실행되어 화면에 탭이 나타나는지 생성된 소스에서 따라가 본다.

### 코드 실습 · 모듈 로드 확인

`Plugins/SelectionInspector/Source/SelectionInspector/Private/SelectionInspector.cpp`를 연다. 파일 상단에 `#include "Logging/LogMacros.h"`를 추가한다. 기존 `StartupModule()`의 여는 중괄호 바로 아래에 다음 줄을 넣는다.

```cpp
UE_LOG(LogTemp, Display, TEXT("SelectionInspector: module started"));
```

`StartupModule()`은 플러그인 모듈이 로드될 때 실행된다. 에디터를 닫고 Visual Studio에서 `Development Editor` / `Win64`로 빌드한 뒤 `.uproject`를 다시 연다. **Output Log**에서 `SelectionInspector: module started`를 검색한다.

- [ ] 에디터 시작 후 로그가 보인다.

## 2회차 · 버튼 하나 만들기

**Slate**는 언리얼의 C++ UI 프레임워크다. 기존 탭의 내용 영역에 `SVerticalBox`를 두고 `SButton`과 `STextBlock`을 세로로 배치한다. 처음에는 버튼을 누르면 텍스트가 “새로고침 완료”로 바뀌게 한다. 클릭 콜백은 `FReply::Handled()`를 반환해 입력을 처리했음을 Slate에 알린다.

### 코드를 넣을 위치

같은 `SelectionInspector.cpp`의 include 목록에 아래 파일을 추가한다. 이미 있는 줄은 한 번만 둔다.

```cpp
#include "Input/Reply.h"
#include "Widgets/Docking/SDockTab.h"
#include "Widgets/Input/SButton.h"
#include "Widgets/SBoxPanel.h"
#include "Widgets/Text/STextBlock.h"
```

`OnSpawnPluginTab()`의 **함수 본문만** 아래 코드로 교체한다. 메뉴와 탭 등록은 템플릿 코드가 계속 담당한다.

```cpp
{
    const TSharedRef<STextBlock> ResultText = SNew(STextBlock)
        .Text(FText::FromString(TEXT("Press Refresh")));

    return SNew(SDockTab)
        .TabRole(ETabRole::NomadTab)
        [
            SNew(SVerticalBox)
            + SVerticalBox::Slot()
            .AutoHeight()
            .Padding(8.0f)
            [
                SNew(SButton)
                .Text(FText::FromString(TEXT("Refresh")))
                .OnClicked_Lambda([ResultText]()
                {
                    ResultText->SetText(FText::FromString(TEXT("Refreshed")));
                    return FReply::Handled();
                })
            ]
            + SVerticalBox::Slot()
            .AutoHeight()
            .Padding(8.0f)
            [
                ResultText
            ]
        ];
}
```

`SNew`는 Slate 위젯을 만든다. 각 `Slot()`은 세로 레이아웃의 한 칸이다. 버튼을 누르면 람다(함수에 이름을 붙이지 않고 그 자리에서 정의한 코드)가 실행된다. `[ResultText]`는 해당 탭의 텍스트 위젯 참조를 콜백에 보관한다. 다시 빌드해서 탭을 열고 **Refresh**를 눌러 본다.

- [ ] 버튼을 누르기 전과 후의 문구가 다르다.
- [ ] 탭을 닫고 다시 열어도 버튼이 작동한다.

## 3회차 · 에디터의 선택 정보 읽기

`UEditorActorSubsystem`은 에디터에서 액터 관련 기능을 제공하는 객체다. 버튼의 클릭 콜백에서 에디터 서브시스템을 가져와 `GetSelectedLevelActors()`를 호출한다. 직접 사용하는 헤더의 모듈인 `UnrealEd`가 `.Build.cs` 의존성에 이미 있는지 확인하고, 없으면 이 구현에 필요한 비공개 의존성으로 추가한다.

반환 배열의 개수와 `GetActorLabel()`로 읽은 에디터 표시 이름을 출력한다. 화면에는 문자열만 보관하고, 버튼을 누를 때마다 선택 목록을 다시 읽는다. 선택이 비어 있으면 “선택된 액터 없음”을 표시한다.

### 코드를 넣을 위치

같은 CPP 파일의 include 목록에 아래 줄을 추가한다. `SelectionInspector.Build.cs`에 `UnrealEd`가 없다면 생성자에 `PrivateDependencyModuleNames.Add("UnrealEd");`를 추가한다.

```cpp
#include "Editor.h"
#include "GameFramework/Actor.h"
#include "Subsystems/EditorActorSubsystem.h"
```

2회차에서 입력한 `.OnClicked_Lambda(...)` 호출을 다음 코드로 교체한다.

```cpp
.OnClicked_Lambda([ResultText]()
{
    UEditorActorSubsystem* ActorSubsystem =
        GEditor ? GEditor->GetEditorSubsystem<UEditorActorSubsystem>() : nullptr;
    if (!ActorSubsystem)
    {
        ResultText->SetText(FText::FromString(TEXT("Editor subsystem unavailable")));
        return FReply::Handled();
    }

    const TArray<AActor*> SelectedActors = ActorSubsystem->GetSelectedLevelActors();
    if (SelectedActors.IsEmpty())
    {
        ResultText->SetText(FText::FromString(TEXT("No actors selected")));
        return FReply::Handled();
    }

    FString Summary = FString::Printf(TEXT("Selected actors: %d"), SelectedActors.Num());
    for (const AActor* Actor : SelectedActors)
    {
        Summary += TEXT("\n");
        Summary += Actor->GetActorLabel();
    }

    ResultText->SetText(FText::FromString(Summary));
    return FReply::Handled();
})
```

`GEditor`는 현재 에디터에 접근하는 포인터다. 서브시스템은 클릭할 때마다 현재 선택을 읽는다. **Outliner**에서 액터를 선택한 다음 탭의 **Refresh**를 눌러 결과를 확인한다.

- [ ] 레벨의 선택을 모두 풀고 새로고침하면 빈 상태가 표시된다.
- [ ] Outliner에서 액터 하나를 선택하면 개수 1과 해당 이름이 표시된다.
- [ ] 여러 액터를 선택한 뒤 새로고침하면 모든 이름과 정확한 개수가 표시된다.

## 4회차 · 팀원 환경에서 재현하기

플러그인의 `.uplugin`과 `Source/`를 프로젝트의 버전 관리에 포함한다. 아이콘이나 설정을 사용한다면 필요한 리소스와 설정 파일도 포함한다. 팀 공통 활성화 설정을 사용한다면 `.uproject` 변경도 함께 확인한다. Perforce를 사용할 경우 소스 공유 기준으로 `Binaries/`와 `Intermediate/`는 팀의 P4IGNORE 규칙에서 확인한다. 이 폴더에는 로컬 빌드 결과와 중간 파일이 생성된다.

- [ ] 팀원이 최신 변경을 받은 뒤 같은 UE 버전에서 Editor 타깃을 빌드할 수 있다.
- [ ] 팀원 환경에서 창을 열고 선택 액터의 이름을 확인할 수 있다.

## 공식 문서

- [플러그인 구조와 생성 방법](https://dev.epicgames.com/documentation/unreal-engine/plugins-in-unreal-engine)
- [Slate 에디터 창 빠른 시작](https://dev.epicgames.com/documentation/unreal-engine/slate-editor-window-quickstart-guide-for-unreal-engine)
- [GetSelectedLevelActors API](https://dev.epicgames.com/documentation/unreal-engine/API/Editor/UnrealEd/Subsystems/UEditorActorSubsystem/GetSelectedLevelActors?application_version=5.5)

