# QQ机器人服务器怎么选？香港日本VPS延迟低配置够用吗？Evoxt全套餐配置价格对比+优惠码整理（附NapCat/AstrBot部署建议）

## 为什么写这篇QQ机器人服务器选购指南

我自己折腾QQ机器人有一阵子了。最早是在本机跑 go-cqhttp，关机就掉线，群友天天问"机器人怎么又死了"。后来搬到家里那台旧笔记本上，结果宽带运营商把80端口封了，外网死活连不进去。折腾一圈下来才明白：**QQ机器人这玩意儿，迟早得上一台属于自己的云服务器**。

但问题来了——市面上VPS多到眼花。阿里云腾讯云国内是稳，可QQ机器人这种"灰度"应用，很多人更愿意放海外机房，省得备案、风控、还有那些说不清的合规问题。香港、日本节点成了首选，延迟低、线路好、上手快。

这篇就把我搜资料、看测评、对比套餐的过程整理出来，重点说说 **Evoxt** 这家主打低价高性能CPU的海外VPS商，看它的香港、日本机房到底适不适合跑QQ机器人，套餐怎么选最划算，顺便把能用的优惠码也一并整理了。

## QQ机器人到底吃多少服务器资源

先说清楚一件事：QQ机器人不是挖矿，对硬件要求其实不高。

目前主流的QQ机器人方案基本就两条路线：

- **NapCat + AstrBot**：NapCat 负责登录QQ、提供OneBot接口，AstrBot 负责对接大模型（DeepSeek、ChatGPT等）和处理消息逻辑。这是2025-2026年最火的组合，社区教程满天飞。

- **go-cqhttp + NoneBot2**：老牌方案，go-cqhttp虽然作者已经跑路，但存量用户依然很多，签名服务器风控问题让人头疼。

不管走哪条路，对服务器的需求大致是这样：

| 使用场景 | 推荐配置 | 说明 |
| --- | --- | --- |
| 单群轻量机器人（纯文本回复） | 1核 / 1GB RAM / 10GB盘 | NapCat + AstrBot基础功能够用 |
| 多群+AI对话（接大模型API） | 1核 / 2GB RAM / 20GB盘 | 留点内存给Node.js/Python进程和缓存 |
| 多群+图片处理+插件多 | 2核 / 4GB RAM / 30GB盘 | 图片OCR、语音转文字这类吃CPU |
| 重度使用+签名服务器+多实例 | 4核 / 8GB RAM / 60GB盘 | 跑Shamrock或独立签名服务时建议 |

社区里有人实测过，**2核2GB基本是QQ机器人的"舒适区"**，再低能跑但容易卡，再高对绝大多数人就是浪费。

## 为什么海外VPS更适合QQ机器人

国内云服务器当然能用，但有几个现实问题：

一是**备案**。用国内服务器跑QQ机器人，理论上要走备案流程，机器人又不是正经网站，备案麻烦不说，还可能因为内容问题被注销。

二是**风控**。腾讯对QQ登录的IP有风控策略，国内机房IP段被大量账号登录过，容易被判定异常，动不动就冻结。海外独立IP反而干净。

三是**合规边界**。机器人接AI回复、自动入群、批量消息这些功能，灰色地带比较多，放海外机房心理压力小一些。

所以香港、日本、韩国这类**离大陆近、延迟低、又不需要备案**的海外节点，成了QQ机器人部署的热门选择。香港CN2线路到大陆三网延迟普遍在30-50ms，日本东京、大阪也就50-80ms，群成员根本感觉不到机器人在海外。

## Evoxt这家VPS商值不值得选

Evoxt是2020年成立的马来西亚VPS商，主打一个卖点：**高主频CPU + 低价**。官方宣传CPU睿频能到6.0GHz，单核性能吊打AWS、Azure、DigitalOcean那帮2.2-2.4GHz的云巨头。

对QQ机器人来说，单核性能其实比核心数更重要。NapCat、AstrBot这类Node.js应用是单线程为主，主频高意味着消息处理快、回复延迟低。这点上Evoxt的定位确实对路。

机房方面，Evoxt有16个全球节点，对QQ机器人用户最值得关注的是这三个：

- **香港**（Premium Network）：CN2优化回程，移动直连延迟低，电信联通稍高但能接受

- **日本大阪**（Premium Network）：BBIX、JPIX接入，Softbank主转，到大陆延迟稳定

- **日本东京**（Standard）：标准网络，价格便宜，适合预算紧的

第三方测评显示，Evoxt香港VPS亚洲平均延迟<50ms，高峰期丢包率<1%，4K流媒体能跑9万+速度。当然也有用户吐槽客服响应慢、退款流程麻烦，这点买之前心里要有数。

## Evoxt全套餐配置价格对比表

下面是Evoxt官网展示的全部套餐，我按网络类型分了三档。**Standard**是标准网络（含日本东京、美国、英国、德国等），**Premium Network**是优质网络（香港、日本大阪），**Premium Plus**是马来西亚优质节点。QQ机器人用户主要看前两档。

### Standard 标准网络套餐

| 套餐 | CPU | 内存 | 硬盘 | 月流量 | 备份 | 月价 | 购买 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| VM-0.5 | 1核 6.0GHz | 512MB | 5GB | 500GB | 每周 | $2.99 | [部署VM-0.5](https://console.evoxt.com/aff.php?aff=1168&pid=vm-0.5) |
| VM-0.75 | 1核 6.0GHz | 1GB | 10GB | 750GB | 每周 | $4.99 | [部署VM-0.75](https://console.evoxt.com/aff.php?aff=1168&pid=vm-0.75) |
| VM-1 | 1核 6.0GHz | 2GB | 20GB | 1000GB | 每周 | $5.99 | [部署VM-1](https://console.evoxt.com/aff.php?aff=1168&pid=vm-1) |
| VM-1.5 | 2核 6.0GHz | 2GB | 20GB | 1500GB | 每周 | $6.95 | [部署VM-1.5](https://console.evoxt.com/aff.php?aff=1168&pid=vm-1.5) |
| VM-2 | 2核 6.0GHz | 4GB | 30GB | 2000GB | 每周 | $11.99 | [部署VM-2](https://console.evoxt.com/aff.php?aff=1168&pid=vm-2) |
| VM-3 | 4核 6.0GHz | 4GB | 30GB | 3000GB | 每周 | $14.99 | [部署VM-3](https://console.evoxt.com/aff.php?aff=1168&pid=vm-3) |
| VM-4 | 4核 6.0GHz | 8GB | 60GB | 4000GB | 每周 | $23.99 | [部署VM-4](https://console.evoxt.com/aff.php?aff=1168&pid=vm-4) |
| VM-6 | 8核 6.0GHz | 8GB | 60GB | 5000GB | 每周 | $29.99 | [部署VM-6](https://console.evoxt.com/aff.php?aff=1168&pid=vm-6) |
| VM-8 | 8核 6.0GHz | 16GB | 80GB | 6000GB | 每周 | $47.99 | [部署VM-8](https://console.evoxt.com/aff.php?aff=1168&pid=vm-8) |
| VM-12 | 16核 6.0GHz | 16GB | 80GB | 8000GB | 每周 | $60.95 | [部署VM-12](https://console.evoxt.com/aff.php?aff=1168&pid=vm-12) |
| VM-16 | 16核 6.0GHz | 32GB | 100GB | 10TB | 每周 | $95.99 | [部署VM-16](https://console.evoxt.com/aff.php?aff=1168&pid=vm-16) |

### Premium Network 优质网络套餐（香港/日本大阪）

| 套餐 | CPU | 内存 | 硬盘 | 月流量 | 备份 | 月价 | 购买 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| VM-0.5 | 1核 6.0GHz | 512MB | 5GB | 250GB | 每周 | $2.99 | [部署VM-0.5](https://console.evoxt.com/aff.php?aff=1168&pid=vm-0.5) |
| VM-0.75 | 1核 6.0GHz | 1GB | 10GB | 250GB | 每周 | $4.99 | [部署VM-0.75](https://console.evoxt.com/aff.php?aff=1168&pid=vm-0.75) |
| VM-1 | 1核 6.0GHz | 2GB | 20GB | 500GB | 每周 | $5.99 | [部署VM-1](https://console.evoxt.com/aff.php?aff=1168&pid=vm-1) |
| VM-1.5 | 2核 6.0GHz | 2GB | 20GB | 500GB | 每周 | $6.95 | [部署VM-1.5](https://console.evoxt.com/aff.php?aff=1168&pid=vm-1.5) |
| VM-2 | 2核 6.0GHz | 4GB | 30GB | 1000GB | 每周 | $11.99 | [部署VM-2](https://console.evoxt.com/aff.php?aff=1168&pid=vm-2) |
| VM-3 | 4核 6.0GHz | 4GB | 30GB | 1000GB | 每周 | $14.99 | [部署VM-3](https://console.evoxt.com/aff.php?aff=1168&pid=vm-3) |
| VM-4 | 4核 6.0GHz | 8GB | 60GB | 2000GB | 每周 | $23.99 | [部署VM-4](https://console.evoxt.com/aff.php?aff=1168&pid=vm-4) |
| VM-6 | 8核 6.0GHz | 8GB | 60GB | 2000GB | 每周 | $29.99 | [部署VM-6](https://console.evoxt.com/aff.php?aff=1168&pid=vm-6) |
| VM-8 | 8核 6.0GHz | 16GB | 80GB | 3000GB | 每周 | $47.99 | [部署VM-8](https://console.evoxt.com/aff.php?aff=1168&pid=vm-8) |
| VM-12 | 16核 6.0GHz | 16GB | 80GB | 3000GB | 每周 | $60.95 | [部署VM-12](https://console.evoxt.com/aff.php?aff=1168&pid=vm-12) |
| VM-16 | 16核 6.0GHz | 32GB | 100GB | 5000GB | 每周 | $95.99 | [部署VM-16](https://console.evoxt.com/aff.php?aff=1168&pid=vm-16) |

### Premium Plus Network 马来西亚优质套餐

| 套餐 | CPU | 内存 | 硬盘 | 月流量 | 备份 | 月价 | 购买 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| VM-0.5 | 1核 6.0GHz | 512MB | 5GB | 150GB | 每周 | $3.49 | [部署VM-0.5](https://console.evoxt.com/aff.php?aff=1168&pid=vm-0.5) |
| VM-0.75 | 1核 6.0GHz | 1GB | 10GB | 250GB | 每周 | $4.99 | [部署VM-0.75](https://console.evoxt.com/aff.php?aff=1168&pid=vm-0.75) |
| VM-1 | 1核 6.0GHz | 2GB | 20GB | 300GB | 每周 | $5.99 | [部署VM-1](https://console.evoxt.com/aff.php?aff=1168&pid=vm-1) |
| VM-1.5 | 2核 6.0GHz | 2GB | 20GB | 300GB | 每周 | $6.95 | [部署VM-1.5](https://console.evoxt.com/aff.php?aff=1168&pid=vm-1.5) |
| VM-2 | 2核 6.0GHz | 4GB | 30GB | 600GB | 每周 | $11.99 | [部署VM-2](https://console.evoxt.com/aff.php?aff=1168&pid=vm-2) |
| VM-3 | 4核 6.0GHz | 4GB | 30GB | 700GB | 每周 | $14.99 | [部署VM-3](https://console.evoxt.com/aff.php?aff=1168&pid=vm-3) |
| VM-4 | 4核 6.0GHz | 8GB | 60GB | 1000GB | 每周 | $23.99 | [部署VM-4](https://console.evoxt.com/aff.php?aff=1168&pid=vm-4) |
| VM-6 | 8核 6.0GHz | 8GB | 60GB | 1250GB | 每周 | $29.99 | [部署VM-6](https://console.evoxt.com/aff.php?aff=1168&pid=vm-6) |
| VM-8 | 8核 6.0GHz | 16GB | 80GB | 2000GB | 每周 | $47.99 | [部署VM-8](https://console.evoxt.com/aff.php?aff=1168&pid=vm-8) |
| VM-12 | 16核 6.0GHz | 16GB | 80GB | 2500GB | 每周 | $60.95 | [部署VM-12](https://console.evoxt.com/aff.php?aff=1168&pid=vm-12) |
| VM-16 | 16核 6.0GHz | 32GB | 100GB | 4000GB | 每周 | $95.99 | [部署VM-16](https://console.evoxt.com/aff.php?aff=1168&pid=vm-16) |

> **说明**：三档网络套餐价格相同（VM-0.5除外），区别在于月流量配额。Premium和Premium Plus流量比Standard少，但线路更优、到大陆延迟更低。所有套餐均为1Gbps端口、KVM虚拟化、含IPv6、每周免费异地备份。付款周期支持月付到3年付，半年付自动95折，年付自动9折，无需额外优惠码。

## QQ机器人用户怎么选套餐

结合前面说的资源需求，给你几个具体建议：

**预算紧、就跑一个群试试水**：选 **VM-0.75**（1核1GB，$4.99/月）。NapCat + AstrBot基础功能能跑起来，但接AI回复时内存可能吃紧，建议加1GB swap。

**主流推荐、性价比之选**：选 **VM-1**（1核2GB，$5.99/月）或 **VM-1.5**（2核2GB，$6.95/月）。VM-1.5多一个核心只贵$0.96，跑NapCat+AstrBot+一个轻量插件绰绰有余，是我个人最推荐的起步配置。👉 [点这里直接部署VM-1.5](https://console.evoxt.com/aff.php?aff=1168&pid=vm-1.5)

**多群+AI对话+图片处理**：上 **VM-2**（2核4GB，$11.99/月）。4GB内存能让你同时跑NapCat、AstrBot、Redis缓存、还有余量装图片处理插件。

**重度使用、跑签名服务器或多实例**：**VM-4**（4核8GB，$23.99/月）起步。如果你要跑Shamrock这类完整Android环境，或者同时挂好几个QQ号，8GB内存是底线。

**机房选择**：QQ机器人优先选 **香港Premium** 或 **日本大阪Premium**。香港对移动用户最友好，大阪对电信联通更稳。东京Standard便宜但线路一般，预算实在紧再考虑。

## 最新优惠码整理

搜了一圈，目前能用的Evoxt优惠码主要有这几个：

| 优惠码 | 折扣 | 适用范围 | 备注 |
| --- | --- | --- | --- |
| `VPS25OFF` | 7.5折 | 所有VPS套餐 | 季度促销码，社区流传较广 |
| `BHW595` | 9.5折 | 部分套餐 | 循环折扣，长期有效 |
| 半年付自动折扣 | 95折 | 所有套餐 | 无需优惠码，结算自动应用 |
| 年付自动折扣 | 9折 | 所有套餐 | 无需优惠码，结算自动应用 |

> **提示**：优惠码信息来自第三方优惠码聚合站和社区分享，可能随时间失效。下单前建议在结算页面试几个码，看哪个能用、哪个折扣大。年付自动9折通常比优惠码更划算，长期跑机器人建议直接年付。

想看实时价格和最新活动，可以直接 👉 [访问Evoxt控制台](https://bit.ly/EvoXt) 查看当前可用的促销。

## QQ机器人部署流程简述

服务器买好之后，部署QQ机器人大致走这几步：

1. **系统选Ubuntu 22.04或Debian 12**，社区教程基本都基于这两个，遇到问题好搜答案。

2. **更新系统装Docker**：`apt update && apt install docker.io docker-compose -y`

3. **拉NapCat镜像**：`docker pull mlikiowa/napcat-docker`，启动后扫码登录QQ

4. **拉AstrBot镜像**：`docker pull soulter/astrbot`，配置OneBot反向WebSocket连接NapCat

5. **在AstrBot里配大模型API**（DeepSeek、OpenAI等），设置触发词和回复规则

6. **用systemd或docker-compose设开机自启**，保证服务器重启后机器人自动恢复

整个过程社区有大量图文和视频教程，5分钟部署的标题不是夸张，熟练了确实快。Evoxt官方文档里也有[如何在VPS上托管机器人](https://evoxt.com/linux/how-to-host-a-discord-bot-on-a-vps/)的通用指南，虽然写的是Discord bot，但部署思路完全通用。

## 关于稳定性和风控的几句实话

最后说点掏心窝的。

QQ机器人这事儿，服务器只是基础，**真正决定能不能长期跑的是风控**。腾讯对协议端登录管得越来越严，go-cqhttp作者都跑路了，NapCat目前还算稳但谁也不知道能撑多久。建议：

- 用**小号**跑机器人，别拿主号冒险

- 同一IP下别登太多QQ号，一个VPS跑一个号最安全

- 开启NapCat的**签名服务器**功能，缓解风控

- 备好**多个机房IP**做备用，Evoxt额外IP只要$3/月/个，被封了能快速换

- 定期**备份数据**，Evoxt自带每周免费备份，但机器人配置文件建议自己再存一份

服务器选对了能省很多心，但机器人能不能活下去，归根结底还是看腾讯心情。做好心理准备，别投入太多感情。

---

折腾QQ机器人这事儿吧，说白了就是给自己找点乐子。一台$6块钱的VPS，跑个小机器人陪群友聊天扯淡，比买游戏皮肤有意思多了。Evoxt这套香港/日本节点+高主频CPU+低价的组合，对QQ机器人这种轻量长跑场景确实对路，套餐从$2.99到$95.99跨度大，新手老手都能找到合适的那一档。

要是你也在找QQ机器人服务器，不妨 👉 [去Evoxt控制台看看](https://bit.ly/EvoXt)，挑个VM-1.5试试水，跑不顺手再升级也来得及。
