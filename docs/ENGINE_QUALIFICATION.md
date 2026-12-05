# Engine qualification and limits

The baseline ECS, advanced 2D scene, 3D hierarchy and hosted dynamic ECS jobs passed at commit 940903e (run 47507198082). The extended Swarm movement/batch, scene-file and custom-component round-trip tests also passed on Linux at commit f0446bc (runs 47510769587 and 47510769641). The nested prefab manifest test is in the subsequent code revision; consult the latest CI result before claiming qualification.

- scene3d: full affine matrices, quaternion/TRS conversion, hierarchy, dirty-subtree cache, 3D keep-world reparent and destruction wrapper. Caller-sized sidecar; use scene3 APIs for invalidation.
- registry: growable hosted world, typed schema registration (64 components), contiguous SDK columns, migration and cleanup. SDK limits apply (one million entries or 128 MiB per list/map). Existing value updates rebuild a column; row lookup scans IDs and deletion shifts rows. Not yet integrated with the 3D sidecar.
- Swarm: real joined worker-pool dispatch and built-in ECS dependency batches. The independent Noqeri integration branch provides one named callback per compilation; arbitrary dynamic-archetype systems are not yet scheduled through this API.
- Persistence: canonical lossless binary64 3D/2D state, custom scalar and byte-backed component codecs, and reusable nested prefab manifest references. Caller-provided mappings and codecs are required for custom fields and entity references. This is not automatic whole-world serialization. File replacement is not fsync-durable; only Linux native execution is qualified so far.
- Source code remains Noqeri. The compiler's C/C++ host boundary supplies threads, file access and allocations; main Noqeri branch is unchanged.

Remaining release blockers include constant-time row lookup, in-place column updates, integration of dynamic archetype and 3D scene storage, arbitrary user-system scheduling, custom schema migration, automatic asset-catalog discovery and prefab overrides, cross-platform execution, and the broader rendering/audio/editor stack.
