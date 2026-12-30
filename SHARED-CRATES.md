# Shared code

Code that more than one app needs is written once. This is the plan; "Lives in" says so where the code exists.

| Crate | What it does | Used by | Lives in |
|---|---|---|---|
| petra-checks | The rules: symptom, evidence, plain explanation, fix recipe. Setup runs them to verify a machine; Doctor runs them to diagnose one. | Petra Setup, Doctor, Vault's agent (headless checks) | Open question (petra-setup repo or its own) |
| restic engine | Driving restic as a separate program: init, backup, schedule, restore, restore tests. | Rewind, Vault | Rewind's repo until a second user needs it, then its own crate |
| SMART engine | smartctl/nvme-cli as separate programs, history, plain-English attribute wording, lifespan forecast. | Disk, Vault | **Exists:** `crates/drive-health` in phosphor-disk |
| device-trust | Who a device is: its key, six words to compare, the trusted list, TLS where both sides prove their key. | Share, Phosphor Help (pairing) | **Exists:** `crates/device-trust` in phosphor-share |
| redactor | Finds and scrubs hostnames, usernames, IPs, MACs, serials, emails, key-shaped strings. | Doctor, Shot, Migrate | Its own crate |
| bus | JSON-lines framing over the app socket, `--tool-schema` output. | Every app with a bus | Mic's repo (with the tokens) |
| propose/journal/undo | The approve-before-apply pattern and the journal format. | Every app that changes anything | Mic's repo |
| model client | Loopback llama-server or a running Phosphor; labelling of AI output. | Every app with model features | Mic's repo |
| tokens | Phosphor Modern colours and spacing. | Every app | Mic's repo |
| connection monitor | Which program opened which outbound connection. | Shield, Phosphor Network, Phosphor's network view | Open question |
| fuzzy matcher | Sound-alike, typo-tolerant search. | Fi, Notes | Fi's repo |

Rule: copy first, extract second. An app may start by copying code; once a second app needs it, it becomes a crate and both depend on it.
