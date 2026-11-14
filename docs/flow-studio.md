# Flow Studio

One dockable panel (**Window ▸ Flow Studio.jsx**) organized into 5 clear categories, plus a small local helper
for the parts a script can't do itself. Everything is open source and runs offline after the models are downloaded.
The interface ships in **French, English and Arabic**, follows the host light/dark theme (or a forced theme),
and opens on a short welcome screen the first time.

## Installing

- **Panel only (EffectCraft is already installed).** Run `INSTALL-PANEL.bat` (Windows) or
  `flow-install/install.sh` (macOS/Linux). It copies just `Flow Studio.jsx` into the host's
  `Scripts/ScriptUI Panels` folder, keeps the previous file as a `.bak`, and never builds or touches
  the application. Restart EffectCraft, then open **Window ▸ Flow Studio.jsx**. The helper is optional:
  without it, Ease, Expressions, Text, Background, Effects and Stroke work; Silence, Captions, Sounds
  and Models need `effectcraft-flow-helper serve`.
- **Helper (optional).** Build it from `overlay/` in an EffectCraft source checkout:
  `cargo build --release -p effectcraft-flow-helper`, then run
  `target/release/effectcraft-flow-helper serve`. The panel works without it for Ease, Expressions,
  Text, Background, Effects and Stroke; the visual Library also works, but its Audio category needs
  the helper.
- **Older hosts.** The panel runs on EffectCraft 0.22 as well as on the development fork. If the host
  does not share a column's spare height, the panel pins the tabbed area to the pane height on resize
  so the status line and the bottom of each screen stay visible.

| Category | Sub-tabs | What it does |
|---|---|---|
| **Library** | Unified browser | 525 validated presets (titles, UI widgets, text animations, transitions, effects, gradients, palettes, captions, sounds, tools) plus the legacy generators, audio, favorites and AE scripts, in a Figma-style screen: `COLLECTION` eyebrow, **Bibliothèque créative**, search with `⌘K`, eight category chips, a 3 × 2 illustrated-card grid and a `SÉLECTION` preview sheet, with recents and favorites. |
| **Montage** | Silence | Finds silences with a live waveform (red cut zones, green speech, threshold line), advanced detector settings and ripple/marker modes. |
| | Captions | Whisper speech-to-text, editable caption styles with 8 thumbnails, word-by-word **karaoke** (Hormozi, Word Pop, highlight), SRT/VTT import, SRT and **ASS** export. |
| | Sounds | 84 CC0 sound effects served by the helper, with a drawn waveform, instant playhead insertion, a built-in fallback and custom folder scanning. |
| **Animer** | Ease | 37 easing curves with an onDraw preview, applied to selected properties or intro animations. |
| | Expressions | Searchable expression library with parameter sliders and a code view. |
| | Text | 10 modular text animators, custom presets and JSON import/export. |
| **Look** | Background | 10 animated linear/radial/4-colour gradients, custom presets and live updates. |
| | Effects | 16 expression-driven video effects with strength, timing and easing. |
| | Stroke | Stroke plug-in integration (`org.effectcraft.example.stroke`). |
| **Réglages** | Models | Whisper model manager, licence/source info and checksum verification. |
| | Helper & Aide | Setup guide, permissions reminder, connection diagnostic and **Réessayer**. |
| | Pack Presets | Full preset-pack export/import: caption styles, text animations, backgrounds and panel settings in one JSON file. |

### Interface behaviour (v3)

- **Five top tabs, thirteen leaf screens.** Each leaf screen has exactly one primary (accent) action; the
  welcome screen also has exactly one primary action and one secondary escape.
- **Welcome screen.** Shown once. It offers **Vérifier le helper** (retries in place on failure) and
  **Continuer sans helper**; the workspace and status line stay hidden while it is open. A **Show welcome
  screen** button in *Réglages ▸ Helper & Aide* brings it back.
- **Responsive layout.** Rows, fields, sliders and grids use `alignment = ["fill", …]` with
  `preferredSize`/`minimumSize` floors; there are no fixed panel widths, only minimums. The Library grid
  is 3 rows × 2 columns and the caption-style grid is 4 × 2. A tabbed panel's preferred height follows the
  tab it shows, and a docked panel's `fill` rows share the width the fixed ones leave. Below 400 pt the
  header stacks and the tabs switch to short labels; below 360 pt the welcome actions stack. A dock can be
  as narrow as the 298 pt EffectCraft gives it, so that width is the tested floor, not 320.
- **Status and progress.** The status line uses green for success, orange for warnings and red for
  failures; helper jobs draw a real progress bar driven by the helper's progress messages.
- **Theme and language.** The header has a language menu (`Français`, `English`, `العربية`) and a theme
  menu (`Auto`, `Sombre`, `Clair`). The choice persists across sessions. Static shell labels, hints and
  buttons are translated; dynamic status/action messages and model information stay in the language the
  action produced.
- **Persisted state.** Last top tab, last library category, silence settings, advanced mode, language,
  theme and helper port are saved in the host preferences.
- **Design tokens.** The panel mirrors [`design/tokens.json`](../design/tokens.json) (colours, radii,
  spacing, glass recipe) in `TOKENS` / `TOKEN_RADIUS` / `TOKEN_SPACING`; ScriptUI cannot read the
  JSON at runtime, so the smoke suite pins the accent, the light background, the success colour and
  the pill radius. The mapping and the honest gaps are in
  [`design-system.md`](design-system.md).

### ScriptUI layout and drawing notes

- A docked panel fills its pane, and a tab that needs more room grows the window (the pane scrolls).
  When the pane size changes, the host sends `scriptui.resize` (`{window, width, height}` or
  `{window, size: [w, h]}` depending on the EffectCraft version): the script lays
  the window out again, reruns every `onDraw` and fires `onResize`, so previews, waveforms and thumbnail
  grids always paint at their real size.
- `onDraw` replaces the native panel frame and title, so a titled preview draws its own label. Every shape
  starts with `g.newPath()`: `fillPath` / `strokePath` do not clear the current path, and reusing it
  bleeds one shape's outline into the next.
- In a column, `fill` children share the height the fixed ones and the gaps leave (a tabbed panel takes
  the window's spare height, a status row stays at the bottom). In a row they share the width. On hosts
  that only use preferred heights, `onResize` pins the tabbed panel to the pane height (see the
  compatibility note under Installing).

## Before / after

| v1 | v3 |
|---|---|
| ![Flow Studio v1 Library](images/flow-studio-before-library.png) | ![Flow Studio v3 Library](images/flow-studio-after-library.png) |
| ![Flow Studio v1 Captions](images/flow-studio-before-captions.png) | ![Flow Studio v3 Captions](images/flow-studio-after-captions.png) |

More v3 screens: [welcome](images/flow-studio-after-welcome.png) · [silence](images/flow-studio-after-silence.png) ·
[preset pack](images/flow-studio-after-pack.png). The captures are offscreen control-channel renders from `scripts/panel_snapshot.js`
(UI Scale 1:1, cropped to the panel tab bar). The harnais was added to this repository
to reproduce the former development-fork kittest without needing a GUI session.

## Common AE Scripts (in Library ▸ AE Scripts)
- **Auto Nulls**: Creates a Null object centered on selected layers and parents them to it.
- **Text Exploder**: Splits a text layer into individual word layers.
- **Trim Path**: Adds animated trim paths to shape layers.
- **Anchor Snap**: Snaps the anchor point to bounding-box center without moving the layer in the comp.
- **Bounce**: Applies an inertia overshoot bounce expression to selected properties.
- **Sequence Layers**: Staggers selected layers with a configurable time offset.

## Architecture

```
Flow Studio.jsx  (ScriptUI panel, Scripts folder)      overlay/crates/flow           (L1, pure, 47 tests)
   │  loopback JSON lines, 127.0.0.1:9890                 audio · silence · captions · style · stt · models
   ▼                                                      beats · karaoke · pack · sfx
effectcraft-flow-helper (overlay/apps/flow-helper, L6)  ──uses──►  effectcraft-media (decodes any footage audio)
   │ runs: whisper-cli (whisper.cpp, MIT) · curl (model download)
   ▼
<settings>/FlowStudio/{models, styles, exports, work, config.json, model-pins.json}
```

* The panel uses only the public scripting API (`app.run`, `Socket`, ScriptUI, expressions). It
  lives in `Scripts/ScriptUI Panels`, which an EffectCraft update never replaces.
* The helper writes only inside the `FlowStudio` folder next to EffectCraft's settings, and
  listens on 127.0.0.1 only.
* Add an expression: add one entry to `LIBRARY` in the panel. Add an easing: one `add(...)` line
  in `EASINGS`. Add a new screen: a new `add("tab", …)` block inside the right category.


## Set up

1. Copy `overlay/crates/flow` and `overlay/apps/flow-helper` into an EffectCraft source checkout,
   then `cargo build --release -p effectcraft-flow-helper`.
2. Run `install.sh` or `install.ps1` from `flow-install/`, then restart EffectCraft.
3. Preferences ▸ Scripting & Expressions ▸ **Allow Scripts to Write Files and Access Network**
   (the panel needs it to reach the helper).
4. Start the helper: `effectcraft-flow-helper serve` (port 9890; `--port N` to change, and set the
   same port in the Models tab).
5. For captions, install `whisper-cli` from [whisper.cpp](https://github.com/ggml-org/whisper.cpp)
   (MIT), put it on your PATH or set its path in the Models tab, then install a model there.
   `Whisper Small` is the recommended default.

## Models and checksums

Models are never bundled. The catalog (`overlay/crates/flow/src/models.rs`) lists each model's licence,
author, source and size. **No SHA-256 digests are pinned in this build**, so the helper uses
*trust on first use*: the first install records the file's SHA-256 in `model-pins.json` and every
later **Verify** (or reinstall) must match it. To pin an official digest, copy the
64-character SHA-256 shown on the model's Hugging Face page into the `sha256` field of the
catalog entry; a pinned digest is then checked on every install.

## Silence, captions, karaoke and beats

- **Silence** (`Montage ▸ Silence`): analyses the selected audio or video layer and draws its waveform
  with silent zones in red, speech in green and the threshold as an orange line. **Analyser les silences**
  fills the result, then **Couper les silences** either ripples the kept sections or only places markers.
  Named profiles (**Standard**, **Podcast**, **Interview**, **Musique**) set the detector and timings;
  minimum silence, padding, detector and threshold are persisted.
- **Captions** (`Montage ▸ Captions`): **Générer depuis le calque** transcribes the selected layer with
  Whisper; **Vérifier Whisper** reports whether the chosen model and `whisper-cli` are ready and
  **Installer le modèle** fetches it without leaving the tab; **Importer un fichier de sous-titres** accepts
  `.srt` and `.vtt`; **Exporter SRT** and
  **Exporter ASS** write to the helper's exports folder. The style editor has a live swatch, font,
  colours, stroke, shadow, position, animation and grouping controls. Eight built-in styles ship with
  the panel: Clean, Bold Yellow, Word Pop, Minimal, Subtitle Outline, Arabic Clean, Hormozi and Karaoke.
- **Karaoke**: the Karaoke menu offers *Hormozi (yellow pop)*, *Word Pop (scale)* and
  *Karaoke (highlight)*. The panel asks the helper for a per-word timing plan (`karaoke.plan`) and builds
  real text layers with scale/position/highlight expressions. **Exporter ASS** switches to
  `ass_karaoke` automatically when a karaoke mode is active, so the file carries `{\kNN}` tags.
- **Arabic / RTL**: when the caption text is Arabic, the panel right-justifies the paragraph and anchors
  the caption to the right edge, so mixed French/Arabic projects keep their reading direction.
- **Beats** (`Montage ▸ Silence`, rhythm panel): **Détecter le tempo** runs `beats.analyze`, reports the
  BPM and places beat markers; **Couper sur le tempo** cuts the selected layer on those beats.

## Preset packs

**Réglages ▸ Pack Presets** exports one JSON document with `schema`, `app`, `text`, `backgrounds`,
`captionStyles` and `settings`. **Exporter le pack complet** writes the file through `pack.save`
(inside the helper's exports folder) and shows its path and JSON. **Importer un pack** validates and
imports it through `pack.import`; **Charger ce fichier** loads a path typed in the field. Imports are
hostile input: the helper caps file size, array lengths and item JSON, and the panel re-cleans every
text/background entry and clamps settings before applying them. Built-in caption styles ship with the
panel and are not duplicated into packs; user styles, text animations and backgrounds are.

## Library, text, background, effects and sounds

- **Library** (first tab): one place, like DaVinci Resolve's Effects Library. The screen follows the
  Figma export: a `COLLECTION` eyebrow, the **Bibliothèque créative** title, a search field with a drawn
  magnifier and `⌘K`, eight category chips (Titres, Effets, Transitions, Dégradés, Sons, Favoris,
  Scripts, Catalogue), a 3 × 2 grid of illustrated cards and a `SÉLECTION` preview sheet with the
  duration/side/strength controls, **Ajouter à la timeline** and **Aperçu**. Double-click a card or use the button;
  **★ Favori** keeps it. Categories Titles, Effects, Transitions (18), Generators, Audio, Favorites and
  AE Scripts; the pager shows six cards per page.
  Titles land at the playhead with their animation; effects go on the selected layers (or a new adjustment layer
  when nothing is selected); transitions go on the start/end of the selected layers (overlap two clips and put
  a transition on the top one); generators land at the playhead (gradients at the bottom); audio adds sounds at
  the playhead or sets levels (fade in/out, -12 dB, +6 dB, mute) on the selected layers.
- **Flow Preview** (Library ▸ **Aperçu**): shows what the selected item looks like without touching your
  composition. It builds the item into a temporary comp named `Flow Preview` (a stable identifier, never
  localized, sized after your comp) and opens it in the viewer; while the preview is open every screen keeps
  building into your comp — the scratch comp is never a build target. **Appliquer l'aperçu** re-runs the same
  item into your comp in one undo group (the exact code path **Ajouter** runs — nothing is copied across comps)
  and removes the preview; **Fermer l'aperçu** just removes it and brings your comp back to the viewer.
- **Catalogue** (`Library ▸ Catalogue`): 525 validated, data-driven presets (titles, 25 UI widgets, text
  animations, transitions, effects, gradients, palettes, captions, sounds, tools) filtered by kind and family,
  searchable, with drawn thumbnails, recents and favourites. Applying a card is one undo step named `Flow: …`,
  every created layer is tagged `flow:cat:<id>`, and **Remove** deletes the whole preset at once. The UI widgets
  (badges, buttons, progress, notifications, stats, overlays) are original compositions of rounded rectangles,
  outlines and text parts with keyframed entrances: they need no plug-in and no native effect.
- **Text**: 10 built-in text animations (letters, words or lines) plus your own. Pick one, edit any field
  (start state, easing, duration, softness, random order), then **Save as my preset**. My presets are stored
  in the app settings (survive updates); **Export/Import** moves them as JSON. Each animation is a real text
  animator with a range selector driven by an eased expression, named `Flow: <name>`.
- **Background**: 10 gradients (linear, radial, 4-colour) with optional motion (rotate, pulse, drift), your own
  presets, **Add background** (comp-sized solid at the bottom) and **Update selected**.
- **Effects**: 16 effects built from EffectCraft's own effects (Shake, Zoom Punch, Flash, Strobe, Glow Pop,
  Blur In/Out, Fade In/Out, Pixel Reveal, Glitch, Old Film, Teal & Orange, Heat Wave, Echo Trail, Vibrance Pop),
  with strength, duration, start (layer start / playhead / layer end) and easing. All named `Flow: …`.
- **Sounds**: 84 original CC0 sound effects in `assets/sfx-pack` (synthesised by
  `scripts/build_sfx_pack.py`; `sfx.pack.list` validates and serves them), organised in twelve families. The
  Library draws one icon per family instead of one generic waveform: motion streaks for Whoosh & Transition, a
  burst for Impact & Hit, stepping bars for Riser & Build, a falling dash into a heavy low bar for Drop & Bass,
  a click ripple for UI & Click, a bell for Notification & Chime, a four-point star for Magic & Sparkle,
  displaced bars for Glitch & Digital, a clapperboard for Camera & Foley, layered pads for Ambience, a bubble
  for Cartoon & Pop and a stepped bolt for Sci-Fi & Laser. Sounds without a category — the audio tools and the
  user's own files — keep the waveform. The Sounds tab still draws the 64 waveform peaks of the selected sound.
  The 20 effects synthesised by `overlay/crates/flow/src/sfx.rs` remain the fallback when the pack is
  absent. Add at the playhead or at the start of each selected layer. Famous branded/meme sounds are other
  people's recordings and are not bundled: put the ones you own in a folder and use **Scan my folder**.


## Command line

```
effectcraft-flow-helper silence clip.mp4 --db -35 --min-silence 0.4
effectcraft-flow-helper transcribe clip.mp4 --model whisper-small --lang fr --out clip.srt
effectcraft-flow-helper models
effectcraft-flow-helper install whisper-small
effectcraft-flow-helper request '{"op":"styles.list"}'
effectcraft-flow-helper request '{"op":"beats.analyze","path":"music.wav"}'
effectcraft-flow-helper request '{"op":"karaoke.plan","lines":[...],"options":{"preset":"hormozi"}}'
```

The helper speaks one JSON request per line on 127.0.0.1:9890. The panel uses `silence.analyze`,
`silence.apply`, `captions.transcribe`, `captions.load`, `captions.export` (`srt`, `vtt`, `ass`,
`ass_karaoke`), `styles.list/save/delete`, `beats.analyze`, `karaoke.plan`, `pack.export`,
`pack.save`, `pack.load`, `pack.import`, `models.*`, `ping`, and the sound/model operations.

## Tests and verification

- In the development fork with the overlay applied, `cargo test -p effectcraft-flow` covers the pure
  Rust core (silence, captions/SRT/VTT/ASS, styles, beats, karaoke plans, packs, models, sfx);
  `cargo test -p effectcraft-flow-helper` covers the helper operations; and
  `cargo test -p effectcraft-engine --lib scriptui` covers the ScriptUI layout engine (row/column fill,
  active-tab preferred size). `cargo test -p effectcraft-script` covers ScriptUI events, including the
  pane-resize redraw (**128 tests**). The app-level changes and these tests live in the development
  fork; this repository ships the panel, the overlay and the smoke suite.
- `flow-install/tests/smoke-test.jsx` drives the real panel in EffectCraft through
  `effectcraft-cli`: **246 checks**, including the welcome screen, five top tabs, one primary action
  per leaf screen, English/Arabic switching, dark/light themes, library grid and paging, eight style
  thumbnails, pack file round-trip, ASS karaoke tags, beat markers, AE scripts, Arabic RTL captions,
  the 84-sound pack, the silence profiles, the Whisper check, the UI widget catalogue, the token
  skin on every button, the re-wrapped multiline notes, the Flow Preview comp flow and the
  per-family sound icons.
  Run `scripts/build_steps.ps1`, start the helper, then run the steps with `effectcraft-cli run`
  (see `scripts/run_smoke_test.ps1`).
- The visual record is produced by the ignored `flow_studio_panel_snapshot` test in the development
  fork's `crates/ui-egui/tests/it/ui_scriptui.rs` (set `FLOW_SNAPSHOT_DIR` to write PNGs).
- **Panel-only install checked in the real installed app:** EffectCraft 0.22.0 (MSI) was started with
  `--control 9877`; the panel opened from `%APPDATA%\EffectCraft\Scripts\ScriptUI Panels`, and after
  `scriptui.resize` to 760×540 the tabbed area measured 474 px with the status row visible at
  516–532. This is the compatibility path `INSTALL-PANEL.bat` uses when the app is already installed.

## Live instance probe (2026-11-11)

A live EffectCraft instance was driven through its control channel (`--control 9882`,
`engine.execute` → `script.run` with a `code` parameter) to check what the scripting host really
offers before building the live preview:

- **`comp.saveFrameToPng(time, file)`** renders a real frame to a PNG. The signature is
  `(time, file)` — a string path or a `(file, time)` order errors out. Verified on a 128×72 comp
  with a solid layer: correct pixels, ~9 ms per frame at that size (44 ms for 10 renders).
- **`comp.openInViewer()`** opens the comp in the Composition viewer and the Timeline (verified by
  screenshot); `app.project.activeItem` then points at the comp. `app.activeViewer` stays `null`
  until a viewer exists, so it is not a reliable readiness signal.
- **`ScriptUI.newImage(file)`** already loads PNGs into the panel (the Library thumbnails use it),
  so a rendered preview frame can be shown inside the panel too.
- The engine `app.version` string reads `26.0 (EffectCraft 0.18.0)` but the binary is the current
  0.23.1 build; the two version numbers are unrelated.

The shipped "Flow Preview" flow builds on this: a temporary preview comp opens in the viewer, an
**Apply** re-runs the same item into the user's comp in one undo group, and a **Close** deletes the
preview comp — the user's comp is never touched before Apply.

## Limits and untested areas

* Silence cutting makes one duplicated layer per kept section (no footage is re-encoded) and
  disables the original, or removes it if you untick *Keep the original*.
* Captions are text layers with expression-driven animation. Word-by-word highlight and pop-ups are supported via the Karaoke dropdown (Hormozi, Word Pop, and Highlight).
* Arabic needs a font with Arabic glyphs installed (the *Arabic Clean* preset asks for
  *Noto Sans Arabic*); whether shaping is correct depends on EffectCraft's text engine. The ScriptUI
  shell itself stays left-to-right; RTL applies to caption text and placement.
* ScriptUI cannot recolour native controls in the classic way, so the panel **repaints every
  button in `onDraw`** (`skinButton`, kinds primary/normal/ghost/danger) while keeping the native
  click, text and enabled state; fields, dropdowns and tabs stay host-painted. The `isPrimary`
  flag is semantic metadata for tests/agents.
* **Untested in this environment:** a real Whisper model and real transcription (no network/model
  download), the Stroke plug-in (not installed), and audio/video media beyond the generated test
  fixtures. The helper and panel were exercised headlessly and the panel once in the real 0.22 GUI
  (open + resize, no editing session); the screenshot test renders the panel offscreen.
* The Stroke tab was written against the plug-in's published parameters (Stroke Color, Thickness,
  Blur, Softness); it reports a clear error if the effect isn't installed.

## Catalogue verification (525 presets, 2026-11-10)

The catalogue is verified in two layers, both reproducible from the repository root.

**1. Every preset is applied and removed** through the panel's own API, one fresh composition per item
(`scripts/catalog_coverage.jsx`, run by `scripts/run_catalog_coverage.ps1` with the helper for sounds):

| Kind | Presets | PASS |
|---|---:|---:|
| Titles | 60 | 60 |
| Widgets | 25 | 25 |
| Text animations | 96 | 96 |
| Transitions | 55 | 55 |
| Effects | 70 | 70 |
| Gradients | 50 | 50 |
| Palettes | 30 | 30 |
| Caption styles | 34 | 34 |
| Sounds | 84 | 84 |
| Tools | 21 | 21 |
| **Total** | **525** | **525** |

The three tools that only redirected or answered "not available in this version" (**Beat Markers**,
**Repeat on Selection**, **Clear Flow History**) were removed from `catalog/tools.json`; the catalogue
is now 525 presets, the embedded panel and `catalog/index.json` agree, and the smoke suite pins 525.

**2. Transitions and effects are rendered** (`scripts/make_catalog_scene.jsx`,
`scripts/render_catalog_frames.js`, `scripts/check_catalog_frames.js`): 55 transition comps at
0 / 50 / 100 % and 70 effect comps sampled inside each effect's own window (a 0.01 s utility is gone by
0.1 s), 236 PNGs, read back with a dependency-free Node/zlib decoder. **55/55 transitions** and
**65/70 effects** pass: non-blank, changes across the cut, and a measurable difference from a no-effect
reference plate.

Two real defects were fixed by these renders: **Roll** moved the incoming clip a full frame width off
screen with an extra `offset` op (removed), and **Duotone**/**Sepia** set *Blend With Original* to
100 %, which cancelled the effect (now 0). **Zoom In** and **RGB Split** were harness timing/threshold
errors, not product defects.

The five remaining effect checks are not observable on a still plate: **Freeze Frame**, **Reverse
Clip**, **Speed Ramp** and **Echo Trail** need a moving source (time remapping of a still is a still),
and **Safe Zone Overlay** creates guide layers that are intentionally excluded from renders. All five
apply and remove cleanly in the coverage pass; they still need motion footage before a visual verdict.

**Not verified:** real GUI screenshots. The offscreen `flow_studio_panel_snapshot` test mentioned in
this document lives in the development fork and is not part of this repository, and this machine has no
desktop session, so `docs/images/flow-studio-after-*.png` could not be regenerated.

To reproduce:

```
node scripts/build_render_steps.js
./target/debug/effectcraft-cli.exe run --commands target/render-steps.json --empty --json
node scripts/render_catalog_frames.js
node scripts/check_catalog_frames.js
```

History note: the unlicensed third-party `100 UI Widgets Pack` was purged from every local ref with
`git filter-repo`; the repository now tracks a single sound pack, `assets/sfx-pack`.
