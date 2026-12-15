# approval-stamp-mcp

Put your own stamp (seal, signature image) on a PDF or image, by hand, inside AI chat apps (Claude, ChatGPT) as an [MCP App](https://github.com/modelcontextprotocol/ext-apps).

The agent only opens the app. **It cannot place a stamp**: you read the document and put each stamp down yourself, which is the point — stamping becomes one more review of the content.

![stamping a PDF](docs/stamp.png)

## Install

No account or sign-in. Endpoint: `https://hughqlee.com/mcp/stamp`

- **Claude** (web, desktop, mobile): Settings → Connectors → **Add custom connector** → name `Approval Stamp`, URL `https://hughqlee.com/mcp/stamp`. Then turn it on in a chat under **+** → Connectors.
- **ChatGPT**: Settings → Apps → Advanced settings → turn on **Developer mode**, then create an app with the MCP server URL above and authentication **None**.
- **Claude Code**: `claude mcp add --transport http approval-stamp https://hughqlee.com/mcp/stamp`
- **Codex and other MCP clients**: add it as a remote (Streamable HTTP) MCP server. The interactive UI shows only in hosts that support MCP Apps.

Guide: [hughqlee.com/mcp/stamp](https://hughqlee.com/mcp/stamp/) · [Privacy policy](https://hughqlee.com/mcp/stamp/privacy) · [Terms](https://hughqlee.com/mcp/stamp/terms) · [한국어 README](README.ko.md)

## How it works

- Open, paste or drop a PDF or image (PNG, JPEG, WebP) in the app. Pages render with pdf.js in the browser.
- Add your stamp image (photo or scan is fine: the paper background, white or off-white, is made transparent and the image is cropped).
  It is kept in the app's browser storage (`localStorage`) and is **never sent to the server or the agent**.
  Some hosts give each conversation its own storage (Claude does), so a new chat asks for the stamp again.
- Hover shows a preview; click to stamp. Drag to move, corner handle to resize, `Delete` to remove, `Ctrl+Z` to undo. Size is set in mm.
- A counter shows how many pages you have actually scrolled through.
- Export (via `ui/download-file`):
  - PDF: the original PDF with the stamp images added (pdf-lib). Text stays text; rotated pages are handled.
  - Image: same size and format (JPEG stays JPEG, otherwise PNG).
- Download names stay literal (`결재 문서-stamped.pdf`): Claude saves the last segment of the `uri` as written, so it is
  not percent-encoded. The download call waits up to 10 minutes, because Claude's confirmation dialog has no time limit.
- Hosts without `ui/download-file` (some Claude surfaces) get a result panel instead. A sandboxed iframe can show and
  copy an image but cannot save or copy a PDF, so:
  - The stamped pages are always shown as ~200 dpi images to right-click save or copy (`clipboardWrite` permission).
  - **Send PDF to chat** / **Send pages as images** (`ui/message`) appear only when the host accepts that content.
    Claude documents `ui/message` as text only, at most 8,000 characters, so they are never offered in Claude.
  - The panel shows the host name and what it supports, to make reports from real hosts exact.
- Unless the user presses a "send to chat" button, the agent only gets a one-line summary after export ("3 stamps on pages 1, 2"), never the document or the stamp.
- English / Korean and light / dark follow the host until the user toggles them.

Not supported: encrypted / password-protected PDFs (refused), PDF form filling. Digitally signed PDFs open with a warning,
because adding a stamp invalidates the existing signature.

Scanned PDFs (CCITT fax, JBIG2, JPEG 2000 images) render with pdf.js's plain-JS decoders, which `build.mjs` bundles in:
pdf.js normally uses WebAssembly or a dynamic import for them, and the default MCP Apps CSP blocks both.

## Tools

| Tool | Purpose |
| --- | --- |
| `open_stamp` | Opens the stamp app. There is deliberately no tool to place stamps. |

## Privacy

The document and the stamp images never leave the browser: not to this server, not to the AI model. After export the model gets one line
(how many stamps on which pages). The server has no database and keeps nothing. Full policy: [hughqlee.com/mcp/stamp/privacy](https://hughqlee.com/mcp/stamp/privacy).

## Develop

```sh
npm install
npm test          # builds the UI, checks the MCP server, runs the browser test (needs Playwright + Chromium)
node test/screenshot.cjs   # regenerates docs/*.png
```

`npm run build` bundles `src/ui.js` (with pdf.js, pdf-lib and the Korean CMaps) into one HTML string at `lib/ui-html.js`,
which `lib/server.js` serves as `ui://stamp/app.html`. pdf.js runs its worker on the main thread because the default
MCP Apps CSP blocks worker scripts and fetch.

## Directory listing

- Public pages (guide, privacy, terms, icon) live in `site/` and are copied to `public/mcp/stamp/` by `npm run build`.
- Listing screenshots: `node test/listing-shots.cjs` writes `docs/listing/*.png` (PNG, 2000px wide, app area only).
- MCP Registry: `server.json` (`io.github.hughqlee/…`). `.github/workflows/publish-mcp.yml` publishes it (Actions → Run workflow, or push a `v*` tag).
  Keep the version in `server.json`, `package.json` and `lib/server.js` in step; the server test checks it.
- ChatGPT domain check: set the `OPENAI_APPS_CHALLENGE` build variable in Cloudflare (Worker → Settings → Build → Variables)
  to the token from the OpenAI portal and redeploy; the build writes it to `/.well-known/openai-apps-challenge`.
  The Worker only answers under `/mcp/stamp`, so this path also needs a route (`hughqlee.com/.well-known/openai-apps-challenge`).

## Deploy

Cloudflare Workers (free plan is enough). Address: `config.js` (`ORIGIN` + `BASE`); keep `routes` and
`assets.run_worker_first` in `wrangler.jsonc` in step with it.

- `worker.js` → `lib/edge.js`: answers only at `BASE`, limits each IP to 300 requests a minute
  (Workers Rate Limiting binding), sends a browser that opens the endpoint to the guide, and serves the
  app's HTML (about 3.5 MB) from a template learned from the SDK's first reply for each protocol version and
  request shape: building it per request takes about 25 ms of CPU, and the free plan allows 10 ms.
- `public/` (built) is served as static assets; the guide sits at `BASE + "/"`.
- `npm run dev` runs it locally (`http://localhost:8787/mcp/stamp`); `npm run deploy` deploys with your Cloudflare login.
- Or connect the repository in the Cloudflare dashboard (Workers Builds): build command `npm run build`,
  deploy command `npx wrangler deploy`. Pushes to `main` then deploy automatically.
