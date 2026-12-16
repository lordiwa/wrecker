# Word lists (Spanish and English)

Used by `wargame_browser_sweep` to decide, with code and no model, whether a line of a page is in the other language
and whether a title word looks like a typo. Nothing here is modified: the files are the ones the npm packages ship.

| Language | Package | Version | Licence used | Files |
|---|---|---|---|---|
| English | `dictionary-en` | 4.0.0 | MIT AND BSD (SCOWL; the notices of its `license` file must travel with the data, verbatim) | `en/index.aff`, `en/index.dic`, `en/license` |
| Spanish | `dictionary-es` | 4.0.0 | MPL-1.1, chosen from "GPL-3.0 OR LGPL-3.0 OR MPL-1.1" (see `es/license`; the MPL text is `MPL-1.1.txt`, from the SPDX licence list) | `es/index.aff`, `es/index.dic`, `es/license` |
| Argentine Spanish | `dictionary-es-ar` | 2.0.0 | MPL-1.1, chosen from "GPL-3.0 OR LGPL-3.0 OR MPL-1.1" (same triple licence as `es`; see `es-ar/license`) | `es-ar/index.aff`, `es-ar/index.dic`, `es-ar/license` |

`nspell` 2.1.5 (MIT) reads them and `is-buffer` (MIT) is its dependency: their licence texts are in `licenses/`.

In the repository the files are read from `node_modules/dictionary-<lang>/`; the released plugin carries them here
(`dictionaries/<lang>/`), next to the bundle and never inside it. They are loaded on first use, not at server start.
