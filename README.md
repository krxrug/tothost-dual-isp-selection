# tothost双isp怎么选：GT 和 D 都标双 ISP，价格从 $9 到 $187.36，你的场景该买哪一档？（附全套餐价格表与开通时间说明）

TotHost 标着“双 ISP”的产品有两条线，价格差了一倍多：**TOT GT 是 250Mbps 独享带宽、单台最多 24 个 Dual ISP IPv4，官方现行价 $23.68/月起（含 VAT）；TOT D 是 200Mbps 共享带宽、单台最多 1 个 Dual ISP IPv4，$9/月起。** 名字里都带 Dual ISP，但这两条线能干的活完全不同——GT 用来分摊多账号、多 IP 的业务，D 只适合“我要一个越南双 ISP IP”的轻量用途。

下面把两边的配置、官方最新调价、IP 上限、开通时间、带宽承诺逐一摊开，再补上 TOT K / M / VDC 三条非双 ISP 产品线的完整价格，方便你确认自己没买错线。

> **大多数人怎么选**
> - 需要 3 个以上越南双 ISP IP，或要跑直播、多账号、多店铺：选 **TOT GT**，GT-A（2 核 4G，最多 3 IP）$23.68/月起。
> - 只要一个双 ISP IP 做店铺登录、建站、轻量代理：选 **TOT D**，D11（1 核 1G）$9/月、D12（1 核 2G）$11/月。
> - 预算压到最低、不在意是否双 ISP：TOT K 最低 $3/月，但它是单线路、普通 IPv4。
>
> 👉 [查看 TOT GT 四档配置与官方现价](https://billing.tothost.vn/aff.php?aff=501&gid=21)

## “双 ISP”在 TotHost 这里到底指什么

官方页面用的词是 `Dual ISP IPv4` 和 `Duo ISP IPv4`，没有再往下解释技术实现，也没有把“住宅 IP”写进产品定义。**“越南住宅 IP”“原生 IP”是第三方测评和优惠站的说法**，官方文案里找不到这两个词。你在别处看到“双 ISP 住宅 IP”这种连写，来源基本都是第三方归纳。

真正影响选购的差别不在“是不是双 ISP”，而在下面这张官方对比表：

|  | TOT GT | TOT D | TOT M |
| --- | --- | --- | --- |
| 带宽 | 独享 250Mbps（承诺 90%） | 共享 200Mbps | 共享 150Mbps |
| IP | 默认 Dual ISP IPv4，最多 24 个/台 | 默认 Dual ISP IPv4，最多 1 个/台 | 默认普通 IPv4，最多 2 个/台 |
| 备份 | 每周备份 | 2 个快照 + 每月备份 | 2 个快照 + 每月备份 |
| 开通 | 初始化约 2 天，重装 2–3 小时 | 自动即时开通 | 自动即时开通 |
| 系统 | Windows、Linux | Windows（D22 起）、Linux | Windows（M22 起）、Linux |
| 扩容 | 加资源，最多再加 23 个 IP | 加资源，**不能加 IP** | 加资源，可加 1 个 IP |

三条 VM 产品线里，只有 GT 和 D 是双 ISP。TOT M 便宜，但它是普通 IPv4，把它当双 ISP 买会踩空。GT 和 D 的核心分界在 IP 数量：D 全系最多 1 个 IP，加不了；GT 从 3 个起步，最高 24 个。

## 价格先说清楚：GT 已经调过一轮价

这是本文最需要提醒的一点。很多中文优惠站现在还在写 GT“$16/月起步”，那是 **2026 年 4 月 1 日之前**的价格。TotHost 在 2026 年 3 月 25 日发过一份官方调价公告，原因是硬件供应链成本上涨，其中 TOT K、TOT M、TOT D、TOT VDC 的默认套餐价格不变，只调整了升级资源单价；**TOT GT 的默认套餐价格整体上调**，新价格自 2026 年 4 月 1 日起执行：

| 套餐 | vCPU | 内存 | SSD | 最大 Dual ISP IPv4 | 带宽 | 官方现价（含 VAT，月付） |
| --- | --- | --- | --- | --- | --- | --- |
| TOT GT-A | 2 | 4 GB | 40 GB | 3 | 250Mbps 独享 | $23.68 |
| TOT GT-B | 4 | 8 GB | 50 GB | 6 | 250Mbps 独享 | $42.16 |
| TOT GT-C | 8 | 16 GB | 200 GB | 13 | 250Mbps 独享 | $90.56 |
| TOT GT-D | 16 | 32 GB | 500 GB | 24 | 250Mbps 独享 | $187.36 |

公告里还有一句对老用户很关键：**新价格只适用于新购买，2026 年 4 月 1 日之前购买的服务和升级资源，续费继续按调价前的价格执行。** 所以你现在看到的“$16 起”不是假信息，是过期信息。

官方购物车页本身不显示金额，只列配置和 `PRE-ORDER` 状态，实际价格要在结账环节确认。

👉 [在 TOT GT 订购页核对当前四档价格](https://billing.tothost.vn/aff.php?aff=501&gid=21)

## TOT GT 全套餐：独享带宽、可堆 IP 的那条线

四档全部是 VMware 虚拟化、不限流量、250Mbps 独享带宽，配置取自官方购物车页：

| 套餐 | CPU / 内存 / 硬盘 | 最大双 ISP IP | 价格（美元/月，含 VAT） | 购买 |
| --- | --- | --- | --- | --- |
| TOT GT-A | 2 vCPU（Gold）/ 4 GB / 40 GB SSD | 3 | $23.68 | [开通 GT-A](https://billing.tothost.vn/aff.php?aff=501&gid=21) |
| TOT GT-B | 4 vCPU（Gold）/ 8 GB / 50 GB SSD | 6 | $42.16 | [开通 GT-B](https://billing.tothost.vn/aff.php?aff=501&gid=21) |
| TOT GT-C | 8 vCPU（Gold）/ 16 GB / 200 GB SSD | 13 | $90.56 | [开通 GT-C](https://billing.tothost.vn/aff.php?aff=501&gid=21) |
| TOT GT-D | 16 vCPU（Gold）/ 32 GB / 500 GB SSD | 24 | $187.36 | [开通 GT-D](https://billing.tothost.vn/aff.php?aff=501&gid=21) |

注意 GT-B 的最大 IP 数是 **6 个**，官方购物车写得很明确，有些第三方表格写成“1–7 个”，那是错的。GT-C 的 CPU 也有第三方写成 10 核，官方购物车是 8 vCPU，以官方为准。

官方产品页另有一句扩容说明：GT 默认可扩到 30 核 / 256 GB 内存 / 4TB SSD / 1G 带宽，IP 最多再加 23 个。也就是说单台机器理论上能堆到很高，但每加一个 IP 都是另外计费的，具体单价要在购物车里看。

## TOT D 全套餐：一个双 ISP IP 的入门线

D 系列是 VMware、SSD、200Mbps 共享带宽、不限流量，全系 **最多 1 个双 ISP IP，不能追加**。价格来自第三方整理，D 系列默认套餐未受 2026 年 4 月调价影响：

| 套餐 | CPU / 内存 / 硬盘 | 带宽 | 价格（美元/月） | 购买 |
| --- | --- | --- | --- | --- |
| TOT D11 | 1 核 / 1 GB / 20 GB | 200Mbps 共享 | $9.00 | [开通 D11](https://billing.tothost.vn/aff.php?aff=501&pid=246) |
| TOT D12 | 1 核 / 2 GB / 20 GB | 200Mbps 共享 | $11.00 | [开通 D12](https://billing.tothost.vn/aff.php?aff=501&pid=248) |
| TOT D22 | 2 核 / 2 GB / 40 GB | 200Mbps 共享 | $16.20 | [开通 D22](https://billing.tothost.vn/aff.php?aff=501&pid=249) |
| TOT D24 | 2 核 / 4 GB / 40 GB | 200Mbps 共享 | $19.80 | [开通 D24](https://billing.tothost.vn/aff.php?aff=501&pid=250) |
| TOT D33 | 3 核 / 3 GB / 40 GB | 200Mbps 共享 | $20.20 | [开通 D33](https://billing.tothost.vn/aff.php?aff=501&pid=251) |
| TOT D36 | 3 核 / 6 GB / 60 GB | 200Mbps 共享 | $27.40 | [开通 D36](https://billing.tothost.vn/aff.php?aff=501&pid=252) |
| TOT D44 | 4 核 / 4 GB / 60 GB | 200Mbps 共享 | $25.40 | [开通 D44](https://billing.tothost.vn/aff.php?aff=501&pid=253) |
| TOT D46 | 4 核 / 6 GB / 80 GB | 200Mbps 共享 | $29.80 | [开通 D46](https://billing.tothost.vn/aff.php?aff=501&pid=254) |
| TOT D68 | 6 核 / 8 GB / 100 GB | 200Mbps 共享 | $36.60 | [开通 D68](https://billing.tothost.vn/aff.php?aff=501&pid=255) |
| TOT D610 | 6 核 / 10 GB / 120 GB | 200Mbps 共享 | $40.20 | [开通 D610](https://billing.tothost.vn/aff.php?aff=501&pid=256) |

D 系列只有 D22 及以上才支持 Windows，D11 和 D12 只能装 Linux。想用 Windows 又要省钱，别从 D11 起步。

## 另外三条线：K、M、VDC 不是双 ISP

把这几条线列全，是为了让你确认自己没被“双 ISP”三个字带偏。价格为第三方整理，美元月付，实际以下单页为准。

**TOT K（KVM，100Mbps，不限流量，可选 CMC 或 VNPT 线路，普通 IPv4）**

| 配置 | 价格 | 购买 |
| --- | --- | --- |
| 1 核 / 512 MB / 8 GB | $3.00 | [查看 TOT K](https://billing.tothost.vn/aff.php?aff=501&gid=13) |
| 1 核 / 1 GB / 20 GB | $3.56 | [查看 TOT K](https://billing.tothost.vn/aff.php?aff=501&gid=13) |
| 1 核 / 2 GB / 20 GB | $4.92 | [查看 TOT K](https://billing.tothost.vn/aff.php?aff=501&gid=13) |
| 2 核 / 2 GB / 20 GB | $6.40 | [查看 TOT K](https://billing.tothost.vn/aff.php?aff=501&gid=13) |
| 2 核 / 2 GB / 40 GB | $7.20 | [查看 TOT K](https://billing.tothost.vn/aff.php?aff=501&gid=13) |
| 2 核 / 4 GB / 20 GB | $7.28 | [查看 TOT K](https://billing.tothost.vn/aff.php?aff=501&gid=13) |
| 2 核 / 4 GB / 40 GB | $8.28 | [查看 TOT K](https://billing.tothost.vn/aff.php?aff=501&gid=13) |
| 4 核 / 4 GB / 60 GB | $12.00 | [查看 TOT K](https://billing.tothost.vn/aff.php?aff=501&gid=13) |

**TOT M（VMware，150Mbps 共享，1 个普通 IPv4，M22 起支持 Windows）**

| 配置 | 价格 | 购买 |
| --- | --- | --- |
| 1 核 / 1 GB / 20 GB | $5.80 | [查看 TOT M](https://billing.tothost.vn/aff.php?aff=501&gid=1) |
| 1 核 / 2 GB / 20 GB | $7.80 | [查看 TOT M](https://billing.tothost.vn/aff.php?aff=501&gid=1) |
| 2 核 / 2 GB / 40 GB | $13.00 | [查看 TOT M](https://billing.tothost.vn/aff.php?aff=501&gid=1) |
| 2 核 / 4 GB / 40 GB | $16.60 | [查看 TOT M](https://billing.tothost.vn/aff.php?aff=501&gid=1) |
| 3 核 / 3 GB / 40 GB | $36.40 | [查看 TOT M](https://billing.tothost.vn/aff.php?aff=501&gid=1) |
| 3 核 / 6 GB / 60 GB | $24.20 | [查看 TOT M](https://billing.tothost.vn/aff.php?aff=501&gid=1) |
| 4 核 / 4 GB / 60 GB | $22.20 | [查看 TOT M](https://billing.tothost.vn/aff.php?aff=501&gid=1) |
| 4 核 / 6 GB / 80 GB | $26.60 | [查看 TOT M](https://billing.tothost.vn/aff.php?aff=501&gid=1) |
| 6 核 / 8 GB / 100 GB | $23.40 | [查看 TOT M](https://billing.tothost.vn/aff.php?aff=501&gid=1) |
| 6 核 / 10 GB / 120 GB | $37.00 | [查看 TOT M](https://billing.tothost.vn/aff.php?aff=501&gid=1) |

M 系列另提供 7 天短租，1 核 1G 为 $1.8/7 天、6 核 10G 为 $9.72/7 天，适合先试线路。这张表里 3 核 3G 比 3 核 6G 贵、6 核 8G 比 4 核 4G 略贵，排序是第三方照抄的，看着不合理，下单前请以购物车实际金额为准。

**TOT VDC（经销商套餐，VMware，200Mbps，不限流量，可自行开多个 IP 分配）**

| 配置 | 最大 IP | 价格 | 购买 |
| --- | --- | --- | --- |
| 5 核 / 10 GB / 100 GB | 8 | $25.80 | [查看 VDC](https://billing.tothost.vn/aff.php?aff=501&gid=16) |
| 10 核 / 20 GB / 200 GB | 12 | $57.64 | [查看 VDC](https://billing.tothost.vn/aff.php?aff=501&gid=16) |
| 20 核 / 40 GB / 400 GB | 24 | $89.80 | [查看 VDC](https://billing.tothost.vn/aff.php?aff=501&gid=16) |
| 30 核 / 60 GB / 500 GB | 32 | $150.84 | [查看 VDC](https://billing.tothost.vn/aff.php?aff=501&gid=16) |
| 40 核 / 60 GB / 600 GB | 48 | $177.88 | [查看 VDC](https://billing.tothost.vn/aff.php?aff=501&gid=16) |
| 60 核 / 80 GB / 800 GB | 64 | $249.48 | [查看 VDC](https://billing.tothost.vn/aff.php?aff=501&gid=16) |

VDC 的 IP 数量比 GT 还多，但它是给转售用的资源池，不是让你在一台机器上堆 64 个独立环境跑业务。个人用不上。

## 几个容易踩的坑

**250Mbps 承诺的是 90%，不是任何时候都满速。** 官方产品页写的是“独享 250Mbps，承诺 90%”，同时给了国际带宽免责说明：视区域不同，国际方向可能达不到标称速度，原因包括对端服务器主要面向本地用户、没有为国际访问优先分配资源，或者客户端自己的国际线路受限、拥塞。你要拿它跑面向中国用户的业务，实际速度取决于两端，别只按 250Mbps 算容量。

**GT 是预订单，不是下单即用。** 官方购物车标 `PRE-ORDER` 并写“3–24 小时内可用”，同一个官网的产品页却写初始化约需 2 天、重装 2–3 小时。两个说法都是官方的，互相打架。按 1–2 天做排期更稳，赶时间的项目别把上线日压在开通日当天。

**GT-B 是 6 个 IP，不是 7 个。** 第三方表格的“1–7 个”是错的，官方购物车写“Upto 6”。

**D 系列加不了 IP。** 官方对比表里 D 的扩容栏写的是“加 0 IP”。要多个 IP 只能从 GT 起步，或者上 VDC。

**当前没有已核验的 GT 有效优惠码。** 2026 年 10 月的五周年庆（`TOTBDAY` 七折、`BDAYJOY` 四折）适用的是 TOT K、TOT M、TOT VDC，公告里明确排除了 GT，而且活动 10 月 25 日就结束了。4 月调价时配合的 `TOTGETHER` 九折只管 4 月 1 日至 7 日。第三方测评里提到的 `TOTGT` 循环 85 折是 2025 年的信息，官网当前页面没有标注，能不能用只能结账时自己试一次，别把它算进预算。

**支付方式**：PayPal、支付宝、USDT 都支持，对国内用户来说比只能刷卡的商家省事。

## 按场景选，不用纠结

**跑 TikTok、直播、多账号、多店铺**：走 GT。按你实际要用的环境数选档位——3 个以内 GT-A，4 到 6 个 GT-B，7 到 13 个 GT-C，14 个以上 GT-D。多花的钱主要买的是 IP 数量和独享带宽，不是 CPU。第三方测评常把它归到 TikTok、直播、电商场景，但**没有任何官方或实测材料能保证某个平台一定解锁成功**，IP 质量最终要你自己用起来才知道。

**只要一个越南双 ISP IP 做店铺登录、独立站、轻量代理**：D11 $9/月或 D12 $11/月。D12 多 2 美元换 1GB 内存，跑面板和轻量服务更从容，这 2 美元值得加。

👉 [用 D11 开一台入门双 ISP VPS](https://billing.tothost.vn/aff.php?aff=501&pid=246)

**预算优先，能装 Windows 就行**：TOT M 从 M22 起支持 Windows，起价 $5.80，但它是普通 IPv4、150Mbps 共享。要双 ISP 就不能选它。

**要开多个 IP 转售给别人**：VDC，$25.80/月起给 8 个 IP。

## 下单前先测，再决定

官方提供 Looking Glass 工具，第三方测评给过两条测试 IP：`103.197.185.252`（VNPT 线路）和 `103.70.115.252`（CMC 线路，走 lumen CMI）。第三方对线路的归纳是 VNPT 对中国电信、联通更友好，CMC 对中国移动更友好，这只是一家测评的判断，你自己的城市和运营商可能不一样，ping 一下、traceroute 一下再下单，比看推荐靠谱。

另外官方对 TOT GT 提供 **24 小时免费试用**（250Mbps 独享带宽），拿真实业务跑一轮再付钱，比看参数表有用。

## 常见问题

**双 ISP 是不是住宅 IP？**
官方只写 Dual ISP IPv4，没有“住宅 IP”这个定义。第三方文章把它描述成越南住宅 IP、原生 IP，这种说法可以参考，但不要当成官方承诺去跟客服争论。

**GT 和 D 都是双 ISP，到底差在哪？**
三处：带宽独享还是共享、IP 上限 24 还是 1、开通是等 1–2 天还是即时。价格差本身就来自这三项。

**$23.68 的 GT-A 够不够用？**
够不够看 IP 数量，不看 CPU。2 核 4G 跑三五个浏览器环境或轻量直播推流没问题，要同时开十几个环境就该上 GT-B 或 GT-C。

**能装 Windows 吗？**
GT 全系支持 Windows 和 Linux。D 从 D22 起支持 Windows，D11、D12 只能 Linux。M 从 M22 起支持 Windows。

**多久能开通？**
官方购物车写 3–24 小时，产品页写初始化约 2 天，第三方测评说 24–48 小时。按 1–2 天预期，别按小时算。

**有试用吗？**
有，TOT GT 提供 24 小时免费试用，官方产品页可以登记。

**能退款吗？**
第三方整理的说法是 7 天内可申请退款、7 天后折算退到账户余额，1 个月付期的服务不原路退款。官方页面没有把这个条款完整公示，下单前建议开工单问清楚，别把它当成无条件退款。

**续费会不会涨？**
官方 2026 年 3 月的公告明确：4 月 1 日之前购买的服务，续费按调价前的旧价走。之后再买的，公告只说“执行至另行通知”，没有承诺长期不涨。官网也没公开未来的续费政策，下单时在购物车里确认计费周期和续费金额最稳。

## 最后的判断规则

只需要一个越南双 ISP IP：D11 $9/月，要跑面板就 D12 $11/月。
需要 3 个 IP 加独享带宽：GT-A $23.68/月。
需要 4 到 6 个 IP：GT-B $42.16/月。
需要 7 个以上：GT-C 或 GT-D，按 IP 数往上配。
需要 8 个以上 IP 且打算分给别人用：看 VDC。

下单前确认两件事：一是购物车里 GT 的实际金额（$16 起是调价前的旧价），二是开通时间按 1–2 天排，不要压着上线日买。

👉 [查看 TOT GT 全部套餐并下单](https://billing.tothost.vn/aff.php?aff=501&gid=21)
