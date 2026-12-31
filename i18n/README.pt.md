<p align="center"><img src="../media/icon.png" alt="Vyom" width="96"></p>

# MCP de Astrologia Védica

[English](../README.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [ગુજરાતી](README.gu.md) · [اردو](README.ur.md) · [العربية](README.ar.md) · [Español](README.es.md) · Português · [Français](README.fr.md) · [Italiano](README.it.md) · [Deutsch](README.de.md) · [Русский](README.ru.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [简体中文](README.zh.md) · [繁體中文](README.zh-tw.md)

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-myoracular-vedic-astrology-mcp-1c4cbd1a/badge.svg)](https://www.tensorblock.co/mcp/servers/github-myoracular-vedic-astrology-mcp-1c4cbd1a)

Use o seu mapa astral védico de verdade no Claude, no ChatGPT, no Gemini ou em qualquer agente de IA compatível com MCP. O [Vyom](https://vyomastro.com/) faz os cálculos, e a sua IA escreve a leitura.

```
https://mcp.myoracular.com/mcp
```

**Você precisa** de uma conta no Vyom com pelo menos um mapa natal salvo e de um plano pago (6 meses, 1 ano ou Unlimited). [Baixe o app](https://vyomastro.com/download/). Sem um plano, você ainda consegue conectar, mas a sua IA não recebe os dados do mapa.

![Uma leitura diária no ChatGPT, baseada em um mapa do Vyom](../media/daily-reading.gif)

As pessoas nestas gravações são inventadas. [Veja todos os exemplos em um só vídeo](https://vyomastro.com/assets/vyom-mcp-demo.mp4) (95 segundos).

## Configuração

### Claude

Todos os planos. O plano Free permite um conector personalizado. Nos planos Team e Enterprise, um proprietário (owner) precisa adicioná-lo primeiro.

1. No claude.ai ou no app para computador, abra **Customize** e depois **Connectors**.
2. Escolha **Add**, depois **Add custom connector**, e cole o endereço acima.
3. Escolha **Connect**, entre com a sua conta do Vyom e pressione **Allow**.

### ChatGPT

Workspaces Business, Enterprise e Edu, na web. Os outros planos ainda não podem adicionar um conector pelo endereço.

1. Um administrador ou proprietário do workspace abre **Plugins** e escolhe o botão de mais.
2. Ele adiciona um servidor MCP personalizado, cola o endereço acima e o publica no workspace.
3. Depois, cada pessoa o conecta, entra com a própria conta do Vyom e pressiona **Allow**.

### Gemini

Adultos nos EUA com uma Conta Google pessoal, em inglês e com o histórico de atividades ativado. O Google pode não oferecer o recurso em todas as contas.

1. No gemini.google.com, abra **Settings** e depois **Connected Apps**.
2. Em Custom apps, escolha **Add a custom app** e cole o endereço acima.
3. Entre com a sua conta do Vyom e pressione **Allow**.

### Claude Code

```bash
claude mcp add --transport http vyom https://mcp.myoracular.com/mcp
```

Depois execute `/mcp` para entrar na conta.

### Outros agentes

Adicione um servidor MCP remoto (Streamable HTTP) com o endereço acima e escolha OAuth, se for perguntado. O agente precisa conseguir abrir um navegador uma vez para o login. Ele continua conectado desde que seja usado pelo menos uma vez a cada 30 dias.

Estes passos foram conferidos em dezembro de 2026. Os apps de IA mudam os menus com frequência.

## Exemplos

**Linha do tempo das dashas**

> Faça uma tabela dos meus períodos de dasha para os próximos dois anos com o Vyom

![Uma tabela de períodos de dasha](../media/dasha-table.gif)

**Yogas no seu mapa**

> Quais yogas existem no meu mapa do Vyom e por que cada um se forma?

![Yogas e como se formam](../media/yogas.gif)

**Escolher um bom dia**

> Use o Vyom para encontrar os melhores dias do mês que vem para assinar um contrato de aluguel em Mumbai e as melhores horas do melhor dia

![Bons dias e horários em Mumbai](../media/good-days.gif)

**Rahu Kaal em qualquer cidade**

> Quando é o Rahu Kaal em Toronto hoje, segundo o Vyom?

![Rahu Kaal em Toronto](../media/rahu-kaal.gif)

**Mais ideias para testar**

- Use o Vyom para fazer a leitura do meu dia: o Panchang de hoje, a minha dasha atual e os trânsitos que tocam o meu mapa. Resuma em cinco frases e diga em que cada ponto se baseia.
- Com base no meu mapa do Vyom, o que favorece uma mudança de carreira e o que pesa contra? Liste as posições e os períodos que você usou.
- Das pessoas salvas na minha conta do Vyom, quem terá uma mudança de dasha nos próximos seis meses? Informe as datas.
- Liste os festivais e os jejuns de Ekadashi dos próximos dois meses no Vyom para Toronto, em uma lista que eu possa colar no meu calendário.
- Ensine-me a ler os regentes das casas, um passo de cada vez, usando o meu próprio mapa do Vyom. Faça uma pergunta depois de cada passo.

## Ferramentas

As 14 ferramentas apenas leem. Os cálculos usam o zodíaco sideral, a ayanamsa Lahiri e o Swiss Ephemeris.

| Ferramenta | O que ela fornece |
|---|---|
| `list_profiles` | As pessoas salvas na sua conta |
| `get_today` | A dasha atual, os próximos períodos e o tithi, o nakshatra e o nascer do sol de hoje |
| `get_transits` | Onde estão os nove grahas em uma data, contados a partir do seu lagna e da sua Lua |
| `get_chart` | O mapa natal e os mapas divisionais de D1 a D144 |
| `get_dasha` | Períodos da dasha Vimshottari para qualquer data ou intervalo |
| `get_yogas_doshas` | Yogas e doshas do mapa, e a regra por trás de um yoga |
| `get_strength` | Shadbala e Sarvashtakavarga |
| `get_sade_sati` | Sade Sati e Dhaiya, com datas |
| `get_planet_ingresses` | Quando Saturno, Júpiter, Rahu, Ketu ou Marte mudam de signo |
| `get_panchang` | Tithi, nakshatra, yoga, karana, nascer e pôr do sol de um lugar |
| `get_time_slots` | Choghadiya, Rahu Kaal, Abhijit, hora e outras janelas de tempo |
| `find_good_days` | Os melhores dias de um intervalo para uma atividade, com os motivos |
| `get_festivals` | Festivais e jejuns de um lugar |
| `search_chart` | Busca um tema na descrição completa do mapa |

## Limites

Até 60 consultas por dia nos planos de 6 meses e de 1 ano, e 150 no Unlimited, com uma pausa se muitas chegarem de uma vez. Não usa créditos. Uma leitura matinal usa cerca de três.

## Privacidade

- O app de IA pode ler o nome, o ano de nascimento e o local de nascimento de todas as pessoas salvas na sua conta, além dos mapas delas. A partir deles é possível deduzir a data e a hora de nascimento.
- Ele não pode ver o seu e-mail, a sua senha, os seus pagamentos nem as suas conversas, e não pode alterar, excluir nem comprar nada.
- O que ele lê vai para a empresa responsável por esse app de IA e fica sujeito à política de privacidade dessa empresa.
- Para desconectar um app, abra [a página da sua conta](https://auth.myoracular.com/v1/profile) e encontre **Connected AI apps**.

Leia a [política de privacidade](https://vyomastro.com/privacy/) e os [termos](https://vyomastro.com/terms/) completos.

A IA pode cometer erros, então pergunte quais posições e períodos ela usou. A astrologia serve para reflexão; não é aconselhamento médico, jurídico ou financeiro.

## Ajuda

[Guia de configuração](https://vyomastro.com/connect/) · [Suporte](https://vyomastro.com/support/) · [info@myoracular.com](mailto:info@myoracular.com)

Este repositório contém apenas o guia. O servidor é hospedado pela [Oracular](https://myoracular.com/), e o código dele não é público.
