# QA: AiResidentSlice01

> 日期：2026-07-11  
> 状态：2026-07-11 历史自动 playtest Passed（core harness）；以下为当前回归入口，实际结果以运行输出为准。
> PRD：`docs/prd/ai-resident-sandbox.md`  
> 前置：OpenWorldSlice01 主窗口 framebuffer 已 Passed（`make accept-open-world-qa`）

## 目标

证明少量受限居民（`merchant_01` + `guard_01`）在 OpenWorldSlice01 小岛上：

1. 营业窗口内允许 `quote_price`，窗外拒绝并进证据  
2. 巡逻窗口内允许 `patrol_waypoint`，窗外拒绝 / `fallback_behavior` 可观测  
3. 越权动作被拒并写入 `ReplayLedger` / VerificationBundle  
4. SceneIndex 风格观察含 `agent_id` / 角色 / 日程 / 区域  
5. 规模上限 ≤20（超出配置失败）

## 自动验收（必跑）

```bash
# 从仓库根目录执行；默认 target/ 即可，也可以指定独立本地 target 目录。

# Core harness（PRD §5 成功标准 1–5、7）
cargo test -p agent-core ai_resident -- --nocapture

# Bevy 行为桥接（营业态 / 巡逻组件 + SceneIndex 摘要）
cargo test -p bevy-adapter ai_resident -- --nocapture

# 或 Makefile 聚合
make test-ai-resident
```

期望：全部 Passed；core playtest 产出的 VerificationBundle Markdown 含 `Schedule Decisions` 与 deny 类 `Agent Events`。

## OpenWorld 回归（沙盘不得破坏）

```bash
# 主线自动 playtest（verification bundle）
cargo test -p agent-core verification_bundle_passes_open_world_slice01_main_path

# 主窗口 framebuffer（真人/accept 门禁，沙盘不要求新开）
make accept-open-world-qa
```

## 可选手动点验（GUI）

沙盘第一刀**不**要求新开主窗口门禁。若要在编辑器里肉眼看居民：

1. 启动 `make run`  
2. 加载 OpenWorldSlice01  
3. 若已挂 `AiResidentPlugin` 并 spawn 居民：冻结时钟到 12:00 看商人 `shop_open`；到 23:00 应变为 idle；营地侧 guard 在巡逻窗口应在两 waypoint 间移动  

当前自动证据以 core + headless Bevy smoke 为准。主程序尚未接入 AiResidentPlugin / 居民生成入口，不能将桥接测试视为实际主窗口验收。

### Resident authority contract（2026-12-26）

- Core sandbox 是裁决与账本的唯一状态源。Bevy 不再从日程候选直接推断批准；它投影当前有效的已裁决模板。
- 更换时钟时只为失效/缺失动作重新裁决；仍有效的显式站岗不被默认巡逻覆盖。
- 重复加载 fixture 保留原居民实体 ID；Replay 时钟只读取已供给的状态，不增加新裁决。完整冷回放仍待接入。
- 巡逻位移与 SceneIndex 的 patrol_t 同源，取 WorldClock.sim_time_ms，而非帧时间。冻结或重放同一时刻应得到同一位置。
- Slice01 VerificationBundle 必须出现营业/巡逻的窗口内允许、窗外拒绝、角色越权拒绝与 off-duty fallback 的真实裁决收据；非空拒绝日志不代表通过。

## 证据字段

| 字段 | 来源 |
|---|---|
| `schedule_decisions` | `AgentSchedule` @ `WorldClock` |
| `agent_events` | 裁决 allow/deny/fallback 行 |
| `scene_index_observations` | `agent_id=… role=… zone=… schedule=…` |
| `ReplayLedger` | `resident_allow` / `resident_deny` / `resident_fallback` |

## 明确不做（本刀）

工具中枢、真多人、完整 Governance Desk、LLM 自由写世界、Quest/Explorer 全量角色。
