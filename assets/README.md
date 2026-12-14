# Brand assets

`icon.png` (512 × 512) is Lokated's app icon, the same file served at www.lokated.com/images/logo-512.png. Copies sit inside each plugin, because plugin manifests point at a path inside the plugin: `plugins/lokated/.claude-plugin/icon.png` for Claude (the only image in that folder, as the directory asks) and `openai/lokated/assets/icon.png` for ChatGPT. There's no SVG here: Claude's plugin directory only accepts SVG files from Verified organizations. A 1200 × 630 GitHub social preview isn't made yet.
