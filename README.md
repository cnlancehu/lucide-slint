<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/logo-dark.svg">
    <img src="./assets/logo-light.svg" alt="Lucide Slint" width="600">
  </picture>
</p>

<p align="center">
  <a href="https://crates.io/crates/lucide-slint"><img alt="Crates.io" src="https://img.shields.io/crates/v/lucide-slint"></a>
</p>

# Lucide Slint

Use [Lucide](https://lucide.dev/icons/) and [Lucide Lab](https://github.com/lucide-icons/lucide/tree/main/packages/lab) icons in [Slint](https://slint.dev/).
Pick an icon by name and bind its size, stroke, and fill to your UI. Lucide Slint draws each icon with Slint's [`Path`](https://docs.slint.dev/latest/docs/slint/reference/elements/path/) elements, so you can change its appearance without editing SVG files.

[Installation](#installation) · [Find an icon](#find-an-icon) · [Examples](#examples) · [API reference](#api-reference) · [Troubleshooting](#troubleshooting) · [Interactive tutorial](https://lance.hk/p/displaying-icons-in-slint/#tutorial)

<p align="center">
  <img src="./assets/example1.webp" width="712" alt="Five weather icons from sunrise to moonrise, each with a different stroke color">
</p>

After [installing the library](#installation), try this in `ui/main.slint`. Each `IconDisplay` draws one icon from `IconSet`.

```slint
import { IconDisplay, IconSet } from "@lucide";

export component MainWindow inherits Window {
    background: #151b2b;

    HorizontalLayout {
        padding: 24px;
        spacing: 32px;

        IconDisplay { icon: IconSet.Sunrise;   size: 36px; stroke: #ff997c; }
        IconDisplay { icon: IconSet.Sun;       size: 36px; stroke: #ffcf65; }
        IconDisplay { icon: IconSet.CloudSun;  size: 36px; stroke: #82e3bf; }
        IconDisplay { icon: IconSet.CloudRain; size: 36px; stroke: #80caff; }
        IconDisplay { icon: IconSet.MoonStar;  size: 36px; stroke: #bcabff; }
    }
}
```

## Installation

Start with a Slint **1.15+** project. For `no_std`, use **Slint 1.17+** and check the [software renderer requirements](#icons-are-missing-on-an-embedded-device).

### Rust with Cargo

Add `lucide-slint` alongside `slint-build` as a **build dependency**.

```sh
cargo add --build lucide-slint
```

In `build.rs`, register the bundled files with the Slint compiler. Replace `ui/main.slint` with your entry file and omit the `"lucide-lab"` line if you only need the main set.

```rust
use std::{collections::HashMap, path::PathBuf};

fn main() {
    let libraries = HashMap::from([
        ("lucide".into(), PathBuf::from(lucide_slint::lib())),
        ("lucide-lab".into(), PathBuf::from(lucide_slint::lib_lab())),
    ]);
    let config = slint_build::CompilerConfiguration::new().with_library_paths(libraries);
    slint_build::compile_with_config("ui/main.slint", config).unwrap();
}
```

### C++ with CMake

The release package requires **CMake 3.21+**. In `CMakeLists.txt`, fetch the package and add `LIBRARY_PATHS` to your existing `slint_target_sources` call. Substitute your target name and entry file.

```cmake
include(FetchContent)

FetchContent_Declare(
    LucideSlint
    URL https://github.com/cnlancehu/lucide-slint/releases/latest/download/cmake.tar.gz
)
FetchContent_MakeAvailable(LucideSlint)

slint_target_sources(my_application ui/main.slint
    LIBRARY_PATHS ${LucideSlint_LIBRARY_PATHS}
)
```

For the main set alone, use `${LucideSlint_LUCIDE_LIBRARY_PATH}` in place of `${LucideSlint_LIBRARY_PATHS}`.

### Manual installation

Download [`lucide.slint`](https://github.com/cnlancehu/lucide-slint/releases/latest/download/lucide.slint) and place it beside `ui/main.slint`. For Lab icons, put [`lucide-lab.slint`](https://github.com/cnlancehu/lucide-slint/releases/latest/download/lucide-lab.slint) in the same directory. It imports `lucide.slint` by filename.

Replace the `@lucide` and `@lucide-lab` imports in the examples with relative paths.

```slint
import { IconDisplay, IconSet, Icon } from "lucide.slint";
import { LabIconSet } from "lucide-lab.slint";
```

## Find an icon

`IconSet` uses PascalCase names. For example, [`cloud-rain`](https://lucide.dev/icons/cloud-rain) becomes `IconSet.CloudRain`.

1. Select an icon in the [Lucide catalog](https://lucide.dev/icons/), such as `a-arrow-down`.
2. Click the arrow next to the **Copy** button to open the menu.
3. Choose **Copy Component Name** to copy `AArrowDown`. In Slint, use `IconSet.AArrowDown`.

<p align="center">
  <img src="./assets/find-an-icon.webp" width="712" alt="The Lucide catalog with a-arrow-down selected, the copy menu open, and Copy Component Name highlighted">
</p>

## Examples

For the first two examples, replace the `HorizontalLayout` in the weather window above.

### Fill an icon

<img align="right" src="./assets/example2.webp" width="30%" alt="A cloud outline and the same cloud with a blue fill">

Use `stroke` for the outline and `stroke-fill` for the interior. A fill is visible where the path encloses an area. Shapes already filled in the original SVG use the `stroke` brush for their fill.

```slint
HorizontalLayout {
    padding: 20px;
    spacing: 24px;

    IconDisplay {
        icon: IconSet.Cloud;
        size: 48px;
        stroke: #a8dcff;
    }
    IconDisplay {
        icon: IconSet.Cloud;
        size: 48px;
        stroke: #a8dcff;
        stroke-fill: #3785c5;
    }
}
```

### Keep the stroke width fixed

<img align="right" src="./assets/example3.webp" width="30%" alt="Two 48px suns with a 4px stroke on the left and a 2px stroke on the right">

Both suns use the default `stroke-width` of `2`. Doubling the icon size from `24px` to `48px` doubles the stroke to `4px` on the left. On the right, `absolute-stroke-width: true` keeps it at `2px`.

```slint
HorizontalLayout {
    padding: 20px;
    spacing: 24px;

    IconDisplay {
        icon: IconSet.Sun;
        size: 48px;
        stroke: #ffcf65;
    }
    IconDisplay {
        icon: IconSet.Sun;
        size: 48px;
        stroke: #ffcf65;
        absolute-stroke-width: true;
    }
}
```

### Share a style across Lucide and Lucide Lab

<img align="right" src="./assets/example4.webp" width="30%" alt="A Lucide snowflake and a Lucide Lab snowman with matching mint strokes">

Both sets return the same `Icon` type. Inherit from `IconDisplay` to define the size, color, and line weight once. This example requires both libraries.

```slint
import { IconDisplay, IconSet } from "@lucide";
import { LabIconSet } from "@lucide-lab";

component WinterIcon inherits IconDisplay {
    size: 48px;
    stroke: #91eedb;
    stroke-width: 1.5;
}

export component MainWindow inherits Window {
    background: #151b2b;

    HorizontalLayout {
        padding: 20px;
        spacing: 24px;

        WinterIcon { icon: IconSet.Snowflake; }
        WinterIcon { icon: LabIconSet.Snowman; }
    }
}
```

### Accept an optional icon

<img align="right" src="./assets/example5.webp" width="30%" alt="A rain icon beside the forecast and a timestamp below it with no icon or extra indentation">

Declare an `Icon` property on your component. An empty icon has no paths, so a conditional `IconDisplay` lets the label use the full row when the caller omits the icon.

```slint
import { Icon, IconDisplay, IconSet } from "@lucide";

component ForecastRow inherits HorizontalLayout {
    in property <Icon> icon;
    in property <string> label;
    spacing: 8px;

    if root.icon.paths.length > 0: IconDisplay {
        icon: root.icon;
        stroke: #80caff;
    }
    Text { text: root.label; color: white; vertical-alignment: center; }
}

export component MainWindow inherits Window {
    background: #151b2b;

    VerticalLayout {
        padding: 16px;
        spacing: 8px;
        ForecastRow { icon: IconSet.CloudRain; label: "Rain until noon"; }
        ForecastRow { label: "Updated 5 minutes ago"; }
    }
}
```

## API reference

### IconDisplay

| Property                  | Type     | Default       | Effect                                                        |
| ------------------------- | -------- | ------------- | ------------------------------------------------------------- |
| `icon`                    | `Icon`   | Empty         | Selects the paths to draw.                                    |
| `size`                    | `length` | `24px`        | Sets both width and height.                                   |
| `stroke`                  | `brush`  | `#fff`        | Paints outlines and originally filled shapes.                 |
| `stroke-fill`             | `brush`  | `transparent` | Fills paths that have no fill in the source SVG.              |
| `stroke-width`            | `float`  | `2`           | Sets the base line width at `24px`.                           |
| `absolute-stroke-width`   | `bool`   | `false`       | Keeps the line width constant in logical pixels when enabled. |
| `calculated-stroke-width` | `length` | Computed      | Reports the effective line width (read-only).                 |

### Library exports

| Import        | Name          | Purpose                                                                        |
| ------------- | ------------- | ------------------------------------------------------------------------------ |
| `@lucide`     | `IconDisplay` | Component that draws an icon.                                                  |
| `@lucide`     | `IconSet`     | Global with one `Icon` property per Lucide icon.                               |
| `@lucide`     | `Icon`        | Struct containing a list of paths (`paths: [PathElem]`).                       |
| `@lucide`     | `PathElem`    | Struct with the path commands (`command`) and original fill flag (`has_fill`). |
| `@lucide-lab` | `LabIconSet`  | Global with one `Icon` property per Lucide Lab icon.                           |

## Troubleshooting

### The editor cannot find `@lucide`

If the application builds but your editor reports a missing import, point the language server to the same `.slint` files as the compiler. For example, if you keep copies in `ui/icons/`, add this to `.vscode/settings.json`.

```json
{
    "slint.libraryPaths": {
        "lucide": "ui/icons/lucide.slint",
        "lucide-lab": "ui/icons/lucide-lab.slint"
    }
}
```

Other editors can pass `-L lucide=ui/icons/lucide.slint -L lucide-lab=ui/icons/lucide-lab.slint` to [`slint-lsp`](https://docs.slint.dev/latest/docs/slint/guide/language/coding/file/). Omit the Lab mapping if unused.

### A widget expects an `image`

An `Icon` stores path data. Slint cannot assign it to an `image` property such as `Image.source`. Use an SVG or bitmap for widgets that require an `image`, or [accept an `Icon` in your own component](#accept-an-optional-icon) and draw it with `IconDisplay`.

### Icons are missing on an embedded device

Slint's [software renderer](https://docs.slint.dev/latest/docs/slint/guide/backends-and-renderers/backends_and_renderers/) draws `Path` elements only when rendering into a buffer. Line-by-line rendering skips them. In Rust `no_std` builds, also enable the `software-renderer-path` feature on the `slint` dependency.

## License

Lucide Slint is available under the [MIT License](LICENSE-MIT) or the [Apache License 2.0](LICENSE-APACHE), at your option.
See the [Lucide license](https://github.com/lucide-icons/lucide/blob/main/LICENSE) for the icon licenses and Feather attribution.
