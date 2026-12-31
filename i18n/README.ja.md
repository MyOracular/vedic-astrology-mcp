<p align="center"><img src="../media/icon.png" alt="Vyom" width="96"></p>

# ヴェーダ占星術 MCP

[English](../README.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [ગુજરાતી](README.gu.md) · [اردو](README.ur.md) · [العربية](README.ar.md) · [Español](README.es.md) · [Português](README.pt.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Deutsch](README.de.md) · [Русский](README.ru.md) · 日本語 · [한국어](README.ko.md) · [简体中文](README.zh.md) · [繁體中文](README.zh-tw.md)

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-myoracular-vedic-astrology-mcp-1c4cbd1a/badge.svg)](https://www.tensorblock.co/mcp/servers/github-myoracular-vedic-astrology-mcp-1c4cbd1a)

Claude、ChatGPT、Gemini、またはMCPに対応したAIエージェントで、あなた自身の本物のヴェーダ占星術の出生図を使えます。計算は[Vyom](https://vyomastro.com/)が行い、鑑定文はあなたのAIが書きます。

```
https://mcp.myoracular.com/mcp
```

**必要なもの**は、出生図が1件以上保存されたVyomアカウントと、有料プラン（6か月、1年、またはUnlimited）です。[アプリを入手](https://vyomastro.com/download/)。プランがなくても接続はできますが、AIはチャートのデータを取得できません。

![Vyomのチャートをもとにした、ChatGPTでの今日の鑑定](../media/daily-reading.gif)

これらの録画に登場する人物は架空です。[すべての例を1本の動画で見る](https://vyomastro.com/assets/vyom-mcp-demo.mp4)（95秒）。

## 設定

### Claude

すべてのプランで利用できます。Freeプランではカスタムコネクタを1つまで追加できます。TeamとEnterpriseでは、まず所有者が追加します。

1. claude.aiまたはデスクトップアプリで、**Customize**を開き、次に**Connectors**を開きます。
2. **Add**、次に**Add custom connector**を選び、上のアドレスを貼り付けます。
3. **Connect**を選び、Vyomアカウントでサインインして**Allow**を押します。

### ChatGPT

Business、Enterprise、Eduのワークスペースで、ウェブ版が対象です。その他のプランでは、アドレスを指定して追加することはまだできません。

1. ワークスペースの管理者または所有者が**Plugins**を開き、プラスボタンを選びます。
2. カスタムMCPサーバーを追加し、上のアドレスを貼り付けて、ワークスペースに公開します。
3. その後、各ユーザーが接続し、自分のVyomアカウントでサインインして**Allow**を押します。

### Gemini

米国内の成人で、個人用のGoogleアカウントを持ち、英語で利用し、アクティビティ履歴がオンになっていることが条件です。Googleがすべてのアカウントで提供するとは限りません。

1. gemini.google.comで**Settings**を開き、次に**Connected Apps**を開きます。
2. Custom appsの下の**Add a custom app**を選び、上のアドレスを貼り付けます。
3. Vyomアカウントでサインインして**Allow**を押します。

### Claude Code

```bash
claude mcp add --transport http vyom https://mcp.myoracular.com/mcp
```

次に`/mcp`を実行してサインインします。

### その他のエージェント

上のアドレスでリモートMCPサーバー（Streamable HTTP）を追加し、認証方式を聞かれたらOAuthを選びます。エージェントは、サインインのために一度ブラウザを開ける必要があります。30日に1回以上使っていれば、接続は維持されます。

これらの手順は2026年12月に確認しました。AIアプリのメニューはよく変わります。

## 使用例

**ダシャーのタイムライン**

> Vyomから、今後2年間の私のダシャー期間を表にまとめて

![ダシャー期間の表](../media/dasha-table.gif)

**あなたのチャートのヨーガ**

> 私のVyomのチャートにはどんなヨーガがあって、それぞれなぜ成立するの？

![ヨーガとその成り立ち](../media/yogas.gif)

**吉日を選ぶ**

> Vyomを使って、来月ムンバイで賃貸契約を結ぶのに最適な日と、一番良い日の最適な時間帯を調べて

![ムンバイの吉日と時間帯](../media/good-days.gif)

**どの都市のラーフカーラも**

> Vyomによると、今日のトロントのラーフカーラはいつ？

![トロントのラーフカーラ](../media/rahu-kaal.gif)

**ほかにも試せること**

- Vyomを使って私の今日を読み解いて。今日のパンチャーンガ、進行中のダシャー、私のチャートに影響するトランジットを5文以内にまとめて、それぞれ何を根拠にしているかも教えて。
- 私のVyomのチャートで、転職を後押しする要素と、反対する要素は何？ 使った配置と期間を一覧にして。
- 私のVyomアカウントに保存されている人の中で、今後6か月以内にダシャーが切り替わるのは誰？ 日付も教えて。
- Vyomから、トロントの今後2か月の祭りとエーカーダシーの断食日を、カレンダーに貼り付けられる一覧にして。
- 私自身のVyomのチャートを使って、ハウスの支配星の読み方を一歩ずつ教えて。各ステップのあとに私に質問して。

## ツール

14個のツールはすべて読み取り専用です。計算にはサイデリアル方式の黄道帯、ラヒリ・アヤナムシャ、Swiss Ephemerisを使います。

| ツール | 取得できる内容 |
|---|---|
| `list_profiles` | アカウントに保存されている人 |
| `get_today` | 進行中のダシャー、今後の期間、今日のティティ、ナクシャトラ、日の出 |
| `get_transits` | 指定した日の9つのグラハの位置（あなたのラグナと月から数えたもの） |
| `get_chart` | 出生図と、D1からD144までの分割図 |
| `get_dasha` | 任意の日付や期間のヴィムショッタリ・ダシャー |
| `get_yogas_doshas` | チャート内のヨーガとドーシャ、ヨーガが成立する条件 |
| `get_strength` | シャドバラとサルヴァ・アシュタカヴァルガ |
| `get_sade_sati` | サーデ・サーティとダイヤー（日付つき） |
| `get_planet_ingresses` | 土星、木星、ラーフ、ケートゥ、火星が星座を移る時期 |
| `get_panchang` | 指定した場所のティティ、ナクシャトラ、ヨーガ、カラナ、日の出と日の入り |
| `get_time_slots` | チョーガディヤ、ラーフカーラ、アビジット、ホーラーなどの時間帯 |
| `find_good_days` | 指定した期間内で目的の行動に最適な日と、その理由 |
| `get_festivals` | 指定した場所の祭りと断食日 |
| `search_chart` | チャートの解説全文からトピックを検索 |

## 利用上限

6か月プランと1年プランは1日60回まで、Unlimitedは150回までの照会ができます。短時間に集中すると一時停止します。クレジットは消費しません。朝の鑑定1回で約3回分を使います。

## プライバシー

- AIアプリは、アカウントに保存されている全員の名前、生まれた年、出生地と、各人のチャートを読み取れます。そこから生年月日と出生時刻を割り出すことができます。
- メールアドレス、パスワード、支払い情報、チャットは見られません。また、変更、削除、購入は一切できません。
- 読み取られた内容はそのAIアプリを提供する会社に送られ、その会社のプライバシーポリシーが適用されます。
- アプリの接続を解除するには、[アカウントページ](https://auth.myoracular.com/v1/profile)を開き、**Connected AI apps**を探してください。

[プライバシーポリシー](https://vyomastro.com/privacy/)と[利用規約](https://vyomastro.com/terms/)の全文をお読みください。

AIは間違えることがあるので、どの配置と期間を使ったかを確認してください。占星術は内省のためのもので、医療、法律、金融の助言ではありません。

## ヘルプ

[設定ガイド](https://vyomastro.com/connect/) · [サポート](https://vyomastro.com/support/) · [info@myoracular.com](mailto:info@myoracular.com)

このリポジトリにはガイドのみを置いています。サーバーは[Oracular](https://myoracular.com/)が運用しており、そのコードは公開されていません。
