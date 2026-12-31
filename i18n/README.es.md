<p align="center"><img src="../media/icon.png" alt="Vyom" width="96"></p>

# MCP de astrología védica

[English](../README.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [ગુજરાતી](README.gu.md) · [اردو](README.ur.md) · [العربية](README.ar.md) · Español · [Português](README.pt.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Deutsch](README.de.md) · [Русский](README.ru.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [简体中文](README.zh.md) · [繁體中文](README.zh-tw.md)

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-myoracular-vedic-astrology-mcp-1c4cbd1a/badge.svg)](https://www.tensorblock.co/mcp/servers/github-myoracular-vedic-astrology-mcp-1c4cbd1a)

Usa tu carta natal védica real en Claude, ChatGPT, Gemini o cualquier agente de IA compatible con MCP. [Vyom](https://vyomastro.com/) hace los cálculos y tu IA escribe la lectura.

```
https://mcp.myoracular.com/mcp
```

**Necesitas** una cuenta de Vyom con al menos una carta natal guardada y un plan de pago (6 meses, 1 año o Unlimited). [Descarga la app](https://vyomastro.com/download/). Sin un plan puedes conectarte igualmente, pero tu IA no recibe datos de la carta.

![Una lectura diaria en ChatGPT, basada en una carta de Vyom](../media/daily-reading.gif)

Las personas que aparecen en estas grabaciones son inventadas. [Mira todos los ejemplos en un solo vídeo](https://vyomastro.com/assets/vyom-mcp-demo.mp4) (95 segundos).

## Configuración

### Claude

Todos los planes. El plan Free admite un conector personalizado. En Team y Enterprise, primero lo añade un propietario (owner).

1. En claude.ai o en la app de escritorio, abre **Customize** y luego **Connectors**.
2. Elige **Add**, después **Add custom connector**, y pega la dirección de arriba.
3. Elige **Connect**, inicia sesión con tu cuenta de Vyom y pulsa **Allow**.

### ChatGPT

Espacios de trabajo Business, Enterprise y Edu, en la web. Los demás planes todavía no pueden añadir uno mediante una dirección.

1. Un administrador o propietario del espacio de trabajo abre **Plugins** y elige el botón con el signo más.
2. Añade un servidor MCP personalizado, pega la dirección de arriba y lo publica en el espacio de trabajo.
3. Después, cada persona lo conecta, inicia sesión con su propia cuenta de Vyom y pulsa **Allow**.

### Gemini

Adultos en Estados Unidos con una cuenta personal de Google, en inglés y con el historial de actividad activado. Puede que Google no lo ofrezca en todas las cuentas.

1. En gemini.google.com, abre **Settings** y luego **Connected Apps**.
2. En Custom apps, elige **Add a custom app** y pega la dirección de arriba.
3. Inicia sesión con tu cuenta de Vyom y pulsa **Allow**.

### Claude Code

```bash
claude mcp add --transport http vyom https://mcp.myoracular.com/mcp
```

Después ejecuta `/mcp` para iniciar sesión.

### Otros agentes

Añade un servidor MCP remoto (Streamable HTTP) con la dirección de arriba y elige OAuth si te lo pide. El agente debe poder abrir un navegador una vez para iniciar sesión. Permanece conectado mientras se use al menos una vez cada 30 días.

Estos pasos se comprobaron en diciembre de 2026. Las apps de IA cambian sus menús a menudo.

## Ejemplos

**Cronología de dashas**

> Haz una tabla con mis periodos de dasha de los próximos dos años a partir de Vyom

![Una tabla de periodos de dasha](../media/dasha-table.gif)

**Yogas de tu carta**

> ¿Qué yogas hay en mi carta de Vyom y por qué se forma cada uno?

![Los yogas y cómo se forman](../media/yogas.gif)

**Elegir un buen día**

> Usa Vyom para encontrar los mejores días del mes que viene para firmar un contrato de alquiler en Mumbai, y las mejores horas del mejor día

![Buenos días y horas en Mumbai](../media/good-days.gif)

**Rahu Kaal en cualquier ciudad**

> ¿Cuándo es hoy el Rahu Kaal en Toronto, según Vyom?

![Rahu Kaal en Toronto](../media/rahu-kaal.gif)

**Más ideas para probar**

- Usa Vyom para leer mi día: el Panchang de hoy, mi dasha en curso y los tránsitos que tocan mi carta. Resúmelo en cinco frases y di en qué se basa cada punto.
- Según mi carta de Vyom, ¿qué apoya un cambio de carrera y qué va en contra? Enumera las posiciones y los periodos que has usado.
- De las personas guardadas en mi cuenta de Vyom, ¿quién tiene un cambio de dasha en los próximos seis meses? Indica las fechas.
- Enumera los festivales y los ayunos de Ekadashi de los próximos dos meses en Vyom para Toronto, en una lista que pueda pegar en mi calendario.
- Enséñame a leer los regentes de las casas, paso a paso, usando mi propia carta de Vyom. Hazme una pregunta después de cada paso.

## Herramientas

Las 14 herramientas solo leen. Los cálculos usan el zodiaco sideral, el ayanamsa Lahiri y Swiss Ephemeris.

| Herramienta | Qué ofrece |
|---|---|
| `list_profiles` | Las personas guardadas en tu cuenta |
| `get_today` | La dasha en curso, los periodos siguientes y el tithi, el nakshatra y el amanecer de hoy |
| `get_transits` | Dónde están los nueve grahas en una fecha, contados desde tu lagna y tu Luna |
| `get_chart` | La carta natal y las cartas divisionales de D1 a D144 |
| `get_dasha` | Periodos de la dasha Vimshottari para cualquier fecha o intervalo |
| `get_yogas_doshas` | Yogas y doshas de la carta, y la regla que hay detrás de un yoga |
| `get_strength` | Shadbala y Sarvashtakavarga |
| `get_sade_sati` | Sade Sati y Dhaiya, con fechas |
| `get_planet_ingresses` | Cuándo cambian de signo Saturno, Júpiter, Rahu, Ketu o Marte |
| `get_panchang` | Tithi, nakshatra, yoga, karana, amanecer y atardecer de un lugar |
| `get_time_slots` | Choghadiya, Rahu Kaal, Abhijit, hora y otras franjas horarias |
| `find_good_days` | Los mejores días de un intervalo para una actividad, con sus razones |
| `get_festivals` | Festivales y ayunos de un lugar |
| `search_chart` | Busca un tema en la descripción completa de la carta |

## Límites

Hasta 60 consultas al día en los planes de 6 meses y 1 año, y 150 en Unlimited, con una pausa si llegan muchas a la vez. No consume créditos. Una lectura matutina usa unas tres.

## Privacidad

- La app de IA puede leer el nombre, el año de nacimiento y el lugar de nacimiento de todas las personas guardadas en tu cuenta, así como sus cartas. A partir de ellas se pueden deducir la fecha y la hora de nacimiento.
- No puede ver tu correo, tu contraseña, tus pagos ni tus chats, y no puede cambiar, borrar ni comprar nada.
- Lo que lee llega a la empresa responsable de esa app de IA y queda sujeto a la política de privacidad de esa empresa.
- Para desconectar una app, abre [la página de tu cuenta](https://auth.myoracular.com/v1/profile) y busca **Connected AI apps**.

Lee la [política de privacidad](https://vyomastro.com/privacy/) y los [términos](https://vyomastro.com/terms/) completos.

La IA puede equivocarse, así que pregúntale qué posiciones y periodos ha usado. La astrología sirve para reflexionar; no es asesoramiento médico, legal ni financiero.

## Ayuda

[Guía de configuración](https://vyomastro.com/connect/) · [Soporte](https://vyomastro.com/support/) · [info@myoracular.com](mailto:info@myoracular.com)

Este repositorio solo contiene la guía. El servidor lo aloja [Oracular](https://myoracular.com/) y su código no es público.
