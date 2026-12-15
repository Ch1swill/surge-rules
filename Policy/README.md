# Surge 自定义分流规则

每个策略组对应一个文件。修改域名时，只需编辑对应的列表。表格按用途排列，实际匹配顺序由 Surge 主配置决定。

| 策略组 | 规则文件 | 规则数 |
| --- | --- | ---: |
| 🇯🇵 日本 FALLBACK | [JP-Fallback.list](JP-Fallback.list) | 10 |
| 🇭🇰 香港 FALLBACK | [HK-Fallback.list](HK-Fallback.list) | 2 |
| 🇭🇰 香港 URL-TEST | [HK-URL-Test.list](HK-URL-Test.list) | 2 |
| 🇺🇸 美国 FALLBACK | [US-Fallback.list](US-Fallback.list) | 4 |
| 🇺🇲 美国 手选 | [US-Select.list](US-Select.list) | 4 |
| 🎯 全球直连 | [Direct.list](Direct.list) | 5 |
| 🌍 国外媒体 | [Global-Media.list](Global-Media.list) | 1 |
| 💬 OpenAi | [OpenAI.list](OpenAI.list) | 1 |
| 🌺 SEHUA | [SEHUA.list](SEHUA.list) | 5 |
| 🎬 JAVDB | [JAVDB.list](JAVDB.list) | 1 |

## 添加一条规则

以日本 FALLBACK 为例，在 [JP-Fallback.list](JP-Fallback.list) 中每行写一个匹配条件。

- `DOMAIN-SUFFIX,jubei.jp` 匹配主域名和所有子域名。
- `DOMAIN,www.example.com` 只匹配指定的主机。
- `DOMAIN-KEYWORD,example` 匹配含该关键词的域名，使用前请检查影响范围。

列表中不用写策略名称。请勿上传订阅链接、令牌、节点凭据或内网配置。

## 生效与优先级

提交后可在 Surge 中更新对应的外部资源，或等待定时更新。部分旧规则在主配置中有额外的优先级条件，共用同一份列表。新增普通域名只需编辑列表。若需要让它优先于其他组的关键词规则，应同时检查主配置中的匹配顺序。
