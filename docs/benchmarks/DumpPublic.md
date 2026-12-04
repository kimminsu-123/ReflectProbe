```

BenchmarkDotNet v0.15.8, Windows 11 (10.0.26300.9974)
12th Gen Intel Core i3-12100F 3.30GHz, 1 CPU, 8 logical and 4 physical cores
.NET SDK 10.0.400
  [Host]     : .NET 10.0.11 (10.0.11, 10.0.1126.37416), X64 RyuJIT x86-64-v3
  DefaultJob : .NET 10.0.11 (10.0.11, 10.0.1126.37416), X64 RyuJIT x86-64-v3


```
| Method            | Sample | Mean       | Error    | StdDev   | Ratio | RatioSD | Baseline | Gen0   | Gen1   | Allocated | Alloc Ratio |
|------------------ |------- |-----------:|---------:|---------:|------:|--------:|--------- |-------:|-------:|----------:|------------:|
| **Reflection**        | **Large**  | **2,487.0 ns** | **48.74 ns** | **61.64 ns** |  **1.00** |    **0.03** | **Yes**      | **2.7809** | **0.0992** |  **17.05 KB** |        **1.00** |
| Reflection_Cached | Large  | 2,371.8 ns | 45.05 ns | 46.27 ns |  0.95 |    0.03 | No       | 2.7351 | 0.0992 |  16.77 KB |        0.98 |
| FastMember        | Large  | 2,362.2 ns | 16.82 ns | 14.91 ns |  0.95 |    0.02 | No       | 2.6474 | 0.0877 |  16.23 KB |        0.95 |
| Probe             | Large  | 2,271.9 ns | 19.18 ns | 16.01 ns |  0.91 |    0.02 | No       | 2.7351 | 0.0992 |  16.77 KB |        0.98 |
|                   |        |            |          |          |       |         |          |        |        |           |             |
| **Reflection**        | **Small**  |   **381.8 ns** |  **7.32 ns** |  **6.49 ns** |  **1.00** |    **0.02** | **Yes**      | **0.2728** | **0.0010** |   **1.67 KB** |        **1.00** |
| Reflection_Cached | Small  |   313.4 ns |  6.19 ns |  6.88 ns |  0.82 |    0.02 | No       | 0.2422 | 0.0005 |   1.48 KB |        0.89 |
| FastMember        | Small  |   347.6 ns |  5.00 ns |  4.43 ns |  0.91 |    0.02 | No       | 0.2422 | 0.0005 |   1.48 KB |        0.89 |
| Probe             | Small  |   282.5 ns |  5.45 ns |  4.55 ns |  0.74 |    0.02 | No       | 0.2422 | 0.0005 |   1.48 KB |        0.89 |
