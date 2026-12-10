**주제** — Forward Shading으로 여러 종류의 광원을 처리하고, 정점·픽셀 조명과 타일 라이트 컬링을 구현한다.

## 과제

- LMS 과제 기간 종료 · 2026-10-15 10:00
- [팀 저장소](https://github.com/rurain7763/WEEK7TEAM5) · 로컬 폴더 `WEEK7TEAM5`

### 필수 조건

- Ambient·Directional·Point·Spot 광원을 구현하고 에디터에서 아이콘과 범위·방향을 시각화한다.
- 하나의 조명 셰이더에서 Gouraud·Lambert·Blinn–Phong을 구현하고 Unlit을 포함한 뷰 모드를 제공한다.
- Forward Shading에서 라이트 컬링을 적용해 조명 계산에 필요한 광원을 선별한다.

## 개인 구현

- 다중 광원과 에디터 편집을 확장하고, 뷰포트별로 조명 계산 단계와 셰이딩 모델을 선택하게 했다.
- 탄젠트 공간 노멀 매핑과 스페큘러 맵, 머티리얼 텍스처 바인딩을 추가했다.
- 깊이 프리패스와 컴퓨트 셰이더를 연결해 타일마다 영향을 주는 광원 목록을 만들었다.
- **머티리얼과 디버그 뷰** — 콘텐츠 브라우저에서 머티리얼을 생성·편집할 수 있게 하고, 다중 렌더 타깃과 월드 노멀 미리보기 모드를 추가했다.

## 개인 구현 핵심 코드

광원을 뷰 공간으로 변환한 뒤 타일의 최소·최대 깊이와 네 측면 평면에 대해 검사한다. 원본 `Assets/Shaders/LightCulling.hlsl`.

```hlsl
if (light.type == 1)
{
    float4 view_position = mul(float4(light.position, 1.0), view_matrix);
    float depth = view_position.z;

    if (depth - light.range > max_depth || depth + light.range < min_depth)
    {
        continue;
    }

    bool skip = false;
    for (int j = 0; j < 4; j++)
    {
        if (dot(planes[j].normal, view_position.xyz) < -light.range)
        {
            skip = true;
            break;
        }
    }

    if (skip)
    {
        continue;
    }
}
```

## 팀 구현

### 정적 메시 탄젠트 생성

삼각형의 위치와 UV 차이로 얻은 탄젠트·바이탄젠트를 세 정점에 누적한다. 개인 구현의 노멀 매핑에 필요한 메시 데이터다.

코드 출처 · `WEEK7TEAM5/FStaticMeshBuilder.cpp` (팀 구현 당시 이력)

```cpp
const FVector FaceT = (E1 * Dv2 - E2 * Dv1) * InvR;
const FVector FaceB = (E2 * Du1 - E1 * Du2) * InvR;

TangentSums[Index0] += FaceT;
TangentSums[Index1] += FaceT;
TangentSums[Index2] += FaceT;

BitangentSums[Index0] += FaceB;
BitangentSums[Index1] += FaceB;
BitangentSums[Index2] += FaceB;
```

## 기능별 실행 스크린샷

### 스포트라이트 배치 및 선택

생성한 SpotLightActor를 선택해 SpotLightComponent와 색상 설정을 확인했다.

![[JUNGLE/프로젝트 스크린샷/week07-spotlight-settings.jpg]]

### 강도와 거리 감쇠

속성 패널에서 강도, 반경, 감쇠와 내부 콘 각도를 확인할 수 있다.

![[JUNGLE/프로젝트 스크린샷/week07-spotlight-cone.jpg]]
