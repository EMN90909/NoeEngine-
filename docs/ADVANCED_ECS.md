# Advanced ECS preview

Native Noqeri sources, not yet compiler-qualified.

- typed_pool: generic Copy-value custom pools, backed by the existing SDK native map ABI. Maps grow on insertion. Callers must dedicate a unique tag per pool/world, remove payloads before destroying entities, and close once; stale payloads are inaccessible but retained until removal/close. Entity slots themselves remain caller-sized. No automatic cross-pool registry or lifecycle hooks.
- archetypes: stable mask-grouped snapshot query index (insertion sort); rebuild after structural changes. This is not archetype-owned dense column storage or migration.
- scheduler: conflict-aware stage planning, not Swarm dispatch. Systems declare all accesses; structural writes are barriers.
- transform3d: quaternion identity, normalization, multiplication, vector rotation and TRS point transform. 3D scene propagation not integrated.
- cache: explicit frame-snapshot refresh and O(1) reads; refresh after every mutation batch. No dirty incremental cache.
- hierarchy: keep-world affine 2D reparent, rejects singular parents and cycles.
- prefab: versioned i64 word stream, parent-first local references, 2D transforms and optional velocity/sprite; six-decimal fixed-point truncation. Rejects external parents, custom tags, duplicate IDs, invalid data and insufficient slots. Fresh IDs on each instantiation. Caller persists the integer words; no file container, byte order or 3D/custom serialization yet.
- tests/advanced_scene.noqeri: regression fixture for portable features. Typed pool ABI and actual parallel execution require separate native qualification.
