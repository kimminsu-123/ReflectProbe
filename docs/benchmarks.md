# 벤치마크 결과

ReflectProbe 1.0.0 기준으로 Reflection, [FastMember](https://github.com/mgravell/fast-member) 1.5.0, ReflectProbe 를 비교한 결과다.

## 측정 환경

| 항목 | 값 |
|---|---|
| CPU | Intel Core i3-12100F 3.30GHz (물리 4코어, 논리 8코어) |
| OS | Windows 11 (10.0.26300) |
| 런타임 | .NET 10.0.11, X64 RyuJIT x86-64-v3 |
| 도구 | BenchmarkDotNet 0.15.8, `[MemoryDiagnoser]` |
| 측정일 | 2026-12-03 ~ 12-04, 측정 중 다른 작업 없음 |

BenchmarkDotNet 이 만든 원본 보고서는 [docs/benchmarks/](benchmarks/) 에 있다 (Error, StdDev, Median 포함). 아래 표는 평균(Mean)만 옮겼다.

직접 실행 :

```bash
cd benchmarks/ReflectProbe.Benchmarks
dotnet run -c Release -- --filter "*Hit*"               # 히트 경로
dotnet run -c Release -- --filter "*Creation*"          # 최초 생성 비용
dotnet run -c Release -- --filter "*ConstructorMethod*" # 생성자, 메서드
dotnet run -c Release -- --filter "*ConcurrentHit*"     # 여러 스레드
dotnet run -c Release -- --filter "*Dump*" "*Watch*"    # 실제 워크로드
dotnet run -c Release -- concurrency                    # 동시 최초 생성의 중복, 예외 확인 (벤치마크 아님)
```

## 요약

- **강타입 접근자 (`Getter<T>`, `Setter<T>`, `GetInvoker<TDelegate>`) 가 가장 큰 이득이다.** 읽기 1.3 ~ 1.4 ns, 할당 0 B. 미리 찾아 둔 `FieldInfo.GetValue` (int 필드 6.4 ns, 24 B) 보다 약 5배 빠르다.
- **이름 기반 (`probe[obj, "name"]`) 은 Reflection, FastMember 와 비슷하다 (6 ~ 9 ns).** 미리 찾아 둔 `FieldInfo` / `PropertyInfo` 보다 빠르지 않다. 인덱스 기반은 이름 검색이 빠져 3 ~ 5 ns.
- **처음 만드는 비용은 FastMember 의 1/11 ~ 1/14.** 필드 4개 타입에서 `TypeProbe.Of` 19.3 µs, `TypeAccessor.Create` 217.3 µs. 첫 읽기까지 포함하면 199 µs 와 350 µs.
- 강타입 접근자가 Reflection 보다 이득이 되는 지점 (손익분기) 은 약 **1만 2천 ~ 1만 5천 번 호출**이다.
- 불리한 결과도 있다. 호출마다 `TypeProbe.Of(type)` 로 찾으면 FastMember 의 `TypeAccessor.Create` 보다 약 1.3배 느리고, 값 감시 워크로드에서는 필드 목록만 캐싱한 Reflection 보다 느리다.

용어

- **Reflection** : `FieldInfo` / `PropertyInfo` / `MethodInfo` 를 미리 찾아 두고 `GetValue` / `SetValue` / `Invoke` 만 부른 것
- **Probe 이름 / 인덱스 / 강타입** : `probe[obj, "name"]` / `probe.GetValue(obj, index)` / `probe.Getter<T>("name")` 로 만든 델리게이트
- **폴백** : IL2CPP, NativeAOT 용 Reflection 폴백을 CoreCLR 에서 강제로 쓴 것. AOT 런타임에서 잰 수치가 아니다
- **직접** : C# 코드로 직접 접근한 것. 대부분 빈 메서드와 구분되지 않을 만큼 작다 (~0 ns)

## 1. 히트 경로 : 읽기

접근자를 미리 만들어 두고 호출 1번의 비용만 잰다. FastMember 도 쓸 수 있게 public 멤버만 쓴다. 이름 기반 API 는 값 타입을 박싱하므로 int 와 string 을 나눴다.
원본 : [HitGet.md](benchmarks/HitGet.md)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/bench-hit-read-dark.svg">
  <img alt="값 읽기 1번 막대 그래프. ReflectProbe 강타입 1.30 ns, 인덱스 5.43 ns, 이름 7.89 ns, FieldInfo.GetValue 6.43 ns, FastMember 8.03 ns" src="images/bench-hit-read-light.svg" width="760">
</picture>

| 방식 | int 필드 | string 필드 | int 프로퍼티 | string 프로퍼티 |
|---|---:|---:|---:|---:|
| 직접 | ~0 ns | 0.53 ns | ~0 ns | ~0 ns |
| Reflection | 6.43 ns / 24 B | 2.47 ns | 7.46 ns / 24 B | 5.43 ns |
| FastMember | 8.03 ns / 24 B | 6.08 ns | 8.00 ns / 24 B | 7.26 ns |
| Probe 이름 | 7.89 ns / 24 B | 7.78 ns | 7.93 ns / 24 B | 6.44 ns |
| Probe 인덱스 | 5.43 ns / 24 B | 3.09 ns | 5.09 ns / 24 B | 3.29 ns |
| **Probe 강타입** | **1.30 ns / 0 B** | **1.43 ns** | **1.33 ns / 0 B** | **1.44 ns** |
| 폴백 이름 | 15.33 ns / 24 B | 9.99 ns | 17.21 ns / 24 B | 13.35 ns |
| 폴백 강타입 | 9.07 ns / 24 B | 4.62 ns | 10.77 ns / 24 B | 8.94 ns |

할당을 적지 않은 칸은 0 B 다. int 의 24 B 는 `object` 로 돌려주면서 생기는 박싱이다.

## 2. 히트 경로 : 쓰기

원본 : [HitSet.md](benchmarks/HitSet.md)

| 방식 | int 필드 | string 필드 | int 프로퍼티 | string 프로퍼티 |
|---|---:|---:|---:|---:|
| 직접 | ~0 ns | ~0 ns | ~0 ns | 0.12 ns |
| Reflection | 6.15 ns / 24 B | 4.77 ns | 9.70 ns / 24 B | 8.72 ns |
| FastMember | 7.28 ns / 24 B | 6.69 ns | 7.74 ns / 24 B | 7.74 ns |
| Probe 이름 | 7.76 ns / 24 B | 8.63 ns | 9.21 ns / 24 B | 8.01 ns |
| Probe 인덱스 | 4.85 ns / 24 B | 4.21 ns | 4.90 ns / 24 B | 3.81 ns |
| **Probe 강타입** | **1.34 ns / 0 B** | **3.07 ns** | **1.32 ns / 0 B** | **2.49 ns** |
| 폴백 이름 | 13.97 ns / 24 B | 16.21 ns | 22.69 ns / 56 B | 21.84 ns / 32 B |
| 폴백 강타입 | 9.03 ns / 24 B | 7.79 ns | 16.96 ns / 56 B | 16.32 ns / 32 B |

## 3. 최초 생성 비용

타입마다 처음 한 번 드는 비용이다. FastMember 는 만든 타입이 쌓일수록 다음 타입이 느려지므로 (4절), 프로세스마다 타입 200개 (워밍업 100 + 측정 100) 만 쓰고 프로세스를 10번 새로 띄웠다. 즉 "101 ~ 200 번째 타입" 의 비용이다.
원본 : [CreationCost.md](benchmarks/CreationCost.md)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/bench-creation-dark.svg">
  <img alt="타입마다 처음 드는 비용 막대 그래프. 생성은 ReflectProbe 19.3 µs, FastMember 217.3 µs. 생성과 첫 읽기는 ReflectProbe 이름 199.0 µs, 강타입 65.1 µs, FastMember 350.3 µs" src="images/bench-creation-light.svg" width="760">
</picture>

**생성만** (`GetFields` / `TypeAccessor.Create` / `TypeProbe.Of`)

| 방식 | 필드 4개 | 필드 16개 |
|---|---:|---:|
| Reflection `GetFields` | 0.78 µs / 624 B | 1.57 µs / 1,824 B |
| FastMember | 217.3 µs / 14,271 B | 381.7 µs / 23,198 B |
| **Probe** | **19.3 µs / 13,524 B** | **27.1 µs / 27,236 B** |

**생성 + 첫 읽기** (JIT 포함)

| 방식 | 필드 4개 | 필드 16개 |
|---|---:|---:|
| Reflection (`GetField` + `GetValue`) | 1.1 µs / 680 B | 1.6 µs / 680 B |
| FastMember | 350.3 µs / 14,295 B | 570.7 µs / 22,975 B |
| Probe 이름 | 199.0 µs / 13,794 B | 396.8 µs / 27,634 B |
| Probe 강타입 | 65.1 µs | 76.5 µs |

이름 기반은 타입 전체의 getter 를 IL switch 메서드 하나로 만들어 JIT 하고, 강타입은 멤버 하나짜리 메서드만 JIT 한다. 강타입의 첫 읽기가 더 싼 것은 이 차이 때문으로 보인다.
강타입 행은 런타임에 만든 타입이라 도우미 제네릭 메서드를 `MakeGenericMethod` 로 불렀고, 그 호출 비용 (`GenericDispatch_Overhead`, 2.7 µs) 을 뺀 값이다.

### 손익분기 : 강타입 vs Reflection

이름 기반, 인덱스 기반은 미리 찾아 둔 `FieldInfo` 보다 빠르지 않아 Reflection 대비 손익분기가 없다. 강타입만 계산했다.

```
N = (강타입 첫 읽기 − Reflection 첫 읽기) / (히트 Reflection 1회 − 히트 강타입 1회)
```

| | 필드 4개 | 필드 16개 |
|---|---:|---:|
| 강타입 첫 읽기 − Reflection 첫 읽기 | 63,943 ns | 74,877 ns |
| 히트 1회 차이 (int 필드 6.43 − 1.30 ns) | 5.13 ns | 5.13 ns |
| **N** | **약 12,500회** | **약 14,600회** |

한 멤버를 1만 몇천 번 넘게 읽는다면 강타입이 Reflection 보다 이득이다. FastMember 대비로는 생성 비용이 더 작아 첫 호출부터 이득이다.

## 4. 최초 생성 비용 : 타입이 쌓인 프로세스

같은 라이브러리로 이미 타입 0 / 1,000 / 2,000 개를 쓴 프로세스에서 다음 타입의 생성 + 첫 읽기 비용이다. 한 앱이 접근자를 수천 개 만드는 경우는 드물어 3절과 표를 나눴다.
원본 : [CreationGrowth.md](benchmarks/CreationGrowth.md)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/bench-growth-dark.svg">
  <img alt="이미 만든 타입 수에 따른 생성과 첫 읽기 꺾은선 그래프. FastMember 350에서 2,237 µs로 늘고 ReflectProbe 200에서 239 µs, Reflection 약 1 µs" src="images/bench-growth-light.svg" width="760">
</picture>

| 방식 | 이미 0개 | 이미 1,000개 | 이미 2,000개 |
|---|---:|---:|---:|
| Reflection | 1.0 µs | 0.9 µs | 1.1 µs |
| FastMember | 350 µs | 1,268 µs | 2,237 µs |
| **Probe** | **200 µs** | **220 µs** | **239 µs** |

FastMember 는 모든 접근자를 동적 모듈 하나에 넣어서 타입이 쌓일수록 느려진다. ReflectProbe 는 타입마다 `DynamicMethod` 를 따로 만들어 거의 늘지 않는다.

## 5. 생성자, 메서드 호출

원본 : [ConstructorMethod.md](benchmarks/ConstructorMethod.md)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/bench-ctor-method-dark.svg">
  <img alt="생성자와 메서드 호출 막대 그래프. 강타입 Invoker 1.28 ns, MethodInfo.Invoke 16.25 ns, 강타입 팩토리 4.48 ns, Activator.CreateInstance 142.56 ns" src="images/bench-ctor-method-light.svg" width="760">
</picture>

**메서드** `enemy.Attack(2)`

| 방식 | 시간 | 할당 |
|---|---:|---:|
| 직접 (인라이닝 막음) | 0.39 ns | 0 B |
| `MethodInfo.Invoke` | 16.25 ns | 80 B |
| Probe `object[]` Invoker | 9.53 ns | 80 B |
| Probe 이름으로 `Invoke` | 12.47 ns | 80 B |
| **Probe 강타입 `GetInvoker<Func<Enemy, int, int>>`** | **1.28 ns** | **0 B** |

**생성자** `new Enemy(100, 50)`

| 방식 | 시간 | 할당 |
|---|---:|---:|
| `new` | 3.21 ns | 24 B |
| `Activator.CreateInstance(type, args)` | 142.56 ns | 432 B |
| `ConstructorInfo.Invoke` | 23.99 ns | 112 B |
| Probe `object[]` 팩토리 | 12.82 ns | 112 B |
| **Probe 강타입 `GetFactory<Func<int, int, Enemy>>`** | **4.48 ns** | **24 B** |

매개변수 없는 생성자는 `new` 3.54 ns, `Activator.CreateInstance(type)` 6.30 ns, FastMember `CreateNew` 3.90 ns, Probe `CreateInstance` 4.73 ns (모두 24 B).

## 6. 여러 스레드에서 동시에 읽기

같은 객체의 string 필드를 이름으로 읽는다. 수치는 "스레드 하나가 읽기 1번에 쓴 시간" 이다.
원본 : [ConcurrentHit.md](benchmarks/ConcurrentHit.md)

| 방식 | 1 스레드 | 4 스레드 | 8 스레드 |
|---|---:|---:|---:|
| FastMember, 접근자를 들고 있음 | 7.25 ns | 13.64 ns | 16.67 ns |
| Probe, 접근자를 들고 있음 | 7.77 ns | 14.18 ns | 16.57 ns |
| FastMember, 호출마다 `TypeAccessor.Create` | 11.12 ns | 20.23 ns | 24.43 ns |
| Probe, 호출마다 `TypeProbe.Of` | 14.55 ns | 27.19 ns | 32.11 ns |

접근자를 들고 쓰면 둘이 같다. 호출마다 타입 캐시에서 찾으면 ReflectProbe 가 약 1.3배 느리다. 자주 쓰는 타입은 `TypeProbe` 를 필드에 들고 쓰는 것이 좋다.

## 7. 실제 워크로드

문자열 조립 비용이 섞여 있어 히트 경로보다 차이가 작다. 구현마다 출력이 같은지 측정 전에 확인한다.
FastMember 는 private 필드를 읽지 못해 private 모델 (원본 그대로) 비교에서는 빠졌다.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/bench-workload-dark.svg">
  <img alt="실제 워크로드 막대 그래프. Reflection 대비 객체 덤프 ReflectProbe 0.91배, 값 감시 ReflectProbe 0.81배, 멤버 목록 캐싱 Reflection 0.79배" src="images/bench-workload-light.svg" width="760">
</picture>

**객체 덤프** : 객체의 모든 멤버를 재귀로 문자열로 만든다. Small 은 Player → Inventory (아이템 3개), Large 는 Guild → Player → Inventory (아이템 100개씩).
원본 : [DumpPublic.md](benchmarks/DumpPublic.md), [DumpPrivate.md](benchmarks/DumpPrivate.md)

| 방식 | public Small | public Large | private Small | private Large |
|---|---:|---:|---:|---:|
| Reflection (객체마다 `GetFields`) | 381.8 ns | 2,487.0 ns | 413.6 ns | 2,475.5 ns |
| Reflection, 멤버 목록 캐싱 | 313.4 ns | 2,371.8 ns | 319.1 ns | 2,340.3 ns |
| FastMember | 347.6 ns | 2,362.2 ns | - | - |
| **Probe** | **282.5 ns** | **2,271.9 ns** | **288.0 ns** | **2,277.7 ns** |

**값 감시** : 객체 N개의 숫자 필드를 읽어 한 줄씩 적는다.
원본 : [WatchPublic.md](benchmarks/WatchPublic.md), [WatchPrivate.md](benchmarks/WatchPrivate.md)

| 방식 | public N=100 | public N=1000 | private N=100 | private N=1000 |
|---|---:|---:|---:|---:|
| Reflection (객체마다 `GetFields`) | 10.59 µs | 105.08 µs | 10.97 µs | 110.60 µs |
| **Reflection, 필드 목록 캐싱** | **8.05 µs** | **82.53 µs** | **8.43 µs** | **84.45 µs** |
| FastMember | 9.78 µs | 94.02 µs | - | - |
| Probe | 9.02 µs | 84.73 µs | 9.13 µs | 89.21 µs |

값 감시에서는 필드 목록을 `Dictionary` 로 캐싱한 Reflection 이 가장 빠르다. 객체 하나에서 읽는 숫자 필드가 2개뿐이라, 객체마다 `TypeProbe.Of` 로 캐시를 찾는 비용 (6절 Lookup) 이 읽기에서 얻는 이득보다 큰 것으로 보인다.
