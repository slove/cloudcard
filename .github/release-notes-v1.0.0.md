# CloudCard v1.0.0

Self-hosted digital goods card shop. Free edition + lifetime buyout Pro (¥268 / ~$40).
Live demo: https://cloudcard.tulu.fan (demo account `demo / demo123`, read-only)

## Highlights
- Single binary, embedded web UI, SQLite — download and run, no dependencies
- Storefront: multi-product list or single-product page, dark/light theme, mobile friendly, Chinese/English UI
- Admin: products, card inventory (encrypted at rest), orders, coupons, payment settings, site settings, license
- Payments: EPay aggregator (Alipay/WeChat) + USDT (TRC20) with automatic on-chain confirmation
- Anti-oversell stock locking, idempotent payment callbacks, audit log
- Free edition: 10 products, 300 orders/month, single payment channel, CloudCard footer
- Pro buyout: unlimited, remove branding, coupons, stats, API, multiple channels; ¥268 / ~$40 one-time, lifetime, no subscription or renewals, up to 3 deployments

## Download
- `cloudcard-linux-amd64` — x86_64 servers
- `cloudcard-linux-arm64` — ARM64 servers (e.g. Oracle Ampere)
- Verify with `sha256sum -c SHA256SUMS`

## Quick start
```bash
chmod +x cloudcard-linux-amd64
SECRET_KEY='change-to-a-long-random-string-and-back-it-up' ./cloudcard-linux-amd64
# open http://localhost:8080 — admin password is generated and printed to the log on first run
```

## Notes
- Pro is bought once via Creem (¥268 / ~$40, lifetime, no subscription or renewals); the license key is emailed after payment and activated in the admin, up to 3 deployments per license. Buy Pro: https://www.creem.io/product/prod_2dng5JBQYOp2UpMNum9oc1
- USDT (TRC20): fill in your receiving address and rate in Payment settings; on-chain payments are verified automatically and cards are delivered on confirmation.
- Cards are delivered instantly after payment; buyers can also retrieve them any time with order number + email.

---

# 云卡 CloudCard v1.0.0

自部署自动发卡系统。免费版 + ¥268 终身买断专业版（约 $40）。
在线演示：https://cloudcard.tulu.fan（演示账号 `demo / demo123`，只读）

## 亮点
- 单二进制、内嵌前端、SQLite，下载即跑零依赖
- 前台：多商品列表/单商品页自动切换，明暗主题，小屏适配，中英文界面
- 后台：商品、卡密库存（加密存储）、订单、优惠券、支付设置、站点设置、授权
- 支付：易支付聚合（支付宝/微信）+ USDT（TRC20，链上到账自动确认）
- 下单锁库存防超卖、支付回调幂等、操作审计
- 免费版：10 个商品、月 300 单、单支付通道、页脚带云卡品牌
- 专业版买断：不限量、去品牌、优惠券、统计、API、多通道；¥268 一次买断（约 $40）、终身使用、无订阅无续费、最多激活 3 套部署

## 下载
- `cloudcard-linux-amd64` — x86_64 服务器
- `cloudcard-linux-arm64` — ARM64 服务器（如甲骨文 Ampere）
- 用 `sha256sum -c SHA256SUMS` 校验

## 快速开始
```bash
chmod +x cloudcard-linux-amd64
SECRET_KEY='请改成随机长串并备份' ./cloudcard-linux-amd64
# 打开 http://localhost:8080，首次运行管理员密码随机生成并打印到日志
```

## 说明
- 专业版经 Creem 一次买断（¥268 / 约 $40，终身使用、无订阅无续费），付款后授权码发至邮箱、在后台填码激活，一份授权最多激活 3 套部署；购买专业版：https://www.creem.io/product/prod_2dng5JBQYOp2UpMNum9oc1
- USDT（TRC20）：在支付设置填收款地址与汇率，系统自动核对链上到账，到账确认后自动发卡。
- 付款成功立即自动发卡，买家也可凭订单号+邮箱随时在订单查询页找回。
