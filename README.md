<p align="center"><img src="media/icon.png" alt="Vyom" width="96"></p>

# Vedic Astrology MCP

English · [हिन्दी](i18n/README.hi.md) · [বাংলা](i18n/README.bn.md) · [ગુજરાતી](i18n/README.gu.md) · [اردو](i18n/README.ur.md) · [العربية](i18n/README.ar.md) · [Español](i18n/README.es.md) · [Português](i18n/README.pt.md) · [Français](i18n/README.fr.md) · [Italiano](i18n/README.it.md) · [Deutsch](i18n/README.de.md) · [Русский](i18n/README.ru.md) · [日本語](i18n/README.ja.md) · [한국어](i18n/README.ko.md) · [简体中文](i18n/README.zh.md) · [繁體中文](i18n/README.zh-tw.md)

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-myoracular-vedic-astrology-mcp-1c4cbd1a/badge.svg)](https://www.tensorblock.co/mcp/servers/github-myoracular-vedic-astrology-mcp-1c4cbd1a)

Use your real Vedic birth chart in Claude, ChatGPT, Gemini or any AI agent that supports MCP. [Vyom](https://vyomastro.com/) does the calculations, and your AI writes the reading.

```
https://mcp.myoracular.com/mcp
```

**You need** a Vyom account with at least one saved birth chart and a paid plan (6 months, 1 year or Unlimited). [Get the app](https://vyomastro.com/download/). Without a plan you can still connect, but your AI gets no chart data.

![A daily reading in ChatGPT, based on a Vyom chart](media/daily-reading.gif)

The people in these recordings are invented. [Watch all the examples in one video](https://vyomastro.com/assets/vyom-mcp-demo.mp4) (95 seconds).

## Set up

### Claude

Every plan. The Free plan allows one custom connector. On Team and Enterprise an owner adds it first.

1. On claude.ai or in the desktop app, open **Customize**, then **Connectors**.
2. Choose **Add**, then **Add custom connector**, and paste the address above.
3. Choose **Connect**, sign in with your Vyom account and press **Allow**.

### ChatGPT

Business, Enterprise and Edu workspaces, on the web. Other plans cannot add one by address yet.

1. A workspace admin or owner opens **Plugins** and chooses the plus button.
2. They add a custom MCP server, paste the address above and publish it to the workspace.
3. Each person then connects it, signs in with their own Vyom account and presses **Allow**.

### Gemini

Adults in the US with a personal Google Account, in English, with activity history on. Google may not offer it on every account.

1. On gemini.google.com, open **Settings**, then **Connected Apps**.
2. Under Custom apps choose **Add a custom app** and paste the address above.
3. Sign in with your Vyom account and press **Allow**.

### Claude Code

```bash
claude mcp add --transport http vyom https://mcp.myoracular.com/mcp
```

Then run `/mcp` to sign in.

### Other agents

Add a remote MCP server (Streamable HTTP) with the address above, and choose OAuth if it asks. The agent must be able to open a browser once to sign in. It stays connected as long as it is used at least once every 30 days.

These steps were checked in December 2026. AI apps change their menus often.

## Examples

**Dasha timeline**

> Make a table of my dasha periods for the next two years from Vyom

![A table of dasha periods](media/dasha-table.gif)

**Yogas in your chart**

> Which yogas are in my Vyom chart, and why does each one form?

![Yogas and how they form](media/yogas.gif)

**Pick a good day**

> Use Vyom to find the best days next month to sign a lease in Mumbai, and the best hours on the top day

![Good days and hours in Mumbai](media/good-days.gif)

**Rahu Kaal in any city**

> When is Rahu Kaal in Toronto today, according to Vyom?

![Rahu Kaal in Toronto](media/rahu-kaal.gif)

**More to try**

- Use Vyom to read my day: today's Panchang, my running dasha and the transits that touch my chart. Keep it to five sentences and say what each point is based on.
- Using my Vyom chart, what supports a career change and what argues against it? List the placements and periods you used.
- From the people saved in my Vyom account, who has a dasha change in the next six months? Give the dates.
- List the festivals and Ekadashi fasts for the next two months in Vyom for Toronto, as a list I can paste into my calendar.
- Teach me how to read house lords, one step at a time, using my own Vyom chart. Ask me a question after each step.

## Tools

All 14 tools only read. Calculations use the sidereal zodiac, Lahiri ayanamsa and Swiss Ephemeris.

| Tool | What it gives |
|---|---|
| `list_profiles` | The people saved in your account |
| `get_today` | Running dasha, periods ahead, and today's tithi, nakshatra and sunrise |
| `get_transits` | Where the nine grahas are on a date, counted from your lagna and Moon |
| `get_chart` | Birth chart and divisional charts from D1 to D144 |
| `get_dasha` | Vimshottari dasha periods for any date or range |
| `get_yogas_doshas` | Yogas and doshas in the chart, and the rule behind a yoga |
| `get_strength` | Shadbala and Sarvashtakavarga |
| `get_sade_sati` | Sade Sati and Dhaiya, with dates |
| `get_planet_ingresses` | When Saturn, Jupiter, Rahu, Ketu or Mars changes sign |
| `get_panchang` | Tithi, nakshatra, yoga, karana, sunrise and sunset for a place |
| `get_time_slots` | Choghadiya, Rahu Kaal, Abhijit, hora and other time windows |
| `find_good_days` | The best days in a range for an activity, with reasons |
| `get_festivals` | Festivals and fasts for a place |
| `search_chart` | Search the full chart write-up for a topic |

## Limits

Up to 60 look-ups a day on the 6-month and 1-year plans, and 150 on Unlimited, with a pause if many come at once. It uses no credits. A morning reading uses about three.

## Privacy

- The AI app can read the name, birth year and birth place of everyone saved in your account, and their charts. A birth date and time can be worked out from those.
- It cannot see your email, password, payments or chats, and it cannot change, delete or buy anything.
- What it reads goes to the company behind that AI app and is covered by that company's privacy policy.
- To disconnect an app, open [your account page](https://auth.myoracular.com/v1/profile) and find **Connected AI apps**.

Read the full [privacy policy](https://vyomastro.com/privacy/) and [terms](https://vyomastro.com/terms/).

AI can make mistakes, so ask which placements and periods it used. Astrology is for reflection, not medical, legal or financial advice.

## Help

[Setup guide](https://vyomastro.com/connect/) · [Support](https://vyomastro.com/support/) · [info@myoracular.com](mailto:info@myoracular.com)

This repository holds the guide only. The server is hosted by [Oracular](https://myoracular.com/), and its code is not public.
