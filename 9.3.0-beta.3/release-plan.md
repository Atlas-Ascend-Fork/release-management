# Release plan

| Stage name     | Begin time | End time   |
| :-------------- | :--------- | :--------- |
| Collect feature | 2026/10/01 | 2026/10/30 |
| Develop         | 2026/11/01 | 2026/11/24 |
| Build           | 2026/11/25 | 2026/11/26 |
| Test round 1    | 2026/11/27 | 2026/12/04 |
| Test round 2    | 2026/12/05 | 2026/12/10 |
| QA report       | 2026/12/12 | 2026/12/12 |
| Release         | 2026/12/15 | 2026/12/15 |

# Feature list

## 状态说明：discussion(方案讨论，需求未接受)，developing(开发中)，Testing(测试中)，Accepted(已验收)
| no | feature                                                                                           | status   | sig            | owner       |
| :- | :------------------------------------------------------------------------------------------------ | :------- | :------------- | :---------- |
| 1| 支持在单机或超节点场景下强制使用scale-out通信路径 | accepted |hccl | philo|
| 1| 支持UBMEM在8P内默认走full-mesh，指定net layer 0时增加报错提示 | accepted |hccl | philo|