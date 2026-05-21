# Installing claude-tech-lead-reviewer

Two pieces install together:

1. `agents/tech-lead-reviewer.md` → a Claude Code subagent (so `subagent_type: "tech-lead-reviewer"` is dispatchable).
2. `CLAUDE.md.snippet` → appended to your `CLAUDE.md` so the brainstormer is *bound* to dispatch the reviewer at the four gates.

> **Note:** Claude Code loads the subagent registry at session start. After installing the agent file, **start a new session** (or restart Claude Code) before dispatching `tech-lead-reviewer` — a mid-session install will not be discovered.

---

## Mode A — User-scope (personal use across all your own projects)

Symlink the agent into your user-scope `~/.claude/agents/` and append the convention to your user-scope `CLAUDE.md`:

```bash
git clone https://github.com/dexmar/claude-tech-lead-reviewer.git ~/dev/claude-tech-lead-reviewer
mkdir -p ~/.claude/agents
ln -s ~/dev/claude-tech-lead-reviewer/agents/tech-lead-reviewer.md ~/.claude/agents/tech-lead-reviewer.md
cat ~/dev/claude-tech-lead-reviewer/CLAUDE.md.snippet >> ~/.claude/CLAUDE.md
# Then edit ~/.claude/CLAUDE.md to fill the <DATE_INSTALLED> / <PROJECT_OR_CONTEXT> placeholders.
```

To upgrade later: `git -C ~/dev/claude-tech-lead-reviewer pull`. The symlink picks up the new agent automatically; re-diff the snippet against your CLAUDE.md by hand if the convention text changed (check CHANGELOG.md).

## Mode B — Per-project (commit to a repo; teammates inherit on clone)

Vendor a copy into the project so it travels with the repo:

```bash
cd /path/to/project
mkdir -p .claude/agents
curl -sL https://raw.githubusercontent.com/dexmar/claude-tech-lead-reviewer/main/agents/tech-lead-reviewer.md \
  -o .claude/agents/tech-lead-reviewer.md
curl -sL https://raw.githubusercontent.com/dexmar/claude-tech-lead-reviewer/main/CLAUDE.md.snippet \
  >> CLAUDE.md
# Then edit CLAUDE.md to fill the <DATE_INSTALLED> / <PROJECT_OR_CONTEXT> placeholders.
git add .claude/agents/tech-lead-reviewer.md CLAUDE.md
git commit -m "chore: install tech-lead-reviewer brainstorm convention"
```

The vendored `agents/tech-lead-reviewer.md` carries a header comment naming the upstream repo + version, so future-you knows where it came from and how to upgrade:

```
<!-- Source: github.com/dexmar/claude-tech-lead-reviewer; Version: vX.Y.Z; Update via: curl -sL ... -->
```

To upgrade a vendored copy: re-run the two `curl` commands (the agent `-o` overwrites; for the snippet, re-diff against your CLAUDE.md by hand rather than blindly re-appending).

---

## Placeholders to fill in after install

The snippet's first line carries a parenthetical you should localize so future readers know *why this convention is in this repo*:

- `<DATE_INSTALLED>` — the date you adopted it.
- `<PROJECT_OR_CONTEXT>` — a one-line note on what motivated adoption here (e.g., "adopted after a brainstorm shipped a flawed spec that a second reviewer would have caught").

## Requirements

- Claude Code with subagent support.
- A capable model available for the subagent (frontmatter requests `opus`; downgrade in the frontmatter if you must, but the reviewer's value drops with model capability — it relies on broad architectural knowledge and citation recall).
- Your brainstorming flow should produce a written spec and (ideally) a written implementation plan, so Gates 3 and 4 have artifacts to review. Works best alongside a brainstorm → spec → plan → execute discipline (e.g., the `superpowers` skill family), but the convention is framework-agnostic.
