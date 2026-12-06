# Mass QA UAT regression gates — 2026-12-06
Parent 47941c7. Source: user-provided Test Cycle Sheet - NMIP26068 TX Veg - Str_Wires_TileIndex_Mgmt Units UAT.xlsx, primarily v1.06.03-issues A6:D10; also v11 (UAT) expected results and dev notes. Historical issues are evidence for targeted regression checks, not proof current staged products still fail. No W writes or promotion in this checkpoint.

| Source row | Regression gate | Specific retest |
|---|---|---|
| 6 | One physical shared support, all proven circuit memberships; P45 includes the support for each relevant circuit; P267 physical identity per ROW, preserve membership. | C57 EMA_346W 118/119. Preserve operator's manual copy/attribution fixes; compare both circuits to selected span topology, POA and RS. |
| 7 | Distinct nearby physical supports with separate POAs/source supports must remain separate; no merging solely by XY distance or GLOBALID. | C57 EMA_343 135/122 and EMA_347 119. Preserve manual repairs. QA flag: Two distinct source supports with different nearby POAs share a delivered support candidate. |
| 8 | Source offset is not itself physical geometry failure. GLOBALID is optional; retain correct geometry, allow null unsupported attribution, no blanket increase in match radius. | C42/C57 and global offset queue. Operator explicitly left unmatched attributes null per prior user advice. |
| 9 | Short circuits, including one-support/two-span cases, must not disappear. Confirm each source span/POA, 2D path and terminal evidence; no minimum-length exclusion; no invented link. | C4 WT_25 1905; operator manually generated SHPs, preserve those. |
| 10 | Missing source-supported structures and incorrect circuit names are independent completeness and identity issues. | C45 CT_35 1316/1505 and STRUCTURE_7156. Compare versions and exact SoW/RS keys; no guessed renaming. |

## Related v11 UAT requirements
Rows 10/17: distinct multi-pole sets must not be collapsed to centre of all poles; P45 point per circuit's own physical pole set where appropriate; P267 tower tops one per pole. Do not confuse distinct pole-top geometry with duplicate records for one physical support. Rows 11–13,18–19: correct ROW/circuit membership, no duplicate whole-circuit ROW fragments, correct source association. Row 15: reconcile each source 3D wire including phases and station entries; count alone insufficient. Row 20: retain MAIN_PART despite failed span, flag real missing span rather than dropping network. Row 21: confirm terminal spans. Row 22: shared corridors attribution remains a documented issue in v11; do not assign by distance alone. Row 25: MU mismatches reported as source issues subject to previously approved coverage rule. Row 27: LAS CRS header confirmation remains independent.
v11 historical per-circuit tower-record expectation was pending client decision; apply user's more recent R7 shared physical support rule to current products, retain actual distinct pole tops.

## Current R5 queue cross-reference
118: C57/58 EMA_346E/W, four contract positions; prior seam action, unresolved physical evidence, DoT hold recorded; preserve it.
122: C55/57 EMA_342E/W/343, six positions; 92.209m RS coverage issue and support offset, no same-run proof.
1505: C44/45 CT_07/35, four positions; three flagged supports physically proven in R5 but 35.679m historical RS gap and prior seam action remain.
1316: C45 CT_35, two positions; differing output_new candidate requires comparison.
STRUCTURE_7156: C45 CT_35, two positions; identity/scope unresolved (P45 CIRCUIT Structure 7156, STRUCT_ID 7516); preserve original identifiers until verified, not a GLOBALID-only hold.
Other named UAT examples require actual staged/operator version reconciliation rather than assumption. Add these gates to all current batch checks and independent final validation. No change in counts: 555 entities, 606 sets, 639 staged contract positions; 100 circuit groups remain in QA. No changes to existing products, engine, or tracker status. P30 seven ROW and C1/C7/C2 Geometry local reports pending; C3/C30/C31 HOLD.
