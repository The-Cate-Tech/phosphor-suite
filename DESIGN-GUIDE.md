# Phosphor Modern: Design and Suite Rules

Every Phosphor app follows this guide. If an app's docs and this guide disagree, this guide wins, unless Dennis says otherwise.

## The look

- Phosphor Modern: a modern dark theme. Near-black surfaces, thin white accent lines, phosphor-green lettering and highlights. Flat, clean, no gloss, no skeuomorphic textures.
- The CRT look lives only inside Phosphor itself (CH screens). No other app uses scanlines, bloom or curved glass.
- Colours and spacing: copy the token file from Phosphor Mic. Never invent new hex values in an app. If a new token is needed, add it to Mic's tokens first, then copy it.
- Font: Inter (OFL), bundled. Monospace where needed: the one Pt uses.
- Green is for meaning: active state, results, the thing you're looking at. Don't use it for decoration. White lines are for structure. Red only for real danger (delete, data loss, security).

## Icons

Letter-code icons (Pm, Ph, Pd, PF) are being retired. Each new icon is:

1. One real-world object drawn as a black, modern version of itself, with white accent lines showing the edges and details.
2. One word in phosphor green, centred on the object, in Inter Bold. The word is the app's short name.
3. At most 7 characters. It must stay readable at 48 px. At 16 and 24 px it may drop the word and show only the object.
4. A unique silhouette. Check the table below before picking an object.

Build the icon with a script (`tools/make-icon.py`) that writes the SVG and every PNG size. Install it into hicolor, and bake it into the AppImage (.DirIcon plus the desktop file).

### Taken objects and words

| App | Object | Word |
|---|---|---|
| Fi | file with a sheet sliding out | Fi |
| Doc Doc | dark sheet with white ruled lines | Pd |
| Film | clapperboard and two searchlight beams | PF |
| Date | calendar | Date |
| Calculator | calculator with + × − ÷ | P-Calc |
| Mic, Photo, Pt, Burn | see their repos | Pm, Ph, Pt, — |
| Doctor | PC tower front with a white heartbeat line | Doctor |
| Drivers | graphics card, white fins and fan rings | Drivers |
| Rewind | cassette tape, white reels and window | Rewind |
| Vault | NAS enclosure front, white drive-bay lines and status light | Vault |
| Migrate | moving box, white tape lines and an arrow | Migrate |
| Shield | shield, white rim | Shield |
| Convert | two arrows chasing each other's tails around a small file shape | Convert |
| Scan | flatbed printer, white lid seam and paper tray | Scan |
| Read | document page with a folded corner, white text and signature lines | PDF-Sign (8 characters, a chosen exception) |
| Shot | monitor, white crop-corner brackets | Shot |
| Disk | 2.5" SSD, white label outline and health bar | Disk |
| Share | paper plane, white fold lines | Share |
| Notes | spiral notepad, white rings and a tick box | Notes |
| Show | projector screen on a tripod, white frame | Show |
| Network | Ethernet cable silhouette | P-network |

Open question: should the older letter icons (Pm, Ph, Pd, PF, Pt) move to words in their next point releases?

## Suite rules (all apps)

- Licence: GPL-3.0-or-later. Copyright Dennis Walter Godowsky personally. Names and icons under TRADEMARKS.md (forks rename).
- Docs in every repo: see [REPO-TEMPLATE.md](REPO-TEMPLATE.md).
- IDs: repo The-Cate-Tech/phosphor-<name>, app ID io.github.the_cate_tech.Phosphor<Name>, command `phosphor-<name>`. Check that the command doesn't clash with a shell builtin or a common package.
- Zero telemetry and no crash reporters. No network code unless a feature needs it. Any network feature is off by default and shows a plain notice first saying what it sends and where.
- Offline proof: CI runs `--selftest` and the main flows under `unshare -rn` (no network), so "zero telemetry" is tested, not just claimed.
- GPL-2.0-only tools (e.g. nvme-cli) are called as separate programs, never linked.
- Never run the GUI as root. Privileged steps go through a small helper with narrow polkit actions, one action per job.
- Packages: AppImage, RPM (el10, built with `rpmbuild -ta` on clean Rocky; the reference build), .deb (Debian stable), an Arch PKGBUILD (AUR-ready), Flatpak, source plus vendored tarballs, SHA256SUMS. RHEL/Rocky 10+ is the main target and must work first and best. The Flatpak is kept Flathub-shaped but not submitted until the suite is ready. If an app needs host access that makes the sandbox meaningless, its docs say so plainly.
- Testing: clean containers on Rocky 10.3, Fedora, Arch and Debian. Then on Petra for real.
- Delivery: a git bundle plus artifacts in ~/Documents/phosphor-<name>-<version>/. Dennis pushes from his own terminal.

## Stack

- Rust + GTK4/libadwaita (GTK 4.14 / adw 1.5 floor) for system tools and anything that talks to D-Bus, drives or devices. This is the default for new apps.
- Python + PySide6 only where an app shares Doc Doc's LibreOfficeKit engine (Show) or Phosphor's existing Qt code.
- Headless parts (Vault's agent, Doctor's CLI) are plain Rust binaries with no GUI dependency.

## Phosphor and local models (all apps)

- The bus: JSON lines over `$XDG_RUNTIME_DIR/phosphor-<name>.sock`, mode 0600, off by default. `--tool-schema` prints OpenAI-style function definitions, so Phosphor (or any local model runner) can discover the tools.
- Propose, preview, apply, journal, undo. Phosphor and models only propose. A person approves in a preview. Every applied plan is journaled and undoable where the job allows it. There is no "auto-apply" switch.
- Fences: each app declares what Phosphor may touch, and enforces that inside the app after resolving symlinks.
- Facts come from code, words come from the model. A deterministic engine computes numbers, reads logs, runs checks and does conversions. The model explains, names, summarises and drafts.
- Models are user-loaded GGUFs and never bundled. The transport is a loopback llama-server or a running Phosphor. Both are off by default.
- AI output is always labelled as AI output in the UI.
- Warnings before a model may use an app (Dennis, 2026-12-30). Before the link is switched on, and at every request that does something: models can make mistakes, here is exactly what it asks for, look before you agree. Point to Local AI's how-to page, CH7 MANUAL. "No" is what Enter, Escape and closing mean. Why: a model can misread, or be led on by something it read, and some things can't be undone. Phosphor Share is the example.
- Every app ships a guide (Dennis, 2026-12-30): `/usr/share/phosphor/guides/<app>.md`, named by `guide` in its tools file. `##` a section, `###` a question that names the app, then an answer that stands alone. Why: a model that looks things up is right the day an app changes. It changes with the app, in the same push.
- Every app works fully without a model. A model makes an app nicer; it never decides whether the app works.
