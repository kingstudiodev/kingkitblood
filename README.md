# KingKitBlood

KingKit's retained-mode GUI core modelled in Blood, with a gallery app rendered through the
Blood `ui` package.

## What is proven

- **Deterministic core (`core/`, package `kingkitblood`)**, independent of `ui`:
  - geometry primitives, colors/themes, and widget styles (`geom.blood`, `style.blood`);
  - a keyed widget tree arena (`tree.blood`); keys are caller-provided, and the gallery
    builder plus its tests keep every node key unique;
  - two-pass box layout for `Row`, `Col`, `Panel`, `Label`, `Button`, `Toggle`, `Tabs`,
    `Progress`, and `Spacer` with `Fixed`, `Fill`, and `Hug` sizing (`layout.blood`);
  - a display list of `Rect`, `Text`, and `Line` ops in paint order (`display.blood`);
  - hit-testing and click dispatch, including per-slot `Tabs` targeting (`input.blood`);
  - a runtime pairing the laid-out tree, display list, hover state, and click dispatch
    (`runtime.blood`).
- **Gallery app (`gallery/src/app.blood`)**: state, reducer (`State.update`), theme-aware tree
  builder (`build_tree`), and VM tests covering reducer transitions, layout/display behavior,
  and core click dispatch.
- **`ui` backend (`gallery/src/backend.blood`)**: builds the tree/runtime at the current viewport
  size, converts core sRGB colors to `ui.Color.srgb`, renders the display list into
  `ui.View<Msg>` with absolute placement, and attaches `v.on_click` plus
  `ui.Style.hover_bg` to buttons and toggles on their painted rects and to per-slot clickable
  `Tabs` regions (gallery controls define theme-derived hover colors). `gallery/src/main.blood`
  opens a `900 x 620` window via `ui.run` (`provide { ui.WindowHost }`).
- **Compile-level proof of the native path**: `blood check gallery/` and workspace `blood check`
  pass; `gallery` lint is clean. Native window execution is not verified on this machine
  (see below).

## Architecture

```text
State --build_tree--> Tree<Msg> --layout--> laid-out Tree --display.build--> DisplayList
                                                                                |
                                                                                v
 window <--ui.run-- View<Msg> <--backend.draw (absolutely positioned boxes + on_click regions)
                     ^
                     | ui pointer event hit on a region
                     v
                 Msg --> backend.on --> State.update(mut State, Msg) --> State
```

- `core/` owns layout, rendering primitives, hit-testing, and state-independent types; it has
  no `ui` dependency.
- `gallery/` depends on `kingkitblood` and the locked `ui` package. `backend.blood` treats the
  core display list as the source of truth: every `Rect` becomes a styled `v.rect`, every `Text`
  becomes `v.text` at its laid-out `at` point with `ui.Font.sized`, and `Line` becomes a thin
  rect. Interactive ops are matched to `Runtime.tree` node bounds: buttons and toggles carry
  their `Msg` and `Style.hover_bg` on the painted rect itself, and `Tabs` emit per-slot
  clickable regions with `Style.hover_bg` and `actions[i]` using the core slot geometry.
- Each state change rebuilds the tree, re-runs layout, and rebuilds the display list.

## Layout

- `core/` — package `kingkitblood` (`geom`, `style`, `tree`, `layout`, `display`, `input`,
  `runtime`) plus VM tests.
- `gallery/` — package `kingkitblood.gallery`, entry `kingkitblood.gallery.main`:
  - `src/app.blood` — `Page`, `Msg`, `State`, `State.update`, `build_tree`;
  - `src/backend.blood` — `draw` and `on`;
  - `src/main.blood` — `main`;
  - `src/gallery_tests.blood` — gallery VM tests.
- `workspace.blood` — workspace members `core` and `gallery`.

## Run and test

```sh
# Compile checks (no native toolchain needed)
~/.blood/bin/blood check
~/.blood/bin/blood check gallery/

# VM tests (no Clang or display needed)
~/.blood/bin/blood test --engine vm
~/.blood/bin/blood test core/ --engine vm
~/.blood/bin/blood test gallery/ --engine vm

# Lint
~/.blood/bin/blood lint gallery/

# Native window (needs Clang and Linux desktop dev libraries)
~/.blood/bin/blood build kingkitblood.gallery.main
~/.blood/bin/blood run kingkitblood.gallery.main
```

Press Escape or close the window to exit the gallery.

## Verified on this machine

- `~/.blood/bin/blood check` -> `ok: check`
- `~/.blood/bin/blood check gallery/` -> `ok: check`
- `~/.blood/bin/blood test --engine vm` -> 77 passed (60 core, 17 gallery), 0 failed
- `~/.blood/bin/blood test core/ --engine vm` -> 60 passed
- `~/.blood/bin/blood test gallery/ --engine vm` -> 17 passed
- `~/.blood/bin/blood lint gallery/` -> `ok: 0 lint findings`

## Environment limits

- **No Clang on this machine.** One native build attempt was made:

  ```text
  $ ~/.blood/bin/blood build kingkitblood.gallery.main
  error: native link failed for kingkitblood.gallery.main -> gallery
  native compile: could not start clang
  ```

  No Clang or desktop development packages are installed and no packages were installed with
  `sudo`, so the native window could not be built or run, and the `ui.Scene`/`FakeShell`
  headless-backend test could not execute (the VM rejects it with `host effects require native
  execution`). The `ui` backend is therefore verified by `blood check`/`lint` only; it has not
  been visually run on this machine.
- Text layout uses the deterministic estimated metrics in `core/layout.blood`; the native
  `ui` backend uses the host shaper's glyphs at the same point sizes.
- Single surface, no damage tracking: every state change rebuilds layout and the display list.
- Hover feedback is wired through `ui.Style.hover_bg` (from core `Style.hover_bg`), but could
  not be visually verified because the native window cannot be built here. Pointer-move routing
  back into `Runtime.pointer_move` is not wired in the native backend.
