# 🎓 Beihang-VPN-Site-For-Mihomo

> 专为 **Mihomo (Clash.Meta)** / **Clash Verge Rev** / **Clash Party** / **OpenClash** 打造的北京航空航天大学（BUAA）校园网、WebVPN、EZ4Connect 及学术资源分流规则集。

[![GitHub License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Mihomo](https://img.shields.io/badge/Mihomo-Rule--Set-brightgreen.svg)](https://wiki.metacubex.one)
[![Maintenance](https://img.shields.io/badge/Maintained%3F-yes-green.svg)](https://github.com/ChiamZhang/Beihang-VPN-Site-For-Mihomo)

---

## 📖 简介

在校外或通过 TUN 模式使用代理客户端时，北航师生常面临两类典型痛点：
1. **TUN 回环死锁**：使用 [EZ4Connect](https://github.com/ZJUT/EZ4Connect) 等本地代理客户端转发北航 EasyConnect 流量时，若 TUN 模式未对本地核心进程和 VPN 网关进行最高优直连放行，会导致请求陷入无限死循环；
2. **校内资源与学术数据库分流**：知网（CNKI）、ASTM、国泰安（CSMAR）等数据库由校方购买 IP 访问权，需强制走校内网络，而普通公网流量则需走正常代理或直连。

本项目将北航全系域名、校内专享学术资源、院系机房 IP 段以及 VPN 防回环规则独立抽取为标准的 **Mihomo Rule-Set**，便于在各类客户端中一行配置、即开即用。

---

## 🎯 通过这套配置 + EZ4Connect 能实现什么？

一句话概括：**人在校外，体验如同身在校内；学术查重、内网科研、日常上网、科学代理无感并存，再也不用手动开关 VPN。**

### 1. ⚡ 校内资源自动穿透，无需手动开关 VPN
以往在校外下载知网（CNKI）论文、查教务选课或报销，必须专门打开 EasyConnect 登录；办完事为了看视频打游戏又得手动退掉。现在只要后台挂着轻量的 EZ4Connect，**全程全自动**：
- 访问 `buaa.edu.cn`、知网、国泰安数据库或校内服务器时，自动走校内 VPN 隧道；
- 访问百度、B站、微信时，自动走本地千兆直连；
- 电脑就像一直插着北航校内网线一样，润物细无声。

### 2. 🌐 多网并存零冲突，科研娱乐两不误
官方 EasyConnect 会强制接管全局路由，开了它就没法用代理查阅海外文献或使用 AI 工具。使用这套配置后，Mihomo 会对流量进行智能三向分流：
- **学术与校内流量**（北航域名、知网、实验室 GPU） ➔ 走 `🏫 校园网`（EZ4Connect）；
- **海外科研与开发流量**（ChatGPT、Gemini、GitHub、arXiv） ➔ 走优质海外代理节点；
- **国内日常流量**（国内网站、国服游戏、局域网） ➔ 走 `DIRECT` 直连。
> 挂着北航内网跑实验、用 Claude 写论文、刷 B 站视频，三者同时进行，互不干扰。

### 3. 🛡️ 摆脱深信服官方流氓全家桶，电脑更省电流畅
官方 EasyConnect 客户端强制安装虚拟网卡和常驻后台服务（`SangforPromoteService`），开机自启、耗电发热，在 Apple Silicon (M系列) Mac 上经常崩溃卡死。而 EZ4Connect 是**纯用户态开源程序**：
- 零系统内核侵入，不安装任何驱动和虚拟网卡；
- 仅在本地开辟一个标准 Socks5 端口（`127.0.0.1:11080`）；
- 随开随用，关闭即彻底退出，不留任何后台进程。

### 4. 🧯 彻底解决 TUN 模式下的回环死锁
在开启 Clash / Mihomo 的 TUN 模式时，如果未配置防回环规则，EZ4Connect 发往北航 VPN 网关的流量会被 TUN 二次拦截，引发无限循环风暴，导致 CPU 飙升 100%、电脑瞬间断网。本项目内置了经过严密验证的**防回环直连白名单**，直接在规则置顶放行，彻底杜绝回环断网。

### 5. 🔬 覆盖官方容易漏掉的科研机房与内部 IP
很多简单的规则只包含了 `buaa.edu.cn` 域名，导致直接通过内网 IP 访问的物理系、航空材料、计算机学院 GPU、VR 国重等机房服务器无法触发分流。本项目全量收录了师生实测整理的 **12+ 个科研重点网段**，科研远程无死角。

---

## 💡 为什么推荐使用 EZ4Connect？（与官方 EasyConnect 对比）

### 1. 传统深信服 EasyConnect 的痛点
- **系统侵入严重**：强制安装底层内核扩展、虚拟网卡与开机常驻后台服务（`SangforPromoteService`），不易彻底退出与卸载；
- **粗暴全局劫持**：默认接管全机网络，容易导致公网访问与境外学术检索降速；
- **与代理客户端冲突**：当开启 Clash / Mihomo 的 TUN 模式时，两张虚拟网卡在内核层争抢路由，极易造成系统断网与网络堆栈冲突。

### 2. EZ4Connect 的优势与机理
- **纯用户态免驱动**：基于开源协议逆向实现，无需安装任何虚拟网卡与系统驱动，随开随用，关闭即彻底退出；
- **转为本地 Socks5 代理**：在本地开放标准代理端口（默认 `127.0.0.1:11080`），将私有 VPN 隧道转化为普通局域网代理节点；
- **配合 Mihomo 精准按需分流**：只有北航内网与知网等学术资源才走 VPN 专线，日常网页、开发与娱乐流量畅行无阻，无感体验。

### 3. TUN 模式下“防回环死锁”的致命机理
若开启了 Mihomo 的 TUN 模式，全机流量均会被虚拟网卡截获。EZ4Connect 作为本地运行的客户端，在将加密封包发往北航真实网关（`106.39.41.48` 或 `vpn.buaa.edu.cn`）时，若没有被置顶直连放行，会被 TUN 再次捕获并二次送入代理链路，形成无限死循环（CPU 100%、断网死锁）。因此，必须在规则最顶端配置 `RULE-SET,buaa_vpn_rule,DIRECT`。

---

## 📂 规则集清单

| 规则集文件 | 行为 (Behavior) | 适用场景 / 包含内容 | 推荐策略 |
| :--- | :--- | :--- | :--- |
| **[`buaa.yaml`](./buaa.yaml)** | `classical` | **【全合一 · 强烈推荐】** 包含北航域名、校内重点机房/科研 IP 段、知网/学术数据库与 VPN 鉴权。 | `🏫 校园网` / `DIRECT` |
| **[`buaa-domain.yaml`](./buaa-domain.yaml)** | `domain` | 纯域名列表（`buaa.edu.cn`、知网、ASTM、国泰安、冯如杯等）。 | `🏫 校园网` |
| **[`buaa-ip.yaml`](./buaa-ip.yaml)** | `ipcidr` | 纯 IP 网段列表（覆盖 `10.0.0.0/8` 及校内各大实验室/GPU 服务器）。 | `🏫 校园网` |
| **[`buaa-vpn.yaml`](./buaa-vpn.yaml)** | `classical` | **防回环专用规则**（放行 EZ4Connect / EasyConnect 进程及 VPN 网关 `106.39.41.48/32`）。 | `DIRECT` **(最高优)** |

> 注：各规则集均同时提供 `.yaml` 与 `.txt` 格式，两者内容完全一致。

---

## 🚀 快速上手配置指南

### 1. 添加 Rule Providers

在 Mihomo / Clash 配置文件中的 `rule-providers` 节点添加：

```yaml
rule-providers:
  # 北航综合校园网分流规则集
  buaa_rule:
    type: http
    behavior: classical
    format: yaml
    url: "https://cdn.jsdelivr.net/gh/ChiamZhang/Beihang-VPN-Site-For-Mihomo@main/buaa.yaml"
    path: ./ruleset/buaa.yaml
    interval: 86400

  # （可选）北航防回环直连规则集（TUN 模式防死循环必备）
  buaa_vpn_rule:
    type: http
    behavior: classical
    format: yaml
    url: "https://cdn.jsdelivr.net/gh/ChiamZhang/Beihang-VPN-Site-For-Mihomo@main/buaa-vpn.yaml"
    path: ./ruleset/buaa_vpn.yaml
    interval: 86400
```

> 提示：若国内访问 GitHub 较慢，推荐使用上方提供的 `cdn.jsdelivr.net` 高速 CDN 地址。

---

### 2. 添加 Proxy Groups（策略组）与本地代理节点

若你在本地运行了 **EZ4Connect**（默认本地 Socks5 端口为 `11080`）：

```yaml
proxies:
  - name: "🖥 EZ4Connect"
    type: socks5
    server: 127.0.0.1
    port: 11080
    udp: true

proxy-groups:
  - name: "🏫 校园网"
    type: select
    proxies:
      - "DIRECT"          # 在校内直连时选此项
      - "🖥 EZ4Connect"   # 在校外通过 EZ4Connect 穿透时选此项
```

---

### 3. 配置 Rules（分流规则顺序）

请务必注意**规则上下顺序**（防回环规则必须置顶！）：

```yaml
rules:
  # 1. 最高优：防回环放行（严禁走代理，必须 DIRECT，防止 TUN 死锁）
  - RULE-SET,buaa_vpn_rule,DIRECT

  # 2. 校园网与校内学术资源导流
  - RULE-SET,buaa_rule,🏫 校园网

  # 3. 其他常规规则...
  - GEOIP,CN,DIRECT
  - MATCH,🐟 漏网之鱼
```

---

## 🌐 进阶网络优化推荐

### 1. Fake-IP 过滤名单

在 `dns.fake-ip-filter` 中加入教育网域名，确保返回真实校内 IP 解析，避免内网服务认证异常：

```yaml
dns:
  enable: true
  enhanced-mode: fake-ip
  fake-ip-filter:
    - "+.buaa.edu.cn"
    - "vpn.buaa.edu.cn"
    - "+.edu.cn"
    - "+.ac.cn"
```

### 2. 补充校内 DNS

在 `dns.nameserver` 中补充北航校园网权威 DNS 服务器：

```yaml
dns:
  nameserver:
    - 202.112.128.50  # 北航校园网官方主 DNS
    - 223.5.5.5
    - 119.29.29.29
```

---

## 📑 规则收录明细对照表

<details>
<summary><b>点击展开查看已收录的北航重点校内 IP 段与服务用途</b></summary>

| IP / 域名 | 所属单位 / 服务系统 |
| :--- | :--- |
| `106.39.41.48/32` | 北航 EasyConnect VPN 官方网关与主鉴权服务器 |
| `vpn.buaa.edu.cn` | 北航 WebVPN 门户 |
| `buaa.edu.cn` | 北航全量二级域名（教务、选课、智慧北航、财务等） |
| `cnki.net` | 中国知网全家桶（校内 IP 免费查重与论文下载） |
| `astm.org` | ASTM 国际标准与材料工程数据库 |
| `gtarsc.com` | 国泰安金融与经管数据库 |
| `beihangsoft.cn` | 软件学院官方站与实习就业直通 |
| `fengrubei.net` | 北航“冯如杯”竞赛官网 |
| `10.0.0.0/8` | 北航校内全网段 10.x 局域网（涵盖各大楼宇/宿舍） |
| `172.17.176.0/24` | 物理学院软物质实验室机房 |
| `172.19.90.0/24` | 航空科学与工程学院 / 材料学院集群 |
| `172.19.104.254/32`| 空间与环境学院仪器数据终端 |
| `211.71.15.0/24` | 沙河校区机房 / 虚拟现实国家重点实验室 GPU 节点 |
| `219.224.0.0/16` | 机械学院办公内网 + 嵌入式系统实验室 + VRCG 实验室 |
| `115.25.142.0/24` | 计算机学院高性能计算与 GPU 平台 |
| `202.112.131.0/24`| TD 交通查询与科研服务系统 |
| `202.112.132.0/24`| 教学成果与教职工科研申报系统 |

</details>

---

## 🤝 贡献与反馈

若发现新的北航校内 IP 段、学科专享数据库或域名有遗漏，欢迎提交 Issue 或 Pull Request 扩充！

## 📄 开源许可证

本项目基于 [MIT License](LICENSE) 协议开源。
