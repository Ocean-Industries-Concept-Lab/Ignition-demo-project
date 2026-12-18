# Ignition-demo-project

The demos, templates and tutorials that can be installed from the OpenBridge module's pages in the
Ignition 8.3 gateway. Users install only the items they need, and nothing is installed
automatically. Each item is a self-sufficient Ignition project. `kind` decides its page:

| Folder       | `kind`     | Gateway page           |
| ------------ | ---------- | ---------------------- |
| `demos/`     | `demo`     | OpenBridge > Demos     |
| `templates/` | `template` | OpenBridge > Templates |
| `tutorials/` | `tutorial` | OpenBridge > Tutorials |

An installed project is never overwritten. Ignition 8.1 gateways have none of these pages.

```text
demos/<name>/       runnable applications
templates/<name>/   inheritable projects used as a parent
tutorials/<name>/   guided examples
scripts/            builds and tests the release bundle
```

## Add an item

1. Create a folder under `demos`, `templates` or `tutorials` containing a complete project, with
   `project.json` at its root. Copy any shared style classes it needs.
2. Add `item.json`:

   ```json
   {
     "id": "my-item",
     "kind": "template",
     "title": "My template",
     "description": "Shown on the item's card.",
     "projectName": "OpenBridge_my_template",
     "runnable": false,
     "image": "preview.png",
     "imageAlt": "Describes the preview image"
   }
   ```

   `kind` must match the root folder (`demo`, `template` or `tutorial`). `id` uses lowercase
   letters, digits and hyphens. `projectName` uses letters, digits and underscores. Both must be
   unique. `image`, `imageAlt`, `tags` and `docsUrl` are optional, but an image needs `imageAlt`.
   `docsUrl` must start with `https://`; it is shown as a link on the item's card
   ("Follow the tutorial" for a tutorial, "Read the docs" otherwise).
   `order` (optional, a whole number from 1) sets the item's place among the items of its kind on
   the Gateway's page: lowest first, then items without `order`, each group by `id`. Give a tutorial
   the number it has in the docs' list of tutorials.

   A `runnable` item is installed with its inheritable flag off. `tags` is the path of a tag export
   in the item's `tags/` folder. An item with tags must be runnable. Its tags are imported into the
   `OpenBridge_demo` provider and its bindings are pointed there.

   All items share that provider, and tags that already exist are kept. Give a new item's tags a
   folder of their own, or tags with the same path as another item's are silently left out.
   Changing a tag here does not change it on gateways that already have it. For an item with tags,
   the module asks the user to confirm the install and explains how to remove the provider.
3. Check it. Only files tracked by git are packaged, so `git add` the item first:

   ```bash
   python3 -I scripts/test_build_catalog.py
   python3 -I scripts/build_catalog.py --version local --out /tmp/openbridge-content
   ```

   The **Check** workflow runs both on every pull request, and checks that every JSON file parses.

4. Run the **Release** workflow, then pin the new release in the module's
   `gateway/build.gradle.kts`. The item reaches users with the next module release.

## Release assets

- `OpenBridge_content_<version>.zip` holds the catalog and every item. The module bundles it.
- `OpenBridge_demo_<version>.zip` is the full demo as a directly importable project.

## Develop an item on a local gateway

The repo root is not a project, and Ignition 8.3 ignores a symlinked project folder. Keep the
checkout outside the gateway's projects folder and sync the item into it after each `git pull`:

```bash
rsync -a --delete \
  --exclude=/project.json --exclude=/item.json --exclude=/tags/ --exclude=/preview.png \
  demos/full-demo/ /usr/local/ignition/data/projects/<project>/
```

`--delete` removes anything in the target that is not in the repo, including unsaved Designer
work. `project.json` is excluded so the gateway's own project settings survive, so copy it once
when creating the project and set `inheritable` to `false` for a runnable project. Then scan the
projects.
