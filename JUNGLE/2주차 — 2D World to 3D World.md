**주제** — MVP 변환과 3D 카메라를 구현하고, 프리미티브 피킹·기즈모 편집·씬 저장과 복원을 지원한다.

## 과제

- LMS 과제 기간 종료 · 2026-09-10 10:00
- [LMS 과제 원문](https://jungle-lms.krafton.com/learning/1444)
- [팀 저장소](https://github.com/ShinYongJun02/WEEK2TEAM3) · 로컬 폴더 `WEEK2TEAM3`

## 개인 구현

- 화면 입력을 월드 레이로 변환하고 가장 가까운 프리미티브를 선택했다.
- 프리미티브 생성과 리소스 관리, UObject 메모리 및 UUID 관리 기반을 구현했다.
- 직교 카메라, 월드 그리드, 선택 외곽선과 기즈모 조작을 추가했다.

## 핵심 코드

최근접 레이 교차만 선택 대상으로 갱신한다. 원본 `WEEK2TEAM3/main.cpp`.

```cpp
float t = SelectedObject->CheckIntersection(ray);
if (t >= 0.0f && t < closestT)
{
    closestT = t;
    SelectedObjectIndex = SelectedObject->InternalIndex;
}
```
