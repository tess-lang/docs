# Tess Kit API Reference

| Module | Summary |
| --- | --- |
| [`/kit/app`](app.md) | Public `/kit/app` facade exporting concrete realtime application schedules (`startup`, `fixed_update`, `frame_update`, `render`, `reload`, `shutdown`), `App RM RSlab`, and `FrameTime` / `KitTime`. |
| [`/kit/asset`](asset.md) | Public `/kit/asset` facade exporting the Layer 2 `AssetServer` resource and mount metadata. |
| [`/kit/ecs`](ecs.md) | Public `/kit/ecs` facade exporting the Multi-World ECS, Meta-World, schemas, and `"kit.ecs"` / `"kit.ecs.slab"` / `"kit.events"` SDKs. |
| [`/kit/gfx`](gfx.md) | Layer 2 portable GPU shader and resource loader contract (`/kit/gfx`). |
| [`/kit/host`](host.md) | Opt-in Layer 2 native Wasmtime and `/tess/embed` host module (`/kit/host`). |
| [`/kit/mod`](mod.md) | Public `/kit/mod` facade exporting pure-Tess mod manifests, SemVer constraints, and the two-tier `ModOrchestrator` (`declare` -> `wire` -> `ready`). |
| [`/kit/reload`](reload.md) | Public `/kit/reload` facade exporting `/refl` `FieldSchema` migration, unified guest hot reload (`GuestReloader`), live asset pack reload (`AssetReloader`), and native `.so`/`.dylib`/`.dll` reload (`NativeReloader`). |
| [`/kit/window`](window.md) | Layer 2 portable windowing and input module (`/kit/window`). |
