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

## 핵심 코드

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

## 프로젝트 스크린샷

도킹 에디터와 오브젝트 목록. 실행 창이 좁아 뷰포트 일부만 보인다.

![[JUNGLE/프로젝트 스크린샷/week03.jpg]]
