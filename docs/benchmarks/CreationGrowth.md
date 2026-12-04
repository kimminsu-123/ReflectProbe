```

BenchmarkDotNet v0.15.8, Windows 11 (10.0.26300.9974)
12th Gen Intel Core i3-12100F 3.30GHz, 1 CPU, 8 logical and 4 physical cores
.NET SDK 10.0.400
  [Host]     : .NET 10.0.11 (10.0.11, 10.0.1126.37416), X64 RyuJIT x86-64-v3
  Job-FZYYQQ : .NET 10.0.11 (10.0.11, 10.0.1126.37416), X64 RyuJIT x86-64-v3

InvocationCount=1  IterationCount=1  LaunchCount=10  
RunStrategy=Monitoring  UnrollFactor=1  WarmupCount=1  

```
| Method              | ExistingTypes | Mean           | Error         | StdDev        | Ratio    | RatioSD | Baseline | Allocated | Alloc Ratio |
|-------------------- |-------------- |---------------:|--------------:|--------------:|---------:|--------:|--------- |----------:|------------:|
| **Reflection_FirstGet** | **0**             |     **1,038.0 ns** |     **128.95 ns** |      **85.29 ns** |     **1.01** |    **0.11** | **Yes**      |     **680 B** |        **1.00** |
| FastMember_FirstGet | 0             |   350,444.6 ns |  22,998.80 ns |  15,212.28 ns |   339.49 |   28.04 | No       |   14295 B |       21.02 |
| Probe_FirstGet      | 0             |   200,166.1 ns |   7,565.27 ns |   5,003.96 ns |   193.91 |   14.60 | No       |   13775 B |       20.26 |
|                     |               |                |               |               |          |         |          |           |             |
| **Reflection_FirstGet** | **1000**          |       **936.1 ns** |      **56.73 ns** |      **37.52 ns** |     **1.00** |    **0.05** | **Yes**      |     **680 B** |        **1.00** |
| FastMember_FirstGet | 1000          | 1,268,475.1 ns | 361,526.38 ns | 239,127.32 ns | 1,356.90 |  248.82 | No       |   15334 B |       22.55 |
| Probe_FirstGet      | 1000          |   220,262.3 ns |  48,994.22 ns |  32,406.65 ns |   235.62 |   34.13 | No       |   15141 B |       22.27 |
|                     |               |                |               |               |          |         |          |           |             |
| **Reflection_FirstGet** | **2000**          |     **1,050.6 ns** |     **250.97 ns** |     **166.00 ns** |     **1.02** |    **0.19** | **Yes**      |     **680 B** |        **1.00** |
| FastMember_FirstGet | 2000          | 2,236,710.1 ns | 233,282.26 ns | 154,301.77 ns | 2,165.69 |  286.33 | No       |   14351 B |       21.10 |
| Probe_FirstGet      | 2000          |   238,525.4 ns |  72,949.46 ns |  48,251.55 ns |   230.95 |   52.04 | No       |   13548 B |       19.92 |
