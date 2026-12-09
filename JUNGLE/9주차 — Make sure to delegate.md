**주제** — LuaJIT, 델리게이트, 코루틴, 충돌 이벤트를 이용해 시작·종료·재시작·점수가 있는 게임을 만든다.

## 과제

- LMS 과제 기간 종료 · 2026-10-27 10:00
- [LMS 과제 원문](https://jungle-lms.krafton.com/learning/1853)
- [팀 저장소](https://github.com/HyeokJo/Week09_Team3) · 로컬 폴더 `Week09_Team3`

## 개인 구현

- 멀티캐스트 델리게이트와 TSparseArray를 구현했다.
- Lua 코루틴 스케줄러를 에디터에 연결하고 대기 조건, 재개 및 중단을 처리했다.
- Lua 입력, 레벨 전환, 액터 스폰과 컴포넌트 검색을 바인딩하고 체력 HUD를 연결했다.

## 핵심 코드

대기 조건이 끝나지 않은 코루틴은 이번 틱에서 재개하지 않는다. 원본 `Source/Runtime/Lua/LuaCoroutineScheduler.cpp`.

```cpp
if (Task->Condition && !Task->Condition->IsComplete(DeltaTime))
{
    continue;
}
sol::protected_function_result Result = Task->Coroutine();
```
