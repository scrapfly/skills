# Changelog

## 2.0.0 (2026-12-05)

### Breaking changes

- The plugin lives in `plugin/`: the skills moved from `skills/` to `plugin/skills/`, and the Claude, Cursor, Grok and
  Gemini manifests with them. A link to a raw file under `skills/...` now points to `plugin/skills/...`.
- A Gemini extension installed from git must be installed again: the extension is now the `plugin/` directory, published
  as the `scrapfly-skills.tar.gz` asset of each release.
- The `scrapfly-rpa` skill is removed.

### Added

- The `axtree` format in the scraper, crawler and SDK skills.
- A Cursor plugin manifest, a Gemini extension, the plugin icon, the privacy policy link and the MIT license.
- The CLI skill documents `scrapfly feedback` and when an agent files a report.

### Changed

- `asp` is named `unblocker` across the skills, and the MCP tool names are the current ones.
- `public_tor_pool` is documented beside `tor` for the MCP tools.
- The scraper, crawler, alerting and SDK skills' docs and examples follow the API.

## 1.0.0 (2026-08-26)

- First release of the Scrapfly agent skills.
