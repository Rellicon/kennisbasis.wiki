# Wat heb je nodig

[English](What-you-need) | **Nederlands**

**Een AI-programma dat bij de bestanden op je computer kan.** De vault is een map op je eigen computer. De gewone chat in je browser (claude.ai, chatgpt.com, gemini.google.com, chat.mistral.ai) draait in de cloud en kan daar niet bij.

| Je gebruikt | Programma | Waar te vinden | Abonnement |
|---|---|---|---|
| Claude | Claude Code | In de Claude-app voor Mac of Windows (tabblad Code), of los: claude.com/claude-code | Claude Pro of hoger |
| ChatGPT | Codex of de ChatGPT-desktopapp | De Codex-app of het terminalprogramma: developers.openai.com/codex | ChatGPT Plus of hoger |
| Gemini | Gemini CLI | geminicli.com | Gratis met een Google-account, ruimer met een abonnement |
| Mistral | Mistral Vibe | docs.mistral.ai/mistral-vibe | Mistral-account |

Getest met Claude Code. Codex, ChatGPT desktop, Gemini CLI en Mistral Vibe zijn nog niet getest.

## Wat elk programma ondersteunt

| Omgeving | Ondersteuning in dit pakket |
|---|---|
| Claude Code | Claude-plugin en installatie als losse skills |
| Codex lokaal (desktop of CLI) | Pluginmanifest en installatie als losse skills |
| ChatGPT desktop met lokale uitvoering | Pluginpakket met begeleide setup; bestandstoegang vereist |
| ChatGPT web, mobiel of cloud | Geen toegang tot de lokale vault; deze versie is gemarkeerd als Desktop only |
| Gemini CLI en Mistral Vibe | Handmatige installatie; gebruik de eigen documentatie |

De OpenAI-verpakking volgt de [pluginstructuur](https://developers.openai.com/plugins/build/plugins) en de [Desktop-only-instelling](https://developers.openai.com/plugins/deploy/desktop-only). Het pakket bevat geen MCP-server.

## Daarnaast

- **Python** voor de wekelijkse controle. Node.js en npx zijn optioneel, alleen voor andere uitbreidingen die ze nodig hebben. Heb je ze niet, dan helpt `/kennis-tooling` je ze te installeren. Je hoeft daar niets van te weten.
- **Optioneel: Obsidian** (gratis, obsidian.md). Daarmee bekijk je de vault als een doorklikbaar notitieboek. Zonder Obsidian werkt alles ook.

Verder: [Installeren](Installeren).
