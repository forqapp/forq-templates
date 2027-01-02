# How it looks is up to you

Forq has no fixed design for a project. The files say how they want to look, and Forq shows it that way. Everything here is optional and can be mixed freely. What the templates use is only a suggestion.

## The code

A code stands behind a heading or an entry of a list. GitHub does not show it.

```markdown
## Next <!-- forq: color=blue icon=flag width=half view=steps -->

- [ ] Finish the harbour <!-- forq: color=red icon=🔥 -->
- [ ] Sound of the waves
```

- `name=value`, with a space between them. Values with spaces need quotes: `title="What comes next"`.
- It may also stand on a line of its own, right below the heading.
- What Forq does not know, it skips. Nothing breaks.

## For a section (`##`)

| Code | Values | What it does |
|---|---|---|
| `color` | a name from below, or any colour like `#0ea5e9` | The colour of the box, the icon and the bars |
| `to` | the same | Makes a gradient from `color` to this one |
| `style` | `tint` (soft), `solid` (strong), `outline`, `plain` (no box) | How the box looks |
| `icon` | a name from below, or an emoji | The sign next to the heading |
| `width` | `full`, `two-thirds`, `half`, `third`, `quarter` | How much of a row it takes. On phones everything is full |
| `view` | see below | How the entries are shown |
| `columns` | `1` to `4` | Columns inside of the box |
| `fold` | `open`, `closed` | Can be folded. Many closed ones in a row become one tidy list, as long as they have no colour, style or width |
| `limit` | a number, or `all` | How many entries are shown before "more" |
| `align` | `left`, `center` | Where the text stands |
| `size` | `small`, `normal`, `large` | How big the text is |
| `title` | any words, or `off` | Another heading in Forq, or none |
| `bar` | `on`, `off` | The bar that shows how many tasks are done |

The order in the file is the order in Forq. You can name, add and leave out sections as you like. Only `## About` has a place of its own, in the card at the top.

## Views

Each entry is a line of a list, or a `###` heading with text below it.

| View | Good for | How to write an entry |
|---|---|---|
| `text` | Everything. This is the usual one | Any Markdown: lists, tables, code, links |
| `cards` | Characters, features, screens, tools | `- **Mina**, the fisher you play` |
| `steps` | Plans and instructions, with numbers | `- [x] Draw the map` |
| `timeline` | History, dates, releases | `- March 2026: The first island` |
| `numbers` | Facts that should stand out | `- Players: 1200` |
| `bars` | Progress of several things | `- Island of Reeds: 80%` or `3/5` |
| `tags` | Tools, styles, keywords | `- Godot` |
| `quote` | One big sentence | Only text |

## For one entry

In `cards`, `steps`, `timeline`, `numbers`, `bars` and `tags` every entry can have its own `color` and `icon`, and in all but `steps`, `timeline` and `tags` also `to`:

```markdown
- **The heron**, shows the way <!-- forq: color=teal icon=🪶 -->
```

## For the whole overview

In the lines between `---` at the top of `FORQ.md`:

| Line | Example | What it does |
|---|---|---|
| `color`, `to`, `style`, `icon`, `align`, `size` | `color: "#0ea5e9"` | The card at the top |
| `type` | `game`, or your own words | The first sign in that card |
| `status` | `building`, or your own words | The second one |
| `status-color` | `green` | The dot next to the status |
| `chips` | `Free, For two players, Browser` | More signs, up to eight |
| `defaults` | `style=outline width=third` | For every section that says nothing else |
| `map` | `off` | Hides the mind map of the repository |

## For the vault

The file `forq/look.md` has one heading for each folder in `forq`, in the order they are shown. You can make folders of your own, such as `forq/characters` or `forq/ideas`. The text below a heading says what the folder is for.

```markdown
## notes <!-- forq: title="How it works" color=blue icon=book -->

Read this before you change something.

## characters <!-- forq: color=pink icon=🧜 columns=3 -->

## log <!-- forq: color=green icon=commit view=timeline place=side limit=4 -->
```

Folders know `color`, `to`, `style`, `icon`, `title`, `columns`, `limit`, `view=cards`, `view=timeline` and:

| Code | Values | What it does |
|---|---|---|
| `sort` | `newest`, `oldest`, `title` | The order of the entries |
| `place` | `main`, `side` | Next to the others on a computer |

A single entry can have `color`, `to`, `icon`, `style` and `pin: yes` between its own `---`. Pinned entries come first.

## In every text

Coloured notes work as on GitHub, with `NOTE`, `TIP`, `IMPORTANT`, `WARNING` or `CAUTION`:

```markdown
> [!TIP]
> Hold space to drop the anchor.
```

## Colours

`red` `orange` `amber` `yellow` `lime` `green` `teal` `blue` `indigo` `violet` `pink` `brown` `grey`, or any other as `#rrggbb`.

Forq makes sure that text can be read on it, in light and in dark. A gradient on which it cannot is left out.

## Icons

`home` `idea` `chat` `bell` `search` `link` `send` `image` `plus` `flag` `play` `sound` `check` `settings` `gear` `lock` `globe` `star` `project` `file` `heart` `issue` `pull` `commit` `rocket` `bolt` `code` `phone` `screen` `bot` `game` `cube` `palette` `camera` `music` `book` `news` `chart` `cart` `bookmark` `eye` `archive` `text` `leaf` `friends`, or any emoji.

## So that it looks good

- Ask the person what they like, or take the colours of the project itself.
- Let a colour mean something, and use the same one for the same thing everywhere.
- What matters most comes first and is big. The rest can be folded.
- Widths in a row should add up: `half` and `half`, `two-thirds` and `third`, three times `third`.
