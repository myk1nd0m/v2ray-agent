# v2ray-agent

- [感谢 JetBrains 提供的非商业开源软件开发授权](https://www.jetbrains.com/?from=v2ray-agent)


[![License: AGPL v3](https://img.shields.io/badge/License-AGPL%20v3-blue.svg)](https://www.gnu.org/licenses/agpl-3.0)
[![Telegram Channel](https://img.shields.io/badge/Telegram-Channel-blue)](https://t.me/v2rayAgentChannel)
[![Telegram Group](https://img.shields.io/badge/Telegram-Group-blue)](https://t.me/technologyshare)
[![Official Website](https://img.shields.io/badge/Website-v2ray--agent.com-blue)](https://www.v2ray-agent.com/)
[![English Version](https://img.shields.io/badge/English-Version-blue)](documents/en/README_EN.md)

基于 Bash 的 Xray-core / sing-box 安装与管理脚本，支持普通主机部署和 Docker Reality 独立部署。

## 功能

*   **多核心支持:** 支持 Xray-core 和 sing-box，可按需安装单核心或组合使用.
*   **多协议支持:** 支持 VLESS（TLS、Reality、XHTTP）、VMess、Trojan、Hysteria2、Tuic、NaiveProxy、AnyTLS，以及独立 SOCKS5 入站.
*   **TLS 与 Reality:** TLS 协议可通过 acme.sh 自动申请和续订证书；Reality 支持无域名部署.
*   **易于管理:** 提供菜单管理用户、配置、核心版本、日志和证书，并支持二维码及客户端节点信息输出.
*   **订阅支持:** 生成和管理订阅链接，支持远程订阅配置.
*   **分流管理:** 提供 WARP/WireGuard（IPv4/IPv6）、IPv6、SOCKS5、DNS、VMess+WS、SNI 反向代理等分流能力；支持 VPNGate 公共节点作为链式出口（可按国家/带宽/纯净度/Ping 筛选），VPS 直连出口与 VPNGate 链式出口可同时存在，可用于流媒体等场景；链式出口启用时，「用户管理」->「查看订阅」中会额外生成独立的链式出口落地机订阅超链接（-VGChain）.
*   **网络策略管理:** 支持 Hysteria2 端口跳跃、域名黑名单和 BT/P2P 下载限制.
*   **Docker Reality:** 无需域名即可通过 Docker 部署 VLESS-Reality，支持 Vision、XHTTP 或同时启用两种模式，并提供交互式和命令行参数模式.
*   **更多内容请访问[官方网站](https://www.v2ray-agent.com/categories/jiao-cheng)、[备用](https://www.592083.com/categories/jiao-cheng)、[X](https://x.com/v2rayagent)**

## 环境要求

*   **脚本版:** Linux、root 权限，支持 CentOS、Debian、Ubuntu 和 Alpine；支持 amd64/x86_64、arm64/aarch64.
*   **Docker Reality:** Linux、root 或 sudo 权限，以及正在运行的 Docker；脚本可在交互模式下提示安装 Docker.

## 快速开始

### 安装脚本版

```
wget -P /root -N --no-check-certificate "https://raw.githubusercontent.com/myk1nd0m/v2ray-agent/arena/78dad855-v2ray-agent/install.sh" && chmod 700 /root/install.sh && /root/install.sh
```

### 使用

安装后，运行以下命令可再次打开管理菜单:

```
vasma
```

### VPNGate 链式出口使用

脚本支持将 VPNGate 公共节点作为链式连接的末端出口（OpenVPN + 本地 SOCKS 桥接 + Xray/sing-box 分流路由）。

1. 执行 `vasma` 打开管理菜单，选择 `11.分流工具 -> 8.VPNGate分流【链式出口】`。
2. 选择 `1.选择VPNGate节点并设置为链式出口`（或 `2` 刷新后重选）。
3. 按提示筛选节点：支持按 `国家`、`最小带宽(Mbps)`、`最大Ping(ms)`、`最小分数(纯净度/Score)` 筛选，并可按 `score/ping/speed` 排序。
4. 选择节点后，脚本会自动安装/配置 OpenVPN 与本地桥接，并将其注册为链式出口（可选全部转发/目标匹配/默认出口）。
5. 需要导出节点时，选择 `6.导出VPNGate节点订阅（订阅超链接）`，可按筛选条件导出；若已启用订阅服务，会生成可访问的订阅链接（同时生成本地明文/Base64/CSV 文件）。
6. 使用 `3` 查看状态、`4` 测试出口、`5` 查看日志、`7` 停止/移除链式分流、`11` 重启全部VPNGate出口、`12` 节点失效检测。
7. 需要自动优选时，选择 `10.自动优选/定时刷新(测速+纯净度)`：可立即测速并选出最快/纯净度最高的 N 个（默认 5 个，最多 5 个）VPNGate 出口同时在线；也可设置定时任务（例如每 60 分钟）自动刷新替换。
8. 需要定时检测失效节点并自动补充时，选择 `12.VPNGate节点失效检测(定时检测+自动补充失效节点)`：每个检测周期（例如每 3 分钟）逐个检查当前多出口链式出口槽位（隧道在线 + 桥接端口 + 出口回连连通）；失效槽位达到阈值（默认 2 个）时，自动以新的健康 VPNGate 节点补充失效槽位；健康槽位保持不动。菜单可立即执行一次检测、启用/修改定时检测（N 分钟，默认 3，最小 3，最大 60）以及关闭定时检测。
9. 两种出口可同时存在，无需切换：VPS 直连出口（普通直连）始终生效；启用 VPNGate 链式出口后（菜单 1/2），两者同时在线。
10. 链式出口启用时，节点的「落地机」为 VPNGate 节点；「链式出口落地机节点订阅超链接」位于「用户管理」->「查看订阅」（菜单 7 -> 2）中：在普通 VPS 直连订阅链接之外，会额外展示一条独立的链式出口订阅链接（文件名带 `-VGChain` 后缀），与 VPS 直连订阅链接区分。该链接在订阅生成时（菜单 6）一并生成，并在「查看订阅」中展示。

说明：
- VPNGate 节点为公共志愿者节点，稳定性/速度/隐私不保证，必要时可重新筛选更换。
- “纯净度”以 VPNGate `Score` 作为参考，并同时展示 `LogType`（日志策略）辅助判断。
- 自动优选会对候选节点做实际出口测速（下载速度/连通性），并结合 Score(纯净度)/Ping 排名，自动保留更优的多个出口同时在线。
- 链式出口启用后，相关节点名称会带 `VG-Chain`/`-VGChain` 标识，与普通直连节点区分。
- 链式出口落地机订阅超链接（`-VGChain`）与普通 VPS 直连订阅链接分开生成、分开导出，仅在链式出口启用时存在；停止/移除链式出口后（菜单 7）不再生成/展示该链接。该链接在「用户管理」->「查看订阅」中，以独立一条链接展示，与普通直连订阅并行。

### 安装Docker版
```
wget -P /root -N --no-check-certificate "https://raw.githubusercontent.com/myk1nd0m/v2ray-agent/arena/78dad855-v2ray-agent/shell/docker_reality.sh" && chmod 700 /root/docker_reality.sh && /root/docker_reality.sh
```

### 使用 

* [Docker Reality 使用说明](https://www.v2ray-agent.com/archives/019e1b57-92b3-70ab-8919-cdf8c0bb4fe9)
 
安装后，运行以下命令可再次打开管理菜单:

```
vasmad
```

## 文档和指南

*   [SOCKS5 入站与分流出站：简明教程](https://www.v2ray-agent.com/archives/01a1b212-d16c-743c-a4b1-d6150a948bda)

*   [八合一脚本从入门到精通](https://www.v2ray-agent.com/archives/1710141233)
*   [脚本快速搭建教程](https://www.v2ray-agent.com/archives/1682491479771)
*   [脚本使用注意事项](https://www.v2ray-agent.com/archives/1679931532764)
*   [脚本异常处理](https://www.v2ray-agent.com/archives/1684115970026)   
*   [VPS选购攻略](https://www.v2ray-agent.com/archives/1679975663984)
*   [垃圾VPS大救星，hysteria2最新协议一键搭建](https://www.v2ray-agent.com/archives/1697162969693)
*   [RackNerd低价 联通AS4837套餐，年付10美起](https://www.v2ray-agent.com/archives/racknerdtao-can-zheng-li-nian-fu-10mei-yuan)
*   [搬瓦工优质套餐推荐](https://www.v2ray-agent.com/archives/2023nian-ban-wa-gong-ji-fang-tui-jian)
*   [DMIT优质套餐推荐](https://www.v2ray-agent.com/archives/1679159868033)

## 社区与支持

*   **Telegram:** [频道](https://t.me/v2rayAgentChannel) | [群组](https://t.me/technologyshare)
*   **网站:** [官网](https://www.v2ray-agent.com/) | [备用](https://www.592083.xyz/)
*   **反馈:** [提交 issue](https://github.com/mack-a/v2ray-agent/issues)
*   **X:** [链接](https://x.com/v2rayagent)

## 捐赠

感谢您对开源项目的关注和支持。如果您觉得这个项目对您有帮助，欢迎通过以下方式进行捐赠。

*   [购买VPS捐赠](https://www.v2ray-agent.com/categories/vps)
*   [通过虚拟币向我捐赠](https://www.v2ray-agent.com/1679123834836)

## 许可证

本项根据 [AGPL-3.0 许可证](LICENSE) 授权.
