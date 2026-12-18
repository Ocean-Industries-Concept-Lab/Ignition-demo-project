# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

This repository holds the **Ignition 8.3 projects** offered on the OpenBridge module's Demos, Templates and Tutorials pages.
Each folder under `demos/`, `templates/` and `tutorials/` is one self-sufficient project with its
own `project.json` and an `item.json` describing it. See `README.md` for adding an item and for
syncing one into a Gateway's projects folder. The repo root is not a project.

`scripts/build_catalog.py` builds the release bundle from git-tracked files, and
`python3 -I scripts/test_build_catalog.py` tests it. The "source" of each item is the tree of
JSON/CSS/Python resource files that the Gateway loads into memory and serves as a **Perspective**
web app. Editing a file on disk does nothing until the Gateway re-scans the project (see workflow
below).

The app is a maritime/industrial HMI built largely from **OpenBridge**, **automation**, and
**navigation-instruments** Perspective component modules (tanks, valves, motors, pumps, compasses,
gauges).

## Adding an item

An item must run from one click on **Install** on the Gateway's OpenBridge page: no parent
project, nothing set up by hand. The installer never overwrites an existing project: ask before
removing an installed one, it may hold someone's work. Use the **`ignition-add-item` skill** to
build an item and test it in the module through a local bundle.

## Editing → seeing your change (critical workflow)

The Gateway serves Perspective from resources **loaded in memory**, not from disk per request. After
editing any resource on disk you MUST force a project scan, then reload the client:

```bash
curl -s -X POST http://localhost:8088/data/api/v1/scan/projects \
  -H "X-Ignition-API-Token: $(cut -d= -f2- .env.local)"
```

- Token is in `.env.local` (gitignored); the header value is the whole string after the first `=`,
  including its `claude:`/`Postman:` prefix. Success = HTTP 200 with a JSON scan-status body.
- Then reload the running page (an already-open client holds the OLD view until reloaded):
  `http://localhost:8088/data/perspective/client/<project>/<page>` — use the Playwright MCP
  `browser_navigate` + `browser_take_screenshot` to verify.
- Do NOT `touch` files and wait for the periodic scan, edit via the Gateway Web UI, or hand-edit a
  resource.json `lastModificationSignature` (the scan recomputes it).
- The **`ignition-scan-projects` skill** covers this in full — use it after any resource edit.
- If a client page shows **"Trial Expired"** (2-hour trial), use the **`ignition-reset-trial` skill**.
- `./restart_gateway.sh` does a full Gateway restart (`../../../ignition.sh restart`) — only needed
  for module/config-level changes, not resource edits. It works only when this repo is checked out
  directly under the Gateway's `data/projects/` folder.

## Resource layout

Inside an item folder, Ignition modules own the top-level folders
(`com.inductiveautomation.perspective`, `com.inductiveautomation.vision`,
`com.inductiveautomation.mcp`). Perspective is where nearly all the work happens:

- `views/` — the screens. Each view is a folder with `view.json` (the component tree),
  `resource.json` (metadata), and a `thumbnail.png`. Pages live under `views/Page/*`; the shared
  left menu and top header under `views/Docks/*`.
- `page-config/config.json` — the URL→view routing table and the shared docks (menu, header). A new
  page needs both a view under `views/Page/` AND an entry here.
- `style-classes/` — named reusable CSS bundles (see below).
- `stylesheet/stylesheet.css` — project-wide raw CSS; mostly thin, delegates to theme tokens.
- `session-props/props.json` — session config; note `theme: "light-cool"`.

Each `resource.json` carries a `lastModificationSignature` content hash — **omit it** when creating
resources by hand; the Gateway recomputes it on scan.

## view.json structure

A `view.json` is a nested component tree. Every component node has `meta.name`, `position`
(`x`/`y`/`width`/`height` for coord containers), `type` (e.g. `automation.digital-valve.digital-valve`,
`openbridge.manual.card`, `ia.container.flex`), and `props`. Containers hold `children`. Layout is
either absolute (`ia.container.coord`) or flex (`ia.container.flex`).

Note (from project memory): OpenBridge valve/motor/pump active state is `open`/`on`, which renders
**white** under the `light-cool` theme — these components have no color prop for the active state.

## Style classes

A style class name **is its folder path** under `style-classes/` (folder `font/body/` → class
`font/body`). A class is a leaf folder with `style.json` (camelCase CSS in `base.style`, optional
`variants` for pseudo-states) + `resource.json`. Intermediate folders (`font/`, `text-color/`) are
grouping only.

The idiom: combine **one `font/*`** (typography only) with **one `text-color/*`** (color only),
space-separated, in a component's `style.classes` string. When restyling, **replace** the class
string — don't stack a new font onto legacy `Title/*`/`Page/*`/`Menu/*` classes that bundle
typography+color+structure. Use the **`ignition-style-classes` skill** for lookups and creating
classes (it has the exact `resource.json` template).

## MCP / Gateway API

`.mcp.json` registers an `ignition` HTTP MCP server at `http://localhost:8088/data/mcp/testing`
(auth via `X-Ignition-API-Token`). Custom Gateway-side MCP tools live under
`com.inductiveautomation.mcp/tools/<ToolName>/onToolCalled.py`.
