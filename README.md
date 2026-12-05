# NoeEngine

Experimental game-engine foundation written in Noqeri, with no other engine implementation language.

## Source
- src/core: bounded fixed-step simulation planning (16,666,667 ns).
- src/physics: 2D body integration, AABB overlap and floor restitution.
- src/render: caller-owned CPU framebuffer clear and clipped rectangle rendering.
- src/input: button transitions.
- src/animation: clamped interpolation and smoothstep.
- src/ecs: generational entity handles, typed components, tags, queries and velocity integration.
- src/scene: parent/child relationships, cycle rejection and 2D affine world transforms. See [ECS and scene API](docs/ECS_SCENE.md).

## Qualification
With a compatible Noqeri SDK on PATH:
```sh
noqeri check tests/smoke.noqeri
noqeri build-exe tests/smoke.noqeri build/noeengine-smoke --backend=c
./build/noeengine-smoke
```
Create the build directory first. A zero exit status is required. The source is not yet compiler-qualified; raster tests are still needed. CPU rasterization is not window presentation. Native 3D, GPU, advanced ECS, audio, platform events, editor, assets and distribution are outstanding. Do not market this as production-ready.

Long-term target: Noqeri-native runtime and engine code, with OS/driver access through explicitly qualified SDK interfaces.

## Advanced ECS preview

See [advanced ECS and scene features](docs/ADVANCED_ECS.md) for the implementation and current limits.

See [engine qualification and limits](docs/ENGINE_QUALIFICATION.md) for 3D scene and dynamic ECS integration status.

See [Swarm and scene archive integration](docs/SWARM_ARCHIVE.md) for native jobs, 3D scene files and prefab composition.
