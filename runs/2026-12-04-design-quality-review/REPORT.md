# Design quality review draft

4 December 2026. Documentation-only batch; no Figma file changed.

Added DESIGN-QUALITY-REVIEW.md and on-demand links from README.md and AGENTS.md. The draft covers job fit, workflow, comprehension, state coverage, recovery, layout resilience, accessibility and system fidelity. It provides evidence/result rules, a state table and a concise finding format. Reviewer judgment, observed results and unverified behavior remain distinct. The draft is ready for a first trial with Daniel, not adopted as a universal build gate.

Related research-brain maintenance was completed in its own vault: root coding guidance now matches the existing subject/subcode decision, and treatment-plan entry points distinguish the current populated editor from the earlier five-view draft. Detailed history and validation belong to that vault's `wiki/reviews/context-drift-2026-12-04.md` and `wiki/log.md`; research content is not copied into this repository.

## Verification

- Read back the draft and checked it against the existing builder scope, evidence requirements, finding definitions and review boundaries. It neither changes component rulings nor requires a new approval flow.
- All 17 local Markdown links in the changed guidance and report resolve. `git diff --check` passes.
- Research-brain validation: all 17 checker tests pass and the full vault check reports zero errors/warnings. The authorized root-instruction change initially triggered a frozen checksum check; an exact amendment ledger now preserves the original baseline while accepting only recorded root-instruction updates. Raw/history protections remain checked. Research counts are unchanged.
- The design-system working tree was clean before this batch and `master` was pulled successfully. Only the five individually named documentation paths from this batch are committed. Push outcome is reported in the final chat.
- No render or usability validation is claimed for this documentation batch. The review's first application and calibration with Daniel remain future work.
