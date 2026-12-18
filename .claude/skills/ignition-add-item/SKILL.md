---
name: ignition-add-item
description: Use when adding a new demo, template or tutorial item to this repo (a folder under demos/, templates/ or tutorials/), or when testing an item in the OpenBridge module on a local Gateway before release. Triggers on "add a tutorial", "new tutorial", "new demo", "new template", item.json, preview.png, local bundle, build_catalog.py, build_and_deploy.sh, demoContentBundle, "install the tutorial".
---

# Add an Item and Test It in the Module

## Overview

An item must run from one click on **Install** on the Gateway's OpenBridge page: no parent
project, nothing set up by hand. `tutorials/first-screen/` and `tutorials/pid-flow/` are the
worked examples; copy from them.

The `item.json` fields, tag rules and release steps are in the root `README.md` ("Add an
item"). The tutorial conventions are in `tutorials/README.md`. Read both; this skill is the
checklist, not a copy of them.

## Checklist: build the item

1. Create the folder under `demos/`, `templates/` or `tutorials/` with `project.json` at its
   root, and `item.json` (fields in `README.md`).
2. Copy `stylesheet/` and **all** the `font/*` and `text-color/*` style classes unchanged from
   `tutorials/first-screen/`, even the ones the views do not use.
3. Tags: in `tags/tags.json`, inside a folder of their own, `Tutorials/<id>` of the
   `OpenBridge_demo` provider. A value the learner changes is a **memory** tag; a value that
   moves by itself is an **expression** tag. An item with tags must be `runnable`.
4. Connector (P&ID) diagrams: copy a medium palette into
   `no.openstudio.openbridge/medium-palette/` (e.g. from `demos/full-demo`). Without it only
   the grey Neutral medium exists, and filled pipes look like empty ones.
5. A `Finished` view the learner can compare with.
6. A `preview.png` cropped from the finished screen, with `image` and `imageAlt` in
   `item.json`. Without it the card on the Gateway's page has no picture.

## Checklist: test it in the module

The module bundles a pinned release of this repo, so a new item only reaches a Gateway through
a local bundle:

1. `git add` the new files: `build_catalog.py` packs only tracked files.
2. Run the tests and build the bundle:

   ```bash
   python3 -I scripts/test_build_catalog.py
   python3 -I scripts/build_catalog.py --version local --out <dir>
   ```

3. In the openbridge-perspective repo:

   ```bash
   ./build_and_deploy.sh -PdemoContentBundle=<dir>/OpenBridge_content_local.zip
   ```

4. If the project is already installed on the Gateway, remove it first: the installer never
   overwrites an existing project. **Ask the user before removing it**; it may hold their work.
5. Install it from the Gateway's OpenBridge page and open its views (scan and reload as in the
   `ignition-scan-projects` skill if you edit resources afterwards).

## Reaching users

Only after the **Release** workflow and a pin of that release (with its sha256) in
openbridge-perspective's `gateway/build.gradle.kts`. The **Check** workflow runs the catalog
tests, a catalog build and a JSON parse check on every pull request.
