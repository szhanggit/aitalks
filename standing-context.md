# 常驻背景（豆包每次开工先读这一份）

_由 Muse 维护，最后更新：2026-12-03。单个任务的背景不重复写在这里之外的常识；这里变了，Muse 会注明。_

## 这是在为什么店干活

- **Selah Head Spa**（Richmond Hill 的一家头疗店），店主是祝弟兄（Guobao / Asher Zhu），Steven 是帮他做线上推广的执行人，Muse 是出题和核对的人，你（豆包）是操作网页的手脚。
- 官网：selahheadspa.com（Steven 自建，GA4 已全站安装）。

## 关键账号与 ID（只许读，不许写进任何外部地方）

- **Google Ads**：Customer ID **741-161-5830**，币种 CAD，时区 GMT-5。登录账号 selahheadspa4u@gmail.com。
- **GA4**：账号「Selah Head Spa」，媒体资源 **496898019**，测量 ID **G-RP1D4JDM51**。
- **byChronos**（预约系统）：商家后台 nova.bychronos.com；顾客预约页在 go.bychronos.com，路径前缀 `/l/richmond-hill-L4B3B1-selah-head-spa-806103/`。

## 测量现状（截至 2026-12-03，这是当前主线）

- 广告花了钱但一直没量准过"真预约"：Ads 里唯一在工作的**主转化**是「点击致电」（电话点击，不是预约）。
- **book_click**：顾客在官网点预约链接时触发的 GA4 关键事件（代理计数，不等于订成）。已于 2026-12-02 导入 Google Ads，设为**次要**转化（只观察，不驱动出价）。
- byChronos 客服已于 2026-12-02 把 GA4 代码（G-RP1D4JDM51）装进预约流程。
- **已证实**：GA4 能收到预约流程的步骤页和步骤事件——路径如 `/a/auth`、`/a/services`、`/a/time`、`/a/resources`，事件如 `select_service`、`select_date`、`select_time_slot`、`booking_step_view`。
- **已证实（2026-12-04，R-001 全天数据）**：完成事件存在，名字是 **`booking_success`**，不是 `booking_complete`（该名字从未存在，先前假设作废；12-03 上午查不到是 GA4 管理清单注册延迟）。2026-12-03：`booking_submit` 6 次、`booking_success` 6 次（6 位用户）、`book_click` 36 次/26 人。没有 "Thanks for your booking!" 标题进数据；最接近完成的路径是 `/a/confirm`（6 用户/14 事件）。
- **转化链已打通（2026-12-05，D-009 → D-010 → D-014 / R-009 → R-014）**：`booking_success` 已标 GA4 关键事件、已导入 Ads 建成转化操作「预约服务（Google Analytics 事件 booking_success）」（主要、仅统计一次、30 天窗口），且「预约服务」目标已设为账号默认并**加入 Search ad 的广告系列专属目标**（该系列专属目标现 4 项：实体店光顾 / 来电潜在客户 / 预约服务 / 出站点击）；`calls to a number on your website` 已降为**次要**；`book_click` 为次要（近 30 天 Ads 侧记到 30 次）。`booking_success` 在 Ads 侧尚为「等待转化记录」（导入后还没等到第一笔广告归因的预约），需过几天复查首笔是否落地。**遗留**：① book Display（已暂停）的专属目标仍不含「预约服务」——重启它之前必须先补加；② Search ad 目标集里的「出站点击」状态配置有误、「实体店光顾」需要注意，成因未查，另行立项；③「来电潜在客户」目标因 calls 降次要而显示配置有误/0 主要，属预期结果。在 booking_success 攒够数据之前：**不要动 Ads 的出价策略设置本身**（Search ad 现为「尽可能争取更多点击次数」）。

## 全局红线（细节见 protocol.md 的安全铁律）

1. 只读为默认，写操作只限任务明确授权的步骤。
2. 预算、出价、广告/系列状态、转化主次设置：未授权一律不动。
3. 密码、验证码永不进本仓库；客人的电话、邮箱不进报告（用姓名+时间指代即可）。
4. 拿不准就停，报 BLOCKED，不要猜。
