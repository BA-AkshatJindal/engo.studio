# Third-Party Notices & Attributions

ENGO.STUDIO integrates and interfaces with open-source components from the **ArtCraft / Craft Suite** ecosystem (`github.com/storytold`). All integrated repositories listed below are dual-licensed under **`MIT OR Apache-2.0`**. You may choose either license when redistributing or modifying them, provided the original copyright and license notices are preserved.

## Audited ArtCraft / Craft Suite Repositories

| Repository | Commit (audited) | License | Role in ENGO.STUDIO |
|---|---|---|---|
| `https://github.com/storytold/craft-libs` | `f80a18a` | `MIT OR Apache-2.0` | Shared pure-Rust file format crates (`craft-pdf`, `craft-docx`, `craft-xlsx`, `craft-pptx`, `craft-svg`, `craft-csv`, `craft-markdown`, `craft-html`, `craft-rtf`, `craft-audio`, `craft-video`, `craft-lottie`, `craft-zip`, `craft-sniff`, `craft-mcp-server`) |
| `https://github.com/storytold/craft-ai-integrations` | `248976d` | `MIT OR Apache-2.0` | Unified MCP gateway pattern (`craft-ai-mcp`) |
| `https://github.com/storytold/pdfcraft` | `5843caa` | `MIT OR Apache-2.0` | PDF inspection, text extraction, merge/split/edit, scripting (`pdfcraft-cli`) |
| `https://github.com/storytold/wordcraft` | `18b2964` | `MIT OR Apache-2.0` | Word/document conversion & editing (`wordcraft-cli`) |
| `https://github.com/storytold/gridcraft` | `88c5a8e` | `MIT OR Apache-2.0` | Spreadsheet conversion & formula evaluation (`gridcraft-cli`) |
| `https://github.com/storytold/deckcraft` | `9b308ec` | `MIT OR Apache-2.0` | Presentation conversion & rendering (`deckcraft-cli`) |
| `https://github.com/storytold/photocraft` | `a12f180` | `MIT OR Apache-2.0` | Raster/PSD editing & batch export (`photocraft-cli`) |
| `https://github.com/storytold/vectorcraft` | `081a049` | `MIT OR Apache-2.0` | Vector/SVG/PDF editing & export (`vectorcraft-cli`) |

Full license texts (`LICENSE-MIT`, `LICENSE-APACHE`), `NOTICE`, and `ATTRIBUTION.md` for each upstream repository are retained in the corresponding upstream checkout (e.g. `/Users/mac/Projects/External/artcraft-src/<repo>/`). When distributing compiled sidecar binaries (`<app>-cli`), include the matching `LICENSE-MIT`, `LICENSE-APACHE`, and `NOTICE` files alongside the distribution package.
