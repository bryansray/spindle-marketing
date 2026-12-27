---
title: "Features"
description: "What Spindle shows you: logs you can explore pull by pull, your characters, and your guild."
cta: true
---
## The log explorer

Every key and raid boss pull is stored. The Overview shows a whole key at a glance, and the strip along the top opens any pull of it.

{{< shot name="overview" alt="The Overview of a key: a strip of its 33 pulls, damage done, damage taken, and healing over time, then the group, damage done, and healing done by player." caption="A whole key on one page." >}}

**Breakdown** has the tables: damage done and taken, healing, casts, interrupts, threat, deaths, buffs, and debuffs, grouped by player and ability, for one pull or the whole key, with a graph over time. Most of the tables also work across several of your keys. In a key, each player's row shows their major cooldowns used across the key out of the uses they had time for, and you can compare two players side by side.

{{< shot name="breakdown" alt="The Breakdown of a boss pull: damage done over time by player, then each player's amount, share, DPS, and major cooldowns used across the key, such as Metamorphosis 11 of 12 and Avatar 0 of 29." caption="Damage done on the last boss, by player." >}}

**Timeline** puts the boss, Bloodlust, enemy casts, and each player's debuffs, cooldowns, health, and DPS on one clock. Click a death for its last seconds of damage and healing, and which defensives were ready.

{{< shot name="timeline" alt="The Timeline of a boss pull: the boss's health, Bloodlust, enemy casts, then three of the players, each with debuffs, defensives and cooldowns, health, and DPS. One player's death is marked, with two defensives ready and unused." caption="A boss pull, second by second." >}}

**Map** draws each player's path through the dungeon or boss fight, with deaths marked. Open a pull and play it back to see who was where.

## Raid nights

Raid boss pulls open in the same explorer. A night's page lists every try at each boss, and its Review shows how close each one got, who died first, and when the raid took the most damage.

{{< shot name="raid" alt="The Overview of a Heroic Sszorak kill with 18 players: length, group DPS, deaths, and average item level, then damage done, damage taken, and healing over the fight." caption="A Heroic kill, start to finish." >}}

## Your characters

Item level over time, each gear slot as last seen, and enchant and gem changes, all from your logs. With the optional Spindle addon, your bags, banks, and currencies too, visible only to you, and your Great Vault, which your guild also sees unless you turn that off. Your home page lists recent raid nights: the bosses you killed and your best pull on the one you're working on.

{{< shot name="gear" alt="A character's item level charted over their keys and raid bosses, up 23.0 since 27 September." caption="Item level, key by key." >}}

## Your guild

Spindle follows your guild. Its page shows raid progress boss by boss, from Blizzard and from members' uploaded logs, with each night's pulls and the best pull on the boss you're working on. It shows who plays what, by class and by raid or Mythic+, and the median item level of raiders and Mythic+ members, week by week. It lists the season's guild runs, where all five were members, and the roster, with item level, rating, and raid progress. Members also see each other's keystones this week, from those who use the Spindle addon and share them.

## What was ready when it mattered

Beside the numbers, Spindle shows whether a kick, a defensive, or a cooldown was available. A red flag means something went wrong **and** the player could have prevented it.

{{< shot name="review" alt="A key's Review: a grid of each player's findings pull by pull, then the first pattern to clean up, Lightning Bolt got through 33 of 82 times, with what it is, how to handle it, and each player's kicks taken of those they had ready." caption="Review, by pull: a key's findings gathered into patterns, worst first." >}}

## What it checks

- **Interrupts and stops.** Must-kick casts that finished while a player's interrupt was off cooldown, compared with how many they took. Crowd control that lands mid-cast counts as a stop. Pet interrupts count for their owner.
- **Major cooldowns.** How much of a pull a player's big cooldowns sat ready.
- **Group defensives.** Heavy group damage with defensives still available.
- **Tank-busters.** Boss hits on the tank with no mitigation.
- **Healer cooldowns.** Used when the group needed them, or held through the moment.
- **Deaths.** The cause, and whether a defensive was ready.
- **Avoidable damage.** Hits from mechanics that could have been dodged, by player and mechanic.
- **Gear checks.** Missing enchants, empty sockets, and low-rank gems.

## Your view and the group's

Between pulls, you see your own view. A key leader sees the whole party on one board. One player logging captures all five, and groupmates signed in to Spindle can open that player's session when it's shared with them.

{{< shot name="live-me" alt="The live view's Me tab for a key: 5 of 7 must-kick chances taken, cooldowns not tracked, no deaths, no avoidable hits, and 0 of 4 purges." caption="Your own view, updated as each pull ends." >}}

{{< shot name="group-board" alt="The live view's Group board: each of the five players' item level, interrupts, dispels, cooldowns and defensives used, deaths, avoidable damage, and DPS." caption="The group board, for the key leader." >}}

## Key score

A private score for each key, from 0 to 100, measured only against your own earlier keys. It shows your trend, what cost you the most points across your last few keys, and what to try next. Only you see it.

{{< shot name="key-score" alt="The Key score tab: 81 of 100 on the latest key, 16 above the player's average, on a rising trend." caption="Your score, key by key, against your own average." >}}

## Your debrief

After a key you played, Spindle can write you a short debrief: the pattern across the key, why it matters, what to do about it, and what went well. Only you see it. It's written by AI, and only some accounts have it for now.

## Coming next

- Gear advice: missed upgrades and where to upgrade next.
- More of the checks above on raid bosses.

<!-- Draft: keep "Coming next" in step with the roadmap (docs/PLAN.md in the analyzer repo). -->
