**주제** — MVP 변환과 3D 카메라를 구현하고, 프리미티브 피킹·기즈모 편집·씬 저장과 복원을 지원한다.

## 과제

- LMS 과제 기간 종료 · 2026-09-10 10:00
- [팀 저장소](https://github.com/ShinYongJun02/WEEK2TEAM3) · 로컬 폴더 `WEEK2TEAM3`

### 필수 조건

- MVP 변환을 버텍스 셰이더에 적용하고, 키보드와 마우스로 카메라를 이동·회전한다.
- 기본 프리미티브를 배치하고, 화면 좌표를 3D 레이로 변환해 오브젝트를 선택한다.
- 선택 오브젝트를 강조하고 월드·로컬 축을 표시한다. 기즈모와 속성 창에서 변형하고 씬을 저장·복원한다.
- UObject를 기반으로 엔진 오브젝트 관리 구조를 구축한다.

## 개인 구현

- 화면 입력을 월드 레이로 변환하고 가장 가까운 프리미티브를 선택했다.
- 프리미티브 생성과 리소스 관리, UObject 메모리 및 UUID 관리 기반을 구현했다.
- 직교 카메라, 월드 그리드, 선택 외곽선과 기즈모 조작을 추가했다.
- **엔진 생명주기** — 렌더러 창 크기 변경 처리를 연결하고 종료 시 관리 중인 UObject를 정리하도록 했다.

## 개인 구현 핵심 코드

교차 거리가 음수인 경우를 제외하고, 후보 중 가장 작은 거리와 오브젝트 인덱스를 유지한다. 원본 `WEEK2TEAM3/main.cpp`.

```cpp
float closestT = FLT_MAX;
for (int i = 0; i < GUObjectArray.size(); i++)
{
    if (!GUObjectArray[i]->IsA<UPrimitiveComponent>())
    {
        continue;
    }

    UPrimitiveComponent* SelectedObject = static_cast<UPrimitiveComponent*>(GUObjectArray[i]);
    float t = SelectedObject->CheckIntersection(ray);
    if (t >= 0.0f && t < closestT)
    {
        closestT = t;
        SelectedObjectIndex = SelectedObject->InternalIndex;
    }
}
```

## 팀 구현

### 피킹 전 AABB 검사

개인 구현의 월드 레이 피킹에 더해, 큐브는 로컬 공간 경계 상자와 교차하지 않는 레이를 삼각형 검사 전에 제외한다.

코드 출처 · `WEEK2TEAM3/UCubeComp.cpp` (팀 구현 당시 이력)

```cpp
if (!(FRay::CheckAABB(LocalRay, StaticMesh.get()->MinVertex, StaticMesh.get()->MaxVertex)))
{
	return false;
}
```

### 에디터 씬 불러오기

씬 이름이 입력되어 있으면 해당 씬을 불러오고 이전 오브젝트 선택을 해제한다.

코드 출처 · `WEEK2TEAM3/main.cpp` (팀 구현 당시 이력)

```cpp
if (!SceneName.empty())
{
	USceneManager::LoadScene(resourceManager, SceneName);
	SelectedObjectIndex = -1;
}
```

## 기능별 실행 스크린샷

### 레이 피킹과 이동 기즈모

뷰포트의 큐브를 클릭해 흰색 선택 외곽선과 이동 기즈모가 표시되는 장면을 캡처했다. 왼쪽 Details Panel에서 트랜스폼을 확인할 수 있다.

![[JUNGLE/프로젝트 스크린샷/week02-picking.jpg]]
