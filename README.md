# Fishing gear

Dagfinn's fishing and camping gear list as a single HTML page, with trip presets, weights and a budget for planned purchases.

Home Assistant pulls these files into `/config/www/gear/` with the Downloader integration and shows them in a Webpage card at `/local/gear/index.html`.

`fly-tying.html` is the fly tying inventory (hooks, beads, dubbing, thread, flash, feathers), linked from the tab bar. Add `fly-tying.html` and `fly-tying-start.html` to the Downloader as well, and point the Webpage card at `/local/gear/fly-tying-start.html`, which loads the page with a cache-busting timestamp like `start.html` does for the gear list.
