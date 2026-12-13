# DOM XSS Hunter — Burp Suite Extension

**DOM XSS Hunter** is a Burp Suite Pro extension (Montoya API, Java 21) that passively collects, actively discovers (lazy-loaded chunks & source maps), extracts (inline HTML `<script>`, event handlers, TypeScript/JSX/Vue/Svelte), statically analyzes JavaScript for **DOM XSS source → sink flows**, prepares compact AST slices for **HackerOne Hai** (or Burp Pro AI) triage, and generates **non-destructive DevTools canary tracers** to verify runtime reachability.

```text
  [1. Collect JS] ──▶ [2. Discover Lazy JS & .map] ──▶ [3. AST Taint Analysis]
                                                               │
                                                               ▼
  [6. Export / Burp Issues] ◀── [5. Verify in DevTools] ◀── [4. AI Triage (Hai)]
```

---

## 1. Build & Install

### Prerequisites
- **Burp Suite Professional** (Montoya API support; Burp Pro 2025.2+ for optional Burp AI)
- **JDK 21** (Gradle wrapper is included — no global Gradle install required)

### Build the Fat JAR

**Windows (PowerShell):**
```powershell
.\gradlew.bat shadowJar
```

**macOS / Linux:**
```bash
./gradlew shadowJar
```

Run tests anytime with:
```powershell
.\gradlew.bat test
```

The standalone JAR is generated at:
```text
build/libs/dom-xss-hunter-1.0.0.jar
```

### Load into Burp Suite Pro
1. Open Burp Suite Pro → **Extensions** → **Installed** → **Add**.
2. Set **Extension type** to **Java**.
3. Select `build/libs/dom-xss-hunter-1.0.0.jar` and click **Next**.
4. Open the **DOM XSS Hunter** tab in Burp's top tab bar.
5. *(Optional — only if you want built-in Burp AI in addition to Hai Web UI)*: enable Burp AI in Burp Settings and check **Use AI** next to **DOM XSS Hunter** under **Extensions → Installed**.

---

## 2. Step-by-Step Usage Guide

### Step 1 — Set Your Target Scope
DOM XSS Hunter mirrors Burp's **Target → Scope** tab live (`api.scope().isInScope(url)`).
1. Add your target domain(s) in Burp's **Target → Scope** tab.
2. Keep **In-scope only** checked in the DOM XSS Hunter file filter bar (and Settings).
3. Whenever you edit Burp's scope, the **Scope** column updates automatically.

> **Safety note:** Active lazy-chunk / source-map discovery **always** enforces Burp Target scope so the crawler never sends requests to out-of-scope domains.

---

### Step 2 — Collect JavaScript Files
You can gather JavaScript in three ways (duplicate content is automatically deduplicated by SHA-256):

- **Passive Capture (automatic):** Just browse the target through Burp Proxy. External JS/TS/JSX/Vue/Svelte bundles, inline `<script>` tags, `on*=` event handlers, `javascript:` URLs, `<iframe srcdoc>`, and template bindings (`v-html`, `[innerHTML]`, `{@html}`, `x-html`) are captured automatically. Binary/media assets (images, CSS, fonts, etc.) are filtered out before body decoding so proxy speed is unaffected.
- **Import Existing Traffic:** Click **Import History / Site Map** in the toolbar to pull all in-scope JS/HTML already sitting in Burp's Proxy history and Target site map.
- **Manual Send from Anywhere in Burp:** Right-click any request(s) in Proxy, Target, or Repeater →
  - **Send to DOM XSS Hunter** (adds to the Files table, ignoring `In-scope only`), or
  - **Send to DOM XSS Hunter & Analyze** (adds or resolves existing SHA matches and immediately queues forced analysis).

---

### Step 3 — Discover Lazy-Loaded Chunks & Source Maps *(Optional)*
Modern SPAs split routes and admin features into lazy-loaded chunks that only load when you visit them.

1. Click **Discover Lazy JS ▾** in the toolbar:
   - **Discover for Selected Files** — crawls from checked/highlighted files.
   - **Discover for All In-Scope Files** — crawls from every in-scope file currently captured.
2. Click **Stop Crawl** anytime to cancel an active run.

**What it discovers:**
- **Webpack 4/5** chunk maps (`__webpack_require__.p` + `__webpack_require__.u`)
- **Vite / Rollup** preloads & dynamic `import(...)`
- **Next.js** Pages Router (`_buildManifest.js` / `_ssgManifest.js`) & App Router RSC streams (`self.__next_f.push`)
- **HTML `<script type="importmap">`**, `<script src>`, `<link rel="modulepreload">`, Web Workers, and `importScripts()`
- **Source Maps** (`//# sourceMappingURL=...`, `SourceMap` / `X-SourceMap` headers, and inline base64 data URIs) — unpacks unminified original `.ts`/`.tsx`/`.js`/`.vue` files (skipping `node_modules` by default) and maps bundle findings back to original source lines.

---

### Step 4 — Run Static AST Taint Analysis
Choose which files to scan:
- **Analyze All:** Analyzes all currently visible files in the Files table. Automatically skips known third-party vendor libraries (jQuery, React, GTM, Sentry, New Relic, CDN libs) and minified bundles whose original source maps were already unpacked.
- **Analyze Selected:** Check rows via the **Select** checkbox (or highlight rows) and click **Analyze Selected**. This **forces** analysis even on vendor scripts or unpacked bundles when you explicitly want to inspect them.

> Minified files (without source maps) are automatically pretty-printed via Google Closure Compiler before analysis so line numbers and snippets are readable.

---

### Step 5 — Review & Filter Findings
Click any row in the **Findings** table (multi-select with `Ctrl`/`Shift` is supported) to inspect it in the right-hand panel:

- **Code tab:** Syntax-highlighted JS/TS with the sink line highlighted in **red** and taint-trace lines highlighted in **blue**. Toggle **Show Raw** to view original un-beautified bytes.
- **Finding & Trace tab:** Full metadata, severity/confidence, AI triage verdict card (once triaged), snippet, step-by-step source → sink trace, and remediation notes.
- **Verify (DevTools) tab:** Non-destructive runtime canary tracer & persistent Sources logpoint (see Step 7).
- **HTTP Request / HTTP Response tabs:** Native Burp Montoya editors showing the exact captured HTTP exchange.

**Filtering & Noise Control:**
- Filter findings by text, **Selected file only**, **Confirmed only**, Severity checkboxes (**High / Med / Low / Info**), **Hide FP**, and **AI Verdict** (`AI: All`, `AI: Untriaged`, `AI: TP + Review`, `AI: Likely TP`, `AI: Needs Review`, `AI: Likely FP`).
- Right-click one or more findings to:
  - **Toggle False Positive** (persisted per Burp project)
  - **Suppress File / URL Pattern...**, **Suppress This Sink in This File**, or **Suppress This Rule Globally** (managed under **Settings & Rules → Suppressions**)
  - **Report to Burp Issues (Pro)** manually

---

### Step 6 — Second-Stage AI Triage with HackerOne Hai Web UI
Instead of manually reading huge minified bundles, let DOM XSS Hunter extract compact **AST context slices** (~1–3 KB per finding: enclosing function + `>>>` sink / `*` trace lines + up to 3 referenced local helper/callback definitions) and triage them in **HackerOne Hai Web UI** (no API key or browser cookies required):

1. Filter the Findings table to what you want triaged (e.g., High + Med, Hide FP).
2. Click **AI Triage (Hai) ▾** in the toolbar:
   - **Hai Triage Workspace (Visible Findings)...** *(or **Selected Findings...**)* — opens a 2-tab workspace showing exact prompt size, batch splitting (`14 KB`, `22 KB` default, `36 KB`, or all-in-one), and a live preview.
   - Or right-click a single finding → **Copy Selected for Hai (1-Click)** (or click **Copy for Hai** in the Code tab header).
3. In Tab 1 (**1. Copy / Export Prompt for Hai**), click **Copy Batch to Clipboard** (or **Save All (.md)...** / **Save Slices (.json)...**) and paste the prompt into **HackerOne Hai Web UI**.
4. Copy Hai's reply, switch to Tab 2 (**2. Import Hai Verdicts** — or click **AI Triage (Hai) ▾ → Import Verdicts from Hai...**), click **Paste from Clipboard** → **Apply Verdicts**.
   - Surrounding chat prose, Markdown ```` ```json ```` blocks, and multi-batch pastes are parsed automatically.
   - Optionally check **Auto-mark LIKELY_FP as False Positive**.
5. Filter the Findings table to **`AI: TP + Review`** (or sort by the **AI Verdict** column to float **Likely TP** rows to the top).

> **Persistence:** Both imported Hai verdicts and manual `[FP]` marks are saved inside your active Burp project (`extensionData()`), so they survive **Analyze All** re-runs and Burp restarts.

*(Optional)* If you have Burp AI enabled and **Use AI** checked in Burp Extensions, you can also run **AI Triage (Hai) ▾ → Triage Visible / Selected with Burp AI (Pro)** directly inside Burp.

---

### Step 7 — Verify Reachability in Browser / DevTools (No XSS Payloads)
Once static analysis + Hai narrow a target down to a handful of real candidates, open the **Verify (DevTools)** tab (or right-click a finding) — DOM XSS Hunter automatically resolves the **Originating Page URL** (from parent HTML pages and HTTP `Referer` headers), generates a **benign alphanumeric canary** (`dxh_trace_...`), and extracts nearby query/storage/`event.data` parameter names:

1. **Fastest workflow — Burp Browser + DOM Invader (survives page reloads, zero Console re-pasting):**
   1. Click **Copy Canary** and paste it once into **Burp Browser → DOM Invader**'s canary box (turn DOM Invader **ON**).
   2. Click **Copy Canary URL** (or right-click the finding → **Copy Canary Test URL**) and open that single URL in Burp Browser.
   3. Because DOM Invader hooks sources → sinks *before* page JS executes, it catches both initial page-load and SPA flows immediately without re-crawling the site.
2. **External Browser / DevTools Console workflow:**
   - **In-page / SPA flows (`hashchange`, SPA routes, clicks, `postMessage`):** Click **Copy Tracer JS**, paste into **DevTools Console** on the originating page, and trigger the feature (for `location.hash` findings you can simply run `window.__dxhTriggerHash()` in Console to fire `hashchange` in-place without reloading!). When hit, Console prints a red **`[DOM XSS Hunter] CANARY HIT`** group with a clickable `console.trace()` stack trace. Run `window.__dxhRestore()` to unhook.
   - **Full page-load flows outside Burp Browser:** Check **Userscript (survives reload)** to wrap the tracer with `@run-at document-start` (for Tampermonkey/Violentmonkey pre-load hooking), or click **Copy Logpoint** and add a persistent **DevTools Sources** logpoint on the indicated file & line.

---

### Step 8 — Export Results & JS Files
Click **Export ▾** in the toolbar:

| Action | Output |
|---|---|
| **Export JSON Analysis Report (All / Selected)** | Structured `.json` with summary counts, file metadata, findings, traces, snippets, and `aiTriage` verdicts. |
| **Export Current JS File...** | Saves the focused JS file (beautified or raw). |
| **Export Selected / All JS Files to Folder...** | Saves files in a URL-mirrored tree (`<out>/<host>/<path>`, source-map originals under `<host>/_sourcemaps/`) plus `manifest.json`. |
| **Beautify minified JS on export** | Toggle in the Export menu to pretty-print minified files on disk (runs in the background off the UI thread). |

---

## 3. Settings, Custom Rules & Persistence

Open the **Settings & Rules** tab to customize behavior and click **Save Settings**:

| Setting | Default | What It Controls |
|---|---|---|
| **In-scope only** | ON | Captures/shows only URLs matching Burp's **Target → Scope**. |
| **Passive capture** | ON | Automatically collects JS/HTML flowing through Burp Proxy. |
| **Auto-analyze** | OFF | Automatically runs AST analysis on newly captured/discovered files. |
| **Auto-discover lazy chunks** | OFF | Queues active lazy-chunk crawling automatically on passive capture. |
| **Fetch & unpack source maps** | ON | Downloads in-scope `.map` files and unpacks original sources. |
| **Skip `node_modules` in source maps** | ON | Ignores third-party packages inside source maps. |
| **Skip vendor libraries on Analyze All** | ON | Skips jQuery/React/GTM/Sentry/CDN libs during bulk scans (override with **Analyze Selected**). |
| **Skip bundle when source map unpacked** | ON | Avoids duplicate findings by skipping the minified bundle once its original sources are unpacked. |
| **Track / Downgrade storage sources** | ON / ON | Tracks `localStorage`, `sessionStorage`, and `document.cookie` and downgrades them by 1 severity level. |
| **Strict guard & protocol filtering** | ON | Suppresses guarded flows (`startsWith('https://')`, `protocol === 'https:'`, constant allowlists, safe regexes, `wholeUrl` self-reloads). |
| **Beautify minified JS before analysis** | ON | Pretty-prints minified JS via Closure Compiler before AST analysis. |
| **Report tentative sinks** | OFF | Reports sinks with dynamic values even when no tainted source is proven (higher noise). |
| **Report confirmed Med/High to Burp Issues** | ON | Registers `CERTAIN`/`FIRM` Med/High findings in Burp's Dashboard (skips `[FP]`, suppressed, and AI `LIKELY_FP`). |
| **Crawl depth / delay / max requests / max file KB** | `3` / `150ms` / `200` / `5120 KB` | Rate limits and safety budgets for active discovery and analysis. |

### Custom Rules (`Rules (JSON)`)
Edit `sources`, `storageSources`, `nonSources`, `sanitizers`, `propagators`, and `sinks` directly in the **Rules (JSON)** editor, then click **Apply Rules** (or **Load JSON...** / **Export JSON...** / **Reset Defaults**).

### What Persists Where
- **Global across Burp projects** (`api.persistence().preferences()`): Settings, custom `rules.json`, and Suppression rules.
- **Per Burp project** (`api.persistence().extensionData()`): Manual `[FP]` marks and imported **Hai / Burp AI verdicts**.

---

## 4. Troubleshooting / FAQ

- **Why did "Analyze All" mark a file as `Skipped`?**
  It matched a known third-party vendor library, exceeded `Max JS file size`, or already had its `.map` original sources unpacked. Select the file and click **Analyze Selected** to force-analyze it.
- **Why didn't the DevTools Console tracer catch a finding?**
  If the sink runs during initial page load, pasting into Console happens *after* execution. Use the **Sources Breakpoint / Logpoint** shown in the **Verify (DevTools)** tab and reload the page, or verify with Burp's **DOM Invader**.
- **How do I remove the DevTools Console hooks?**
  Run `window.__dxhRestore()` in DevTools Console (or reload the page).
- **Will re-running "Analyze All" wipe my Hai verdicts or `[FP]` marks?**
  No — findings are matched by deterministic fingerprint (`fileSha256 | ruleId | line | sink`), so your verdicts and `[FP]` flags are automatically restored from `TriageStore`.
