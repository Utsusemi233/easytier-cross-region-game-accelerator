# EasyTier Cross-Region Game Accelerator

**用 OpenWrt 将选定游戏或应用流量送到自有的地区出口。**

通过隧道将本地选定的游戏或应用流量送到另一地区的授权出口，再由该出口访问目标服务器。出口须由你管理或明确获授权，可以是中国的公网出口主机或家庭宽带，也可以位于其他国家或地区。

主要模式由**本地 OpenWrt 软路由统一分流**。软路由按设备和目标规则选择流量，接入加速网络的设备可共用线路，无需各自安装客户端。这条网关链路整合了 WireGuard、UDPspeeder 纠错、端点更新和线路状态管理。

电脑可用官方 EasyTier 客户端直接连接匹配的原生出口，也可先接入已有 OpenWrt 网关，复用其纠错线路。这两条路径需要不同配置。实际效果取决于线路，需要对照验证。

[English user guide](docs/USER-GUIDE.en.md) · [中文部署说明](docs/DEPLOY.md) · [部署问题与处理](docs/DEPLOYMENT-LESSONS.md) · [换网与移动接入要求](docs/NETWORK-ROAMING.md) · [AI 操作入口](AGENTS.md)

直连出口有延迟波动或间歇超时时，见[分层诊断与纠错比较](docs/DIRECT-EXIT-DIAGNOSTICS.md)。控制连接、实际出网、持续业务和游戏效果分别验收，保留每轮原始记录。

## 官方客户端直连与自动恢复

新增可选的 Windows 直连组件：官方 GUI → 本机 UDPspeeder → 授权出口原生 EasyTier。公网 IPv6 与认证 ZeroTier 私网备用都连接同一出口，电脑不必先经过原访问端 OpenWrt。它与原 WireGuard/FEC 网关路径独立，见[直连说明](docs/DIRECT-HOME.md)和[分步手册](manual/README.md)。

组件维护当前物理接口、地址、网关、TUN 地址和有归属的底层绕行。虚拟网关与绑定虚拟源 IPv4 HTTPS 验证成功，才加入选定地区路线；全部入口失败则撤销自身分流。可明确允许指定程序重建旧源 TCP 连接。保留官方界面，没有替代 App。

出口端逐全球 IPv6 绑定纠错入口并监测变化，电脑从固定授权节点发现新地址。监测间隔与恢复总时间不同；不同热点、运营商重新委派前缀、第二实体设备与开机恢复分别验收。本组件不保证所有网络可达或游戏会话无中断。

可选的 [DNS 切换维护](docs/DNS-RECOVERY.md) 在 Wi-Fi 或项目 TUN/出口状态变化后清理 Windows 缓存。它保留官方客户端，不自动识别新域名；已配置域名的地址更新与新增服务的诊断分别处理。

## 适合谁

- 希望在本地 OpenWrt 上统一转发选定设备的游戏或应用流量，同时保留其他流量的本地出口。
- 有自己管理或明确获授权的目标地区出口，能配置隧道接入和互联网转发。
- 希望电脑独立连接同一地区出口，使用匹配的客户端配置并单独验证。

这套结构适用于跨国或同一国家内的跨地区连接，具体国家、运营商和固件组合仍需验证。项目不提供现成公共出口，也不会自动加入他人的网络。

## 接入方式与出口角色

| 接入方式 | 流量范围 | 当前提供的内容 |
| --- | --- | --- |
| **OpenWrt 网关接入（主要模式）** | 接入加速网络的设备，按来源、目的地址、协议和端口选择 | LuCI 管理、网关部署脚本、WireGuard + UDPspeeder 纠错、端点更新与出口验证 |
| **电脑客户端独立接入** | 安装客户端的这台电脑，由客户端配置决定路由范围 | 官方 EasyTier GUI 的配置、检查与 AI 部署说明；原生入口不自动包含上述纠错链路 |
| **电脑接入已有纠错网关** | 电脑将 IPv4 交给原网关，由网关选择地区或当地出口 | 官方客户端自动地址模板、原生入口模板和手工接入/验收说明；保留已有纠错后端 |

出口端接收隧道流量，通过目标地区的网络访问服务器。兼容路由器、Linux 主机或具备运行条件的 NAS 可以承担这个角色，但需匹配接入协议并配置互联网转发。现有自动部署脚本仅面向 OpenWrt 出口，其他平台需另行部署和验证。

电脑要通过公网地址直连，出口端需开放匹配的 EasyTier 原生入口，并完成网络身份和路由配置。连接后应检查实际路径，区分公网直连与共享节点中继。路由器的 WireGuard 配对文件不能直接用作原生 EasyTier 配置，见[电脑接入说明](docs/WINDOWS-TRAVEL.md)。

“授权出口”指你能配置隧道和互联网转发的设备；最终游戏或应用服务器是它要访问的目标。公网地址本身不提供出口服务。

已有网关有效、电脑直连表现不合适时，可采用第三条路径。电脑只增加一段原生接入，已有 WireGuard + UDPspeeder 后端继续使用。配置模板启用自动虚拟 IP；多台获授权电脑可共用同一份填好的私人文件。入口服务、分类/NAT 和重载恢复仍需管理员设置，见[原生客户端接入已有网关](docs/NATIVE-GATEWAY.md)。

## 可以做什么

OpenWrt 网关模式提供以下管理功能；电脑独立接入使用官方客户端，按对应文档配置。

- 在原有 **VPN → EasyTier → 跨地区游戏加速** 菜单中管理线路，继承 LuCI 主题。
- 按设备、目的 IPv4、协议和端口保存、应用及检查分流规则。
- 区分“已保存”“已加载”“已命中”，查看实际防火墙条件和流量计数。
- 从固定授权节点发现公网 IPv6 变化，更新隧道入口并主动验证出口。
- 出口验证失败时恢复本地路线，支持暂停、恢复、诊断和只撤销自身修改的备份回退。
- 为 AI 提供部署顺序、配置模板、检查命令和失败处理说明。

![Openwrt LuCI 示例界面，全部显示内容为公开演示数据](docs/images/panel-demo.png)

截图仅展示操作界面；节点、地址、状态和参数均为示例，不包含所有者的网络资料或个人测速记录。

```mermaid
flowchart LR
 A[接入本地加速网络的设备] --> B[OpenWrt 统一分流]
 B -->|WireGuard + UDPspeeder / 公网 IPv6| D[目标地区授权出口]
 P[电脑 EasyTier 客户端] -->|独立原生入口 / 直连或中继| D
 P -->|原生接入已有网关| B
 D --> F[游戏或应用服务器]
 B -->|未选定流量| G[本地互联网出口]
 P -->|未选定流量| G
```

## 条件和当前范围

**当前 OpenWrt 网关脚本**要求接入端和出口端均为可管理的 OpenWrt，具备可用公网 IPv6，并准备匹配架构的 EasyTier、WireGuard 和 UDPspeeder。动态地址发现使用自有授权 ZeroTier 网络的节点路径。独立电脑入口应按自己的协议和出口配置检查。

客户端脚本面向 fw4/nftables，出口端面向 fw3/iptables。其他版本、纯 IPv4 和不同架构须另行适配与验证，见[兼容性说明](docs/COMPATIBILITY.md)。当前提供源码预览，尚未提供经过完整构建验收的 IPK。

网关规则按目的 IPv4 设置。本版本尚未完整实现所有应用服务器的自动识别、目的 IPv6 分流和纯 IPv4 纠错线路。电脑独立入口需检查直连或中继路径、实际出口，以及停止连接后的路由释放。Windows 上 WireGuard + UDPspeeder 的完整链路尚未验收；新增原生 EasyTier + UDPspeeder 直连路径使用不同的组件和说明。

## 开始部署

手机热点的跨境直连变慢时，可保留直连配置，并另存经自有网关的路径。两种方案在官方 GUI 分别管理，按完整链路实测选择；名称、动态维护和反向出口规划见[多路径配置说明](docs/ROUTE-PROFILES.md)。

后续改进见[加速项目源码阅读与改进方向](docs/ACCELERATOR-ENGINEERING.md)，对照 gtun、EasyTier、sing-box、Hysteria、UDPspeeder、Glorytun、Phantun 与队列管理项目，区分已确认的机制和待测试方案。

可选电脑实验见[进程分流方法](docs/PROCESS-GAME-LAB.md)和[英文说明](docs/PROCESS-GAME-LAB.en.md)。它独立于正式安装流程，需完成实际游戏与恢复对照后再决定是否使用。

电脑移动接入的要求是：换 Wi-Fi、手机热点或实际 IP 后，继续使用同一份配置并自动恢复，无需用户修改地址。部署时必须检查底层入口绕行、当前物理网关和旧路线清理，并实测切换后出口。虚拟 IP 自动分配与家庭公网 IPv6 更新是另外两项功能，不能代替电脑换网验收。现提供可选的 Windows 网关模式网络维护组件，处理本机 IPv4 接口/网关变化、底层绕行与入口失效回退；需按自己的设备验收，不保证任意热点或游戏会话无缝保持，见[换网部署与检查](docs/NETWORK-ROAMING.md)。

OpenWrt 网关模式先阅读[部署文档](docs/DEPLOY.md)，安装依赖并填写接入端与出口端配置：

```sh
et-game doctor
et-game plan
et-game apply
et-game verify
```

接管已经运行的本项目线路时，先 `et-game adopt`，保留原有身份、无线网络和纠错参数。不同 WireGuard 设备的密钥和地址应独立；EasyTier 同一私网共享网络凭据，客户端可用 DHCP 自动分配虚拟地址。不要把写死地址的恢复文件作为多机模板。

电脑独立接入从[电脑接入说明](docs/WINDOWS-TRAVEL.md)和[电脑 AI 部署提示词](docs/PORTABLE-AI-PROMPT.md)开始；`et-game` 是 OpenWrt 网关管理命令。

复用已有纠错网关时，从[原生网关接入步骤](docs/NATIVE-GATEWAY.md)开始。遇到“登录成功但场景失败”“规则命中但没有返程”“重载后规则消失”等问题，按[部署问题与处理](docs/DEPLOYMENT-LESSONS.md)逐层检查路由、UDP 分类、源 NAT、DNS/IPv6 与端点验证。

若希望只操作 Clash，可阅读[Clash 便携接入已有地区出口](docs/MIHOMO-PORTABLE-ACCESS.md)。它说明 TUN、动态域名、内置 ZeroTier 自动身份与手动 DIRECT 的配置边界。这是需要另行配置和验收的接入方式，现有安装脚本不自动部署这些入口。

另有[Clash 核心内纠错实验](extras/mihomo-fec/README.md)：固定版本源码补丁把 UDPspeeder V2 mode-0 兼容纠错接到 EasyTier 外层 UDP，客户端不用另起纠错进程。需要自编核心和匹配的授权出口，完整稳定性与换网验收仍有未通过项；原版核心和手机客户端不能直接使用这份扩展配置。

可交给 AI：

> 阅读仓库 AGENTS.md 和 README，先确定使用 OpenWrt 网关、电脑直连原生出口，还是电脑接入已有纠错网关，再阅读对应部署文档与故障处理。电脑接入还要读 NETWORK-ROAMING.md：换 Wi-Fi、热点和实际 IP 不要求我手改配置；检查新物理网关、底层绕行与旧路线清理，实测切换前后出口和普通网络。区分虚拟 DHCP、远端地址更新与电脑换网恢复。保留已有可用配置，报告通过、失败和未执行项目，未验证的自动恢复不得写成已完成，私人资料不公开。

## 规则生效与使用成本

“仅保存”只保存草稿；“保存并应用”才部署并核对实际规则、策略路由和新出口。流量计数增加说明发生匹配，不等于游戏一定更快。应用效果应按[验收方法](docs/ACCEPTANCE.md)自行对照。

已有接入网络和授权出口时，可以自行部署，无需商业游戏加速器订阅。设备、网络、出口主机和纠错流量仍有成本。

网关模式的 FEC 参数必须两端一致。以 `2:30` 为数学示例，理论总包数为 16 倍、额外 1500%；`20:10` 理论为 1.5 倍。这些参数并非所有线路的默认最佳值，实际字节成本需测量。

## 公共学习资源

[VPN Gate 公益 VPN 项目](https://www.vpngate.net/en/) 可用于学习公共 VPN 连接和协议。**本项目不保证其有效性、可用性或安全性，请谨慎使用。** 它不是本项目的默认节点，也不代表有适用于你的目标地区的免费游戏出口。[更多说明](docs/PUBLIC-RESOURCES.md)

## 隐私与项目名称

公开代码仅包含示例配置、验证方法和演示截图，不公开所有者的公网 IP、账号口令、网络身份、配对资料、运行日志或个人测速记录。私人配置必须通过自己的渠道传输，不放公共 Issue。

为兼容已有部署，保留内部包名 `luci-app-easytier-home-game`、UCI 名称和 `et-game` 命令。项目公开名称为 **EasyTier Cross-Region Game Accelerator**。

## 上游与许可

[EasyTier](https://github.com/EasyTier/EasyTier)、[luci-app-easytier](https://github.com/EasyTier/luci-app-easytier)、[WireGuard](https://www.wireguard.com/)、[UDPspeeder](https://github.com/wangyu-/UDPspeeder)、[ZeroTier](https://github.com/zerotier/ZeroTierOne)。隧道、P2P、WireGuard 和纠错算法来自上游；本项目提供部署、分流、状态验证与管理整合。

本仓库中由 Utsusemi233 授权的原创代码和文档采用 [MITNC-1.1](LICENSE)（MIT + No Capture，源码可见）。此前按 [Apache-2.0](LICENSES/Apache-2.0.txt) 发布的版本仍按原条款使用。

第三方组件和 [Mihomo 扩展](extras/mihomo-fec/) 保留各自的许可。具体范围见 [NOTICE](NOTICE)。

## 可选 Clash 接入与动态域名

已有授权 OpenWrt 纠错网关可增加 SS TCP+UDP 接入，由 Mihomo TUN 复用原后端。规则、物理换网恢复和真实 UDP 需分别验证，见 [Clash 网关接入](docs/CLASH-GATEWAY.md)。这不是只更改配置格式，主安装脚本也不会自动部署该入口。

另提供独立 [IPv6 动态域名模块](docs/DYNAMIC-DNS.md)：本机轻量地址检测、接口事件唤醒、供应商更新和 DNS 核对。DNS 状态与代理连通分开显示；配置模板不含真实入口或凭据。
