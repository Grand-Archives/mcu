# CLAUDE.md

**Always respond to the user in Brazilian Portuguese (pt-BR)**, regardless of the language of the conversation, an issue/PR or a file being discussed.

Shared GrandArchives rules (layout, i18n core, how a page works, adding a language) live in the org-level `../CLAUDE.md` and the `add-language` skill.

## What this is

"MCU sem maratona": a static fan guide (unofficial) published on GitHub Pages at `https://grand-archives.github.io/mcu/`, on push to `master`.

Specific files: `site/assets/img/` is for language-independent images (none today); `site/i18n/pt-BR/data.js` documents its schema at the top of the file.

## Conventions

- The credits/sources block and the unofficial-fan-project/rights notice (footer) live in `footer.notice`, `footer.sources` in `ui.json` and `sources` in `data.js`.
- Ids (title/profile ids such as `ultimato` or `ciclope`, the `#historia` / `#explorar` section anchors) are language-independent keys that come from the Portuguese data; they are never translated, so every language shares the same ids, array lengths and URLs.
- Branch `master`. Never add AI-attribution trailers (`Co-Authored-By`, `Claude-Session`, "Generated with...") to commits or PRs.
