# Module `/mosaic/client`

Main entry point for realtime Mosaic clients: manages `/grout/window/GlfwRuntime` (vendored GLFW 3.4),
Vulkan Instance, Device, Gpu, primary Window/SwapChain, and per-frame CommandBuffers in strict
dependency order.

| Item | Kind | Summary |
| --- | --- | --- |
| [`Client`](#client) | Type |  |

## Types

### `Client`

```tess
Client = newtype struct { .inst: opt ptr 'C Instance = null, .device: opt ptr 'C Device = null, .gpu: opt ptr 'C Gpu = null, .main_window: opt ptr 'C Window = null, .cmd0: opt ptr 'C CommandBuffer = null, .cmd1: opt ptr 'C CommandBuffer = null, .glfw: GlfwRuntime = GlfwRuntime { .initialized: false, .platform: .any } }
```

**Fields**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `.inst` | `opt ptr 'C Instance` |  |
| `.device` | `opt ptr 'C Device` |  |
| `.gpu` | `opt ptr 'C Gpu` |  |
| `.main_window` | `opt ptr 'C Window` |  |
| `.cmd0` | `opt ptr 'C CommandBuffer` |  |
| `.cmd1` | `opt ptr 'C CommandBuffer` |  |
| `.glfw` | `GlfwRuntime` |  |

**Methods & Associates**

| Name | Type / Signature | Description |
| --- | --- | --- |
| `init` | `fun config: Config -> Client with [/host/Interop, /ctrl/Err, Alloc 'C, /mem/Read 'C, /mem/Write 'C, Affinity 'Main]` |  |
| `deinit` | `fun $R: Region, self: ptr R Client -> () with [/host/Interop, /mem/Read R, /mem/Write R, Alloc 'C, /mem/Read 'C, /mem/Write 'C, Affinity 'Main]` |  |
| `pollEvents` | `fun $R: Region, self: ptr R Client -> () with [/host/Interop, /mem/Read R, Affinity 'Main]` |  |
| `getCommandBuffer` | `fun $R: Region, self: ptr R Client, frame_id: U32 -> ptr 'C CommandBuffer with [/host/Interop, /ctrl/Err, /mem/Read R, /mem/Read 'C, /mem/Write 'C]` |  |
| `validationErrors` | `fun $R: Region, self: ptr R Client -> U32 with [/mem/Read R, /mem/Read 'C]` |  |
| `platform` | `fun $R: Region, self: ptr R Client -> WindowPlatform with [/mem/Read R]` |  |

