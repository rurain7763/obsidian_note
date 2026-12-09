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
- **차량·지형 테스트 씬** — 별도 Git 이력에서 차량으로 지형을 테스트하는 `LandscapeVehicleTest.scene`을 추가했다. 현재 체크아웃의 이력에는 이 변경이 포함되어 있지 않다.

## 핵심 코드

연속 LOD의 정수부로 인덱스 버퍼를 고르고 소수부를 보간값으로 쓴다. 이웃 청크의 LOD를 셰이더 상수에 전달한다. 원본 `Source/Runtime/Landscape/LandscapeRender.cpp`.

```cpp
float ContinuousLOD = CalcLODFromView(View.CameraPosition);
if (ContinuousLOD < 0.f)
{
    return;
}

int32 LOD = static_cast<int32>(ContinuousLOD);
float MorphAlpha = ContinuousLOD - LOD;

FVertexBuffer* TargetVertexBuffer = SharedBuffers->VertexBuffer.get();
FIndexBuffer* TargetIndexBuffer = SharedBuffers->GetIndexBuffer(LOD);
if (!TargetVertexBuffer || !TargetIndexBuffer)
{
    return;
}

float LeftNeighborLOD = GetNeighborLODFromOffset(View.CameraPosition, -1, 0);
LeftNeighborLOD = LeftNeighborLOD >= 0 ? LeftNeighborLOD : LOD;

float RightNeighborLOD = GetNeighborLODFromOffset(View.CameraPosition, 1, 0);
RightNeighborLOD = RightNeighborLOD >= 0 ? RightNeighborLOD : LOD;

float UpNeighborLOD = GetNeighborLODFromOffset(View.CameraPosition, 0, -1);
UpNeighborLOD = UpNeighborLOD >= 0 ? UpNeighborLOD : LOD;

float BotNeighborLOD = GetNeighborLODFromOffset(View.CameraPosition, 0, 1);
BotNeighborLOD = BotNeighborLOD >= 0 ? BotNeighborLOD : LOD;

VertexFactory.LandscapeConstants.LOD = LOD;
VertexFactory.LandscapeConstants.MorphAlpha = MorphAlpha;
VertexFactory.LandscapeConstants.LeftNeighborLOD = LeftNeighborLOD;
VertexFactory.LandscapeConstants.RightNeighborLOD = RightNeighborLOD;
VertexFactory.LandscapeConstants.UpNeighborLOD = UpNeighborLOD;
VertexFactory.LandscapeConstants.BotNeighborLOD = BotNeighborLOD;
```

## 프로젝트 스크린샷

LandscapeActor와 NavMesh 관련 액터가 로드된 Main.scene 편집 화면. 지형 LOD 시각화는 포함되지 않았다.

![[JUNGLE/프로젝트 스크린샷/week14.jpg]]
