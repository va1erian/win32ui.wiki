# Plan: make the widget layer platform-independent (Win32 · GTK4 · Cocoa)

> Status: **draft**. Target backends: **Win32** (today), **GTK4**, **AppKit/Cocoa**.
> Basis: `main` @ `160b924` (includes `grid_view` and `Theme::system`).

## 1. Goal & constraints

Keep the product promise (native controls, small, idiomatic Rust, first-class
dark mode, no class hierarchy, events→`Msg`) but move every Win32-specific call
out of `src/app`, `src/controls`, `src/theme`, `src/layout`,
`src/{units,geometry,color,error}.rs` behind a backend boundary, then implement
that boundary three times: **Win32 (today's code), GTK4, AppKit/Cocoa**.

Non-negotiables carried forward from `AGENTS.md`:

- `unsafe` stays confined to the native backends (Win32 and Cocoa; GTK4 is safe
  Rust).
- No toolkit types (`windows`, `gtk4`, `objc2`) in the portable widget layer.
- Public API keeps `win32ui` types only; no `HWND`, `GtkWidget*`, `NSView*` leak.
- Windows behaviour must not regress while the abstraction is introduced.

## 2. What is coupled today (evidence)

The widget layer is **not** portable yet; it reaches the platform through four
doors:

| Door | Scale | Where |
|---|---|---|
| Direct `crate::sys::*` calls | ~470 sites, 21 subsystems | `app/ui.rs` (27), `controls/listview/**` (~64), `controls/tooltip` (27), `controls/scrollview` (21), `controls/combobox` (20), `controls/treeview` (19), `app/layout/tabs/**` (40), … |
| `Hwnd` threaded through the API | nearly every file | `Control` (`controls/control.rs:25`), `Ui` (`app/ui.rs:45`), `theme/registry.rs`, `controls/registry.rs`, `WidgetHandle` (`app/layout/item.rs:44`) |
| `crate::window` as owner-draw substrate | all custom controls | `Custom`, `ProgressBar`, `ScrollView`, `Slider`, `FlowText`, `Split` divider, `Toolbar`, `StatusBar` register `WindowClass`/`WindowHandler` |
| `crate::gdi` / `crate::d2d` painting | all owner-drawn widgets | `Canvas`/`Paint`/`TextFormat`, `D2dSurface`/`D2dCanvas`/DirectWrite (`d2d/text/**`) |
| Leaked Win32 literals | localized | class strings `"BUTTON"`, `"SysListView32"`, …; `style` bits in `controls/mod.rs:108`; `LVS_*`/`TVS_*`/`CBS_*` consts; 5 `windows::` imports |

Already portable (no change needed beyond a move): `src/layout/**`
(`Dock`/`Stack`), `units.rs`, `geometry.rs`, `color.rs`, `error.rs`, and the
`Message` *shape* (it is a typed enum, but a few variants carry raw Win32 fields
— see §3.3).

Notably, `grid_view` is already a portable `CustomWidget` + `ScrollView` — it is
the template for how the rest of the owner-drawn controls should be written.

## 3. Target architecture

### 3.1 Workspace layout

```
crates/
  ui-core/          portable widget layer (no toolkit, no unsafe)
      app/  controls/  layout/  theme/  units.rs geometry.rs color.rs error.rs
      backend/      the traits + a thread-local `dyn Backend` facade
  ui-win32/         Win32 backend: today's sys/ window/ gdi/ d2d/ looper/ hwnd/
  ui-gtk/           GTK4 backend: gtk4-rs + cairo-rs + pango
  ui-cocoa/         Cocoa backend: objc2 + objc2-app-kit + CoreGraphics/CoreText
  win32ui/          thin facade re-exporting ui-core + the selected backend
```

Cargo features select the backend (`default = ["win32"]`, `gtk`, `cocoa`), or the
platform is auto-detected. `win32ui` stays the public crate name initially; a
later rename (e.g. `natui`) is optional and out of scope for correctness.

### 3.2 The backend boundary (handle + facade, not generics)

The widget layer keeps its current *shape* — free functions keyed by an opaque
handle — because that shape is already portable:

```rust
// ui-core/src/backend/mod.rs
#[derive(Clone, Copy, PartialEq, Eq, Hash)] pub struct Handle(u64);

pub trait Backend {
    fn create_window(&self, spec: WindowSpec) -> Result<Handle>;
    fn create_control(&self, spec: ControlSpec, parent: Handle) -> Result<Handle>;
    fn set_text(&self, h: Handle, text: &str);
    fn set_bounds(&self, h: Handle, rect: Rect);
    fn show(&self, h: Handle, kind: ShowKind);
    fn set_enabled(&self, h: Handle, on: bool);
    fn invalidate(&self, h: Handle);
    fn destroy(&self, h: Handle);
    fn set_font(&self, h: Handle, font: &FontSpec);
    fn set_event_sink(&self, h: Handle, sink: Rc<dyn Fn(Event)>);
    fn set_painter(&self, h: Handle, paint: Rc<dyn Fn(&mut dyn Canvas, Rect)>);
    fn run(&self) -> i32;  // toolkit main loop
    fn post_wake(&self, h: Handle);
    // menus, dialogs, clipboard, capture, scale factor, system theme…
}
```

- `sys::window::move_window(hwnd, rect)` becomes `backend().set_bounds(handle, rect)`.
- A thread-local `&'static dyn Backend` is installed by `run_app`/`init`, so
  widget code never names the concrete type and there is no generic parameter
  explosion (`Button<M>` stays `Button<M>`).
- Handle `Hwnd` is renamed to `Handle`; `Hwnd` is kept as a deprecated alias for
  one release.

Rationale over generics `Ui<M, B>`: that would put a backend type parameter on
every public widget and force `dyn`/monomorphisation decisions into user code.
The facade is how the crate already works and keeps the diff bounded.

### 3.3 Event & paint model (the hard part)

The current model relies on Win32 semantics that have no equivalent elsewhere:
`WM_NOTIFY` to the parent, `NM_CUSTOMDRAW`, `LVN_GETDISPINFO`, owner-data,
`WM_DRAWITEM` with an `HDC`.

- **Events**: the backend decodes native events into a portable `Event` enum
  (essentially today's `Message`, minus raw fields) and delivers them to the
  handle's **event sink**. `controls/registry.rs`'s
  `register_app_events(hwnd, mapper)` becomes `register_app_events(handle, mapper)`
  and is invoked directly by the backend — the parent-notification indirection
  disappears.
- **Paint**: a widget registers a painter closure; the backend calls it from
  `WM_PAINT` (Win32), `snapshot()` (GTK), or `drawRect:` (Cocoa).
  `Message::DrawItem { dc: isize, .. }` and `Message::MeasureItem` are replaced
  by `Canvas`-based paint/measure callbacks. `CustomWidget` already has exactly
  this contract — it becomes the canonical path, not the exception.
- **Raw escape hatch**: `Message::Other { code, wparam, lparam }` becomes
  `Event::Backend(BackendEvent)` so backend-specific code (e.g. `win32ui::nc`)
  can still be written, without the portable layer naming Win32 codes.

### 3.4 Theming

`Theme` tokens, `Themed`, and `theme::registry` are portable and stay in
`ui-core`. Two things move *into* the backends:

- `theme/ctlcolor.rs` (`WM_CTLCOLOR*`) → Win32 backend internal.
- `Theme::system()` (`theme/system.rs`) → a `Backend::system_theme()` method;
  Win32 keeps the registry/high-contrast reader, GTK reads
  `GtkSettings`/`prefers-color-scheme`/accent, Cocoa reads `NSAppearance` +
  `NSColor`.
- Owner-drawn dark menus/tabs/list headers are replaced by **toolkit theming**
  where the toolkit supports it (GTK4/Cocoa), and remain custom-drawn on Win32.
  This removes the `MF_OWNERDRAW` assumption from the portable layer.

### 3.5 Platform chrome, dialogs, and other Windows-only features

| Today | Portable abstraction | Win32 | GTK4 | Cocoa |
|---|---|---|---|---|
| `Backdrop`, extended `TitleBar`, `window/nc.rs`, `sys/dwm.rs`, `sys/nc.rs` | `WindowChrome` trait, default `None` | DWM | no-op / client-side decorations | `NSWindow` titlebar |
| `TaskDialog` (`sys/taskdialog.rs`) | `Dialog` trait | `TaskDialogIndirect` | `GtkAlertDialog`/`GtkDialog` | `NSAlert` |
| `Menu` owner-draw (`controls/menu`) | `MenuModel` data + `MenuBackend` | `HMENU` | `GMenu` + popover | `NSMenu` |
| `sys/scroll.rs` native scrollbars | `ScrollPeer` | `WS_VSCROLL` | `GtkScrolledWindow` | `NSScrollView` |
| `sys/animation.rs` | `Backend::animate` | `DwmSetWindowAttribute` | `GtkWidget` transitions | `NSAnimationContext` |
| `capture.rs`, `clipboard.rs` | `capture()` / `Clipboard` traits | `PrintWindow`, Win32 | `GdkTexture`, GDK | `CGWindowListCreateImage`, `NSPasteboard` |
| `accel.rs` | `Shortcut` stays portable; table registration is backend | `CreateAcceleratorTable` | `GtkApplication` accels | `NSMenu` key equivalents |
| `build.rs`, `.rc`, manifest, DPI awareness | `ui-win32` only | — | — | — |

## 4. Widget portability classification

This classification drives scope; the plan reimplements category (b) portably
rather than writing three toolkit adapters.

| Class | Widgets | Strategy |
|---|---|---|
| (a) Native peer maps cleanly | `Button`, `CheckBox`, `RadioGroup`, `GroupBox`, `Label`, `Edit`, `ComboBox`, `Tabs`, `Tooltip`, `ScrollView` | One `ControlSpec` per widget; backend creates the native peer. Widget layer keeps event mapping. |
| (b) Owner-drawn → **reimplement portably** over `Canvas` | `ListView`, `TreeView`, `Toolbar`, `StatusBar`, `ProgressBar`, `Slider`, `FlowText`, `GridView`, `Split` divider, `Menu` (dark items) | Build on the existing `CustomWidget`/`ScrollView` pattern (as `grid_view` already does). Native host only where virtualization needs it. |
| (c) Backend feature + portable fallback | `Backdrop`, extended `TitleBar`, `TaskDialog`, dark menu owner-draw | `WindowChrome`/`Dialog` traits; Win32 keeps full behaviour, others get native equivalents. |

Consequence: `ListView`/`TreeView` move from "native owner-data" to "portable
virtual list/tree over `Canvas`". This is more total Rust but **less** work than
three divergent toolkit adapters, and gives identical theming on all platforms.

## 5. Phased execution

Each phase keeps `cargo test` green on Windows.

**P0 — Decisions + ADR (no code).** Settle: facade vs generics (recommend
facade); handle rename; GTK4 vs GTK3 (recommend GTK4) and minimum macOS; which
(b) widgets are reimplemented; crate/workspace split; whether the platform layer
remains public as an escape hatch. Write it as `docs/cross-platform.md` + a
tracking epic.

**P1 — Carve out `ui-core`.** Move `geometry`, `units`, `color`, `error`,
`layout`, `theme/tokens`, `theme/themed`, `theme/registry`, and the typed
`Message` (minus raw fields) into `ui-core`. Windows still builds via `ui-win32`
re-exporting. No behaviour change.

**P2 — Define `Backend` + implement Win32 against it.** Introduce `Handle` and
the `backend()` facade; port `sys/`, `window/`, `gdi/`, `d2d/` to satisfy it
(the Win32 code becomes the reference implementation). Delete `Hwnd` from the
public API, keep a deprecated alias. Exit: the full Windows test suite passes
unchanged.

**P3 — De-Win32 the widget layer.**

- Convert the event model to portable `Event` + backend escape hatch; drop
  `DrawItem`'s `HDC` and raw codes.
- Move `theme/ctlcolor.rs`, `sys/theme.rs`, DWM/nc code into `ui-win32`.
- Reimplement category (b) widgets on the portable `Canvas`/paint contract.
- Add a CI guard: `ui-core` must not reference `crate::sys`, `Hwnd`, `windows::`,
  or raw Win32 constants.

**P4 — GTK4 backend (`ui-gtk`).** Implement `Backend` over gtk4-rs/Cairo/Pango;
native peers for (a); GLib main loop; portable `Canvas` over Cairo;
`Theme::system` via `GtkSettings`. Headless CI with Xvfb/Weston. Exit: demo
runs, category (a)+(b) widgets pass a shared conformance suite.

**P5 — Cocoa backend (`ui-cocoa`).** objc2/objc2-app-kit + CoreGraphics/CoreText;
`NSApplication` loop; `NSView` host; `NSMenu`/`NSAlert`/`NSScrollView`. Exit:
same conformance suite passes on macOS CI.

**P6 — Conformance, CI matrix, rename.** Parameterise `tests/common` by backend;
golden screenshots per backend; feature matrix builds; optional crate rename;
deprecate the `Hwnd` alias and the Win32-only public items.

## 6. Risks & the decisions that matter

1. **Event/paint inversion** (P3) is the highest-risk change and the true
   portability hinge. De-risk with a spike: build a minimal GTK backend that
   runs one window, one `Button`, and one custom-painted widget against the
   proposed traits *before* P2 is finalised.
2. **Menus** are structurally different (Cocoa's menubar is application-global;
   GTK4 dropped `GtkMenuBar`). `Menu` must become a `MenuModel`, not an `HMENU`
   wrapper.
3. **Native peers vs custom draw**: every custom look pushes a widget into
   category (b). Budget accordingly; `grid_view` is the proof the pattern scales.
4. **DPI/scale**: `Dip`/`Px` map to GTK's scale factor and Cocoa's
   `backingScaleFactor`; add a `Backend::scale_factor(handle)` and keep the
   current "convert once" discipline.
5. **Threading**: `Proxy` stays; only the wake mechanism differs (`PostMessage` /
   `MainContext::invoke` / `performSelectorOnMainThread`).
6. **Test infrastructure**: today's tests assume Win32 windows and
   `WIN32UI_DEMO_AUTOCLOSE_MS`; the harness needs a backend-parameterised window
   abstraction and a watchdog per backend.
7. **API break**: removing `Hwnd` and the raw `Message` variants is
   semver-major; stage it with deprecations.

## 7. Acceptance criteria

- `ui-core` contains no `unsafe`, no toolkit types, and no `sys`/`Hwnd`/raw
  constant references (enforced in CI).
- The same `App`/`Ui`/layout/`Theme` code compiles and runs unchanged on all
  three backends.
- Each backend passes the shared widget conformance suite plus per-backend
  golden screenshots (light + dark).
- Windows behaviour and the existing test suite are unchanged at the end of P3.
