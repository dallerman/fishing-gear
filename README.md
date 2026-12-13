# Fishing gear

Dagfinn's fishing and camping gear list as a single HTML page, with trip presets, weights and a budget for planned purchases.

Home Assistant pulls these files into `/config/www/gear/` with the Downloader integration and shows them in a Webpage card at `/local/gear/index.html`.

## Fly tying

The fly tying inventory lives in its own folder, `fly-tying/`, separate from the gear list:

- `fly-tying/index.html`: the inventory and the fly tying shopping list
- `fly-tying/start.html`: loads the page with a cache-busting timestamp

In Home Assistant the Downloader puts them in `www/fly-tying`, so the Webpage dashboard points at `/local/fly-tying/start.html`.
