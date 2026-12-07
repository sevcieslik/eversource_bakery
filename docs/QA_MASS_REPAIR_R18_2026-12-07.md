# R18 — 2026-12-07
Parent checkpoint R17 8b5f030. Frozen Master reconstructed from existing eight parts, SHA256 6d6190b350c1936e9b3e5e37e883c3460947bbc56b24dbf22299f223020a68ca verified. No Bakery rerun, W drive writes or source rebuild. Preserve operator decisions and original wire geometry/attributes, exact POA TOP_POINT_ID and proven structural groups only.

## Actual results
- EMA_13_13A: 199 raw tops, 758 wires, 149 selected spans; 48 missing tops restored relative to R14, contractual ROW alias verified; both reference coverage checks clear. Staged in 04, folder 19qK32jPzcJBwDyzx_brBsnbjdxJ0cvou; all ten sidecars SHA verified. Independent final QA pending, not formal PASS.
- CT_39: 77 tops/349 wires/70 spans; added exact handle 1685 PT00316; OTHER DXF_W003456 unresolved. Review export only.
- EMA_244: 171 tops/670 wires/165 spans; four exact tops restored, earlier cleared optional attribution retained; OTHER DXF_W003086/3087 and P45 circuit 108 synchronization unresolved. Review only.
- NH_22: 527 tops/2621 actual archived wires/520 spans; 4 raw/same-run wires DXF_W000548/549/004312/004330 absent from actual archived operator version. Do not restore automatically. X178 SoW diagnostic gap 837.498m; review only.

Four pairs exported: 974 tops, 4398 wires, 904 selected spans. R18 ZIP in 02_Repaired_QA: https://drive.google.com/file/d/1qQ8UJkvirFei2h8LJokORI1rOoPA4ORG/view SHA256 7df0706f6aeb74ddb0e9f9cf336706d1e11c7f7c4ab29cd43bcb767b24273fbd. Includes scripts/evidence; direct_repair_results.json authoritative, preliminary alias validation superseded by corrected alias check.

Tracker rows 1329,1337,1353,1380 Q:S updated and read back; Audit totals updated/read back: 533 folders,583 contract positions staged; P267 19 staged,34 published,71 other review/fix,12 missing. Total 294 reported published,801 outside staging (280 missing,505 review/fix/hold,16 P30 dependencies). Other family counts carried forward. R18 EMA13 was precautionary exclusion, not confirmed wrong-Z; 21 confirmed wrong-Z previous candidates still outside 04.

## Next actions / unresolved
CT12 distinct support GLOBALID conflict and 1771 scope gap; EMA15 circuit355 substantial reference gaps; EMA180 circuit399 gap and two missing source points. Resolve OTHER roles using physical evidence, actual archive revision and coverage for NH22. P45/P80 14 mismatches remain; no changes in R18. P30 new result not verified; do not restart. P29/P68 dependent on actual P30 manifests, no new release. Keep C3/C30/C31 HOLD. Next Master QA: freeze manifest of 04 and candidate/approval ledger; replay accepted deltas, separate physical vs contract counts; independent payload+regression validation, no blanket PASS. Incremental runner not yet implemented or tested. No formal publication or final visual QA in R18.
