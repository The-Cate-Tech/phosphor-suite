# Phosphor Suite Roadmap: Everyday Tools

Goal: turn Phosphor from a set of creator apps into a full everyday suite, so newcomers who struggle with Linux stay. Each planned app has its own repo whose docs hold its end goal, scope, decisions and open questions. Every app follows [DESIGN-GUIDE.md](DESIGN-GUIDE.md).

## How to start any app

Answer the app's OPEN-QUESTIONS.md first and move each answer into its DECISIONS.md. Then build v0.1 from its ROADMAP.md and docs/HANDOFF.md.

## The new apps

Which are released, and in which version, is in the [README](README.md#apps). Below is what each is for, including parts that are still to come.

Newcomer rescue:
- Doctor: "something's wrong" explained in plain English, with the fix shown before it runs. Works at a TTY with no graphics.
- Drivers: NVIDIA, Secure Boot and Wi-Fi drivers as a wizard, with a safe-graphics fallback.
- Rewind: rollback before updates, plus encrypted backups to a drive or the NAS.
- Vault: the NAS app. A Rocky NAS without an appliance OS: SELinux-correct shares, drive/RAID health over time, proven backups, a 3-2-1 view, Proton Drive off-site.
- Migrate: bring a Windows drive's life over.
- Help: ask a person you trust; they suggest a fix, you approve it.
- Shield: an honest security and privacy checklist, plus "who phoned home".

Everyday utilities:
- Convert: any file to any format, offline.
- Scan: scanner and printer setup, scanning to searchable PDF, auto-filing.
- Read: a PDF reader that fills forms, signs and annotates.
- Shot: screenshots and recordings that redact themselves.
- Disk: drive health in plain English, a space map and safe cleanup.
- Share: device-to-device transfer over the LAN, compatible with LocalSend. Tailscale devices by themselves come later.
- Notes: Markdown notes with voice capture and "ask my notes".
- Show: a presentation maker.
- Sheets: a spreadsheet.
- Text: a plain text editor.
- Image: a picture viewer.
- Search: a web browser that keeps nothing.
- Monitor: what heats and slows your PC.
- Traffic: which app talks to whom, with a switch for each app's internet.
- Remote, with Receiver on Android: your PC's screen on your phone.

Community and learning:
- Host: your own invite-only social site. (beta)
- Climb: getting certified, as a game. (beta)

## What's next

Every app above has a first version. Next is a testing pass on real hardware, on GNOME and KDE, before any new app. RHEL and its family come first, then Fedora. AppImage, .deb, Arch and Flatpak packages follow once the RPMs are fully tested.

## Phosphor as conductor

- Discovery: each app installs `/usr/share/phosphor/tools/<app>.json`, which names its `--tool-schema` and `call` commands, so it doesn't have to be running. The contract is [CONNECTOR.md](https://github.com/The-Cate-Tech/phosphor-doctor/blob/main/docs/CONNECTOR.md) in phosphor-doctor.
- Knowing how the apps work (Dennis, 2026-12-30): each app installs a guide in `/usr/share/phosphor/guides/`. Phosphor Local AI shows them on its how-to channel, CH7 MANUAL, and its models look things up in them. Linking the apps and reading the guides together are Local AI's [very next update](https://github.com/The-Cate-Tech/phosphor/blob/main/docs/ROADMAP.md).
- Chains, each step proposed and approved:
  - "Scan this and file it under taxes": Scan → OCR → Fi proposes the folder.
  - "Why is my PC slow?": Doctor plus Disk, as one answer.
  - "Make slides from my notes on X": Notes → Show draft.
  - "Back up before I update": Rewind snapshot, then Doctor runs the update.
  - "Is the NAS okay?": Vault status, read out by voice.
- Voice: Phosphor's Whisper path drives all of it.
- Phone: Phosphor Link becomes the remote for Show and Shot, the camera for Scan, the endpoint for Share, the pre-boot guide for Drivers, and the alert channel for Vault.

## Petra Setup tie-in

Petra Setup gets a "newcomer" profile that installs Doctor, Drivers, Rewind, Shield and Migrate by default, and a "creator" profile for Film, Photo, Mic, Burn and Doc Doc. Petra Setup runs the petra-checks crate at the end of setup to verify the machine, and points to Doctor for anything later.
