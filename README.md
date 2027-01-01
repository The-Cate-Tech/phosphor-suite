# The Phosphor suite

**38 private, offline-first apps for Linux**, so that people who'd otherwise give up on it stay. Free software, no account, no telemetry. By Cate-Tech.

| Phosphor Doctor says what's wrong, and shows the repair | Phosphor Film edits video from real cameras |
|---|---|
| ![Phosphor Doctor: the screen may stay black after a restart, with the repair explained word by word](https://raw.githubusercontent.com/The-Cate-Tech/phosphor-doctor/main/docs/screenshots/finding.png) | ![Phosphor Film: a timeline with captions, a colour look and two sound tracks](https://raw.githubusercontent.com/The-Cate-Tech/phosphor-film/main/docs/screenshots/main.png) |
| **Phosphor Read fills in and signs PDFs** | **Phosphor Monitor says what slows your PC** |
| ![Phosphor Read: a rental application being filled in](https://raw.githubusercontent.com/The-Cate-Tech/phosphor-read/main/docs/screenshots/form.png) | ![Phosphor Monitor: what sets the speed, and every part's heat and load](https://raw.githubusercontent.com/The-Cate-Tech/phosphor-monitor/main/docs/screenshots/now.png) |

*Pictures show made-up files and people.*

## Get the apps

For Rocky Linux, RHEL and AlmaLinux 10, on GNOME or KDE. Run this once:

```bash
sudo dnf install https://the-cate-tech.github.io/phosphor-packages/phosphor-repo.rpm
```

Then open **Software** or **Discover**, search for **phosphor**, and install what you like. The apps update with your system. New to Rocky? Start with [Phosphor Petra Installer](https://github.com/The-Cate-Tech/petra-setup).

`dnf` shows the repository's signing key the first time. Answer `y` if it matches [KEY-FINGERPRINT](https://github.com/The-Cate-Tech/phosphor-packages/blob/main/KEY-FINGERPRINT). On Fedora: [where each app stands](https://github.com/The-Cate-Tech/phosphor-packages/blob/main/fedora/README.md).

## Apps

Many are first versions. Dennis Godowsky opens and tries the released apps on both GNOME and KDE Plasma (his statement, 1 January 2027). Each app's testing notes say what was checked in detail, and what wasn't.

### Keep your PC healthy

| App | What you do with it |
|---|---|
| [Phosphor Petra Installer](https://github.com/The-Cate-Tech/petra-setup) | Set up a new Rocky or RHEL desktop |
| [Phosphor Doctor](https://github.com/The-Cate-Tech/phosphor-doctor) | Find and repair PC problems |
| [Phosphor Drivers](https://github.com/The-Cate-Tech/phosphor-drivers) | Find what needs a driver, safely |
| [Phosphor Rewind](https://github.com/The-Cate-Tech/phosphor-rewind) | Undo updates and back up your files |
| [Phosphor Disk](https://github.com/The-Cate-Tech/phosphor-disk) | Check drive health, free up space |
| [Phosphor Shield](https://github.com/The-Cate-Tech/phosphor-shield) | See how safe your PC is |
| [Phosphor Monitor](https://github.com/The-Cate-Tech/phosphor-monitor) | See what heats and slows your PC |
| [Phosphor Help](https://github.com/The-Cate-Tech/phosphor-help) | Ask a trusted friend about your PC |

### Write, read and organise

| App | What you do with it |
|---|---|
| [Phosphor Docs](https://github.com/The-Cate-Tech/phosphor-docs) | Write and edit documents |
| [Phosphor Sheets](https://github.com/The-Cate-Tech/phosphor-sheets) | Work with numbers and charts |
| [Phosphor Show](https://github.com/The-Cate-Tech/phosphor-show) | Make and present slides |
| [Phosphor Notes](https://github.com/The-Cate-Tech/phosphor-notes) | Write notes, lists and stickies |
| [Phosphor Text](https://github.com/The-Cate-Tech/phosphor-text) | Write and edit text files safely |
| [Phosphor Read](https://github.com/The-Cate-Tech/phosphor-read) | Fill, sign and annotate PDFs |
| [Phosphor Scan](https://github.com/The-Cate-Tech/phosphor-scan) | Turn paper into searchable PDFs |
| [Phosphor Date](https://github.com/The-Cate-Tech/phosphor-date) | Keep dates and alarms on your PC |
| [Phosphor Calculator](https://github.com/The-Cate-Tech/phosphor-calculator) | Exact sums, with the working shown |

### Files and everyday jobs

| App | What you do with it |
|---|---|
| [Phosphor Files](https://github.com/The-Cate-Tech/phosphor-files) | Browse and search your files |
| [Phosphor Convert](https://github.com/The-Cate-Tech/phosphor-convert) | Convert files offline |
| [Phosphor Share](https://github.com/The-Cate-Tech/phosphor-share) | Send files between your devices |
| [Phosphor Burn](https://github.com/The-Cate-Tech/phosphor-burn) | Archive files to Blu-ray and M-DISC |
| [Phosphor Shot](https://github.com/The-Cate-Tech/phosphor-shot) | Hide secrets in your screenshots |
| [Phosphor Lin2Win](https://github.com/The-Cate-Tech/Lin2Win) | Create bootable install USBs |
| [Phosphor Terminal](https://github.com/The-Cate-Tech/pt) | Run commands and containers |

### Pictures, video and sound

| App | What you do with it |
|---|---|
| [Phosphor Image](https://github.com/The-Cate-Tech/phosphor-image) | Look at your pictures |
| [Phosphor Photo](https://github.com/The-Cate-Tech/phosphor-photo) | Develop and grade RAW photos |
| [Phosphor Watch](https://github.com/The-Cate-Tech/phosphor-watch) | Play videos and music |
| [Phosphor Film](https://github.com/The-Cate-Tech/phosphor-film) | Edit video from real cameras |
| [Phosphor React](https://github.com/The-Cate-Tech/phosphor-react) | Record reaction and demo videos |
| [Phosphor Mic](https://github.com/The-Cate-Tech/phosphor-mic) | Clean up your voice in real time |

### Private AI

| App | What you do with it |
|---|---|
| [Phosphor Local AI](https://github.com/The-Cate-Tech/phosphor) | Chat, talk and draw with offline AI |
| [Phosphor U Desktop](https://github.com/The-Cate-Tech/phosphor-u-desktop) | Talk with AI on your own computer |

### Internet and network

| App | What you do with it |
|---|---|
| [Phosphor Search](https://github.com/The-Cate-Tech/phosphor-search) | Browse the web and leave no trace |
| [Phosphor Traffic](https://github.com/The-Cate-Tech/phosphor-traffic) | See who your PC talks to |
| [Phosphor Network](https://github.com/The-Cate-Tech/phosphor-network) | Share Wi-Fi through your VPN |
| [Phosphor Vault](https://github.com/The-Cate-Tech/phosphor-vault) | Look after your NAS |
| [Phosphor Host](https://github.com/The-Cate-Tech/phosphor-host) | Run your own social site (beta) |

### Learning

| App | What you do with it |
|---|---|
| [Phosphor Climb](https://github.com/The-Cate-Tech/phosphor-climb) | Turn getting certified into a game |

### On your phone

| App | What you do with it |
|---|---|
| [Phosphor U](https://github.com/The-Cate-Tech/phosphor-u) | Run small AI models on the phone itself, offline |
| [Phosphor Link](https://github.com/The-Cate-Tech/phosphor-link) | Chat with your computer's models from your phone |
| [Phosphor Receiver](https://github.com/The-Cate-Tech/phosphor-receiver) | See your PC's screen on your phone, with Phosphor Remote |

### Not in the repository yet

- [Phosphor Migrate](https://github.com/The-Cate-Tech/phosphor-migrate) (moving from Windows) waits for a test with a real Windows drive.
- [Phosphor Remote](https://github.com/The-Cate-Tech/phosphor-remote) (your PC's screen on your phone) waits for a test on KDE.

## What every app promises

- Free software, [GPL-3.0-or-later](LICENSE).
- No telemetry and no account.
- It works fully without AI. Where a local model can help, it only *proposes*, and you approve.

The full rules: [DESIGN-GUIDE.md](DESIGN-GUIDE.md).

## More

| | |
|---|---|
| [Roadmap](ROADMAP.md) | what's next |
| [Security audits](SECURITY-AUDITS.md) · [Security](SECURITY.md) | what audits found, and how to report a problem |
| [AI policy](AI-POLICY.md) | how AI is used in making the suite, and the rules for it |
| [Contributing](CONTRIBUTING.md) · [Design guide](DESIGN-GUIDE.md) | taking part, and the look |
| [Shared crates](SHARED-CRATES.md) · [Repo template](REPO-TEMPLATE.md) | for developers |
| [P-Docs (Beta)](https://github.com/The-Cate-Tech/p-docs-beta) | the test bed for Docs' next engine, not an app to install |

## AI assistance

The suite is written with AI assistance (Claude, by Anthropic). Dennis Godowsky decides what it does and answers for it.

Copyright (C) 2026 Dennis Walter Godowsky. GPL-3.0-or-later.
