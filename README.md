# ReflectProbe

IL Emit 기반 Reflection 가속 라이브러리. 런타임에 알게 된 이름으로 필드·프로퍼티를 읽고 쓰고, 생성자와 메서드를 호출한다.

설계는 [docs/design.md](https://github.com/kimminsu-123/ReflectProbe/blob/main/docs/design.md) 참고.

## 설치

```bash
dotnet add package ReflectProbe
```

`netstandard2.1` · `net8.0` 을 대상으로 한다.

## 사용법

```csharp
var probe = TypeProbe.Of<Player>();           // (타입, 범위)마다 1개만 만들어 재사용

// 이름 기반 (private 필드 포함). 값 타입은 박싱된다
probe[player, "_hp"] = 30;
object? hp = probe[player, "_hp"];
object? parentTag = probe[player, "_tag", 1]; // 이름이 같은 부모 멤버 (1 = 직속 부모)

// 인덱스 기반 : 이름 검색을 한 번만 한다
int index = probe.GetIndex("_hp");
probe.SetValue(player, index, 50);

// 강타입 : 박싱 없음. 반환된 델리게이트를 보관해서 쓴다
Getter<Player, int> getHp = probe.Getter<int>("_hp");
Setter<Player, int> setHp = probe.Setter<int>("_hp");

// 생성자 · 메서드
var create = probe.GetFactory<Func<int, int, Player>>();
var attack = probe.GetInvoker<Func<Player, int, int>>("Attack");
object? result = probe.Invoke(player, "Attack", 2);

// struct 는 RefSetter 로 원본을 바꾼다 (Setter 는 NotSupportedException)
RefSetter<Point, int> setX = TypeProbe.Of<Point>().RefSetter<int>("X");
setX(ref point, 5);

// 대상 1개에 묶어서 쓰기
var view = new ObjectProbe(player);
view["_hp"] = 10;
```

- `TValue` 는 멤버 타입과 같거나 참조 변환 · 박싱이 되는 타입이어야 한다. `int` 멤버에 `Getter<float>` · `Getter<string>` 을 요청하면 만들 때 `InvalidCastException`.
- static 멤버는 target 을 무시한다 (`null` 가능).

## 벤치마크

i3-12100F, .NET 10.0.11, BenchmarkDotNet 0.15.8 에서 잰 평균값이다. 전체 결과, 측정 방법, 손익분기 계산은 [docs/benchmarks.md](https://github.com/kimminsu-123/ReflectProbe/blob/main/docs/benchmarks.md) 에 있다.

**값 읽기 1번** (int 필드, 접근자는 미리 만들어 둠)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/kimminsu-123/ReflectProbe/main/docs/images/bench-hit-read-dark.svg">
  <img alt="값 읽기 1번 막대 그래프. ReflectProbe 강타입 1.30 ns, 인덱스 5.43 ns, 이름 7.89 ns, FieldInfo.GetValue 6.43 ns, FastMember 8.03 ns" src="https://raw.githubusercontent.com/kimminsu-123/ReflectProbe/main/docs/images/bench-hit-read-light.svg" width="760">
</picture>

| 방식 | 시간 | 할당 |
|---|---:|---:|
| `FieldInfo.GetValue` (미리 찾아 둠) | 6.43 ns | 24 B |
| FastMember `accessor[obj, "name"]` | 8.03 ns | 24 B |
| ReflectProbe 이름 `probe[obj, "name"]` | 7.89 ns | 24 B |
| ReflectProbe 인덱스 `probe.GetValue(obj, i)` | 5.43 ns | 24 B |
| **ReflectProbe 강타입 `Getter<int>`** | **1.30 ns** | **0 B** |

**타입마다 처음 한 번 드는 비용** (필드 4개 타입)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/kimminsu-123/ReflectProbe/main/docs/images/bench-creation-dark.svg">
  <img alt="타입마다 처음 드는 비용 막대 그래프. 생성은 ReflectProbe 19.3 µs, FastMember 217.3 µs. 생성과 첫 읽기는 ReflectProbe 이름 199.0 µs, 강타입 65.1 µs, FastMember 350.3 µs" src="https://raw.githubusercontent.com/kimminsu-123/ReflectProbe/main/docs/images/bench-creation-light.svg" width="760">
</picture>

| 방식 | 생성 | 생성 + 첫 읽기 |
|---|---:|---:|
| FastMember `TypeAccessor.Create` | 217.3 µs | 350.3 µs |
| ReflectProbe `TypeProbe.Of` | 19.3 µs | 199.0 µs (강타입 65.1 µs) |

**실제 워크로드** (public 모델)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/kimminsu-123/ReflectProbe/main/docs/images/bench-workload-dark.svg">
  <img alt="실제 워크로드 막대 그래프. Reflection 대비 객체 덤프 ReflectProbe 0.91배, 값 감시 ReflectProbe 0.81배, 멤버 목록 캐싱 Reflection 0.79배" src="https://raw.githubusercontent.com/kimminsu-123/ReflectProbe/main/docs/images/bench-workload-light.svg" width="760">
</picture>

| 방식 | 객체 덤프 (Large) | 값 감시 (N=1000) |
|---|---:|---:|
| Reflection (객체마다 `GetFields`) | 2,487 ns | 105.1 µs |
| Reflection, 멤버 목록 캐싱 | 2,372 ns | **82.5 µs** |
| FastMember | 2,362 ns | 94.0 µs |
| ReflectProbe | **2,272 ns** | 84.7 µs |

- 이득이 큰 것은 강타입 접근자다. 이름 기반은 미리 찾아 둔 `FieldInfo` 보다 빠르지 않다.
- 강타입이 Reflection 보다 이득이 되려면 한 멤버를 약 1만 2천 ~ 1만 5천 번 넘게 읽어야 한다 (생성 비용 포함).
- 호출마다 `TypeProbe.Of(type)` 로 찾으면 FastMember 보다 약 1.3배 느리다. 자주 쓰는 타입은 `TypeProbe` 를 들고 쓴다.

## 접근 범위

`TypeProbe.Of<T>(ProbeScope)` 로 정한다. 기본값은 public · non-public · instance · static 전부와 부모의 private 멤버까지다.
인덱서, `const`, 컴파일러가 만든 백킹 필드, ref · 포인터 · 함수 포인터 · ref struct 타입 멤버는 제외한다.
인터페이스의 static abstract · static virtual 멤버도 제외한다 (타입 인수 없이는 호출할 수 없다).

인터페이스를 대상으로 하면 상속한 인터페이스의 멤버까지 수집한다. 상속 관계가 없는 두 부모가 같은 이름의 멤버를 가지면
이름으로는 `AmbiguousMemberException`, 인덱스로는 둘 다 접근할 수 있다.

`Nullable<T>` 자체(`TypeProbe.Of<int?>()`)는 대상이 될 수 없다. `int?` 타입의 멤버는 지원한다.

## AOT 환경

동적 코드 생성이 안 되는 환경(IL2CPP, NativeAOT)에서는 Reflection 폴백으로 자동 전환한다. `TypeProbe.Mode` 로 확인한다.

| | Emit (CoreCLR · Mono) | Reflection 폴백 (IL2CPP 등) |
|---|---|---|
| 이름 · 인덱스 기반 | IL switch | `FieldInfo` · `MethodInfo` 호출 |
| 강타입 Getter / Setter | 박싱 없음 | 내부에서 박싱 |
| 강타입 Factory / Invoker | 전용 IL | 식 트리 인터프리터 |
| ref · 포인터 · ref struct 매개변수 델리게이트 | 지원 | `NotSupportedException` (대상을 `T` 로 받거나 object 기반 `GetInvoker` 사용) |
| 예외 종류 | 동일 (위 제한 제외) | 동일 (위 제한 제외) |

Unity WebGL(IL2CPP) 과 Unity Mono 에디터에서 확인했다. NativeAOT 는 확인하지 않았다.

### Unity Managed Stripping

Stripping Level 을 High 로 올리면 이름으로만 쓰는 멤버가 제거될 수 있다. `[Preserve]` 를 붙이거나 `Assets/link.xml` 에 적는다.

```xml
<linker>
  <assembly fullname="Assembly-CSharp">
    <type fullname="Player" preserve="all" />
  </assembly>
</linker>
```

## 구성

| 경로 | 내용 |
|---|---|
| `src/ReflectProbe` | 라이브러리 (`netstandard2.1;net8.0`) |
| `tests/ReflectProbe.Tests` | xUnit 테스트 (Emit) |
| `tests/ReflectProbe.Tests.Reflection` | 같은 테스트를 Reflection 폴백으로 실행 |
| `tests/run-matrix.ps1` | net8.0 · netstandard2.1 × Emit · Reflection 4회 실행 |
| `benchmarks/ReflectProbe.Benchmarks` | Reflection · FastMember · ReflectProbe 비교 (BenchmarkDotNet) |

## 라이선스

MIT
