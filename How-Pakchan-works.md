## ⚙️ How Pakchan works

Pakchan resolves changelogs using a layered, source-aware process rather than relying on a single package metadata field. Pakchan stores changelog source mappings in `data/mappings.json`, which is fetched from GitHub in the background, cached locally, and consumed by the app to resolve the correct source for each package. `data/mappings.json` has four top-level sections: `github`, `gitlab`, `release_pages`, and `custom`.

### Add a package mapping

- Use the [web form](https://dodog.github.io/pakchan/web/) to submit a package and changelog source.
- Or open a GitHub issue: [Create an issue](https://github.com/dodog/pakchan/issues/new?labels=submission&template=add-package.yml).

### General strategy

Every source type checks these first, in order:

1. Check `data/mappings.json` for a known mapping — a `github` or `gitlab` repo, a `custom` parser entry, or a `release_pages` URL.
2. Use local AppStream metadata (`/usr/share/metainfo`, `/usr/share/appdata`) for desktop apps, when available.
3. Resolve GitHub/GitLab repos directly from the package's own URL (pacman/AUR), or scan the package homepage for an upstream repo link.
4. Beyond that, each package source has its own last-resort fallback — see below. Pacman-repo packages simply report the changelog as unavailable; AUR, Flatpak, and Snap each have their own further fallback.

### Pacman packages

- Starts with `data/mappings.json` and local AppStream metadata.
- Reads package metadata from `pacman -Si` to get the upstream homepage, if not already known.
- Looks for a direct GitHub/GitLab URL in the package's homepage, then scrapes the homepage itself for an upstream repo link if needed.
- If nothing upstream can be resolved, Pakchan reports the changelog as unavailable, with a link to the package's homepage if one is known — there is no packaging-history fallback for regular repo packages.

This means Pakchan prefers real upstream release notes, and simply says "not found" (with a homepage link when possible) rather than guessing at a substitute source.

### AUR packages

- Starts with `data/mappings.json` and local AppStream metadata.
- Fetches the package homepage URL from the AUR RPC API, if not already known.
- Tries a direct GitHub/GitLab URL, then homepage-based repo discovery.
- If no upstream changelog can be resolved, falls back to the AUR package's own cgit commit log (`aur.archlinux.org/cgit`) — the PKGBUILD's git history.

AUR fallback data is treated as packaging commit history, not the upstream project's official changelog.

### Flatpak / Flathub

- Starts with `data/mappings.json`.
- Queries the Flathub REST API for release metadata and notes.
- If the API has no release notes, it parses the Flathub AppStream XML from the CDN.
- If Flathub still doesn't provide usable notes, it tries the app's homepage URL for upstream GitHub/GitLab release data.

### Snap packages

- Starts with `data/mappings.json`.
- Queries the Snap Store API for version/channel metadata (the Snap Store itself has no changelog field).
- For the actual changelog, it tries a list of candidate URLs in order — the snap's source-code link, issues link, and website link from the Store API, then `snap info`'s own website line — checking each for upstream GitHub/GitLab release data until one works.
- If none of them yield a changelog, Pakchan reports that the Snap Store doesn't provide release notes, with a link to the best candidate page it found.

### Custom parsers

For packages with edge-case sources, a `custom` entry in `data/mappings.json` can select one of these parser types:

- `mozilla` — Mozilla's product-details JSON API, used for Firefox/Thunderbird
- `filezilla` — FileZilla's `changelog.php` release page
- `text_file` — a plain text changelog file (also auto-detects Markdown-style headings and switches to the Markdown parser)
- `github_raw` — a raw changelog file served straight from GitHub, e.g. `CHANGELOG.md`
- `gitlab` — force GitLab-style release resolution for a given `host`/`repo`, bypassing the top-level `gitlab` mapping section

These custom entries let Pakchan interpret release notes that standard parsing would miss. Separately, a `release_pages` mapping simply points at a page to scrape with Pakchan's generic, best-effort release-notes scraper — useful for sites that don't fit any of the parser types above.
