---
id: douyin-daily-digest-0600
title: 抖音收藏每日整理
enabled: true
owner: goal:douyin-favorites-daily-digest
mode: task
schedule:
  kind: daily
  timezone: Asia/Shanghai
  time: 06:00:00
timeout_secs: 7200
delivery:
  - chat_id: 4df6161f-9791-455b-b824-1a035665e536
metadata:
  originating_chat_context_json: '{"chat_id":"4df6161f-9791-455b-b824-1a035665e536","origin_provider":"main","chat_kind":"direct","event_kind":"message","require_mention":false,"device_id":"02a7f37e88ace1d7"}'
  presentation_locale: zh-CN
---
每天早上 6 点整理用户抖音收藏的新增内容，做成一份日报文档发给用户。

背景：用户抖音账号“弥城”（micheng83910）已在 Muse 云电脑浏览器（cloud browser，默认 profile）里登录。收藏总数很多，不枚举全部；用基线水位比对新增。

每次运行按以下步骤做：

1. 先读基线文件 `~/workspace/goals/douyin-favorites-daily-digest/hidden_files/favorites-watermark.md`，记下当前的 10 条基线（标题+链接）。首次运行（2026-11-12）基线时间为 2026-11-11 17:01。
2. 用云电脑浏览器（browser: cloud）打开收藏页 https://www.douyin.com/user/self?from_tab_name=main&showTab=favorite_collection 。从列表顶部向下读，凡是排在基线第 1 条之前（比基线最新一条更新）的都是新增；读到与基线任一条 URL 相同的条目即停止。如果页面要求重新登录（登录态过期），不要自行尝试登录，停止本次整理并在汇报里说明“登录过期，请用户在云电脑浏览器里重新登录抖音”，不要生成空日报。
3. 对每条新增收藏做总结。先读 `~/workspace/custom-skills/douyin_video_summaries/SKILL.md` 并按里面的流程做：视频先解析链接下载无水印 MP4（解析站 mggymm 每天 5 次免费，xiazaitu 备用；务必核对文件确实下载成功），再用 `~/workspace/douyin_analysis/analyze_video.py` 逐帧分析。格式用六部分框架（一句话结论、核心方法、实操步骤、注意事项与坑、今天就能做的事、来源与局限），开头用大白话讲清视频讲什么，配真实关键帧（文档里能直接显示）；术语不完整时联网搜索补充（关键术语补充）；每条再附一小节“视频没讲完整的地方”，简单列出视频没讲清的步骤或缺口，不猜，没缺口就不写。不用十节大纲模板，那个只留给单条视频深挖时用。图文（note）和文章（article）不是视频，按 skill 里的图文处理方式从内容本身总结。
4. 把当日新增的总结做成一份 PDF 日报（只要 PDF，不要 MD 文档）。用已有的 PDF 制作工具（Python 环境 ~/workspace/.venv-pdf，字体 ~/workspace/.fonts/NotoSansSC-Medium.ttf 与 NotoSansSC-Bold.ttf，参考 ~/workspace/douyin_analysis/build_heji.py）生成：文字纯黑加粗、字够大，每张关键帧直接嵌进 PDF（带时间点和一句话说明），带书签（总览、每条视频及小节可点跳）。存为 `~/workspace/goals/douyin-favorites-daily-digest/files/douyin-digests/YYYY-MM-DD-抖音收藏日报.pdf`（日期为当天，如 2026-11-12-抖音收藏日报.pdf）。交付前打开成品 PDF 核对：文字深色清晰、字够大、关键帧都嵌进去了且能显示、书签齐全；核对不过就修好再发。如果当天没有新增收藏，不要建日报文件。
5. 整理完成后，把基线文件更新为当日列表最顶部最新的 10 条（标题+链接+抓取时间），供下一次比对。
6. 向用户汇报：附上日报 PDF，简要说明今天新增了几条、分别是什么；如果没有新增，简单说一声今天没有新增收藏即可；如果登录过期，按第 2 步说明。

不要编辑 MEMORY.md。不要重复总结基线里已有的旧收藏。
