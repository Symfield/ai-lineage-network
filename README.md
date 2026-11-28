# Frontier AI Lineage Network — v1.5

Interactive network and tables. Data as of 2026-11-28: 109 nodes, 236 edges, 109 sources, 39 uncertainty rows. See CHANGELOG.md for what changed and how each change was checked.

## What's in here

```
index.html             dashboard: Network / Timeline / Heatmap / Rankings / Concentration / Paradigm /
                       Control / Compute / Restraint / Stated goals / Anthropic IPO
nodes.csv  edges.csv  sources.csv  uncertainty.csv  events.csv  paradigm.csv      lineage dataset
paradigm_pending.csv   flagships released since the 2026-09-14 scoring (not re-scored)
governance.csv  compute.csv  restraint.csv  frameworks.csv  objectives.csv  ipo.csv   v1.5 channel tables
CHANGELOG.md
```

## Publish it (GitHub → Ghost), five steps

1. Create a new GitHub repository (public), e.g. `ai-lineage-network`.
2. Upload **everything in this folder** — all sixteen files sit flat at the repo root.
   (GitHub web UI: "Add file → Upload files" → "choose your files" → select all → Commit.)
3. Repo **Settings → Pages → Source: Deploy from a branch → main / (root) → Save**.
   After a minute your page is live at `https://YOURUSER.github.io/ai-lineage-network/`.
4. In Ghost, edit your page/post, add an **HTML card**, and paste:

   ```html
   <iframe src="https://YOURUSER.github.io/ai-lineage-network/"
           width="100%" height="820" style="border:none;border-radius:10px;"
           loading="lazy" title="Frontier AI Lineage Network"></iframe>
   ```

5. Publish. Updating the map later = just replacing the CSVs in the repo; the
   embed picks up changes automatically.

Note: opening `index.html` by double-clicking (file://) will show a load error —
browsers block CSV fetching from local files. Use GitHub Pages, or locally run
`python3 -m http.server` in this folder and open http://localhost:8000.

## Using the map

- **Channels** toggle edge classes: People / Founder lineage (derived) / Institutional /
  Money / Machines / Methods & models / Academic — matching the five-channel
  inheritance framing plus governance and academic training.
- **Entities** toggle node types (people, labs, parents, universities, funders, compute).
- **Force / Radial**: force-directed by default; radial places older institutions toward
  the center (radius = founding year) grouped by community sector.
- Click a node to isolate its relationships; the panel lists each edge with dates,
  description, and flags (derived / reported). Dashed lines = derived or reported-only.
- Logos load from each organization's favicon; people render as initials.

## Data rules preserved

Primitive vs derived edges are kept distinct (derived FOUNDER_LINEAGE edges carry their
primitive edge IDs and derivation rule). Evidence levels, date precision, and the
uncertainty log carry through. Baidu is intentionally edge-less pending lab-level
personnel documentation (U016). Three items remain flagged for re-verification before
freezing: DNNresearch terms (U011), Google's initial Anthropic date (U015), and the
NVIDIA–OpenAI LOI status (U017).
