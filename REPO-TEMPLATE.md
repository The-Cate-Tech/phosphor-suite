# The doc set every Phosphor repo carries

Same files, same meaning, in every repo, so any app can be picked up cold.

| File | Purpose |
|---|---|
| README.md | One-line description, status, **end goal in plain words**, what it does, v0.1, how it fits the suite, where its files live, identity (command, app ID, repo) |
| ROADMAP.md | Milestones (0.0 planning → 0.1 → 1.0), v0.1 scope, the "Later" list, what must happen before code |
| DECISIONS.md | Numbered decisions with reasons. Never renumbered. D1–D9 are suite-wide and identical everywhere. A changed decision gets a new entry that names the one it replaces. |
| ARCHITECTURE.md | Stack, parts (window, CLI, engine, helper, bus, agent), paths, Phosphor/model use, fence, suite connections |
| OPEN-QUESTIONS.md | What must be decided before code. Answers move to DECISIONS.md. |
| LICENSING.md | The project licence, every dependency and how it's used, the verify-before-code checklist |
| PRIVACY.md | Exactly what touches the network and how that's proven offline |
| TESTING.md | Container and Petra test plan, safety checks |
| CHANGELOG.md | Per release |
| AI-POLICY.md | An exact copy of the one here. README has an "AI assistance" section that links to it |
| CONTRIBUTING.md | How to send a change, sign-off, AI disclosure |
| SECURITY.md | How to report a hole in private |
| TRADEMARKS.md | Names and icon; forks rename |
| docs/HANDOFF.md | The original planning brief, frozen |
| docs/ICON.md | The icon spec |
| LICENSE | GPL-3.0 text |

## Standard paths

| What | Where |
|---|---|
| Settings | `~/.config/phosphor-<name>/` |
| Data and journal | `~/.local/share/phosphor-<name>/journal.jsonl` |
| Cache | `~/.cache/phosphor-<name>/` |
| Bus socket | `$XDG_RUNTIME_DIR/phosphor-<name>.sock` (0600, off by default) |
| polkit actions | `io.github.the_cate_tech.Phosphor<Name>.<job>` |

## Status words

- **Planning**: docs only, no code.
- **Built**: a version exists locally, not yet public.
- **Released**: tagged on GitHub with packages.
