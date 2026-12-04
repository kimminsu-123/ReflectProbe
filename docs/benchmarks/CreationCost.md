```

BenchmarkDotNet v0.15.8, Windows 11 (10.0.26300.9974)
12th Gen Intel Core i3-12100F 3.30GHz, 1 CPU, 8 logical and 4 physical cores
.NET SDK 10.0.400
  [Host]     : .NET 10.0.11 (10.0.11, 10.0.1126.37416), X64 RyuJIT x86-64-v3
  Job-FZYYQQ : .NET 10.0.11 (10.0.11, 10.0.1126.37416), X64 RyuJIT x86-64-v3

InvocationCount=1  IterationCount=1  LaunchCount=10  
RunStrategy=Monitoring  UnrollFactor=1  WarmupCount=1  

```
| Method                        | Categories | FieldCount | Mean         | Error        | StdDev       | Ratio  | RatioSD | Baseline | Allocated | Alloc Ratio |
|------------------------------ |----------- |----------- |-------------:|-------------:|-------------:|-------:|--------:|--------- |----------:|------------:|
| **Reflection_GetFields**          | **Create**     | **4**          |     **783.1 ns** |     **67.67 ns** |     **44.76 ns** |   **1.00** |    **0.08** | **Yes**      |     **624 B** |        **1.00** |
| FastMember_Create             | Create     | 4          | 217,289.8 ns |  5,338.16 ns |  3,530.87 ns | 278.28 |   15.50 | No       |   14271 B |       22.87 |
| Probe_Of                      | Create     | 4          |  19,285.6 ns |  5,687.72 ns |  3,762.08 ns |  24.70 |    4.79 | No       |   13524 B |       21.67 |
| Probe_Of_PublicInstance       | Create     | 4          |  18,319.9 ns |  3,630.95 ns |  2,401.65 ns |  23.46 |    3.19 | No       |   13524 B |       21.67 |
|                               |            |            |              |              |              |        |         |          |           |             |
| **Reflection_GetFields**          | **Create**     | **16**         |   **1,568.6 ns** |     **58.72 ns** |     **38.84 ns** |   **1.00** |    **0.03** | **Yes**      |    **1824 B** |        **1.00** |
| FastMember_Create             | Create     | 16         | 381,727.9 ns | 84,517.87 ns | 55,903.34 ns | 243.49 |   34.49 | No       |   23198 B |       12.72 |
| Probe_Of                      | Create     | 16         |  27,119.2 ns |  1,152.47 ns |    762.29 ns |  17.30 |    0.62 | No       |   27236 B |       14.93 |
| Probe_Of_PublicInstance       | Create     | 16         |  26,920.6 ns |  1,024.53 ns |    677.67 ns |  17.17 |    0.58 | No       |   27608 B |       15.14 |
|                               |            |            |              |              |              |        |         |          |           |             |
| **Reflection_FirstGet**           | **FirstGet**   | **4**          |   **1,119.2 ns** |    **562.67 ns** |    **372.17 ns** |   **1.06** |    **0.39** | **Yes**      |     **680 B** |        **1.00** |
| FastMember_FirstGet           | FirstGet   | 4          | 350,290.1 ns | 33,278.90 ns | 22,011.93 ns | 330.99 |   60.96 | No       |   14295 B |       21.02 |
| Probe_FirstGet                | FirstGet   | 4          | 198,972.4 ns |  8,720.15 ns |  5,767.84 ns | 188.01 |   33.11 | No       |   13794 B |       20.29 |
| Probe_FirstGet_PublicInstance | FirstGet   | 4          | 199,830.5 ns | 10,386.69 ns |  6,870.15 ns | 188.82 |   33.42 | No       |   13794 B |       20.29 |
| GenericDispatch_Overhead      | FirstGet   | 4          |   2,671.4 ns |    129.92 ns |     85.93 ns |   2.52 |    0.45 | No       |     730 B |        1.07 |
| Probe_FirstGet_Typed          | FirstGet   | 4          |  67,733.1 ns |  3,725.02 ns |  2,463.87 ns |  64.00 |   11.35 | No       |   15884 B |       23.36 |
|                               |            |            |              |              |              |        |         |          |           |             |
| **Reflection_FirstGet**           | **FirstGet**   | **16**         |   **1,588.8 ns** |    **463.40 ns** |    **306.51 ns** |   **1.03** |    **0.25** | **Yes**      |     **680 B** |        **1.00** |
| FastMember_FirstGet           | FirstGet   | 16         | 570,659.8 ns | 20,517.53 ns | 13,571.08 ns | 369.32 |   56.96 | No       |   22975 B |       33.79 |
| Probe_FirstGet                | FirstGet   | 16         | 396,837.8 ns | 30,139.91 ns | 19,935.68 ns | 256.83 |   41.10 | No       |   27634 B |       40.64 |
| Probe_FirstGet_PublicInstance | FirstGet   | 16         | 394,153.4 ns | 14,418.65 ns |  9,537.04 ns | 255.09 |   39.36 | No       |   27506 B |       40.45 |
| GenericDispatch_Overhead      | FirstGet   | 16         |   2,759.5 ns |    228.85 ns |    151.37 ns |   1.79 |    0.29 | No       |     730 B |        1.07 |
| Probe_FirstGet_Typed          | FirstGet   | 16         |  79,225.7 ns |  4,498.69 ns |  2,975.60 ns |  51.27 |    8.04 | No       |   29596 B |       43.52 |
