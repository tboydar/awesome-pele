# Awesome Pele

A curated list of tools, plugins, and resources for [Pele](https://pele.run/), the dependency-free Mermaid renderer.

> This list is not an official Obsidian project.

## Contents

- [About Pele](#about-pele)
- [Official resources](#official-resources)
- [Community tools and integrations](#community-tools-and-integrations)
- [Getting started](#getting-started)
- [Theming](#theming)
- [FAQ](#faq)
- [Project structure](#project-structure)
- [Contributing](#contributing)

## About Pele

Pele is an open-source JavaScript library that renders [Mermaid](https://mermaid.js.org/) diagrams to SVG. It is small, synchronous, has no runtime dependencies, and uses CSS variables for colors and fonts. Pele was developed for [Obsidian](https://obsidian.md/), but can be used in any web application.

Highlights:

- Supports every diagram type built into Mermaid 12.1.0.
- Renders synchronously with `render()` or mounts responsive diagrams with `mount()`.
- Adapts diagram layout to narrow containers instead of only scaling the output.
- Supports selective registration and lazy loading to reduce the initial bundle size.
- Uses CSS variables, so color and font changes can apply without re-rendering.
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

## Community tools and integrations

Community projects are listed for discovery; evaluate each project before use.

- [dsh-pele](https://github.com/hesheng01/dsh-pele) — DeepSeek Harness plugin for inline diagram cards with SVG and PNG downloads.
- [dsh-pele-plugin](https://github.com/yyyyaaa/dsh-pele-plugin) — DeepSeek Harness plugin that validates Mermaid source with Pele and renders themeable SVG cards in chat.
- [Pele Board](https://github.com/ossianravn/pele-agent-plugin) — live browser diagram board for Claude Code and Codex, updated by coding agents as work progresses.
- [pele-skill](https://github.com/jpmanson/pele-skill) — agent skill that renders Mermaid diagrams to SVG with Pele and no browser dependency.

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

### Can Pele be used outside Obsidian?

Yes. Pele is an open-source JavaScript library distributed on npm and can be used in browser applications, static sites, documentation tools, and agent integrations.

### How do I handle errors or untrusted diagrams?

Catch `PeleError` for parse and render errors, display error text with `textContent`, and read the [security documentation](https://pele.run/security) before rendering diagrams from untrusted users.

## Project structure

```text
.
└── README.md    # This curated list
```

## Contributing

Suggestions are welcome. When proposing an addition, include:

- a working link;
- a one-line description of what the resource does;
- a short explanation of why it is useful to people using Pele.

Please keep entries concise, avoid duplicates, and place community projects in the most relevant section.
