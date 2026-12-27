---
title: "What Spindle reads"
description: "Exactly what the Spindle app reads on your PC, and what it never touches."
---

## What the app reads

| What | Why | Uploaded? |
|---|---|---|
| Your combat log (`WoWCombatLog*.txt`) and archived copies of it | The analysis | Yes, as you play; older logs only when you pick them |
| The names, sizes, and dates of older combat logs, in your logs folder, its `Spindle archive` folder, and the archive folders Raider.IO and Warcraft Logs keep there | To list them if you want to upload older logs | No |
| Whether the Spindle addon is installed, and its version | To offer it, and keep it updated once you've agreed | No |
| With the setup check on (it's off unless you turn it on): the game build, the advanced-logging setting, whether the Spindle addon and other logging addons are installed and enabled, and the date each character was last played | To tell you if logging is set up right | No |
| The Spindle addon's own saved data: your characters' gear, bags, banks, Great Vault, currencies, keystones, this week's runs, and the loot you and your group received | Your character pages and loot | Yes. Installing the addon through Spindle turns this on; you can turn it off in Settings |

## What it never does

- Read game memory, or interact with the running game in any way.
- Upload your account name or BattleTag.
- Write to your game folder, except to install the Spindle addon when you agree to, and keep it updated after that. If you remove the addon, Spindle won't reinstall it. The one other exception is **Tidy up old combat logs**, off unless you turn it on: it compresses logs it has uploaded into a `Spindle archive` folder and removes the originals from `Logs`, so upload to Warcraft Logs first.

## Who sees your keys

Keys and raids uploaded as you play start visible to anyone signed in to Spindle. Older logs you upload later start as Party: only you and the players in each key or pull. You can change any session to Public, Party, or Private (only you).

Your bags, banks, and currencies are only ever visible to you. Your keystone and Great Vault this week are visible to your guild's members too, unless you turn that off in Settings. Loot is visible to the players of the key or boss fight it came from.

<!-- Draft: keep this page exactly in step with docs/TRAY.md ("Game files") and the hard constraints in the analyzer repo's CLAUDE.md. -->
