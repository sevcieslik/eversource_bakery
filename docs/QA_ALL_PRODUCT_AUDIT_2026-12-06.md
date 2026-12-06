# All-product audit — 2026-12-06
Parent completed geometry checkpoint 1555d3013670ba20969fac5a96e715a5f0d9a4d0. R5 diagnostics were interrupted for audit; no R5 product promoted. No W writes, no change to existing tracker statuses.

Live Drive folders and tracker export reconciled: 553 staged entities / 604 SHP sets (R4 manifests); 637 corresponding contract positions. No staged circuit voltage ambiguity; no staged folder matches a tracker-published position. Independent file-level QA and W publication reconciliation remain pending.

|Product|Contract|Published|Staged|Missing candidate|QA/decision/fix|P30 pilot|P30 report pending|Remaining|
|---|---:|---:|---:|---:|---:|---:|---:|---:|
|45|635|96|210|165|164|0|0|329|
|80|635|96|210|165|164|0|0|329|
|267|136|34|45|22|35|0|0|57|
|29|136|34|86|8|0|1|7|16|
|68|136|34|86|8|0|1|7|16|
|Total|1678|294|637|368|363|2|14|747|

121 remaining circuit/kV groups blocked by missing preferred fragments (330 contract rows including dependent available fragments), 101 QA/decision/fix groups (328 rows, includes 342-603 C47 required ROW mismatch). Missing candidate is not proof that W lacks recoverable data. P267 22 missing complete packages and 35 candidate QA cases (some may require missing PHASE recovery). P29/68 eight ROW each blocked by absent usable P30 in checkpoint; WT34 pilot verified, seven local runs awaiting report, do not rerun. Prioritize source recovery C30/C3/C31/C7/C2/C1; run available-candidate QA in parallel. Staging is not formal PASS or full P68 package acceptance.

Report archive in 05_QA_Reports: Eversource_All_Product_Audit_20261206.zip (Drive ID 1KwT6eoOk1NPyP5enbLsrpZV15H07Mebi; SHA256 2ef8b541e65cc44393dac4b3697c4d76656eaa68c604e4a7b50d0b84aab34008). Detailed CSVs include all 1678 positions, 747 blockers, 637 staged mappings, 553 Drive entities, 222 circuit groups, cluster direct missing counts. Outstanding Tracker new summary tab Product Audit 06 Dec (gid 1260606), historical tabs preserved. R5 1610 diagnostics remain working evidence, not approval; resume R5 or prioritize missing source recovery based on audit. All earlier technical and release rules remain binding.
