# Shadowrocket Rules

个人 Shadowrocket 的**规则、策略组与 DNS/General 配置**。节点订阅与节点凭据完全独立，由客户端自行维护；本仓库不含节点、订阅地址、Token、UUID 或账号信息。

## 导入地址

优先使用 jsDelivr：

```text
https://cdn.jsdelivr.net/gh/254057007-eng/shadowrocket-rules@main/shadowrocket.conf
```

Raw GitHub 备用：

```text
https://raw.githubusercontent.com/254057007-eng/shadowrocket-rules/main/shadowrocket.conf
```

在 Shadowrocket：**配置 → 右上角 + → 从 URL 下载**，粘贴地址、下载后选择“使用配置”。首页全局路由应设为“配置”。

## 更新与节点

- `shadowrocket.conf` 的 `update-url` 指向 jsDelivr；后续在客户端更新该远程配置即可同步规则。
- 节点订阅须在 Shadowrocket 中独立保留/更新。该规则文件没有 `[Proxy]` 节点段；策略组用动态正则筛选客户端已有节点。
- 更新后先检查：地区策略组是否有节点、`🚀 策略选择`/`🐟 漏网之鱼` 是否可用，再进行日常连接。

## 规则特点

- 国内直连、漏网代理优先；AI、视频/流媒体、Telegram、Google/GitHub 等独立分流。
- 保留 TikTok UA 前置，避免与抖音/字节共享域名产生错误命中。
- Emby 采取“保留直连、禁用已知 CF 入口”：`a.mobaiemby.site:443` 与 `m.20269909.xyz:443` 按精确域名+端口拒绝；清单中其余 10 个地址继续直连。已移除不再使用的 `🎞️ Emby CF` 组；不封禁 Cloudflare 网段或其他网站的443端口。
- 播放器应手动选择直连入口；规则不自动切线，也不承诺未列出的重定向域名/其他端口一定直连。`a.mobaiemby.site:80` 仍为 `DIRECT`，但目前响应来自 Cloudflare：不使用本机代理不等于服务端没有CF。若连CF链路也要避免，优先选独立IP或其他直连入口。
- HTTP 入口不提供 TLS 传输保护；不要公开包含令牌的播放URL，也不要把直连HTTP地址擅自改成HTTPS（可能转入已屏蔽的CF线路）。
- `💼 公司内容` 默认直连；在公司网络受拦时可手动切换到 `🌐 代理访问`，覆盖 Bilibili 完整规则及常用网易/阿里邮箱端点。
- Microsoft / GitHub Copilot 仅匹配专属服务端点，避免共享基础域误分到 AI；Google / GitHub 显式使用远程 DNS。
- **不内置广告拦截**：不含广告策略组或 AdvertisingLite 远程规则；仅使用两条 `REJECT` 禁用已知 Emby CF 入口。广告仍由用户在 Shadowrocket 模块中独立维护。
- 依赖 Blackmatrix7 的业务分流远程规则集；GitHub Raw 在部分网络可能超时属于上游连通性问题。

## 独立维护路线

1. **Shadowrocket 规则**：本仓库。
2. **Clash Mi JS / Mihomo 规则**：独立仓库与独立验证，节点独立导入。

不得将节点订阅、账户凭据或个人密钥提交到任何规则仓库。

## 当前线上基线（V3.5）

- SHA-256：`70ffb3e27beb5f47535f527b6420398980fec69a36bfb1046dc5f360d1a3e533`
- 结构：`[General]`、`[Proxy Group]`、`[Rule]`
- 规模：24 个策略组、151 条本地规则
- 第三方远程规则依赖：18 条
- Emby：12 个清单地址规则模拟通过（10 直连、2 拒绝），并做了6项非目标域名/端口/IP不误伤检查；不替代 Shadowrocket 实机验收。

## 实机验收与回退

1. 在 Shadowrocket 手动更新并使用该配置，确认 V3.5；全局路由保持“配置”，重连以结束旧连接。
2. 播放器手选直连入口，连续播放并拖动进度；在连接记录确认实际视频请求（不只是登录/海报）命中 `DIRECT`。
3. 验证两个已知 CF 入口的443连接命中 `REJECT`，其他网站仍正常。若出现新播放域名或302跳转，应单独核查，不能把所有Cloudflare网段直接放行或封禁。
4. 连接记录优先提供目标主机、端口、规则、出口和时间；隐藏URL路径/查询中的播放令牌。空白 `.db` 不能证明流量走向。
5. 需要恢复 CF 代理备用时，可在确认后从 Git 历史 `1eb61c54` 恢复 V3.4；不自动回退。

发布后仍需在 Shadowrocket 中手动更新远程配置并重连验证。
