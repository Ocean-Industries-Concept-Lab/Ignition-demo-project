# Tutorials

Add each tutorial as its own folder, for example `tutorials/first-screen/`. The folder must be a
complete Ignition project with `project.json` at its root, plus an `item.json` with
`"kind": "tutorial"`. See the root `README.md` for the fields.

The steps a learner follows live on docs.openstudio.no, not in the project; point `docsUrl` at that
page. `first-screen/` is the worked example: an almost empty start view, the OpenBridge stylesheet
and the `font` and `text-color` style classes, and simulated tags in their own folder
`Tutorials/<id>` so they never collide with another item's tags in the `OpenBridge_demo` provider.

## Conventions

A tutorial must run from one click on **Install**: no parent project, nothing set up by hand.
`first-screen/` and `pid-flow/` are the examples.

- Copy `stylesheet/` and all the `font/*` and `text-color/*` style classes unchanged from
  `first-screen/`, even the ones the views do not use.
- Put the tags in `tags/tags.json`, in the folder `Tutorials/<id>`. A value the learner changes is
  a memory tag; a value that moves by itself is an expression tag.
- A tutorial with connector diagrams needs a medium palette in
  `no.openstudio.openbridge/medium-palette/` (for example copied from `demos/full-demo`). Without
  it the project has only the grey Neutral medium, and filled pipes are hard to tell from empty
  ones.
- Add a `Finished` view the learner can compare with.
- Add a `preview.png` cropped from the finished screen, with `image` and `imageAlt` in
  `item.json`, or its card on the Tutorials page has no picture.
