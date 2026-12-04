```

BenchmarkDotNet v0.15.8, Windows 11 (10.0.26300.9974)
12th Gen Intel Core i3-12100F 3.30GHz, 1 CPU, 8 logical and 4 physical cores
.NET SDK 10.0.400
  [Host]     : .NET 10.0.11 (10.0.11, 10.0.1126.37416), X64 RyuJIT x86-64-v3
  DefaultJob : .NET 10.0.11 (10.0.11, 10.0.1126.37416), X64 RyuJIT x86-64-v3


```
| Method                        | Categories     | Mean       | Error     | StdDev    | Median     | Ratio  | RatioSD | Baseline | Gen0   | Allocated | Alloc Ratio |
|------------------------------ |--------------- |-----------:|----------:|----------:|-----------:|-------:|--------:|--------- |-------:|----------:|------------:|
| IntField_Direct               | IntField       |  0.0037 ns | 0.0082 ns | 0.0073 ns |  0.0000 ns |      ? |       ? | Yes      | 0.0000 |       0 B |           ? |
| IntField_Reflection           | IntField       |  6.1526 ns | 0.1494 ns | 0.3935 ns |  6.0060 ns |      ? |       ? | No       | 0.0038 |      24 B |           ? |
| IntField_FastMember           | IntField       |  7.2809 ns | 0.1706 ns | 0.2277 ns |  7.1979 ns |      ? |       ? | No       | 0.0038 |      24 B |           ? |
| IntField_Probe_Name           | IntField       |  7.7625 ns | 0.1463 ns | 0.1221 ns |  7.7209 ns |      ? |       ? | No       | 0.0038 |      24 B |           ? |
| IntField_Probe_Index          | IntField       |  4.8533 ns | 0.1259 ns | 0.2271 ns |  4.7939 ns |      ? |       ? | No       | 0.0038 |      24 B |           ? |
| IntField_Probe_Typed          | IntField       |  1.3396 ns | 0.0434 ns | 0.0406 ns |  1.3331 ns |      ? |       ? | No       | 0.0000 |       0 B |           ? |
| IntField_Fallback_Name        | IntField       | 13.9693 ns | 0.2471 ns | 0.2311 ns | 13.8743 ns |      ? |       ? | No       | 0.0038 |      24 B |           ? |
| IntField_Fallback_Typed       | IntField       |  9.0264 ns | 0.2004 ns | 0.1968 ns |  8.9716 ns |      ? |       ? | No       | 0.0038 |      24 B |           ? |
|                               |                |            |           |           |            |        |         |          |        |           |             |
| IntProperty_Direct            | IntProperty    |  0.0000 ns | 0.0000 ns | 0.0000 ns |  0.0000 ns |      ? |       ? | Yes      | 0.0000 |       0 B |           ? |
| IntProperty_Reflection        | IntProperty    |  9.7043 ns | 0.1828 ns | 0.1710 ns |  9.6080 ns |      ? |       ? | No       | 0.0038 |      24 B |           ? |
| IntProperty_FastMember        | IntProperty    |  7.7378 ns | 0.1744 ns | 0.1939 ns |  7.6846 ns |      ? |       ? | No       | 0.0038 |      24 B |           ? |
| IntProperty_Probe_Name        | IntProperty    |  9.2073 ns | 0.2102 ns | 0.2658 ns |  9.1006 ns |      ? |       ? | No       | 0.0038 |      24 B |           ? |
| IntProperty_Probe_Index       | IntProperty    |  4.8967 ns | 0.0168 ns | 0.0131 ns |  4.8981 ns |      ? |       ? | No       | 0.0038 |      24 B |           ? |
| IntProperty_Probe_Typed       | IntProperty    |  1.3173 ns | 0.0066 ns | 0.0059 ns |  1.3175 ns |      ? |       ? | No       | 0.0000 |       0 B |           ? |
| IntProperty_Fallback_Name     | IntProperty    | 22.6876 ns | 0.4637 ns | 0.5694 ns | 22.4885 ns |      ? |       ? | No       | 0.0089 |      56 B |           ? |
| IntProperty_Fallback_Typed    | IntProperty    | 16.9561 ns | 0.2827 ns | 0.2644 ns | 16.8355 ns |      ? |       ? | No       | 0.0089 |      56 B |           ? |
|                               |                |            |           |           |            |        |         |          |        |           |             |
| StringField_Direct            | StringField    |  0.0028 ns | 0.0064 ns | 0.0060 ns |  0.0000 ns |      ? |       ? | Yes      | 0.0000 |       0 B |           ? |
| StringField_Reflection        | StringField    |  4.7673 ns | 0.0656 ns | 0.0548 ns |  4.7808 ns |      ? |       ? | No       | 0.0000 |       0 B |           ? |
| StringField_FastMember        | StringField    |  6.6933 ns | 0.0649 ns | 0.0542 ns |  6.6910 ns |      ? |       ? | No       | 0.0000 |       0 B |           ? |
| StringField_Probe_Name        | StringField    |  8.6288 ns | 0.1590 ns | 0.1487 ns |  8.6024 ns |      ? |       ? | No       | 0.0000 |       0 B |           ? |
| StringField_Probe_Index       | StringField    |  4.2079 ns | 0.0443 ns | 0.0414 ns |  4.1939 ns |      ? |       ? | No       | 0.0000 |       0 B |           ? |
| StringField_Probe_Typed       | StringField    |  3.0695 ns | 0.0837 ns | 0.1088 ns |  3.0566 ns |      ? |       ? | No       | 0.0000 |       0 B |           ? |
| StringField_Fallback_Name     | StringField    | 16.2068 ns | 0.4725 ns | 1.3558 ns | 16.0242 ns |      ? |       ? | No       | 0.0000 |       0 B |           ? |
| StringField_Fallback_Typed    | StringField    |  7.7931 ns | 0.1791 ns | 0.3578 ns |  7.6535 ns |      ? |       ? | No       | 0.0000 |       0 B |           ? |
|                               |                |            |           |           |            |        |         |          |        |           |             |
| StringProperty_Direct         | StringProperty |  0.1210 ns | 0.0140 ns | 0.0131 ns |  0.1197 ns |   1.01 |    0.15 | Yes      | 0.0000 |       0 B |          NA |
| StringProperty_Reflection     | StringProperty |  8.7178 ns | 0.1125 ns | 0.0940 ns |  8.6956 ns |  72.81 |    7.33 | No       | 0.0000 |       0 B |          NA |
| StringProperty_FastMember     | StringProperty |  7.7367 ns | 0.1747 ns | 0.1716 ns |  7.6478 ns |  64.61 |    6.62 | No       | 0.0000 |       0 B |          NA |
| StringProperty_Probe_Name     | StringProperty |  8.0100 ns | 0.1433 ns | 0.1197 ns |  7.9930 ns |  66.89 |    6.77 | No       | 0.0000 |       0 B |          NA |
| StringProperty_Probe_Index    | StringProperty |  3.8116 ns | 0.0474 ns | 0.0443 ns |  3.8138 ns |  31.83 |    3.21 | No       | 0.0000 |       0 B |          NA |
| StringProperty_Probe_Typed    | StringProperty |  2.4883 ns | 0.0069 ns | 0.0054 ns |  2.4888 ns |  20.78 |    2.08 | No       | 0.0000 |       0 B |          NA |
| StringProperty_Fallback_Name  | StringProperty | 21.8358 ns | 0.4151 ns | 0.3883 ns | 21.8109 ns | 182.36 |   18.54 | No       | 0.0051 |      32 B |          NA |
| StringProperty_Fallback_Typed | StringProperty | 16.3159 ns | 0.1669 ns | 0.1303 ns | 16.2993 ns | 136.26 |   13.70 | No       | 0.0051 |      32 B |          NA |
