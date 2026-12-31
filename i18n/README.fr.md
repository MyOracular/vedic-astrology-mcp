<p align="center"><img src="../media/icon.png" alt="Vyom" width="96"></p>

# MCP d’astrologie védique

[English](../README.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [ગુજરાતી](README.gu.md) · [اردو](README.ur.md) · [العربية](README.ar.md) · [Español](README.es.md) · [Português](README.pt.md) · Français · [Italiano](README.it.md) · [Deutsch](README.de.md) · [Русский](README.ru.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [简体中文](README.zh.md) · [繁體中文](README.zh-tw.md)

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-myoracular-vedic-astrology-mcp-1c4cbd1a/badge.svg)](https://www.tensorblock.co/mcp/servers/github-myoracular-vedic-astrology-mcp-1c4cbd1a)

Utilisez votre vrai thème natal védique dans Claude, ChatGPT, Gemini ou tout agent d’IA compatible avec MCP. [Vyom](https://vyomastro.com/) fait les calculs, et votre IA rédige la lecture.

```
https://mcp.myoracular.com/mcp
```

**Il vous faut** un compte Vyom avec au moins un thème natal enregistré et une formule payante (6 mois, 1 an ou Unlimited). [Téléchargez l’app](https://vyomastro.com/download/). Sans formule, vous pouvez quand même vous connecter, mais votre IA ne reçoit aucune donnée de thème.

![Une lecture du jour dans ChatGPT, à partir d’un thème Vyom](../media/daily-reading.gif)

Les personnes de ces enregistrements sont fictives. [Regardez tous les exemples dans une seule vidéo](https://vyomastro.com/assets/vyom-mcp-demo.mp4) (95 secondes).

## Configuration

### Claude

Toutes les formules. La formule Free autorise un seul connecteur personnalisé. Avec Team et Enterprise, un propriétaire (owner) doit d’abord l’ajouter.

1. Sur claude.ai ou dans l’application de bureau, ouvrez **Customize**, puis **Connectors**.
2. Choisissez **Add**, puis **Add custom connector**, et collez l’adresse ci-dessus.
3. Choisissez **Connect**, connectez-vous avec votre compte Vyom et appuyez sur **Allow**.

### ChatGPT

Espaces de travail Business, Enterprise et Edu, sur le Web. Les autres formules ne peuvent pas encore en ajouter un à partir d’une adresse.

1. Un administrateur ou le propriétaire de l’espace de travail ouvre **Plugins** et choisit le bouton plus.
2. Il ajoute un serveur MCP personnalisé, colle l’adresse ci-dessus et le publie dans l’espace de travail.
3. Chaque personne le connecte ensuite, se connecte avec son propre compte Vyom et appuie sur **Allow**.

### Gemini

Adultes aux États-Unis avec un compte Google personnel, en anglais, avec l’historique d’activité activé. Google ne le propose pas forcément sur tous les comptes.

1. Sur gemini.google.com, ouvrez **Settings**, puis **Connected Apps**.
2. Sous Custom apps, choisissez **Add a custom app** et collez l’adresse ci-dessus.
3. Connectez-vous avec votre compte Vyom et appuyez sur **Allow**.

### Claude Code

```bash
claude mcp add --transport http vyom https://mcp.myoracular.com/mcp
```

Exécutez ensuite `/mcp` pour vous connecter.

### Autres agents

Ajoutez un serveur MCP distant (Streamable HTTP) avec l’adresse ci-dessus et choisissez OAuth si on vous le demande. L’agent doit pouvoir ouvrir une fois un navigateur pour la connexion. Il reste connecté tant qu’il est utilisé au moins une fois tous les 30 jours.

Ces étapes ont été vérifiées en décembre 2026. Les apps d’IA changent souvent leurs menus.

## Exemples

**Chronologie des dashas**

> Fais-moi un tableau de mes périodes de dasha pour les deux prochaines années avec Vyom

![Un tableau des périodes de dasha](../media/dasha-table.gif)

**Les yogas de votre thème**

> Quels yogas figurent dans mon thème Vyom, et pourquoi chacun se forme-t-il ?

![Les yogas et leur formation](../media/yogas.gif)

**Choisir un bon jour**

> Utilise Vyom pour trouver les meilleurs jours du mois prochain pour signer un bail à Mumbai, et les meilleures heures du meilleur jour

![Bons jours et bonnes heures à Mumbai](../media/good-days.gif)

**Rahu Kaal dans n’importe quelle ville**

> À quelle heure est le Rahu Kaal à Toronto aujourd’hui, d’après Vyom ?

![Rahu Kaal à Toronto](../media/rahu-kaal.gif)

**D’autres idées à essayer**

- Utilise Vyom pour lire ma journée : le Panchang du jour, ma dasha en cours et les transits qui touchent mon thème. Tiens-toi à cinq phrases et dis sur quoi repose chaque point.
- D’après mon thème Vyom, qu’est-ce qui soutient un changement de carrière et qu’est-ce qui plaide contre ? Énumère les positions et les périodes que tu as utilisées.
- Parmi les personnes enregistrées dans mon compte Vyom, qui a un changement de dasha dans les six prochains mois ? Donne les dates.
- Liste les fêtes et les jeûnes d’Ekadashi des deux prochains mois dans Vyom pour Toronto, sous forme de liste que je peux coller dans mon calendrier.
- Apprends-moi à lire les maîtres de maison, une étape à la fois, avec mon propre thème Vyom. Pose-moi une question après chaque étape.

## Outils

Les 14 outils sont tous en lecture seule. Les calculs utilisent le zodiaque sidéral, l’ayanamsa Lahiri et Swiss Ephemeris.

| Outil | Ce qu’il fournit |
|---|---|
| `list_profiles` | Les personnes enregistrées dans votre compte |
| `get_today` | La dasha en cours, les périodes à venir, et le tithi, le nakshatra et le lever du soleil du jour |
| `get_transits` | La position des neuf grahas à une date, comptée depuis votre lagna et votre Lune |
| `get_chart` | Le thème natal et les thèmes divisionnaires de D1 à D144 |
| `get_dasha` | Les périodes de la dasha Vimshottari pour toute date ou plage de dates |
| `get_yogas_doshas` | Les yogas et doshas du thème, et la règle qui définit un yoga |
| `get_strength` | Shadbala et Sarvashtakavarga |
| `get_sade_sati` | Sade Sati et Dhaiya, avec les dates |
| `get_planet_ingresses` | Quand Saturne, Jupiter, Rahu, Ketu ou Mars changent de signe |
| `get_panchang` | Tithi, nakshatra, yoga, karana, lever et coucher du soleil pour un lieu |
| `get_time_slots` | Choghadiya, Rahu Kaal, Abhijit, hora et autres plages horaires |
| `find_good_days` | Les meilleurs jours d’une période pour une activité, avec les raisons |
| `get_festivals` | Fêtes et jeûnes pour un lieu |
| `search_chart` | Recherche un sujet dans le descriptif complet du thème |

## Limites

Jusqu’à 60 consultations par jour avec les formules de 6 mois et d’1 an, et 150 avec Unlimited, avec une pause si beaucoup arrivent en même temps. Aucun crédit n’est consommé. Une lecture du matin en utilise environ trois.

## Confidentialité

- L’app d’IA peut lire le nom, l’année de naissance et le lieu de naissance de toutes les personnes enregistrées dans votre compte, ainsi que leurs thèmes. La date et l’heure de naissance peuvent en être déduites.
- Elle ne peut voir ni votre e-mail, ni votre mot de passe, ni vos paiements, ni vos conversations, et elle ne peut rien modifier, supprimer ni acheter.
- Ce qu’elle lit est transmis à l’entreprise qui édite cette app d’IA et relève de la politique de confidentialité de cette entreprise.
- Pour déconnecter une app, ouvrez [la page de votre compte](https://auth.myoracular.com/v1/profile) et trouvez **Connected AI apps**.

Lisez la [politique de confidentialité](https://vyomastro.com/privacy/) et les [conditions](https://vyomastro.com/terms/) complètes.

L’IA peut se tromper : demandez-lui quelles positions et périodes elle a utilisées. L’astrologie sert à la réflexion ; ce n’est pas un conseil médical, juridique ou financier.

## Aide

[Guide de configuration](https://vyomastro.com/connect/) · [Assistance](https://vyomastro.com/support/) · [info@myoracular.com](mailto:info@myoracular.com)

Ce dépôt ne contient que le guide. Le serveur est hébergé par [Oracular](https://myoracular.com/), et son code n’est pas public.
