# De vault

[English](The-vault) | **Nederlands**

Standaard staat alles in een map Workspace in je thuismap, met twee helften: `Knowledge` voor de kennis en `Drive` voor de bestanden. Ze hebben dezelfde indeling.

```
~/Workspace/
  Knowledge/                              de vault: kennis, gewone tekst
    README.md                             de ingang
    Over mij/Over mij.md                  wie je bent en hoe je wilt dat je assistent werkt
    Klanten/
      Klanten.md
      BakkerijDeGoudenKorst/
        BakkerijDeGoudenKorst.md       wie de klant is, contactpersonen, afspraken
        NieuweWebsite/
          NieuweWebsite.md               stand, besluiten, kennis, sessies
    Projecten/
      Projecten.md
      BoekSchrijven/
        BoekSchrijven.md
    Definities/                           jouw eigen woorden, afkortingen en tikfouten
      Personen/                           wie steeds terugkomt, met rol en projecten
    Kennis/                               hoe iets werkt: een werkwijze, een programma
    Sessies/                              per opgeslagen gesprek een korte notitie
    _Bijlagen/                            afbeeldingen die je in een notitie wilt zien
    _Prullenbak/                          wat weg mag; de assistent gooit nooit iets echt weg
    _Onderhoud/                           rapport van de wekelijkse controle
  Drive/                                  de bestanden
    Klanten/
      BakkerijDeGoudenKorst/
        NieuweWebsite/
          offerte-2026.pdf
          logo.png
    Projecten/
      BoekSchrijven/
    Administratie/
```

- **Klanten** is voor werk voor een ander: `Klanten/<Klant>/<Project>/`. **Projecten** is voor eigen werk en onderwerpen. Je kunt er een van gebruiken of allebei.

## Waarom PascalCase

De mappen van klanten en projecten heten in PascalCase: woorden aan elkaar, elk met een hoofdletter, geen spaties (`BakkerijDeGoudenKorst`). Zonder spaties vul je een naam met de Tab-toets vanzelf aan, in de terminal en in Obsidian, zonder aanhalingstekens. De hoofdletters houden de woorden leesbaar, en de naam breekt niet in links, in cloudmappen of op een ander besturingssysteem. De nette naam met spaties staat als titel in de notitie zelf.

## Definities en personen

Je assistent weet niet wat jij bedoelt met "de PO", hoe een programma op je werk heet of wie "Kim" is. `Definities` is de vertaaltabel tussen jou en je assistent. Per woord een korte notitie: wat je ermee bedoelt, hoe je het ook noemt, hoe je het per ongeluk typt en bij welke projecten het hoort. `Definities/Personen` doet hetzelfde voor de mensen die steeds terugkomen: hun rol, organisatie, bijnamen en projecten.

De wekelijkse controle maakt van die notities twee opzoektabellen. Gebruik je een woord of naam die de assistent niet plaatst, dan kijkt die eerst in de tabellen voor hij het vraagt. Leert hij iets nieuws, dan zet hij het erbij. Zelf doen kan ook: zeg "zet X in de definities" of "zet Kim bij de personen".

Contactgegevens komen er alleen in als je daarom vraagt. Iemand die je een keer tegenkomt, zoals een loodgieter voor een klus, hoort hier niet maar in de notitie van dat project.

Een vault die met een oudere versie is ingericht, krijgt het aanbod een keer van `/catchup`.

## Waarom een aparte Drive

De vault is gewone tekst. Dat houdt hem klein en snel te doorzoeken voor je AI-assistent, en makkelijk te back-uppen. PDF's, Word-bestanden, foto's en exports maken zoeken traag, laten een back-up op GitHub snel vollopen en kan de assistent vanuit een notitie toch niet lezen. Die staan daarom in `Drive`, op dezelfde plek in de indeling als de notitie erover.

De uitzondering zijn afbeeldingen die je in een notitie wilt zien, zoals een screenshot die je erin plakt. Die horen bij de notitie en staan in `_Bijlagen` in de vault. In Obsidian stel je dat in bij Instellingen, Bestanden en links, "Standaardlocatie voor nieuwe bijlagen": de map `_Bijlagen`.

## Het instructiebestand

Daarnaast zet `/kennis-intro` een kort blok in het instructiebestand van je programma: het bestand dat het aan het begin van elk gesprek leest. Daarin staan het pad naar je vault, een paar regels en de wegwijzers naar je lopende projecten. Er wordt eerst een kopie van je bestaande bestand gemaakt.

| Programma | Instructiebestand |
|---|---|
| Claude Code | `~/.claude/CLAUDE.md` |
| Codex | `~/.codex/AGENTS.md` |
| Gemini CLI | `~/.gemini/GEMINI.md` |
| ChatGPT desktop | `~/.kennisbasis/chatgpt.md`, dat de skills zelf lezen |

Waar alles staat, onthoudt de kennisbasis in `~/.kennisbasis/instellingen.txt`. Gebruik je meer programma's, dan staat elk programma daar met zijn eigen instructiebestand, en delen ze dezelfde vault.
