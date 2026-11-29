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
