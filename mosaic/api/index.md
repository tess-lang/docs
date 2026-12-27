# Mosaic API Reference

| Module | Summary |
| --- | --- |
| [`/mosaic/api`](api.md) | Engine versioning and top-level configuration types bridged directly to Layer 2 `/grout`. |
| [`/mosaic/audio`](audio.md) | Mosaic Layer 3 audio facade (`/mosaic/audio`) built directly on Layer 2 `/grout/audio`. |
| [`/mosaic/client`](client.md) | Main entry point for realtime Mosaic clients: manages `/grout/window/GlfwRuntime` (vendored GLFW 3.4), Vulkan Instance, Device, Gpu, primary Window/SwapChain, and per-frame CommandBuffers in strict dependency order. |
| [`/mosaic/events`](events.md) | Unified Mosaic event facade (`/mosaic/events`) and portable engine/lifecycle event types. |
| [`/mosaic/frame`](frame.md) | frame lifetime and double-buffered in-flight slot utilities |
| [`/mosaic/gltf`](gltf.md) | Mosaic Layer 3 glTF 2.0 facade (`/mosaic/gltf`) built directly on Layer 2 `/grout/gltf`. |
| [`/mosaic/gpu`](gpu.md) | Public `/mosaic/gpu` facade exporting Mosaic's pure-Tess Vulkan 1.3 sub-allocator, bindless GPU context, typed BDA buffers, images, samplers, staging buffers, command buffers, pipelines, inline shader reflection, swapchain, and `/grout/gfx` backend. |
| [`/mosaic/image`](image.md) | Mosaic Layer 3 image facade (`/mosaic/image`) built directly on Layer 2 `/grout/image`. |
| [`/mosaic/net`](net.md) | Mosaic Layer 3 networking facade (`/mosaic/net`) built directly on Layer 2 `/grout/net`. |
| [`/mosaic/plugin/host`](plugin_host.md) | Mosaic Layer 3 `PluginHost` wrapping Layer 2 `/grout/host/WasmHost` with Mosaic's 2D `"mosaic.render"` Wasm capability callbacks, native `Render` discharge, and policy presets. |
| [`/mosaic/render2d`](render2d.md) | Public `/mosaic/render2d` facade exporting the single-draw-call bindless `Renderer2D`, `Camera2D`, declarative `SpriteAtlas`, pure-Tess TGA codec, inline SPIR-V 2D shader, and hot-reloadable native `.so` `HotRenderPass`. |
| [`/mosaic/sdk/render`](sdk_render.md) | Dual-target compiler-lowered `Render` SDK effect (`effect [/attr/abi "mosaic.render"]`), portable 2D instanced quad command queue, and native `runRender` handler. |
| [`/mosaic/server`](server.md) | Headless Layer 3 multiplayer server runtime (`/mosaic/server`) with zero GLFW/Vulkan dependencies. |
| [`/mosaic/ui`](ui.md) | Public `/mosaic/ui` facade exporting Mosaic's bindless Vulkan 1.3 Slate SDF UI renderer, inline `.spirv64` SDF UI quad shader, and `Window` / `EngineEvents` input bridge. |
| [`/mosaic/window`](window.md) | Primary desktop window, Vulkan surface, and SwapChain abstraction built on Layer 2 `/grout/window`. |
