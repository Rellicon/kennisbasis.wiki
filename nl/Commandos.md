# Commando's

[English](Commands) | **Nederlands**

| Commando | Wanneer | Wat het doet |
|---|---|---|
| `/kennis-intro` | Een keer, bij de start | Legt uit hoe het werkt, vraagt waar de vault komt, wie je bent en hoe je je werk indeelt, en richt alles in |
| `/catchup` | Begin van een gesprek | Leest de vault en vertelt in een paar regels waar je was en wat de volgende stap is |
| `/save-context` | Eind van een gesprek | Schrijft op wat er veranderde, wat er besloten is en wat de volgende stap is |
| `/vault` | Vanzelf, als de assistent in de vault werkt | De regels voor het notitieboek: waar wat hoort, hoe notities eruitzien, opruimen, de wekelijkse controle |
| `/kennis-tooling` | Bij de installatie, of als iets mist | Helpt Python installeren, en Node.js als je dat nodig hebt |

Hoe je ze aanroept verschilt per programma:

| Programma | Zo typ je het |
|---|---|
| Claude, als plugin | `/kennisbasis:catchup` |
| Claude, via install.md | `/catchup` |
| Codex | `$catchup` |
| ChatGPT desktop | Kies de plugin en noem de naam: "catchup" |

Je kunt ook gewoon de naam zeggen: "catchup", "save-context".

De eerste tien keer herinnert de assistent je af en toe aan `/catchup` en `/save-context`. Daarna is het een gewoonte en houdt het op.

## De wekelijkse controle

Een notitieboek raakt rommelig als niemand het bijhoudt. Tijdens de intro zet de assistent een controle klaar die elke week vanzelf draait, ook als je AI-programma niet openstaat. Die werkt de lijsten in je overzichtsnotities en de tabellen met definities en personen bij, repareert links en schrijft een kort rapport in `_Onderhoud/laatste-controle.md`. Wat het niet zelf mag oplossen, noemt `/catchup` bij je volgende gesprek.

Op de Mac gebeurt dat met de ingebouwde planner (launchd), op Windows met Taakplanner, op Linux met cron.
