# Grout API Reference

| Module | Summary |
| --- | --- |
| [`/grout/app`](app.md) | Public `/grout/app` facade exporting concrete realtime application schedules (`startup`, `fixed_update`, `frame_update`, `render`, `reload`, `shutdown`), `App RM RSlab`, and `FrameTime` / `GroutTime`. |
| [`/grout/asset`](asset.md) | Public `/grout/asset` facade exporting the Layer 2 `AssetServer` resource and mount metadata. |
| [`/grout/audio`](audio.md) | Layer 2 portable audio module (`/grout/audio`). |
| [`/grout/ecs`](ecs.md) | Public `/grout/ecs` facade exporting the Multi-World ECS, Meta-World, schemas, and `"grout.ecs"` / `"grout.ecs.slab"` / `"grout.events"` SDKs. |
| [`/grout/gfx`](gfx.md) | Layer 2 portable GPU shader and resource loader contract (`/grout/gfx`). |
| [`/grout/gltf`](gltf.md) | Layer 2 freestanding glTF 2.0 and GLB v2 parsing, geometry processing, scene/skin/animation evaluation, writing, and multi-host boundary module (`/grout/gltf`). |
| [`/grout/host`](host.md) | Opt-in Layer 2 native Wasmtime and `/tess/embed` host module (`/grout/host`). |
| [`/grout/image`](image.md) | Layer 2 freestanding image read/write, mipmap, and pluggable codec module (`/grout/image`). |
| [`/grout/mod`](mod.md) | Public `/grout/mod` facade exporting pure-Tess mod manifests, SemVer constraints, and the two-tier `ModOrchestrator` (`declare` -> `wire` -> `ready`). |
| [`/grout/net`](net.md) | Portable Layer 2 networking subsystem (`/grout/net`): capability-sandboxed `"grout.net"` HTTP/WebSocket/UDP boundary effect, `NetPolicy` SSRF/listen guard, reliable/unreliable UDP game channels, transport-agnostic `NetServer`, and binary codec/prediction helpers. |
| [`/grout/reload`](reload.md) | Public `/grout/reload` facade exporting `/refl` `FieldSchema` migration, unified guest hot reload (`GuestReloader`), live asset pack reload (`AssetReloader`), and native `.so`/`.dylib`/`.dll` reload (`NativeReloader`). |
| [`/grout/ui`](ui.md) | Layer 2 portable SDF UI backend (`/grout/ui`) bridging Slate (`slate/`) to `/grout/gfx` and `/grout/window` across native hosts and browser WebGPU hosts (`wasm32` + `naga.wasm`). |
| [`/grout/window`](window.md) | Layer 2 portable windowing and input module (`/grout/window`). |
