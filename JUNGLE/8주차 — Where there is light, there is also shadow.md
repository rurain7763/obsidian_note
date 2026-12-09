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

## 핵심 코드

수신점과 평균 차폐물 깊이의 차이가 클수록 필터 반경이 커진다. 원본 `Resources/Shader/LightEvaluation.hlsli`.

```hlsl
float FilterRadiusWorld = Light.SourceSize * max(ReceiverDepth - AverageBlockerDepth, 0.0f) / max(AverageBlockerDepth, 0.0001f);
```
