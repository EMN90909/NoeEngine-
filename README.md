# NoeEngine

Native Noqeri game engine under development. All engine implementation source is Noqeri; OS services, worker threads and hosted allocations use the Noqeri SDK.

## Implemented systems

- Core: bounded fixed-step simulation planning.
- Physics: 2D body integration, AABB overlap and floor restitution.
- Rendering: textured affine sprites, indexed 3D meshes, camera projection, clip/depth rasterization and optional native Vulkan offscreen rendering.
- Input and animation: button transitions, interpolation and smoothstep.
- ECS: generational entity handles, typed components, growable dense archetype columns, migration and cleanup.
- Scene: 2D/3D affine hierarchies, quaternion/TRS math, dirty-subtree cache, cycle prevention and keep-world reparenting.
- Swarm: native worker-pool movement and conflict-aware built-in ECS system batches.
- Persistence: canonical NSE1 scene archives, explicit component codecs and NPR1 nested prefab manifests.

## Build and qualification

The baseline tests use the pinned Noqeri SDK in [ECS and scene qualification](.github/workflows/ecs-scene.yml). Native Swarm and archive tests use the separate compiler integration branch pinned in [Swarm and archive qualification](.github/workflows/swarm-archive.yml). See the workflow runs for the exact revision and results. The new native bridge is not part of a published Noqeri SDK release yet.

- [ECS and scene API](docs/ECS_SCENE.md)
- [Advanced ECS](docs/ADVANCED_ECS.md)
- [Qualification and limitations](docs/ENGINE_QUALIFICATION.md)
- [Swarm, scene files and prefabs](docs/SWARM_ARCHIVE.md)

This is not yet a production-ready game engine. Window presentation, advanced GPU graphics, audio, editor, broader platform qualification and distribution remain outstanding. CPU rasterization is not window presentation.

See [rendering architecture and limitations](docs/RENDERING.md).

See [advanced renderer profiles, benchmark evidence and limitations](docs/ADVANCED_RENDERING.md).
