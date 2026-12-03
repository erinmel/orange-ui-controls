# Orange UI Controls

Reusable, theme-aware controls for Rust applications using egui 0.37. The library includes settings layouts, form and navigation controls, dock panels, palette search, device and file pickers, audio meters, and media controls. The host owns application state, translations, and the devices or services that supply data.

The first standalone release is extracted from [OrangeEditor at `28765e1`](https://github.com/erinmel/OrangeEditor/tree/28765e1ee3aa16d37af544fd000a05837cda5666/app/crates/platform/orange-ui-controls). It carries the widget sources, unit tests and desktop component tests. OrangeEditor's full desktop gallery stays with that project because its live media examples depend on `orange-audio` and `orange-media`.

## Use in another application

```toml
[dependencies]
egui = { version = "=0.37.0", default-features = false, features = ["default_fonts"] }
orange-ui-controls = { git = "https://github.com/erinmel/orange-ui-controls.git", tag = "v0.2.1-preview" }
```

Use `default-features = false` to omit icon font integrations. Enable `native-dialogs` to use the `rfd` file dialog adapter. The platform screen picker uses desktop APIs selected at build time. For a local checkout Cargo also supports a `path` dependency.

```rust
use orange_ui_controls::{CheckStyle, Surface, checkbox};

fn settings(ui: &mut egui::Ui, monitoring: &mut bool) {
    checkbox(ui, Surface::Panel, CheckStyle::Toggle, monitoring, "Monitor speech");
}
```

## Checks

```powershell
cargo fmt --all --check
cargo test --locked --all-features
cargo package --locked
```

Build with Rust 1.99.1. The package declares Rust 1.97.1 as its minimum supported version. Future shared control changes should have one source of truth. Until OrangeEditor adopts a pinned release of this crate, keep changes synchronized through deliberate imports. Check egui version and control types before sharing them across two dependency sources in one application.

Licensed under MIT or Apache-2.0, at your option.
