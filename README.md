# Solarized 2026

A [Solarized](https://ethanschoonover.com/solarized/) port of VS Code's built-in 2026 theme, in dark and light variants.

It keeps the layout and structure of the 2026 theme (a darker editor framed by lighter sidebars and panels, borders, overlays and a single accent color) and redraws every color with the 16-color Solarized palette. The syntax colors follow Solarized's canonical choices where they're well known (green keywords, cyan strings, yellow types, blue functions) and use the palette's remaining colors for the distinctions modern themes make: constants vs. strings, parameters vs. variables, and components vs. HTML tags.

<!-- Screenshots: add images/dark.png and images/light.png, then uncomment.
![Solarized 2026 Dark](images/dark.png)
![Solarized 2026 Light](images/light.png)
-->

## Variants

|                                         | Dark                                             | Light                                            |
| --------------------------------------- | ------------------------------------------------ | ------------------------------------------------ |
| Editor background                       | ![](images/swatches/base03.png) base03 `#002b36` | ![](images/swatches/base3.png) base3 `#fdf6e3`   |
| Sidebars, panels, widgets, current line | ![](images/swatches/base02.png) base02 `#073642` | ![](images/swatches/base2.png) base2 `#eee8d5`   |
| Body text                               | ![](images/swatches/base0.png) base0 `#839496`   | ![](images/swatches/base00.png) base00 `#657b83` |

As in the original Solarized, the light variant swaps the base tones (base03 ↔ base3, base02 ↔ base2, base01 ↔ base1, base00 ↔ base0). The eight accent colors are identical in both.

## Syntax colors

### Accents

| Color                                    | Hex       | Used for                                                                                                                                                                                                                    |
| ---------------------------------------- | --------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| ![](images/swatches/green.png) green     | `#859900` | Keywords and storage (`if`, `return`, `const`, `class`), comparison and logical operators (`===`, `<=`, `&&`, `!`, `and`, `typeof`), ternaries, lambda arrows (`=>`, Java `->`), JSX `{ }` and template-language delimiters |
| ![](images/swatches/cyan.png) cyan       | `#2aa198` | Strings, inline code in Markdown                                                                                                                                                                                            |
| ![](images/swatches/red.png) red         | `#dc322f` | Escapes (`\n`), format placeholders (`%s`, `{:?}`), string interpolation delimiters (`${ }`, `#{ }`, f-string `{ }`), regex operators, invalid code, diff deletions                                                         |
| ![](images/swatches/magenta.png) magenta | `#d33682` | Numbers and units                                                                                                                                                                                                           |
| ![](images/swatches/violet.png) violet   | `#6c71c4` | Language constants (`true`, `null`, `undefined`), `this`/`self`, enum members, built-in globals and constants, regex character classes                                                                                      |
| ![](images/swatches/yellow.png) yellow   | `#b58900` | Types, classes, interfaces, namespaces, built-in types (`int`, `string`), JSX/React components, CSS selectors, diff changes                                                                                                 |
| ![](images/swatches/blue.png) blue       | `#268bd2` | Functions and methods, Markdown headings, diff headers                                                                                                                                                                      |
| ![](images/swatches/orange.png) orange   | `#cb4b16` | HTML/XML tags, function parameters, macro names (`#define SQUARE`), Markdown list markers                                                                                                                                   |

### Base tones

| Role                                                                                   | Dark                                             | Light                                            |
| -------------------------------------------------------------------------------------- | ------------------------------------------------ | ------------------------------------------------ |
| Text: variables, punctuation, other operators (`=`, `+`, `...`, return-type `->`)      | ![](images/swatches/base0.png) base0 `#839496`   | ![](images/swatches/base00.png) base00 `#657b83` |
| Comments, tag brackets (`< >`), block quotes                                           | ![](images/swatches/base01.png) base01 `#586e75` | ![](images/swatches/base1.png) base1 `#93a1a1`   |
| Properties: object, JSON and YAML keys, HTML attributes, field declarations, bold text | ![](images/swatches/base1.png) base1 `#93a1a1`   | ![](images/swatches/base01.png) base01 `#586e75` |

## Design notes

- **`const` isn't highlighted as a constant.** JavaScript and TypeScript mark every `const` binding as a constant, so coloring them would turn most identifiers violet. They're plain text, like other variables. Literal constants (`true`, `null`), enum members and Python's `ALL_CAPS` constants are still violet.
- **Parameters are orange**, as in the 2026 theme. With semantic highlighting (TypeScript, Python with Pylance, C#), they stay orange throughout the function body.
- **Components and HTML tags are different colors.** `<UserCard>` is yellow (a type you defined) and `<div>` is orange (a built-in element).
- **Only operators that carry meaning are green.** Comparison and logical operators match the word operators they parallel, so `&&` and `and`, or `!` and `typeof`, look the same. Lambda arrows are green too, since they introduce a function the way `function` or `lambda` does. Assignment, arithmetic, spread, type annotations and non-lambda arrows (return types, match arms, `ptr->x`) stay plain; they're closer to punctuation, and coloring them adds noise to every line.
- **Red marks the parts of a string that aren't literal text:** escapes, placeholders and interpolation. JSX braces stay green, since they appear on nearly every line of a React file.
- **The terminal's bright colors are accents, not grays.** In canonical Solarized most bright colors are grays, which turns modern CLI output gray, so this theme uses the accent colors instead (keeping Solarized's orange for bright red and violet for bright magenta). Bright black is base01, so dim text like shell autosuggestions stays readable.

## Workbench

The workbench follows the 2026 theme's structure:

- **Accent:** blue `#268bd2` for focus borders, buttons, badges, selections and links
- **Status:** errors are red, warnings and modified files yellow, added files green
- **Labels on colored backgrounds** are chosen for contrast: dark text on yellow, green and cyan; light text on red and orange. Blue fills use dark text in the dark variant and light text in the light variant. Every label meets at least 3:1 contrast.

The theme only sets colors that differ from VS Code's defaults. Everything else is derived automatically from those.

## Credits

- [Solarized](https://ethanschoonover.com/solarized/) palette by Ethan Schoonover
- Structure based on the built-in 2026 theme from [Visual Studio Code](https://github.com/microsoft/vscode) by Microsoft
