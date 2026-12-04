# Reusable design quality review

Draft 1 · 4 December 2026 · Prepared for Daniel's review.

Use this review to assess whether a screen or flow supports its intended job, communicates clearly and handles the situations in its brief. It complements the component, token and rendering checks in [AGENTS.md](AGENTS.md). It is an on-demand review guide, not a new mandatory gate for every edit. Existing project decisions, scoped exceptions and batch review rules still apply.

## Set the scope

Read the current project entry point and spec. Follow links to research, decisions and library entries only where needed. Record:

- **User and job:** who is acting, what triggers the task, why it matters and what completion means.
- **Artifact:** current file/frame or implementation link, revision/date, affected scope and target widths. Identify whether it is a static design, interactive prototype or implementation.
- **Contract:** accepted requirements, relevant evidence, approved exceptions and unresolved choices. Keep participant findings, internal decisions and proposals distinct.
- **Scenarios:** the main path and the relevant alternate, interrupted and failed paths. State the expected outcome before inspecting each one.

If the task is a small change, review the affected behavior and its immediate context. Expand only when a shared change or unexplained failure warrants it. Missing requirements become explicit questions; do independent checks while a dependent choice remains open.

## Record an honest result

Use one result per check:

| Result | Meaning |
|---|---|
| Pass | The stated criterion is met in the named scope, supported by the recorded evidence. |
| Fail | Observed behavior or presentation contradicts the stated criterion. Describe the consequence for the user. |
| Unverified | Evidence, access, interaction or an agreed requirement is missing. Name what would resolve it. |
| Not applicable | The check does not apply to this scope; explain why. |

Distinguish **observed** results from **reviewer judgment**. A reviewer can assess hierarchy or clarity against the criteria below, but must give the reason and treat it as judgment. Claims that users understand the screen, finish faster or make fewer errors require appropriate user evidence. The model's agreement with its own design is not independent validation.

Use screenshots for visible presentation, document inspection for components and bindings, and execution for behavior. A stored reaction proves wiring only; a played-through prototype proves only its simulated path. Persistence, accessible semantics and service behavior require the relevant implementation. Record unavailable evidence as Unverified, even when the intended behavior is specified.

## Review criteria

| Area | Pass condition | How to inspect |
|---|---|---|
| Job and scope | The entry, information, actions and end state support the stated job. The design preserves accepted constraints and does not silently turn a proposal into a requirement. | Trace the main scenario from trigger to completion against the current spec and cited decisions. |
| Workflow and context | Each relevant action has a defined outcome. The user can tell which patient, record or item is affected; parent relationships and return paths stay understandable. Data entry and review steps have a stated purpose. | Walk action → destination → visible result. Inspect transitions, back/cancel, context changes and handoffs. Mark unexecuted behavior separately. |
| Hierarchy and comprehension | The current step, key information and next action are distinguishable. Labels state the action and its scope; grouping and terminology match the task. Status is distinguishable from action. | Inspect the actual target widths and representative content. Explain hierarchy judgments with specific cues and relevant research language. Validate comprehension with users when required. |
| State coverage and feedback | Every applicable state has a specified presentation, available actions and transition outcome. Loading, empty, no-results, failure, success and stale information communicate their different meanings. | Complete the state table below. Check feedback at the point of action, retry behavior and whether useful prior information should remain visible according to the spec. |
| Recovery and content ownership | Cancel, removal, replacement and interrupted work have defined effects. The design identifies what is saved, discarded, copied or shared, and supports the agreed recovery behavior without silently changing other records. | Exercise or inspect the applicable paths. Check descendant handling, unsaved edits, repeated actions and save failures where relevant. Do not invent confirmation or undo requirements. |
| Content and layout resilience | Required information and actions remain readable and reachable at the stated widths and content extremes. Wrapping, truncation and scrolling preserve meaning and access. | Inspect the longest relevant labels/values, missing optional data, repeated rows and constrained layouts. Record actual widths and observed clipping. |
| Accessibility | Applicable requirements meet the project's named accessibility target, with evidence for each checked criterion. Labels, focus, reading order, non-color cues and error communication support the task. | Measure relevant foreground/background contrast, including opacity and states, against the applicable criterion. Inspect focus appearance and specified order. Test keyboard operation, focus movement, accessible names/roles, announcements and zoom/reflow in an implementation that supports those checks. Record the target, criterion and method; an unspecified target or missing runtime remains Unverified. |
| System fidelity and capability | The design uses supported components, properties and tokens, with approved exceptions visible. Library limitations are not concealed by a visual approximation or unsupported behavior. | Reuse the affected-scope checks and evidence required by AGENTS.md and LIBRARY.md. Report inherited usability/accessibility limitations even when fidelity passes. |

## Check the relevant states

Start with the main path. Consider initial/empty, populated, loading, no results, validation error, service failure/retry, success, stale/cached information, restricted access and interrupted/unsaved work. Include only applicable states; give a reason for exclusions. A state outside this delivery slice can be deferred explicitly, but a required state that has not been designed is Unverified, not Not applicable.

| Scenario or state | Trigger and starting context | Expected information and actions | Expected next state and data effect | Evidence and result |
|---|---|---|---|---|
| Fill in for this review | | | | |

Split a scenario into presentation and execution checks when the artifact supports only one. For example, a static error message may pass the agreed copy/layout criterion while retry execution remains Unverified.

## Return a concise review

Lead with what the artifact is ready for and what prevents the next intended use. Do not average results into a quality score or call the whole experience verified because structural checks passed.

```text
Review: [artifact, revision/date, scope and intended next use]
User/job: [actor, trigger and completion]
Basis: [current spec, decisions, research and applicable accessibility target]

Finding: [specific observation or reviewer judgment]
Criterion/result: [criterion; Pass / Fail / Unverified / Not applicable]
Evidence: [frame, screenshot, measured value or executed scenario]
User consequence: [what becomes unclear, unavailable or incorrect]
Next action/owner: [specific fix, design choice or verification; who should act]
Scope/status: [affected scope, open/resolved/deferred and any approved workaround]

Verified strengths: [brief, evidenced results worth preserving]
Open checks and decisions: [missing evidence, explicit deferrals and questions]
Readiness: [next use supported by the evidence; outstanding requirements for it]
```

Record findings once in the consuming project's current spec/register, linking detailed evidence. Use the existing meanings of DEFECT, GAP and DECISION from AGENTS.md: a failed review criterion is not automatically a shipping DEFECT. Library capability findings belong in OPEN-ISSUES.md; screen findings stay with the project. No new risk tiers or approval wording are introduced. Apply fixes only within the task's authorized scope; ask Daniel about unresolved design choices without re-asking settled ones.

## Example of bounded conclusions

Illustrative scenario, not a review of an existing artifact: a static editor shows a parent item, children and a Remove action. The brief requires removal to explain which items are affected and provide undo.

- **Fail — reviewer judgment on action scope:** the action label and surrounding copy do not communicate whether children are included. Identify the exact frame and propose copy or an interaction that explains the agreed scope.
- **Unverified — removal and undo execution:** the static frame cannot demonstrate either result. Request the relevant prototype or implementation evidence before claiming the behavior works.
- **Pass — observed layout:** only if inspection at the named width shows the required label and action without clipping. This says nothing about removal behavior.

## First trial

Apply this draft to one current screen or bounded flow. Have Daniel review the findings and the reasoning. Retain one useful finding and one rejected or misleading finding, with his reasons, as calibration examples. Revise the criteria where they are vague, redundant or produce unsupported conclusions before making this a default workflow. This draft does not establish user validation or reopen historical SDE work.
