# Awesome Pele

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

[English](README.md) | 繁體中文

一份精選清單，收錄 [Pele](https://pele.run/) 的工具、整合與資源。Pele 是 Obsidian 團隊開發、零執行期相依的 Mermaid 渲染器。內容涵蓋 coding agent 技能、命令列渲染工具、編輯器外掛，以及靜態網站與 Markdown 流程的建置時整合。

Pele 會把 [Mermaid](https://mermaid.js.org/) 圖表渲染成 SVG。它體積小、同步執行、沒有執行期相依，並以 CSS 變數控制顏色與字型。[Obsidian 1.15](https://obsidian.md/changelog/2026-11-02-desktop-v1.15.0/) 已把 Pele 作為內建的 Mermaid 渲染器。

> 本清單不是 Obsidian 官方專案。社群專案僅供探索，使用前請自行評估。

## 目錄

- [關於 Pele](#關於-pele)
- [官方資源](#官方資源)
- [在 coding tool 中使用 Pele](#在-coding-tool-中使用-pele)
- [Agent 技能、CLI 與 coding tool 外掛](#agent-技能cli-與-coding-tool-外掛)
- [Obsidian 外掛](#obsidian-外掛)
- [建置時與文件整合](#建置時與文件整合)
- [Markdown 與內容流程](#markdown-與內容流程)
- [應用程式、預覽器與 UI 元件](#應用程式預覽器與-ui-元件)
- [附加元件、版面與移植](#附加元件版面與移植)
- [採用動態](#採用動態)
- [文章與指南](#文章與指南)
- [快速開始](#快速開始)
- [主題設定](#主題設定)
- [常見問題](#常見問題)
- [貢獻](#貢獻)

## 關於 Pele

Pele 是一個開源 JavaScript 函式庫，能把 Mermaid 圖表渲染成 SVG。它最初為 [Obsidian](https://obsidian.md/) 開發，但可用於任何網頁應用程式或 Node.js 程序。

重點：

- 支援 Mermaid 12.1.0 內建的所有圖表類型。
- 以 `render()` 同步渲染，或以 `mount()` 掛載可隨容器調整的圖表。
- 會依窄容器調整版面，而不只是縮放輸出。
- 支援選擇性註冊與延遲載入，以縮小初始 bundle。
- 使用 CSS 變數，顏色與字型變更不必重新渲染。
- `render()` 可在沒有瀏覽器的 Node.js 中執行；無法使用 canvas 時，文字量測會退回內建寬度表。
- 會過濾連結與樣式、跳脫圖表文字，並限制來源與輸出大小；渲染不受信任的圖表前，請先閱讀安全性文件。

## 官方資源

- [Pele 文件](https://pele.run/) — 介紹、安裝、範例與功能總覽。
- [Pele GitHub](https://github.com/obsidianmd/pele) — 原始碼、issue 與貢獻資訊。
- [Playground](https://pele.run/playground) — 互動式編輯器，可試打 Mermaid 原始碼並查看 Pele 輸出。
- [Examples](https://pele.run/examples) — 支援的圖表類型與範例語法。
- [API 參考](https://pele.run/api) — `render()`、`mount()`、進入點、延遲載入與錯誤處理。
- [主題設定](https://pele.run/theming) — CSS 變數、字型、class 與系列色盤。
- [相容性](https://pele.run/compatibility) — 支援的圖表類型與和 Mermaid 的差異。
- [安全性](https://pele.run/security) — 不受信任圖表、錯誤、連結、樣式與圖示的處理指引。
- [npm 套件](https://www.npmjs.com/package/pele) — 套件資訊與安裝說明。
- [Releases](https://github.com/obsidianmd/pele/releases) — 版本說明與版本歷史。
- [GitHub topic：pele](https://github.com/topics/pele) — 標記為 `pele` 的公開儲存庫。

## 在 coding tool 中使用 Pele

Pele 很適合 coding agent，因為 `render()` 是同步的、可在沒有瀏覽器的 Node.js 中執行，而且圖表無法解析或繪製時會拋出帶有 `code`、`line`、`column` 的 `PeleError`。Agent 可以先渲染 `.mmd` 檔、讀取錯誤位置、修正原始碼，再重試，最後才把圖表呈現給人看。

以下腳本會在 Node.js 中把 Mermaid 檔渲染成 SVG。我們以 `pele` 1.13.0、Node 25 實測；套件要求 Node.js 20 以上。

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

輸出的 SVG 是自我完整的，並保留後備顏色（`var(--pele-bg, #fff)` 等），因此可以單獨開啟。嵌入頁面後，就能用 CSS 變數套用主題。

Agent 整合的實務建議：

- 當產出目標是 SVG 或 HTML 檔時，優先實際渲染並檢查圖表，而不是只留下 Markdown fence。若 GitHub、Obsidian 或其他宿主本來就會渲染，則保留 fence。
- 把 `PeleError.line` 與 `column` 傳回給模型；不要只回報「圖表無效」。
- 如果單一腳本或 CLI 就夠用，就不要包成 MCP server。[pele-skill](https://github.com/jpmanson/pele-skill) 專案明確建議不要把一次 render 呼叫包進 MCP server。
- 選擇圖表類型前，先用 `supports()` 或 `detectType()` 檢查；並記得不支援 ZenUML 等 Mermaid 外掛。

## Agent 技能、CLI 與 coding tool 外掛

| 專案 | 功能 | 適用工具 |
| --- | --- | --- |
| [pele-skill](https://github.com/jpmanson/pele-skill) | Agent 技能，透過 `render.mjs` 把 Mermaid 渲染成 SVG 或 HTML，不需要瀏覽器、Puppeteer 或 MCP server。 | Claude Code、Hermes Agent、OpenCode |
| [Pele Board](https://github.com/ossianravn/pele-agent-plugin) | 本機瀏覽器上的即時看板，會隨 agent 工作更新圖表；伺服器以 Pele 驗證每張圖，並把行列錯誤傳回 agent。 | Claude Code、Codex |
| [diagramist](https://github.com/beshoysabri/diagramist) | CLI 與 VS Code 擴充，會同時用 Mermaid.js 與 Pele 檢查圖表，完全在本機執行、不連網。 | Claude Code、Gemini CLI、Antigravity CLI、Codex、CI |
| [@ahmedelgabri/pele-cli](https://github.com/ahmedelgabri/pele-cli) | 提供 `pele check` 驗證、`pele render` 輸出 SVG、Markdown fence 擷取與適合 CI 的結束碼。 | 任何 shell、CI（Node 22.4+） |
| [@simhozebs/pele-cli](https://github.com/SimHoZebs/pele-cli) | 輕量 CLI，把 Mermaid 渲染成 SVG 或 PNG。 | 任何 shell（Node 20+） |
| [dsh-pele](https://github.com/hesheng01/dsh-pele) | DeepSeek Harness 外掛，提供 `pele_draw` 工具、內嵌圖表卡片與 SVG/PNG 下載。 | DeepSeek Harness |
| [dsh-pele-plugin](https://github.com/yyyyaaa/dsh-pele-plugin) | DeepSeek Harness bundle，在 host 端以 Pele 驗證 Mermaid，並在對話中渲染可套主題的卡片。 | DeepSeek Harness |
| [dsh-pele-mermaid](https://github.com/Farewe1ll/dsh-pele-mermaid) | DeepSeek Harness 網頁客戶端外掛，用 Pele 渲染明確的 `mermaid` fence。 | DeepSeek Harness |
| [mmd-viz](https://github.com/phil65/mmd-viz) | 把 Mermaid 轉成零 JavaScript 的動畫 SVG，適合 README 與文件；由 Pele 驅動。 | CLI、靜態文件 |
| [Cursor statechart skill](https://github.com/cursor/plugins/blob/main/pstack/skills/statechart/references/render.md) | Cursor 官方外掛儲存庫中的技能，會用 Pele 渲染 `.mmd` 圖表，並把 `PeleError` 細節回報給操作者。 | Cursor |
| [pele.el](https://github.com/LuciusChen/pele.el) | Emacs 套件，可編輯 Mermaid 並以 Pele 即時預覽 SVG；支援 Org 與 Markdown，不需要 Mermaid CLI 或瀏覽器。 | Emacs |
| [agent-shell-mermaid.el](https://github.com/regadas/agent-shell-mermaid.el) | 在 `agent-shell` buffer 中以 Pele 行內渲染 Mermaid fence，失敗時退回 `mmdc`。 | Emacs agent-shell |

## Obsidian 外掛

Obsidian 1.15 以後預設以 Pele 渲染 Mermaid。以下外掛在其上增加編輯、匯出或比較流程。

- [Advanced Mermaid](https://github.com/indubyagee/advanced-mermaid) — 為 `mermaid` 與 `pele` 區塊提供行內編輯器、主題感知預設樣式與 SVG/PNG 匯出，使用 Pele 1.12.0。僅限桌面版。
- [Auto Beautiful Mermaid](https://github.com/rxdxxxx/obsidian-auto-beautiful-mermaid) — 在筆記中比較 Beautiful、Pele 與 Mermaid.js 版面，並可為每張圖選擇渲染器。
- [Volcanic](https://github.com/kenroy/volcanic) — 視覺化拖放 Mermaid 編輯器，即時預覽由 Pele 渲染；存回一般的 `mermaid` 區塊。
- [Pele Editor](https://github.com/alexhallajian/pele-editor-releases) — 在 Obsidian 中為 Pele 渲染的圖表套用樣式、動畫與匯出，並把樣式寫回 Mermaid 區塊。
- [LexiSide](https://github.com/kimahtio/lexiside) — 單字側邊面板，其字彙地圖在可用時以 Pele 渲染，否則退回 Obsidian 內建渲染器。

## 建置時與文件整合

在建置時把 Mermaid fence 渲染成靜態 SVG，瀏覽器就不必載入渲染器 JavaScript。

| 專案 | 功能 | 生態 |
| --- | --- | --- |
| [pele-x](https://github.com/t128n/pele-x) | `mdast-pele`、`astro-pele` 與 `starlight-pele`：建置時渲染，可選用平移與縮放。 | Astro、Starlight、mdast、remark、Sätteri |
| [@aaron212/astro-pele](https://github.com/Aaron-212/astro-pele) | 以 Pele 渲染 Mermaid 的 Astro 與 Sätteri 整合。 | Astro |
| [vitepress-pele](https://github.com/suveshmoza/vitepress-pele) | 以 Pele 渲染 Mermaid 的 VitePress Markdown 外掛。 | VitePress |
| [vitepress-plugin-pele](https://github.com/miswanting/vitepress-plugin-pele) | 在建置時以 Pele 渲染 Mermaid、零客戶端 JavaScript 的 VitePress 外掛。 | VitePress |
| [docusaurus-theme-pele](https://github.com/kywk/docusaurus-kit) | 以 Pele 渲染 Mermaid、支援 CSS 變數主題的 Docusaurus 主題。 | Docusaurus |
| [slidev-addon-pele](https://github.com/arthurbm/slidev-addon-pele) | 用 Pele 而非 Mermaid.js 繪製 Mermaid 區塊的 Slidev addon。 | Slidev |
| [@lumeland/plugin-pele](https://www.npmjs.com/package/@lumeland/plugin-pele) | 在建置時以 Pele 渲染 Mermaid 的 Lume 外掛。 | Lume |
| [@kawapress/plugin-mermaid](https://github.com/kawapress/kawapress) | 由 Pele 渲染 Mermaid，支援縮放與原始碼檢視。 | KawaPress |
| [@mdsvex/plugin-diagram](https://github.com/pngwn/MDsveX) | 在建置時以 Pele 繪製 mermaid fence，或在瀏覽器用 Mermaid.js。 | mdsvex / Svelte |
| [@seminar/plugin-pele](https://github.com/kris7t/seminar) | 在 Seminar 簡報中以 Pele 渲染 Mermaid 圖表。 | Seminar |
| [@quartz-community/obsidian-flavored-markdown](https://github.com/quartz-community/obsidian-flavored-markdown) | 以 Pele 渲染 Mermaid fence、符合 Obsidian 標記的 Quartz 轉換器。 | Quartz |

## Markdown 與內容流程

| 專案 | 功能 | 生態 |
| --- | --- | --- |
| [@pele-markdown/core](https://github.com/yue1123/pele-markdown) | `markdown-it-pele`、`marked-pele`、`remark-pele` 共用的建置時渲染器；輸出 SVG，零客戶端 JavaScript。 | markdown-it、marked、remark |
| [comark-pele](https://github.com/farnabaz/comark-pele) | 以 Pele 渲染 Mermaid 的 parse 外掛與元件。 | Comark、HTML、ANSI、Vue、React、Svelte、Angular |
| [streamdown-pele](https://github.com/farnabaz/streamdown-pele) | 以 Pele 渲染 Streamdown 的 mermaid 程式碼區塊。 | Streamdown |
| [@maxtune/streamdown-pele](https://github.com/MaxtuneLee/streamdown-pele) | Streamdown 的 Pele 整合。 | Streamdown |
| [@mirrordown/remd-mermaid-pele](https://github.com/mirrordown/mirrordown) | 以 Pele 把 mermaid 區塊渲染成行內 SVG 的 rehype 外掛。 | rehype |
| [@mirrordown/mdit-mermaid-pele](https://github.com/mirrordown/mirrordown) | 以 Pele 把 mermaid 區塊渲染成行內 SVG 的 markdown-it 外掛。 | markdown-it |
| [@mirrordown/sat-mermaid-pele](https://github.com/mirrordown/mirrordown) | 以 Pele 把 mermaid 區塊渲染成行內 SVG 的 Sätteri 外掛。 | Sätteri |
| [@docs.plus/extension-mermaid](https://github.com/docs-plus/docs.plus) | 以 Pele 把 Mermaid 區塊即時繪製成 SVG、按需載入的 Tiptap 擴充。 | Tiptap |
| [mdi2esm](https://github.com/nbaxp/mdi2esm) | 整合常用外掛的 markdown-it 包裝；預設以 Pele 渲染 Mermaid。 | markdown-it |
| [@typstream/mermaid](https://github.com/ikramhasan/typstream) | 在引擎 worker 中以 Pele 繪製 Mermaid，讓頁面、HTML、PDF 與 DOCX 保持一致。 | Typstream |
| [@riebeckite/plugin-mermaid-pele](https://github.com/Rerurate514/riebeckite) | 為 Riebeckite 的 Mermaid 區塊提供伺服器端 Pele 渲染。 | Riebeckite |

## 應用程式、預覽器與 UI 元件

- [kate-md-preview](https://github.com/ChenZhongPu/kate-md-preview) — 獨立的 GitHub 風格 Markdown 即時預覽器，以 Pele 渲染 Mermaid、支援 KaTeX，並整合 KDE Kate。
- [@tooee/mermaid-pele](https://github.com/gingerhendrix/tooee) — 可選用的 Mermaid fence 渲染器，把 Pele SVG 畫成終端機圖片。
- [paseo-plugin-pele](https://github.com/sojuhub/paseo-plugin-pele) — 在 Paseo 對話中把 Mermaid 與 Pele 區塊渲染成可互動 SVG。
- [@bobril/pele](https://github.com/bobril/pele) — Bobril 框架的 Pele Mermaid 圖表元件，另有 `@bobril/mdx-pele` 程式碼區塊安裝器。
- [@bigmistqke/canon-plugin-pele](https://github.com/bigmistqke/skills) — 把 canon 的推導過程畫成 Mermaid 文字或 Pele 渲染的 SVG。
- [mmd-viz](https://github.com/phil65/mmd-viz) — 為 GitHub README 與靜態文件產生具樣式、可動畫的 SVG，支援明暗主題。
- [Markdown Preview Enhanced](https://github.com/shd101wyy/markdown-preview-enhanced) — 除 `mermaid` 外也支援 `pele` 程式碼區塊，由 Pele 渲染並取用頁面主題顏色。VS Code。
- [Raycast Pele](https://github.com/raycast/extensions/tree/master/extensions/pele) — Raycast 擴充，可把選取文字、剪貼簿或編輯器中的 Mermaid 渲染成主題化 PNG/SVG，並提供 `generate-diagram` 工具。
- [Eos](https://github.com/campfireshuffle/eos) — 儲存在瀏覽器、由 Pele 渲染的本機優先 Mermaid 編輯器，可讓 agent 透過 WebMCP 操作。
- [Pele Editor 線上版](https://peleeditor.com) — 線上 Mermaid 編輯器，提供即時 Pele 預覽與 SVG/PNG/JPG/WebP/PDF 匯出，不需帳號。
- [plannotator](https://github.com/backnotprop/plannotator) — agent 工作區，以 Pele 作為 Mermaid fence 的第二渲染引擎，失敗時退回 Mermaid.js。
- [holocron](https://github.com/remorses/holocron) — 以 Vite 外掛形式提供的開源 Mintlify 替代品；在瀏覽器中以 Pele 渲染頁面圖表。
- [logseq-pele](https://github.com/b-yp/logseq-pele) — Logseq 外掛，以 Pele 渲染 `mermaid` 與 `pele` 區塊，支援主題適配與 SVG/PNG 匯出。

## 附加元件、版面與移植

- [pele-animate](https://github.com/dkdev24/pele-animate) — 以 Pele 為基礎的後處理器，提供帶圖示的逐步動畫圖表。
- [pele-interactive](https://github.com/tim5wang/pele-interactive) — 為 Pele SVG 加上節點高亮、脈動、邊流動與點擊事件的互動層。
- [pele-layout-circular](https://github.com/AndrewBroz/pele-layout-circular) — Pele 的環形版面：節點排在圓上，箭頭沿圓弧走。
- [pelers](https://github.com/farhnkrnapratma/pelers) — Pele 的 Rust 移植版，支援 Node.js、Bun 與瀏覽器。仍是早期 alpha。

## 採用動態

以下為公開提案與採用討論，並非已發布的整合；它們顯示哪些專案正在評估 Pele。

- [AsyncAPI website：以 Pele 取代 Mermaid](https://github.com/asyncapi/website/issues/5874)
- [Comark：以 Pele 取代 Beautiful Mermaid](https://github.com/comarkdown/comark/issues/590)
- [Apache Maka：以 Pele 取代 Mermaid.js](https://github.com/apache/maka/issues/6257)
- [Vercel Streamdown：新增 Pele 作為 Mermaid 渲染器](https://github.com/vercel/streamdown/issues/686)
- [Hermes Agent：考慮以 Pele 作為桌面版 Mermaid 渲染器](https://github.com/NousResearch/hermes-agent/issues/145052)
- [pluk markdown-preview：使用 Pele，並以 Mermaid.js 作為後備](https://github.com/pluk-inc/markdown-preview/issues/537)
- [Miro 社群：支援以 Pele 渲染 Mermaid](https://community.miro.com/ideas/support-pele-for-rendering-mermaid-diagrams-29697)

## 文章與指南

- [用 Pele 在 Starlight 文件加入 Mermaid 圖表](https://hideoo.dev/notes/starlight-add-mermaid-diagrams-using-pele) — Astro/Starlight 設定與 Pele 主題套用。
- [Pele 讓 Mermaid 圖表快到可以即時呈現](https://dev.to/vishalmysore/pele-makes-mermaid-diagrams-fast-enough-to-be-live-so-i-built-an-ontology-viewer-that-runs-in-a-pph) — 以 Pele 同步渲染打造的本體檢視器。

## 快速開始

安裝套件：

```sh
npm install pele
```

把 Mermaid 原始碼渲染成 SVG 字串：

```ts
import { render } from 'pele';

const { svg } = render(`flowchart LR
  A[Mermaid text] --> B[SVG]`);

document.querySelector('#diagram').innerHTML = svg;
```

在瀏覽器中，可用 `mount()` 渲染到元素、從 CSS 讀取字型，並依容器寬度調整版面：

```ts
import { mount } from 'pele';

mount(document.querySelector('#diagram'), text);
```

也可以從 CDN 載入 Pele：

```html
<script src="https://cdn.jsdelivr.net/npm/pele@1/dist/pele.global.js"></script>
<script>
  for (const el of document.querySelectorAll('pre.mermaid')) {
    pele.mount(el, el.textContent);
  }
</script>
```

正式環境請固定精確版本，並為 script 標籤加上 Subresource Integrity 屬性。`@1` 會追隨最新的 1.x 版本。

若想縮小初始 bundle，可只註冊需要的圖表類型，或延遲載入：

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

進入點細節、選項與錯誤處理請見 [API 參考](https://pele.run/api)。

## 比較兩種渲染器的小圖

將同一份 [Mermaid 流程圖](https://mermaid.js.org/syntax/flowchart.html) 放進編輯器預覽與文件建置流程。這張圖刻意混用中英文，方便對照字型和排版。

```mermaid
flowchart LR
  A["草稿 Draft"] --> B{"已審核 Approved?"}
  B -->|Yes| C["發布 Publish"]
  B -->|No| A
```

- 先數三個節點與三條有向邊。`No` 的箭頭應該回到「草稿」。
- 比對預覽和匯出的 SVG，查看問號與每個中文標籤的最後一個字有沒有被截斷。若只有匯出的圖出錯，請把它和語法解析失敗分開記錄。
- 切換明暗背景，記下渲染器版本、字型和輸出格式。

這張圖供讀者自行測試。收錄在清單中不代表該工具已通過這項檢查。

## 主題設定

在圖表或父元素上設定 CSS 變數：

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

圖表使用 `--pele-series-1` 到 `--pele-series-8` 作為系列色。完整變數清單與字型處理請見[主題設定文件](https://pele.run/theming)。

## 常見問題

### Pele 是 Mermaid.js 的視覺複製品嗎？

不是。Pele 支援 Mermaid 語法，但使用自己的版面引擎與視覺風格。節點位置、間距、邊線路徑與尺寸都可能不同。Mermaid 主題不會直接套用；請改用 Pele 的 CSS 變數。[相容性文件](https://pele.run/compatibility)有詳細說明。

### Pele 支援所有 Mermaid 圖表類型嗎？

Pele 支援 Mermaid 12.1.0 內建的所有圖表類型。不支援 ZenUML 等外部 Mermaid 外掛。可用 API 的 `supports()` 檢查某個圖表類型是否可用。

### Coding agent 可以在沒有瀏覽器的情況下使用 Pele 嗎？

可以。`render()` 可在 Node.js 20 以上的環境執行，不需要 DOM；文字量測會退回內建寬度表。只有在需要瀏覽器版面調整、讀取字型或縮放時，才需要使用 `mount()`。請見[在 coding tool 中使用 Pele](#在-coding-tool-中使用-pele)。

### Pele 可以在 Obsidian 以外使用嗎？

可以。Pele 是發布在 npm 的開源 JavaScript 函式庫，可用於瀏覽器應用程式、靜態網站、文件工具與 agent 整合。

### 如何處理錯誤或不受信任的圖表？

用 `PeleError` 捕捉解析與渲染錯誤，以 `textContent` 顯示錯誤文字，並在渲染不受信任的使用者圖表前閱讀[安全性文件](https://pele.run/security)。

## 貢獻

歡迎提出建議。新增項目時請包含：

- 可用的連結；
- 一行說明該資源的功能；
- 簡短說明它對 Pele 使用者為何有用；
- 標明它是官方專案、社群專案，或尚未發布的提案。

請保持精簡、避免重複，並把社群專案放在最相關的章節。專案尚未實際使用 Pele 前，請不要把它列為整合。

本清單所有連結於 2026-12-07 檢查。
