# v2ray-agent

- [Thanks to JetBrains for providing non-commercial open source software development authorization](https://www.jetbrains.com/?from=v2ray-agent)


[![License: AGPL v3](https://img.shields.io/badge/License-AGPL%20v3-blue.svg)](https://www.gnu.org/licenses/agpl-3.0)
[![Telegram Channel](https://img.shields.io/badge/Telegram-Channel-blue)](https://t.me/v2rayAgentChannel)
[![Telegram Group](https://img.shields.io/badge/Telegram-Group-blue)](https://t.me/technologyshare)
[![Official Website](https://img.shields.io/badge/Website-v2ray--agent.com-blue)](https://www.v2ray-agent.com/)
[![English Version](https://img.shields.io/badge/English-Version-blue)](README_EN.md)

An installation and management script for Xray-core and sing-box, with regular host deployment and standalone Docker Reality deployment.

## Features

*   **Multi-core Support:** Supports Xray-core and sing-box, either separately or in combination.
*   **Multi-protocol Support:** Supports VLESS (TLS, Reality, XHTTP), VMess, Trojan, Hysteria2, Tuic, NaiveProxy, AnyTLS, and standalone SOCKS5 inbound.
*   **TLS and Reality:** TLS protocols can use acme.sh for automatic certificate issuance and renewal; Reality supports deployment without a domain.
*   **Easy Management:** Provides menus for users, configurations, core versions, logs, and certificates, with QR codes and client node output.
*   **Subscription Support:** Generates and manages subscription links, including remote subscription configuration.
*   **Traffic Routing:** Provides WARP/WireGuard (IPv4/IPv6), IPv6, SOCKS5, DNS, VMess+WS, and SNI reverse-proxy routing, plus VPNGate public nodes as chain exits (filterable by country, bandwidth, purity/score, and ping). The VPS direct exit and VPNGate chain exit can coexist simultaneously; while chained, an independent chain-exit landing-machine subscription URL (-VGChain) is shown in Account management -> View subscription.
*   **Network Policy Management:** Supports Hysteria2 port hopping, domain blacklists, and BT/P2P download restrictions.
*   **Docker Reality:** Runs VLESS-Reality in Docker without a domain, with Vision, XHTTP, or combined modes and both interactive and CLI operation.
*   **For more content, please visit the [Official Website](https://www.v2ray-agent.com/categories/jiao-cheng), [Backup](https://www.592083.com/categories/jiao-cheng)**

## Requirements

*   **Regular installation:** Linux with root privileges; CentOS, Debian, Ubuntu, and Alpine are supported on amd64/x86_64 and arm64/aarch64.
*   **Docker Reality:** Linux with root or sudo privileges and a running Docker daemon; the script can offer to install Docker interactively.

## Quick Start

### Installation

```
wget -P /root -N --no-check-certificate "https://raw.githubusercontent.com/myk1nd0m/v2ray-agent/arena/78dad855-v2ray-agent/install.sh" && chmod 700 /root/install.sh && /root/install.sh
```

### Usage

After installation, run the following command to open the management menu again:

```
vasma
```

### VPNGate Chain Exit

The script can use a VPNGate public node as the chain exit (OpenVPN + local SOCKS bridge + Xray/sing-box routing).

1. Run `vasma` and open `11.Routing tools -> 8.VPNGate routing (chain exit)`.
2. Choose `1` to select a VPNGate node and set it as the chain exit (or `2` to refresh and reselect).
3. Filter nodes by `country`, `minimum bandwidth (Mbps)`, `maximum ping (ms)`, and `minimum purity/score (Score)`, and sort by `score/ping/speed`.
4. After selection, the script installs/configures OpenVPN and the local bridge automatically, then registers it as the chain exit (forward all / target match / default fallback).
5. To export nodes, choose `6.Export VPNGate node subscription (link)`. It can export by filter and, when the subscription service is enabled, provides an accessible subscription URL (also writes local plain/Base64/CSV files).
6. Use `3` to view status, `4` to test the exit, `5` to view logs, `7` to stop/remove the chain routing, `11` to restart all VPNGate exits, and `12` for invalid-node detection.
7. For auto-selection, choose `10.Auto-select/scheduled refresh (speed+purity)`: it can test and pick the fastest/highest-purity N VPNGate exits (default 5, max 5) to stay online simultaneously, and can install a scheduled refresh (for example every 60 minutes).
8. For periodic invalid-node detection with automatic top-up, choose `12.VPNGate invalid-node detection (periodic check + automatic top-up of invalid nodes)`: each detection cycle (for example every 3 minutes) checks each multi-exit chain slot (tunnel up + bridge port open + outbound connectivity); when the number of invalid slots reaches the threshold (default 2), new healthy VPNGate nodes are automatically deployed to the invalid slots while healthy slots stay untouched. The menu lets you run a check immediately, enable/edit the scheduled check (N minutes, default 3, min 3, max 60), or disable it.
9. Both exit types can coexist without any switching: the VPS direct exit (normal direct) is always active; once the VPNGate chain exit is enabled (menu 1/2), it runs alongside it.
10. While the chain exit is active, the landing machine for nodes is the VPNGate node. The chain-exit landing-machine subscription URL lives under「Account management」->「View subscription」(menu 7 -> 2): alongside the ordinary VPS direct subscription links, it shows one separate chain-exit subscription link (file name carries a `-VGChain` suffix), clearly distinguished from the direct-exit links. It is generated when the subscription is (re)generated (menu 6) and shown in the view.

Notes:
- VPNGate nodes are public volunteer nodes; stability/speed/privacy are not guaranteed.
- "Purity" is represented by VPNGate `Score` and shown together with `LogType` (logging policy).
- Auto-selection performs real exit speed/connectivity tests and ranks candidates by measured speed plus Score (purity) and ping, then keeps the best exits online.
- When the chain exit is active, related node names are marked with `VG-Chain` / `-VGChain` to distinguish them from non-chained nodes.
- The chain-exit landing-machine subscription URL (`-VGChain`) is generated and exported separately from the ordinary VPS direct subscription URL and exists only while the chain exit is active; after stopping/removing the chain exit (menu 7), it is no longer generated or shown. It appears in「Account management」->「View subscription」(menu 7 -> 2) as one separate link, alongside the ordinary direct-exit links.

### Docker Reality

```
wget -P /root -N --no-check-certificate "https://raw.githubusercontent.com/myk1nd0m/v2ray-agent/arena/78dad855-v2ray-agent/shell/docker_reality_en.sh" && chmod 700 /root/docker_reality_en.sh && /root/docker_reality_en.sh
```

The Docker launcher supports Reality Vision, Reality XHTTP, or both modes. After installation, run `vasmad` to reopen its menu. See the [Docker Reality guide](https://www.v2ray-agent.com/archives/019e1b57-92b3-70ab-8919-cdf8c0bb4fe9).

## Documentation and Guides

*   [From Beginner to Master with the 8-in-1 Script](https://www.v2ray-agent.com/archives/1710141233)
*   [Quick Script Setup Tutorial](https://www.v2ray-agent.com/archives/1682491479771)
*   [Script Usage Precautions](https://www.v2ray-agent.com/archives/1679931532764)
*   [Script Exception Handling](https://www.v2ray-agent.com/archives/1684115970026)   
*   [VPS Purchasing Guide](https://www.v2ray-agent.com/archives/1679975663984)
*   [Junk VPS Savior, one-click setup of the latest hysteria2 protocol](https://www.v2ray-agent.com/archives/1697162969693)
*   [RackNerd Low-cost Unicom AS4837 Package, starting from $10/year](https://www.v2ray-agent.com/archives/racknerdtao-can-zheng-li-nian-fu-10mei-yuan)
*   [Recommended High-Quality Bandwagon Host Packages](https://www.v2ray-agent.com/archives/2023nian-ban-wa-gong-ji-fang-tui-jian)
*   [Recommended High-Quality DMIT Packages](https://www.v2ray-agent.com/archives/1679159868033)

## Community & Support

*   **Telegram:** [Channel](https://t.me/v2rayAgentChannel) | [Group](https://t.me/technologyshare)
*   **Website:** [Official](https://www.v2ray-agent.com/) | [Backup](https://www.592083.xyz/)
*   **Feedback:** [Submit an issue](https://github.com/mack-a/v2ray-agent/issues)
*   **X:** [Link](https://x.com/v2rayagent)

## Donation

Thank you for your attention and support for this open source project. If you find this project helpful, you are welcome to donate in the following ways.

*   [Donate by purchasing a VPS](https://www.v2ray-agent.com/categories/vps)
*   [Donate to me via cryptocurrency](https://www.v2ray-agent.com/1679123834836)

## License

This project is licensed under the [AGPL-3.0 License](LICENSE).
