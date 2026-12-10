**주제** — 정적 메시 5만 개 규모의 씬에서 렌더링과 마우스 피킹 성능을 측정·개선한다. 메시마다 개별 드로우 콜을 사용한다.

## 과제

- LMS 과제 기간 종료 · 2026-10-01 10:00
- [팀 저장소](https://github.com/rurain7763/WEEK5TEAM7) · 로컬 폴더 `WEEK5TEAM7`

### 필수 조건

- 표준 메시와 씬을 사용해 약 5만 개의 정적 메시 컴포넌트를 렌더링하고 정확한 마우스 피킹을 구현한다.
- 해상도, FPS와 프레임 시간, 마지막·누적 피킹 시간, 피킹 횟수를 화면에 표시한다.
- 메시마다 개별 드로우 콜을 사용하고, 물체가 시야 안팎으로 움직일 수 있는 조건에서 실시간으로 처리한다.
- 평가는 렌더링과 피킹 시간 순위를 합산한다.

## 개인 구현

- BVH를 사용해 프러스텀 컬링과 마우스 피킹 후보를 줄였다.
- 렌더링 상태와 트랜스폼을 캐싱하고, 렌더 프록시와 메모리 풀로 렌더 정보 갱신을 개선했다.
- 엔진 프로파일링과 부하 테스트 씬, 에디터 UI를 숨기는 렌더링 모드를 추가했다.

## 개인 구현 핵심 코드

시야 밖 노드는 하위 트리까지 건너뛴다. 완전히 포함된 노드나 리프는 렌더링 큐에 넘기고, 나머지는 자식 노드를 검사한다. 원본 `WEEK5TEAM7/World.cpp`.

```cpp
TArray<FBVHNode*> NodeStack;
NodeStack.Add(mBVH.GetRootNode());
while (NodeStack.Num() > 0)
{
    FBVHNode* CurrentNode = NodeStack.Last();
    NodeStack.Pop();

    if (CurrentNode == nullptr)
    {
        continue;
    }

    int32 CollisionResult = outCollector.Frustum.Intersects(CurrentNode->BoundingBox);
    if (CollisionResult == -1)
    {
        continue;
    }

    if (CollisionResult == 1 || CurrentNode->IsLeaf())
    {
        for (int32 i = 0; i < CurrentNode->ItemRange.Count; ++i)
        {
            UPrimitiveComponent* Object = mBVH.GetPayload(CurrentNode->ItemRange.Offset + i);
            Object->Render(outCollector);
        }
    }
    else
    {
        NodeStack.Add(CurrentNode->Left);
        NodeStack.Add(CurrentNode->Right);
    }
}
```

## 팀 구현

### Hi-Z 오클루전 컬링

화면에 투영한 바운딩 박스 크기로 밉을 고르고 네 모서리의 깊이를 읽어 가림 판단에 사용한다.

코드 출처 · `Assets/Shaders/HiZCulling.hlsl` (팀 구현 당시 이력)

```hlsl
float lod = clamp(ceil(log2(max(maxDim, 1.0f))), 0.0f, (float)MaxMipLevel);

// Sample the 4 corners of the bounding box at mip lod
float d0 = HiZTexture.SampleLevel(PointClampSampler, float2(minU, minV), lod).r;
float d1 = HiZTexture.SampleLevel(PointClampSampler, float2(maxU, minV), lod).r;
float d2 = HiZTexture.SampleLevel(PointClampSampler, float2(minU, maxV), lod).r;
float d3 = HiZTexture.SampleLevel(PointClampSampler, float2(maxU, maxV), lod).r;

float maxDepth = max(max(d0, d1), max(d2, d3));
```

## 기능별 실행 스크린샷

### 정적 메시 50,000개 성능 HUD

Test_50000 씬을 연 화면이다. 해상도, FPS, 프러스텀 컬링 상태, Hi-Z 제외 수와 피킹 집계 항목이 표시된다.

![[JUNGLE/프로젝트 스크린샷/week05-benchmark.jpg]]
