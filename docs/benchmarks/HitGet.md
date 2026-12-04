```

BenchmarkDotNet v0.15.8, Windows 11 (10.0.26300.9974)
12th Gen Intel Core i3-12100F 3.30GHz, 1 CPU, 8 logical and 4 physical cores
.NET SDK 10.0.400
  [Host]     : .NET 10.0.11 (10.0.11, 10.0.1126.37416), X64 RyuJIT x86-64-v3
  DefaultJob : .NET 10.0.11 (10.0.11, 10.0.1126.37416), X64 RyuJIT x86-64-v3


```
| Method                        | Categories     | Mean       | Error     | StdDev    | Median     | Ratio | RatioSD | Baseline | Gen0   | Allocated | Alloc Ratio |
|------------------------------ |--------------- |-----------:|----------:|----------:|-----------:|------:|--------:|--------- |-------:|----------:|------------:|
| IntField_Direct               | IntField       |  0.0033 ns | 0.0068 ns | 0.0064 ns |  0.0000 ns |     ? |       ? | Yes      | 0.0000 |       0 B |           ? |
| IntField_Reflection           | IntField       |  6.4283 ns | 0.1485 ns | 0.1389 ns |  6.4406 ns |     ? |       ? | No       | 0.0038 |      24 B |           ? |
| IntField_FastMember           | IntField       |  8.0306 ns | 0.1859 ns | 0.1909 ns |  8.0641 ns |     ? |       ? | No       | 0.0038 |      24 B |           ? |
| IntField_Probe_Name           | IntField       |  7.8933 ns | 0.1273 ns | 0.1128 ns |  7.8828 ns |     ? |       ? | No       | 0.0038 |      24 B |           ? |
| IntField_Probe_Index          | IntField       |  5.4259 ns | 0.0884 ns | 0.0827 ns |  5.4123 ns |     ? |       ? | No       | 0.0038 |      24 B |           ? |
| IntField_Probe_Typed          | IntField       |  1.3016 ns | 0.0068 ns | 0.0057 ns |  1.3018 ns |     ? |       ? | No       | 0.0000 |       0 B |           ? |
| IntField_Fallback_Name        | IntField       | 15.3277 ns | 0.2787 ns | 0.2607 ns | 15.3438 ns |     ? |       ? | No       | 0.0038 |      24 B |           ? |
| IntField_Fallback_Typed       | IntField       |  9.0663 ns | 0.2021 ns | 0.2556 ns |  8.9551 ns |     ? |       ? | No       | 0.0038 |      24 B |           ? |
|                               |                |            |           |           |            |       |         |          |        |           |             |
| IntProperty_Direct            | IntProperty    |  0.0084 ns | 0.0136 ns | 0.0127 ns |  0.0000 ns |     ? |       ? | Yes      | 0.0000 |       0 B |           ? |
| IntProperty_Reflection        | IntProperty    |  7.4575 ns | 0.1752 ns | 0.3580 ns |  7.3182 ns |     ? |       ? | No       | 0.0038 |      24 B |           ? |
| IntProperty_FastMember        | IntProperty    |  7.9976 ns | 0.1164 ns | 0.0909 ns |  8.0076 ns |     ? |       ? | No       | 0.0038 |      24 B |           ? |
| IntProperty_Probe_Name        | IntProperty    |  7.9340 ns | 0.1491 ns | 0.1395 ns |  7.9587 ns |     ? |       ? | No       | 0.0038 |      24 B |           ? |
| IntProperty_Probe_Index       | IntProperty    |  5.0882 ns | 0.0606 ns | 0.0537 ns |  5.0790 ns |     ? |       ? | No       | 0.0038 |      24 B |           ? |
| IntProperty_Probe_Typed       | IntProperty    |  1.3334 ns | 0.0207 ns | 0.0173 ns |  1.3255 ns |     ? |       ? | No       | 0.0000 |       0 B |           ? |
| IntProperty_Fallback_Name     | IntProperty    | 17.2093 ns | 0.3539 ns | 0.3786 ns | 17.0797 ns |     ? |       ? | No       | 0.0038 |      24 B |           ? |
| IntProperty_Fallback_Typed    | IntProperty    | 10.7722 ns | 0.2384 ns | 0.2230 ns | 10.6969 ns |     ? |       ? | No       | 0.0038 |      24 B |           ? |
|                               |                |            |           |           |            |       |         |          |        |           |             |
| StringField_Direct            | StringField    |  0.5286 ns | 0.0223 ns | 0.0186 ns |  0.5295 ns |  1.00 |    0.05 | Yes      | 0.0000 |       0 B |          NA |
| StringField_Reflection        | StringField    |  2.4654 ns | 0.0529 ns | 0.0469 ns |  2.4822 ns |  4.67 |    0.18 | No       | 0.0000 |       0 B |          NA |
| StringField_FastMember        | StringField    |  6.0762 ns | 0.1629 ns | 0.1743 ns |  6.0460 ns | 11.51 |    0.51 | No       | 0.0000 |       0 B |          NA |
| StringField_Probe_Name        | StringField    |  7.7796 ns | 0.1953 ns | 0.1827 ns |  7.7327 ns | 14.74 |    0.61 | No       | 0.0000 |       0 B |          NA |
| StringField_Probe_Index       | StringField    |  3.0949 ns | 0.0429 ns | 0.0380 ns |  3.0895 ns |  5.86 |    0.21 | No       | 0.0000 |       0 B |          NA |
| StringField_Probe_Typed       | StringField    |  1.4315 ns | 0.0277 ns | 0.0232 ns |  1.4287 ns |  2.71 |    0.10 | No       | 0.0000 |       0 B |          NA |
| StringField_Fallback_Name     | StringField    |  9.9888 ns | 0.1220 ns | 0.1019 ns | 10.0151 ns | 18.92 |    0.68 | No       | 0.0000 |       0 B |          NA |
| StringField_Fallback_Typed    | StringField    |  4.6181 ns | 0.0447 ns | 0.0396 ns |  4.6261 ns |  8.75 |    0.31 | No       | 0.0000 |       0 B |          NA |
|                               |                |            |           |           |            |       |         |          |        |           |             |
| StringProperty_Direct         | StringProperty |  0.0136 ns | 0.0153 ns | 0.0119 ns |  0.0155 ns |     ? |       ? | Yes      | 0.0000 |       0 B |           ? |
| StringProperty_Reflection     | StringProperty |  5.4346 ns | 0.1553 ns | 0.1452 ns |  5.4361 ns |     ? |       ? | No       | 0.0000 |       0 B |           ? |
| StringProperty_FastMember     | StringProperty |  7.2598 ns | 0.1887 ns | 0.2707 ns |  7.1544 ns |     ? |       ? | No       | 0.0000 |       0 B |           ? |
| StringProperty_Probe_Name     | StringProperty |  6.4367 ns | 0.0831 ns | 0.0736 ns |  6.4442 ns |     ? |       ? | No       | 0.0000 |       0 B |           ? |
| StringProperty_Probe_Index    | StringProperty |  3.2854 ns | 0.0147 ns | 0.0123 ns |  3.2854 ns |     ? |       ? | No       | 0.0000 |       0 B |           ? |
| StringProperty_Probe_Typed    | StringProperty |  1.4371 ns | 0.0196 ns | 0.0183 ns |  1.4360 ns |     ? |       ? | No       | 0.0000 |       0 B |           ? |
| StringProperty_Fallback_Name  | StringProperty | 13.3532 ns | 0.3121 ns | 0.2919 ns | 13.3347 ns |     ? |       ? | No       | 0.0000 |       0 B |           ? |
| StringProperty_Fallback_Typed | StringProperty |  8.9422 ns | 0.1368 ns | 0.1279 ns |  8.9031 ns |     ? |       ? | No       | 0.0000 |       0 B |           ? |
