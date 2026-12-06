# Clash_rule.js

**mihomo（Clash Meta 内核）配置覆写脚本 —— 高效运行 · 稳定使用 · 方便简洁**

## 📥 脚本链接

```text
https://raw.githubusercontent.com/kanwox/Clash-Rule/main/Clash_rule.js
```

Logo
Proxy Rule
高效运行 · 稳定使用 · 智能分流

一套面向现代代理客户端的高性能分流规则库

Clash Concord Egern Loon Quantumult X Shadowrocket Stash Surfboard Surge Ruleset


💡 提示：首次使用需联网拉取远程规则集；导入前请参阅对应客户端说明配置订阅。

🧩 核心架构
各端配置保持统一的分流策略与交互设计，静态配置标配 HK / JP / SG / TW / US 常用地区测速组，Clash / Concord 脚本支持按订阅节点动态建组（最高 23 个地区组）：

主代理
├─ 地区测速组 (静态配置标配 HK / JP / SG / TW / US，Clash / Concord 按订阅动态建组，最高 23 个地区组；默认隐藏，Loon 与 Quantumult X 不支持隐藏)
├─ 静态 (有效节点平铺，便捷手动选点)
└─ DIRECT / 直连 (直连)

13 大独立业务组 (可任意指定主代理 / 地区组 / 直连 / 具体节点)
├─ 常用平台：Google · Apple · Microsoft · GitHub · Telegram · X · YouTube · TikTok · Spotify · Steam · PayPal
├─ 人工智能：AI (ChatGPT · Claude · Gemini)
└─ 流媒体聚合：TV (Netflix · Disney+ · HBO · Prime Video · Apple TV+)

分流流水线
防止代理回环 ➜ 局域网/私网 ➜ 广告拦截 ➜ NAS/NTP对时直连 ➜ 核心应用分流 ➜ 海外常用服务 ➜ 大陆域名/IP直连 ➜ 兜底组 (主代理)
（注：Loon [Rule] 与 Quantumult X [filter_local] 本地规则均先于远程规则匹配：Loon [Rule] 含回环防护、内联局域网、NTP 对时、Synology 与 Apple TV+；Quantumult X [filter_local] 含 home.arpa、对时域名列表、Synology、Apple TV+ 与末尾 geoip, cn, direct，回环由 excluded_routes 与 circumvent-*-answer 隔离）
真实 IP 白名单：网络对时 (NTP)、STUN 探测、系统连通性测试、运营商一键登录及游戏联机等域名走真实 IP，避免 Fake-IP 带来连通性异常。注意 real-ip 仅跳过 Fake-IP 返回真实 IP，不等同于直连策略——最终路由仍由规则决定（例如 msftconnecttest.com 按规则走 Microsoft 组）。
分层广告防护：全 9 端广告规则已统一采用 AWAvenue-Ads-Rule。Mihomo、Concord、Stash（自 iOS/tvOS 3.6+ / macOS 4.3+ 起通过 rcode://name_error 拒答）、Egern、Loon 与 Quantumult X 支持 DNS 层拒绝；各端均保留规则层拦截，Surge 开启 pre-matching 预匹配，Stash 默认 REJECT-DROP,no-track（可选 pre-matching 需 iOS/tvOS/macOS 5.0+）。
远程规则托管：主流平台业务规则集支持自动定期拉取更新；6 端静态配置内联精简的 Synology（20 域名）与 Apple TV+（8 域名）规则，与 Clash / Concord / Stash 的 MetaCubeX（v2fly）geosite 保持完全一致。
IPv6 默认开启：各端默认启用 IPv6（Clash / Concord 尊重订阅显式 ipv6: false；Quantumult X 通过省略 no-ipv6 默认启用；Stash 自动按网络解析 AAAA，Tunnel IPv6 在客户端界面开关控制），纯 IPv4 环境如遇异常可按需关闭。
能力差异与本地校验：9 客户端版本门槛、DNS 去广告、DoH3/DoQ、QUIC 治理、GeoIP/LAN、规则集限制与防回环/no-resolve 语义详见 客户端能力矩阵；修改配置后可运行 node scripts/verify.mjs 执行零依赖本地回归校验。
❓ 常见问题
Q: 为什么首次启动较慢或部分海外网站打不开？
Q: 为什么个别地区策略组没有显示或不可用？
本仓库配置与脚本以 MIT 许可证开源（见 LICENSE） · 引用的远程规则集与图标版权归各自上游项目所有 · 仅供网络路由测试与技术交流 · 不提供任何网络节点 · 请遵守当地法律法规