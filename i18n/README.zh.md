<p align="center"><img src="../media/icon.png" alt="Vyom" width="96"></p>

# 吠陀占星 MCP

[English](../README.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [ગુજરાતી](README.gu.md) · [اردو](README.ur.md) · [العربية](README.ar.md) · [Español](README.es.md) · [Português](README.pt.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Deutsch](README.de.md) · [Русский](README.ru.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · 简体中文 · [繁體中文](README.zh-tw.md)

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-myoracular-vedic-astrology-mcp-1c4cbd1a/badge.svg)](https://www.tensorblock.co/mcp/servers/github-myoracular-vedic-astrology-mcp-1c4cbd1a)

在 Claude、ChatGPT、Gemini 或任何支持 MCP 的 AI 智能体中使用你真实的吠陀本命盘。[Vyom](https://vyomastro.com/) 负责计算，解读由你的 AI 撰写。

```
https://mcp.myoracular.com/mcp
```

**你需要**一个至少保存了一张本命盘的 Vyom 账号和付费方案（6 个月、1 年或 Unlimited）。[获取应用](https://vyomastro.com/download/)。没有方案也可以连接，但你的 AI 拿不到任何星盘数据。

![ChatGPT 中基于 Vyom 星盘的每日解读](../media/daily-reading.gif)

这些录屏中的人物均为虚构。[在一个视频中观看全部示例](https://vyomastro.com/assets/vyom-mcp-demo.mp4)（95 秒）。

## 设置

### Claude

所有方案均可。Free 方案允许添加一个自定义连接器。Team 和 Enterprise 需先由所有者添加。

1. 在 claude.ai 或桌面应用中打开 **Customize**，然后打开 **Connectors**。
2. 选择 **Add**，再选择 **Add custom connector**，粘贴上面的地址。
3. 选择 **Connect**，用你的 Vyom 账号登录，然后点击 **Allow**。

### ChatGPT

仅限 Business、Enterprise 和 Edu 工作区的网页版。其他方案目前还不能通过地址添加。

1. 工作区管理员或所有者打开 **Plugins** 并选择加号按钮。
2. 由其添加自定义 MCP 服务器，粘贴上面的地址，并发布到工作区。
3. 之后每个人各自连接，用自己的 Vyom 账号登录，然后点击 **Allow**。

### Gemini

限美国境内的成年人，使用个人 Google 账号、英语界面，并已开启活动记录。Google 可能不会向每个账号提供此功能。

1. 在 gemini.google.com 打开 **Settings**，然后打开 **Connected Apps**。
2. 在 Custom apps 下选择 **Add a custom app**，粘贴上面的地址。
3. 用你的 Vyom 账号登录，然后点击 **Allow**。

### Claude Code

```bash
claude mcp add --transport http vyom https://mcp.myoracular.com/mcp
```

然后运行 `/mcp` 登录。

### 其他智能体

使用上面的地址添加远程 MCP 服务器（Streamable HTTP），如有询问请选择 OAuth。智能体必须能打开一次浏览器以完成登录。只要每 30 天至少使用一次，连接就会保持。

以上步骤于 2026 年 12 月核实。AI 应用的菜单经常变动。

## 示例

**达莎时间线**

> 用 Vyom 把我未来两年的达莎周期列成表格

![达莎周期表](../media/dasha-table.gif)

**你星盘中的瑜伽**

> 我的 Vyom 星盘里有哪些瑜伽？每个是怎么形成的？

![瑜伽及其成因](../media/yogas.gif)

**挑选吉日**

> 用 Vyom 找出下个月在孟买签租约最好的日子，以及最佳那天的最好时段

![孟买的吉日与吉时](../media/good-days.gif)

**任意城市的拉胡卡尔**

> 根据 Vyom，今天多伦多的拉胡卡尔是什么时候？

![多伦多的拉胡卡尔](../media/rahu-kaal.gif)

**更多可尝试的问题**

- 用 Vyom 解读我的今天：今天的潘昌、我正在运行的达莎，以及触动我星盘的行运。控制在五句话以内，并说明每一点的依据。
- 根据我的 Vyom 星盘，哪些因素支持转行，哪些不支持？列出你用到的落位和周期。
- 我 Vyom 账号里保存的人当中，谁在未来六个月内会换达莎？请给出日期。
- 从 Vyom 列出多伦多未来两个月的节日和 Ekadashi 斋戒日，做成可以粘贴到我日历里的清单。
- 用我自己的 Vyom 星盘，一步一步教我解读宫主星。每一步之后向我提一个问题。

## 工具

全部 14 个工具都只读。计算采用恒星黄道、Lahiri 岁差和 Swiss Ephemeris。

| 工具 | 提供的内容 |
|---|---|
| `list_profiles` | 你账号中保存的人 |
| `get_today` | 正在运行的达莎、后续周期，以及今天的提提、纳克沙特拉和日出时间 |
| `get_transits` | 指定日期九曜的位置，从你的拉格纳和月亮起算 |
| `get_chart` | 本命盘以及 D1 至 D144 的分盘 |
| `get_dasha` | 任意日期或时间段的文希肖塔里达莎周期 |
| `get_yogas_doshas` | 星盘中的瑜伽和多沙，以及瑜伽成立的规则 |
| `get_strength` | 沙德巴拉和萨尔瓦阿什塔卡瓦尔加 |
| `get_sade_sati` | 萨德萨蒂和 Dhaiya，附日期 |
| `get_planet_ingresses` | 土星、木星、罗睺、计都或火星换座的时间 |
| `get_panchang` | 某地的提提、纳克沙特拉、瑜伽、卡拉那、日出和日落 |
| `get_time_slots` | 乔加迪亚、拉胡卡尔、阿比吉特、霍拉及其他时间窗口 |
| `find_good_days` | 某时间段内适合某项活动的最佳日子，并说明理由 |
| `get_festivals` | 某地的节日和斋戒日 |
| `search_chart` | 在完整的星盘解析中搜索某个主题 |

## 用量限制

6 个月和 1 年方案每天最多查询 60 次，Unlimited 方案每天 150 次；如果短时间内请求过多，会暂停一下。不消耗积分。一次晨间解读大约使用三次。

## 隐私

- AI 应用可以读取你账号中保存的每个人的姓名、出生年份和出生地点，以及他们的星盘。根据这些可以推算出出生日期和时间。
- 它看不到你的邮箱、密码、付款信息或聊天记录，也不能更改、删除或购买任何内容。
- 它读取的内容会传给该 AI 应用背后的公司，并受该公司隐私政策的约束。
- 要断开某个应用，请打开[你的账号页面](https://auth.myoracular.com/v1/profile)，找到 **Connected AI apps**。

阅读完整的[隐私政策](https://vyomastro.com/privacy/)和[条款](https://vyomastro.com/terms/)。

AI 可能出错，因此请让它说明用了哪些落位和周期。占星术供自我反思之用，不构成医疗、法律或财务建议。

## 帮助

[设置指南](https://vyomastro.com/connect/) · [支持](https://vyomastro.com/support/) · [info@myoracular.com](mailto:info@myoracular.com)

本仓库仅包含使用指南。服务器由 [Oracular](https://myoracular.com/) 托管，其代码不公开。
