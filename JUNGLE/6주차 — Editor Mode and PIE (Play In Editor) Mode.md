**주제** — Editor와 PIE 월드의 생명주기를 분리하고, World–Level–Actor–Component 구조를 사용한다.

## 과제

- LMS 과제 기간 종료 · 2026-10-08 10:00
- [LMS 과제 원문](https://jungle-lms.krafton.com/learning/1682)
- [팀 저장소](https://github.com/rurain7763/WEEK6TEAM6) · 로컬 폴더 `WEEK6TEAM6`

## 개인 구현

- 에디터 월드에서 런타임 월드를 복제해 PIE를 실행하고 종료할 수 있도록 연결했다.
- 메모리 아카이브를 이용한 씬 복제와 GUID 기반 씬 계층 저장·복원을 구현했다.
- 렌더 그래프 기반 후처리로 높이 안개, 깊이 미리보기, FXAA를 추가했다.

## 핵심 코드

액터의 데이터를 메모리 아카이브에 쓰고 복제 객체에 역직렬화한다. 원본 `WEEK6TEAM6/World.cpp`.

```cpp
FDuplicatedDataWriter DuplicatedDataWriter(ObjectMap);
Actor->Serialize(DuplicatedDataWriter);
DuplicatedDataWriter.Commit();
FDuplicatedDataReader DuplicatedDataReader(ObjectMap, DuplicatedDataWriter.GetSerializedObjects(), DuplicatedDataWriter.GetData());
Duplicated->Deserialize(DuplicatedDataReader);
DuplicatedDataReader.Commit();
```
