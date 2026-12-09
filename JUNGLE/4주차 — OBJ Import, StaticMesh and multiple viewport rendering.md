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

## 핵심 코드

주변 픽셀의 스텐실을 읽어 선택 영역에 인접하면 외곽선 색을 반환한다. 원본 `Assets/Shaders/Outline.hlsl`.

```hlsl
int2 neighbor_pixel = pixel + int2(x, y);
int neighbor_value = ReadStencil(neighbor_pixel);

if (neighbor_value == 1)
{
    return outline_color; // Return the outline color if a neighbor is part of the stencil
}
```
