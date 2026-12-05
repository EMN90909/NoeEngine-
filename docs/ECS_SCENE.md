# ECS and scene hierarchy

The world is a caller-owned slice of EntitySlot records. Allocate the desired capacity, call ecsInit once, and use the returned u64 entity IDs. Zero is invalid; exhausted capacity returns zero. IDs are valid only within their original initialized world; reinitialization invalidates the entire world. Do not copy, resize, directly mutate, or concurrently access live storage. Direct mutation is reserved for negative tests. Slot generation never wraps; exhausted generations retire their slots.

## Components

Bit 0 is the mandatory affine transform, bit 1 is optional local velocity, bit 2 is optional ARGB sprite color, and bits 3–63 are application tags. ecsVelocity and ecsSprite add/set typed values; ecsRemove removes optional components and clears payloads; ecsTagsAdd sets custom tags. ecsQueryNext filters required/excluded masks in ascending slot order; use ecsIdAt to retrieve the handle and resume at index + 1. ecsIntegrate advances velocity in local coordinates. All operations are single-threaded; do not structurally mutate during a query.

## Scene

sceneReparent attaches/detaches an existing live entity, preserves its local affine transform, rejects stale parents and cycles before mutation. Zero parent is root. sceneChildNext enumerates direct children (or roots); sceneWorld composes matrices from leaf to root on demand without recursion or cache. Deleting an entity orphans direct children, preserving their local matrices and surviving descendants. World position can therefore change on reparent or deletion. No cross-world handle detection or keep-world operation is provided.

## Complexity and scope

Handle lookup O(1), creation/destruction/query O(capacity), world transform and reparent O(depth), no internal heap allocations. Capacity is caller-selected (at most 2^32-1 encodable slots); not an automatically growing archetype ECS. Custom typed payload registration, sparse/archetype storage, parallel systems, 3D transforms, serialization and cached propagation remain outstanding.

## Qualification

```sh
noqeri check tests/ecs_scene.noqeri
noqeri run tests/ecs_scene.noqeri
mkdir -p build
noqeri build-exe tests/ecs_scene.noqeri build/ecs-scene --backend=c
./build/ecs-scene
```

Both executable outputs must be exactly 0; nonzero numbers identify failing assertions. Compiler qualification is required before claiming runtime support.
