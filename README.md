# GraphMD

GraphMD shows a folder of markdown files as an Obsidian-style graph, connected by tags (for example `#tech`).

**Live:** https://shuhaibnc.github.io/graphmd/

## How to use

- **Desktop:** click **Open folder** and pick your notes folder, or drag and drop a folder onto the page.
- **Android:** folder picking does not work in Android browsers, so zip your vault first (Files app, long-press the folder, Compress/Zip), then click **Open vault .zip** and pick the zip. **Choose .md files** also works.
- Tags are read from inline `#tag` / `#nested/tag` and YAML frontmatter `tags:`. Notes connect through shared tag nodes.
- Adjust node size, text size, text fade threshold, link thickness, center force, repel force, link force, and link distance. Each tag group gets a random color (Shuffle colors re-rolls), tag nodes are white by default and can be recolored.
- Hovering only brightens a node; click or tap a tag node to focus its group. Searching a keyword filters the graph to matching and directly related nodes.
- Settings can be exported to and imported from a `graphmd-settings.json` file.
- Local graph view (depth 1/2/3), community detection with color-by-community, orphan-tag detection, and a timeline filter by note modified date.
- Export the visible graph as SVG, PNG, or JSON.

Files are read in your browser only. Nothing is uploaded anywhere.

## About

Single self-contained `index.html`, no build step, no dependencies. `deploy.py` publishes this folder to GitHub Pages.
