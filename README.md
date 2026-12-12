# Awesome Pele

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

English | [繁體中文](README.zh-TW.md)

A curated list of tools, integrations, and resources for [Pele](https://pele.run/), the dependency-free Mermaid renderer from the Obsidian team. It covers coding-agent skills, command-line renderers, editor plugins, and build-time integrations for static-site and Markdown pipelines.

Pele renders [Mermaid](https://mermaid.js.org/) diagrams to SVG. It is small, synchronous, has no runtime dependencies, and uses CSS variables for colors and fonts. [Obsidian 1.15](https://obsidian.md/changelog/2026-11-02-desktop-v1.15.0/) uses Pele as its built-in Mermaid renderer.

> This list is not an official Obsidian project. Community projects are listed for discovery; evaluate each project before use.

## Contents

- [About Pele](#about-pele)
- [Official resources](#official-resources)
- [Using Pele from coding tools](#using-pele-from-coding-tools)
- [Agent skills, CLIs, and coding-tool plugins](#agent-skills-clis-and-coding-tool-plugins)
- [Obsidian plugins](#obsidian-plugins)
- [Build-time and documentation integrations](#build-time-and-documentation-integrations)
- [Markdown and content pipelines](#markdown-and-content-pipelines)
- [Apps, previewers, and UI components](#apps-previewers-and-ui-components)
- [Add-ons, layouts, and ports](#add-ons-layouts-and-ports)
- [Adoption watch](#adoption-watch)
- [Articles and guides](#articles-and-guides)
- [Getting started](#getting-started)
- [Theming](#theming)
- [FAQ](#faq)
- [Contributing](#contributing)

## About Pele

Pele is an open-source JavaScript library that renders Mermaid diagrams to SVG. It was developed for [Obsidian](https://obsidian.md/), but can be used in any web application or Node.js process.

Highlights:

- Supports every diagram type built into Mermaid 12.1.0.
- Renders synchronously with `render()` or mounts responsive diagrams with `mount()`.
- Adapts diagram layout to narrow containers instead of only scaling the output.
- Supports selective registration and lazy loading to reduce the initial bundle size.
- Uses CSS variables, so color and font changes can apply without re-rendering.
- Runs `render()` in Node.js without a browser; text measurement falls back to a built-in width table when canvas is unavailable.
- Filters links and styles, escapes diagram text, and limits source and output size; see the security documentation before rendering untrusted diagrams.

## Official resources

- [Pele documentation](https://pele.run/) — introduction, installation, examples, and feature overview.
- [Pele on GitHub](https://github.com/obsidianmd/pele) — source code, issues, and contribution information.
- [Playground](https://pele.run/playground) — interactive editor for trying Mermaid source and seeing Pele output.
- [Examples](https://pele.run/examples) — supported diagram types and example syntax.
- [API reference](https://pele.run/api) — `render()`, `mount()`, entry points, lazy loading, and error handling.
- [Theming](https://pele.run/theming) — CSS variables, fonts, classes, and series palettes.
- [Compatibility](https://pele.run/compatibility) — supported diagram types and differences from Mermaid.
- [Security](https://pele.run/security) — guidance for untrusted diagrams, errors, links, styles, and icons.
- [npm package](https://www.npmjs.com/package/pele) — package metadata and install instructions.
- [Releases](https://github.com/obsidianmd/pele/releases) — release notes and version history.
- [GitHub topic: pele](https://github.com/topics/pele) — public repositories tagged with `pele`.

## Using Pele from coding tools

Pele is a good fit for coding agents because `render()` is synchronous, works in Node.js without a browser, and throws `PeleError` with `code`, `line`, and `column` when a diagram cannot be parsed or drawn. An agent can render a `.mmd` file, read the error position, fix the source, and try again before showing the diagram to a person.

The following script renders a Mermaid file to SVG in Node.js. It was verified with `pele` 1.13.0 on Node 25; the package requires Node.js 20 or later.

```js
// render.mjs
import { readFileSync, writeFileSync } from 'node:fs';
import { PeleError, render } from 'pele';

const [input, output] = process.argv.slice(2);

try {
  const { svg, type, width, height } = render(readFileSync(input, 'utf8'));
  writeFileSync(output, svg);
  console.error(JSON.stringify({ ok: true, type, width, height, bytes: svg.length }));
} catch (error) {
  if (!(error instanceof PeleError)) throw error;
  console.error(JSON.stringify({
    ok: false,
    code: error.code,
    line: error.line,
    column: error.column,
    message: error.message,
  }));
  process.exit(1);
}
```

```sh
npm install pele
node render.mjs diagram.mmd diagram.svg
```

The SVG is self-contained and keeps fallback colors (`var(--pele-bg, #fff)` and so on), so it opens on its own. Embed it in a page to apply CSS variables for theming.

Practical guidance for agent integrations:

- Prefer rendering and checking the diagram over leaving a Markdown fence when the requested artifact is an SVG or HTML file. Leave the fence alone when GitHub, Obsidian, or another host already renders it.
- Pass `PeleError.line` and `column` back to the model; do not only report "invalid diagram".
- Use a single script or CLI when that is enough. The [pele-skill](https://github.com/jpmanson/pele-skill) project explicitly recommends against wrapping one render call in an MCP server.
- Validate with `supports()` or `detectType()` before choosing a diagram type, and remember that Mermaid plugins such as ZenUML are not supported.

## Agent skills, CLIs, and coding-tool plugins

| Project | What it does | Works with |
| --- | --- | --- |
| [pele-skill](https://github.com/jpmanson/pele-skill) | Agent skill that renders Mermaid to SVG or HTML through `render.mjs`, with no browser, Puppeteer, or MCP server. | Claude Code, Hermes Agent, OpenCode |
| [Pele Board](https://github.com/ossianravn/pele-agent-plugin) | Live local browser board that shows and updates diagrams as an agent works; the server validates each diagram with Pele and returns line/column errors to the agent. | Claude Code, Codex |
| [diagramist](https://github.com/beshoysabri/diagramist) | CLI and VS Code extension that checks diagrams with both Mermaid.js and Pele, locally and without network access. | Claude Code, Gemini CLI, Antigravity CLI, Codex, CI |
| [@ahmedelgabri/pele-cli](https://github.com/ahmedelgabri/pele-cli) | CLI with `pele check` for validation, `pele render` for SVG, Markdown fence extraction, and CI-friendly exit codes. | Any shell, CI (Node 22.4+) |
| [@simhozebs/pele-cli](https://github.com/SimHoZebs/pele-cli) | Thin CLI wrapper that renders Mermaid to SVG or PNG. | Any shell (Node 20+) |
| [dsh-pele](https://github.com/hesheng01/dsh-pele) | DeepSeek Harness plugin with a `pele_draw` tool, inline diagram cards, and SVG/PNG download. | DeepSeek Harness |
| [dsh-pele-plugin](https://github.com/yyyyaaa/dsh-pele-plugin) | DeepSeek Harness bundle that validates Mermaid with Pele on the host and renders themeable cards in chat. | DeepSeek Harness |
| [dsh-pele-mermaid](https://github.com/Farewe1ll/dsh-pele-mermaid) | DeepSeek Harness web client plugin that renders explicit `mermaid` fences with Pele. | DeepSeek Harness |
| [mmd-viz](https://github.com/phil65/mmd-viz) | Turns Mermaid into zero-JavaScript animated SVGs for READMEs and docs; powered by Pele. | CLI, static docs |
| [Cursor statechart skill](https://github.com/cursor/plugins/blob/main/pstack/skills/statechart/references/render.md) | Skill in Cursor's official plugins repository that renders `.mmd` charts with Pele and reports `PeleError` details to the operator. | Cursor |
| [pele.el](https://github.com/LuciusChen/pele.el) | Emacs package for editing Mermaid and previewing live SVG with Pele; supports Org and Markdown without Mermaid CLI or a browser. | Emacs |
| [agent-shell-mermaid.el](https://github.com/regadas/agent-shell-mermaid.el) | Renders fenced Mermaid diagrams inline in `agent-shell` buffers with Pele, falling back to `mmdc`. | Emacs agent-shell |

## Obsidian plugins

Obsidian 1.15 and later render Mermaid with Pele by default. These plugins add editing, export, or comparison workflows on top.

- [Advanced Mermaid](https://github.com/indubyagee/advanced-mermaid) — inline editor, theme-aware presets, and SVG/PNG export for `mermaid` and `pele` blocks using Pele 1.12.0. Desktop only.
- [Auto Beautiful Mermaid](https://github.com/rxdxxxx/obsidian-auto-beautiful-mermaid) — compares Beautiful, Pele, and Mermaid.js layouts inside a note and lets you choose a renderer per diagram.
- [Volcanic](https://github.com/kenroy/volcanic) — visual drag-and-drop Mermaid editor with a live preview rendered by Pele; saves ordinary `mermaid` blocks.
- [Pele Editor](https://github.com/alexhallajian/pele-editor-releases) — styles, animates, and exports Pele-rendered diagrams inside Obsidian, writing styling back to the Mermaid block.
- [LexiSide](https://github.com/kimahtio/lexiside) — vocabulary side panel whose word map uses Pele when available, with Obsidian's built-in renderer as fallback.

## Build-time and documentation integrations

Render Mermaid fences to static SVG at build time, so the browser ships no renderer JavaScript.

| Project | What it does | Ecosystem |
| --- | --- | --- |
| [pele-x](https://github.com/t128n/pele-x) | `mdast-pele`, `astro-pele`, and `starlight-pele`: build-time rendering plus optional pan and zoom. | Astro, Starlight, mdast, remark, Sätteri |
| [@aaron212/astro-pele](https://github.com/Aaron-212/astro-pele) | Astro and Sätteri integration that renders Mermaid with Pele. | Astro |
| [vitepress-pele](https://github.com/suveshmoza/vitepress-pele) | VitePress Markdown plugin that renders Mermaid with Pele. | VitePress |
| [vitepress-plugin-pele](https://github.com/miswanting/vitepress-plugin-pele) | VitePress plugin that renders Mermaid at build time with zero client-side JavaScript. | VitePress |
| [docusaurus-theme-pele](https://github.com/kywk/docusaurus-kit) | Docusaurus theme that renders Mermaid with Pele and CSS-variable theming. | Docusaurus |
| [slidev-addon-pele](https://github.com/arthurbm/slidev-addon-pele) | Slidev addon that draws Mermaid blocks with Pele instead of Mermaid.js. | Slidev |
| [@lumeland/plugin-pele](https://www.npmjs.com/package/@lumeland/plugin-pele) | Lume plugin that renders Mermaid at build time with Pele. | Lume |
| [@kawapress/plugin-mermaid](https://github.com/kawapress/kawapress) | Mermaid diagrams rendered by Pele, with zoom and code views. | KawaPress |
| [@mdsvex/plugin-diagram](https://github.com/pngwn/MDsveX) | Draws mermaid fences at build time with Pele, or in the browser with Mermaid.js. | mdsvex / Svelte |
| [@seminar/plugin-pele](https://github.com/kris7t/seminar) | Renders Mermaid diagrams in Seminar decks with Pele. | Seminar |
| [@quartz-community/obsidian-flavored-markdown](https://github.com/quartz-community/obsidian-flavored-markdown) | Quartz transformer that renders Mermaid fences with Pele, matching Obsidian's markup. | Quartz |

## Markdown and content pipelines

| Project | What it does | Ecosystem |
| --- | --- | --- |
| [@pele-markdown/core](https://github.com/yue1123/pele-markdown) | Shared build-time renderer behind `markdown-it-pele`, `marked-pele`, and `remark-pele`; emits SVG with no client-side JavaScript. | markdown-it, marked, remark |
| [comark-pele](https://github.com/farnabaz/comark-pele) | Parse plugin and components that render Mermaid with Pele. | Comark, HTML, ANSI, Vue, React, Svelte, Angular |
| [streamdown-pele](https://github.com/farnabaz/streamdown-pele) | Renders Streamdown mermaid code blocks with Pele. | Streamdown |
| [@maxtune/streamdown-pele](https://github.com/MaxtuneLee/streamdown-pele) | Streamdown integration for Pele. | Streamdown |
| [@mirrordown/remd-mermaid-pele](https://github.com/mirrordown/mirrordown) | rehype plugin that renders mermaid code blocks to inline SVG with Pele. | rehype |
| [@mirrordown/mdit-mermaid-pele](https://github.com/mirrordown/mirrordown) | markdown-it plugin that renders mermaid code blocks to inline SVG with Pele. | markdown-it |
| [@mirrordown/sat-mermaid-pele](https://github.com/mirrordown/mirrordown) | Sätteri plugin that renders mermaid code blocks to inline SVG with Pele. | Sätteri |
| [@docs.plus/extension-mermaid](https://github.com/docs-plus/docs.plus) | Tiptap extension that draws Mermaid code blocks as live SVG diagrams with Pele, loaded on demand. | Tiptap |
| [mdi2esm](https://github.com/nbaxp/mdi2esm) | markdown-it wrapper with common plugins; Pele is the default Mermaid renderer. | markdown-it |
| [@typstream/mermaid](https://github.com/ikramhasan/typstream) | Draws Mermaid with Pele in the engine worker, consistently across pages, HTML, PDF, and DOCX. | Typstream |
| [@riebeckite/plugin-mermaid-pele](https://github.com/Rerurate514/riebeckite) | Server-rendered Pele diagrams for Riebeckite Mermaid code blocks. | Riebeckite |

## Apps, previewers, and UI components

- [kate-md-preview](https://github.com/ChenZhongPu/kate-md-preview) — standalone GitHub-style Markdown live preview with Pele-rendered Mermaid and KaTeX; integrates with KDE Kate.
- [@tooee/mermaid-pele](https://github.com/gingerhendrix/tooee) — opt-in Mermaid fence renderer that draws Pele SVGs as terminal images.
- [paseo-plugin-pele](https://github.com/sojuhub/paseo-plugin-pele) — renders Mermaid and Pele code blocks as interactive SVG inside Paseo chat.
- [@bobril/pele](https://github.com/bobril/pele) — Pele Mermaid diagram component for the Bobril framework, with a companion `@bobril/mdx-pele` code-block installer.
- [@bigmistqke/canon-plugin-pele](https://github.com/bigmistqke/skills) — draws canon derivations as Mermaid text or Pele-rendered SVG.
- [mmd-viz](https://github.com/phil65/mmd-viz) — generates styled, animated SVGs for GitHub READMEs and static docs, with light and dark themes.
- [Markdown Preview Enhanced](https://github.com/shd101wyy/markdown-preview-enhanced) — supports `pele` code fences alongside `mermaid`, rendered by Pele with colors from the page theme. VS Code.
- [Raycast Pele](https://github.com/raycast/extensions/tree/master/extensions/pele) — Raycast extension that renders Mermaid from selected text, the clipboard, or an editor to themed PNG/SVG; also exposes a `generate-diagram` tool.
- [Eos](https://github.com/campfireshuffle/eos) — local-first Mermaid editor stored in the browser, rendered by Pele, and drivable by agents over WebMCP.
- [Pele Editor web](https://peleeditor.com) — online Mermaid editor with live Pele preview and SVG/PNG/JPG/WebP/PDF export; no account required.
- [plannotator](https://github.com/backnotprop/plannotator) — agent workspace that uses Pele as a second diagram engine for Mermaid fences, with Mermaid.js as fallback.
- [holocron](https://github.com/remorses/holocron) — open-source Mintlify replacement as a Vite plugin; renders page diagrams with Pele in the browser.
- [logseq-pele](https://github.com/b-yp/logseq-pele) — Logseq plugin that renders `mermaid` and `pele` fences with Pele, with theme adaptation and SVG/PNG export.

## Add-ons, layouts, and ports

- [pele-animate](https://github.com/dkdev24/pele-animate) — post-processor for step-by-step animated diagrams with icons, built on Pele.
- [pele-interactive](https://github.com/tim5wang/pele-interactive) — interaction layer for node highlight, pulse, edge flow, and click events on Pele SVG.
- [pele-layout-circular](https://github.com/AndrewBroz/pele-layout-circular) — circular layout for Pele: nodes sit on a circle and arrows follow it.
- [pelers](https://github.com/farhnkrnapratma/pelers) — Rust port of Pele for Node.js, Bun, and browsers. Early alpha.

## Adoption watch

Open proposals and adoption discussions. These are not shipped integrations; they show where projects are evaluating Pele.

- [AsyncAPI website: replace Mermaid with Pele](https://github.com/asyncapi/website/issues/5874)
- [Comark: replace Beautiful Mermaid with Pele](https://github.com/comarkdown/comark/issues/590)
- [Apache Maka: replace Mermaid.js with Pele](https://github.com/apache/maka/issues/6257)
- [Vercel Streamdown: add Pele as a Mermaid renderer](https://github.com/vercel/streamdown/issues/686)
- [Hermes Agent: consider Pele as the desktop Mermaid renderer](https://github.com/NousResearch/hermes-agent/issues/145052)
- [pluk markdown-preview: use Pele with a Mermaid.js fallback](https://github.com/pluk-inc/markdown-preview/issues/537)
- [Miro community: support Pele for Mermaid rendering](https://community.miro.com/ideas/support-pele-for-rendering-mermaid-diagrams-29697)

## Articles and guides

- [Add Mermaid diagrams to your Starlight documentation using Pele](https://hideoo.dev/notes/starlight-add-mermaid-diagrams-using-pele) — Astro/Starlight setup with Pele theming.
- [Pele makes Mermaid diagrams fast enough to be live](https://dev.to/vishalmysore/pele-makes-mermaid-diagrams-fast-enough-to-be-live-so-i-built-an-ontology-viewer-that-runs-in-a-pph) — an ontology viewer built on Pele's synchronous rendering.

## Getting started

Install the package:

```sh
npm install pele
```

Render Mermaid source to an SVG string:

```ts
import { render } from 'pele';

const { svg } = render(`flowchart LR
  A[Mermaid text] --> B[SVG]`);

document.querySelector('#diagram').innerHTML = svg;
```

In a browser, use `mount()` to render into an element, read fonts from CSS, and adapt the layout to the container width:

```ts
import { mount } from 'pele';

mount(document.querySelector('#diagram'), text);
```

Pele can also be loaded from a CDN:

```html
<script src="https://cdn.jsdelivr.net/npm/pele@1/dist/pele.global.js"></script>
<script>
  for (const el of document.querySelectorAll('pre.mermaid')) {
    pele.mount(el, el.textContent);
  }
</script>
```

For production, pin an exact version and add Subresource Integrity attributes to the script tag. `@1` follows the latest 1.x release.

To reduce the initial bundle size, register only the diagram types you need or load them lazily:

```ts
import { register, render } from 'pele/core';
import flowchart from 'pele/diagrams/flowchart';

register(flowchart);

const { svg } = render(source);
```

```ts
import { renderAsync } from 'pele/lazy';

const { svg } = await renderAsync(source);
```

See the [API reference](https://pele.run/api) for entry-point details, options, and error handling.

## A small comparison for two renderers

Paste this same [Mermaid flowchart](https://mermaid.js.org/syntax/flowchart.html) into the editor preview and the build-time integration you are evaluating. The quoted labels deliberately mix Chinese and English.

```mermaid
flowchart LR
  A["草稿 Draft"] --> B{"已審核 Approved?"}
  B -->|Yes| C["發布 Publish"]
  B -->|No| A
```

Check three things in the exported SVG and the editor.

- Count three nodes and three directed edges. The **No** edge should point back to the draft.
- Inspect the question mark and the last character of each Chinese label at normal size. Clipping that appears only after export is worth reporting separately from a parse error.
- Switch between light and dark backgrounds. Record the renderer version, font and output format beside each result.

This is a comparison fixture. An entry in this list does not imply that it passed the check.

## Theming

Set CSS variables on the diagram or a parent element:

```css
.pele {
  --pele-bg: #fffcf0;
  --pele-fg: #100f0f;
  --pele-muted: #6f6e69;
  --pele-line: #100f0f;
  --pele-surface: #f2f0e5;
  --pele-surface-alt: #e6e4d9;
  --pele-border: #cecdc3;
  --pele-accent: #205ea6;
  --pele-font: sans-serif;
  --pele-radius: 4px;
}
```

Charts use `--pele-series-1` through `--pele-series-8` for series colors. See the [theming documentation](https://pele.run/theming) for the full variable list and font handling.

## FAQ

### Is Pele a drop-in visual clone of Mermaid.js?

No. Pele supports Mermaid syntax, but uses its own layout engine and visual style. Node positions, spacing, edge paths, and sizing can differ. Mermaid themes do not apply directly; use Pele's CSS variables instead. The [compatibility documentation](https://pele.run/compatibility) has the details.

### Does Pele support every Mermaid diagram type?

Pele supports every diagram type built into Mermaid 12.1.0. External Mermaid plugins such as ZenUML are not supported. Use the API's `supports()` function to check whether a diagram type is available.

### Can coding agents use Pele without a browser?

Yes. `render()` works in Node.js 20 or later with no DOM; label measurement falls back to a built-in width table. Use `mount()` only when you need browser layout adaptation, font reading, or zoom. See [Using Pele from coding tools](#using-pele-from-coding-tools).

### Can Pele be used outside Obsidian?

Yes. Pele is an open-source JavaScript library distributed on npm and can be used in browser applications, static sites, documentation tools, and agent integrations.

### How do I handle errors or untrusted diagrams?

Catch `PeleError` for parse and render errors, display error text with `textContent`, and read the [security documentation](https://pele.run/security) before rendering diagrams from untrusted users.

## Contributing

Suggestions are welcome. When proposing an addition, include:

- a working link;
- a one-line description of what the resource does;
- a short explanation of why it is useful to people using Pele;
- whether it is an official project, a community project, or an unshipped proposal.

Please keep entries concise, avoid duplicates, and place community projects in the most relevant section. Do not list a project as an integration until it actually uses Pele.

All links in this list were checked on 2026-12-07.
