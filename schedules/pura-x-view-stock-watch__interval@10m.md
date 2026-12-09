---
id: pura-x-view-stock-watch
title: Pura X View 放货盯梢
enabled: false
owner: goal:pura-x-view
mode: task
schedule:
  kind: interval
  timezone: Asia/Shanghai
  at: 2026-11-25T20:52:12
  every: 10m
delivery:
  - chat_id: 2b6f3c7f-b673-4e73-bccc-a9a00fede7d0
metadata:
  tags: [cron:automatic-interval-anchor]
  originating_chat_context_json: '{"chat_id":"2b6f3c7f-b673-4e73-bccc-a9a00fede7d0","origin_provider":"main","chat_kind":"direct","event_kind":"message","require_mention":false,"device_id":"8c8ab5bf-3000-4d50-9db4-e6f593cbb4c3"}'
  presentation_locale: zh-CN
---
每 1 小时复查一次华为商城 Pura X View 的库存，只为盯下面两款放货，不要下单、不要加购物车、不要登录购买。

目标 1：Pura X View 12+512，零度白（白色），官网价 6999 元。目标 2：Pura X View 12+256，跃影红（红色），官网价 5999 元。
商品页：https://item.vmall.com/product/comdetail/index.html?prdId=10086683896486&sbomCode=2601010634035（12+256 的页；12+512 在同一商品页选版本，如需不同 sbom 请在页内切换版本确认）。默认送货地：广东深圳龙岗区。

判断标准：只有“加入购物车 / 立即购买”按钮真正可用才算放货。只显示“现货”字样但按钮仍灰色“暂时缺货”不算（锦紫曾出现过这种假闪现）。现货和可预售都算放货，但要写清是哪种、预计发货日是什么。

基线：2026-11-25 15:46 复查时两款都缺货；2026-11-25 晚首次复查结果以本次运行实际看到的为准，不要沿用旧结论。

如果两款仍缺货：不要发消息，保持安静，只在本次运行记录里记下时间与结果。
如果其中一款或两款放货：立即在原聊天通知用户，写清型号、配置、颜色、官网价、现货还是预售、预计发货日、商品页链接，以及差价：12+512 白色 730 账号赚 531、550 账号赚 351；12+256 红色 730 账号赚 631、550 账号赚 451。提醒用户付款前自己再点一次商品页核对库存和结算页积分抵扣。
如果页面被拦截、打不开或无法判断：不要猜有货还是没货，保持安静，在运行记录里写清失败原因，下次继续查。
停止条件：两款都已通知过放货，或用户说停，或到 2026-12-31 积分过期后，请在报告里说明应停止该任务，不要自行删除任务。
