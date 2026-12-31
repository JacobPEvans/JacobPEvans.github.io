# Tiles

Static SVG icon tiles and buttons for README pages. They read well on light and dark backgrounds.

## Installation

Nothing to install. Link to the published files:

- Tile: `https://jacobpevans.github.io/tiles/<meaning>/<name>.svg`
- Button: `https://jacobpevans.github.io/tiles/buttons/<name>.svg`

Other pages use these addresses, so keep file names stable.

## Colors

The color says what a section is about. Give every section of a page one color, never two.

| Folder | Color | Meaning |
| --- | --- | --- |
| `people` | Amber `#E6B35A` | People: who I am, what a person does or decides |
| `ai` | Coral `#E06B4A` | AI: agents, models, and what they build |
| `platform` | Reef green `#4FB3A9` | Platform and automation: systems, pipelines, tools |

Diagrams use the same three colors for who does the work. The tiles directly in `tiles/` have mixed colors and stay
only for pages that still link to them.

## Usage

A card is a table cell with a tile, a bold title, and one line of text. The tile and the title are one link:

```html
<table>
  <tr>
    <td width="2000">
      <a href="https://example.com"><img align="left" src="https://jacobpevans.github.io/tiles/ai/agents.svg" alt="" />
      <strong>Title</strong></a><br />One line of text
    </td>
    <td width="2000">
      <a href="https://example.com"><img align="left" src="https://jacobpevans.github.io/tiles/ai/nix.svg" alt="" />
      <strong>Title</strong></a><br />One line of text
    </td>
  </tr>
</table>
```

- Next to text, a tile is decoration: keep `alt=""`. A tile or button that stands alone needs a real `alt`.
- Write titles in sentence case.
- Keep title words short, about 10 letters, so they don't break on a phone.

## License

- `nix`, `ansible`, and `opentofu`: [Simple Icons](https://github.com/simple-icons/simple-icons), CC0 1.0. The logos are
  trademarks of their owners.
- All others: [Material Design Icons](https://github.com/Templarian/MaterialDesign), Apache License 2.0, recolored and
  placed on a tile.
- Button lettering: outlines of [Geist](https://github.com/vercel/geist-font), SIL Open Font License 1.1.
