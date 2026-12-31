<p align="center"><img src="../media/icon.png" alt="Vyom" width="96"></p>

# 베다 점성술 MCP

[English](../README.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [ગુજરાતી](README.gu.md) · [اردو](README.ur.md) · [العربية](README.ar.md) · [Español](README.es.md) · [Português](README.pt.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Deutsch](README.de.md) · [Русский](README.ru.md) · [日本語](README.ja.md) · 한국어 · [简体中文](README.zh.md) · [繁體中文](README.zh-tw.md)

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-myoracular-vedic-astrology-mcp-1c4cbd1a/badge.svg)](https://www.tensorblock.co/mcp/servers/github-myoracular-vedic-astrology-mcp-1c4cbd1a)

Claude, ChatGPT, Gemini 또는 MCP를 지원하는 AI 에이전트에서 내 실제 베다 출생 차트를 사용하세요. 계산은 [Vyom](https://vyomastro.com/)이 하고, 풀이는 사용 중인 AI가 작성합니다.

```
https://mcp.myoracular.com/mcp
```

**필요한 것**은 출생 차트가 하나 이상 저장된 Vyom 계정과 유료 요금제(6개월, 1년 또는 Unlimited)입니다. [앱 받기](https://vyomastro.com/download/). 요금제가 없어도 연결은 할 수 있지만, AI는 차트 데이터를 받지 못합니다.

![Vyom 차트를 바탕으로 한 ChatGPT의 오늘의 풀이](../media/daily-reading.gif)

이 녹화 영상에 나오는 사람들은 가상의 인물입니다. [모든 예시를 영상 하나로 보기](https://vyomastro.com/assets/vyom-mcp-demo.mp4)(95초).

## 설정

### Claude

모든 요금제에서 가능합니다. Free 요금제는 사용자 지정 커넥터 하나를 허용합니다. Team과 Enterprise에서는 소유자가 먼저 추가합니다.

1. claude.ai 또는 데스크톱 앱에서 **Customize**를 연 다음 **Connectors**를 엽니다.
2. **Add**를 선택한 다음 **Add custom connector**를 선택하고 위의 주소를 붙여넣습니다.
3. **Connect**를 선택하고 Vyom 계정으로 로그인한 뒤 **Allow**를 누릅니다.

### ChatGPT

Business, Enterprise, Edu 워크스페이스의 웹에서 가능합니다. 다른 요금제에서는 아직 주소로 추가할 수 없습니다.

1. 워크스페이스 관리자 또는 소유자가 **Plugins**를 열고 더하기 버튼을 선택합니다.
2. 사용자 지정 MCP 서버를 추가하고 위의 주소를 붙여넣은 다음 워크스페이스에 게시합니다.
3. 그런 다음 각 사용자가 연결하고 자신의 Vyom 계정으로 로그인한 뒤 **Allow**를 누릅니다.

### Gemini

미국 내 성인으로, 개인 Google 계정을 사용하고, 영어로 이용하며, 활동 기록이 켜져 있어야 합니다. Google이 모든 계정에 제공하지는 않을 수 있습니다.

1. gemini.google.com에서 **Settings**를 연 다음 **Connected Apps**를 엽니다.
2. Custom apps 아래에서 **Add a custom app**을 선택하고 위의 주소를 붙여넣습니다.
3. Vyom 계정으로 로그인한 뒤 **Allow**를 누릅니다.

### Claude Code

```bash
claude mcp add --transport http vyom https://mcp.myoracular.com/mcp
```

그런 다음 `/mcp`를 실행해 로그인합니다.

### 기타 에이전트

위의 주소로 원격 MCP 서버(Streamable HTTP)를 추가하고, 인증 방식을 물으면 OAuth를 선택하세요. 에이전트는 로그인을 위해 브라우저를 한 번 열 수 있어야 합니다. 30일에 한 번 이상 사용하면 연결이 유지됩니다.

이 단계는 2026년 12월에 확인했습니다. AI 앱은 메뉴를 자주 바꿉니다.

## 예시

**다샤 타임라인**

> Vyom에서 앞으로 2년간 내 다샤 기간을 표로 만들어 줘

![다샤 기간 표](../media/dasha-table.gif)

**내 차트의 요가**

> 내 Vyom 차트에는 어떤 요가가 있고, 각각 왜 형성되는 거야?

![요가와 형성 원리](../media/yogas.gif)

**좋은 날 고르기**

> Vyom을 사용해서 다음 달 뭄바이에서 임대 계약을 하기에 가장 좋은 날들과, 가장 좋은 날의 최적 시간대를 찾아 줘

![뭄바이의 좋은 날과 시간대](../media/good-days.gif)

**어느 도시든 라후 칼라**

> Vyom 기준으로 오늘 토론토의 라후 칼라는 언제야?

![토론토의 라후 칼라](../media/rahu-kaal.gif)

**더 해볼 만한 것**

- Vyom으로 내 오늘 하루를 풀이해 줘. 오늘의 판창가, 진행 중인 다샤, 내 차트에 영향을 주는 트랜짓을 다섯 문장으로 정리하고, 각 내용의 근거를 말해 줘.
- 내 Vyom 차트를 보면, 직업 전환을 뒷받침하는 요소와 반대하는 요소는 뭐야? 사용한 배치와 기간을 나열해 줘.
- 내 Vyom 계정에 저장된 사람 중 앞으로 6개월 안에 다샤가 바뀌는 사람은 누구야? 날짜도 알려 줘.
- Vyom에서 토론토의 앞으로 두 달간 축제와 에카다시 단식일을, 내 캘린더에 붙여넣을 수 있는 목록으로 정리해 줘.
- 내 Vyom 차트를 사용해서 하우스 주인을 읽는 법을 한 단계씩 가르쳐 줘. 각 단계가 끝나면 나에게 질문해 줘.

## 도구

14개 도구는 모두 읽기 전용입니다. 계산에는 항성 황도대, 라히리 아야남샤, Swiss Ephemeris를 사용합니다.

| 도구 | 제공하는 내용 |
|---|---|
| `list_profiles` | 계정에 저장된 사람들 |
| `get_today` | 진행 중인 다샤, 다가올 기간, 오늘의 티티, 낙샤트라, 일출 |
| `get_transits` | 특정 날짜의 아홉 그라하 위치(내 라그나와 달 기준) |
| `get_chart` | 출생 차트와 D1부터 D144까지의 분할 차트 |
| `get_dasha` | 원하는 날짜나 기간의 빔쇼타리 다샤 |
| `get_yogas_doshas` | 차트의 요가와 도샤, 그리고 요가가 성립하는 규칙 |
| `get_strength` | 샤드발라와 사르바슈타카바르가 |
| `get_sade_sati` | 사데 사티와 다이야(날짜 포함) |
| `get_planet_ingresses` | 토성, 목성, 라후, 케투, 화성이 별자리를 옮기는 시점 |
| `get_panchang` | 특정 장소의 티티, 낙샤트라, 요가, 카라나, 일출과 일몰 |
| `get_time_slots` | 초가디야, 라후 칼라, 아비지트, 호라 등 시간대 |
| `find_good_days` | 기간 내에서 해당 활동에 가장 좋은 날과 그 이유 |
| `get_festivals` | 특정 장소의 축제와 단식일 |
| `search_chart` | 전체 차트 해설에서 주제 검색 |

## 한도

6개월 및 1년 요금제는 하루 최대 60회, Unlimited는 150회 조회할 수 있으며, 한꺼번에 많이 요청하면 잠시 멈춥니다. 크레딧은 사용되지 않습니다. 아침 풀이 한 번에 약 3회를 사용합니다.

## 개인정보

- AI 앱은 계정에 저장된 모든 사람의 이름, 출생 연도, 출생지와 각자의 차트를 읽을 수 있습니다. 이를 통해 생년월일과 출생 시각을 알아낼 수 있습니다.
- 이메일, 비밀번호, 결제 정보, 채팅은 볼 수 없으며, 어떤 것도 변경, 삭제하거나 구매할 수 없습니다.
- 앱이 읽은 내용은 해당 AI 앱을 운영하는 회사로 전달되며 그 회사의 개인정보 처리방침이 적용됩니다.
- 앱 연결을 해제하려면 [내 계정 페이지](https://auth.myoracular.com/v1/profile)를 열고 **Connected AI apps**를 찾으세요.

전체 [개인정보 처리방침](https://vyomastro.com/privacy/)과 [이용약관](https://vyomastro.com/terms/)을 읽어 보세요.

AI는 실수할 수 있으니, 어떤 배치와 기간을 사용했는지 물어보세요. 점성술은 성찰을 위한 것이며, 의학, 법률, 금융 자문이 아닙니다.

## 도움말

[설정 가이드](https://vyomastro.com/connect/) · [지원](https://vyomastro.com/support/) · [info@myoracular.com](mailto:info@myoracular.com)

이 저장소에는 안내서만 있습니다. 서버는 [Oracular](https://myoracular.com/)가 운영하며, 서버 코드는 공개되어 있지 않습니다.
