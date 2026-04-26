# Apollo Emergency Pull Over — ASPICE Traceability Demo

> Source: https://github.com/ApolloAuto/apollo | Apache 2.0
> Module: `emergency_pull_over`（紧急靠边停车）

本仓库从 Apollo 开源项目中提取 `emergency_pull_over` 模块的 **6 个真实历史版本**，
用于演示 DOORS + Gerrit 跨工具 ASPICE 追溯。

## 版本计划（从 Apollo 真实 commit 提取）

| 版本 | Apollo Commit | 日期 | Commit Message | 演示要点 |
|---|---|---|---|---|
| **v1** | `030d9a66fb` | 2019-10-23 | planning: update folder layout | 初始目录结构搭建 |
| **v2** | `cad0ec1c19` | 2019-10-29 | planning: improvement on SlowDown stage | SlowDown stage 迭代 |
| **v3** | `94759d196a` | 2019-11-06 | planning: improvements on emergency_pull_over scenario | 多 Stage 完善 |
| **v4** | `6284f482f6` | 2019-11-15 | planning: fix a bug in Standby stage | **缺陷修复** |
| **v5** | `94d5e06796` | 2019-11-22 | planning: set TURN_RIGHT light while approaching | 新功能：转向灯控制 |
| **v6** | `33c0f9aa1c` | 2020-06-04 | planning: stop using singleton to support multi-adc | 架构重构：多车仿真 |

## 文件结构

```
scenario/
├── BUILD                                  # Bazel 构建
├── emergency_pull_over_scenario.cc/.h     # Scenario 主体（注册 3 Stage）
├── stage_slow_down.cc/.h                  # SlowDown Stage 实现
├── stage_approach.cc/.h                   # Approach Stage 实现
├── stage_standby.cc/.h                    # Standby Stage 实现
├── emergency_pull_over_scenario_test.cc   # Scenario 单元测试
├── stage_slow_down_test.cc               # SlowDown 单元测试
├── stage_approach_test.cc                # Approach 单元测试
└── stage_standby_test.cc                 # Standby 单元测试
```

## License

Apache License 2.0 — 与 Apollo 原项目一致。
