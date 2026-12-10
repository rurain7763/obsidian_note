**주제** — 스프라이트·메시 파티클과 모듈형 이미터를 에디터에서 편집하고, 반투명 렌더링과 덤프 진단을 다룬다.

## 과제

- LMS 과제 기간 종료 · 2026-11-19 10:00
- [팀 저장소](https://github.com/rurain7763/WEEK12TEAM6) · 로컬 폴더 `WEEK12TEAM6`

### 필수 조건

- 파티클 에디터에서 스프라이트·메시 이미터와 생성·수명·위치·속도·색상·크기 모듈을 구성한다.
- Particle System Component를 월드에 배치하고 반투명 렌더링, Show Flag, 통계를 지원한다.
- 크래시 미니덤프와 디버그 심볼을 활용해 충돌을 진단한다. 커브 에디터는 선택 사항이다.

## 개인 구현

- 파티클 시스템 에셋 직렬화와 에디터 연동을 추가했다.
- 원통 위치, 원뿔 속도, 속도 기반 크기 등 파티클 모듈을 구현하고 반투명 통합 셰이더에 파티클 조명을 추가했다.
- Windows 충돌 미니덤프 저장과 심볼 서버 연동을 구현했다.
- **파티클 시연** — 박스·구형 위치 모듈을 추가하고, 입력·이동·이벤트 테스트 스크립트를 연결한 파티클 전시관 씬을 구성했다. 런타임 초기 구현은 [[11주차 — Let's go, move!#마감 후 후속 구현 · 파티클 런타임]]에 기록했다.

## 개인 구현 핵심 코드

원뿔의 각도 범위를 제한하고 직교 기저에서 방향을 샘플링한다. 방향을 정규화한 뒤 속력을 적용하고 시뮬레이션 공간으로 변환한다. 원본 `Source/Runtime/Particle/Modules/ParticleModuleVelocityCone.cpp`.

```cpp
void UParticleModuleVelocityCone::Spawn(const FSpawnContext& Ctx)
{
    float SafeOuterRadius = FMath::Min(OuterAngle, 90.f);
    float SafeInnerAngle = FMath::Clamp(InnerAngle, 0.f, SafeOuterRadius);

    float InnerRadius = tan(FMath::DegreesToRadians(SafeInnerAngle));
    float OuterRadius = tan(FMath::DegreesToRadians(SafeOuterRadius));

    FVector ForwardAxis, RightAxis, UpAxis;
    FVector::BuildOrthonormalBasis(Direction, ForwardAxis, RightAxis, UpAxis);

    float RndRotation = FRandomStream::FRandRange(0.f, 2.f * PI);
    float RndRadius = FRandomStream::FRandRange(InnerRadius, OuterRadius);

    FVector Result = ForwardAxis + (RightAxis * cos(RndRotation) + UpAxis * sin(RndRotation)) * RndRadius;
    Result = Result.Normalized();

    Ctx.Particle->Velocity = Ctx.Emitter->EmitterToSimulate.TransformVector(Result * Speed);
}
```

## 마감 후 후속 구현 · PhysX와 래그돌

11월 22일, 같은 저장소에 PhysX 물리 씬과 래그돌 시뮬레이션을 통합했다. 스켈레톤과 물리 에셋을 연결하고, 테스트 액터에서 본과 물리 바디의 위치·회전을 비교하고 조인트 상태를 점검할 수 있게 했다. 13주차의 물리 과제와 이어지는 작업이다.

## 팀 구현

### 메시 파티클 AABB 충돌

메시 파티클의 월드 바운드로 박스 스윕을 수행하고 처음부터 겹친 접촉을 걸러낸다.

코드 출처 · `Source/Runtime/Particle/Modules/ParticleModuleCollision.cpp` (현재 로컬 체크아웃)

```cpp
const FVector Center = (WorldBox.Min + WorldBox.Max) * 0.5f;
const FVector Extent = (WorldBox.Max - WorldBox.Min) * 0.5f;
CenterOffset = Center - WorldStart;

bHit = World->GetPhysicsScene().SweepSingleByShape(*World, FCollisionShape::MakeBox(Extent), Center, WorldDelta,
	FRotator(0.f, 0.f, 0.f), Component->GetOwner(), Hit);

// 시작부터 겹친 경우는 반사하면 표면에 갇히므로 충돌로 보지 않는다
if (bHit && (Hit.bStartPentrating || Hit.Time <= 0.f))
{
	bHit = false;
}
```

## 기능별 실행 스크린샷

### Ember & Smoke 파티클

파티클 모듈 갤러리를 실행해 불꽃 위로 연기가 퍼지는 장면을 담았다.

![[JUNGLE/프로젝트 스크린샷/week12-particle-gallery.jpg]]
