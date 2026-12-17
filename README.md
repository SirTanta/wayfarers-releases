# Wayfarers

**Coming soon. Nothing is released yet, and there is no download.**

Wayfarers is an unofficial add-on for [XI Forever Offline](https://github.com/SirTanta/gambits-revamped-releases#readme) that turns the bot players of your server into **Player NPCs**: characters that look for parties, join yours, follow your orders and act like other adventurers, instead of standing around waiting for you. It takes your Squad mates from one squad to full parties and alliances.

It is made by one person, it is not part of XI Forever, and it is a test project. This page says plainly what is built, what is only a design, and what still has to be tested in the game.

[All releases](https://github.com/SirTanta/wayfarers-releases/releases) (none yet) | Sister project: [Gambits Revamped](https://github.com/SirTanta/gambits-revamped-releases) (released) | [Progress reports](#progress-reports)

## Contents

- [What it is about](#what-it-is-about)
- [Screens (design mockups)](#screens-design-mockups)
- [Features, and where each one stands](#features-and-where-each-one-stands)
- [What has to be tested in the game](#what-has-to-be-tested-in-the-game)
- [How releases will work](#how-releases-will-work)
- [Progress reports](#progress-reports)
- [Support the project](#support-the-project)

## What it is about

On a stock server the bot players mostly wander and wait. Wayfarers gives them a life that fits a real server:

- You can **find a party** from a list, the way the FFXIV Party Finder works: filter by level, job and role, invite a Player NPC, or ask one for help.
- Player NPCs **form parties on their own** and join yours, and they can leave when their session ends. You get a warning first, and a replacement joins only after you accept.
- You can **run a whole party or alliance** from one place: follow, stay, attack my target, stop, and go to a waymark.
- Player NPCs **behave like players**: they gear for their job and level by classic FFXI logic, know how to fight a mob or a zone, and keep a plausible day.
- It is **its own add-on**. Nothing in it needs Gambits Revamped, and nothing runs until you turn it on. Turned off, the bots go back to stock behaviour at once.

## Screens (design mockups)

These are **design mockups made with sample data**, not screenshots of the game. They show what each screen is meant to look like. Names, jobs, zones and times in them are made up. Each one is tagged **built** (the code exists) or **design** (not built yet). None of it has been seen in the game yet.

| Main window | Party Finder |
|---|---|
| ![Main window: the You pill, the portrait strip, the sections and the roster](docs/img/mockup-main-window.webp) | ![Party Finder: Familiar Faces pinned, near your level, Invite and Ask](docs/img/mockup-party-finder.webp) |

| Your listing (Recruitment Criteria) | Forming Parties |
|---|---|
| ![Your listing: activity, roles, level range and Level Sync](docs/img/mockup-recruitment-criteria.webp) | ![Self-forming groups with role chips, forming, ready and full](docs/img/mockup-forming-parties.webp) |

| Adventurer Plate | Alliance Ask |
|---|---|
| ![Adventurer Plate: activities, usual hours, gear, stars per skill, fame](docs/img/mockup-adventurer-plate.webp) | ![Alliance Ask: All, Party 1, 2 or 3, or a role; Follow, Stay, Attack my target, Stop, Release, Go to mark](docs/img/mockup-alliance-ask.webp) |

| Waymarks | Replacement handoff |
|---|---|
| ![Waymarks window and the marks drawn in the world](docs/img/mockup-waymarks.webp) | ![A toast offering a replacement, with Accept and Decline](docs/img/mockup-handoff.webp) |

| Floating button |
|---|
| ![The floating Wayfarers button and its right-click menu](docs/img/mockup-floating-button.webp) |

## Features, and where each one stands

**Built** means the code is written, sits on an open branch, and has been run only on a fake game host and fake server in tests. It is **not merged, and not played in the game.** **Design** means a plan with no code yet. Nothing here is released.

| Area | What it does | Where it stands |
|---|---|---|
| **Main window** | One window with a portrait strip, a section list and a roster of the Player NPCs near you. A floating Wayfarers button. | Built |
| **Order layer** | One command line behind every button: who (all, party 1 to 3, a role or a name) and what (follow, stay, attack, stop, release, go to a mark). Only Player NPCs move, never a human and never a Squad mate. Newest direct order wins. | Built |
| **Waymarks** | Eight marks (A B C D and 1 to 4) in FFXIV colours, a window with presets per zone, marks drawn in the world only you see, and Player NPCs that hold a mark and fight from it. | Built |
| **Party Finder** | A list near your level (default plus or minus 5), closest first, with filters, search, Invite and Ask. | Built |
| **Your listing** | Recruitment Criteria: activity, roles, level range, Level Sync, with a preview. | Built |
| **Forming Parties** | A board of groups that form on their own, with role chips, "why" and Join. A planner that forms parties for hunting, from level 1 to 99. | Built |
| **Camping parties** | Parties camping a spot now, and stand-in camps that leave notorious monsters alone. | Built |
| **Alliance Ask** | Orders for a whole alliance, by party or by role. | Built (the Ask window and orders) |
| **Level Sync** | Consent and session length for synced parties, with a 30 level drop, a 50 percent accept and a 4 hour cap. | Built |
| **Party handoffs** | A Player NPC can leave when her session ends, with a warning, and a replacement joins only after you accept. | Built |
| **Familiar Faces and bonds** | Players you party with often are pinned with their real availability. | Built |
| **Adventurer Plate** | A card per Player NPC: job and level, what she is doing against where she is usually found, worn gear, stars per skill, fame. | Built |
| **Progression** | Skill, rust (skills fade when unused), stars and fame. | Built |
| **Target rules** | Who may pull, who may engage, for party fights. | Built |
| **World clock and day plans** | Player NPCs follow Vana'diel time and keep a plausible day. | Built |
| **Merit parties and endgame planning** | Merit parties and BCNM and KSNM planning, behind a switch that is off by default. | Built |
| **Gear by classic FFXI logic** | Player NPCs gear for their job and level automatically, with no menus. | Design |
| **Mob and zone knowledge** | Know what to do against a mob or in a zone, from community knowledge such as mobs you cannot stand behind. | Design |
| **City life** | Some Player NPCs go about their business in town, with a cap per activity so the server stays light. | Idea |
| **Fixes owed to the bots** | Player NPCs in starter gear at the wrong levels, and scripted say chat that reads as dumb. | Planned |

The Party Finder and Waymarks are designed after the FFXIV versions of those windows, with our own look.

## What has to be tested in the game

Nothing here has been played in the game yet. A first test build has to answer these, in this order:

1. **Install and undo.** It installs without touching XI Forever's own files by hand, and Restore puts everything back byte for byte.
2. **Off means off.** Installed but not turned on, it sends nothing and touches no bot. Turned off, every bot is back to stock at once.
3. **Roster and Party Finder.** The list matches the bots actually near you. Invite and Ask do what they say.
4. **Orders.** Follow, Stay, Attack my target and Stop work for one Player NPC, for a party, and for a whole alliance.
5. **Waymarks.** A mark places where you stand or on your target, shows in the world, and a party holds and fights from it.
6. **Parties and handoffs.** Parties form, join and leave as designed, and a replacement arrives only after you accept.
7. **Level Sync and progression.** Sessions end when they should, and skills, rust and fame change as designed.
8. **Load.** The server stays smooth with many Player NPCs out at once. This is the biggest open question.
9. **With the rest of the game.** It works with XI Forever v0.4.30, with Alliances, and alongside Gambits Revamped without clashing over the same files.

## How releases will work

The first Wayfarers release will be a **test build**, published the way Gambits Revamped is: a full installer and a patch where it makes sense, a published SHA-256 for every file, a Restore that puts your files back, and release notes that say plainly what was played in the game and what was only tested. It will only name the XI Forever versions it has been checked against, and it will refuse other versions rather than guess.

A first-install package, the manuals and a wiki will appear here when there is something to download.

## Progress reports

Newest first. I will add an entry each time something real changes.

### 2026-12-17: the design is built, the release path is not

- **Code written:** the order layer, waymarks, the Party Finder and its listing, forming and camping parties, Level Sync, handoffs, Familiar Faces, the Adventurer Plate, progression, target rules, the world clock and the endgame planner. All of it is on open branches and tested on a fake game only.
- **Not done:** none of it is merged, none of it has been installed in a current game, and no installer or restore for it has been built.
- **Next:** merge the branches in order, build the installer and the restore with the same checks Gambits Revamped uses, check it against XI Forever v0.4.30, then the first test in the game.
- **No date yet.** The first build will be called a test build and will list what has and has not been played.

## Support the project

Wayfarers is free and unofficial, and it is a lot of work by one person. If it makes your game better and you want to say thanks, you can send a tip. It's never required.

It also helps with my hot chocolate habit, which my wife keeps tempering. Tips help the cause.

[Send a tip](https://www.paypal.com/biz/profile/JTanta)
