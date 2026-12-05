# Swarm and scene archive integration

Engine source remains Noqeri. This native path requires Noqeri integration branch integration/noeengine-swarm-files, pinned in CI to 9c6abf048891203fee06dfafd10063504bc0c461. Compiler main remains unchanged. The SDK uses its existing native Compute worker pool; a compiler-generated callback adapter and bounded host file I/O form the native ABI boundary.

## Swarm

ecsSwarmIntegrate joins a native parallel-for over disjoint EntitySlot rows and writes per-row native thread tokens. The regression fixture checks all 8192 rows and requires more than one worker token. No structural changes, overlapping buffers, or concurrent caller mutation are allowed. ecsSwarmRunSystems additionally executes validated movement, vertical acceleration and sprite-color kernels in dependency stages; independent kernels share a submission and conflicting kernels are separated by join barriers. It derives access masks from kernel kind, not caller claims. This does not yet schedule arbitrary systems against the hosted dynamic archetype ECS. Nested/contended SDK jobs may fall back to serial execution. The compiler branch supports one named callback per compilation.

## NSE1

Canonical little-endian versioned bytes: header (four u64 words), 184-byte node records (parent ordinal, twelve binary64 3D affine values, mask, six binary64 2D affine values, two velocity values, sprite), schema-tagged custom byte records (entity ordinal, stable schema, byte length, payload). No fixed-point conversion. Explicit codecs preserve float and integer fields; custom application schemas must encode their own fields and entity references rather than dumping padded/native pointer representations.

archiveEncode3 takes parent-first 3D ECS IDs. archiveAddPayload adds a custom component; archiveGetPayload retrieves its exact bytes. archiveCompose appends another archive under an existing node and remaps parent/payload-owner ordinals. Repeated composition supports nesting; it is flattened, not a live asset-reference or override system. archiveInstantiate3 creates fresh IDs and restores hierarchy/matrices; caller explicitly decodes custom components. The hosted dynamic world is not automatically serialized, and 2D-only entities are not included; built-in 2D state on archived 3D entities is preserved.

Limits: caller-owned buffers, 100000 nodes/payloads, 65536 bytes per component payload. Validation rejects malformed lengths, forward/cyclic parent indices and duplicate schemas. Payload records must be strictly increasing by (node ordinal, schema ID); duplicate detection and validation are linear. Append components in that canonical order. Save uses caller-supplied unique same-directory staging path, exclusive create and rename; not crash-durable. Load refuses oversized files. No automatic component schema migrations or arbitrary asset imports.

Native test fixtures are qualification gates, not a claim of success until CI passes.

Typed component integration: component_codec.noqeri provides canonical int/u64/float store/restore APIs against registered DynamicWorld components. Noqeri currently does not implement the Copy constraint for user-defined records. BlobComponentKey provides a fixed-width canonical byte column for such components; archiveStoreBlob/RestoreBlob persist those bytes without unsafe record bit copies. The archive_components test defines a custom GameStats record field codec and restores the component into a separately registered world with a different registration order. Arbitrary record schemas still supply their own field codec and entity-reference policy; this avoids ABI padding/pointer serialization.

## Persistent nested prefab recipes

NPR1 stores reusable asset IDs and parent-instance/local-node attachment ordinals. It retains asset references on disk, not duplicated scene bytes. `prefabResolve` takes a sorted asset catalog and independent work buffers, validates the parent-first graph and resolves instances into an NSE archive before spawning. The nested_prefab_native fixture reuses one two-node asset three times, attaches a grandchild instance, round-trips the manifest through a file and checks component-owner remapping. Asset catalog discovery and custom component entity-reference rewriting remain application policy. There is no live asset hot reload or prefab override system.
