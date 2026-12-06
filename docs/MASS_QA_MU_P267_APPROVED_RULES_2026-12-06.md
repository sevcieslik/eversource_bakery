# Approved MU and P267 rules — 2026-12-06

Baseline da36ea7. User explicitly approved: preserve original MU geometry outside SoW; INFO when actual tile coverage and correct ROW/source identity are confirmed. Spatially reassign MU only after confirming contractual scope, destination grid coverage, uniqueness (including published products), and source attribution; preserve MU_ID and geometry; do not overwrite published products. Preserve individual exception EMA-345-163 in EMA_345. NH_04 actual tile coverage gaps and unresolved Stage02/historical evidence remain blocking until resolved.

CT_05 circuit 368: retain source GLOBALID on physical support nearer unique source (7.716 m vs 9.810 m); clear unsupported optional source-derived attribution on farther support, preserve both physical geometries and required attributes. Synchronize matching P45 only after independent exact identity check. EMA_280 unresolved; no distance-only automatic reassignment. Existing EMA_244 fix retained.

Apply approved rules with source evidence, export only checked complete products to 04_Validated_Deliverables/Product/Entity[/EPSG]. Preserve prior operator edits, original Master, and published products. Formal final Inspector/Validator, DBF and CRS checks still required. This commit records decisions only; no new exports or QA status changes implied.
