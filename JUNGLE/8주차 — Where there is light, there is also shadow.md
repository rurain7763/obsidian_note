**주제** — 방향광·점광원·스폿광의 섀도우 매핑을 구현하고, 그림자 필터링과 바이어스 문제를 다룬다.

## 과제

- LMS 과제 기간 종료 · 2026-10-22 10:00
- [팀 저장소](https://github.com/Kimyoungkyun-jg/week8team7) · 로컬 폴더 `week8team7`

### 필수 조건

- 방향광에는 직교 투영 섀도우 맵 1장, 스폿광에는 원근 투영 1장, 점광원에는 여섯 방향의 맵을 사용한다.
- 여러 광원과 움직이는 오브젝트를 지원하고, 오브젝트별 그림자 생성·수신 설정을 제공한다.
- 에디터에서 섀도우 맵 해상도를 바꾸고 깊이 맵을 확인할 수 있게 한다.
- PCF로 그림자 경계를 부드럽게 처리하고 바이어스에 따른 아티팩트를 다룬다.

## 개인 구현

- 광원별 깊이 패스와 섀도우 맵 아틀라스를 포워드 조명에 연결했다.
- 방향광 캐스케이드 섀도우 맵과 PCF 필터링을 구현하고, 분할과 광원별 품질 설정을 개선했다.
- PCSS에서 차폐물 깊이와 광원 크기에 따라 필터 반경을 계산하고 Poisson 표본을 픽셀마다 회전시켰다.

## 개인 구현 핵심 코드

차폐물이 없으면 완전히 밝은 값을 반환한다. 차폐물이 있으면 반그림자 반경을 아틀라스 UV 단위로 변환해 PCF를 호출한다. 원본 `Resources/Shader/LightEvaluation.hlsli`.

```hlsl
float2 LocalToAtlasUV = Shadow.AtlasRect.zw / AtlasSize;
float2 SearchRadiusUV = SearchRadiusLocalUV * LocalToAtlasUV;

// Blocker를 탐색한다.
float AverageBlockerDepth;
if (!FindAverageBlockerDepth(Coordinates, SearchRadiusUV, DepthBias, Shadow, true, Atlas, PointSampler, AverageBlockerDepth))
{
    return 1.0f;
}

// 월드 반 그림자의 반지름을 구한다.
float FilterRadiusWorld = Light.SourceSize * max(ReceiverDepth - AverageBlockerDepth, 0.0f) / max(AverageBlockerDepth, 0.0001f);

// 반 그림자를 UV 좌표계로 변경한다.
float FilterRadiusLocalUV = FilterRadiusWorld / (2.0f * ReceiverDepth);
float2 FilterRadiusUV = FilterRadiusLocalUV * LocalToAtlasUV;

return PCF(PoissonSampleCount, Coordinates, FilterRadiusUV, DepthBias, Atlas, Shadow.AtlasIndex, ShadowSampler);
```

## 팀 구현

### 쿼드트리 섀도우 아틀라스 배치

요청 크기와 노드 크기가 일치하면 노드를 점유하고 아틀라스에 사용할 사각형 좌표를 반환한다.

코드 출처 · `Source/Runtime/Math/QuadTree.cpp` (현재 로컬 체크아웃)

```cpp
if (SquareSize == Nodes[NodeIndex].Size)
{
	Nodes[NodeIndex].bOccupied = true;
	OutRect.X = static_cast<float>(Nodes[NodeIndex].X);
	OutRect.Y = static_cast<float>(Nodes[NodeIndex].Y);
	OutRect.Width = static_cast<float>(SquareSize);
	OutRect.Height = static_cast<float>(SquareSize);

	return true;
}
```

## 기능별 실행 스크린샷

### PCF·PCSS 그림자 테스트 씬

Demo_5_PCF_PCSS 씬의 뷰포트 확대. 가림 물체에서 뻗는 그림자와 떠 있는 구체 아래의 그림자 경계를 확인할 수 있다.

![[JUNGLE/프로젝트 스크린샷/week08-pcf-pcss.png]]
