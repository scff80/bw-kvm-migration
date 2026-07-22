# 搬瓦工切换为 KVM 完整教程：OpenVZ 无法续费怎么办？数据怎么迁移？新买哪个套餐最划算？

搬瓦工的 OpenVZ 停售这事，不少老用户当初收到邮件时都懵了——我的 VPS 还剩半年，续费按钮突然灰掉了，后台提示"VPS Phase Out"，连客服都说没法直接帮你换成 KVM。

我当时也经历过这个，查了一圈搞清楚了来龙去脉，这篇就把整个事情说明白：为什么不能直接切换、数据怎么迁移、现在该买哪个套餐。

---

## 先说清楚一件事：搬瓦工切换为 KVM 不是"升级"，是"重新买一台"

很多人以为搬瓦工切换为 KVM 是在后台点个按钮的事。不是。

OpenVZ 和 KVM 是两种完全不同的虚拟化架构。OpenVZ 是容器级别的虚拟化，所有 VPS 共享宿主机内核；KVM 是完整的硬件级虚拟化，每台 VPS 都有独立的内核。两个东西底层结构差太远，搬瓦工官方客服的原话是这样的：

> "It is not possible to directly convert an OpenVZ-based VPS to KVM, since both virtualization technologies operate very differently, they are not compatible. The only way to switch between OpenVZ and KVM is to order a new VPS and manually transfer all data."

翻过来就是：没法直接转，唯一的办法是买一台新的 KVM VPS，然后手动把数据搬过去。IP 也会变。

讲真，第一次看到这个回复的时候我确实有点烦。但想想也合理——这俩就不是一回事，强制"原地转换"技术上根本走不通。

---

## 为什么搬瓦工要停掉 OpenVZ？

背景交代一下，不然不明白为什么要费这个劲迁移。

OpenVZ v6 的技术支持已经到期，之后不会再有安全更新，搬瓦工没办法继续在一个没人维护的虚拟化技术上跑下去。OpenVZ v7 对比 KVM 也没什么优势。所以搬瓦工的决定就是：OpenVZ 全线下架，全力推 KVM。

结果就是：所有 OpenVZ 套餐停止续费，延长两周让用户迁数据，之后就是到期关停。目前搬瓦工在售的所有套餐，全部是 KVM 架构。

---

## KVM 比 OpenVZ 好在哪里？

这不是废话，确实有几个地方值得说：

**超售难度更高，稳定性更好。** OpenVZ 环境下，同一台物理机上可以塞很多 VPS，资源是竞争关系。KVM 每台虚拟机的资源隔离更彻底，别人占满 CPU 不太容易拖累你。

**支持 BBR 加速。** OpenVZ 共享内核，用户没法自己改内核配置，BBR 装不了。KVM 支持完整内核，搬瓦工的 KVM 套餐甚至直接提供内置 BBR 的 CentOS 系统镜像，开箱即用。

**系统选择更灵活。** KVM 支持的系统镜像更多，Debian、Ubuntu、CentOS 都有，还有带 BBR 的版本。OpenVZ 时代受内核限制，选择余地小得多。

**可以切换机房。** 搬瓦工的常规 KVM 套餐（不包括限定机房的特价款）支持在 KiwiVM 后台一键迁移到不同机房，比如从普通机房迁到 CN2 GIA 机房，这个在 OpenVZ 时代是做不到的。

---

## 搬瓦工切换为 KVM 的完整迁移步骤

好，进正题。

**前置条件：** 你还有一台在使用的 OpenVZ VPS，数据还在上面，需要迁到新买的 KVM VPS。

### 第一步：购买一台 KVM VPS

👉 [查看搬瓦工当前所有 KVM 套餐与价格](https://bit.ly/BandWagonhost)

买之前确认一下自己要迁的数据量，选择对应配置的套餐。硬盘要够放下原来的数据，流量要够用。

### 第二步：同时登录两台 VPS 的 SSH

OpenVZ VPS 的 SSH 端口不是标准的 22，是随机分配的，在 KiwiVM 面板里看"SSH Port"这一栏。KVM 那台买完之后也一样，先去 KiwiVM 重置一次 root 密码，然后 SSH 连进去。

### 第三步：打包 OpenVZ 上的数据

在 OpenVZ VPS 上执行，把要迁移的目录打包：

bash
tar -czvf /home/mydata.tar.gz /要打包的目录/


如果是网站环境，一般是 `/www`、`/home` 或者宝塔面板的 `/www/wwwroot`，根据实际情况调整路径。

### 第四步：用 rsync 或 scp 把数据传到 KVM VPS

rsync 更稳定，支持断点续传，推荐用这个：

bash
rsync -avP /home/mydata.tar.gz root@你的KVM-IP:/home/


把 `/home/mydata.tar.gz` 换成你打包的文件路径，`你的KVM-IP` 换成新 KVM VPS 的 IP。

注意：如果 SSH 端口不是 22，rsync 加参数 `-e "ssh -p 端口号"`：

bash
rsync -avP -e "ssh -p 29123" /home/mydata.tar.gz root@你的KVM-IP:/home/


### 第五步：在 KVM VPS 上解压恢复

bash
cd /home/
tar -xzvf mydata.tar.gz


数据还原完成后，按你原来的环境配置好 web 服务或者其他服务就行。

### 第六步：验证没问题后不续费旧 VPS

数据确认迁完、新环境跑稳了之后，旧 OpenVZ VPS 到期自然关停就行，不用操作。反正续费按钮也灰掉了。

---

## 注意事项：KVM 系统配置和 OpenVZ 有几处不一样

**系统镜像不能直接复用。** OpenVZ 和 KVM 的镜像格式不兼容，没有办法用快照迁移（会报 "Import between KVM and OVZ technology is not possible" 的错误）。只能迁数据，重新部署环境。

**PHP 版本保持一致。** 如果原来跑的是 PHP 5.6，KVM 上装环境的时候也继续装 5.6，不要随便升 PHP 7/8，除非你确认你的代码和插件全部兼容。

**BBR 可以开了。** KVM 上安装 CentOS 时有带 BBR 的镜像版本，直接选那个，不用再自己装。Debian/Ubuntu 新版本内核里 BBR 也已经内置，`echo "tcp_bbr" >> /etc/modules-load.d/modules.conf` 就能开。

**IP 一定会变。** 这没法避免，两台不同的 VPS，IP 肯定不一样。如果之前有域名解析到旧 IP，记得在 DNS 那边更新一下。

---

## 搬瓦工现在在售的 KVM 套餐对比

目前搬瓦工所有在售方案都是 KVM 架构，按线路和预算分几个档次：

| 套餐系列 | 代表价格 | 内存 | 硬盘 | 月流量 | 线路 | 可选机房 | 购买 |
|---|---|---|---|---|---|---|---|
| KVM 常规（CN2 GT） | $49.99/年 | 1G | 20G SSD | 1T | 电信 CN2 GT / 联通 CU169 / 移动 CMI | 美国洛杉矶 DC3 等 9 个 |  [选择此方案](https://bandwagonhost.com/aff.php?aff=80865&pid=44) |
| KVM 常规（CN2 GT）大流量 | $52.99/半年 | 2G | 40G SSD | 2T | 电信 CN2 GT / 联通 CU169 / 移动 CMI | 同上 9 个 |  [选择此方案](https://bandwagonhost.com/aff.php?aff=80865&pid=45) |
| CN2 GIA-E（电子商务） | $49.99/季 | 1G | 20G SSD | 1T | 三网 CN2 GIA，带宽 2.5Gbps | DC6、DC9、温哥华、大阪软银等 12+ 个 |  [选择此方案](https://bandwagonhost.com/aff.php?aff=80865&pid=87) |
| CN2 GIA-E 大流量 | $89.99/季 | 2G | 40G SSD | 2T | 同上 | 同上 |  [选择此方案](https://bandwagonhost.com/aff.php?aff=80865&pid=88) |
| 香港 CN2 GIA | $89.99/月 | 2G | 40G SSD | 500G | 三网香港 CN2 GIA，1Gbps 带宽 | 香港 HKHK_8 + CN2 GIA-E 全部机房 |  [选择此方案](https://bandwagonhost.com/aff.php?aff=80865&pid=104) |
| 香港 CN2 GIA 大流量 | $155.99/月 | 4G | 80G SSD | 1T | 同上 | 同上 |  [选择此方案](https://bandwagonhost.com/aff.php?aff=80865&pid=105) |

备注：内存 1G = 1024MB，流量 1T = 1000GB，所有套餐均为 SSD RAID-10 存储，支持免费自动备份和快照。

---

## 该买哪个套餐？三种情况的选法

**情况一：只是学习 Linux、跑个小项目、没有对中国大陆访问速度的硬需求**

直接买 KVM 常规套餐，$49.99/年，能做很多事了。这个套餐虽然走的是 CN2 GT 线路（不是 GIA），但普通使用完全够，晚高峰速度会差一些，如果你的应用场景不是给国内用户用的，这根本不是问题。

**情况二：网站建站、有国内用户访问、想要稳定的速度**

CN2 GIA-E 套餐是当前性价比最说得过去的选择。$49.99/季，三网走 CN2 GIA，12+ 个机房随便切，这个自由度在同类产品里还挺罕见的。用下来洛杉矶 DC6 晚高峰整体还行，延迟大概在 150ms 上下，不是最快但稳定性不错。

我自己用这个套餐跑了段时间的博客，没遇到过长时间不可用的情况，偶尔 DC6 那边有问题直接在 KiwiVM 后台切 DC9，几分钟搞定。

**情况三：极低延迟、业务对速度有极高要求**

香港 CN2 GIA 套餐，延迟通常在 10ms 到 30ms 之间，带宽 1Gbps，三网都走香港 CN2 GIA。价格确实不便宜，$89.99/月起，但如果是企业用途或者对延迟真的很敏感，这是搬瓦工目前能给到的最高配置了。

---

## 搬瓦工目前有没有优惠码？

说实话，常规的循环优惠码 BWHCGLUKKB 在 2025 年底双十一活动之后已经失效了，目前没有长期可用的通用优惠码。搬瓦工会在黑五、双十一这些节点放折扣，平时基本是原价。

有一点可以省钱：年付比月付省不少。CN2 GIA-E 选年付，比按季付合下来更便宜，还能锁住当前价格，后续续费价格不涨。

不管什么时候下单，记得直接走 👉 [搬瓦工官方套餐页面](https://bit.ly/BandWagonhost) 进去，当前展示的价格就是最新价格，不需要额外操作。

---

## 常见问题

**Q：我的 OpenVZ VPS 还没到期，现在需要立刻迁吗？**

A：不需要着急，用完到期自然关停。但在到期前要把数据备份迁走，到期后数据就没了。搬瓦工当时给了两周延长期，这个政策是针对那一批停售用户的，现在新注册的账户不涉及。

**Q：可以用快照迁移 OpenVZ 的数据到 KVM 吗？**

A：不行。快照格式不通用，系统会直接报错 "Import between KVM and OVZ technology is not possible"。只能手动打包文件传输。

**Q：搬瓦工切换为 KVM 之后，IP 会变吗？**

A：会。这是一台新的 VPS，IP 肯定是新的。如果有域名，要去 DNS 那边改解析记录。

**Q：CN2 GIA-E 和 CN2 GT 有什么区别？**

A：主要差在线路质量上。CN2 GT（普通 CN2）是电信的 163 骨干网 + CN2 混合，晚高峰可能有拥堵。CN2 GIA 是全程高等级接入，三网都走优化线路，晚高峰稳定性明显更好。价格也差了不少，看自己的需求选。

**Q：买完之后不满意可以退款吗？**

A：新账户在购买后 30 天内可以申请全额退款，在 KiwiVM 后台直接提交，系统自动处理。退款条件是流量使用没超额，具体看官方退款政策。

---

**总结一句话：** 搬瓦工切换为 KVM 没有捷径，只能买新 VPS 手动迁数据，但 KVM 的稳定性和灵活性确实比 OpenVZ 强，迁一次值得。选套餐的话，预算有限选 KVM 常规入门，要速度选 CN2 GIA-E，极致低延迟选香港。

👉 [前往搬瓦工选择最适合你的 KVM 套餐](https://bit.ly/BandWagonhost)
