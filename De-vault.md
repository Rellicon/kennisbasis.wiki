# De vault

```
Kennis/
  README.md               de ingang
  Over mij/Over mij.md    wie je bent en hoe je wilt dat je assistent werkt
  Projecten/<Project>/    per project de stand, besluiten en kennis
  Kennis/                 losse kennis: begrippen, personen, werkwijzen
  Sessies/                per opgeslagen gesprek een korte notitie
  _Prullenbak/            wat weg mag; de assistent gooit nooit iets echt weg
  _Onderhoud/             rapport van de wekelijkse controle
```

## Het instructiebestand

Daarnaast zet `/kennis-intro` een kort blok in het instructiebestand van je programma: het bestand dat het aan het begin van elk gesprek leest. Daarin staan het pad naar je vault, een paar regels en de wegwijzers naar je lopende projecten. Er wordt eerst een kopie van je bestaande bestand gemaakt.

| Programma | Instructiebestand |
|---|---|
| Claude Code | `~/.claude/CLAUDE.md` |
| Codex | `~/.codex/AGENTS.md` |
| Gemini CLI | `~/.gemini/GEMINI.md` |
| ChatGPT desktop | `~/.kennisbasis/chatgpt.md`, dat de skills zelf lezen |

Waar alles staat, onthoudt de kennisbasis in `~/.kennisbasis/instellingen.txt`. Gebruik je meer programma's, dan staat elk programma daar met zijn eigen instructiebestand, en delen ze dezelfde vault.
