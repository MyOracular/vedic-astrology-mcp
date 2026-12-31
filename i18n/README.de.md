<p align="center"><img src="../media/icon.png" alt="Vyom" width="96"></p>

# MCP für vedische Astrologie

[English](../README.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [ગુજરાતી](README.gu.md) · [اردو](README.ur.md) · [العربية](README.ar.md) · [Español](README.es.md) · [Português](README.pt.md) · [Français](README.fr.md) · [Italiano](README.it.md) · Deutsch · [Русский](README.ru.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [简体中文](README.zh.md) · [繁體中文](README.zh-tw.md)

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-myoracular-vedic-astrology-mcp-1c4cbd1a/badge.svg)](https://www.tensorblock.co/mcp/servers/github-myoracular-vedic-astrology-mcp-1c4cbd1a)

Nutze dein echtes vedisches Geburtshoroskop in Claude, ChatGPT, Gemini oder jedem KI-Agenten, der MCP unterstützt. [Vyom](https://vyomastro.com/) übernimmt die Berechnungen, und deine KI schreibt die Deutung.

```
https://mcp.myoracular.com/mcp
```

**Du brauchst** ein Vyom-Konto mit mindestens einem gespeicherten Geburtshoroskop und einen kostenpflichtigen Tarif (6 Monate, 1 Jahr oder Unlimited). [Hol dir die App](https://vyomastro.com/download/). Ohne Tarif kannst du dich trotzdem verbinden, aber deine KI bekommt keine Horoskopdaten.

![Eine Tagesdeutung in ChatGPT auf Basis eines Vyom-Horoskops](../media/daily-reading.gif)

Die Personen in diesen Aufnahmen sind erfunden. [Sieh dir alle Beispiele in einem Video an](https://vyomastro.com/assets/vyom-mcp-demo.mp4) (95 Sekunden).

## Einrichtung

### Claude

Jeder Tarif. Der Free-Tarif erlaubt einen eigenen Connector. Bei Team und Enterprise muss ihn zuerst ein Inhaber (Owner) hinzufügen.

1. Öffne auf claude.ai oder in der Desktop-App **Customize** und dann **Connectors**.
2. Wähle **Add**, dann **Add custom connector**, und füge die Adresse von oben ein.
3. Wähle **Connect**, melde dich mit deinem Vyom-Konto an und drücke **Allow**.

### ChatGPT

Business-, Enterprise- und Edu-Arbeitsbereiche, im Web. Andere Tarife können noch keinen Connector per Adresse hinzufügen.

1. Ein Admin oder Inhaber des Arbeitsbereichs öffnet **Plugins** und wählt die Plus-Schaltfläche.
2. Er fügt einen eigenen MCP-Server hinzu, setzt die Adresse von oben ein und veröffentlicht ihn im Arbeitsbereich.
3. Danach verbindet ihn jede Person selbst, meldet sich mit dem eigenen Vyom-Konto an und drückt **Allow**.

### Gemini

Erwachsene in den USA mit einem privaten Google-Konto, auf Englisch und mit aktiviertem Aktivitätsverlauf. Google bietet die Funktion möglicherweise nicht in jedem Konto an.

1. Öffne auf gemini.google.com **Settings** und dann **Connected Apps**.
2. Wähle unter Custom apps **Add a custom app** und füge die Adresse von oben ein.
3. Melde dich mit deinem Vyom-Konto an und drücke **Allow**.

### Claude Code

```bash
claude mcp add --transport http vyom https://mcp.myoracular.com/mcp
```

Führe dann `/mcp` aus, um dich anzumelden.

### Andere Agenten

Füge einen Remote-MCP-Server (Streamable HTTP) mit der Adresse von oben hinzu und wähle OAuth, falls danach gefragt wird. Der Agent muss einmal einen Browser für die Anmeldung öffnen können. Er bleibt verbunden, solange er mindestens einmal alle 30 Tage genutzt wird.

Diese Schritte wurden im Dezember 2026 geprüft. KI-Apps ändern ihre Menüs oft.

## Beispiele

**Dasha-Zeitleiste**

> Erstelle mit Vyom eine Tabelle meiner Dasha-Perioden für die nächsten zwei Jahre

![Eine Tabelle der Dasha-Perioden](../media/dasha-table.gif)

**Yogas in deinem Horoskop**

> Welche Yogas sind in meinem Vyom-Horoskop, und warum entsteht jedes davon?

![Yogas und wie sie entstehen](../media/yogas.gif)

**Einen guten Tag wählen**

> Finde mit Vyom die besten Tage im nächsten Monat, um in Mumbai einen Mietvertrag zu unterschreiben, und die besten Stunden am besten Tag

![Gute Tage und Stunden in Mumbai](../media/good-days.gif)

**Rahu Kaal in jeder Stadt**

> Wann ist laut Vyom heute Rahu Kaal in Toronto?

![Rahu Kaal in Toronto](../media/rahu-kaal.gif)

**Weitere Ideen zum Ausprobieren**

- Lies mit Vyom meinen Tag: das heutige Panchang, meine laufende Dasha und die Transite, die mein Horoskop berühren. Fasse dich in fünf Sätzen und sag, worauf jeder Punkt beruht.
- Was spricht laut meinem Vyom-Horoskop für einen Berufswechsel und was dagegen? Nenne die Stellungen und Perioden, die du verwendet hast.
- Wer von den in meinem Vyom-Konto gespeicherten Personen hat in den nächsten sechs Monaten einen Dasha-Wechsel? Nenne die Daten.
- Liste die Feste und Ekadashi-Fastentage der nächsten zwei Monate aus Vyom für Toronto auf, als Liste, die ich in meinen Kalender einfügen kann.
- Bring mir Schritt für Schritt anhand meines eigenen Vyom-Horoskops bei, die Häuserherrscher zu deuten. Stell mir nach jedem Schritt eine Frage.

## Werkzeuge

Alle 14 Werkzeuge lesen nur. Die Berechnungen nutzen den siderischen Tierkreis, das Lahiri-Ayanamsa und Swiss Ephemeris.

| Werkzeug | Was es liefert |
|---|---|
| `list_profiles` | Die in deinem Konto gespeicherten Personen |
| `get_today` | Laufende Dasha, kommende Perioden sowie heutiges Tithi, Nakshatra und Sonnenaufgang |
| `get_transits` | Wo die neun Grahas an einem Datum stehen, gezählt von deinem Lagna und Mond |
| `get_chart` | Geburtshoroskop und Divisionshoroskope von D1 bis D144 |
| `get_dasha` | Vimshottari-Dasha-Perioden für jedes Datum oder jeden Zeitraum |
| `get_yogas_doshas` | Yogas und Doshas im Horoskop und die Regel hinter einem Yoga |
| `get_strength` | Shadbala und Sarvashtakavarga |
| `get_sade_sati` | Sade Sati und Dhaiya, mit Daten |
| `get_planet_ingresses` | Wann Saturn, Jupiter, Rahu, Ketu oder Mars das Zeichen wechseln |
| `get_panchang` | Tithi, Nakshatra, Yoga, Karana, Sonnenauf- und -untergang für einen Ort |
| `get_time_slots` | Choghadiya, Rahu Kaal, Abhijit, Hora und andere Zeitfenster |
| `find_good_days` | Die besten Tage eines Zeitraums für eine Tätigkeit, mit Begründung |
| `get_festivals` | Feste und Fastentage für einen Ort |
| `search_chart` | Durchsucht die vollständige Horoskopbeschreibung nach einem Thema |

## Limits

Bis zu 60 Abfragen pro Tag in den Tarifen für 6 Monate und 1 Jahr und 150 bei Unlimited, mit einer Pause, wenn viele auf einmal kommen. Es werden keine Credits verbraucht. Eine Morgendeutung nutzt etwa drei.

## Datenschutz

- Die KI-App kann Name, Geburtsjahr und Geburtsort aller in deinem Konto gespeicherten Personen lesen sowie deren Horoskope. Daraus lassen sich Geburtsdatum und Geburtszeit ableiten.
- Sie kann weder deine E-Mail-Adresse noch dein Passwort, deine Zahlungen oder deine Chats sehen, und sie kann nichts ändern, löschen oder kaufen.
- Was sie liest, geht an das Unternehmen hinter dieser KI-App und unterliegt dessen Datenschutzerklärung.
- Um eine App zu trennen, öffne [deine Kontoseite](https://auth.myoracular.com/v1/profile) und suche **Connected AI apps**.

Lies die vollständige [Datenschutzerklärung](https://vyomastro.com/privacy/) und die [Nutzungsbedingungen](https://vyomastro.com/terms/).

KI kann Fehler machen, also frag nach, welche Stellungen und Perioden sie verwendet hat. Astrologie dient der Reflexion und ist keine medizinische, rechtliche oder finanzielle Beratung.

## Hilfe

[Einrichtungsanleitung](https://vyomastro.com/connect/) · [Support](https://vyomastro.com/support/) · [info@myoracular.com](mailto:info@myoracular.com)

Dieses Repository enthält nur die Anleitung. Der Server wird von [Oracular](https://myoracular.com/) betrieben, und sein Code ist nicht öffentlich.
