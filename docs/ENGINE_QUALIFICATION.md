# Engine qualification and limits

The engine has not yet passed native qualification. The original test run revealed that the pinned Noqeri frontend rejects infix bitwise operators; these were replaced with arithmetic mask helpers.

## New implementation

- scene3d: full affine matrices with quaternion/TRS conversion, hierarchy, on-demand dirty-subtree cache, 3D keep-world reparent and destruction wrapper. The sidecar is caller-sized and must be mutated only through scene3 APIs after attachment; legacy direct ECS mutation bypasses invalidation. No recursion, clean reads use the cache.
- registry: independent growable hosted world with monotonic entity IDs, central typed schema registration (64 components), automatically allocated component maps and automatic payload removal on entity destruction. Native map failures return false; unrecoverable consistency failures poison the world until close. Map ABI is tree-backed with SDK allocation limits and global locking. It is not contiguous dense storage. World is single-threaded, noncopyable by contract; registered Copy data must not contain borrowed pointers. The dynamic world is not yet the storage of the scene3d sidecar.
- Regression fixtures for 3D and 2048 dynamic entities have been added to CI. They are not a passing result until the workflow succeeds.

## Release blockers

Dense archetype columns and transactional migration, general-purpose Swarm dispatch with qualified callback ABI, integration of the dynamic registry with 3D scene storage, portable lossless scene file format and custom serializers/nested prefab references. The Compute runtime exposes a C parallel-for callback, but it is not in the pinned portable C backend provider registry; do not invent an extern signature or advertise working execution without qualification.
