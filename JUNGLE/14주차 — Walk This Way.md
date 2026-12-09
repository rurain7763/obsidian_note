**주제** — 하이트맵 청크에 LOD와 멀티 레이어를 적용하고, PhysX 지형 충돌과 Recast/Detour 길찾기를 구성한다.

## 과제

- LMS 과제 기간 종료 · 2026-12-03 10:00
- [LMS 과제 원문](https://jungle-lms.krafton.com/learning/2718)
- [팀 저장소](https://github.com/rurain7763/WEEK14TEAM3) · 로컬 폴더 `WEEK14TEAM3`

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
