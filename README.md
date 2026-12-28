# QuantumultX 分流规则镜像

[![Sync Rules](https://github.com/jackerjiang/QuantumultX/actions/workflows/sync.yml/badge.svg)](https://github.com/jackerjiang/QuantumultX/actions/workflows/sync.yml)
[![Last Commit](https://img.shields.io/github/last-commit/jackerjiang/QuantumultX)](https://github.com/jackerjiang/QuantumultX/commits/main)

个人使用的 Quantumult X 分流规则与复写订阅镜像仓库。规则与复写统一从本仓库拉取，源站不可用时仍可正常更新与使用。

## 特性

- **全量规则镜像**：同步上游 QuantumultX 规则树（1800+ 文件），新增规则只需添加一条订阅，无需维护源列表。
- **复写镜像**：常用复写与脚本同步至 `rewrites/`，源站失效不影响使用。
- **每日自动同步**：GitHub Actions 每天北京时间 **10:10** 自动运行，也可手动触发。
- **变更通知**：订阅中的规则或复写发生变化时，自动创建 Issue 列出改动；同步类 Issue 超过 3 天自动关闭。
- **健康检查**：每次同步后检查订阅地址与复写源站的可用性，异常时通过 Issue 提醒。
- **同步保护**：镜像前校验上游文件数量与关键规则完整性，校验不通过则中止同步并保留现有缓存，绝不提交残缺内容；复写文件经内容校验后才覆盖，避免错误页面污染缓存。

## 目录结构

```text
QuantumultX/
├── .github/workflows/
│   └── sync.yml        # 自动同步工作流（Sync Rules）
├── rules/              # 分流规则镜像
│   └── <Name>/
│       └── <Name>.list
├── rewrites/           # 复写与脚本镜像
├── INDEX.md            # 规则索引（每次同步自动生成）
└── README.md
```

## 规则订阅

规则文件地址格式如下（目录名与文件名**区分大小写**）：

```text
https://raw.githubusercontent.com/jackerjiang/QuantumultX/main/rules/<Name>/<Name>.list
```

在 Quantumult X 中添加规则订阅时，建议参数如下：

| 参数 | 说明 | 示例 |
| --- | --- | --- |
| 地址 | 上述 Raw 地址 | `.../rules/YouTube/YouTube.list` |
| 标签（tag） | 规则名称 | `YouTube` |
| 强制策略（force-policy） | 指向自己的策略组 | 按个人配置填写 |
| 更新间隔（update-interval） | 与每日同步对齐 | `86400`（1 天） |
| 资源解析器（opt-parser） | 按需开启 | `true` |

全部可用规则名见 [INDEX.md](INDEX.md)，可直接搜索查找。

### 当前订阅的规则（17 条）

| 分类 | 规则 |
| --- | --- |
| AI 服务 | Claude、OpenAI、Gemini、Xai、MetaAi |
| 社交与通讯 | Facebook、Twitter、Telegram、Whatsapp、Line |
| 影音与办公 | YouTube、Zoom |
| 平台与系统 | Google、Microsoft、Apple |
| 兜底与直连 | Global、China |

> 注：`rules/MicrosoftProxy/` 仅作存档，当前未订阅；Microsoft 规则已包含相关域名。

## 复写订阅

复写文件地址格式如下：

```text
https://raw.githubusercontent.com/jackerjiang/QuantumultX/main/rewrites/<文件名>
```

当前镜像的复写与脚本（8 个）：

| 文件 | 用途 |
| --- | --- |
| `StartUpAds.conf` | 去开屏广告 |
| `YoutubeAds.conf` | YouTube 去广告 |
| `BiliBiliAdsLite.conf` | 哔哩哔哩去广告 |
| `Reddit.conf` | Reddit 去广告 |
| `MT.snippet` | 美团相关 |
| `UmetripAds.conf` | 航旅纵横去广告 |
| `bdpan.ads.js` | 百度网盘脚本 |
| `bdpan.unlock.js` | 百度网盘脚本 |

## 自动同步机制

工作流 **Sync Rules**（`.github/workflows/sync.yml`）每天北京时间 10:10 运行，主要步骤：

1. 拉取上游 [SynlenceLab/SynlenceRule](https://github.com/SynlenceLab/SynlenceRule) 的 `Rules/QuantumultX` 规则树，校验完整性后镜像至 `rules/`。
2. 拉取复写源站文件，经内容校验后镜像至 `rewrites/`；拉取失败时保留上一版缓存。
3. 重新生成规则索引 `INDEX.md`。
4. 检查订阅地址与复写源站可用性；订阅内容有变化或地址异常时，创建或更新 Issue 通知。
5. 自动关闭超过 3 天的同步通知 Issue。

## 致谢

- 规则上游：[SynlenceLab/SynlenceRule](https://github.com/SynlenceLab/SynlenceRule)
- 各复写与脚本的原作者

## 免责声明

1. 本项目内所有资源文件，禁止任何公众号、自媒体进行任何形式的转载、发布。编写本项目主要目的为学习和研究，无法保证项目内容的合法性、准确性、完整性和有效性。
2. 本项目涉及的数据由使用的个人或组织自行填写，本项目不对数据内容负责，包括但不限于数据的真实性、准确性、合法性。使用本项目所造成的一切后果，与本项目的所有贡献者无关，由使用的个人或组织完全承担。
3. 本项目中涉及的第三方硬件、软件等，与本项目没有任何直接或间接的关系。本项目仅对部署和使用过程进行客观描述，不代表支持使用任何第三方硬件、软件。使用任何第三方硬件、软件，所造成的一切后果由使用的个人或组织承担，与本项目无关。
4. 本项目中所有内容只供学习和研究使用，不得将本项目中任何内容用于违反国家/地区/组织等的法律法规或相关规定的其他用途。
5. 所有基于本项目源代码，进行的任何修改，为其他个人或组织的自发行为，与本项目没有任何直接或间接的关系，所造成的一切后果亦与本项目无关。
6. 所有直接或间接使用本项目的个人和组织，应在 24 小时内完成学习和研究，并及时删除本项目中的所有内容。如对本项目的功能有需求，应自行开发相关功能。
7. 本项目保留随时对免责声明进行补充或更改的权利，直接或间接使用本项目内容的个人或组织，视为接受本项目的特别声明。
