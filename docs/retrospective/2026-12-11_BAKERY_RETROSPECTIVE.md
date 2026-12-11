# Bakery retrospective and future direction
Date: 2026-12-11 | Status: retrospective / deferred improvement backlog | Documentation only

## Outcome and limits
The project evolved from a small 2D wire/topology proof of concept into a multi-product production and recovery workflow. The late workflow included independent QA, staged repairs, project-wide geometry, per-entity exports, physical publication reconciliation and QC register updates. Publication presence is not full geometry QA, formal sign-off or dispatch. The final closeout and its binary evidence are held separately in the internal project workspace. This public document intentionally excludes internal mail, customer records, internal paths, counts and unpublished client material.

Evidence in this repository:
- [R01.06 release notes](../RELEASE_NOTES_R01.06.md).
- [Independent Geometry QA](../GEOMETRY_QA_INTEGRATION.md).
- [UAT regression gates](https://github.com/sevcieslik/eversource_bakery/blob/feat/standalone-qa-inspector-sidebar-20261123/docs/QA_UAT_REGRESSION_GATES_2026-12-06.md).
- [R22.3 recovery handover](https://github.com/sevcieslik/eversource_bakery/blob/feat/standalone-qa-inspector-sidebar-20261123/docs/QA_R22_3_CLOSED_PUBLICATION_AUDIT_HANDOVER_2026-12-07.md).
- [Final attribution checkpoint](https://github.com/sevcieslik/eversource_bakery/blob/5ec0faab/docs/QA_CAYDENCE_R59_FINAL_ATTRIBUTION_CHECKPOINT_2026-12-10.md).

## What went well
- Small initial UAT, then domain-driven operator review.
- Independent QA Inspector and re-export from edited GeoPackage; avoid full geometry reruns.
- Geometry-first recovery and grouping defects by rule, preserving source data and accepted manual edits.
- Build/version labels, manifest-based staging and reproducible checkpoints.
- Physical readback and reconciliation rather than trusting tracker status alone.

## What to change
| Failure mode | Improvement |
|---|---|
| Products were treated as the working data model | Canonical spatial master plus explicit many-to-many membership relations. |
| Physical deduplication could discard logical circuit membership | Separate physical identity, logical membership and product identity. Test shared supports and short circuits. |
| QA became independent only after the engine matured | Independent validator and regression suite from the first pilot. |
| Project clarifications arrived in the engine as ad hoc rules | Requirements and decision register before implementation; incorporate TQs as they arrive. |
| Multiple one-off recovery tools required manual orchestration | Resumable stages sharing a registry, cache and run manifest. |
| Contract positions, physical containers and file counts were mixed | Explicit product grain and expected-vs-actual reconciliation. |
| Export names, schema or completeness were checked too late | Contract-driven exporter and mandatory package readback. |
| Conversation context was a dependency | Persist decisions, code, state, artifact references and next actions on every meaningful checkpoint. |
| File presence was confused with QA or dispatch | Separate technical QA, operator QC, publication, compilation and delivery states. |

## Proposed architecture, not implemented
Source adapters → preflight/inventory → processing engines → spatial master → independent validation/repair → export → release gate → publication reconciliation.

Use a GeoPackage/SQLite for spatial master and metadata where appropriate; keep large LiDAR and other binary payloads in external managed storage. Stable feature IDs and source lineage; separate structures, physical pole tops, 3D wires, 2D representations, circuit/ROW memberships, scope and product definitions. Do not merge distinct supports on proximity or source ID alone. Never invent Z, geometry or source attributes. Export one physical feature into each entitled product without duplicating it in the canonical master; product-specific geometry representations and boundaries remain explicit. Per-product CRS, schema and units are configuration, not assumptions.

A runner should expose independent inventory, ingest, preflight, geometry, validate, repair, export, audit and reconcile stages. Every run has input fingerprints, config hash, code version, counts, outputs, findings and resumable status. Invalidate only downstream dependencies affected by changes. Preserve accepted operator corrections as auditable overrides.

## Regression and release criteria
- Shared physical support: all confirmed circuit memberships retained; all required product buckets populated.
- Nearby distinct physical supports remain separate; short and terminal circuits are not lost.
- Cross-boundary/cluster assembly does not overwrite earlier fragments.
- Source attribution conflicts do not move physically correct geometry; unsupported fields remain unassigned.
- Voltage and wire role conflicts, ground Z, real acquisition gaps and substation entries are handled by approved rules, not generic proximity.
- Compare master-to-export membership and spatial coverage, not just counts; different segmentation may yield different counts.
- Verify names, schema, CRS, component sets, nonempty geometry or explicitly approved no-data exceptions and readback.
- Reconcile each expected entity to actual latest published version; preserve signed QC and downstream delivery state.

## Backlog and priorities
No comparable project is currently identified. **Do not initiate a wholesale Bakery 2.0 rewrite.** Freeze existing production workflows. When a concrete need appears, extract the smallest reusable component with an acceptance test.
1. P0: Preserve final evidence and verified handover in approved internal storage; make state and version traceable.
2. P1: Reusable product registry, naming/schema gates and membership reconciliation.
3. P1: Regression fixtures from accepted UAT, anonymised or synthetic for public repositories.
4. P2: Generic inventory, dependency fingerprints, resume and report-only runner.
5. P2: Independent spatial master/export interface.
6. P3: Integrate alternate engines and common GUI only against a funded, defined use case.

The reusable collaboration playbook is maintained separately in the private NM Brain repository. This file is a design retrospective, not authority to change code, publish data or reopen a closed production run.
