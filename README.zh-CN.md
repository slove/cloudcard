<p align="center"><a href="README.md">English</a> | <strong>简体中文</strong></p>

<h1 align="center">云卡 CloudCard</h1>

<p align="center">可自部署的自动发卡系统 —— 单二进制运行，卖软件授权、会员额度、兑换码，付款后自动发卡。</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-v1.0.0-2563eb?style=flat-square" alt="版本 v1.0.0">
  <img src="https://img.shields.io/badge/platform-linux%20amd64%20%7C%20arm64-6b7280?style=flat-square" alt="平台 Linux amd64 / arm64">
  <img src="https://img.shields.io/badge/license-proprietary-8a6d3b?style=flat-square" alt="许可 专有">
  <img src="https://img.shields.io/badge/demo-online-2ea44f?style=flat-square" alt="演示 在线">
</p>

<p align="center">
  <a href="https://cloudcard.tulu.fan"><img src="https://img.shields.io/badge/%E5%9C%A8%E7%BA%BF%E6%BC%94%E7%A4%BA-cloudcard.tulu.fan-2563eb?style=for-the-badge" alt="在线演示"></a>
  <a href="../../releases"><img src="https://img.shields.io/badge/%E4%B8%8B%E8%BD%BD-%E5%85%8D%E8%B4%B9%E7%89%88-374151?style=for-the-badge" alt="下载免费版"></a>
  <a href="https://cloudcard.tulu.fan/pricing"><img src="https://img.shields.io/badge/%E5%AE%9A%E4%BB%B7-%E5%85%8D%E8%B4%B9%20%2F%20%E4%B8%93%E4%B8%9A%E7%89%88%20%C2%A5268-374151?style=for-the-badge" alt="定价"></a>
</p>

云卡是一套可自部署的自动发卡系统：单二进制运行、内嵌前端、SQLite
存储，下载即可安装，不需要先装数据库或运行时环境。适合销售软件授权、
会员额度、兑换码等卡密类商品：买家付款后自动发卡，凭订单号与邮箱
随时查卡。数据全部在你自己的服务器上。

## 界面截图

<table>
  <tr>
    <td align="center" width="50%"><img src="https://cloudcard.tulu.fan/shots/zh/home-light.png" alt="店铺首页（浅色）" width="100%"><br><sub>店铺首页 — 浅色</sub></td>
    <td align="center" width="50%"><img src="https://cloudcard.tulu.fan/shots/zh/home-dark.png" alt="店铺首页（深色）" width="100%"><br><sub>店铺首页 — 深色</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="https://cloudcard.tulu.fan/shots/zh/admin-dashboard.png" alt="后台总览" width="100%"><br><sub>后台总览</sub></td>
    <td align="center"><img src="https://cloudcard.tulu.fan/shots/zh/admin-license.png" alt="授权激活" width="100%"><br><sub>授权激活</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="https://cloudcard.tulu.fan/shots/zh/pricing.png" alt="定价页" width="100%"><br><sub>定价页</sub></td>
    <td align="center"><img src="https://cloudcard.tulu.fan/shots/zh/home-mobile.png" alt="手机小屏" width="230"><br><sub>手机小屏</sub></td>
  </tr>
</table>

## 功能

- **店铺前台**：多商品列表（分类、搜索）与单商品套餐卡自动切换——
  只有 1 个商品时首页自动变成单品页，不显空；商品详情下单；支付
  等待页自动轮询；取卡页；订单查询（订单号 + 邮箱）。
- **明暗主题 + 小屏**：跟随系统并可手动切换、记住偏好；手机端单列
  布局与底部购买栏。
- **商家后台**：总览、商品与套餐、卡密库存（批量导入、掩码展示）、
  订单（补发/退款标记）、优惠券、支付设置、站点设置、授权、审计日志。
- **发卡正确性**：下单事务预留卡密，并发下单不超卖；支付回调幂等，
  重复通知不重复发卡；卡密 AES-GCM 加密存储；订单超时自动释放库存。
- **账号安全**：管理员密码哈希存储、服务端会话、登录失败限流。
  发布版没有任何默认密码，首次启动随机生成并打印在日志中，
  或用 `ADMIN_PASSWORD` 预设。

## 免费版与专业版

| | 免费版 | 专业版（¥268 一次性买断，约 $40） |
|---|---|---|
| 商品数量 | 最多 10 个 | 不限 |
| 订单量 | 每月最多 300 单 | 不限 |
| 支付通道 | 单通道 | 多通道 |
| 优惠券 | — | ✓ |
| 数据统计 / API | 基础 | ✓ |
| 页脚品牌 | 显示「由云卡提供」 | 可去除 |
| 授权 | 免费使用 | 终身使用，无订阅无续费，最多激活 3 套部署 |

专业版通过 Creem 一次买断（¥268，约 $40 以美元结算），终身使用、
无订阅无续费。付款后授权码发到邮箱，在后台「授权」页填码即可激活。
一份授权最多可同时激活 3 套部署。

**[在 Creem 购买专业版](https://www.creem.io/product/prod_2dng5JBQYOp2UpMNum9oc1)**

详情见[定价页](https://cloudcard.tulu.fan/pricing)。

## 快速安装

### 方式一：下载二进制（推荐）

从 [Releases](../../releases) 下载对应架构的 `cloudcard-linux-amd64`
或 `cloudcard-linux-arm64`，校验后运行：

```bash
sha256sum -c SHA256SUMS
chmod +x cloudcard-linux-amd64
mkdir -p /opt/cloudcard/data
ADMIN_PASSWORD='请改成强密码' \
SECRET_KEY='请改成随机长串并备份' \
DATA_DIR=/opt/cloudcard/data \
PUBLIC_BASE_URL=https://shop.example.com \
./cloudcard-linux-amd64
# 打开 http://服务器IP:8080 ，后台 /admin/login
```

生产环境建议用 systemd 守护并在前面套 Nginx/Caddy 做 HTTPS 反代：

```ini
[Unit]
Description=CloudCard
After=network.target

[Service]
WorkingDirectory=/opt/cloudcard
Environment=ADDR=127.0.0.1:8080 DATA_DIR=/opt/cloudcard/data
Environment=ADMIN_PASSWORD=请改强密码 SECRET_KEY=请改随机长串
Environment=PUBLIC_BASE_URL=https://shop.example.com
ExecStart=/opt/cloudcard/cloudcard-linux-amd64
Restart=always

[Install]
WantedBy=multi-user.target
```

### 方式二：Docker

把下载的二进制与仓库里的 `docker-compose.yml` 放在同一目录，
改好其中的密码、密钥与域名后：

```bash
docker compose up -d
```

数据保存在 `./data`（SQLite 数据库与密钥文件），备份整个目录即可。
**`SECRET_KEY` 丢失后已加密卡密无法解密，务必妥善备份。**

### 配置项（环境变量）

| 变量 | 默认 | 说明 |
|---|---|---|
| `ADDR` | `:8080` | 监听地址 |
| `DATA_DIR` | `./data` | 数据目录（数据库、密钥文件） |
| `ADMIN_USERNAME` | `admin` | 首次初始化管理员用户名 |
| `ADMIN_PASSWORD` | 空 | 首次初始化管理员密码；为空时随机生成并打印日志 |
| `SECRET_KEY` | 空 | 卡密加密密钥；为空时在数据目录生成密钥文件 |
| `PUBLIC_BASE_URL` | 空 | 站点公网地址（支付回调地址据此拼接） |
| `LICENSE_MODE` | `creem` | 授权校验模式；未配置校验时激活会明确报错 |

## 在线演示

- 店铺前台：https://cloudcard.tulu.fan —— 可下单体验演示支付，
  不真实扣款。
- 商家后台：账号 `demo` / 密码 `demo123` —— 只读浏览，卡密与支付
  密钥脱敏，演示数据每 6 小时自动重置。
- 定价页：https://cloudcard.tulu.fan/pricing

## 支付与授权说明

商户卖卡的货款走商户自己的支付通道，不经过云卡：

- **支付宝 / 微信**：通过易支付聚合通道收款（个人无法直接开通官方
  商户支付，聚合通道是通行做法）。在后台「支付设置」填聚合商给的
  网关地址、商户 PID 与密钥并开启通道；服务器需设置
  `PUBLIC_BASE_URL` 以便接收支付回调，回调验签通过后自动发卡。
- **USDT（TRC20）**：后台填收款地址与汇率后，下单页展示收款信息；
  链上到账确认需要外部监听服务通知系统（见下方未接通项），
  未接入监听前请勿单独开启 USDT 通道对外收款。
- 通道未配置时下单会明确报错，不会预留卡密、不会假装接通。

专业版激活：

1. [在 Creem 购买专业版](https://www.creem.io/product/prod_2dng5JBQYOp2UpMNum9oc1)，付款后授权码发送到你的邮箱。
2. 登录后台「授权」页，输入授权码点激活。不绑定域名，部署标识可选，
   仅用于区分多套部署。
3. 激活后免费版限制立即解除；一份授权最多激活 3 套部署，换服务器时
   先在旧部署停用当前部署释放名额，再到新服务器用同一授权码激活。

## 常见问题

**买断后能用多久？** 终身使用。¥268 一次买断（约 $40），无订阅
无续费，授权永不过期。

**可以装几套？换服务器怎么办？** 一份授权最多同时激活 3 套部署。
换服务器时先在旧部署后台停用当前部署释放名额，再到新服务器填入
同一授权码激活即可。

**免费版够用吗？** 10 个商品、每月 300 单、单支付通道，适合起步
验证；量起来后再买断升级，数据无缝保留。

**数据存在哪？** 全部在你自己服务器的 `DATA_DIR` 里（SQLite），
备份该目录即可迁移。

**能退款吗？** 购买后 14 天内、授权未激活可申请退款，具体以购买
页面条款为准。

**发货邮件？** 当前版本买家凭订单号 + 邮箱在订单查询页取卡；
邮件通知在规划中。

## 当前未接通项（购买前请先看）

如实说明，不夸大：

- **Creem 授权校验尚未用真实生产密钥做端到端验证。** 购买与激活
  流程已实现，但最初几笔真实购买同时也是它的线上验证。
- **易支付通道尚未用真实商户账号验证。** 验签与回调处理已实现并
  有模拟回调测试覆盖，但还没跑过真实聚合商账号。
- **USDT 无内置链上监听。** 下单页能展示收款信息，但自动到账确认
  需要外部监听服务，本版本不包含。
- **暂无发货邮件**（未接 SMTP），买家通过订单查询页取卡。

## 许可

本仓库仅提供产品介绍、文档与免费版二进制下载，源码不公开。
软件使用受 [LICENSE](LICENSE) 约束，正式条款以官网为准。
