# Installeren

[English](Installation) | **Nederlands**

Kies je programma:

- [Claude via de Claude-app](#claude-via-de-claude-app) (makkelijkst)
- [Claude Code in de terminal](#claude-code-in-de-terminal)
- [ChatGPT desktop en Codex](#chatgpt-desktop-en-codex)
- [Elk ander programma: via install.md](#elk-ander-programma-via-installmd)

## Claude via de Claude-app

De makkelijkste route. Je hebt Claude Pro of hoger nodig en de Claude-app voor Mac of Windows (claude.com/download).

**Plugin toevoegen.** Dit doe je een keer, in het gewone Claude-venster:

[![Video: de kennisbasis toevoegen in de Claude-app (10 seconden)](https://raw.githubusercontent.com/wiki/Rellicon/kennisbasis/media/install-claude.png)](https://raw.githubusercontent.com/wiki/Rellicon/kennisbasis/media/install-claude.mp4)

*Klik op de afbeelding voor de video van 10 seconden.*

1. Klik linksonder op je naam en kies **Instellingen**.
2. Ga naar **Plug-ins**.
3. Klik rechtsboven op **Voeg toe** en kies **Voeg marketplace toe**.
4. Vul bij URL in: `Rellicon/kennisbasis`. Laat **Automatisch synchroniseren** aan en klik op **Synchroniseer**.
5. Installeer **Kennisbasis** onder "Uit marketplaces die je hebt toegevoegd".

De plugin hoort nu bij je Claude-account. Je kunt dit ook op claude.ai in je browser doen; het resultaat is hetzelfde.

**Beginnen.** Gebruik daarvoor **Claude Code** in de Claude-app:

6. Open **Claude Code** (in de zijbalk, of het tabblad Code) en kies een map om in te werken, bijvoorbeeld je thuismap.
7. Typ `/kennisbasis:kennis-intro` en volg de vragen.

Waarom Claude Code: daar kan Claude bij een map op je computer en bij het instructiebestand dat elk gesprek wordt gelezen. De plugin staat ook in de gewone chat, maar daar draait Claude in de cloud en kan het niet bij je vault. Cowork kan bij mappen die je aanwijst, maar is met de kennisbasis nog niet getest.

Zie je de plugin niet in Claude Code, werk de Claude-app dan bij en start hem opnieuw.

Met **Automatisch synchroniseren** aan krijg je een nieuwe versie vanzelf.

## Claude Code in de terminal

Gebruik je Claude Code in de terminal, typ dan deze twee regels, een voor een:

```
/plugin marketplace add Rellicon/kennisbasis
/plugin install kennisbasis@rellicon
```

Start daarna een nieuw gesprek en typ `/kennisbasis:kennis-intro`.

Als plugin krijgen de commando's `kennisbasis:` ervoor, zoals `/kennisbasis:catchup`.

## ChatGPT desktop en Codex

Het pakket bevat `plugin.json`, `.codex-plugin/plugin.json` en een lokale catalogus in `.agents/plugins/marketplace.json`.

1. Download `kennisbasis-openai-<versie>.zip` bij de [nieuwste release](https://github.com/Rellicon/kennisbasis/releases/latest) en pak hem uit op een vaste plek.
2. Heb je de Codex CLI, voer dan vanuit die uitgepakte map `codex plugin marketplace add .` uit. Je kunt ook deze map als project openen; de catalogus hoort bij de projectmap.
3. Herstart de desktopapp, open de pluginbibliotheek en kies de bron **Rellicon**. Installeer **Kennisbasis**.
4. Start een nieuw lokaal gesprek en vraag: **"Gebruik kennis-intro om mijn kennisbasis in te richten."** Geef toegang tot de gekozen vault-map wanneer de app daarom vraagt.

Lokale catalogi werken niet in elke versie van de app. Lukt het niet, gebruik dan de route via install.md hieronder. Het pakket is nog niet gepubliceerd in de pluginbibliotheek van OpenAI.

In ChatGPT staan de wegwijzers in `~/.kennisbasis/chatgpt.md`. De skills lezen dat bestand zelf; ChatGPT laadt het niet vanzelf. Begin daarom elk gesprek met `catchup` en sluit af met `save-context`.

## Elk ander programma: via install.md

Voor Gemini CLI, Mistral Vibe, of als een plugin niet lukt.

1. Download deze repo (groene knop **Code**, dan **Download ZIP**) en pak hem uit, bijvoorbeeld in Documenten.
2. Open je AI-programma en kies die map als werkmap.
3. Open `install.md`, kopieer alles onder de streep en plak het in je AI-programma.
4. De assistent installeert de skills, helpt met Python, en begint daarna met `/kennis-intro`.

Verder: [Commando's](Commandos).
