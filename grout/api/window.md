# Module `/grout/window`

Layer 2 portable windowing and input module (`/grout/window`).

Provides:
- Portable window/input types (`WindowConfig`, `WindowFlags`, `InputState`, `WindowState`)
- Compiler-lowered boundary effects `GroutWindow` (`"grout.window"`) and `GroutInput` (`"grout.input"`)
- Main-thread-affined (`with [/thread/Affinity 'Main]`) vendored GLFW 3.4 desktop backend
- Browser `<canvas>` and DOM input helpers for `wasm32` hosts.

| Item | Kind | Summary |
| --- | --- | --- |
| [`BrowserSurfaceInfo`](#browsersurfaceinfo) | Type | Snapshot of a browser canvas surface after applying device pixel ratio scaling. |
| [`CursorShape`](#cursorshape) | Type | Platform pointer cursor shape hint shared with UI frameworks. |
| [`GlfwRuntime`](#glfwruntime) | Type | Scoped main-thread handle owning the global GLFW 3.4 runtime initialization lifecycle. |
| [`GlfwVersion`](#glfwversion) | Type | Runtime GLFW version triple reported by `glfwGetVersion`. |
| [`GlfwWindow`](#glfwwindow) | Type | Native desktop GLFW 3.4 window wrapper enforcing `/thread/Affinity 'Main`. |
| [`GroutInput`](#groutinput) | Effect | Compiler-lowered boundary effect (`"grout.input"`) exposing portable keyboard and pointer input. |
| [`GroutWindow`](#groutwindow) | Effect | Compiler-lowered boundary effect (`"grout.window"`) exposing portable window queries and controls. |
| [`InputState`](#inputstate) | Type | Portable fixed-width keyboard and pointer state polled once per frame. |
| [`KeyCode`](#keycode) | Type | Portable keyboard key identifier shared between native GLFW and browser DOM input bridges. |
| [`MouseButton`](#mousebutton) | Type | Portable mouse button identifier (`0` = left, `1` = right, `2` = middle). |
| [`WebCanvasConfig`](#webcanvasconfig) | Type | Configuration describing a browser HTML `<canvas>` surface bound to a WebGPU context. |
| [`WindowConfig`](#windowconfig) | Type | Portable window creation configuration for desktop GLFW and browser canvas hosts. |
| [`WindowFlags`](#windowflags) | Type | Boolean creation hints mapped to desktop GLFW window hints (ignored on headless/web where inapplicable). |
| [`WindowId`](#windowid) | Type | Unique 32-bit identifier for a logical application window. |
| [`WindowPlatform`](#windowplatform) | Type | Windowing backend platform selector for GLFW 3.4 runtime detection or browser canvas hosting. |
| [`WindowState`](#windowstate) | Type | Portable runtime state snapshot of a window and its input device state. |
| [`WindowStrings`](#windowstrings) | Type | Optional platform-specific string hints applied before desktop window creation. |
| [`applyBrowserResize`](#applybrowserresize) | Function | Synchronize a `BrowserSurfaceInfo` resize event into a freestanding `WindowState`. |
| [`charAt`](#charat) | Function | Return the `index`-th typed UTF-32 character queued for this frame via `GroutInput`. |
| [`charCount`](#charcount) | Function | Return the number of typed UTF-32 characters queued for the current frame via `GroutInput`. |
| [`clipboardText`](#clipboardtext) | Function | Read UTF-8 text from the platform clipboard into `dst` via `GroutWindow`. |
| [`computeCanvasSurface`](#computecanvassurface) | Function | Compute clamped WebGPU canvas framebuffer dimensions from CSS dimensions and `raw_dpr`. |
| [`contract`](#contract) | Constant | Boundary effects `GroutWindow` / `GroutInput` and freestanding state handlers submodule. |
| [`domButtonToMouseButton`](#dombuttontomousebutton) | Function | Map a browser `MouseEvent.button` index (`0` = left, `1` = middle, `2` = right) to a portable `MouseButton`. |
| [`domCodeToKeyCode`](#domcodetokeycode) | Function | Map a browser `KeyboardEvent.code` string (for example `"KeyW"`, `"Space"`, `"ArrowUp"`) to a portable `KeyCode`. |
| [`framebufferSize`](#framebuffersize) | Function | Return the physical framebuffer dimensions `[width, height]` via `GroutWindow`. |
| [`glfw_backend`](#glfw_backend) | Constant | Main-thread-affined native GLFW 3.4 runtime and window backend submodule. |
| [`glfw_ffi`](#glfw_ffi) | Constant | Raw C FFI bindings to vendored GLFW 3.4 submodule. |
| [`isKeyDown`](#iskeydown) | Function | Return `true` while `key` is held down via `GroutInput`. |
| [`isKeyPressed`](#iskeypressed) | Function | Return `true` on the frame `key` was freshly pressed via `GroutInput`. |
| [`isKeyRepeated`](#iskeyrepeated) | Function | Return `true` on the frame `key` generated a repeat event via `GroutInput`. |
| [`isMouseDown`](#ismousedown) | Function | Return `true` while mouse button `btn` is held down via `GroutInput`. |
| [`key_0`](#key_0) | Constant | Digit `0` key. |
| [`key_1`](#key_1) | Constant | Digit `1` key. |
| [`key_2`](#key_2) | Constant | Digit `2` key. |
| [`key_3`](#key_3) | Constant | Digit `3` key. |
| [`key_4`](#key_4) | Constant | Digit `4` key. |
| [`key_5`](#key_5) | Constant | Digit `5` key. |
| [`key_6`](#key_6) | Constant | Digit `6` key. |
| [`key_7`](#key_7) | Constant | Digit `7` key. |
| [`key_8`](#key_8) | Constant | Digit `8` key. |
| [`key_9`](#key_9) | Constant | Digit `9` key. |
| [`key_a`](#key_a) | Constant | Letter `A` key. |
| [`key_alt`](#key_alt) | Constant | Alt modifier key. |
| [`key_b`](#key_b) | Constant | Letter `B` key. |
| [`key_backspace`](#key_backspace) | Constant | Backspace key. |
| [`key_c`](#key_c) | Constant | Letter `C` key. |
| [`key_ctrl`](#key_ctrl) | Constant | Control modifier key. |
| [`key_d`](#key_d) | Constant | Letter `D` key. |
| [`key_delete`](#key_delete) | Constant | Delete key. |
| [`key_down`](#key_down) | Constant | Down arrow key. |
| [`key_e`](#key_e) | Constant | Letter `E` key. |
| [`key_end`](#key_end) | Constant | End navigation key. |
| [`key_enter`](#key_enter) | Constant | Enter / Return key. |
| [`key_escape`](#key_escape) | Constant | Escape key. |
| [`key_f`](#key_f) | Constant | Letter `F` key. |
| [`key_g`](#key_g) | Constant | Letter `G` key. |
| [`key_h`](#key_h) | Constant | Letter `H` key. |
| [`key_home`](#key_home) | Constant | Home navigation key. |
| [`key_i`](#key_i) | Constant | Letter `I` key. |
| [`key_j`](#key_j) | Constant | Letter `J` key. |
| [`key_k`](#key_k) | Constant | Letter `K` key. |
| [`key_l`](#key_l) | Constant | Letter `L` key. |
| [`key_left`](#key_left) | Constant | Left arrow key. |
| [`key_m`](#key_m) | Constant | Letter `M` key. |
| [`key_n`](#key_n) | Constant | Letter `N` key. |
| [`key_o`](#key_o) | Constant | Letter `O` key. |
| [`key_p`](#key_p) | Constant | Letter `P` key. |
| [`key_page_down`](#key_page_down) | Constant | Page Down navigation key. |
| [`key_page_up`](#key_page_up) | Constant | Page Up navigation key. |
| [`key_q`](#key_q) | Constant | Letter `Q` key. |
| [`key_r`](#key_r) | Constant | Letter `R` key. |
| [`key_right`](#key_right) | Constant | Right arrow key. |
| [`key_s`](#key_s) | Constant | Letter `S` key. |
| [`key_shift`](#key_shift) | Constant | Shift modifier key. |
| [`key_space`](#key_space) | Constant | Spacebar key. |
| [`key_super`](#key_super) | Constant | Super / Command / Meta modifier key. |
| [`key_t`](#key_t) | Constant | Letter `T` key. |
| [`key_tab`](#key_tab) | Constant | Tab key. |
| [`key_u`](#key_u) | Constant | Letter `U` key. |
| [`key_unknown`](#key_unknown) | Constant | Unknown or unmapped keyboard key. |
| [`key_up`](#key_up) | Constant | Up arrow key. |
| [`key_v`](#key_v) | Constant | Letter `V` key. |
| [`key_w`](#key_w) | Constant | Letter `W` key. |
| [`key_x`](#key_x) | Constant | Letter `X` key. |
| [`key_y`](#key_y) | Constant | Letter `Y` key. |
| [`key_z`](#key_z) | Constant | Letter `Z` key. |
| [`module_version`](#module_version) | Constant | Version tag of the `/grout/window` module contract. |
| [`mousePos`](#mousepos) | Function | Return the current pointer position `[x, y]` via `GroutInput`. |
| [`mouse_left`](#mouse_left) | Constant | Primary (left) mouse button. |
| [`mouse_middle`](#mouse_middle) | Constant | Middle (wheel) mouse button. |
| [`mouse_right`](#mouse_right) | Constant | Secondary (right) mouse button. |
| [`runGlfwWindow`](#runglfwwindow) | Function | Discharge `GroutWindow` and `GroutInput` directly against a live main-thread `GlfwWindow` and `WindowState`. |
| [`runWindowOnMainThread`](#runwindowonmainthread) | Function | Run a windowing operation requiring `/thread/Affinity 'Main`, enforcing main-thread execution at compile time. |
| [`runWithInputState`](#runwithinputstate) | Function | Discharge `GroutInput` directly against a freestanding `InputState`. |
| [`runWithWindowState`](#runwithwindowstate) | Function | Discharge both `GroutWindow` and `GroutInput` against a freestanding `WindowState`. |
| [`scrollX`](#scrollx) | Function | Return the accumulated horizontal scroll wheel delta for the current frame via `GroutInput`. |
| [`scrollY`](#scrolly) | Function | Return the accumulated vertical scroll wheel delta for the current frame via `GroutInput`. |
| [`setClipboardText`](#setclipboardtext) | Function | Write UTF-8 `text` to the platform clipboard via `GroutWindow`. |
| [`setCursorShape`](#setcursorshape) | Function | Request a pointer cursor shape hint via `GroutWindow`. |
| [`types`](#types) | Constant | Portable window, key code, mouse button, and input state types submodule. |
| [`web_backend`](#web_backend) | Constant | Browser `<canvas>` DPR and DOM keyboard/mouse mapping helpers submodule. |
| [`windowSize`](#windowsize) | Function | Return the logical window dimensions `[width, height]` via `GroutWindow`. |

## Effects

### `GroutInput`

```tess
GroutInput = effect
```

Compiler-lowered boundary effect (`"grout.input"`) exposing portable keyboard and pointer input.

**Operations**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `isKeyDown` | `fun U16 -> Bool` | Return `true` while `key` is currently held down. |
| `isKeyPressed` | `fun U16 -> Bool` | Return `true` on the frame `key` transitioned from released to pressed. |
| `isKeyRepeated` | `fun U16 -> Bool` | Return `true` on the frame `key` generated an OS key-repeat event. |
| `mouseX` | `fun () -> F32` | Return the pointer horizontal position in logical window coordinates. |
| `mouseY` | `fun () -> F32` | Return the pointer vertical position in logical window coordinates. |
| `isMouseDown` | `fun U8 -> Bool` | Return `true` while mouse button `btn` is held down. |
| `scrollX` | `fun () -> F32` | Return the accumulated horizontal scroll wheel delta for the current frame. |
| `scrollY` | `fun () -> F32` | Return the accumulated vertical scroll wheel delta for the current frame. |
| `charCount` | `fun () -> U32` | Return the number of typed UTF-32 Unicode scalar values queued for this frame. |
| `charAt` | `fun U32 -> U32` | Return the `index`-th typed UTF-32 character queued for this frame (`0` if out of bounds). |

### `GroutWindow`

```tess
GroutWindow = effect
```

Compiler-lowered boundary effect (`"grout.window"`) exposing portable window queries and controls.

**Operations**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `width` | `fun () -> U32` | Return the logical window width in screen coordinates / CSS pixels. |
| `height` | `fun () -> U32` | Return the logical window height in screen coordinates / CSS pixels. |
| `framebufferWidth` | `fun () -> U32` | Return the physical framebuffer width in pixels. |
| `framebufferHeight` | `fun () -> U32` | Return the physical framebuffer height in pixels. |
| `contentScale` | `fun () -> F32` | Return the current display DPI content scale factor (`>= 1.0`). |
| `shouldClose` | `fun () -> Bool` | Return `true` when the user or host has requested the window to close. |
| `requestClose` | `fun () -> ()` | Signal that the window should close at the end of the current frame. |
| `setTitle` | `fun $R: Region, ptr R slice U8 -> () with [/mem/Read R]` | Update the window title (or HTML document title in browser hosts). |
| `setCursorShape` | `fun CursorShape -> ()` | Request an OS/browser pointer cursor shape hint for the window surface. |
| `setClipboardText` | `fun $R: Region, ptr R slice U8 -> () with [/mem/Read R]` | Write UTF-8 `text` to the platform clipboard. |
| `clipboardText` | `fun $R: Region, ptr R slice U8 -> U32 with [/mem/Write R]` | Read UTF-8 text from the platform clipboard into `dst`, returning the number of bytes written. |
| `pollEvents` | `fun () -> ()` | Poll pending OS or browser window/input events. |

## Types

### `BrowserSurfaceInfo`

```tess
BrowserSurfaceInfo = BrowserSurfaceInfo
```

Snapshot of a browser canvas surface after applying device pixel ratio scaling.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.css_width` | `U32` | Logical CSS width in pixels. |
| `.css_height` | `U32` | Logical CSS height in pixels. |
| `.fb_width` | `U32` | Backing framebuffer width in device pixels. |
| `.fb_height` | `U32` | Backing framebuffer height in device pixels. |
| `.dpr` | `F32` | Effective clamped device pixel ratio. |

### `CursorShape`

```tess
CursorShape = CursorShape
```

Platform pointer cursor shape hint shared with UI frameworks.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.default` | `0` | Standard arrow pointer. |
| `.pointer` | `1` | Interactive hand/link pointer. |
| `.text` | `2` | Text I-beam selection cursor. |
| `.resize_ew` | `3` | Horizontal resize cursor. |
| `.resize_ns` | `4` | Vertical resize cursor. |
| `.grab` | `5` | Open-hand grab cursor. |
| `.grabbing` | `6` | Closed-hand active drag cursor. |
| `.not_allowed` | `7` | Disabled or forbidden action cursor. |

### `GlfwRuntime`

```tess
GlfwRuntime = newtype struct { .initialized: Bool = false, .platform: WindowPlatform = .any }
```

Scoped main-thread handle owning the global GLFW 3.4 runtime initialization lifecycle.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.initialized` | `Bool` | `true` when `glfwInit` succeeded and `deinit` has not yet run. |
| `.platform` | `WindowPlatform` | Active runtime platform chosen by GLFW. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `version` | `fun () -> GlfwVersion with [/host/Interop]` | Query the compiled GLFW library version without requiring initialization. |
| `platformSupported` | `fun platform: WindowPlatform -> Bool with [/host/Interop]` | Return `true` when this GLFW binary supports `platform` at runtime. |
| `init` | `fun () -> GlfwRuntime with [/host/Interop, /ctrl/Err, Affinity 'Main]` | Initialize GLFW 3.4 on the main thread using automatic runtime platform detection. |
| `initWithPlatform` | `fun platform: WindowPlatform -> GlfwRuntime with [/host/Interop, /ctrl/Err, Affinity 'Main]` | Initialize GLFW 3.4 on the main thread targeting `platform` (for example `.null_headless` or `.x11`). |
| `deinit` | `fun $R: Region, self: ptr R GlfwRuntime -> () with [/host/Interop, /mem/Read R, /mem/Write R, Affinity 'Main]` | Terminate GLFW on the main thread when initialized. |
| `activePlatform` | `fun $R: Region, self: ptr R GlfwRuntime -> WindowPlatform with [/mem/Read R]` | Return the active GLFW platform selected at initialization. |
| `vulkanSupported` | `fun $R: Region, self: ptr R GlfwRuntime -> Bool with [/host/Interop, /mem/Read R]` | Return `true` when GLFW dynamically located a Vulkan loader and ICD. |
| `requiredVulkanExtensions` | `fun $R: Region, self: ptr R GlfwRuntime -> ptr 'C slice opt ptr 'C buffer [Attr sentinel 0] U8 with [/host/Interop, /ctrl/Err, /mem/Read R]` | Return the Vulkan instance extension C-strings required by GLFW to create window surfaces. |
| `pollEvents` | `fun $R: Region, self: ptr R GlfwRuntime -> () with [/host/Interop, /mem/Read R, Affinity 'Main]` | Process all pending OS window and input events on the main thread. |

### `GlfwVersion`

```tess
GlfwVersion = GlfwVersion
```

Runtime GLFW version triple reported by `glfwGetVersion`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.major` | `I32` | Major version (`3`). |
| `.minor` | `I32` | Minor version (`4`). |
| `.rev` | `I32` | Patch revision (`0`). |

### `GlfwWindow`

```tess
GlfwWindow = newtype struct { .handle: opt ptr 'C GLFWwindow = null, .id: WindowId = /op/convert WindowId 1, .vsync: Bool = true, .platform: WindowPlatform = .any, .cursors: array 8 opt ptr 'C GLFWcursor = /op/repeat (array 8 opt ptr 'C GLFWcursor) (array 1 opt ptr 'C GLFWcursor [null]) 8, .active_cursor: CursorShape = .default, .cb_state: opt ptr 'C struct { .chars: array 32 U32 = /op/repeat (array 32 U32) (array 1 U32 [/op/convert U32 0]) 32, .char_count: U8 = 0, .scroll_x: F32 = 0.0, .scroll_y: F32 = 0.0, .pressed: array 256 U8 = /op/repeat (array 256 U8) (array 1 U8 [/op/convert U8 0]) 256, .repeats: array 256 U8 = /op/repeat (array 256 U8) (array 1 U8 [/op/convert U8 0]) 256 } = null }
```

Native desktop GLFW 3.4 window wrapper enforcing `/thread/Affinity 'Main`.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.handle` | `opt ptr 'C GLFWwindow` | Underlying GLFW window handle (`null` after `destroy`). |
| `.id` | `WindowId` | Logical window identifier mirrored into `WindowState` and Host Meta-World. |
| `.vsync` | `Bool` | Requested vertical synchronization preference. |
| `.platform` | `WindowPlatform` | Active windowing platform. |
| `.cursors` | `array 8 opt ptr 'C GLFWcursor` | Cached standard GLFW cursors indexed by `CursorShape` backing value. |
| `.active_cursor` | `CursorShape` | Last applied cursor shape to avoid redundant OS cursor calls. |
| `.cb_state` | `opt ptr 'C struct { .chars: array 32 U32 = /op/repeat (array 32 U32) (array 1 U32 [/op/convert U32 0]) 32, .char_count: U8 = 0, .scroll_x: F32 = 0.0, .scroll_y: F32 = 0.0, .pressed: array 256 U8 = /op/repeat (array 256 U8) (array 1 U8 [/op/convert U8 0]) 256, .repeats: array 256 U8 = /op/repeat (array 256 U8) (array 1 U8 [/op/convert U8 0]) 256 }` | Heap-allocated per-window callback staging state attached via `glfwSetWindowUserPointer`. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `create` | `fun cfg: WindowConfig -> GlfwWindow with [/host/Interop, /ctrl/Err, /mem/Read 'C, /mem/Write 'C, Alloc 'C, Affinity 'Main]` | Create a new client-API-free (`GLFW_NO_API`) desktop window on the main thread. |
| `destroy` | `fun $R: Region, self: ptr R GlfwWindow -> () with [/host/Interop, /mem/Read R, /mem/Write R, /mem/Read 'C, /mem/Write 'C, Alloc 'C, Affinity 'Main]` | Destroy the underlying GLFW window and any cached cursors on the main thread. |
| `createVulkanSurfaceRaw` | `fun $R: Region, self: ptr R GlfwWindow, vk_instance: opt ptr 'C Opaque, $Rs: Region, out_surface: ptr Rs opt ptr 'C Opaque -> I32 with [/host/Interop, /mem/Read R, /mem/Write Rs, Affinity 'Main]` | Create a Vulkan `VkSurfaceKHR` via GLFW using opaque handles, returning the raw `VkResult` code. |
| `nativeHandleU64` | `fun $R: Region, self: ptr R GlfwWindow -> U64 with [/mem/Read R]` | Return an opaque 64-bit integer token representing the native `GLFWwindow*` pointer. |
| `show` | `fun $R: Region, self: ptr R GlfwWindow -> () with [/host/Interop, /mem/Read R, Affinity 'Main]` | Make the window visible on the main thread. |
| `hide` | `fun $R: Region, self: ptr R GlfwWindow -> () with [/host/Interop, /mem/Read R, Affinity 'Main]` | Hide the window on the main thread. |
| `shouldClose` | `fun $R: Region, self: ptr R GlfwWindow -> Bool with [/host/Interop, /mem/Read R]` | Return `true` when the window has been closed or marked to close. |
| `setShouldClose` | `fun $R: Region, self: ptr R GlfwWindow, close: Bool -> () with [/host/Interop, /mem/Read R, Affinity 'Main]` | Set the window close request flag. |
| `setTitle` | `fun $R: Region, self: ptr R GlfwWindow, $Rt: Region, title: ptr Rt slice U8 -> () with [/host/Interop, /mem/Read R, /mem/Read Rt, Affinity 'Main]` | Update the OS window title on the main thread. |
| `setSize` | `fun $R: Region, self: ptr R GlfwWindow, width: U32, height: U32 -> () with [/host/Interop, /mem/Read R, Affinity 'Main]` | Resize the logical window dimensions on the main thread. |
| `windowSize` | `fun $R: Region, self: ptr R GlfwWindow -> vec 2 U32 with [/host/Interop, /mem/Read R]` | Query the logical window size `[width, height]` in screen coordinates. |
| `framebufferSize` | `fun $R: Region, self: ptr R GlfwWindow -> vec 2 U32 with [/host/Interop, /mem/Read R]` | Query the physical framebuffer size `[width, height]` in pixels. |
| `contentScale` | `fun $R: Region, self: ptr R GlfwWindow -> F32 with [/host/Interop, /mem/Read R]` | Query the horizontal display DPI content scale (`1.0` fallback). |
| `setCursorShape` | `fun $R: Region, self: ptr R GlfwWindow, shape: CursorShape -> () with [/host/Interop, /mem/Read R, /mem/Write R, Affinity 'Main]` | Apply a standard platform cursor shape hint to the GLFW window on the main thread. |
| `setClipboardText` | `fun $R: Region, self: ptr R GlfwWindow, $Rt: Region, text: ptr Rt slice U8 -> () with [/host/Interop, /mem/Read R, /mem/Read Rt, Affinity 'Main]` | Copy UTF-8 `text` into the OS clipboard on the main thread (up to 1024 bytes, UTF-8 safe). |
| `clipboardText` | `fun $R: Region, self: ptr R GlfwWindow, $Rd: Region, dst: ptr Rd slice U8 -> U32 with [/host/Interop, /mem/Read R, /mem/Write Rd, /mem/Read 'C, Affinity 'Main]` | Read UTF-8 text from the OS clipboard into `dst`, returning the number of bytes written. |
| `pollInput` | `fun $R: Region, self: ptr R GlfwWindow, $Ri: Region, dst: ptr Ri InputState -> () with [/host/Interop, /mem/Read R, /mem/Read Ri, /mem/Write Ri, /mem/Read 'C, /mem/Write 'C, Affinity 'Main]` | Sample GLFW keyboard, mouse, scroll, key-repeat, and typed UTF-32 character state into `InputState`. |
| `syncState` | `fun $R: Region, self: ptr R GlfwWindow, $Rs: Region, dst: ptr Rs WindowState -> () with [/host/Interop, /mem/Read R, /mem/Read Rs, /mem/Write Rs]` | Synchronize window dimensions, DPI scale, close flag, and native handle into `WindowState`. |
| `syncMetaWorld` | `fun $R: Region, self: ptr R GlfwWindow, $Rs: Region, state: ptr Rs WindowState, $Rm: Region, $RM: Region, meta: ptr Rm (MetaWorld RM), entity: EntityId -> () with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Read Rs, /mem/Write Rs, /mem/Read Rm, /mem/Read RM, /mem/Write Rm, /mem/Write RM, Alloc RM]` | Update the `ecs/WindowHandle` component on `entity` inside the Host `MetaWorld`. |

### `InputState`

```tess
InputState = newtype struct { .keys_down: array 256 U8 = /op/repeat (array 256 U8) (array 1 U8 [/op/convert U8 0]) 256, .keys_pressed: array 256 U8 = /op/repeat (array 256 U8) (array 1 U8 [/op/convert U8 0]) 256, .keys_repeated: array 256 U8 = /op/repeat (array 256 U8) (array 1 U8 [/op/convert U8 0]) 256, .mouse_x: F32 = 0.0, .mouse_y: F32 = 0.0, .scroll_x: F32 = 0.0, .scroll_y: F32 = 0.0, .mouse_buttons: U8 = 0, .mouse_buttons_pressed: U8 = 0, .mouse_buttons_released: U8 = 0, .chars: array 32 U32 = /op/repeat (array 32 U32) (array 1 U32 [/op/convert U32 0]) 32, .char_count: U8 = 0 }
```

Portable fixed-width keyboard and pointer state polled once per frame.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.keys_down` | `array 256 U8` | Level-triggered key state (`1` = currently held). |
| `.keys_pressed` | `array 256 U8` | Edge-triggered key transitions (`1` = pressed on the current frame). |
| `.keys_repeated` | `array 256 U8` | Edge-triggered key-repeat events (`1` = OS repeat fired on the current frame). |
| `.mouse_x` | `F32` | Pointer horizontal position in logical window coordinates. |
| `.mouse_y` | `F32` | Pointer vertical position in logical window coordinates. |
| `.scroll_x` | `F32` | Accumulated horizontal scroll delta for the current frame. |
| `.scroll_y` | `F32` | Accumulated vertical scroll delta for the current frame. |
| `.mouse_buttons` | `U8` | Bitmask of currently pressed mouse buttons (bit `btn`). |
| `.mouse_buttons_pressed` | `U8` | Bitmask of mouse buttons freshly pressed on the current frame. |
| `.mouse_buttons_released` | `U8` | Bitmask of mouse buttons freshly released on the current frame. |
| `.chars` | `array 32 U32` | Per-frame ring of typed UTF-32 Unicode scalar values. |
| `.char_count` | `U8` | Number of populated UTF-32 codepoints in `chars`. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `empty` | `InputState` | Empty initial input state with no pressed keys or buttons. |
| `clearFrameTransitions` | `fun $R: Region, self: ptr R InputState -> () with [/mem/Write R]` | Clear per-frame edge transitions (`keys_pressed`, `keys_repeated`, mouse edges, scroll deltas, and typed chars). |
| `setKey` | `fun $R: Region, self: ptr R InputState, key: U16, down: Bool -> () with [/mem/Read R, /mem/Write R]` | Update the level state of `key` and record a fresh press edge on `false -> true`. |
| `setKeyRepeat` | `fun $R: Region, self: ptr R InputState, key: U16 -> () with [/mem/Read R, /mem/Write R]` | Record a discrete OS key-repeat event for `key` on the current frame. |
| `isKeyDown` | `fun $R: Region, self: ptr R InputState, key: U16 -> Bool with [/mem/Read R]` | Return `true` while `key` is held down. |
| `isKeyPressed` | `fun $R: Region, self: ptr R InputState, key: U16 -> Bool with [/mem/Read R]` | Return `true` on the frame `key` transitioned from up to down. |
| `isKeyRepeated` | `fun $R: Region, self: ptr R InputState, key: U16 -> Bool with [/mem/Read R]` | Return `true` on the frame `key` generated an OS key-repeat event. |
| `pushChar` | `fun $R: Region, self: ptr R InputState, cp: U32 -> () with [/mem/Read R, /mem/Write R]` | Append a typed UTF-32 Unicode scalar value to this frame's character queue. |
| `charCount` | `fun $R: Region, self: ptr R InputState -> U32 with [/mem/Read R]` | Return the number of typed UTF-32 characters queued for the current frame. |
| `charAt` | `fun $R: Region, self: ptr R InputState, index: U32 -> U32 with [/mem/Read R]` | Return the `index`-th typed UTF-32 character queued for this frame (`0` if out of bounds). |
| `setMousePos` | `fun $R: Region, self: ptr R InputState, x: F32, y: F32 -> () with [/mem/Write R]` | Update the pointer coordinates `(x, y)`. |
| `mousePos` | `fun $R: Region, self: ptr R InputState -> vec 2 F32 with [/mem/Read R]` | Return the current pointer coordinates as a `Vec2`. |
| `setMouseButton` | `fun $R: Region, self: ptr R InputState, btn: U8, down: Bool -> () with [/mem/Read R, /mem/Write R]` | Update whether mouse button `btn` is pressed and record press/release edges. |
| `isMouseDown` | `fun $R: Region, self: ptr R InputState, btn: U8 -> Bool with [/mem/Read R]` | Return `true` while mouse button `btn` is held down. |
| `isMousePressed` | `fun $R: Region, self: ptr R InputState, btn: U8 -> Bool with [/mem/Read R]` | Return `true` when mouse button `btn` transitioned from up to down on this frame. |
| `isMouseReleased` | `fun $R: Region, self: ptr R InputState, btn: U8 -> Bool with [/mem/Read R]` | Return `true` when mouse button `btn` transitioned from down to up on this frame. |
| `addScroll` | `fun $R: Region, self: ptr R InputState, dx: F32, dy: F32 -> () with [/mem/Read R, /mem/Write R]` | Accumulate a scroll wheel delta `(dx, dy)` for the current frame. |

### `KeyCode`

```tess
KeyCode = U16
```

Portable keyboard key identifier shared between native GLFW and browser DOM input bridges.

### `MouseButton`

```tess
MouseButton = U8
```

Portable mouse button identifier (`0` = left, `1` = right, `2` = middle).

### `WebCanvasConfig`

```tess
WebCanvasConfig = WebCanvasConfig
```

Configuration describing a browser HTML `<canvas>` surface bound to a WebGPU context.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.selector` | `ptr 'Constant slice U8` | CSS selector identifying the target `<canvas>` element. |
| `.css_width` | `U32` | Initial CSS logical width in pixels. |
| `.css_height` | `U32` | Initial CSS logical height in pixels. |
| `.max_dpr` | `F32` | Maximum device pixel ratio cap (prevents excessive 4K backing buffers on mobile). |
| `.premultiplied_alpha` | `Bool` | Request an alpha-premultiplied WebGPU canvas swapchain. |

### `WindowConfig`

```tess
WindowConfig = WindowConfig
```

Portable window creation configuration for desktop GLFW and browser canvas hosts.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.title` | `ptr 'Constant slice U8` | Initial window title or HTML document/canvas label. |
| `.width` | `U32` | Initial logical width in screen coordinates / CSS pixels. |
| `.height` | `U32` | Initial logical height in screen coordinates / CSS pixels. |
| `.position` | `opt vec 2 I32` | Optional initial screen position `(x, y)` on desktop backends. |
| `.vsync` | `Bool` | Enable vertical synchronization when supported by the presentation surface. |
| `.flags` | `WindowFlags` | Desktop boolean window creation flags. |
| `.strings` | `WindowStrings` | Optional platform-specific string hints. |
| `.platform` | `WindowPlatform` | Requested windowing platform backend (`.any` by default). |

### `WindowFlags`

```tess
WindowFlags = WindowFlags
```

Boolean creation hints mapped to desktop GLFW window hints (ignored on headless/web where inapplicable).

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.focused` | `Bool` | Give the window initial input focus on creation. |
| `.iconified` | `Bool` | Start the window minimized / iconified. |
| `.visible` | `Bool` | Show the window immediately on creation. |
| `.maximized` | `Bool` | Start the window maximized. |
| `.decorated` | `Bool` | Draw OS title bar and border decorations. |
| `.floating` | `Bool` | Keep the window floating above regular windows. |
| `.resizable` | `Bool` | Allow user resizing of the window. |
| `.auto_iconify` | `Bool` | Automatically iconify fullscreen windows on focus loss. |
| `.focus_on_show` | `Bool` | Focus the window whenever `show` is called. |
| `.center_cursor` | `Bool` | Center the cursor when entering fullscreen mode. |
| `.scale_to_monitor` | `Bool` | Scale window dimensions automatically to monitor DPI. |
| `.scale_framebuffer` | `Bool` | Scale framebuffer to monitor content scale on high-DPI displays. |
| `.transparent_framebuffer` | `Bool` | Request a transparent compositor framebuffer when supported. |
| `.mouse_passthrough` | `Bool` | Allow mouse events to pass through the window. |
| `.cocoa_graphics_switching` | `Bool` | Enable automatic GPU switching on macOS Cocoa. |
| `.win32_keyboard_menu` | `Bool` | Enable Alt+Space keyboard menu on Win32. |
| `.win32_showdefault` | `Bool` | Honor Win32 `STARTUPINFO` show state on first show. |

### `WindowId`

```tess
WindowId = newtype U32
```

Unique 32-bit identifier for a logical application window.

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `invalid` | `WindowId` | Sentinel invalid window identifier (`0`). |
| `primary` | `WindowId` | Primary default application window identifier (`1`). |
| `raw` | `fun self: WindowId -> U32` | Return the underlying 32-bit identifier value. |
| `isValid` | `fun self: WindowId -> Bool` | Return `true` when this identifier is non-zero. |

### `WindowPlatform`

```tess
WindowPlatform = WindowPlatform
```

Windowing backend platform selector for GLFW 3.4 runtime detection or browser canvas hosting.

**Variants**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.any` | `0` | Automatic runtime detection (Wayland/X11/Win32/Cocoa/Null). |
| `.wayland` | `1` | Linux Wayland backend (dynamically loaded via `dlopen`). |
| `.x11` | `2` | Linux X11 backend (dynamically loaded via `dlopen`, useful for RenderDoc). |
| `.win32` | `3` | Windows Win32 backend. |
| `.cocoa` | `4` | macOS Cocoa backend. |
| `.null_headless` | `5` | Headless GLFW Null platform for automated testing and CI. |
| `.web_canvas` | `6` | Browser HTML `<canvas>` WebGPU/DOM backend (`wasm32`). |

### `WindowState`

```tess
WindowState = newtype struct { .window_id: WindowId = /op/convert WindowId 1, .width: U32 = 1280, .height: U32 = 720, .fb_width: U32 = 1280, .fb_height: U32 = 720, .content_scale: F32 = 1.0, .is_primary: Bool = true, .is_open: Bool = true, .should_close: Bool = false, .focused: Bool = true, .native_handle: U64 = 0, .platform: WindowPlatform = .null_headless, .title: ShortName = ShortName { .buf: BoundedArray U8 64 { .buffer: undefined, .count: 0 } }, .input: InputState = InputState { .keys_down: /op/repeat (array 256 U8) (array 1 U8 [/op/convert U8 0]) 256, .keys_pressed: /op/repeat (array 256 U8) (array 1 U8 [/op/convert U8 0]) 256, .keys_repeated: /op/repeat (array 256 U8) (array 1 U8 [/op/convert U8 0]) 256, .mouse_x: 0.0, .mouse_y: 0.0, .scroll_x: 0.0, .scroll_y: 0.0, .mouse_buttons: 0, .mouse_buttons_pressed: 0, .mouse_buttons_released: 0, .chars: /op/repeat (array 32 U32) (array 1 U32 [/op/convert U32 0]) 32, .char_count: 0 }, .cursor_shape: CursorShape = .default, .clipboard: array 256 U8 = /op/repeat (array 256 U8) (array 1 U8 [/op/convert U8 0]) 256, .clipboard_len: U16 = 0, .poll_count: U64 = 0 }
```

Portable runtime state snapshot of a window and its input device state.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.window_id` | `WindowId` | Logical window identifier. |
| `.width` | `U32` | Logical window width in screen coordinates. |
| `.height` | `U32` | Logical window height in screen coordinates. |
| `.fb_width` | `U32` | Physical framebuffer width in pixels. |
| `.fb_height` | `U32` | Physical framebuffer height in pixels. |
| `.content_scale` | `F32` | Display DPI content scale factor (`1.0` at standard DPI). |
| `.is_primary` | `Bool` | Whether this window is the primary application window. |
| `.is_open` | `Bool` | Whether the window is currently open. |
| `.should_close` | `Bool` | Whether a close request has been observed. |
| `.focused` | `Bool` | Whether the window currently holds OS/browser input focus. |
| `.native_handle` | `U64` | Opaque host handle token (`0` on headless or web canvas). |
| `.platform` | `WindowPlatform` | Active windowing platform. |
| `.title` | `ShortName` | Current window title (truncated to 64 UTF-8 bytes). |
| `.input` | `InputState` | Current keyboard and pointer input state. |
| `.cursor_shape` | `CursorShape` | Current requested pointer cursor shape hint. |
| `.clipboard` | `array 256 U8` | In-memory clipboard buffer used by headless tests and state-backed hosts. |
| `.clipboard_len` | `U16` | Byte length of `clipboard`. |
| `.poll_count` | `U64` | Number of times `pollEvents` has been invoked on this window. |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `fromConfig` | `fun cfg: WindowConfig -> WindowState` | Construct a `WindowState` initialized from `cfg`. |
| `setSize` | `fun $R: Region, self: ptr R WindowState, w: U32, h: U32 -> () with [/mem/Write R]` | Update logical window dimensions. |
| `setFramebufferSize` | `fun $R: Region, self: ptr R WindowState, w: U32, h: U32 -> () with [/mem/Write R]` | Update physical framebuffer dimensions. |
| `setTitle` | `fun $R: Region, self: ptr R WindowState, $Rt: Region, title: ptr Rt slice U8 -> () with [/mem/Write R, /mem/Read Rt]` | Update the stored window title. |
| `setClipboardText` | `fun $R: Region, self: ptr R WindowState, $Rt: Region, text: ptr Rt slice U8 -> () with [/mem/Write R, /mem/Read Rt]` | Update the stored clipboard text (truncated to 256 UTF-8 bytes). |
| `readClipboardText` | `fun $R: Region, self: ptr R WindowState, $Rd: Region, dst: ptr Rd slice U8 -> U32 with [/mem/Read R, /mem/Write Rd]` | Copy stored clipboard bytes into `dst`, returning the number of bytes written. |
| `toMetaWindowHandle` | `fun $R: Region, self: ptr R WindowState -> struct { .window_id: U32 = 0, .width: U32 = 0, .height: U32 = 0, .is_primary: Bool = false, .is_open: Bool = true, .native_handle: U64 = 0 } with [/mem/Read R]` | Project this window state into a Host Meta-World `ecs/WindowHandle` component. |

### `WindowStrings`

```tess
WindowStrings = WindowStrings
```

Optional platform-specific string hints applied before desktop window creation.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.cocoa_frame_name` | `opt ptr 'Constant slice U8` | macOS Cocoa frame autosave name. |
| `.x11_class_name` | `opt ptr 'Constant slice U8` | Linux X11 `WM_CLASS` class name. |
| `.x11_instance_name` | `opt ptr 'Constant slice U8` | Linux X11 `WM_CLASS` instance name. |
| `.wayland_app_id` | `opt ptr 'Constant slice U8` | Linux Wayland `xdg_toplevel` `app_id`. |

## Constants

### `contract`

```tess
contract : Module
```

Boundary effects `GroutWindow` / `GroutInput` and freestanding state handlers submodule.

### `glfw_backend`

```tess
glfw_backend : Module
```

Main-thread-affined native GLFW 3.4 runtime and window backend submodule.

### `glfw_ffi`

```tess
glfw_ffi : Module
```

Raw C FFI bindings to vendored GLFW 3.4 submodule.

### `key_0`

```tess
key_0 : U16
```

Digit `0` key.

### `key_1`

```tess
key_1 : U16
```

Digit `1` key.

### `key_2`

```tess
key_2 : U16
```

Digit `2` key.

### `key_3`

```tess
key_3 : U16
```

Digit `3` key.

### `key_4`

```tess
key_4 : U16
```

Digit `4` key.

### `key_5`

```tess
key_5 : U16
```

Digit `5` key.

### `key_6`

```tess
key_6 : U16
```

Digit `6` key.

### `key_7`

```tess
key_7 : U16
```

Digit `7` key.

### `key_8`

```tess
key_8 : U16
```

Digit `8` key.

### `key_9`

```tess
key_9 : U16
```

Digit `9` key.

### `key_a`

```tess
key_a : U16
```

Letter `A` key.

### `key_alt`

```tess
key_alt : U16
```

Alt modifier key.

### `key_b`

```tess
key_b : U16
```

Letter `B` key.

### `key_backspace`

```tess
key_backspace : U16
```

Backspace key.

### `key_c`

```tess
key_c : U16
```

Letter `C` key.

### `key_ctrl`

```tess
key_ctrl : U16
```

Control modifier key.

### `key_d`

```tess
key_d : U16
```

Letter `D` key.

### `key_delete`

```tess
key_delete : U16
```

Delete key.

### `key_down`

```tess
key_down : U16
```

Down arrow key.

### `key_e`

```tess
key_e : U16
```

Letter `E` key.

### `key_end`

```tess
key_end : U16
```

End navigation key.

### `key_enter`

```tess
key_enter : U16
```

Enter / Return key.

### `key_escape`

```tess
key_escape : U16
```

Escape key.

### `key_f`

```tess
key_f : U16
```

Letter `F` key.

### `key_g`

```tess
key_g : U16
```

Letter `G` key.

### `key_h`

```tess
key_h : U16
```

Letter `H` key.

### `key_home`

```tess
key_home : U16
```

Home navigation key.

### `key_i`

```tess
key_i : U16
```

Letter `I` key.

### `key_j`

```tess
key_j : U16
```

Letter `J` key.

### `key_k`

```tess
key_k : U16
```

Letter `K` key.

### `key_l`

```tess
key_l : U16
```

Letter `L` key.

### `key_left`

```tess
key_left : U16
```

Left arrow key.

### `key_m`

```tess
key_m : U16
```

Letter `M` key.

### `key_n`

```tess
key_n : U16
```

Letter `N` key.

### `key_o`

```tess
key_o : U16
```

Letter `O` key.

### `key_p`

```tess
key_p : U16
```

Letter `P` key.

### `key_page_down`

```tess
key_page_down : U16
```

Page Down navigation key.

### `key_page_up`

```tess
key_page_up : U16
```

Page Up navigation key.

### `key_q`

```tess
key_q : U16
```

Letter `Q` key.

### `key_r`

```tess
key_r : U16
```

Letter `R` key.

### `key_right`

```tess
key_right : U16
```

Right arrow key.

### `key_s`

```tess
key_s : U16
```

Letter `S` key.

### `key_shift`

```tess
key_shift : U16
```

Shift modifier key.

### `key_space`

```tess
key_space : U16
```

Spacebar key.

### `key_super`

```tess
key_super : U16
```

Super / Command / Meta modifier key.

### `key_t`

```tess
key_t : U16
```

Letter `T` key.

### `key_tab`

```tess
key_tab : U16
```

Tab key.

### `key_u`

```tess
key_u : U16
```

Letter `U` key.

### `key_unknown`

```tess
key_unknown : U16
```

Unknown or unmapped keyboard key.

### `key_up`

```tess
key_up : U16
```

Up arrow key.

### `key_v`

```tess
key_v : U16
```

Letter `V` key.

### `key_w`

```tess
key_w : U16
```

Letter `W` key.

### `key_x`

```tess
key_x : U16
```

Letter `X` key.

### `key_y`

```tess
key_y : U16
```

Letter `Y` key.

### `key_z`

```tess
key_z : U16
```

Letter `Z` key.

### `module_version`

```tess
module_version : U32
```

Version tag of the `/grout/window` module contract.

### `mouse_left`

```tess
mouse_left : U8
```

Primary (left) mouse button.

### `mouse_middle`

```tess
mouse_middle : U8
```

Middle (wheel) mouse button.

### `mouse_right`

```tess
mouse_right : U8
```

Secondary (right) mouse button.

### `types`

```tess
types : Module
```

Portable window, key code, mouse button, and input state types submodule.

### `web_backend`

```tess
web_backend : Module
```

Browser `<canvas>` DPR and DOM keyboard/mouse mapping helpers submodule.

## Functions

### `applyBrowserResize`

```tess
applyBrowserResize : fun
    $R: Region
    state: ptr R WindowState
    info: BrowserSurfaceInfo
-> ()
    with [/mem/Write R]
```

Synchronize a `BrowserSurfaceInfo` resize event into a freestanding `WindowState`.

### `charAt`

```tess
charAt : fun index: U32 -> U32 with [GroutInput]
```

Return the `index`-th typed UTF-32 character queued for this frame via `GroutInput`.

### `charCount`

```tess
charCount : fun () -> U32 with [GroutInput]
```

Return the number of typed UTF-32 characters queued for the current frame via `GroutInput`.

### `clipboardText`

```tess
clipboardText : fun $R: Region, dst: ptr R slice U8 -> U32
    with [/mem/Write R, GroutWindow]
```

Read UTF-8 text from the platform clipboard into `dst` via `GroutWindow`.

### `computeCanvasSurface`

```tess
computeCanvasSurface : fun
    css_width: U32
    css_height: U32
    raw_dpr: F32
    max_dpr: F32
-> BrowserSurfaceInfo
```

Compute clamped WebGPU canvas framebuffer dimensions from CSS dimensions and `raw_dpr`.

### `domButtonToMouseButton`

```tess
domButtonToMouseButton : fun button: U32 -> opt U8
```

Map a browser `MouseEvent.button` index (`0` = left, `1` = middle, `2` = right) to a portable `MouseButton`.

### `domCodeToKeyCode`

```tess
domCodeToKeyCode : fun $R: Region, code: ptr R slice U8 -> U16
    with [/mem/Read R]
```

Map a browser `KeyboardEvent.code` string (for example `"KeyW"`, `"Space"`, `"ArrowUp"`) to a portable `KeyCode`.

### `framebufferSize`

```tess
framebufferSize : fun () -> vec 2 U32 with [GroutWindow]
```

Return the physical framebuffer dimensions `[width, height]` via `GroutWindow`.

### `isKeyDown`

```tess
isKeyDown : fun key: U16 -> Bool with [GroutInput]
```

Return `true` while `key` is held down via `GroutInput`.

### `isKeyPressed`

```tess
isKeyPressed : fun key: U16 -> Bool with [GroutInput]
```

Return `true` on the frame `key` was freshly pressed via `GroutInput`.

### `isKeyRepeated`

```tess
isKeyRepeated : fun key: U16 -> Bool with [GroutInput]
```

Return `true` on the frame `key` generated a repeat event via `GroutInput`.

### `isMouseDown`

```tess
isMouseDown : fun btn: U8 -> Bool with [GroutInput]
```

Return `true` while mouse button `btn` is held down via `GroutInput`.

### `mousePos`

```tess
mousePos : fun () -> vec 2 F32 with [GroutInput]
```

Return the current pointer position `[x, y]` via `GroutInput`.

### `runGlfwWindow`

```tess
runGlfwWindow : fun
    $Rw: Region
    win: ptr Rw GlfwWindow
    $Rs: Region
    state: ptr Rs WindowState
    $Out: Type
    $Rest: Row
    body: (fun () -> Out with [GroutWindow, GroutInput, ...Rest])
-> Out
    with [
        /host/Interop
        /mem/Read Rw
        /mem/Write Rw
        /mem/Read Rs
        /mem/Write Rs
        /mem/Read 'C
        /mem/Write 'C
        Affinity 'Main
        ...Rest
    ]
```

Discharge `GroutWindow` and `GroutInput` directly against a live main-thread `GlfwWindow` and `WindowState`.

### `runWindowOnMainThread`

```tess
runWindowOnMainThread : fun
    $Rw: Region
    state: ptr Rw WindowState
    $Out: Type
    $Rest: Row
    body: (fun () -> Out with [GroutWindow, GroutInput, Affinity 'Main, ...Rest])
-> Out
    with [/mem/Read Rw, /mem/Write Rw, Affinity 'Main, ...Rest]
```

Run a windowing operation requiring `/thread/Affinity 'Main`, enforcing main-thread execution at compile time.

### `runWithInputState`

```tess
runWithInputState : fun
    $Ri: Region
    input: ptr Ri InputState
    $Out: Type
    $Rest: Row
    body: (fun () -> Out with [GroutInput, ...Rest])
-> Out
    with [/mem/Read Ri, ...Rest]
```

Discharge `GroutInput` directly against a freestanding `InputState`.

### `runWithWindowState`

```tess
runWithWindowState : fun
    $Rw: Region
    state: ptr Rw WindowState
    $Out: Type
    $Rest: Row
    body: (fun () -> Out with [GroutWindow, GroutInput, ...Rest])
-> Out
    with [/mem/Read Rw, /mem/Write Rw, ...Rest]
```

Discharge both `GroutWindow` and `GroutInput` against a freestanding `WindowState`.

### `scrollX`

```tess
scrollX : fun () -> F32 with [GroutInput]
```

Return the accumulated horizontal scroll wheel delta for the current frame via `GroutInput`.

### `scrollY`

```tess
scrollY : fun () -> F32 with [GroutInput]
```

Return the accumulated vertical scroll wheel delta for the current frame via `GroutInput`.

### `setClipboardText`

```tess
setClipboardText : fun $R: Region, text: ptr R slice U8 -> ()
    with [/mem/Read R, GroutWindow]
```

Write UTF-8 `text` to the platform clipboard via `GroutWindow`.

### `setCursorShape`

```tess
setCursorShape : fun shape: CursorShape -> () with [GroutWindow]
```

Request a pointer cursor shape hint via `GroutWindow`.

### `windowSize`

```tess
windowSize : fun () -> vec 2 U32 with [GroutWindow]
```

Return the logical window dimensions `[width, height]` via `GroutWindow`.

