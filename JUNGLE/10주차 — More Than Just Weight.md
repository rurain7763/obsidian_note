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
- **FBX 연동** — 누락된 FBX 라이브러리를 포함했다. 마감 후인 11월 6일에는 FBX 임포터에 미터 단위 변환을 추가했다. 앞선 임포터와 모델 캐시 초기 구현은 [[9주차 — Make sure to delegate#마감 후 후속 구현 · FBX와 모델 캐시]]에 기록했다.

## 개인 구현 핵심 코드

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

## 마감 후 후속 구현 · 애니메이션 그래프와 BlendSpace1D

11월 10일, 같은 저장소에 애니메이션 그래프, BlendSpace1D 런타임과 편집기를 추가했다. 입력 위치가 두 키 사이에 있으면 두 애니메이션의 보간 가중치를 반환하고, 범위 끝에서는 가장 가까운 끝 샘플을 사용한다.

**샘플 가중치 계산 · `Source/Runtime/Animation/BlendSpace1D.cpp`**

```cpp
bool UBlendSpace1D::GetSamples(const FVector& Position, FBlendSampleData* OutSampleDatas, int32& OutSampleCount)
{
    if (Samples.IsEmpty())
    {
        return false;
    }

    for (int32 i = 0; i < Samples.Num() - 1; i++)
    {
        FBlendSample& A = Samples[i];
        FBlendSample& B = Samples[i + 1];

        if (Position.X >= A.SampleValue.X && Position.X <= B.SampleValue.X)
        {
            float Alpha = (Position.X - A.SampleValue.X) / (B.SampleValue.X - A.SampleValue.X);

            OutSampleCount = 2;
            OutSampleDatas[0] = FBlendSampleData{ A.Animation, 1.f - Alpha };
            OutSampleDatas[1] = FBlendSampleData{ B.Animation, Alpha };
            return true;
        }
    }

    FBlendSample& Front = Samples.Front();
    FBlendSample& Last = Samples.Last();

    if (Position.X <= Front.SampleValue.X)
    {
        OutSampleCount = 1;
        OutSampleDatas[0] = FBlendSampleData{ Front.Animation, 1.f };
        return true;
    }
    else if (Position.X >= Last.SampleValue.X)
    {
        OutSampleCount = 1;
        OutSampleDatas[0] = FBlendSampleData{ Last.Animation, 1.f };
        return true;
    }

    return false;
}
```

## 팀 구현

### 스켈레탈 메시 표시 플래그

뷰포트 수집 단계에서 스켈레탈 메시 표시 옵션이 꺼져 있으면 스키닝을 사용하는 프록시를 제외한다.

코드 출처 · `Source/Editor/Rendering/ViewportRenderCollector.cpp` (팀 구현 당시 이력)

```cpp
if (!Scene.PrimitiveFlags[i]) continue;
if (!bDrawSkeletalMeshes && Scene.Proxies[i]->IsUsingSkinning()) continue;
UPrimitiveComponent* Primitive = Scene.Proxies[i]->GetComponent();
```

### 데칼 수신 재질의 블렌딩 모드

팀원이 추가한 블렌딩 모드에 따라 기존 표면색과 데칼 색을 합성한다. 개인 구현의 데칼 렌더 경로에 이어진 변경이다.

코드 출처 · `Resources/Shader/UberLit.hlsl` (현재 로컬 체크아웃)

```hlsl
SurfaceColor.rgb = BlendPremultipliedColor(SurfaceColor.rgb, DecalColor.rgb, DecalColor.a, DecalColorBlendMode);
```

## 기능별 실행 스크린샷

### Decals 켜기

DecalProjectionDemo에서 바닥 이음새를 가로질러 얼룩 텍스처가 투영된다.

![[JUNGLE/프로젝트 스크린샷/week10-decal-projection.jpg]]

### Decals 끄기

같은 카메라 구도에서 Decals를 끄면 바닥의 얼룩이 사라진다.

![[JUNGLE/프로젝트 스크린샷/week10-decal-off.jpg]]
