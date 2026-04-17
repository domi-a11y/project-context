# DataGuild — AI Collaboration Framework

A living guide for setting up AI-assisted development environments across customer engagements — regardless of stack, access model, or tooling preferences.

**→ [Open the tool](https://dataguild.github.io/framework)** *(once hosted on GitHub Pages)*

---

## What this is

DataGuild uses AI not just to write code faster — but to build and maintain the customer's **living project documentation**. Every project produces a context repository that becomes the source of truth: it captures business context, pipeline decisions, data definitions, meeting summaries, stakeholder agreements, and everything that happens on the project.

This tool is the team reference for:

- How to set up the AI development environment on a new customer engagement
- Which tools connect via MCP, which via REST API, which via proxy
- How to structure the context repo and which MD files to maintain
- How to provision Snowflake MCP access in four SQL steps
- How to generate all project config files and a customer-facing setup summary

---

## Using the tool

The tool is a **single HTML file** — no install, no build step, no server required.

**Option 1 — Open locally**
Download `index.html` and open it in any browser. Everything works offline except fonts (Google Fonts) and the `.docx` generator (unpkg CDN).

**Option 2 — Use the hosted version**
Visit the GitHub Pages URL (configure in repo Settings → Pages → deploy from `main`, root folder).

**Option 3 — Share with a colleague**
Send them the `index.html` file directly. They open it in any browser — no Claude account or subscription needed.

---

## The Build Your Own Environment (BYOE) wizard

The most useful part of the tool for day-to-day work. Answer 10 questions about the customer stack and get:

| Output | Description |
|--------|-------------|
| `.gitignore` | Context repo exclusion rules |
| `.code-workspace` | IDE workspace config pre-filled with stack settings |
| `config.json` | MCP config file for the selected tools |
| `.env` | Credential template for the selected tools |
| `CONTEXT.md` | Pre-filled with stack and documentation mission |
| `system-prompt.md` | Shared AI prompt with documentation-first mission |
| `tools.yaml` | MCP Toolbox config (BigQuery projects only) |
| Customer summary `.docx` | DataGuild-branded Word document ready to share with the customer |

Setups are saved in browser `localStorage` — they persist between sessions and can be edited or deleted.

---

## Repo structure

```
dataguild-framework/
├── index.html      ← the entire tool (HTML + CSS + JS, self-contained)
└── README.md       ← this file
```

---

## How to maintain

The file is organized with clear section dividers (`// ═══`). The main areas to edit:

### Framework content
All section text lives in the `SECTIONS` object (~line 255). Each key matches a sidebar nav item:

```javascript
const SECTIONS = {
  intro:       `...`,   // Introduction + why framing
  tools:       `...`,   // Tool ecosystem
  ides:        `...`,   // IDEs & editors
  repos:       `...`,   // Repo structure
  workspace:   `...`,   // Workspace
  mdfiles:     `...`,   // Context MD files
  dynamic:     `...`,   // Static vs dynamic
  permissions: `...`,   // Permissions
  mcp:         `...`,   // MCP servers
  'sf-mcp':    `...`,   // Snowflake MCP setup
  toolbox:     `...`,   // Toolbox & proxies
  apis:        `...`,   // API integrations
  ideext:      `...`,   // IDE extensions
  byoe:        `...`,   // Build your own env (generated dynamically)
};
```

> ⚠️ Sections use JavaScript backtick template literals. Any `${...}` inside the HTML content must be escaped as `\${...}` — otherwise the browser will try to evaluate them as JavaScript variables and crash the page.

### Generated config files
The `buildTech()` function (~line 1080) generates all downloadable files based on wizard answers. Edit this to change file templates, add new files, or adjust the SQL queries.

### Customer summary
The `buildCust()` function (~line 1175) generates the customer summary preview and the content sent to the `.docx` generator. Edit here to change what sections appear, how tools are described, or what access tables contain.

### Word document style
The `generateAndDownloadDocx()` function (~line 1270) generates the `.docx` using the `docx` library. The DataGuild style guide is defined at the top of this function:

```javascript
const FONT = 'Roboto';
const DG   = '4b0082';   // Title, H1, H2
const SUB  = '333333';   // H3, subtitles
const BLK  = '000000';   // Body text
```

### Colours and fonts (UI)
CSS variables are defined in the `:root` block at the top of the `<style>` section:

```css
:root {
  --dg:  #4b0082;   /* DataGuild purple — nav, headings, accents */
  --dgl: #f3eaff;   /* Light purple — backgrounds, badges */
  --sub: #333333;   /* Subtitle / H3 colour */
  ...
}
```

---

## External dependencies

The tool loads these from CDN at runtime:

| Dependency | CDN | Purpose |
|------------|-----|---------|
| Roboto | Google Fonts | UI font |
| IBM Plex Mono | Google Fonts | Code blocks |
| docx@8.5.0 | unpkg | Customer summary .docx generation |

To make the tool fully offline, download these and embed them — or replace the CDN links with locally hosted copies.

---

## DataGuild style guide (applied to all generated documents)

| Element | Font | Size | Colour |
|---------|------|------|--------|
| Title | Roboto | 23pt | #4b0082 |
| Heading 1 | Roboto | 18pt | #4b0082 |
| Heading 2 | Roboto | 16pt | #4b0082 |
| Heading 3 | Roboto | 13pt | #333333 |
| Normal text | Roboto | 12pt | #000000 |
| Bold text | Roboto | 12pt | #000000 |

---

## Contributing

1. Edit `index.html` directly
2. Test by opening the file in a browser
3. Commit and push — GitHub Pages redeploys automatically

No build process, no npm install, no CI needed.

---

## Pending / roadmap

- [ ] **Project Content Setup tool** — separate page for existing vs new project content checklists (business questions, entity dictionary, stakeholder map, data sources inventory, meeting summaries)
- [ ] **DataGuild branding alignment** — full brand review once shared by the team
- [ ] **Offline mode** — embed fonts and docx library for fully offline use

---

*DataGuild · AI Collaboration Framework · v1.0 · 2025*
