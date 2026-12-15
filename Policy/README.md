# Surge 自定义分流规则

按策略组查找要编辑的文件。每行只写匹配条件，策略组由 Surge 主配置指定。

| 策略组 | 规则文件（按匹配顺序） | 规则数 |
| --- | --- | ---: |
| 🇭🇰 香港 FALLBACK | [HK-Fallback.list](HK-Fallback.list) · [HK-Fallback-2.list](HK-Fallback-2.list) | 2 |
| 🇺🇸 美国 FALLBACK | [US-Fallback.list](US-Fallback.list) · [US-Fallback-2.list](US-Fallback-2.list) · [US-Fallback-3.list](US-Fallback-3.list) | 4 |
| 🇯🇵 日本 FALLBACK | [JP-Fallback.list](JP-Fallback.list) · [JP-Fallback-2.list](JP-Fallback-2.list) | 10 |
| 🌺 SEHUA | [SEHUA.list](SEHUA.list) · [SEHUA-2.list](SEHUA-2.list) | 5 |
| 🎯 全球直连 | [Direct.list](Direct.list) · [Direct-2.list](Direct-2.list) · [Direct-3.list](Direct-3.list) · [Direct-4.list](Direct-4.list) | 5 |
| 🇺🇲 美国 手选 | [US-Select.list](US-Select.list) · [US-Select-2.list](US-Select-2.list) · [US-Select-3.list](US-Select-3.list) | 4 |
| 🎬 JAVDB | [JAVDB.list](JAVDB.list) | 1 |
| 🇭🇰 香港 URL-TEST | [HK-URL-Test.list](HK-URL-Test.list) · [HK-URL-Test-2.list](HK-URL-Test-2.list) | 2 |
| 🌍 国外媒体 | [Global-Media.list](Global-Media.list) | 1 |
| 💬 OpenAi | [OpenAI.list](OpenAI.list) | 1 |

### 如何维护

- 同组的多个文件保留了原有匹配顺序。修改已有规则时，请在原文件中编辑。新增规则时，先检查是否与其他组的关键词或域名后缀重叠。
- 例如，日本 FALLBACK 的主文件中，使用 `DOMAIN-SUFFIX,jubei.jp` 匹配主域名及其子域名。仅匹配单个主机时使用 `DOMAIN,主机名`。
- 每个文件由 Surge 单独引用。重命名或删除文件前，先更新相应的 `RULE-SET` 引用。
- 请勿在列表中填写订阅链接、访问令牌或节点凭据。
