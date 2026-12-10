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

## 개인 구현 핵심 코드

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

## 팀 구현

### Recast/Detour 경로 탐색

시작·도착 폴리곤 사이의 경로를 찾고 탐색에 실패하거나 결과가 비어 있으면 실패를 반환한다.

코드 출처 · `Source/Runtime/NavigationSystem/NavMesh/PImplRecastNavMesh.cpp` (현재 로컬 체크아웃)

```cpp
const dtStatus PathStatus = SharedNavQuery->findPath(StartPoly, EndPoly, StartOnMesh, EndOnMesh, &Filter, Polys, &NumPolys, MaxPathPolys);
if (dtStatusFailed(PathStatus) || NumPolys == 0)
{
	return ENavigationQueryResult::Fail;
}
```

### 탑다운 클릭 이동

기존 이동을 취소하고 폰의 현재 위치에서 새 목표까지 경로를 질의한다. 성공한 경로를 이동 컴포넌트에 전달한다.

코드 출처 · `Source/Runtime/AIModule/AIBlueprintHelperLibrary.cpp` (현재 로컬 체크아웃)

```cpp
PathFollowing->AbortMove();

FPathFindingQuery Query;
Query.StartLocation = Pawn->GetActorLocation();
Query.EndLocation = Goal;
const FPathFindingResult Result = NavSys->FindPathSync(Query);
if (Result.IsSuccessful())
{
	// 부분 경로(목표에 못 닿음)도 받는다. 갈 수 있는 가장 가까운 곳까지 간다.
	PathFollowing->RequestMove(Result.Path);
}
```

### 지형 레이어 가중치 리샘플링

웨이트맵 해상도를 바꿀 때 인접한 네 텍셀의 채널별 가중치를 보간한다.

코드 출처 · `Source/Runtime/Landscape/Landscape.cpp` (현재 로컬 체크아웃)

```cpp
const float TopWeight = FMath::Lerp(TL, TR, SourceX - Left);
const float BottomWeight = FMath::Lerp(BL, BR, SourceX - Left);
Result[(Y * Width + X) * WeightmapPixelSize + Channel] =
    static_cast<uint8>(roundf(FMath::Lerp(TopWeight, BottomWeight, SourceY - Top)));
```

## 기능별 실행 스크린샷

### 지형 재질 렌더링

SplatTest에서 암석, 초지, 물가가 만나는 구간을 확인했다.

![[JUNGLE/프로젝트 스크린샷/week14-landscape-splat.jpg]]
