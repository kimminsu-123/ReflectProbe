```

BenchmarkDotNet v0.15.8, Windows 11 (10.0.26300.9974)
12th Gen Intel Core i3-12100F 3.30GHz, 1 CPU, 8 logical and 4 physical cores
.NET SDK 10.0.400
  [Host]     : .NET 10.0.11 (10.0.11, 10.0.1126.37416), X64 RyuJIT x86-64-v3
  DefaultJob : .NET 10.0.11 (10.0.11, 10.0.1126.37416), X64 RyuJIT x86-64-v3


```
| Method            | Sample | Mean       | Error    | StdDev   | Ratio | RatioSD | Baseline | Gen0   | Gen1   | Allocated | Alloc Ratio |
|------------------ |------- |-----------:|---------:|---------:|------:|--------:|--------- |-------:|-------:|----------:|------------:|
| **Reflection**        | **Large**  | **2,475.5 ns** | **47.66 ns** | **44.59 ns** |  **1.00** |    **0.02** | **Yes**      | **2.7924** | **0.0954** |  **17.11 KB** |        **1.00** |
| Reflection_Cached | Large  | 2,340.3 ns | 38.97 ns | 40.02 ns |  0.95 |    0.02 | No       | 2.7390 | 0.0877 |  16.79 KB |        0.98 |
| Probe             | Large  | 2,277.7 ns | 44.23 ns | 45.42 ns |  0.92 |    0.02 | No       | 2.7390 | 0.0877 |  16.79 KB |        0.98 |
|                   |        |            |          |          |       |         |          |        |        |           |             |
| **Reflection**        | **Small**  |   **413.6 ns** |  **7.15 ns** |  **6.34 ns** |  **1.00** |    **0.02** | **Yes**      | **0.2728** | **0.0010** |   **1.67 KB** |        **1.00** |
| Reflection_Cached | Small  |   319.1 ns |  4.06 ns |  3.17 ns |  0.77 |    0.01 | No       | 0.2422 | 0.0005 |   1.48 KB |        0.89 |
| Probe             | Small  |   288.0 ns |  5.61 ns |  5.76 ns |  0.70 |    0.02 | No       | 0.2422 | 0.0005 |   1.48 KB |        0.89 |
