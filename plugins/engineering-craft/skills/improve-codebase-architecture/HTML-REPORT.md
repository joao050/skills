# HTML Report Format (Antigravity Edition)

Write the standalone HTML report to `<Artifact Directory Path>/scratch/architecture-review.html` and link it via `[architecture-review.html](file:///...)` alongside your Markdown artifact summary.

## Scaffold

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <title>Architecture Review — {{repo name}}</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script type="module">
      import mermaid from "https://cdn.jsdelivr.net/npm/mermaid@11/dist/mermaid.esm.min.mjs";
      mermaid.initialize({ startOnLoad: true, theme: "neutral", securityLevel: "loose" });
    </script>
    <style>
      .seam { stroke-dasharray: 4 4; }
      .leak { stroke: #dc2626; }
      .deep { background: linear-gradient(135deg, #0f172a, #1e293b); }
    </style>
  </head>
  <body class="bg-stone-50 text-slate-900 font-sans">
    <main class="max-w-5xl mx-auto px-6 py-12 space-y-12">
      <header>...</header>
      <section id="candidates" class="space-y-10">...</section>
      <section id="top-recommendation">...</section>
    </main>
  </body>
</html>
```

## Candidate Card Anatomy

Each candidate `<article>` includes:

- **Title:** Short action title (e.g., *"Collapse Playlist Sync Pipeline behind a single Gateway Seam"*).
- **Badges:** Strength (`Strong` = emerald, `Worth exploring` = amber, `Speculative` = slate) + dependency category (`in-process`, `local-substitutable`, `ports & adapters`, `mock`).
- **Files:** Monospace list of involved files.
- **Before / After Visuals:** Two side-by-side columns (~320px tall) using Mermaid `flowchart` (with quoted node labels when parentheses/brackets appear!) or clean Tailwind/SVG mass diagrams showing shallow pass-throughs vs. a consolidated deep module.
- **Problem:** One crisp sentence.
- **Solution:** One crisp sentence.
- **Wins:** Short bullets (≤ 6 words each) framed in **leverage**, **locality**, and **seam testability**.
- **ADR Callout (optional):** Amber callout only when revisiting an existing ADR is genuinely warranted.

## Vocabulary Discipline

Use strictly: **module**, **interface**, **implementation**, **depth**, **deep**, **shallow**, **seam**, **adapter**, **leverage**, **locality**.
