# Muse 家底迁移包 — 2026-12-09（每日同步版，源目录 workspace/muse-sync-daily/）

## 包里有什么

- 人设与核心规则：`AGENTS.md`、`SOUL.md`、`IDENTITY.md`、`USER.md`
- 长期记忆：`MEMORY.md` + `memory/`（每日记录、people / groups 索引与细则、bank）
- 偏好与工具备注：`PROACTIVE_PREFERENCES.md`、`TOOLS.md`
- Feed 提示词：`feed-prompt.md`
- 目标工作区（只含每目标的 `GOAL.md`，不含视频 / PDF 等大文件）：`goals/`（16 个目标）
- 自定义 skill（11 个）：`skills/`
- 定时任务备份：`SCHEDULES_BACKUP.md` + 完整 Prompt 原文 `schedules/`（5 个用户任务的定义文件）

## 包里刻意没放什么

- `workspace/goals/` 下的全部文件没全放：光抖音收藏日报一个目标就 7.5G，沙售视频、爆款逆向两个目标各约 650–670M，整个 `workspace/` 约 20G，打成一个 zip 既发不出去、邮箱也收不了。只放了每个目标的 `GOAL.md`；要迁日报 PDF / 原片视频，单独按目标挑着拷。
- 旁聊记忆：本机 `~/side-chats/` 下没有可打包的旁聊记忆文件，如有旁聊，恢复时以主聊 + 本包为准。
- 历史聊天记录、已授权账号 / 订阅、定时任务本身：迁不过去，见 `SCHEDULES_BACKUP.md` 开头。

## 脱敏检查（2026-12-09 已做）

- 对 `TOOLS.md`、`MEMORY.md`、`memory/` 做了扫描：`TOOLS.md` 只是空模板，无任何 credential；赋值式明文密码 / API Key / Secret / Token（`password=...`、`api_key="..."` 这类）命中 0 条；`sk-`、`ghp_`、`AKIA` 开头的真 key 命中 0 条。
- 扫到的只是文字里提到 “cookie / token / Key” 这些词的讨论（比如 DyKnow 审计、硅基流动 Key 该走环境变量的提醒），不是可用的 credential 值，没有把值抄进包里。
- 即便如此，本包仍含全部个人隐私（身份、记忆、目标、偏好）：**绝不外传、不上传公开仓库**，只放私有仓或自己手里的硬盘。GitHub 同步务必用已有的私有仓 `lxq2844625470-code/Muse-sync`，不要新建公开仓。

## 恢复步骤（新环境）

1. 把本包文件放回对应位置：根文件放 `~/`，`memory/` 放 `~/memory/`，`skills/` 放 `~/workspace/custom-skills/`。
2. 按 `SCHEDULES_BACKUP.md` 逐条重建定时任务（3 个启用中 + 1 个暂停保留），重建前先确认登录态。
3. 重新登录 / 重新授权：GitHub、抖音（弥城）、AMD MOYI1、ModelScope MOYI0802 等，逐个由用户本人登录。
4. Feed 提示词按 `feed-prompt.md` 重新填入。

## 推荐的日常同步方式：GitHub 私有仓同步，不是每天发邮件

- 你 2026-12-06 已经建好私有仓 `lxq2844625470-code/Muse-sync`，首批 18 个文件已同步（commit `7ffda04`），源目录 `~/workspace/muse-sync-staging/`。沿用它做增量同步最合适：有版本历史、可回滚、只同步改动的文件、不经过邮箱。
- 每天发邮件的缺点：整包每次都是一份全量附件（现在 3.4M，只放 GOAL.md 的版本；放全量会到 GB 级，邮箱根本发不出去）、邮箱里会长期留存全套隐私、无版本管理、误转发 / 邮箱被盗即全泄漏、附件还可能被邮件服务商扫描。邮件只适合一次性发一次、不适合做日常备份。
