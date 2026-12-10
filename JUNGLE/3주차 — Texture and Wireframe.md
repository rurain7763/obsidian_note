**주제** — 텍스처 아틀라스와 빌보드, 배치 라인, 그리드와 AABB 표시, 씬 관리를 구현한다.

## 과제

- LMS 과제 기간 종료 · 2026-09-17 10:00
- [팀 저장소](https://github.com/rurain7763/WEEK3TEAM7) · 로컬 폴더 `WEEK3TEAM7`

### 필수 조건

- 폰트 아틀라스의 UV로 문자열을 구성하고 카메라를 향하는 빌보드로 렌더링한다. 오브젝트 UUID 표시는 Show Flag로 제어한다.
- 라인 렌더링 요청을 모아 정점·인덱스 버퍼로 처리한다. 월드 그리드 간격을 UI에서 조절하고 설정을 저장한다.
- 프리미티브 AABB를 계산해 표시하고, 씬 매니저에서 배치된 오브젝트를 관리한다.

## 개인 구현

- FreeType 폰트 아틀라스와 월드 공간 빌보드 텍스트 렌더링을 추가했다.
- 텍스처 에셋을 로드해 메시에서 사용할 수 있게 하고, 쿼드 렌더 패스를 분리했다.
- ImGui 도킹 뷰포트와 화면 좌표 기반 기즈모를 구현하고 입력 좌표를 보정했다.
- **이름과 디버그 시각화** — `FName`의 숫자 접미사 분리와 비교를 구현하고, 스포트라이트 아이콘·범위 시각화 및 메시·라인 렌더링 경로를 개선했다.

## 개인 구현 핵심 코드

파일 데이터에서 폰트 face를 생성하고, 픽셀 크기 설정에 실패하면 face를 해제한다. 성공하면 폰트 데이터의 수명을 에셋과 함께 유지한다. 원본 `WEEK3TEAM7/Assets.cpp`.

```cpp
TSharedPtr<FAsset> FFontAssetLoader::LoadAsset(const FName& AssetName, FAssetSource& AssetSource)
{
    FFileAssetSource& FileSource = static_cast<FFileAssetSource&>(AssetSource);
    FString FileContent = FileSource.ReadFileToString();

    FT_Library Library = FontManager.GetLibrary();

    FT_Face Face;
    FT_Error Err = FT_New_Memory_Face(Library, reinterpret_cast<const FT_Byte*>(FileContent.CStr()), FileContent.Len(), 0, &Face);
    if (Err)
    {
        UE_LOG_ERROR("Failed to load font asset: %s", AssetName.ToString().CStr());
        return nullptr;
    }

    const FT_UInt DefaultSize = 64; // 기본 폰트 크기 설정
    if (FT_Set_Pixel_Sizes(Face, 0, DefaultSize))
    {
        UE_LOG_ERROR("Failed to set font size for asset: %s", AssetName.ToString().CStr());
        FT_Done_Face(Face);
        return nullptr;
    }

    return MakeShared<FFontAsset>(AssetName, Face, std::move(FileContent));
}
```

## 팀 구현

### 씬 로드 후 아틀라스 컴포넌트 복원

로드한 액터의 아틀라스 애니메이션 컴포넌트에 런타임 카메라를 다시 연결한다.

코드 출처 · `WEEK3TEAM7/SceneManager.cpp` (팀 구현 당시 이력)

```cpp
for (UActorComponent* Component :
	Actor->GetComponents())
{
	if (UAtlasAnimationComponent* Atlas = Component->Cast<UAtlasAnimationComponent>())
	{
		Atlas->RestoreRuntimeCamera(Camera);
	}
}
```

## 기능별 실행 스크린샷

### 메시 텍스처 적용

큐브를 선택하고 속성 창의 Texture 슬롯에 `TestTexture`를 지정했다. Lit 뷰에서 벽돌 패턴이 큐브 표면에 렌더링된다.

![[JUNGLE/프로젝트 스크린샷/week03-texture.jpg]]

### 빌보드 UUID 표시

Show Flags의 UUID 옵션을 켜고 끈 동일 장면이다. 오른쪽 객체 목록의 UUID는 유지되고 뷰포트의 흰색 `UUID: 1` 레이블만 바뀐다.

**켜기**

![[JUNGLE/프로젝트 스크린샷/week03-uuid-on.jpg]]

**끄기**

![[JUNGLE/프로젝트 스크린샷/week03-uuid-off.jpg]]

### 와이어프레임과 선택 기즈모

View Mode를 Wireframe으로 전환했다. 선택된 큐브의 모서리와 이동 기즈모의 축 화살표가 보인다.

![[JUNGLE/프로젝트 스크린샷/week03-wireframe-gizmo.jpg]]

### 스포트라이트 범위

SpotLight를 배치하고 객체 목록에서 선택했다. 뷰포트에 스포트라이트의 안쪽·바깥쪽 원뿔 범위가 흰색 선으로 표시된다.

![[JUNGLE/프로젝트 스크린샷/week03-spotlight-range.jpg]]
