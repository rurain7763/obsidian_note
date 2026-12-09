**주제** — 하이트맵 청크에 LOD와 멀티 레이어를 적용하고, PhysX 지형 충돌과 Recast/Detour 길찾기를 구성한다.

## 과제

- LMS 과제 기간 종료 · 2026-12-03 10:00
- [팀 저장소](https://github.com/rurain7763/WEEK14TEAM3) · 로컬 폴더 `WEEK14TEAM3`

### 필수 조건

- 16비트 하이트맵에서 청크를 생성하고, 거리 기반 LOD·청크 컬링·경계 처리를 적용한다.
- SplatMap으로 재질 레이어를 섞고, 타일링 UV와 지형 전체를 위한 UV를 구분한다.
- 높이·노멀 질의와 PhysX 높이필드 충돌을 구현하고, 보행 경사를 제한한다.
- Recast/Detour로 NavMesh를 만들고 캐릭터가 경로를 따라 이동하게 한다. 와이어프레임·LOD·NavMesh 디버그 표시를 제공한다.

## 개인 구현

- 16비트 하이트맵의 Landscape 렌더링과 PhysX 지형 충돌을 추가했다.
- 청크 LOD 경계 스티칭을 테스트하고 거리 기반 지오모핑으로 전환을 보간했다.
- 에디터 뷰포트에 지형 LOD 시각화와 렌더링 통계를 추가했다.

## 핵심 코드

연속 LOD의 소수부를 지오모핑 보간값으로 쓴다. 원본 `Source/Runtime/Landscape/LandscapeRender.cpp`.

```cpp
int32 LOD = static_cast<int32>(ContinuousLOD);
float MorphAlpha = ContinuousLOD - LOD;
```
