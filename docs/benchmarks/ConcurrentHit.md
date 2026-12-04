```

BenchmarkDotNet v0.15.8, Windows 11 (10.0.26300.9974)
12th Gen Intel Core i3-12100F 3.30GHz, 1 CPU, 8 logical and 4 physical cores
.NET SDK 10.0.400
  [Host]     : .NET 10.0.11 (10.0.11, 10.0.1126.37416), X64 RyuJIT x86-64-v3
  DefaultJob : .NET 10.0.11 (10.0.11, 10.0.1126.37416), X64 RyuJIT x86-64-v3


```
| Method            | Categories | Threads | Mean      | Error     | StdDev    | Median    | Ratio | RatioSD | Baseline |
|------------------ |----------- |-------- |----------:|----------:|----------:|----------:|------:|--------:|--------- |
| **FastMember_Held**   | **Held**       | **1**       |  **7.250 ns** | **0.0779 ns** | **0.0608 ns** |  **7.234 ns** |  **1.00** |    **0.01** | **Yes**      |
| Probe_Held        | Held       | 1       |  7.766 ns | 0.1132 ns | 0.1059 ns |  7.738 ns |  1.07 |    0.02 | No       |
|                   |            |         |           |           |           |           |       |         |          |
| **FastMember_Held**   | **Held**       | **4**       | **13.635 ns** | **0.0741 ns** | **0.0693 ns** | **13.633 ns** |  **1.00** |    **0.01** | **Yes**      |
| Probe_Held        | Held       | 4       | 14.180 ns | 0.0849 ns | 0.0794 ns | 14.188 ns |  1.04 |    0.01 | No       |
|                   |            |         |           |           |           |           |       |         |          |
| **FastMember_Held**   | **Held**       | **8**       | **16.668 ns** | **0.5891 ns** | **1.7278 ns** | **15.896 ns** |  **1.01** |    **0.14** | **Yes**      |
| Probe_Held        | Held       | 8       | 16.571 ns | 0.4960 ns | 1.4546 ns | 15.777 ns |  1.00 |    0.13 | No       |
|                   |            |         |           |           |           |           |       |         |          |
| **FastMember_Lookup** | **Lookup**     | **1**       | **11.119 ns** | **0.1352 ns** | **0.1264 ns** | **11.145 ns** |  **1.00** |    **0.02** | **Yes**      |
| Probe_Lookup      | Lookup     | 1       | 14.554 ns | 0.1599 ns | 0.1418 ns | 14.549 ns |  1.31 |    0.02 | No       |
|                   |            |         |           |           |           |           |       |         |          |
| **FastMember_Lookup** | **Lookup**     | **4**       | **20.230 ns** | **0.1881 ns** | **0.1760 ns** | **20.287 ns** |  **1.00** |    **0.01** | **Yes**      |
| Probe_Lookup      | Lookup     | 4       | 27.188 ns | 0.2237 ns | 0.2093 ns | 27.254 ns |  1.34 |    0.02 | No       |
|                   |            |         |           |           |           |           |       |         |          |
| **FastMember_Lookup** | **Lookup**     | **8**       | **24.428 ns** | **0.7490 ns** | **2.2085 ns** | **23.348 ns** |  **1.01** |    **0.12** | **Yes**      |
| Probe_Lookup      | Lookup     | 8       | 32.105 ns | 0.8768 ns | 2.5578 ns | 31.354 ns |  1.32 |    0.15 | No       |
