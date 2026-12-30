# The Phosphor suite

Everyday Linux apps by Cate-Tech, built so that people who'd otherwise quit Linux stay, and so that power users get tools that respect them.

## End goal

A complete, private, offline-first set of everyday tools for RHEL/Rocky 10+ (and Fedora, Debian, Arch): fix your PC, back it up, run your NAS, scan, convert, write, present, edit photos and film. Every app has zero telemetry, works fully without AI, and lets a local model only *propose* while a person approves. Petra Setup installs the suite onto a stable Rocky base.

## Rules every app follows

See [DESIGN-GUIDE.md](DESIGN-GUIDE.md). In short: GPL-3.0-or-later, Phosphor Modern look, word icons, no telemetry, offline proof in CI, propose/approve/journal/undo, facts from code and words from the model, RHEL/Rocky 10+ first, six package formats.

## Apps

### Planned

State on 2026-12-20. Some of these have been started since; their own repos say how far they are.

| App | State |
|---|---|
| [Phosphor Drivers](https://github.com/The-Cate-Tech/phosphor-drivers) | Planning repo, docs only. Newcomer rescue. 2 open questions. |
| [Phosphor Vault](https://github.com/The-Cate-Tech/phosphor-vault) | Planning repo, docs only. Newcomer rescue / home server. 3 open questions. |
| [Phosphor Migrate](https://github.com/The-Cate-Tech/phosphor-migrate) | Planning repo, docs only. Newcomer rescue. 2 open questions. |
| [Phosphor Shield](https://github.com/The-Cate-Tech/phosphor-shield) | Planning repo, docs only. Newcomer rescue. 3 open questions. |
| [Phosphor Shot](https://github.com/The-Cate-Tech/phosphor-shot) | Planning repo, docs only. Everyday utilities. 2 open questions. |
| [Phosphor Show](https://github.com/The-Cate-Tech/phosphor-show) | Planning repo, docs only. Everyday utilities. 3 open questions. |

### Built or released

| App | State (first six rows 2026-12-30, the rest 2026-12-20) |
|---|---|
| [Phosphor Doctor](https://github.com/The-Cate-Tech/phosphor-doctor) | 0.2.0. Says in plain English what's wrong, and shows the fix before it runs. |
| [Phosphor Rewind](https://github.com/The-Cate-Tech/phosphor-rewind) | 0.2.0. Undo for updates, and encrypted backups. |
| [Phosphor Disk](https://github.com/The-Cate-Tech/phosphor-disk) | 0.1.0. Drive health, a space map and safe cleanup. |
| [Phosphor Scan](https://github.com/The-Cate-Tech/phosphor-scan) | 0.1.0. Scanner and printer setup, searchable PDFs. |
| [Phosphor Notes](https://github.com/The-Cate-Tech/phosphor-notes) | 0.1.0. Notes and sticky notes. |
| [Phosphor Share](https://github.com/The-Cate-Tech/phosphor-share) | 0.1.0, built 2026-12-30. Files between your own devices, with LocalSend's protocol. Not tried with a real phone yet. |
| [Phosphor](https://github.com/The-Cate-Tech/phosphor) | Released. Retro-CRT voice front end for local LLMs. |
| [Phosphor Link](https://github.com/The-Cate-Tech/phosphor-link) | Repo live. Android remote for Phosphor over Tailscale. |
| [Phosphor U](https://github.com/The-Cate-Tech/phosphor-u) | Repo live. Standalone on-phone local AI. |
| [Phosphor Mic](https://github.com/The-Cate-Tech/phosphor-mic) | Repo live. PipeWire mic tuner. Holds the shared design tokens. |
| [Phosphor Burn](https://github.com/The-Cate-Tech/phosphor-burn) | Repo live. Blu-ray/M-DISC burner. |
| [Phosphor Photo](https://github.com/The-Cate-Tech/phosphor-photo) | Repo live. RAW/JPG editor and grader. |
| [Pt](https://github.com/The-Cate-Tech/pt) | Repo live. Terminal (Ptyxis fork). |
| [Phosphor Date](https://github.com/The-Cate-Tech/phosphor-date) | Repo live. Calendar and alarms. |
| [Phosphor Doc Doc](https://github.com/The-Cate-Tech/phosphor-doc-doc) | Repo live. Word processor (LibreOfficeKit engine). |
| [Phosphor Convert](https://github.com/The-Cate-Tech/phosphor-convert) | Repo live, 0.1.0. Goal-first offline converter. |
| [Lin2Win](https://github.com/The-Cate-Tech/Lin2Win) | Repo live. Windows/Linux install USB maker. |
| [Petra Setup](https://github.com/The-Cate-Tech/petra-setup) | Repo live. Post-install setup for Rocky 10+. |
| [Phosphor Fi Files](https://github.com/The-Cate-Tech/phosphor-fi) | Built 0.1.0 on Petra (~/Documents/phosphor-fi-0.1.0). Not pushed yet. |
| [Phosphor Film](https://github.com/The-Cate-Tech/phosphor-film) | Built 0.1.0 on Petra (~/Documents/phosphor-film-0.1.0). Not pushed yet. |
| [Phosphor Network](https://github.com/The-Cate-Tech/phosphor-network) | Built 0.1.0 on Petra (~/Documents/phosphor-network-0.1.0). Not pushed yet. |
| [Phosphor Read](https://github.com/The-Cate-Tech/phosphor-read) | Built 0.1.0 on Petra (~/Documents/phosphor-read-0.1.0). Not pushed yet. |
| [Phosphor Calculator](https://github.com/The-Cate-Tech/phosphor-calculator) | 0.1.0 built in its own chat as a git bundle. Not on Petra or GitHub yet. |

## Docs here

| File | What's in it |
|---|---|
| [ROADMAP.md](ROADMAP.md) | Build order, Phosphor as conductor, Petra Setup profiles |
| [DESIGN-GUIDE.md](DESIGN-GUIDE.md) | The look, icons, suite rules, stack |
| [SHARED-CRATES.md](SHARED-CRATES.md) | Code shared between apps, and who uses it |
| [REPO-TEMPLATE.md](REPO-TEMPLATE.md) | The doc set every app repo carries |

Copyright (C) 2026 Dennis Walter Godowsky. GPL-3.0-or-later.
