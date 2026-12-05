# Engine qualification and limits

The engine has not yet passed native qualification. The original test run revealed that the pinned Noqeri frontend rejects infix bitwise operators; these were replaced with arithmetic mask helpers.

## New implementation

- scene3d: full affine matrices with quaternion/TRS conversion, hierarchy, on-demand dirty-subtree cache, 3D keep-world reparent and destruction wrapper. The sidecar is caller-sized and must be mutated only through scene3 APIs after attachment; legacy direct ECS mutation bypasses invalidation. No recursion, clean reads use the cache.
- registry: growable hosted world with monotonic entity IDs, centralized typed schema registration (64 components), automatically allocated archetype-owned contiguous SDK lists, migration on component addition/removal and automatic row cleanup on destruction. The mask directory is map-backed; the data columns are contiguous Copy lists. Destination insertion rolls back on allocation failure; inconsistent handles poison the world. SDK limits apply (one million entries or 128 MiB per list/map). No SDK list-set ABI exists, so replacing existing values rebuilds a column transactionally. Row lookup scans IDs; deletion shifts dense rows. This is not yet a high-performance ECS and is not yet integrated with the 3D sidecar.
- Regression fixtures for 3D and 2048 dynamic entities have been added to CI. They are not a passing result until the workflow succeeds.

## Release blockers

Constant-time row lookup, in-place column updates, general-purpose Swarm dispatch with qualified callback ABI, integration of the dynamic registry with 3D scene storage, portable lossless scene file format and custom serializers/nested prefab references. The Compute runtime exposes a C parallel-for callback, but it is not in the pinned portable C backend provider registry; do not invent an extern signature or advertise working execution without qualification.
