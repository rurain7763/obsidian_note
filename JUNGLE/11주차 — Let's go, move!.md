**주제** — FBX 애니메이션의 본 포즈를 재생·블렌딩하고, 상태 머신, Anim Notify, 시퀀스 뷰어와 GPU 스키닝을 구현한다.

## 과제

- LMS 과제 기간 종료 · 2026-11-12 10:00
- [LMS 과제 원문](https://jungle-lms.krafton.com/learning/1857)
- [팀 저장소](https://github.com/rurain7763/WEEK11TEAM3) · 로컬 폴더 `WEEK11TEAM3`

## 개인 구현

- 애니메이션 상태 전이에 Trigger와 Exit Time 조건을 추가했다.
- NotifyState의 시작·진행·종료, 타임라인 편집 및 직렬화, Lua 콜백을 구현했다.
- BlendSpace 플레이어에 Notify를 연결하고 스켈레탈 메시의 그림자 패스에 GPU 스키닝을 추가했다.

## 핵심 코드

상태 전이 파라미터가 주어진 조건을 만족하는지 평가한다. 원본 `Source/Runtime/Animation/AnimNodes/AnimNode_StateMachine.cpp`.

```cpp
if (!Transition.Condition.Evaluate(Param))
{
    continue;
}
```
