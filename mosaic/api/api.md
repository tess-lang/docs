# Module `/mosaic/api`

Engine versioning and top-level configuration types bridged directly to Layer 2 `/grout`.

| Item | Kind | Summary |
| --- | --- | --- |
| [`Config`](#config) | Type | Top-level realtime client configuration. |
| [`SemVer`](#semver) | Type |  |
| [`WindowConfig`](#windowconfig) | Type |  |
| [`WindowFlags`](#windowflags) | Type |  |
| [`WindowStrings`](#windowstrings) | Type |  |
| [`default_config`](#default_config) | Constant |  |
| [`default_window_config`](#default_window_config) | Constant |  |
| [`default_window_flags`](#default_window_flags) | Constant |  |
| [`default_window_strings`](#default_window_strings) | Constant |  |
| [`engine_name`](#engine_name) | Constant |  |
| [`engine_version`](#engine_version) | Constant |  |
| [`semver_none`](#semver_none) | Constant |  |
| [`vkSemanticVersion`](#vksemanticversion) | Function | Pack a `SemVer` into a Vulkan API version word. |

## Types

### `Config`

```tess
Config = Config
```

Top-level realtime client configuration.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.validation` | `Bool` |  |
| `.render_doc_compat` | `Bool` | Forces GLFW to use X11 on Linux for RenderDoc compatibility. |
| `.application_name` | `ptr 'Constant slice U8` |  |
| `.application_version` | `SemVer` |  |
| `.main_window` | `WindowConfig` |  |

### `SemVer`

```tess
SemVer = newtype struct { .major: U16 = 0, .minor: U16 = 0, .patch: U16 = 0 }
```

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.major` | `U16` |  |
| `.minor` | `U16` |  |
| `.patch` | `U16` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `zero` | `@0.0 { .major: 0, .minor: 0, .patch: 0 }` |  |
| `make` | `fun major: U16, minor: U16, patch: U16 -> @1.0` |  |
| `parse` | `fun $Rs: Region, raw: ptr Rs slice U8 -> @1.0 with [/ctrl/Err, /mem/Read Rs]` |  |
| `formatInto` | `fun self: @1.0, $Ro: Region, $R: Region, out: ptr Ro (ArrayList R U8) -> () with [/ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read Ro, /mem/Write Ro, Alloc R]` |  |

### `WindowConfig`

```tess
WindowConfig = WindowConfig
```

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.title` | `ptr 'Constant slice U8` |  |
| `.width` | `U32` |  |
| `.height` | `U32` |  |
| `.position` | `opt vec 2 I32` |  |
| `.vsync` | `Bool` |  |
| `.flags` | `WindowFlags` |  |
| `.strings` | `WindowStrings` |  |
| `.platform` | `enum [Attr backing U8] { .any = 0, .wayland = 1, .x11 = 2, .win32 = 3, .cocoa = 4, .null_headless = 5, .web_canvas = 6 }` |  |

### `WindowFlags`

```tess
WindowFlags = WindowFlags
```

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.focused` | `Bool` |  |
| `.iconified` | `Bool` |  |
| `.visible` | `Bool` |  |
| `.maximized` | `Bool` |  |
| `.decorated` | `Bool` |  |
| `.floating` | `Bool` |  |
| `.resizable` | `Bool` |  |
| `.auto_iconify` | `Bool` |  |
| `.focus_on_show` | `Bool` |  |
| `.center_cursor` | `Bool` |  |
| `.scale_to_monitor` | `Bool` |  |
| `.scale_framebuffer` | `Bool` |  |
| `.transparent_framebuffer` | `Bool` |  |
| `.mouse_passthrough` | `Bool` |  |
| `.cocoa_graphics_switching` | `Bool` |  |
| `.win32_keyboard_menu` | `Bool` |  |
| `.win32_showdefault` | `Bool` |  |

### `WindowStrings`

```tess
WindowStrings = WindowStrings
```

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.cocoa_frame_name` | `opt ptr 'Constant slice U8` |  |
| `.x11_class_name` | `opt ptr 'Constant slice U8` |  |
| `.x11_instance_name` | `opt ptr 'Constant slice U8` |  |
| `.wayland_app_id` | `opt ptr 'Constant slice U8` |  |

## Constants

### `default_config`

```tess
default_config : Config
```

### `default_window_config`

```tess
default_window_config : WindowConfig
```

### `default_window_flags`

```tess
default_window_flags : WindowFlags
```

### `default_window_strings`

```tess
default_window_strings : WindowStrings
```

### `engine_name`

```tess
engine_name : ptr 'Constant array 9 [Attr sentinel 0] U8
```

### `engine_version`

```tess
engine_version : SemVer
```

### `semver_none`

```tess
semver_none : SemVer
```

## Functions

### `vkSemanticVersion`

```tess
vkSemanticVersion : fun v: SemVer -> U32
```

Pack a `SemVer` into a Vulkan API version word.

