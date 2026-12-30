# Phosphor Suite Roadmap: Everyday Tools

Goal: turn Phosphor from a set of creator apps into a full everyday suite, so newcomers who struggle with Linux stay. Each planned app has its own repo whose docs hold its end goal, scope, decisions and open questions. Every app follows [DESIGN-GUIDE.md](DESIGN-GUIDE.md).

## How to start any app

Answer the app's OPEN-QUESTIONS.md first and move each answer into its DECISIONS.md. Then build v0.1 from its ROADMAP.md and docs/HANDOFF.md.

## The new apps

Newcomer rescue:
- Doctor: "something's wrong" explained in plain English, with the fix shown before it runs. Works at a TTY with no graphics.
- Drivers: NVIDIA, Secure Boot and Wi-Fi drivers as a wizard, with a safe-graphics fallback.
- Rewind: rollback before updates, plus encrypted backups to a drive or the NAS.
- Vault: the NAS app. A Rocky NAS without an appliance OS: SELinux-correct shares, drive/RAID health over time, proven backups, a 3-2-1 view, Proton Drive off-site.
- Migrate: bring a Windows drive's life over.
- Shield: an honest security and privacy checklist, plus "who phoned home".

Everyday utilities:
- Convert: any file to any format, offline. (0.1.0 released)
- Scan: scanner and printer setup, scanning to searchable PDF, auto-filing.
- Read: a PDF reader that fills forms, signs and annotates. (0.1.0 built)
- Shot: screenshots and recordings that redact themselves.
- Disk: drive health in plain English, a space map and safe cleanup.
- Share: device-to-device transfer over the LAN, compatible with LocalSend. Tailscale devices by themselves come later. (0.1.0 built)
- Notes: Markdown notes with voice capture and "ask my notes".
- Show: a presentation maker.

## Suggested build order

1. Doctor: reuses Phosphor's model work, shares petra-checks with Petra Setup, and turns Petra into "Linux for people who'd otherwise quit".
2. Drivers and Rewind: the other two reasons newcomers leave. Vault follows Rewind, because it reuses Rewind's restic engine.
3. Scan (Convert and Read are already built): the most common daily asks.
4. Shield, Disk, Shot, Share, Notes.
5. Migrate (needs Petra Setup integration).
6. Show (biggest app; it shares Doc Doc's engine, so it's easier once Doc Doc is mature).

This order is a suggestion. Dennis decides.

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
