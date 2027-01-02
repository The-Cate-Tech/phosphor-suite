# Security and privacy audits

What was looked for, what was found, and what was done about it. Newest first.

## 2027-01-02: a computer's own names removed from history, and the rule against them

**Found.** A check of all public repositories looked at every version of every file, at every commit and tag message, and at the name and address on every commit and tag. In Phosphor Local AI it found names that a network and an account had given one of our computers: in old versions of a test, which had been written from a pasted terminal line, and in the signatures of older tags, which git had signed with its own guess (the account at the computer). One tag each in Phosphor U and Phosphor Link was signed the same way. It found no keys or passwords.

**Done.** On 2027-01-02 the names in those old versions were replaced with made-up ones, and the 14 tags in Phosphor Local AI were signed again with the maintainer's name. 115 commits of Phosphor Local AI, and the tags that hold them, have new ids. In Phosphor U and Phosphor Link only that one tag's own id changed; no commit did. Release notes that named a commit id name the new one. One old branch of Phosphor Local AI, whose work is on main, was removed.

**Why.** A computer's names say where it is and how to reach it. Our rule is that published history isn't rewritten, because people rely on it. This is the second exception, made for privacy like the first, and written down here so that nobody has to wonder why ids changed.

**The rule from now on (Dennis Godowsky, 2027-01-01).** No computer's own name in any repository: no host name, tailnet name or address, account name or home folder of a real machine, in a file, a test, a picture, a commit message, or the name and address a commit or a tag is signed with. Files use made-up names, and a test in the repository fails on others (`tests/test_no_local_names.py` in Phosphor Local AI is the model for the other apps). A release script refuses to make a tag that git would sign with a guessed name. Packages are built with `_buildhost localhost`. On the maintainer's computers git is told never to guess a name.

**Checked before publishing.** No such name is left in any version, message or signature of any branch or tag. The commits, their authors, dates and titles are the same. Only files that held a name differ, and only in old versions; the newest version of every file is identical. Every tag says what it said and carries the date it had. The releases are as they were.

**What this can't do.** Copies made earlier still have the old history, and GitHub can keep old commits reachable for a while.

**If you have a clone** of Phosphor Local AI from before 2027-01-02, clone it again. Don't push from the old one.

The check was done with AI assistance (Claude, by Anthropic). Dennis Godowsky decided on the rule and on the rewrite.

## 2027-01-01: one name removed from history

**Found.** An audit of all repositories looked for secrets and personal details in the files, the pictures and the whole git history. It found no keys or passwords. In old commits of three repositories it found one person's first name: Phosphor Vault, Phosphor Film and Phosphor U. The current files no longer had it.

**Done.** On 2027-01-01 the name was replaced in the history of those three repositories. Commits from that point on, and the branches and tags that hold them, have new ids.

**Why.** A person who didn't choose to be in a public repository shouldn't be in one. Our rule is that published history isn't rewritten, because people rely on it. This is an exception to that rule, made for privacy. It is written down here so that nobody has to wonder why the ids changed.

**Checked before publishing.** The name is gone from every version, commit message and tag. The number of commits, their authors, dates and titles are the same. Signatures on the rewritten commits are gone, because a signature is only valid for the original. Only the files that held the name differ, and only in old versions. The newest version of every file is identical.

**What this can't do.** Copies made earlier still have the old history, and GitHub can keep old commits reachable for a while.

**If you have a clone** of one of the three, clone it again. Don't push from the old one.

The audit was done with AI assistance (Claude, by Anthropic). Dennis Godowsky decided on the rewrite.
