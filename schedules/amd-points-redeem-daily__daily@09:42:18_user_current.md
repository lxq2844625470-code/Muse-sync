---
id: amd-points-redeem-daily
title: AMD 积分每天兑 20 分
enabled: true
owner: goal:amd-radeon-cloud
mode: task
schedule:
  kind: daily
  timezone: '@user.current'
  time: 09:42:18
delivery:
  - chat_id: 808e0304-3ef6-40e2-9564-b417a7eb3d1d
metadata:
  tags: [cron:timing-window:3600s]
  originating_chat_context_json: '{"chat_id":"808e0304-3ef6-40e2-9564-b417a7eb3d1d","origin_provider":"main","chat_kind":"direct","event_kind":"message","require_mention":false,"device_id":"8c8ab5bf-3000-4d50-9db4-e6f593cbb4c3"}'
  presentation_locale: zh-CN
---
每天帮用户把 AMD 开发者积分兑换成 Radeon Cloud 算力。账号：AMD 开发者站 MOYI1（Level 2），魔搭账号 MOYI0802。

每运行一次做以下事：
1. 用云浏览器打开 developer.amd.com.cn/points/redeem，先看当前剩余开发者积分是多少。总共 150 分，1 分 = 1 小时 Radeon Cloud 算力，每账号每天最多兑 20 分。
2. 当天只兑 min(20, 剩余积分) 分，不要一次兑 150。点“去兑换”，用页面自己的复制按钮复制兑换券码，不要手抄、不要让 AI 抄码。
3. 按页面流程去 AMD Radeon Cloud 平台，用 GitHub 或魔搭账号登录（如需登录），在 Redeem Credits 处粘贴券码并确认充值，记录充入的小时数、Radeon Cloud 当前余额和有效期。
4. 向用户汇报：今天兑了多少分、充了多少小时、还剩多少分、Radeon Cloud 余额多少。如果剩余积分为 0，汇报全部兑完，并说明这个每日任务可以停了。
5. 如果登录过期、需要验证码、实名或付费，不要自行登录或输入验证码，停下来向用户汇报，让用户自己登录后再继续。
6. 不要启动任何 GPU 实例，不要烧算力。

第一天运行还需顺带核查一次魔搭 AMD 联合激励计划 2.0（modelscope.cn/events/247）：是否已参与、100 小时 AMD GPU Notebook 是否已出现在“我的 Notebook”里；之后每天只做积分兑换，不重复查这一项。
