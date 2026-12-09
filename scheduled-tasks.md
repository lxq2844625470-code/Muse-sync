# 定时任务清单

最后核对：2026-12-09（以 cron.list 为准，只写能看到的事实）。完整 Prompt 与依赖见本仓 `SCHEDULES_BACKUP.md` 及 `schedules/`。

## 启用中

| 任务 | 运行时间 | 用途 | 状态 |
| --- | --- | --- | --- |
| douyin-daily-digest-0600（抖音收藏每日整理） | 每天 06:00 | 整理抖音收藏的新增内容，做成 PDF 日报发给用户 | 启用 |
| steam-price-watch-daily-0900（Steam 游戏降价盯梢） | 每天约 09:42 | 查 8 款 Steam 游戏的国区价，免费或 5 折以下时提醒 | 启用 |
| amd-points-redeem-daily（AMD 积分每天兑 20 分） | 每天约 09:42 | 把 AMD 开发者积分每天兑 20 分，换成 Radeon Cloud 算力 | 启用；2026-12-04 至 12-09 连续 6 天因登录过期失败，待用户重登 MOYI1 |

## 已暂停 / 已停用

| 任务 | 运行时间 | 用途 | 状态 |
| --- | --- | --- | --- |
| douyin-viral-reverse-daily-0800（每日抖音爆款素材逆向十条） | 每天 08:00 | 每天找爆款抖音视频、评分、给逆向提示词 | 已暂停（用户 2026-12-02 暂停，任务保留、可恢复） |
| pura-x-view-stock-watch（Pura X View 放货盯梢） | 每 10 分钟 | 盯华为商城 Pura X View 的库存，放货就通知 | 已停用（2026-11-26 已转交给另一个 Muse） |
| simular-box-use-reminder-1204（Simular Box 使用提醒） | 一次性，2026-12-04 09:00 | 提醒在 12 月 6 日删机前使用 Simular Box | 已停用（用户 2026-12-02 已决定放弃 Simular Box） |

## 说明

- 运行环境自带的系统级任务（如 feed-pulse、heartbeat、profile-image）为运行环境管理，不列入本清单。
- 各任务的具体执行规则以任务本身的定义为准，本清单只记录名字、时间、用途和状态。
