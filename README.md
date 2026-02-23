# Sequence Diagram Builder

A browser-based sequence diagram editor, modified from [bramp/js-sequence-diagrams]

**[Live Demo](https://russelsese.github.io/bramp-sequence-diagram-builder/)**

## Usage

Open `index.html` in a web browser. No server or build step required.

## Features

- **Live preview** — diagram renders as you type
- **Ace editor** — syntax highlighting for diagram notation
- **Two themes** — Simple or Hand drawn
- **Download as SVG** — exports the rendered diagram
- **Download as Text** — saves the diagram source with a timestamped filename (e.g. `seqdiagram-20260223-143000.txt`)

## Diagram Syntax

Diagrams are written in a simple text notation:

```
Title: Example
Alice->Bob: Hello
Note right of Bob: Bob thinks
Bob-->Alice: Hi there!
Alice->>Bob: How are you?
```

| Syntax | Arrow style |
|--------|-------------|
| `A->B` | Solid open arrow |
| `A-->B` | Dashed open arrow |
| `A->>B` | Solid filled arrow |
| `A-->>B` | Dashed filled arrow |

Notes can span multiple lines using `\n`.

## Dependencies (bundled)

| Library | Purpose |
|---------|---------|
| jQuery | DOM manipulation |
| Snap.svg | SVG rendering |
| Underscore.js | Utility functions |
| js-sequence-diagrams | Diagram parsing and drawing |
| Ace Editor | Code editor (loaded from CDN) |
| WebFont Loader | Font loading |

## Credits

Based on [js-sequence-diagrams](https://github.com/bramp/js-sequence-diagrams) by Andrew Brampton, licensed under the Simplified BSD License.
