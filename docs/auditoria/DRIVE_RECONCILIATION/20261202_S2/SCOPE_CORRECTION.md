# Scope correction — 2026-12-04

Predecessor: 2acc492ac87c1040e109d6cf7ebafcb98464ab07 (snapshot 2026-12-02). Preserve original records; this successor narrows the evidence classification only.

- GitHub compare against daf0995aacf679335f10d4a64be8ba49b34883cd confirms eight added files, zero deletions and one commit.
- Historical pack and index were compared with a later re-extraction: distinct provider IDs, equal provider SHA-256, MD5 and sizes for both pairs (40,037,425 and 11,852 bytes). Source timestamps: historical Drive creation 2025-08-30; re-extraction 2026-12-02; preserved modification timestamps differ by one second, 2025-08-13 UTC. This is provider metadata corroboration, not an independent byte rehash.
- Prior reported object counts, decoded digests, ancestry, `git verify-pack`, and tree-level comparison are REPORT_ONLY pending recovery of execution logs or independent rerun. Do not infer losslessness or global content deduplication. Original TAR byte rehash NOT_RUN in this pass.
- No private locators or corpus copied. No main integration, release, or scientific/legal promotion. `claim_allowed=false`.

Exit: independently retrieve bytes, verify pack/index checksums, run git verify-pack, compare object IDs and tree paths; preserve output and tool versions. Rollback via append-only successor.
