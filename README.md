# KingKitBlood

KingKit is a cross-platform retained-mode GUI framework.

KingKitBlood is a proof-of-concept port of KingKit from Rust to Blood: a retained-mode
GUI core modelled in Blood, with a gallery app rendered through the Blood `ui` package.

The license is MITNC-1.1. The full text is in [`LICENSE`](LICENSE).

![KingKitBlood gallery](assets/gallery.png)

See the [widget catalog](https://github.com/kingstudiodev/kingkitblood/wiki/Widgets) on the wiki
for screenshots of all 36 demo pages.

## Retained mode

An immediate-mode interface is a function of the frame. The program calls the widgets again,
and each call lasts until that function returns.

A retained-mode interface is a tree that stays. The program creates a widget, updates it, and
removes it. Between frames the tree is still there.

Keeping the tree has four advantages:

- Identity lasts. Focus, selection, scroll position, and an edit in progress belong to a node.
- Work follows the change. One dirty node can be laid out and painted again while the rest of
  the tree sits.
- The tree is data. Hit testing, tests, and tools walk the nodes directly.
- Behavior lives on the widget and carries forward.

KingKit is a retained-mode framework. KingKitBlood is that design in Blood: the core holds the
widget tree, lays it out, builds a display list, and dispatches input.

`ui.kit` is a draw-time control layer. The program describes the controls inside `draw`, and
Blood `ui` keeps a keyed scene so focus and animation can continue. KingKitBlood is worth
keeping beside it because the tree itself is the model. The core owns layout and hit testing.
The gallery uses `ui` as the window that paints the result.

## Status and limitations

Proof of concept, not production-ready. The deterministic core and native gallery path work,
with these limits:

- Text layout uses the deterministic estimated metrics in `core/layout.blood`; the native
  `ui` backend uses the host shaper's glyphs at the same point sizes.
- Single surface, no damage tracking: every state change rebuilds layout and the display list.
- Pointer-move routing back into `Runtime.pointer_move` is not wired in the native backend.
- The native window requires the Blood toolchain plus Clang and Linux desktop development
  libraries.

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
- **Native path**: `blood check gallery/` and workspace `blood check` pass; `gallery` lint is
  clean, and the gallery runs in a native window on this machine (see screenshot above).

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
- `~/.blood/bin/blood test --engine vm` -> 109 passed (81 core, 28 gallery), 0 failed
- `~/.blood/bin/blood test core/ --engine vm` -> 81 passed
- `~/.blood/bin/blood test gallery/ --engine vm` -> 28 passed
- `~/.blood/bin/blood lint gallery/` -> `ok: 0 lint findings`
