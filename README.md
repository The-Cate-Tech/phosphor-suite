# The Phosphor suite

Everyday Linux apps by Cate-Tech, built so that people who'd otherwise quit Linux stay, and so that power users get tools that respect them.

## End goal

A complete, private, offline-first set of everyday tools for RHEL/Rocky 10+ (and Fedora, Debian, Arch): fix your PC, back it up, run your NAS, scan, convert, write, present, edit photos and film. Every app has zero telemetry, works fully without AI, and lets a local model only *propose* while a person approves. Petra Setup installs the suite onto a stable Rocky base.

## Rules every app follows

See [DESIGN-GUIDE.md](DESIGN-GUIDE.md). In short: GPL-3.0-or-later, Phosphor Modern look, word icons, no telemetry, offline proof in CI, propose/approve/journal/undo, facts from code and words from the model, RHEL/Rocky 10+ first, six package formats.

## Get the apps

On Rocky, RHEL or Alma 10, one command adds the repository. After that the apps are in GNOME Software and KDE Discover, and update with the system:

```
sudo dnf install https://the-cate-tech.github.io/phosphor-packages/phosphor-repo.rpm
```

More: [the-cate-tech.github.io/phosphor-packages](https://the-cate-tech.github.io/phosphor-packages)

## Apps

38 desktop apps, as published in the repository on 2027-01-01. Many are first versions; each app's testing notes say what was tried and what wasn't.

| App | What you do with it | Version |
|---|---|---|
| [Phosphor Burn](https://github.com/The-Cate-Tech/phosphor-burn) | Archive files to Blu-ray and M-DISC | 0.2.0 |
| [Phosphor Calculator](https://github.com/The-Cate-Tech/phosphor-calculator) | Exact sums, with the working shown | 0.2.0 |
| [Phosphor Climb](https://github.com/The-Cate-Tech/phosphor-climb) | Turn getting certified into a game | 0.2.0 |
| [Phosphor Convert](https://github.com/The-Cate-Tech/phosphor-convert) | Convert files offline | 0.1.0 |
| [Phosphor Date](https://github.com/The-Cate-Tech/phosphor-date) | Keep dates and alarms on your PC | 0.2.0 |
| [Phosphor Disk](https://github.com/The-Cate-Tech/phosphor-disk) | Check drive health, free up space | 0.1.0 |
| [Phosphor Doc-Docs](https://github.com/The-Cate-Tech/phosphor-doc-doc) | Write and edit documents | 0.1.1 |
| [Phosphor Doctor](https://github.com/The-Cate-Tech/phosphor-doctor) | Find and repair PC problems | 0.2.2 |
| [Phosphor Drivers](https://github.com/The-Cate-Tech/phosphor-drivers) | Find what needs a driver, safely | 0.2.0 |
| [Phosphor Files](https://github.com/The-Cate-Tech/phosphor-files) | Browse and search your files | 0.1.2 |
| [Phosphor Film](https://github.com/The-Cate-Tech/phosphor-film) | Edit video from real cameras | 0.2.1 |
| [Phosphor Help](https://github.com/The-Cate-Tech/phosphor-help) | Ask a trusted friend about your PC | 0.1.0 |
| [Phosphor Host](https://github.com/The-Cate-Tech/phosphor-host) | Run your own social site (beta) | 0.1.0 |
| [Phosphor Image](https://github.com/The-Cate-Tech/phosphor-image) | Look at your pictures | 0.1.0 |
| [Phosphor Lin2Win](https://github.com/The-Cate-Tech/Lin2Win) | Create bootable install USBs | 0.1.3 |
| [Phosphor Local AI](https://github.com/The-Cate-Tech/phosphor) | Chat, talk and draw with offline AI | 0.20.0 |
| [Phosphor Mic](https://github.com/The-Cate-Tech/phosphor-mic) | Clean up your voice in real time | 0.2.0 |
| [Phosphor Monitor](https://github.com/The-Cate-Tech/phosphor-monitor) | See what heats and slows your PC | 0.1.1 |
| [Phosphor Network](https://github.com/The-Cate-Tech/phosphor-network) | Share Wi-Fi through your VPN | 0.1.2 |
| [Phosphor Notes](https://github.com/The-Cate-Tech/phosphor-notes) | Write notes, lists and stickies | 0.1.0 |
| [Phosphor Petra Installer](https://github.com/The-Cate-Tech/petra-setup) | Set up a new Rocky or RHEL desktop | 0.5.0 |
| [Phosphor Photo](https://github.com/The-Cate-Tech/phosphor-photo) | Develop and grade RAW photos | 0.2.0 |
| [Phosphor React](https://github.com/The-Cate-Tech/phosphor-react) | Record reaction and demo videos | 0.1.1 |
| [Phosphor Read](https://github.com/The-Cate-Tech/phosphor-read) | Fill, sign and annotate PDFs | 0.1.2 |
| [Phosphor Rewind](https://github.com/The-Cate-Tech/phosphor-rewind) | Undo updates and back up your files | 0.2.0 |
| [Phosphor Scan](https://github.com/The-Cate-Tech/phosphor-scan) | Turn paper into searchable PDFs | 0.1.1 |
| [Phosphor Search](https://github.com/The-Cate-Tech/phosphor-search) | Browse the web and leave no trace | 0.1.0 |
| [Phosphor Share](https://github.com/The-Cate-Tech/phosphor-share) | Send files between your devices | 0.1.0 |
| [Phosphor Sheets](https://github.com/The-Cate-Tech/phosphor-sheets) | Work with numbers and charts | 0.1.1 |
| [Phosphor Shield](https://github.com/The-Cate-Tech/phosphor-shield) | See how safe your PC is | 0.1.0 |
| [Phosphor Shot](https://github.com/The-Cate-Tech/phosphor-shot) | Hide secrets in your screenshots | 0.1.0 |
| [Phosphor Show](https://github.com/The-Cate-Tech/phosphor-show) | Make and present slides | 0.1.0 |
| [Phosphor Terminal](https://github.com/The-Cate-Tech/pt) | Run commands and containers | 0.2.1 |
| [Phosphor Text](https://github.com/The-Cate-Tech/phosphor-text) | Write and edit text files safely | 0.1.0 |
| [Phosphor Traffic](https://github.com/The-Cate-Tech/phosphor-traffic) | See who your PC talks to | 0.1.0 |
| [Phosphor U Desktop](https://github.com/The-Cate-Tech/phosphor-u-desktop) | Talk with AI on your own computer | 0.1.0 |
| [Phosphor Vault](https://github.com/The-Cate-Tech/phosphor-vault) | Look after your NAS | 0.1.0 |
| [Phosphor Watch](https://github.com/The-Cate-Tech/phosphor-watch) | Play videos and music | 0.2.0 |

For Android: [Phosphor Link](https://github.com/The-Cate-Tech/phosphor-link), a remote for Phosphor Local AI over your own Tailscale network, and [Phosphor U](https://github.com/The-Cate-Tech/phosphor-u), local AI on the phone itself.

Not in the repository yet:

- [Phosphor Migrate](https://github.com/The-Cate-Tech/phosphor-migrate) (moving from Windows) waits for a test with a real Windows drive.
- [Phosphor Remote](https://github.com/The-Cate-Tech/phosphor-remote) (your PC's screen on your phone) waits for a test on KDE. Its Android side is [Phosphor Receiver](https://github.com/The-Cate-Tech/phosphor-receiver).

[P-Docs (Beta)](https://github.com/The-Cate-Tech/p-docs-beta) is the test bed for Doc-Docs' next engine, not an app to install.

## Fedora, EPEL and COPR

Where each app stands, with spec files: [phosphor-packages/fedora](https://github.com/The-Cate-Tech/phosphor-packages/blob/main/fedora/README.md).

## AI assistance

The suite is written with AI assistance (Claude, by Anthropic). Dennis Godowsky decides what it does and answers for it. The policy for every repository is [AI-POLICY.md](AI-POLICY.md); change it here first.

## Docs here

| File | What's in it |
|---|---|
| [ROADMAP.md](ROADMAP.md) | Build order, Phosphor as conductor, Petra Setup profiles |
| [DESIGN-GUIDE.md](DESIGN-GUIDE.md) | The look, icons, suite rules, stack |
| [SHARED-CRATES.md](SHARED-CRATES.md) | Code shared between apps, and who uses it |
| [REPO-TEMPLATE.md](REPO-TEMPLATE.md) | The doc set every app repo carries |
| [SECURITY-AUDITS.md](SECURITY-AUDITS.md) | What audits found, and what was done about it |

Copyright (C) 2026 Dennis Walter Godowsky. GPL-3.0-or-later.
