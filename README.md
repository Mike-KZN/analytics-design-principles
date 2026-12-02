# Analytics Design Principles

A tool-neutral framework for designing dashboards, reports and AI-assisted analytics that people trust and use.

The site has five views:

- **Principles**: rules grouped into nine areas. Each rule says why it matters, what to do and what to avoid.
- **Chart chooser**: the best chart for each type of question.
- **Sector examples**: one worked dashboard each for insurance, banking, healthcare and retail.
- **Checklists**: requirements, design review, performance and AI features.
- **About**: scope, how to use the framework and how to contribute.

Version 0.1.0 (draft), last reviewed 2 December 2026.

## Scope

This framework covers how analytics is **designed**. Platform architecture, AI governance and cost or credit management live in the separate Snowflake reference architecture work.

## How the site works

- `index.html`: one self-contained page (HTML, CSS and JavaScript, with no build step and no dependencies).
- `data/framework.json`: all content (meta, areas, principles, charts, checklists, sectors, sources).

To change content, edit `data/framework.json` and open a pull request. When a review is done, update `meta.last_reviewed` and `meta.version`.

### Principle record

```json
{
  "id": "story-01",
  "area": "story",
  "title": "Lead with the answer",
  "rule": "One-sentence rule.",
  "why": "Why it matters.",
  "do": ["…"],
  "dont": ["…"],
  "example": {"sector": "insurance", "text": "Optional worked example."}
}
```

`area` must match an id in `areas`. `example.sector` must match an id in `sectors`.

## Preview locally

The page loads its data with `fetch`, so serve the folder over HTTP rather than opening the file directly:

```bash
python -m http.server 8000
# then open http://localhost:8000
```

## Publish on GitHub Pages

1. Push this folder to a GitHub repository.
2. Go to **Settings → Pages**, choose **Deploy from a branch**, then select `main` and `/ (root)`.
3. The site appears at `https://<user>.github.io/<repo>/`.

The `.nojekyll` file tells GitHub Pages to serve the files as they are.

## Licence

- **Content** (principles, checklists, examples, `data/framework.json`, docs): [CC BY 4.0](LICENSE-CONTENT.md)
- **Code** (`index.html`): [MIT](LICENSE)

## Disclaimer

This is illustrative guidance, not a design for a specific organisation. Tool-specific notes describe common features; check your own platform's documentation before relying on them.
