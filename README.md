# Wayfarers

**Meet the other adventurers of your world, and ask them along.**

For XI Forever Offline **v0.5.10**. It also installs on v0.5.0 and v0.5.7. Please stay on v0.5.10 for now: on a later version Setup changes nothing and says so.

A free, unofficial add-on of TantaSuite. Version 0.2.0, a preview.

> **This is a preview.**

**What was tested.** I have played TantaSuite 0.2.0 and fought with it in my game. 2,042 automatic tests pass. On a test server with v0.5.10 (with the build just before this one, whose server files are the same): PNPCs who live their lives, level sync, and five PNPCs who are back after logging in again. Nothing of this version was tested on v0.5.0 or v0.5.7.

![The Party Finder with the nearest level first](docs/media/wayfarers-finder.gif)

*A drawing with made-up names, not a picture from the game.*

## What it is

Your world has PNPCs: player-like characters with lives of their own, made by the XI Forever team. Wayfarers is one tab in the TantaSuite window that helps you find them, ask them along and give them orders. They can say no, and they tell you why. When you part, they go back to what they were doing.

## In the game

![The Party page when no PNPC is in the area.](docs/img/wayfarers-party.webp)

*The Party page when no PNPC is in the area.*

![The Party Finder, listing PNPCs by role, level and area.](docs/img/wayfarers-finder.webp)

*The Party Finder, listing PNPCs by role, level and area.*

![Forming Parties: the roles you want, and the parties in the world with what they still need.](docs/img/wayfarers-forming.webp)

*Forming Parties: the roles you want, and the parties in the world with what they still need.*

![The Alliance page: choose what you want them for before you fill it.](docs/img/wayfarers-alliance.webp)

*The Alliance page: choose what you want them for before you fill it.*

![Waymarks: eight marks, and how far from a mark they fight.](docs/img/wayfarers-waymarks.webp)

*Waymarks: eight marks, and how far from a mark they fight.*

![Some of the switches in Wayfarers Settings.](docs/img/wayfarers-settings.webp)

*Some of the switches in Wayfarers Settings.*

## TantaSuite, all in one, and every add-on

**[Download TantaSuite, all in one](https://github.com/SirTanta/tantasuite-releases/releases).** One file with all six add-ons, and you choose which ones you install. Its page: [TantaSuite](https://github.com/SirTanta/tantasuite-releases). Help for all of it: [the wiki](https://github.com/SirTanta/tantasuite-releases/wiki).

| Add-on | What it is for | Its page | In the wiki |
|---|---|---|---|
| **GambitsRevamped** | Tell each mate what to do and when. Gear sets are in here too | [page](https://github.com/SirTanta/gambits-revamped-releases) | [help](https://github.com/SirTanta/tantasuite-releases/wiki/Gambits-Revamped) |
| **SquadsRevamped** | Call, dismiss, recall, and saved squads | [page](https://github.com/SirTanta/squads-revamped-releases) | [help](https://github.com/SirTanta/tantasuite-releases/wiki/Squads-Revamped) |
| **CampRevamped** | Pick a spot. Your mates hold it, pull, fight and rest | [page](https://github.com/SirTanta/camp-revamped-releases) | [help](https://github.com/SirTanta/tantasuite-releases/wiki/Camp-Revamped) |
| **Wayfarers (preview)** | Meet the other adventurers of your world and ask them along | [page](https://github.com/SirTanta/wayfarers-releases) | [help](https://github.com/SirTanta/tantasuite-releases/wiki/Wayfarers) |
| **Tactician** | What a monster is weak to, and lines to match | [page](https://github.com/SirTanta/tantatac-releases) | [help](https://github.com/SirTanta/tantasuite-releases/wiki/Tactician) |
| **AP XI Radar** | Nearby monsters, hunts, timers and spawn alerts | [page](https://github.com/SirTanta/tantasuite-releases/wiki/AP-XI-Radar) | [help](https://github.com/SirTanta/tantasuite-releases/wiki/AP-XI-Radar) |

## Where it comes from

The player NPCs, with their lives, their parties and their talk, are the work of the **XI Forever Offline** team. Wayfarers is only a door to them: a party finder, asking them along, and filling an alliance. Without that team there would be nobody to meet.

Parts of its code come from theirs, and I changed them: from XI Forever Offline's alliance, invitation and camp code, from its party orders, and from the way its own windows talk to the server. The way settings are written to a file comes from **GambitsV2** by **[wildcabbagepatch](https://github.com/wildcabbagepatch)**. XI Forever's server stands on **[Phoenix](https://github.com/phoenixffxi/Phoenix)**, and Phoenix on **[LandSandBoat](https://github.com/LandSandBoat/server)**. **Ashita**, by atom0s and the Ashita team, runs the add-ons. The code I took is GPL-3.0, and so is Wayfarers. Thank you to all of them.

The tab, the search, the gathering and the changes are mine, and so are the faults in them. The XI Forever team did not make Wayfarers and does not support it: please bring problems with it to me, not to them. Files and what was changed: [LICENSE-AND-CREDITS.md](LICENSE-AND-CREDITS.md).

It is part of [TantaSuite, all in one](https://github.com/SirTanta/tantasuite-releases).

## Why

I play XI Forever Offline myself and just wanted to do my own thing and have the freedom and flexibility to do it: meet the other adventurers of my world, ask them along, and fill a party or an alliance with them.

## What it does

- **Party:** who is in your party and near you, with orders: Follow, Stay, Attack, Stop attack.
- **Party Finder:** PNPCs of the whole world by job, role, level, area or name, the nearest level first.
- **Alliance:** ask a whole PNPC party in, or say what you want an alliance for, see who would be asked, and fill it up to 18. This works only while XI Forever's own alliance switch is off, as it ships.
- **Settings:** one page holds every switch. Every new switch is off until you press it.
- **PNPCs live their lives:** where no player is, the server keeps them hunting, crafting, travelling and forming parties.
- **Ask to join:** ask a PNPC in any area; it answers by tell and comes to you, or says no.
- **Mute** a PNPC you do not want to see.
- **Stop attack** holds, also while you fight on.
- PNPCs replace the clothes they started in, with their own gil.
- **Everywhere:** everybody who is online, their parties, and the parties that are forming.
- **Forming Parties:** say which roles you need, and PNPCs who fit join you by themselves.
- **Join a Party:** go to a PNPC party at its camp and ask to join it.
- **Waymarks** and **Orders**: eight places for your PNPCs, 30 slots to keep them, and small windows for while you fight.
- **Target rules:** what the PNPCs with you fight, what they leave alone, and who pulls. Off at first.
- **The page of one PNPC:** how it fights, what it wears, its skills, and who you want to remember.

New here? Start with [Your first time](https://github.com/SirTanta/wayfarers-releases/wiki/First-time). Every window and button is explained in the [wiki](https://github.com/SirTanta/wayfarers-releases/wiki).

## Coming soon

Planned, and not in this version yet. I promise no dates.

- **Relationships:** PNPCs you travel with get to know you. Your standing with each one grows as you fight, level and get through trouble together.
- **Bonds:** a page that shows who you have grown close to.
- **A better look** for the windows.

## What you need

- XI Forever Offline v0.5.10 (also installs on v0.5.0 and v0.5.7), the game and the server of the same version, on Windows. The setup does not install on a later version.
- [TantaSuite 0.2.0](https://github.com/SirTanta/tantasuite-releases/releases). Wayfarers is a tab in its window and does not run without it.

## Install

Download TantaSuite from its [release page](https://github.com/SirTanta/tantasuite-releases/releases). There is no separate file for Wayfarers here.

1. Close the game. Press **STOP** in the launcher and close the launcher.
2. Unpack the whole TantaSuite ZIP. Inside your XI Forever Offline folder is easiest. Any other place works too.
3. Start **TantaSuite Setup.bat**. Switch **Wayfarers** to **ON** and press **Install selected**.
4. In the launcher open **OPTIONS**, **Addons** and check that **TantaSuite_Core** and **TantaSuite_Wayfarers** are ticked. Press **Refresh** if the launcher was open.
5. Start the game. Press the small **TantaSuite** button, or type `/suite`.

Keep the unpacked folder. The Rollback button is in its setup.

If you have the separate, older Wayfarers, run its own Uninstall first and restart the game server. Use one of the two, not both.

## Take it back

- **In the game:** open **+ Add-ons** and press **Unload**, or type `/suite safe` for every add-on at once. Your orders, waymarks and target rules are taken back, and the PNPC parties in your alliance go their own way. PNPCs in your own party stay in it.
- **The last change of the setup:** start the setup, open **More actions** and choose **Rollback**.
- **All changes of the setup:** press **Back to how it was before TantaSuite**.
- **When the setup refuses one of these:** that can happen after an update of XI Forever, or when a saved copy is damaged. **Remove everything** takes TantaSuite out then. More: [Rollback and remove](https://github.com/SirTanta/tantasuite-releases/wiki/Rollback-and-remove).

## Known limits

- After you unload Wayfarers, a part of it can keep running for about two minutes.
- Most PNPCs join only within 10 levels of yours. XI Forever starts its PNPCs at level 1 and they level up as they play, so at a high level there may be nobody near you.
- Beyond 12 PNPCs in an alliance, some may stand still.
- The job filter of Wayfarers does not show Dancer, Scholar, Geomancer and Rune Fencer yet.
- PNPCs cannot stay with you in Dynamis. XI Forever sends out everybody without an hourglass of the run.
- Marks shown in the game world may stand in the wrong place. This was never checked in the game.
- A PNPC that has just left another party can be refused by the game. The last line then says that one could not join.
- PNPC parties wait until the treasure pool is empty before they leave your alliance.
- Trusts cannot be in an alliance, and on v0.5.0 Classic mates cannot either. Send them home first. New mates are fine.
- On v0.5.7 a resting percentage you set in XI Forever goes before **When it rests** on the page of a PNPC.
- On v0.5.0 the pet of a PNPC fights on after **Stop attack**, also with XI Forever's own "stop". On v0.5.7 it comes back.
- Nobody has tried yet how it goes when you log out and in again with PNPCs in your party. On v0.5.7 XI Forever brings those of your own party back by itself.
- There is no Invite or Dismiss button. See [how PNPCs join you](https://github.com/SirTanta/wayfarers-releases/wiki/How-PNPCs-join-you).

## Report a problem

Found a problem? Open an issue: https://github.com/SirTanta/tantasuite-releases/issues

Say that it is about Wayfarers, which version of TantaSuite you have, what you did and what happened. If there is one, add the file `Ashita\config\addons\TantaSuite\errors.log`. Look through it first: it can have names of characters in it. Never post a key or a password.

## How each release is checked

1. Offline tests.
2. Planted faults that the tests must catch.
3. Install, update and rollback rehearsals.
4. A full server test on a test world.
5. Side-by-side tests with all add-ons together.
6. An independent review.
7. Then play testing in the game.

What this version has really passed is on the page [Known issues](https://github.com/SirTanta/tantasuite-releases/wiki/Known-issues).

## One person

My goal is fewer, more careful updates that don't break your game, so you rarely need Rollback. It's there if you do.

TantaSuite is a one-person project. That's why updates come only on the 1st and 15th of each month. A fix for a crash may come in between.

## Credit and licence

I am SirTanta and I make this on my own. It is not made or supported by the XI Forever team or by Square Enix. Please do not send problems with it to them.

Free software under the GPL-3.0. Final Fantasy XI belongs to Square Enix. This is an unofficial fan project. The credits, file by file, are in [LICENSE-AND-CREDITS.md](LICENSE-AND-CREDITS.md).

The source code of this release is on the wiki page [Source code](https://github.com/SirTanta/tantasuite-releases/wiki/Source-code). It is under the GPL-3.0, like the release itself.
