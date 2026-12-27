# Unified architecture examples

Example unified architectures built with **unified-architecture-factory**. Each one
links customer-centric views from `productscape-examples` with portfolio-centric views from
`ea-examples`, and checks them against evidence. The templates,
generator and format reference are in the toolkit's README. This repository was
previously called `org-atlas-examples`.

| Unified architecture | Description |
| --- | --- |
| [Odido](_config/unified-architectures/odido/architecture.json) | The illustrative Odido productscape and portfolio view, linked, with synthetic evidence |
| [BUX](_config/unified-architectures/bux/architecture.json) | The illustrative BUX productscape, BUX portfolio view and ABN AMRO group portfolio view: a neobroker moving onto group platforms that are changing themselves. Linked, with synthetic evidence |
| [Katapull](_config/unified-architectures/katapull/architecture.json) | Nine productscapes of a commerce software group, with no portfolio view: which platform relies on which, and which customers they share. No evidence |
| [Adobe](_config/unified-architectures/adobe/architecture.json) | Five productscapes (Adobe for large companies and its four product families) and one illustrative portfolio view: which family relies on which, and what a plan for one shared foundation asks of each. No evidence |

## Build

Put the projects next to each other and build the views first:

```text
workspace/
  productscape-factory/   ea-factory/   unified-architecture-factory/
  productscape-examples/          python3 productscapes.py build ...   (productscape)
  ea-examples/                    python3 eascapes.py build --all      (portfolio view)
  unified-architecture-examples/
```

```sh
python3 unified.py list
python3 unified.py validate --all --strict
python3 unified.py build --all
python3 -m http.server 8000 --directory ..
```

Then open <http://localhost:8000/unified-architecture-examples/docs/>. Serve the workspace
root, not `docs/`, because the pages show the sibling sites. Over `file://` the frames
still load, but the address bar cannot follow navigation inside them.

## The evidence is synthetic

Odido and BUX each have their own generator in `tools/synthetic-evidence/`:
`generate_odido_evidence.py` and `generate_bux_evidence.py`. Each generator:

- reads the portfolio view's sources from `../ea-examples` and the links from
  `links.json`.
- uses a fixed seed, so it produces the same numbers on every run.
- plants a few contradictions on purpose, so every check has an example.

Rerun the generator after changing that organisation's applications or links. Every number it produces is
invented.
