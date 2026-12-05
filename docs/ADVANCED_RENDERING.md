# Advanced rendering qualification

Engine source and authored shaders are Noqeri. Native GPU/OS access uses the SDK C++/Objective-C++ adapters. WGSL is translated to SPIR-V with Naga; SPIRV-Cross translates flat shaders to HLSL and MSL for platform backends. These are build-time tools, not engine source.

## Working profiles and evidence

- Linux CPU: advanced graph dependency compiler, conservative frustum and completed-depth occlusion tests, screen-size LOD, regular terrain mesh, four-weight CPU position skinning, direct Cook–Torrance PBR, directional/point lights, one directional shadow map, linear HDR target, tent bloom and tone mapping. The integrated forward graph renders and tests an actual shadowed scene. See run 47515135533.
- Vulkan: sampled textures with interpolated UVs, native per-instance clip offsets, bounded 2D particle compute, offscreen flat depth rendering and SDL2 swapchain presentation. Linux Vulkan pixel tests passed at O0/O3; Xvfb presentation passed, on Mesa llvmpipe. See runs 47514170244, 47514398466 and 47515135552.
- RHI: common CPU/Vulkan/D3D12/Metal flat-mesh frame contract. Windows D3D12 adapter passed native pixel readback at run 47514797399. Metal source is present; the macOS job was cancelled, so no Metal result is established.
- Memory: persistent buffers/images, resource-lifetime first-fit transient allocation planner, unchanged-texture upload avoidance and allocation-size statistics. This does not count driver internals or swapchain memory; no Vulkan image aliasing or general GPU memory suballocator.
- Benchmark: run 47514170244 reported mean 840947 ns per 512x512 frame (20 warmups, 120 measured frames, includes synchronized submit and readback) on llvmpipe CPU Vulkan. This is not a physical GPU result or GPU timestamp measurement. Updated harness adds median, p95 and persistent allocation size.

## Scope limitations

The portable RHI supports two ordered flat material batches; the advanced Vulkan modes are separate profiles, not a unified cross-backend resource/command API. D3D12/Metal cover offscreen flat triangles and depth, not feature parity. Vulkan swapchain is synchronous, with limited resize recovery; no frames-in-flight scheduling. Particle compute is fixed-step 2D vec4 simulation and currently uses temporary compute resources and readback. PBR/HDR/shadow rendering runs on CPU and supports flat face normals, solid materials, one directional shadow map and point lights, not a GPU PBR material system. Terrain generates regular grids; no streaming, tessellation or crack-free LOD stitching. Skinning transforms positions on CPU; no GPU skinning or skinned normals. Occlusion is a conservative CPU depth-rectangle scan, not hierarchical GPU occlusion. Graph compiles resource hazards and executes the built-in forward passes, not arbitrary GPU commands or automatic Vulkan barriers.

## Physical GPU qualification

Manual workflow Physical GPU benchmark is main-only and requires a trusted dedicated Linux self-hosted runner labeled noeengine-gpu with a physical Vulkan adapter, Vulkan loader/dev headers, compiler/CMake, Cargo and SPIR-V tools. It records device and host information and rejects Vulkan CPU/virtual/other device types. Review GPU model, driver and host evidence before treating any result as physical hardware evidence. No physical benchmark has been run in this environment.

Do not claim production readiness or full backend parity. The SDK integration branch contains the optional native changes; use the pinned compiler revision in the workflows.
