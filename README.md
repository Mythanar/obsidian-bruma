# Bruma

![Bruma theme for Obsidian, in dark and light mode, with its nine palettes](images/cover.png)

A low-stimulation theme for [Obsidian](https://obsidian.md): soft contrast, few lines and one accent color, with a quiet landscape behind the interface and a plain background for your notes.

*Bruma* is Spanish for mist.

Works in light and dark mode.

## Features

- **Nine palettes**, each with a light and a dark version: Bruma, Violet, Graphite, Mist blue, Forest, Cocoa, Near black, Golden and Dusk.
- **Background photo** tinted to match the palette. It sits behind the sidebars and tabs, never behind the note, and is left out when printing or exporting to PDF. Desktop only.
- **Callouts with one color per type**, all with the same lightness and saturation, so none stands out more than the rest.
- **Round task icons** for open, in progress, done and cancelled tasks. Done tasks are dimmed, not struck through, and icons follow the text size. Optionally, a flame for open tasks and a drop of water for done ones.
- **Icons for 20 more task statuses**, such as important, question, idea or scheduled. See [Task statuses](#task-statuses).
- **Internal and external links in different colors**: internal links use your accent color, external links are always blue.
- **Embedded fonts**: nothing is loaded from the internet.

## Screenshots

### Palettes

![The nine Bruma palettes, each shown half in dark mode and half in light mode](images/palettes.png)

### Tabs and note shadow

Pinned tabs look pressed in and show their name instead of a pin. The note can have an inner shadow (default), a drop shadow or none.

![Close-up of two pinned tabs next to the active tab. The light note uses the optional drop shadow, the dark note uses the default inner shadow](images/pinned-tabs.png)

### Callouts

![Six callout types, each with its own soft color, in light and dark mode](images/callouts.png)

## Requirements

- Obsidian 1.16.0 or later.
- Optional: the [Style Settings](https://github.com/community-archive/obsidian-style-settings) plugin, to change the options below. The theme works without it, using the default values.

## Options

| Section | Option | Default |
| --- | --- | --- |
| Colors | Palette | Bruma |
| Colors | Bold color and italic color: theme default, off or custom | Theme default |
| Background photo | Show photo | On |
| Background photo | Photo intensity | 45% |
| Typography | Text font: Literata, Ubuntu or None | Literata |
| Typography | Heading font: Tuffy, Literata or None | Tuffy |
| Headings | Horizontal line below headings | Off |
| Callouts | Style: background color, transparent with colored border, or dark without border | Background color |
| Tasks | Fire and water icons | Off |
| Tags | Tag border | On |
| Page | Page width | 800 px |
| Page | Note shadow: inner, drop or none | Inner |

**None** uses Obsidian's own font. A text font set in **Settings → Appearance → Font** takes precedence over the theme's text font.

**Page width** needs **Readable line length** turned on in **Settings → Editor**.

An accent color chosen in **Settings → Appearance** replaces the one in the palette. Its lightness is adjusted so it stays readable.

## Task statuses

Write the character between the brackets. Uppercase and lowercase letters are different statuses.

| Write | Status | Write | Status |
| --- | --- | --- | --- |
| `- [ ]` | To do | `- [S]` | Amount |
| `- [/]` | In progress | `- ["]` | Quote |
| `- [x]` | Done | `- [I]` | Idea |
| `- [-]` | Cancelled | `- [p]` | Pro |
| `- [>]` | Rescheduled | `- [c]` | Con |
| `- [<]` | Scheduled | `- [b]` | Bookmark |
| `- [!]` | Important | `- [u]` | Up |
| `- [?]` | Question | `- [d]` | Down |
| `- [*]` | Star | `- [r]` | Rule or law |
| `- [n]` | Note | `- [L]` | Language or translation |
| `- [l]` | Location | `- [t]` | Time |
| `- [i]` | Information | `- [T]` | Telephone |

Any other character shows a gray ring.

![Icons for 24 task statuses, in light and dark mode](images/task-statuses.png)

With **Fire and water icons** turned on, open tasks are an outlined flame, tasks in progress a solid flame, done tasks a drop of water and cancelled tasks a trash can.

![A task list with the optional icons: flames for open tasks, drops of water for done ones and a trash can for the cancelled one](images/fire-and-water.png)

## Manual installation

1. Download `manifest.json` and `theme.css`.
2. Put both files in `<your vault>/.obsidian/themes/Bruma/`.
3. Select **Bruma** in **Settings → Appearance → Themes**.

## Support

Built by [Mythanar](https://mythanar.com). Bruma is free. If you enjoy it, you can buy me a coffee:

<a href="https://ko-fi.com/V1G5250ECI" target="_blank"><img height="36" src="https://storage.ko-fi.com/cdn/kofi2.png?v=6" alt="Buy Me a Coffee at ko-fi.com"></a>

## License

The theme is released under the [MIT License](LICENSE).

The fonts embedded in `theme.css` are subsets with their own licenses, which are not changed by the theme's license:

| Font | Author | License |
| --- | --- | --- |
| [Literata](https://github.com/googlefonts/literata) | The Literata Project Authors | SIL Open Font License 1.1 |
| [Tuffy](https://tulrich.com/fonts/) | Thatcher Ulrich, Karoly Barta and Michael Everson | Public domain |
| Ubuntu derivative Bruma, based on [Ubuntu](https://design.ubuntu.com/font) | Canonical Ltd. | Ubuntu Font Licence 1.0 |

The full text of the SIL and Ubuntu licenses is at the end of `theme.css`.
