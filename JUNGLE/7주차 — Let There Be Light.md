**주제** — Forward Shading으로 여러 종류의 광원을 처리하고, 정점·픽셀 조명과 타일 라이트 컬링을 구현한다.

## 과제

- LMS 과제 기간 종료 · 2026-10-15 10:00
- [LMS 과제 원문](https://jungle-lms.krafton.com/learning/1852)
- [팀 저장소](https://github.com/rurain7763/WEEK7TEAM5) · 로컬 폴더 `WEEK7TEAM5`

## 개인 구현

- 다중 광원과 에디터 편집을 확장하고, 뷰포트별로 조명 계산 단계와 셰이딩 모델을 선택하게 했다.
- 탄젠트 공간 노멀 매핑과 스페큘러 맵, 머티리얼 텍스처 바인딩을 추가했다.
- 깊이 프리패스와 컴퓨트 셰이더를 연결해 타일마다 영향을 주는 광원 목록을 만들었다.

## 핵심 코드

점광원의 영향 범위가 타일의 깊이 구간과 겹치지 않으면 제외한다. 원본 `Assets/Shaders/LightCulling.hlsl`.

```hlsl
float4 view_position = mul(float4(light.position, 1.0), view_matrix);
float depth = view_position.z;

if (depth - light.range > max_depth || depth + light.range < min_depth)
{
    continue;
}
```
