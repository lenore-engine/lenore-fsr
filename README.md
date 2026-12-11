# lenore-fsr

Rendering at a lower resolution and reconstructing the rest over time is one of the most effective ways to save power on an integrated GPU: it removes shading work at its source. Lenore has its own temporal resolve. `lenore-fsr` adds AMD FidelityFX Super Resolution 3.1 as an alternative, so the two can be compared on the same frames. It is optional, and built only when asked for.

It is part of [Lenore](https://github.com/lenore-engine/lenore). Its one sibling is `lenore-gpu`, and the umbrella builds it only with `-Dfsr`.

---

## The SDK's logic, the engine's Vulkan

FidelityFX ships its own Vulkan backend. This module does not compile it. Its host component plans each frame's passes and calls back through FidelityFX's backend interface into `backend.zig`, which implements that interface on `lenore-gpu`:

- images and buffers come from `lenore-gpu`'s allocator;
- pipelines are built with its pipeline helpers;
- synchronization is recorded from tracked state, not inferred by the SDK.

Every Vulkan object stays the engine's, under the same lifetime and frame-slot rules as everything else.

The upscaler's HLSL passes are compiled by `slangc`, like the rest of Lenore's shaders, and what each pass binds is read from Slang's reflection of the same compile. One permutation is built, the one the context's flags and the backend's capabilities both produce: HDR colour, motion at render resolution without jitter, non-inverted depth, and subgroups of 32 to 64 lanes. A request for any other permutation is refused instead of served with the wrong code.

---

## Using it

```zig
const upscaler = try fsr.Upscaler.init(gpa, &context, &memory_allocator, .{
    .max_render = render_extent,
    .max_output = window_extent,
    .frames = frames_in_flight,
});
defer upscaler.deinit();
```

Each frame, `dispatch` takes the render-resolution colour, depth and motion and an output image at display resolution, and records the upscaler's passes into the caller's command buffer. The caller keeps every image it passes in and states its layout before and after. A frame slot passed to `dispatch` must not be in flight. `Tuning` exposes FidelityFX's configurable constants under descriptive names, with the SDK's defaults.

In the engine, the upscaler is chosen by `Options.upscaler`: `.resolve` is the engine's own temporal pass, `.fsr` this module. An engine built without `-Dfsr` refuses `.fsr` when the renderer starts, instead of silently falling back. FSR also needs storage images without a declared format and quad subgroup operations in compute, and the renderer fails to start without them.

---

## Building

Zig 0.17.1 and `slangc` on `PATH`. The SDK's host code is C++ and links libc++.

```sh
zig build test
```

The FidelityFX SDK is fetched as a package pinned by hash. Three of its files are compiled from copies that `tools/replace.zig` rewrites at build time. The package itself is not modified, and `build.zig` lists each edit with the reason for it. `tests/ffx_layout.cpp` checks the Zig declarations of the SDK's structures against the C++ compiler's layout.

## Licence

BSD-3-Clause; see [`LICENSE`](LICENSE). AMD FidelityFX SDK v1.1.4, © Advanced Micro Devices, Inc., is MIT; see [`NOTICE.md`](NOTICE.md).
