# 定时任务备份 SCHEDULES_BACKUP.md

最后核对：2026-12-11 23:18（以 `cron.list` + `cron.view` 为准）。
用途：迁移时定时任务本身迁不过去，按这份清单在新环境重建。完整 Prompt 原文见本包 `schedules/` 下对应的 5 个定义文件（文件名即任务 id + 时间）。

## 迁不过去的 3 样东西（重建时注意）

1. **历史聊天记录**：不在文件里，无法随包迁移。
2. **已授权的外部账号 / 订阅**：GitHub、Gmail、日历、抖音、AMD、ModelScope 等登录态和授权都要在新环境重新登录 / 重新授权，不要指望包里有。
3. **已经建立好的定时任务**：就是本文件记录的这些，重建时按表逐条新建，不要只恢复文件。

## 启用中（3 个）

| 任务 id | 触发时间 | 用途 | 依赖 |
| --- | --- | --- | --- |
| `douyin-daily-digest-0600`（抖音收藏每日整理） | 每天 06:00，Asia/Shanghai | 整理抖音收藏新增内容，做成 PDF 日报 | 云浏览器抖音登录（账号弥城 micheng83910，登录过期就停下来请用户自己重登，不自行登录）；`douyin_video_summaries` skill；`~/workspace/douyin_analysis/analyze_video.py`；基线 `~/workspace/goals/douyin-favorites-daily-digest/hidden_files/favorites-watermark.md`；PDF 字体与 `build_heji.py` |
| `steam-price-watch-daily-0900`（Steam 游戏降价盯梢） | 每天约 09:42（@user.current） | 查 8 款 Steam 游戏国区价，免费或 5 折以下才提醒，没有就安静 | Steam 官方 appdetails 接口（cc=CN）；脚本 `~/workspace/steam-price-watch/check_steam_prices.py` + `games.json` + `state.json`；清单：GTA5 增强版、双人成行、巫师3、大表哥、赛博朋克2077、空洞骑士、看门狗：军团、哈迪斯2 |
| `amd-points-redeem-daily`（AMD 积分每天兑 20 分） | 每天约 09:42（@user.current） | 把 AMD 开发者积分每天兑 20 分换 Radeon Cloud 算力 | 云浏览器；AMD 开发者站账号 MOYI1（Level 2，150 分，1 分=1 小时，每天最多兑 20 分）；Radeon Cloud / ModelScope 账号 MOYI0802 登录。注意：2026-12-04 至 12-11 连续 8 天因登录过期兑换失败，12-04 兑出的 20 小时券码仍未充进 Radeon Cloud，约 2027-01-03 前须用掉，重建后先让用户重登 MOYI1 再兑 |

## 已暂停 / 已停用（3 个，定义保留、可恢复的只有第 1 个）

| 任务 id | 触发时间 | 用途 | 状态 |
| --- | --- | --- | --- |
| `douyin-viral-reverse-daily-0800`（每日抖音爆款素材逆向十条） | 每天 08:00，Asia/Shanghai | 每天只找素材、打分、给逆向提示词，不生成视频 | 已暂停（用户 2026-12-02 暂停，任务保留、可恢复；不要主动恢复） |
| `pura-x-view-stock-watch`（Pura X View 放货盯梢） | 每 10 分钟 | 盯华为商城 Pura X View 库存 | 已停用（2026-11-26 已转交给另一个 Muse，本 Muse 不再复查、不再通知） |
| `simular-box-use-reminder-1204`（Simular Box 使用提醒） | 一次性，2026-12-04 09:00 | 提醒在 12 月 6 日删机前使用 Simular Box | 已过期 / 已放弃（用户 2026-12-02 已决定不要 Simular Box，主力只留 InstaBox） |

## 不列入本清单的系统任务

`feed-pulse-00` 至 `feed-pulse-23`（每小时 Feed 生成）、`heartbeat`（每 30 分钟）、`profile-image`（每周）为运行环境自带、系统管理，重建时不要手动照抄。

## Prompt 摘要（完整版见 schedules/ 原文）

- **douyin-daily-digest-0600**：读基线水位 → 云浏览器打开抖音收藏页，比基线新的才算新增，登录过期停下不发空日报 → 每条按 `douyin_video_summaries` skill 下载解析、逐帧分析，六部分框架，大白话开头、真实关键帧 → 只出 PDF（纯黑加粗、够大字、嵌关键帧、带书签），存 `~/workspace/goals/douyin-favorites-daily-digest/files/douyin-digests/YYYY-MM-DD-抖音收藏日报.pdf`，交付前打开成品核对 → 更新基线为当日顶部 10 条。无新增不建文件。
- **steam-price-watch-daily-0900**：跑 `check_steam_prices.py` → 有 alert 才发中文提醒（游戏名、折扣、原价→现价），无 alert 安静结束 → 单款查价失败当天不告诉用户，连续 3 天失败才说一次 → 不改清单与阈值，不替用户买游戏、不去 Epic 领游戏。
- **amd-points-redeem-daily**：打开 developer.amd.com.cn/points/redeem 看剩余积分 → 当天只兑 min(20, 剩余)，用页面复制按钮复制券码 → 去 Radeon Cloud 粘贴充值，记录小时数、余额、有效期 → 汇报兑了多少、剩多少、余额多少；剩 0 就说明可停任务 → 登录过期 / 要验证码 / 实名 / 付费就停下请用户自己登录，不自行登录输码，不启动 GPU 实例。
- **douyin-viral-reverse-daily-0800（已暂停）**：关键词 ai视频 / muse视频 / seedance视频 / 可灵视频等海选 20–30 条 → 红线 + 四维打分留 10 条（A 轨视觉大片 + B 轨反差搞怪）→ 分类 → hellotik / mggymm / xiazaitu / SnapAny 下载验证、ffprobe 核对、逐帧读 → 每条给原片高还原版 + 二创升级版提示词（不写“仰头大笑/大笑”）→ 工具与发布调研 → 做 PDF 手册交付。不生成视频，除非用户明确说要。
