<p align="center"><img src="../media/icon.png" alt="Vyom" width="96"></p>

# MCP di astrologia vedica

[English](../README.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [ગુજરાતી](README.gu.md) · [اردو](README.ur.md) · [العربية](README.ar.md) · [Español](README.es.md) · [Português](README.pt.md) · [Français](README.fr.md) · Italiano · [Deutsch](README.de.md) · [Русский](README.ru.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [简体中文](README.zh.md) · [繁體中文](README.zh-tw.md)

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-myoracular-vedic-astrology-mcp-1c4cbd1a/badge.svg)](https://www.tensorblock.co/mcp/servers/github-myoracular-vedic-astrology-mcp-1c4cbd1a)

Usa il tuo vero tema natale vedico in Claude, ChatGPT, Gemini o qualsiasi agente di IA compatibile con MCP. [Vyom](https://vyomastro.com/) fa i calcoli e la tua IA scrive l’interpretazione.

```
https://mcp.myoracular.com/mcp
```

**Ti servono** un account Vyom con almeno un tema natale salvato e un piano a pagamento (6 mesi, 1 anno o Unlimited). [Scarica l’app](https://vyomastro.com/download/). Senza un piano puoi comunque collegarti, ma la tua IA non riceve i dati del tema.

![Una lettura quotidiana in ChatGPT, basata su un tema di Vyom](../media/daily-reading.gif)

Le persone in queste registrazioni sono inventate. [Guarda tutti gli esempi in un unico video](https://vyomastro.com/assets/vyom-mcp-demo.mp4) (95 secondi).

## Configurazione

### Claude

Tutti i piani. Il piano Free consente un solo connettore personalizzato. In Team ed Enterprise deve prima aggiungerlo un proprietario (owner).

1. Su claude.ai o nell’app desktop, apri **Customize**, poi **Connectors**.
2. Scegli **Add**, poi **Add custom connector**, e incolla l’indirizzo qui sopra.
3. Scegli **Connect**, accedi con il tuo account Vyom e premi **Allow**.

### ChatGPT

Workspace Business, Enterprise ed Edu, sul web. Gli altri piani non possono ancora aggiungerne uno tramite indirizzo.

1. Un amministratore o proprietario del workspace apre **Plugins** e sceglie il pulsante più.
2. Aggiunge un server MCP personalizzato, incolla l’indirizzo qui sopra e lo pubblica nel workspace.
3. Poi ogni persona lo collega, accede con il proprio account Vyom e preme **Allow**.

### Gemini

Adulti negli Stati Uniti con un Account Google personale, in inglese e con la cronologia delle attività attiva. Google potrebbe non offrirlo su tutti gli account.

1. Su gemini.google.com, apri **Settings**, poi **Connected Apps**.
2. In Custom apps scegli **Add a custom app** e incolla l’indirizzo qui sopra.
3. Accedi con il tuo account Vyom e premi **Allow**.

### Claude Code

```bash
claude mcp add --transport http vyom https://mcp.myoracular.com/mcp
```

Poi esegui `/mcp` per accedere.

### Altri agenti

Aggiungi un server MCP remoto (Streamable HTTP) con l’indirizzo qui sopra e scegli OAuth se richiesto. L’agente deve poter aprire un browser una volta per l’accesso. Resta collegato finché viene usato almeno una volta ogni 30 giorni.

Questi passaggi sono stati verificati a dicembre 2026. Le app di IA cambiano spesso i loro menu.

## Esempi

**Linea del tempo delle dasha**

> Crea una tabella dei miei periodi di dasha per i prossimi due anni con Vyom

![Una tabella dei periodi di dasha](../media/dasha-table.gif)

**Gli yoga del tuo tema**

> Quali yoga ci sono nel mio tema di Vyom, e perché si forma ciascuno?

![Gli yoga e come si formano](../media/yogas.gif)

**Scegliere un buon giorno**

> Usa Vyom per trovare i giorni migliori del mese prossimo per firmare un contratto d’affitto a Mumbai, e le ore migliori del giorno migliore

![Giorni e ore favorevoli a Mumbai](../media/good-days.gif)

**Rahu Kaal in qualsiasi città**

> Quando è il Rahu Kaal a Toronto oggi, secondo Vyom?

![Rahu Kaal a Toronto](../media/rahu-kaal.gif)

**Altre idee da provare**

- Usa Vyom per leggere la mia giornata: il Panchang di oggi, la mia dasha in corso e i transiti che toccano il mio tema. Resta entro cinque frasi e di’ su cosa si basa ogni punto.
- In base al mio tema di Vyom, cosa sostiene un cambio di carriera e cosa vi si oppone? Elenca le posizioni e i periodi che hai usato.
- Tra le persone salvate nel mio account Vyom, chi ha un cambio di dasha nei prossimi sei mesi? Indica le date.
- Elenca le festività e i digiuni di Ekadashi dei prossimi due mesi in Vyom per Toronto, in un elenco che posso incollare nel mio calendario.
- Insegnami a leggere i signori delle case, un passo alla volta, usando il mio tema di Vyom. Fammi una domanda dopo ogni passo.

## Strumenti

Tutti i 14 strumenti sono in sola lettura. I calcoli usano lo zodiaco siderale, l’ayanamsa Lahiri e Swiss Ephemeris.

| Strumento | Cosa fornisce |
|---|---|
| `list_profiles` | Le persone salvate nel tuo account |
| `get_today` | La dasha in corso, i periodi successivi e il tithi, il nakshatra e l’alba di oggi |
| `get_transits` | Dove si trovano i nove graha in una data, contati dal tuo lagna e dalla tua Luna |
| `get_chart` | Il tema natale e le carte divisionali da D1 a D144 |
| `get_dasha` | I periodi della dasha Vimshottari per qualsiasi data o intervallo |
| `get_yogas_doshas` | Yoga e dosha del tema, e la regola alla base di uno yoga |
| `get_strength` | Shadbala e Sarvashtakavarga |
| `get_sade_sati` | Sade Sati e Dhaiya, con le date |
| `get_planet_ingresses` | Quando Saturno, Giove, Rahu, Ketu o Marte cambiano segno |
| `get_panchang` | Tithi, nakshatra, yoga, karana, alba e tramonto per un luogo |
| `get_time_slots` | Choghadiya, Rahu Kaal, Abhijit, hora e altre finestre orarie |
| `find_good_days` | I giorni migliori di un intervallo per un’attività, con le motivazioni |
| `get_festivals` | Festività e digiuni per un luogo |
| `search_chart` | Cerca un argomento nella descrizione completa del tema |

## Limiti

Fino a 60 consultazioni al giorno con i piani da 6 mesi e da 1 anno, e 150 con Unlimited, con una pausa se ne arrivano molte insieme. Non usa crediti. Una lettura del mattino ne usa circa tre.

## Privacy

- L’app di IA può leggere il nome, l’anno di nascita e il luogo di nascita di tutte le persone salvate nel tuo account, e i loro temi. Da questi si possono ricavare data e ora di nascita.
- Non può vedere la tua email, la password, i pagamenti o le chat, e non può modificare, eliminare né acquistare nulla.
- Ciò che legge arriva all’azienda che gestisce quell’app di IA ed è soggetto all’informativa sulla privacy di quell’azienda.
- Per scollegare un’app, apri [la pagina del tuo account](https://auth.myoracular.com/v1/profile) e trova **Connected AI apps**.

Leggi l’[informativa sulla privacy](https://vyomastro.com/privacy/) e i [termini](https://vyomastro.com/terms/) completi.

L’IA può sbagliare, quindi chiedile quali posizioni e periodi ha usato. L’astrologia serve per riflettere, non è una consulenza medica, legale o finanziaria.

## Aiuto

[Guida alla configurazione](https://vyomastro.com/connect/) · [Assistenza](https://vyomastro.com/support/) · [info@myoracular.com](mailto:info@myoracular.com)

Questo repository contiene solo la guida. Il server è ospitato da [Oracular](https://myoracular.com/) e il suo codice non è pubblico.
