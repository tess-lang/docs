# Module `/mosaic/window`

Primary desktop window, Vulkan surface, and SwapChain abstraction built on Layer 2 `/grout/window`.

| Item | Kind | Summary |
| --- | --- | --- |
| [`FrameTarget`](#frametarget) | Type | Render target returned by `Window.beginFrame` / `Window.withFrame` when a swapchain image is acquired. |
| [`Window`](#window) | Type |  |

## Types

### `FrameTarget`

```tess
FrameTarget = FrameTarget
```

Render target returned by `Window.beginFrame` / `Window.withFrame` when a swapchain image is acquired.

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.target` | `RenderTarget` |  |
| `.extent` | `UVec2` |  |

### `Window`

```tess
Window = newtype struct { .gpu: opt ptr 'C Gpu = null, .grout_win: GlfwWindow = GlfwWindow { .handle: null, .id: /op/convert WindowId 1, .vsync: true, .platform: .any, .cursors: /op/repeat (array 8 opt ptr 'C GLFWcursor) (array 1 opt ptr 'C GLFWcursor [null]) 8, .active_cursor: .default, .cb_state: null }, .state: WindowState = WindowState { .window_id: /op/convert WindowId 1, .width: 1280, .height: 720, .fb_width: 1280, .fb_height: 720, .content_scale: 1.0, .is_primary: true, .is_open: true, .should_close: false, .focused: true, .native_handle: 0, .platform: .null_headless, .title: ShortName { .buf: BoundedArray U8 64 { .buffer: undefined, .count: 0 } }, .input: InputState { .keys_down: /op/repeat (array 256 U8) (array 1 U8 [/op/convert U8 0]) 256, .keys_pressed: /op/repeat (array 256 U8) (array 1 U8 [/op/convert U8 0]) 256, .keys_repeated: /op/repeat (array 256 U8) (array 1 U8 [/op/convert U8 0]) 256, .mouse_x: 0.0, .mouse_y: 0.0, .scroll_x: 0.0, .scroll_y: 0.0, .mouse_buttons: 0, .mouse_buttons_pressed: 0, .mouse_buttons_released: 0, .chars: /op/repeat (array 32 U32) (array 1 U32 [/op/convert U32 0]) 32, .char_count: 0 }, .cursor_shape: .default, .clipboard: /op/repeat (array 256 U8) (array 1 U8 [/op/convert U8 0]) 256, .clipboard_len: 0, .poll_count: 0 }, .surface: VkSurfaceKHR = null, .vsync: Bool = true, .swap_chain: SwapChain = SwapChain { .gpu: null, .surface_format: struct { .format: U32, .colorSpace: U32 } { .format: 0, .colorSpace: 0 }, .present_mode: 0, .vsync: true, .extent: UVec2 [0, 0], .requested_extent: UVec2 [0, 0], .needs_recreate: false, .handle: null, .swap_images: null, .swap_views: null, .swap_semaphores: null, .swap_image_count: 0, .image_index: 0, .avail_semaphores: array 2 opt ptr 'C VkSemaphore_T [null, null] } }
```

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.gpu` | `opt ptr 'C Gpu` |  |
| `.grout_win` | `GlfwWindow` |  |
| `.state` | `WindowState` |  |
| `.surface` | `VkSurfaceKHR` |  |
| `.vsync` | `Bool` |  |
| `.swap_chain` | `SwapChain` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `beginPreinit` | `fun $RI: Region, inst: ptr RI Instance, config: WindowConfig -> Window with [/host/Interop, /ctrl/Err, /mem/Read RI, /mem/Read 'C, /mem/Write 'C, Alloc 'C, Affinity 'Main]` | Pre-device initialization: creates the vendored GLFW 3.4 window via `/grout/window/GlfwWindow` and its `VkSurfaceKHR` before logical device creation. |
| `finalizePreinit` | `fun $R: Region, self: ptr R Window, $RG: Region, gpu: ptr RG Gpu -> () with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Read RG, /mem/Write R, /mem/Read 'C, /mem/Write 'C, Alloc 'C]` | Post-device initialization: attaches the `Gpu` and creates the initial `SwapChain`. |
| `destroyPreinit` | `fun $R: Region, self: ptr R Window, $RI: Region, inst: ptr RI Instance -> () with [/host/Interop, /mem/Read R, /mem/Read RI, /mem/Write R, /mem/Read 'C, /mem/Write 'C, Alloc 'C, Affinity 'Main]` | Destroys the Vulkan surface and GLFW window created by `beginPreinit`. |
| `init` | `fun $RG: Region, gpu: ptr RG Gpu, config: WindowConfig -> Window with [/host/Interop, /ctrl/Err, /mem/Read RG, /mem/Read 'C, /mem/Write 'C, Alloc 'C, Affinity 'Main]` | Convenience one-shot initialization for windows created after `Gpu` already exists. |
| `deinit` | `fun $R: Region, self: ptr R Window -> () with [/host/Interop, /mem/Read R, /mem/Write R, /mem/Read 'C, /mem/Write 'C, Alloc 'C, Affinity 'Main]` | Full teardown: destroys swapchain, Vulkan surface, and GLFW window. |
| `show` | `fun $R: Region, self: ptr R Window -> () with [/host/Interop, /mem/Read R, Affinity 'Main]` |  |
| `hide` | `fun $R: Region, self: ptr R Window -> () with [/host/Interop, /mem/Read R, Affinity 'Main]` |  |
| `shouldClose` | `fun $R: Region, self: ptr R Window -> Bool with [/host/Interop, /mem/Read R]` |  |
| `setShouldClose` | `fun $R: Region, self: ptr R Window, close: Bool -> () with [/host/Interop, /mem/Read R, Affinity 'Main]` |  |
| `setTitle` | `fun $R: Region, self: ptr R Window, $Rt: Region, title: ptr Rt slice U8 -> () with [/host/Interop, /mem/Read R, /mem/Read Rt, Affinity 'Main]` |  |
| `setSize` | `fun $R: Region, self: ptr R Window, size: UVec2 -> () with [/host/Interop, /mem/Read R, Affinity 'Main]` |  |
| `extent` | `fun $R: Region, self: ptr R Window -> UVec2 with [/host/Interop, /mem/Read R]` |  |
| `surfaceFormat` | `fun $R: Region, self: ptr R Window -> Format with [/ctrl/Err, /mem/Read R]` |  |
| `setCursorShape` | `fun $R: Region, self: ptr R Window, shape: CursorShape -> () with [/host/Interop, /mem/Read R, /mem/Write R, Affinity 'Main]` | Apply a platform pointer cursor shape hint to this desktop window. |
| `setClipboardText` | `fun $R: Region, self: ptr R Window, $Rt: Region, text: ptr Rt slice U8 -> () with [/host/Interop, /mem/Read R, /mem/Read Rt, Affinity 'Main]` | Copy UTF-8 `text` to the OS clipboard. |
| `clipboardText` | `fun $R: Region, self: ptr R Window, $Rd: Region, dst: ptr Rd slice U8 -> U32 with [/host/Interop, /mem/Read R, /mem/Write Rd, /mem/Read 'C, Affinity 'Main]` | Read UTF-8 text from the OS clipboard into `dst`, returning the number of bytes written. |
| `pollInput` | `fun $R: Region, self: ptr R Window, $RI: Region, dst: ptr RI InputState -> () with [/host/Interop, /mem/Read R, /mem/Read RI, /mem/Write RI, /mem/Write R, /mem/Read 'C, /mem/Write 'C, Affinity 'Main]` | Sample keyboard and mouse state into a portable `/grout/window/InputState` and refresh `WindowState`. |
| `syncMetaWorld` | `fun $R: Region, self: ptr R Window, $Rm: Region, $RM: Region, meta: ptr Rm (MetaWorld RM), entity: EntityId -> () with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Read Rm, /mem/Write Rm, /mem/Read RM, /mem/Write R, /mem/Write RM, Alloc RM]` | Mirror live window state into Host `MetaWorld`'s `WindowHandle` component on `entity`. |
| `beginFrame` | `fun $R: Region, self: ptr R Window, frame_id: U32, $RC: Region, cmd: ptr RC CommandBuffer -> opt FrameTarget with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Read RC, /mem/Write R, /mem/Write RC, /mem/Read 'C, /mem/Write 'C, Alloc 'C]` |  |
| `endFrame` | `fun $R: Region, self: ptr R Window, $RC: Region, cmd: ptr RC CommandBuffer -> () with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Read RC, /mem/Write RC, /mem/Read 'C, /mem/Write 'C, Alloc 'C]` |  |
| `present` | `fun $R: Region, self: ptr R Window -> PresentState with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Write R, /mem/Read 'C]` |  |
| `withFrame` | `fun $R: Region, self: ptr R Window, frame_id: U32, $RC: Region, cmd: ptr RC CommandBuffer, $Rest: Row, body: (fun FrameTarget -> () with [/ctrl/Err, ...Rest]) -> Bool with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Read RC, /mem/Write R, /mem/Write RC, /mem/Read 'C, /mem/Write 'C, Alloc 'C, ...Rest]` | Scoped frame lifecycle: acquires swapchain image, runs `body`, transitions & submits `cmd`, and presents. Returns `true` if a frame was rendered and presented, or `false` if skipped (minimized / out-of-date). |

