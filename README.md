# Enterprise AI Practices Playbook

A practical decision guide for enterprise AI: practices covering the outcome to pursue, the downside of leaving each unaddressed, and the technologies and Red Hat-aligned solutions that make it operational.

Built as a **single static page** — no build step, no framework, no dependencies.

## Running the site

You need any static file server. The simplest is the one included:

```sh
python3 server.py          # serves http://127.0.0.1:8000
python3 server.py 3000     # any port works
```

Then open <http://127.0.0.1:8000>.

> **Note:** don't open `index.html` directly in the browser (`file://`). The page fetches `data/practices.json` at load time, and browsers block that request on `file://` URLs — you'll see "Practice data could not be loaded." Always serve over HTTP.

Any other static server works too, e.g. `python3 -m http.server` or `npx serve`.

## Project layout

| Path | Purpose |
| --- | --- |
| `index.html` | The whole app — markup, styles, and JavaScript in one file |
| `data/practices.json` | All playbook content (the only thing you edit to change practices) |
| `assets/` | Static assets (Red Hat logo) |
| `server.py` | Optional dev server with correct MIME types and no caching |

## Editing practices

Everything on the cards comes from `data/practices.json`:

```json
{
  "id": 1,
  "area": "Data",
  "title": "Gather and process customer feedback",
  "technology": "MLflow, observability, EvalHub",
  "solution": "AI Incubator",
  "solutionarea": "Agentic Ops",
  "relatedId": 2,
  "relatedTitle": "Evaluations are production foundations",
  "description": "...",
  "details_link": ""
}
```

`details_link` is optional per practice: set it to a page under `details/` (e.g. `details/30-multi-tenancy.html`) and the card shows a link to it; leave it empty (`""`) and no link is rendered.

Rules the app enforces on load:

- `practices` must be a non-empty array.
- Every `relatedId` must point at an existing practice `id`.
- `area` must be one of the five known areas (see below) — anything else renders without a colour.

Areas and their colours (defined in the `colours` map near the top of the `<script>` in `index.html`):

| Area | Colour |
| --- | --- |
| Data | `#0066cc` blue |
| Hardware | `#f4c145` yellow |
| Model | `#6753ac` purple |
| Platform | `#3a9d5d` green |
| Security | `#c9190b` red |

After editing the JSON, just refresh the browser — no rebuild. (The dev server sends `Cache-Control: no-store`, so you always see the latest content.)

## Using the site

- **Search** — filters live as you type. Matches are case-insensitive substrings across title, technology, solution area, description, and area.
- **Area filters** — the coloured buttons under the search box; colours match the practice card headings. Combine with search.
- **Related practice** — each card links to a connected practice; if the target is filtered out, the view resets so the link always resolves.
- **Technology and solution mapping** — expandable section on each card showing the `technology` and `solutionarea` fields.
- **Details link** — cards whose practice has a non-empty `details_link` show a "Read the full practice" link next to the related practice.

## License

[CC BY-SA 4.0](LICENSE) — Creative Commons Attribution-ShareAlike 4.0 International.
