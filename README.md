# claude-tech-lead-reviewer

A **Tech-Lead-level reviewer subagent** for [Claude Code](https://claude.com/claude-code) brainstorming sessions. It acts as an independent second pair of eyes at the moments a design decision becomes load-bearing — *before* it calcifies into a spec or implementation plan.

## What it is

A Claude Code subagent (`agents/tech-lead-reviewer.md`) plus a convention (`CLAUDE.md.snippet`) that, together, require your brainstorming process to dispatch the reviewer at **four gates**:

1. **Approach selected** — after you pick one of 2-3 candidate approaches, before the first design section.
2. **Design section locked** — after each design section is approved, before the next.
3. **Spec finalized** — after the spec doc is written, before you review it.
4. **Plan finalized** — after the implementation plan's self-review, before you start executing it.

The reviewer is dispatched in the persona of a **Senior Google Tech Lead** whose explicit job is to *not be a cheerleader*: it defaults to skepticism, treats words like "obvious," "straightforward," "small cost," and "we can revisit later" as red flags, and **demands citations** — papers, books, RFCs, established patterns, specific file/line references, or framework docs. A green verdict without citations is treated as a process failure, the same as a hand-waved "looks good."

## Why it exists

Brainstorm-phase rigor is structurally hard for one person: the same author who hand-waves a claim is the worst-placed to catch their own hand-wave. This convention is the brainstorm-phase mirror of the well-established **two-stage post-implementation code review** — extended *upstream* into design and planning, where mistakes are cheapest to fix.

It was extracted from a real project where, across a two-week run, the reviewer caught (among others):

- A **Critical architectural error** in a chosen approach that would have shipped silently-broken Rust `#[cfg(feature)]` gates (the cfg attributes referenced a dependency's features, which Rust does not propagate across crate boundaries — every gate would have evaluated `false` unconditionally).
- A **structurally unreliable test assertion** (`grep "running 3 tests"` against multi-binary `cargo test` output) that would have passed CI on a false match.
- **Plan-vs-spec translation drift** (line-number drift, BEFORE-block whitespace mismatches) caught at Gate 4 before any implementer touched the code.

Each catch was cheaper at the gate than it would have been as a fix-up commit or a production bug.

## Expected cost

The reviewer runs on the most capable model available (the subagent frontmatter requests `opus`). Each gate is one subagent dispatch; a calibration loop on a finding-heavy section may take 2-3 passes. For a 6-section spec + plan, expect ~15-25 dispatches across the full brainstorm. This is deliberate: the convention trades subagent invocations for tech-debt prevented.

## Verdict semantics

```
Verdict: ✅ READY | ⚠️ CHANGES_REQUESTED

Critical (must address before next gate): ...
Important (should address): ...
Nit (optional polish): ...
Citations supporting the green verdict (REQUIRED if no Critical/Important): ...
```

`✅ READY` is structurally permitted **only** when there are zero Critical and zero Important findings. Any number of Nits is fine. The verdict line and the finding count always agree at source — there is no "✅ READY with 2 Important findings" ambiguity.

## Install

See [INSTALL.md](INSTALL.md) for the two install modes (user-scope symlink for personal use; per-project curl for teams).

## Changelog

See [CHANGELOG.md](CHANGELOG.md). Each substantive prompt change is recorded with the empirical observation that motivated it.

## License

MIT — see [LICENSE](LICENSE).
