# The vault

**English** | [Nederlands](De-vault)

By default everything lives in a Workspace folder in your home folder, with two halves: `Knowledge` for the knowledge and `Drive` for the files. They share the same layout.

The vault template is in Dutch for now, so the folders have Dutch names. The translation is in the right-hand column.

```
~/Workspace/
  Knowledge/                              the vault: knowledge, plain text
    README.md                             the entrance
    Over mij/Over mij.md                  About me: who you are and how you want your assistant to work
    Klanten/                              Clients
      Klanten.md
      BakkerijDeGoudenKorst/
        BakkerijDeGoudenKorst.md          who the client is, contacts, agreements
        NieuweWebsite/
          NieuweWebsite.md                status, decisions, knowledge, sessions
    Projecten/                            Projects
      Projecten.md
      BoekSchrijven/
        BoekSchrijven.md
    Definities/                           Definitions: your own words, abbreviations and typos
      Personen/                           People: who keeps coming back, with role and projects
    Kennis/                               Knowledge: how something works, a way of working
    Sessies/                              Sessions: a short note per saved conversation
    _Bijlagen/                            Attachments: images you want to see in a note
    _Prullenbak/                          Trash: what can go; the assistant never really deletes anything
    _Onderhoud/                           Maintenance: report of the weekly check
  Drive/                                  the files
    Klanten/
      BakkerijDeGoudenKorst/
        NieuweWebsite/
          offerte-2026.pdf
          logo.png
    Projecten/
      BoekSchrijven/
    Administratie/
```

- **Klanten** (clients) is for work for someone else: `Klanten/<Client>/<Project>/`. **Projecten** (projects) is for your own work and topics. You can use one of them or both.

## Why PascalCase

Client and project folders are named in PascalCase: words joined together, each with a capital, no spaces (`BakkerijDeGoudenKorst`). Without spaces you complete a name with the Tab key, in the terminal and in Obsidian, without quotes. The capitals keep the words readable, and the name does not break in links, in cloud folders or on another operating system. The proper name with spaces is the title inside the note itself.

## Definitions and people

Your assistant does not know what you mean by "the PO", the name of a program at work, or who "Kim" is. `Definities` is the translation table between you and your assistant. Each word gets a short note with what you mean, what else you call it, how you tend to mistype it, and which projects it belongs to. `Definities/Personen` does the same for the people who keep coming back: their role, their organisation, nicknames and projects.

The weekly check turns those notes into two lookup tables. When you use a word or name the assistant does not place, it reads those tables before asking you. When it learns something new, it adds it. Say "put X in the definitions" or "add Kim to the people" to do it yourself.

Contact details only go in when you ask for them. Someone you meet once, like a plumber for one job, belongs in the note of that project, not here.

Vaults made with an older version get the offer once from `/catchup`.

## Why a separate Drive

The vault is plain text. That keeps it small and quick to search for your AI assistant, and easy to back up. PDFs, Word files, photos and exports slow searching down, fill up a GitHub backup quickly, and the assistant cannot read them from a note anyway. So they live in `Drive`, in the same place in the layout as the note about them.

The exception is images you want to see in a note, such as a screenshot you paste in. They belong to the note and live in `_Bijlagen` in the vault. In Obsidian you set this under Settings, Files and links, "Default location for new attachments": the folder `_Bijlagen`.

## The instruction file

`/kennis-intro` also adds a short block to your program's instruction file: the file it reads at the start of every conversation. It holds the path to your vault, a few rules and the signposts to your running projects. A copy of your existing file is made first.

| Program | Instruction file |
|---|---|
| Claude Code | `~/.claude/CLAUDE.md` |
| Codex | `~/.codex/AGENTS.md` |
| Gemini CLI | `~/.gemini/GEMINI.md` |
| ChatGPT desktop | `~/.kennisbasis/chatgpt.md`, which the skills read themselves |

Kennisbasis remembers where everything is in `~/.kennisbasis/instellingen.txt`. If you use several programs, each program is listed there with its own instruction file, and they share the same vault.
