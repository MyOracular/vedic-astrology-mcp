<p align="center"><img src="../media/icon.png" alt="Vyom" width="96"></p>

# 吠陀占星 MCP

[English](../README.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [ગુજરાતી](README.gu.md) · [اردو](README.ur.md) · [العربية](README.ar.md) · [Español](README.es.md) · [Português](README.pt.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Deutsch](README.de.md) · [Русский](README.ru.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [简体中文](README.zh.md) · 繁體中文

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-myoracular-vedic-astrology-mcp-1c4cbd1a/badge.svg)](https://www.tensorblock.co/mcp/servers/github-myoracular-vedic-astrology-mcp-1c4cbd1a)

在 Claude、ChatGPT、Gemini 或任何支援 MCP 的 AI 代理程式中使用你真正的吠陀本命盤。[Vyom](https://vyomastro.com/) 負責計算，解讀由你的 AI 撰寫。

```
https://mcp.myoracular.com/mcp
```

**你需要**一個至少儲存了一張本命盤的 Vyom 帳號，以及付費方案（6 個月、1 年或 Unlimited）。[取得 App](https://vyomastro.com/download/)。沒有方案仍可連接，但你的 AI 拿不到任何星盤資料。

![ChatGPT 中依據 Vyom 星盤的每日解讀](../media/daily-reading.gif)

這些錄影中的人物皆為虛構。[在一部影片中觀看所有範例](https://vyomastro.com/assets/vyom-mcp-demo.mp4)（95 秒）。

## 設定

### Claude

所有方案皆可。Free 方案可新增一個自訂連接器。Team 和 Enterprise 須先由擁有者新增。

1. 在 claude.ai 或桌面版 App 中開啟 **Customize**，再開啟 **Connectors**。
2. 選擇 **Add**，再選擇 **Add custom connector**，貼上上方的網址。
3. 選擇 **Connect**，以你的 Vyom 帳號登入，然後按下 **Allow**。

### ChatGPT

限 Business、Enterprise 和 Edu 工作區的網頁版。其他方案目前還無法以網址新增。

1. 工作區管理員或擁有者開啟 **Plugins** 並選擇加號按鈕。
2. 由其新增自訂 MCP 伺服器，貼上上方的網址，並發布到工作區。
3. 之後每個人各自連接，以自己的 Vyom 帳號登入，然後按下 **Allow**。

### Gemini

限美國境內的成年人，使用個人 Google 帳戶、英文介面，且已開啟活動記錄。Google 不一定向每個帳戶提供此功能。

1. 在 gemini.google.com 開啟 **Settings**，再開啟 **Connected Apps**。
2. 在 Custom apps 下選擇 **Add a custom app**，貼上上方的網址。
3. 以你的 Vyom 帳號登入，然後按下 **Allow**。

### Claude Code

```bash
claude mcp add --transport http vyom https://mcp.myoracular.com/mcp
```

接著執行 `/mcp` 登入。

### 其他代理程式

使用上方的網址新增遠端 MCP 伺服器（Streamable HTTP），若詢問驗證方式請選擇 OAuth。代理程式必須能開啟一次瀏覽器以完成登入。只要每 30 天至少使用一次，就會保持連接。

以上步驟於 2026 年 12 月查核。AI 應用程式的選單經常變動。

## 範例

**達莎時間軸**

> 用 Vyom 把我未來兩年的達莎週期做成表格

![達莎週期表](../media/dasha-table.gif)

**你星盤中的瑜伽**

> 我的 Vyom 星盤裡有哪些瑜伽？每個是怎麼形成的？

![瑜伽及其成因](../media/yogas.gif)

**挑選好日子**

> 用 Vyom 找出下個月在孟買簽租約最好的日子，以及最佳那天的最好時段

![孟買的好日子與好時段](../media/good-days.gif)

**任何城市的拉胡卡爾**

> 根據 Vyom，今天多倫多的拉胡卡爾是什麼時候？

![多倫多的拉胡卡爾](../media/rahu-kaal.gif)

**更多可以試試的問題**

- 用 Vyom 解讀我的今天：今天的潘昌、我正在走的達莎，以及觸動我星盤的行運。控制在五句話以內，並說明每一點的依據。
- 依我的 Vyom 星盤，哪些因素支持轉換職涯，哪些不支持？列出你用到的落點與週期。
- 我 Vyom 帳號中儲存的人裡，誰在未來六個月內會換達莎？請給出日期。
- 從 Vyom 列出多倫多未來兩個月的節慶與 Ekadashi 齋戒日，做成可以貼到我行事曆的清單。
- 用我自己的 Vyom 星盤，一步一步教我解讀宮主星。每一步之後問我一個問題。

## 工具

全部 14 個工具都只能讀取。計算採用恆星黃道、Lahiri 歲差與 Swiss Ephemeris。

| 工具 | 提供的內容 |
|---|---|
| `list_profiles` | 你帳號中儲存的人 |
| `get_today` | 目前的達莎、接下來的週期，以及今天的提提、星宿與日出時間 |
| `get_transits` | 指定日期九曜的位置，自你的拉格納和月亮起算 |
| `get_chart` | 本命盤以及 D1 到 D144 的分割星盤 |
| `get_dasha` | 任一日期或期間的文紹特里達莎週期 |
| `get_yogas_doshas` | 星盤中的瑜伽與多沙，以及瑜伽成立的規則 |
| `get_strength` | 沙德巴拉與薩爾瓦阿什塔卡瓦爾加 |
| `get_sade_sati` | 薩德薩蒂與 Dhaiya，附日期 |
| `get_planet_ingresses` | 土星、木星、羅睺、計都或火星換座的時間 |
| `get_panchang` | 某地的提提、星宿、瑜伽、卡拉納、日出與日落 |
| `get_time_slots` | 喬加迪亞、拉胡卡爾、阿比吉特、霍拉及其他時段 |
| `find_good_days` | 某段期間內最適合某項活動的日子，並附理由 |
| `get_festivals` | 某地的節慶與齋戒日 |
| `search_chart` | 在完整的星盤解析中搜尋某個主題 |

## 用量限制

6 個月與 1 年方案每天最多查詢 60 次，Unlimited 方案每天 150 次；若短時間內請求過多，會暫停一下。不扣點數。一次晨間解讀大約使用三次。

## 隱私權

- AI 應用程式可以讀取你帳號中儲存的每個人的姓名、出生年份和出生地點，以及他們的星盤。根據這些可以推算出出生日期和時間。
- 它看不到你的電子郵件、密碼、付款資訊或聊天內容，也無法變更、刪除或購買任何東西。
- 它讀取的內容會傳給該 AI 應用程式背後的公司，並適用該公司的隱私權政策。
- 若要中斷某個應用程式的連接，請開啟[你的帳號頁面](https://auth.myoracular.com/v1/profile)，找到 **Connected AI apps**。

閱讀完整的[隱私權政策](https://vyomastro.com/privacy/)和[條款](https://vyomastro.com/terms/)。

AI 可能出錯，因此請詢問它用了哪些落點與週期。占星僅供自我省思，不是醫療、法律或財務建議。

## 說明

[設定指南](https://vyomastro.com/connect/) · [支援](https://vyomastro.com/support/) · [info@myoracular.com](mailto:info@myoracular.com)

本儲存庫僅包含使用指南。伺服器由 [Oracular](https://myoracular.com/) 代管，其程式碼不公開。
