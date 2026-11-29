# Gemini + Antigravity + Google 分流规则

一条规则集，同时覆盖 Gemini、Google Antigravity（反重力）和 Google 全家服务，拿去就用。

## 文件

- `gemini-antigravity-google.yaml` — Clash / Mihomo rule-provider，719 条
- `gemini-antigravity-google.list` — Surge / Quantumult X / Loon RULE-SET，710 条

两个文件内容相同（`.list` 版不含 `PROCESS-NAME`，Quantumult X 不支持）。

## 用法

Mihomo / Clash（rule-provider，规则放 `GEOIP` 前面）：

```yaml
rule-providers:
  google-ai:
    type: http
    behavior: classical
    format: yaml
    url: "https://raw.githubusercontent.com/zansgit/gemini-antigravity-google-rules/main/gemini-antigravity-google.yaml"
    path: ./rules/google-ai.yaml
    interval: 86400
rules:
  - RULE-SET,google-ai,PROXY
```

Surge / Quantumult X / Loon：

```
RULE-SET,https://raw.githubusercontent.com/zansgit/gemini-antigravity-google-rules/main/gemini-antigravity-google.list,PROXY
```

`PROXY` 换成你自己的策略组名。

## 来源与处理

- [jinxinkai/clash-ai-rules](https://github.com/jinxinkai/clash-ai-rules)（Gemini.yaml）
- [Antigravity 官方企业版白名单](https://antigravity.google/docs/enterprise)
- [blackmatrix7/ios_rule_script](https://github.com/blackmatrix7/ios_rule_script)（Google.list）
- YouTube 基础设施域名

已合并去重；`DOMAIN-KEYWORD` 全删（误伤大）；Gemini / Antigravity 大部分域名落在 `google.com` / `googleapis.com` 后缀里，AI 段只留 14 条覆盖不到的专属域（`gemini.google`、`antigravity.google`、`deepmind.*` 等）。

更新：2026-11-29。

## 不要走自建 VPS 节点的流量

- `no-selfbuilt-vps.yaml` — Clash / Mihomo rule-provider，14503 条
- `no-selfbuilt-vps.list` — Surge / Quantumult X / Loon RULE-SET，14503 条

背景：2026-11-29 台湾自建节点因为 Kryptex 挖矿流量从它出口，被 GCP 以挖矿为由暂停。Google 对自建节点上的挖矿、BT/盗版（DMCA 投诉）、钓鱼/木马/诈骗流量都会封号。把这份规则放在通用代理规则前面，策略 DIRECT，这些流量就直连，不再经过自己的 VPS。

包含五类：挖矿 927 条（Kryptex、NiceHash、矿池）、BT/PT 站点与 Tracker 2820 条、盗版流媒体 2154 条、勒索软件 1904 条、诈骗 8527 条。

没放进去的：钓鱼 19 万条、木马 265 万条、欺诈 28 万条——体量太大，钓鱼/木马域名每天新增几万个、几天就过期，静态清单跟不上；垃圾邮件走不了域名（GCP 默认封 25 端口）；扫描/DDoS/爆破是行为不是域名，清单防不住，别拿这些工具走节点就行。

用法（Mihomo，放在通用代理规则之前）：

```yaml
rule-providers:
  no-selfbuilt:
    type: http
    behavior: classical
    format: yaml
    url: "https://raw.githubusercontent.com/zansgit/gemini-antigravity-google-rules/main/no-selfbuilt-vps.yaml"
    path: ./rules/no-selfbuilt.yaml
    interval: 86400
rules:
  - RULE-SET,no-selfbuilt,DIRECT
```

Surge / Quantumult X / Loon：

```
RULE-SET,https://raw.githubusercontent.com/zansgit/gemini-antigravity-google-rules/main/no-selfbuilt-vps.list,DIRECT
```

注意：BT/盗版站进了 DIRECT，在家直连很多打不开（GFW 拦），这是保节点要付的代价；如果觉得碍事，可以把这份的策略改成只走机场节点组。

来源：挖矿（imbytecat 矿池清单 + NoCoin + 手工核心）、BT/PT（Blocklist Project torrent 清单 + blackmatrix7 PrivateTracker）、盗版/勒索/诈骗（Blocklist Project）。交易所、浏览器、钱包、Google 服务不在里面。
