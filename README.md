# @gesslar/lpml-language-tmgrammar-hl

TextMate grammar for **LPML** (LPC Markup Language) syntax highlighting. LPML is a human-friendly data serialization format designed for MUD configuration files that extends JSON5.

Covers the `.lpml` file extension.

## Installation

```bash
npm install @gesslar/lpml-language-tmgrammar-hl
```

## Usage

### Shiki (standalone)

```js
import { createHighlighter } from "shiki";
import lpml from "@gesslar/lpml-language-tmgrammar-hl";

const highlighter = await createHighlighter({
  themes: ["github-dark"],
  langs: [lpml],
});

const html = highlighter.codeToHtml(code, {
  lang: "lpml",
  theme: "github-dark",
});
```

### Astro / Starlight

In `astro.config.mjs`:

```js
import lpml from "@gesslar/lpml-language-tmgrammar-hl";

export default defineConfig({
  markdown: {
    shikiConfig: {
      langs: [lpml],
    },
  },
  // Or, if using Starlight with Expressive Code:
  integrations: [
    starlight({
      expressiveCode: {
        shiki: {
          langs: [lpml],
        },
      },
    }),
  ],
});
```

### VS Code Extension

In your extension's `package.json`:

```json
{
  "contributes": {
    "grammars": [
      {
        "language": "lpml",
        "scopeName": "source.lpml",
        "path": "./node_modules/@gesslar/lpml-language-tmgrammar-hl/lpml.tmLanguage.json"
      }
    ]
  }
}
```

### mdv

[mdv](https://m-d-v.app) is a Markdown viewer that colors fenced code blocks.
To add LPML:

1. Download [`lpml.tmLanguage.json`](https://github.com/gesslar/lpml-language-tmgrammar-hl/releases/latest/download/lpml.tmLanguage.json)
   from the latest release.
2. In mdv, choose **File → Preferences**, then **Languages**.
3. Choose **Import** and pick the file.

Open documents show the new colors right away. Code blocks labeled `lpml` are
then in color:

````markdown
```lpml
{
  name: "sword", // comments are fine
}
```
````

More in mdv's guide to
[adding a language](https://github.com/gesslar/mdv/blob/main/docs/GRAMMARS.md).

### Direct import

```js
import grammar from "@gesslar/lpml-language-tmgrammar-hl/lpml.tmLanguage.json" with { type: "json" };
```

## Documentation

<https://spec.gesslar.dev/lpml>

## License

`@gesslar/lpml-language-tmgrammar-hl` is released under the [0BSD](LICENSE.txt).
