# ENGO.STUDIO — ArtCraft Tools Catalog (GitHub-Only)

All **17 ArtCraft tools** and **2 core libraries** stay **in GitHub** (`MIT OR Apache-2.0`) so your Mac uses **0 MB** for source code. ENGO.STUDIO downloads only the ready-made tool binary you ask for when you need it, keeps idle memory at **0 MB**, and lets you uninstall any tool anytime.

## Core Libraries (Shared Pure-Rust Formats & MCP Gateway)
- **craft-libs**: https://github.com/BA-AkshatJindal/craft-libs (upstream: `storytold/craft-libs`)
- **craft-ai-integrations**: https://github.com/BA-AkshatJindal/craft-ai-integrations (upstream: `storytold/craft-ai-integrations`)

## Packs & Tools

### 1. Office & Documents (`office`)
| Tool | CLI Binary | Your GitHub Repo | Formats |
|---|---|---|---|
| **PdfCraft** | `pdfcraft-cli` | https://github.com/BA-AkshatJindal/pdfcraft | PDF, PNG, TXT, JSON |
| **WordCraft** | `wordcraft-cli` | https://github.com/BA-AkshatJindal/wordcraft | DOCX, PDF, ODT, RTF, HTML, MD, TeX, TXT, PNG |
| **GridCraft** | `gridcraft-cli` | https://github.com/BA-AkshatJindal/gridcraft | XLSX, XLSM, XLS, XLSB, ODS, CSV, TSV, JSON, HTML |
| **DeckCraft** | `deckcraft-cli` | https://github.com/BA-AkshatJindal/deckcraft | PPTX, DeckCraft, PDF, PNG, JPG, GIF, TXT, MD |

### 2. Graphics, Vector & UI (`design`)
| Tool | CLI Binary | Your GitHub Repo | Formats |
|---|---|---|---|
| **PhotoCraft** | `photocraft-cli` | https://github.com/BA-AkshatJindal/photocraft | PSD, PSB, PNG, JPG, WebP, TIFF |
| **VectorCraft** | `vectorcraft-cli` | https://github.com/BA-AkshatJindal/vectorcraft | VectorCraft, SVG, PDF, EPS, PNG |
| **DesignCraft** | `designcraft-cli` | https://github.com/BA-AkshatJindal/designcraft | DesignCraft, IDML, PDF, PNG |
| **LightCraft** | `lightcraft-cli` | https://github.com/BA-AkshatJindal/lightcraft | DNG, CR2, NEF, ARW, JPG, PNG, TIFF |
| **FigCraft** | `figcraft-cli` | https://github.com/BA-AkshatJindal/figcraft | FIG, FigCraft, SVG, PNG, PDF |

### 3. Video, Motion & Audio (`media`)
| Tool | CLI Binary | Your GitHub Repo | Formats |
|---|---|---|---|
| **FilmCraft** | `filmcraft-cli` | https://github.com/BA-AkshatJindal/filmcraft | MP4, MOV, MKV, WebM |
| **EffectCraft** | `effectcraft-cli` | https://github.com/BA-AkshatJindal/effectcraft | ECPROJ, AEP, MP4, PNG, GIF |
| **SoundCraft** | `soundcraft-cli` | https://github.com/BA-AkshatJindal/soundcraft | WAV, FLAC, MP3, AAC, OGG, M4A |
| **AniCraft** | `anicraft-cli` | https://github.com/BA-AkshatJindal/anicraft | AniCraft, SVG, Lottie, GIF, MP4, PNG |

### 4. CAD, 3D & Fabrication (`engineering`)
| Tool | CLI Binary | Your GitHub Repo | Formats |
|---|---|---|---|
| **CADCraft** | `cadcraft-cli` | https://github.com/BA-AkshatJindal/cadcraft | DXF, DWG, SVG, PDF, PNG |
| **TextureCraft** | `texturecraft-cli` | https://github.com/BA-AkshatJindal/texturecraft | OBJ, glTF, GLB, TCRAFT, PNG, EXR |
| **MaterialCraft** | `materialcraft-cli` | https://github.com/BA-AkshatJindal/materialcraft | MCMAT, SBS, MaterialX, PNG, EXR |
| **StencilCraft** | `stencilcraft-cli` | https://github.com/BA-AkshatJindal/stencilcraft | SVG, DXF, SCRAFT, G-code, PDF |

## Install or Remove On Demand (via ENGO.STUDIO Server)

```sh
# Install a pack or single tool (checks BA-AkshatJindal first, falls back to storytold releases)
curl -X POST http://127.0.0.1:4321/api/craft/install -H "Content-Type: application/json" -d '{"target":"office"}'

# Remove a tool anytime to free disk space
curl -X POST http://127.0.0.1:4321/api/craft/uninstall -H "Content-Type: application/json" -d '{"tool":"deckcraft"}'

# Stop idle background workers immediately (0 MB RAM)
curl -X POST http://127.0.0.1:4321/api/craft/pool/sleep
```

## License
All upstream ArtCraft / Craft Suite repositories are dual-licensed under **`MIT OR Apache-2.0`**. Preserve original `LICENSE-MIT`, `LICENSE-APACHE`, and `NOTICE` files when redistributing customized binaries.
