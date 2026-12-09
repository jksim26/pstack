# pstack (vetted copy)

A reviewed copy of [michael-denyer/pstack-claude](https://github.com/michael-denyer/pstack-claude)
at commit `c6d413a` (version 0.9.181), the Claude Code port of Lauren Tan's (poteto)
[pstack for Cursor](https://github.com/cursor/plugins/tree/main/pstack). All of it is MIT
licensed; the original copyright notices are kept in `LICENSE*` and `NOTICE*.md`.

Install: add `jksim26/pstack` as a plugin marketplace, then install the `pstack` plugin:

```
/plugin install pstack --marketplace jksim26/pstack
```

## What is different from the port

This copy ships text skills and agents only. It runs nothing on its own.

- **No hooks.** The port's SessionStart hook pasted an `EXTREMELY_IMPORTANT` block into every
  session that routes most tasks through `poteto-mode`. That costs tokens on every session and
  overrides how a project wants to work. It is removed. You can still call `/pstack:poteto-mode`
  by hand. To opt in to the routing for one project, paste the text from
  [`docs/optional-routing.md`](docs/optional-routing.md) into that project's `CLAUDE.md`.
- **Removed skills:** `statechart` (about 450 TypeScript files that need Bun) and `setup-pstack`
  (it only configures the removed hook and the model sheet).
- **Removed scripts:** the `poteto-mode` PR watcher and its bootstrap (it runs `bun install` from
  npm on first use), `resume.mjs`, `worktree-audit.mjs` and `codex-session-effort.mjs`. Skills that
  mention the PR watcher (`babysit`, the `shipping` playbook) fall back to plain `gh` commands; the `worktree-cleanup` playbook loses its audit script and needs `git worktree list` by hand.
- **Removed runtimes:** the Codex, Copilot, Antigravity, OpenCode, Pi, Grok, Muse, Vibe and
  Kimi adapters and manifests. This copy targets Claude Code only.
- **Kept scripts** (small, Node standard library only, no network, read local files):
  `reflect/scripts/*.mjs` (find and index this session's transcript),
  `poteto-mode/scripts/check-playbooks.mjs` (checks project playbooks),
  `show-me-your-work/scripts/log.sh` (appends a row to a decision log).

## Audit notes

Read before copying: every hook, script and manifest in the port at `c6d413a`, and the diff from
`412990b` (0.9.143). No network calls, credential reads, auto-updates or remote code in what is
kept. The only remote fetch in the port was the PR watcher's `bun install` (pinned lockfile,
one dependency, `commander`), which is removed here.

Updating: re-run the same review on the new upstream commit before copying it in.
