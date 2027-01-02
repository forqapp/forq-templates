# Set up FORQ.md and the vault

Steps for an AI that works in someone's project. The person asked for this in Forq.

You only add or change these files in the top folder of the project: `FORQ.md`, `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, and the files in the folder `forq`. Leave everything else as it is. Nothing has to be installed or run.

## 1. Look at the project

Read the README, the folders and the latest commits, until you can say what this is, what works and what is being worked on.

## 2. Choose a template

If the person named one, take it. Otherwise take the one that fits best:

| File | For |
|---|---|
| `templates/game.md` | Games for the browser, phone, computer or console, and board games |
| `templates/app.md` | Apps for phone, computer or browser that people use to do something |
| `templates/website.md` | Websites, landing pages, portfolios, shops and blogs |
| `templates/design.md` | Designs of apps and websites, design systems and prototypes |
| `templates/video.md` | Short films, clips, explainers, trailers and AI videos |
| `templates/poster.md` | Posters, flyers, invitations, covers and social media graphics |
| `templates/image.md` | AI images, illustrations, photos, comics and series of pictures |
| `templates/brand.md` | Logos, names, colours and everything that belongs to a brand |
| `templates/music.md` | Songs, albums, beats, sound effects and podcasts |
| `templates/3d.md` | 3D models, scenes, animations and prints |
| `templates/presentation.md` | Slides, talks and pitches |
| `templates/writing.md` | Books, stories, articles, scripts and newsletters |
| `templates/learning.md` | School projects, courses, learning material and research |
| `templates/bot.md` | Chatbots, assistants, agents and automations |
| `templates/extension.md` | Extensions for browsers, editors, games and other programs |
| `templates/tool.md` | Command line tools, scripts and small helpers |
| `templates/library.md` | Code that other programs use: libraries, packages, components and APIs |
| `templates/data.md` | Data collections, analyses, dashboards and models |
| `templates/hardware.md` | Devices, robots, Arduino, Raspberry Pi and things you build |
| `templates/other.md` | Everything that fits nowhere else |

If a project is two things, take the one people see in the end. A game that runs in the browser is a game.

## 3. Write FORQ.md

Copy the template to `FORQ.md` and fill it in. If there is a `FORQ.md` already, keep what is in it and only add what is missing.

- Replace the comments with real content. They say what belongs there.
- Write only what you can see in the project. If you do not know something, leave the section out or ask. Never make up numbers, dates or features.
- Short, plain sentences, in the language the project is written in.
- The headings are yours: rename them, add some, leave some out, change the order. Only `## About` keeps its name, it goes into the card at the top.
- Start with one `# ` heading for the name and one `> ` line that sums it up.
- `status` is one of `idea`, `building`, `usable`, `finished`, `paused`, or a few words of your own.
- No passwords, keys, tokens, private addresses or other people's personal data. In a public repository everyone can read this file.

### Give it a look

How it looks is decided in the file too, with codes such as `<!-- forq: color=blue icon=flag width=half -->`. The template has some to start with. Read [LOOK.md](LOOK.md) and make it fit this project: its colours, what is big, what is a timeline, what are cards. If the person said how they want it, do it that way.

## 4. Start the vault

The folder `forq` is the shared memory of everyone in the project. Follow [VAULT.md](VAULT.md), its last part says how to start. If the folder is there already, leave what is in it. Copy [vault/look.md](vault/look.md) to `forq/look.md` if that is missing, and give it the colours of this project.

## 5. Add the rules

Add the block from [RULES.md](RULES.md) to the end of `AGENTS.md`. Create the file if it is missing. If the block is there already, replace it.

`CLAUDE.md` and `GEMINI.md` need one line that points there, so that Claude Code and Gemini CLI follow the same rules:

```
@AGENTS.md
```

Create the files with this line if they are missing. If one exists, add the line at the end, unless it is there already. If one of them is a link to `AGENTS.md`, leave it.

## 6. Show the result

Tell the person in a few sentences what you wrote and what you were unsure about. Commit and push only if they want that. Forq shows everything as soon as it is in the main branch on GitHub.
