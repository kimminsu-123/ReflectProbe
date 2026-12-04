```

BenchmarkDotNet v0.15.8, Windows 11 (10.0.26300.9974)
12th Gen Intel Core i3-12100F 3.30GHz, 1 CPU, 8 logical and 4 physical cores
.NET SDK 10.0.400
  [Host]     : .NET 10.0.11 (10.0.11, 10.0.1126.37416), X64 RyuJIT x86-64-v3
  DefaultJob : .NET 10.0.11 (10.0.11, 10.0.1126.37416), X64 RyuJIT x86-64-v3


```
| Method                          | Categories | Mean        | Error     | StdDev    | Median      | Ratio | RatioSD | Baseline | Gen0   | Allocated | Alloc Ratio |
|-------------------------------- |----------- |------------:|----------:|----------:|------------:|------:|--------:|--------- |-------:|----------:|------------:|
| Direct_NoInline                 | Method     |   0.3893 ns | 0.0249 ns | 0.0208 ns |   0.3796 ns |  1.00 |    0.07 | Yes      | 0.0000 |       0 B |          NA |
| MethodInfo_Invoke               | Method     |  16.2503 ns | 0.3425 ns | 0.8206 ns |  15.9027 ns | 41.85 |    2.89 | No       | 0.0127 |      80 B |          NA |
| ProbeInvoker_Call               | Method     |   9.5291 ns | 0.1883 ns | 0.1669 ns |   9.5112 ns | 24.54 |    1.24 | No       | 0.0127 |      80 B |          NA |
| ProbeInvoker_Typed              | Method     |   1.2756 ns | 0.0117 ns | 0.0104 ns |   1.2719 ns |  3.28 |    0.16 | No       | 0.0000 |       0 B |          NA |
| Probe_Invoke_ByName             | Method     |  12.4707 ns | 0.0975 ns | 0.0814 ns |  12.4965 ns | 32.11 |    1.54 | No       | 0.0127 |      80 B |          NA |
|                                 |            |             |           |           |             |       |         |          |        |           |             |
| New                             | NoArgs     |   3.5397 ns | 0.1173 ns | 0.2397 ns |   3.4902 ns |  1.00 |    0.09 | Yes      | 0.0038 |      24 B |        1.00 |
| Activator_Type                  | NoArgs     |   6.2957 ns | 0.1754 ns | 0.2088 ns |   6.3229 ns |  1.79 |    0.13 | No       | 0.0038 |      24 B |        1.00 |
| FastMember_CreateNew            | NoArgs     |   3.8952 ns | 0.1195 ns | 0.1118 ns |   3.8936 ns |  1.11 |    0.08 | No       | 0.0038 |      24 B |        1.00 |
| Probe_CreateInstance            | NoArgs     |   4.7274 ns | 0.1324 ns | 0.1301 ns |   4.7249 ns |  1.34 |    0.09 | No       | 0.0038 |      24 B |        1.00 |
| Probe_CreateInstance_T          | NoArgs     |   4.7182 ns | 0.0854 ns | 0.0667 ns |   4.7246 ns |  1.34 |    0.09 | No       | 0.0038 |      24 B |        1.00 |
|                                 |            |             |           |           |             |       |         |          |        |           |             |
| New_WithArgs                    | WithArgs   |   3.2134 ns | 0.0840 ns | 0.0702 ns |   3.1921 ns |  1.00 |    0.03 | Yes      | 0.0038 |      24 B |        1.00 |
| Activator_WithArgs              | WithArgs   | 142.5642 ns | 2.2802 ns | 1.9041 ns | 143.1852 ns | 44.39 |    1.09 | No       | 0.0687 |     432 B |       18.00 |
| ConstructorInfo_Invoke_WithArgs | WithArgs   |  23.9870 ns | 0.4542 ns | 0.4249 ns |  23.8541 ns |  7.47 |    0.20 | No       | 0.0179 |     112 B |        4.67 |
| ProbeFactory_WithArgs           | WithArgs   |  12.8237 ns | 0.2540 ns | 0.2376 ns |  12.9062 ns |  3.99 |    0.11 | No       | 0.0179 |     112 B |        4.67 |
| ProbeFactory_Typed              | WithArgs   |   4.4804 ns | 0.0627 ns | 0.0524 ns |   4.4662 ns |  1.39 |    0.03 | No       | 0.0038 |      24 B |        1.00 |
