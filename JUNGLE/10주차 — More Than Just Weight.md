**주제** — FBX SDK를 엔진에 연결해 스켈레탈 메시를 읽고, 본 가중치와 CPU 스키닝을 적용한다.

## 과제

- LMS 과제 기간 종료 · 2026-11-05 10:00
- [팀 저장소](https://github.com/rurain7763/WEEK10TEAM2) · 로컬 폴더 `Week10_Team2`

### 필수 조건

- FBX SDK를 통합하고 FBX에서 스켈레탈 메시, 본, 정점별 가중치를 읽는다.
- CPU 스키닝으로 레퍼런스 포즈를 렌더링한다. FBX에 Base Color나 노멀 텍스처가 있으면 머티리얼에 반영한다.
- SkeletalMesh Show Flag로 스켈레탈 메시 표시를 켜고 끌 수 있게 한다.

## 개인 구현

- 엔진에 데칼 렌더링과 에디터 편집을 추가하고 페이드 효과와 렌더링 통계를 연결했다.
- 서피스 프리패스의 깊이·오브젝트 마스크와 데칼 합성 경로를 구성했다.
- 데칼과 빌보드를 결합한 FakeSpotLight 액터를 추가하고 머티리얼 공유 및 로드 호환성을 수정했다.

## 핵심 코드

정렬된 렌더링 큐로 프리패스와 데칼 패스를 먼저 실행한다. 프리패스는 깊이와 오브젝트 마스크를 기록하고 이후 불투명 패스가 데칼 결과를 사용한다. 원본 `Source/Runtime/Render/SceneRenderer.cpp`.

```cpp
Renderer->RenderQueueSorting(RenderQueue, SceneView.ViewProjection, SceneView.Location);

RenderSurfacePrepass(SceneView, Settings, Targets);

RenderDecalPass(SceneView, World, Targets);

// 1. 불투명·반투명 Pass (Linear 씬 컬러)
RenderOpaquePass(SceneView, Settings, World, Targets, RenderQueue, Lighting.Directional);
```

**깊이·오브젝트 마스크 프리패스**

```cpp
void FSceneRenderer::RenderSurfacePrepass(const FSceneView& SceneView, const FSceneRenderSettings& Settings, const FSceneRenderTargets& Targets)
{
    FRenderingInfo PassInfo;
    PassInfo.ViewportSetting.Width = Targets.Width;
    PassInfo.ViewportSetting.Height = Targets.Height;

    FRenderingDesc& ObjectMaskDesc = PassInfo.ColorRenderTargets.AddDefaulted_GetRef();
    ObjectMaskDesc.Texture = Targets.ObjectMask.get();
    ObjectMaskDesc.LoadOp = ERenderTargetLoadOp::Clear;

    PassInfo.DepthStencil.Texture = Targets.Depth.get();
    PassInfo.DepthStencil.LoadOp = ERenderTargetLoadOp::Clear;
    PassInfo.DepthStencil.ClearValue.DepthClearValue = 1.0f;
    PassInfo.DepthStencil.ClearValue.StencilClearValue = 0;

    RenderCommand::BeginRenderPass(PassInfo);

    if (Settings.bDrawPrimitives)
    {
        Renderer->RenderSurface();
    }

    RenderCommand::EndRenderPass();
}
```
