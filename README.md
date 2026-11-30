# 🎓 Beihang-VPN-Site-For-Mihomo

> 专为 **Mihomo (Clash.Meta)** / **Clash Verge Rev** / **Clash Party** / **OpenClash** 打造的北京航空航天大学（BUAA）全合一分流规则集。
>
> 🚀 **全仓库仅需一个文件 `buaa.yaml`**，一行配置搞定北航全系域名、知网学术库、校内机房 IP 与 EZ4Connect 穿透！

[![GitHub License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Mihomo](https://img.shields.io/badge/Mihomo-Rule--Set-brightgreen.svg)](https://wiki.metacubex.one)
[![Rule File](https://img.shields.io/badge/Rule--Set-buaa.yaml-orange.svg)](buaa.yaml)

---

## 🎯 通过这套配置 + EZ4Connect 能实现什么？

一句话概括：**人在校外，体验如同身在校内；学术查重、内网科研、日常上网、科学代理无感并存，再也不用手动反复开关 VPN。**

1. **⚡ 校内资源自动穿透，告别反复开关 VPN**  
   查知网（CNKI）论文、登教务选课、进智慧北航时自动走校内 VPN 隧道；逛淘宝、看 B 站时自动走普通直连，无需任何手动干预。
2. **🌐 多网并存零冲突，科研娱乐两不误**  
   彻底解决“开 EasyConnect 连不上海外、开代理又断校内”的冲突。一边连北航实验室的 GPU 集群跑代码，一边用 ChatGPT/Claude 辅助科研，一边打国服游戏，互不干扰。
3. **🛡️ 摆脱深信服官方流氓后台，电脑省电流畅**  
   官方客户端强制装内核驱动和后台驻留服务，发热掉电且在 Mac 上经常闪退；[EZ4Connect](https://github.com/ZJUT/EZ4Connect) 是纯用户态开源实现，随开随关，关掉不留任何后台。
4. **🧯 彻底根治 TUN 模式下的回环死锁**  
   内置防回环最佳实践，防止本地 VPN 请求被代理内核反复抓取引发“CPU 100%、断网死锁”的风暴。
5. **🔬 全面覆盖科研机房与内部 IP 盲区**  
   全量收录师生实测整理的 **12+ 个校内科研重点网段**（物理系、航空材料、沙河机房、VR 国重、计算机 GPU 等），避免直接用内网 IP 连不上服务器的尴尬。

---

## 📁 核心文件

整个项目精简为**唯一个全合一规则文件**，拒绝繁琐碎杂：

* **[`buaa.yaml`](./buaa.yaml)**（`behavior: classical`）  
  囊括北航官方全量域名、知网/ASTM/国泰安学术数据库、12 个校内重点机房与科研 IP 段、WebVPN 网关鉴权。

---

## 🚀 三步快速上手配置指南

### 第一步：在 `rule-providers` 引入规则集

在你的 Mihomo / Clash 配置文件中添加：

```yaml
rule-providers:
  buaa:
    type: http
    behavior: classical
    format: yaml
    url: "https://cdn.jsdelivr.net/gh/ChiamZhang/Beihang-VPN-Site-For-Mihomo@main/buaa.yaml"
    path: ./ruleset/buaa.yaml
    interval: 86400
```

> 国内推荐使用上方高速 `cdn.jsdelivr.net` 地址；也可使用 GitHub Raw 地址：  
> `https://raw.githubusercontent.com/ChiamZhang/Beihang-VPN-Site-For-Mihomo/main/buaa.yaml`

---

### 第二步：配置本地 EZ4Connect 代理与校园网分组

在本地运行 [EZ4Connect](https://github.com/ZJUT/EZ4Connect) 后（默认本地端口为 `11080`），在配置中添加：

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

### 第三步：在 `rules` 中配置分流（注意上下顺序）

```yaml
rules:
  # 1. 防回环直连（必须置顶！放行 EZ4Connect 自身进程，防止 TUN 模式死循环）
  - PROCESS-NAME,EZ4Connect,DIRECT
  - PROCESS-NAME,zju-connect,DIRECT

  # 2. 北航全域与学术资源一键导流（仅需这一条规则）
  - RULE-SET,buaa,🏫 校园网

  # 3. 其他常规规则...
  - GEOIP,CN,DIRECT
  - MATCH,🐟 漏网之鱼
```

---

## 💡 为什么推荐使用 EZ4Connect？（对比说明）

| 维度 | 深信服官方 EasyConnect | 开源方案 EZ4Connect + 本规则集 |
| :--- | :--- | :--- |
| **系统侵入度** | 🔴 极高（强装内核虚拟网卡与系统守护进程） | 🟢 零侵入（纯应用层进程，免装驱动） |
| **分流精准度** | 🔴 粗暴全局接管，全机网络被拖慢 | 🟢 极致精准（仅校内/知网走 VPN，其他走最优线路） |
| **TUN 兼容性** | 🔴 频繁引发路由抢夺与断网 | 🟢 配合防回环规则，两相融洽、天衣无缝 |
| **退出干净度** | 🔴 退出后残留后台服务继续常驻 | 🟢 关闭即止，内存片叶不沾身 |

---

## 📑 收录的重点校内 IP 段与服务清单

<details>
<summary><b>点击展开查看已收录的北航重点校内 IP 段与服务系统</b></summary>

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

## 📄 开源许可证

本项目基于 [MIT License](LICENSE) 协议开源。
