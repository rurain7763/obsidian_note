**주제** — OBJ를 엔진 리소스로 변환해 정적 메시를 배치·편집하고, 여러 뷰포트에서 렌더링한다.

## 과제

- LMS 과제 기간 종료 · 2026-09-23 10:00
- [팀 저장소](https://github.com/rurain7763/WEEK4TEAM8-) · 로컬 폴더 `WEEK4TEAM8`

### 필수 조건

- OBJ를 읽어 엔진의 정적 메시 형식으로 변환하고 StaticMesh 전용 셰이더로 렌더링한다.
- 에디터에서 메시 컴포넌트를 배치하고 속성 창에서 메시 에셋을 바꾸거나 트랜스폼을 편집한다.
- 메시 에셋 경로와 배치 정보를 씬에 저장하고 다시 불러온다.
- 한 화면에서 여러 뷰포트로 씬을 렌더링한다.

## 개인 구현

- 선택 메시의 스텐실을 이용해 화면 공간 외곽선을 구현했다.
- 정적 메시 머티리얼과 UV 오프셋, 뷰포트별 뷰 모드를 저장하고 복원했다.
- 콘텐츠 브라우저에 텍스처 임포트를 추가하고 속성 창·아웃라이너·컨트롤 패널을 분리했다.
- **렌더링 기반과 오브젝트 관리** — GPU 버퍼 관리를 추상화하고, 오브젝트 생성·파괴와 클래스별 순회가 팩토리를 거치도록 정리했다. 화면 공간 2D 쿼드와 공통 텍스트 빌더도 추가했다.

## 개인 구현 핵심 코드

선택된 픽셀 자체는 버리고, 반경 안에서 선택 스텐실에 닿는 픽셀에만 외곽선 색을 출력한다. 원본 `Assets/Shaders/Outline.hlsl`.

```hlsl
float4 mainPS(PS_INPUT input) : SV_TARGET
{
    int2 pixel = int2(input.position.xy);
    float origin = ReadStencil(pixel);

    if (origin != 0)
    {
        discard;
    }

    for (int y = -outline_radius; y <= outline_radius; ++y)
    {
        for (int x = -outline_radius; x <= outline_radius; ++x)
        {
            if (x == 0 && y == 0)
            {
                // Skip origin
                continue;
            }

            if (x * x + y * y > outline_radius * outline_radius)
            {
                // Skip pixels outside the outline radius
                continue;
            }

            int2 neighbor_pixel = pixel + int2(x, y);
            int neighbor_value = ReadStencil(neighbor_pixel);

            if (neighbor_value == 1)
            {
                return outline_color; // Return the outline color if a neighbor is part of the stencil
            }
        }
    }

    discard;

    return float4(0, 0, 0, 0);
}
```

## 팀 구현

### 외부 에셋 변경 감지

에디터가 포커스를 되찾을 때 현재 콘텐츠 폴더를 새로 읽어 외부에서 수정하거나 삭제한 에셋을 반영한다.

코드 출처 · `WEEK4TEAM8/FContentBrowser.cpp` (팀 구현 당시 이력)

```cpp
static bool bWasWindowFocused = true;

HWND ActiveHWND = ::GetActiveWindow();

bool bIsFocusedNow = (ActiveHWND != nullptr);
bool bFoucusGained = (!bWasWindowFocused && bIsFocusedNow);
bWasWindowFocused = bIsFocusedNow;

// 프로그램 외부에서 .uasset을 수정/삭제한 경우 파일 캐쉬 갱신
if (bFoucusGained)
{
	EventHandler->RefreshContentBrowser(CurrentDirectory);
}
```

## 기능별 실행 스크린샷

### 선택 상태와 뷰포트 연동

분할 뷰포트의 Top과 Side 영역을 발췌했다. 두 뷰에 같은 큐브의 선택 외곽선과 기즈모가 표시된다. 오른쪽 속성 창에는 Static Mesh, Material, UV Offset이 보인다.

![[JUNGLE/프로젝트 스크린샷/week04-linked-views.png]]
