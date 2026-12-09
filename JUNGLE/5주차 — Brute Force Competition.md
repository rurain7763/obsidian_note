**주제** — 정적 메시 5만 개 규모의 씬에서 렌더링과 마우스 피킹 성능을 측정·개선한다. 메시마다 개별 드로우 콜을 사용한다.

## 과제

- LMS 과제 기간 종료 · 2026-10-01 10:00
- [LMS 과제 원문](https://jungle-lms.krafton.com/learning/1451)
- [팀 저장소](https://github.com/rurain7763/WEEK5TEAM7) · 로컬 폴더 `WEEK5TEAM7`

## 개인 구현

- BVH를 사용해 프러스텀 컬링과 마우스 피킹 후보를 줄였다.
- 렌더링 상태와 트랜스폼을 캐싱하고, 렌더 프록시와 메모리 풀로 렌더 정보 갱신을 개선했다.
- 엔진 프로파일링과 부하 테스트 씬, 에디터 UI를 숨기는 렌더링 모드를 추가했다.

## 핵심 코드

BVH 노드의 AABB가 시야 밖이면 순회를 건너뛴다. 원본 `WEEK5TEAM7/World.cpp`.

```cpp
int32 CollisionResult = outCollector.Frustum.Intersects(CurrentNode->BoundingBox);
if (CollisionResult == -1)
{
    continue;
}
```
