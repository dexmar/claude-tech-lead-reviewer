# Changelog

All notable changes to the tech-lead-reviewer convention. Each entry pairs a change with the empirical observation that motivated it — the convention's own design principle ("evidence, not assertion") applied reflexively.

The format is loosely [Keep a Changelog](https://keepachangelog.com/); versions are the convention's own, not semver-strict, but breaking changes to gate count / output format / verdict semantics bump the major.

## [1.0.0] — 2026-05-21

First public release. Consolidates the gate model, the unbroken re-review loop, the tightened verdict semantics, and the fourth (plan) gate that were calibrated across ~5 real-use brainstorm iterations in a private project before publishing.

### Gate model

- **Four gates:** approach selected → design section locked → spec finalized → plan finalized.
- Gate 4 (plan finalized) checks plan-vs-spec translation accuracy only — file-path drift, line-number drift, type/identifier consistency across tasks, per-task implementability, phase-ordering, verification-battery completeness. It explicitly does **not** re-litigate Gate 1-3 decisions.
  - *Motivating observation:* in two separate bundles, the gap between "plan written (self-reviewed)" and "first implementer dispatched" had no independent check. A de-facto Gate 4 dispatch on one plan caught a Critical (a transitive type-closure omission that would have failed the first build) plus several line-number / whitespace drifts that would otherwise have stalled a literal-edit implementer.

### Verdict semantics

- `✅ READY` is structurally permitted **only** when zero Critical and zero Important findings exist. Any number of Nits is compatible with `✅ READY`. Otherwise the reviewer emits `⚠️ CHANGES_REQUESTED`.
  - *Motivating observation:* an earlier binary `✅ READY | ⚠️ FINDINGS` format allowed `✅ READY` to co-occur with unaddressed Important findings, which forced the brainstormer to override the verdict line based on finding count — an ambiguity that enabled a brainstormer self-judging lapse. Bringing the verdict line into agreement with the finding count *at the source* (the reviewer's own output contract) eliminates the ambiguity class rather than papering over it.

### Re-review loop

- After every Fix or Justify response to a Critical/Important finding, the brainstormer MUST re-dispatch the **same** reviewer. The brainstormer cannot self-grade a fix as "too small to re-review." Nth-pass re-reviews are normal; new issues surfaced on re-review are the convention working, not failing. The loop ends only on `✅ READY` or on escalation of a taste/scope/strategy finding to the human.
  - *Motivating observation:* a fix to a finding is itself an unreviewed change. Self-grading "this fix is obviously correct" is the exact hand-wave the convention exists to catch, one level up.

### Citations-when-green

- A green verdict REQUIRES citations: what was checked, the evidence, and an authoritative source/pattern/prior-decision that validates the decision. A bare "LGTM" is a process failure.
  - *Motivating observation:* "looks good" carries no information about *what* was actually examined. Requiring the reviewer to enumerate checks + sources makes a green verdict falsifiable.

### Stance

- Reviewer operates as a Senior Google Tech Lead with an explicit anti-cheerleader stance; "best > easy" North Star; "obvious / straightforward / small cost / revisit later" flagged as red phrases warranting verification.
