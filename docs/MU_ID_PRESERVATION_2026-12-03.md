# Final MU identifier decision — 2026-12-03

Supersedes the MU renumbering section of BRANCH_SUPPORT_MU_UAT_2026-12-03.md. C45 branch support recovery remains unchanged. Code rollback: f935e3026f8be25a513832759615ca958ebe9c78. The MU assignment function and MU export code are restored byte-for-byte to baseline a238aa3025d5c71d3d6a6bc170c966f87165027e; verified that the only remaining core changes relative to that baseline are C45 recovery and its stage hook.

## Final approved policy
MU_ID is the original client identifier, NOT a derived ROW label. ROW represents verified spatial ownership. Retain original source ID and polygon geometry; update ROW only on unambiguous spatial ownership evidence using existing full-project SoW and AOI gap/conflict logic. Never copy a MU into two ROW products, renumber to match ROW, or clip to force ownership. Flag multi-ROW conflicts and coverage gaps rather than manufacture coverage. Continue independent QA for source/delivery duplicate IDs and duplicate polygon geometry. The extra hard-fail checks introduced together with renumbering are rolled back; existing QA remains. A different MU_ID prefix is not an error if spatial ROW assignment is validated.

C56: EMA-345-162/163 remain EMA_345; EMA-345-164 through EMA-345-167 retain their original MU_ID and belong to EMA_381. 46/163/6 MUs in EMA_341/345/381 respectively; 215 total; unresolved coverage gap REVIEW. Use Cluster56_QC_repair_UAT_v2.zip. V3 is superseded and must not be used.

## Distribution
Bakery_C45_UAT_patch_v2.zip supersedes Bakery_C45_C56_UAT_patch.zip; install only on a clean copy of actual RS v4 Bakery 1.06.05. If old patch already installed, use untouched copy or restore original backup only if no subsequent edits. New installer deliberately refuses previously patched core. C45 helper unchanged. Synthetic installer smoke tests: dry-run without write, apply, backup, repeat refusal and old-patch refusal PASS; Python syntax checked. Full installed Windows runtime and C45 LiDAR test remain pending. AI Playbook v1.2 supersedes v1.1. No production data uploaded, no merge to main.
