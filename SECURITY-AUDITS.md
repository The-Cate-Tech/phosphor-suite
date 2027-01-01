# Security and privacy audits

What was looked for, what was found, and what was done about it. Newest first.

## 2027-01-01: one name removed from history

**Found.** An audit of all repositories looked for secrets and personal details in the files, the pictures and the whole git history. It found no keys or passwords. In old commits of three repositories it found one person's first name: Phosphor Vault, Phosphor Film and Phosphor U. The current files no longer had it.

**Done.** On 2027-01-01 the name was replaced in the history of those three repositories. Commits from that point on, and the branches and tags that hold them, have new ids.

**Why.** A person who didn't choose to be in a public repository shouldn't be in one. Our rule is that published history isn't rewritten, because people rely on it. This is an exception to that rule, made for privacy. It is written down here so that nobody has to wonder why the ids changed.

**Checked before publishing.** The name is gone from every version, commit message and tag. The number of commits, their authors, dates and titles are the same. Signatures on the rewritten commits are gone, because a signature is only valid for the original. Only the files that held the name differ, and only in old versions. The newest version of every file is identical.

**What this can't do.** Copies made earlier still have the old history, and GitHub can keep old commits reachable for a while.

**If you have a clone** of one of the three, clone it again. Don't push from the old one.

The audit was done with AI assistance (Claude, by Anthropic). Dennis Godowsky decided on the rewrite.
