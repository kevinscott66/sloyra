# Sloyra

[English](README.en.md) · [Русский](README.md)

A browser-based editor for building vector illustrations from supplied SVG objects. Created as a test task for Студия Очень / Снэпбилд (original organization names).

[Open the editor](https://dobropalm.tech/demos/svg-studio/) · [Portfolio](https://dobropalm.tech/#sloyra)

The current editor interface and its description parser are in Russian. The labels quoted below refer to the real interface, so they are retained to help visitors operate it.

![Sloyra editor interface](preview.png)

## What it does

- Selects objects from a local library of 10 supplied items, each with S/L size and foreground/background variants (40 SVG files total), using a theme dictionary or object names in a description.
- Recognizes supported counts, synonyms, simple typos, exclusions and placement instructions. It does not use a trained language model or generate new images.
- Edits a vector composition: move, rotate, scale proportionally, duplicate, delete and reorder layers. Objects from different source illustrations can be combined.
- Offers three canvas sizes, S/L source selection, three built-in palettes and JSON palette import. Foreground/background variants have separate controls.
- Exports editable vector groups in SVG without preview selection bounds, handles or watermark. JSON project saving supports the built-in library; a composition using imported objects can still be exported as SVG.

## Try it

1. Enter **«Музыка и отдых»** (Music and rest) and press **«Собрать»** (Assemble).
2. Try **«Лампа слева, книга по центру, растение справа»** (Lamp on the left, book in the center, plant on the right).
3. Select an object on the canvas or in **«Предметы»** (Objects). Change the **«Главный / Фоновый»** variant or S/L source; move, resize or rotate it. Touch controls support one-finger movement and two-finger rotation and scaling.
4. Reorder layers, duplicate or remove an object. Change the canvas size and palette. **«Дополнительно»** (Additional options) allows SVG, palette and previously saved project imports.
5. **«Скачать SVG»** (Download SVG) exports `composition.svg`; **«Сохранить проект»** (Save project) exports `composition-project.json` for later editing.

Sample compositions:

| Composition | Image | Editable project |
| --- | --- | --- |
| Study | [learning.svg](examples/learning.svg) | [learning.json](examples/learning.json) |
| Music | [music.svg](examples/music.svg) | [music.json](examples/music.json) |
| Finance | [finance.svg](examples/finance.svg) | [finance.json](examples/finance.json) |

## Run locally

```sh
git clone https://github.com/kevinscott66/sloyra.git
cd sloyra
python3 -m http.server 8768 --bind 127.0.0.1
```

Open [localhost:8768](http://127.0.0.1:8768). Python 3 is only needed to serve the static files; no build, npm dependencies, accounts or API keys are required.

## Architecture

A static HTML, CSS and JavaScript application. Description processing and file handling take place in the browser; user files are not sent to a server.

| File | Responsibility |
| --- | --- |
| `assets/library.json`, `assets/*.svg` | Object catalog, tags and variant links |
| `engine.js` | Catalog, selection rules, palettes and state |
| `composition-agent.js` | Local description parsing, placement and conflict checks |
| `svg-safety.js` | Supported SVG elements and attributes, removal of active content and external links |
| `app.js` | Interface, gestures, layers, saving and export |

Each object uses its own vector group with internal IDs and references. Transforms apply to the group instead of the original artwork. The exporter serializes only the vector composition, without editor controls.

## AI tools and my contribution

The code was implemented with Codex. I defined requirements and user scenarios, selected the interface, verified results and specified fixes. AI assistance was used during development; the editor itself does not call an LLM.

## Limitations and checks

- The parser uses a supported theme dictionary and rules; unsupported or conflicting requests may need clarification. The current composition is preserved in that case.
- A request to place something on a table uses the background as a surface for existing objects; it does not draw a new table.
- Imports support a subset of SVG. Active content and external links are removed. Limits: 100 objects, 2 MB per SVG, 1 MB per project and 64 KB per palette.
- Automatic tests and browser checks do not replace gesture verification on physical iPhone and Android devices. A complete physical-device run has not been confirmed.

Automated tests require Node.js 22 or later:

```sh
node --test tests/*.test.mjs
```

They cover object selection, counts and placement, editor state, gestures, layers and import/export. The 5,000 combinations form a regression set for supported rules, not a measure of arbitrary language understanding.

After changing CSS or JavaScript, update static asset hashes:

```sh
python3 tools/sync_static_versions.py
```

See the [acceptance scenarios](docs/acceptance.md) and the [full Russian README](README.md) for detailed behavior, limitations and the November 1, 2026 feedback changes.

## Rights and contact

Code is MIT licensed: [LICENSE](LICENSE). Supplied illustrations and examples using them are **not included in that license**: [ASSET-NOTICE.md](ASSET-NOTICE.md). The published demo does not grant commercial rights to the supplied artwork.

Author: Alexander Pavlovich. [hello@dobropalm.tech](mailto:hello@dobropalm.tech).
