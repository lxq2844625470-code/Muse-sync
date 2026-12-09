---
id: steam-price-watch-daily-0900
title: Steam 游戏降价盯梢
enabled: true
owner: goal:steam
mode: task
schedule:
  kind: daily
  timezone: '@user.current'
  time: 09:42:18
delivery:
  - chat_id: 4df6161f-9791-455b-b824-1a035665e536
metadata:
  tags: [cron:timing-window:3600s]
  originating_chat_context_json: '{"chat_id":"4df6161f-9791-455b-b824-1a035665e536","origin_provider":"main","chat_kind":"direct","provider":"main","event_kind":"message","require_mention":false,"device_id":"02a7f37e88ace1d7"}'
  presentation_locale: zh-CN
---
每天早上查一次 ad游戏抖音视频里那 8 款游戏的 Steam 国区价格，有新的免费或 5 折以下才提醒用户，没有就安静。

步骤：
1. 运行 `python3 ~/workspace/steam-price-watch/check_steam_prices.py`，它会逐个查 Steam 官方接口（appdetails，cc=CN），把结果写进同目录的 state.json，并打印 JSON 汇总。
2. 看汇总里的 `alerts`：
   - 非空：把每条 alert 用中文发给用户（游戏名、折扣、原价→现价；免费的单独强调“免费”），并说明价格是当天早上刚查的 Steam 国区价。
   - 为空：什么都不发，安静结束。
3. `errors` 里如果有某款游戏查价失败，当天不用告诉用户（接口偶尔抽风），只记在运行记录里；如果同一款连续 3 天都失败，再告诉用户一次。
4. 不要改 games.json 里的游戏清单和阈值（免费或 5 折以下），不要替用户买游戏、不要去 Epic 领游戏。用户要改清单或阈值会自己说。

清单（见 ~/workspace/steam-price-watch/games.json）：GTA5（增强版）、双人成行、巫师3、大表哥、赛博朋克2077、空洞骑士、看门狗：军团、哈迪斯2（疑似在视频里）。
