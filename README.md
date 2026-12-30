# Super Mario RPG: Visible Hidden Treasures

By RetchERezzed

> IPS patch for Super Mario RPG that makes normally invisible hidden treasure chests visible

**[Download the latest version](https://github.com/RetchERez/smrpg-visible-hidden-treasures/releases/latest)**

Version 1.2

<p align="center">
<img src="images/screenshot-1.png" alt="Super Mario RPG: Visible Hidden Treasures" width="70%">
</p>

## Overview

Makes normally invisible hidden treasure chests visible before they are hit

## Version History

v1.2

* All 39 hidden treasures are now visible; v1.0 and v1.1 showed 21 of them
* The 18 added chests are in Forest Maze, Booster Pass, Booster Tower, Sunken Ship, Monstro Town, Bean Valley and Smithy Factory
* They open on the first hit, like the other 21
* Works on existing save files, including saves made with v1.1; chests already collected stay collected
* Still no change to game code or to the room object data; only room scripts are changed

v1.1

* Fixed the softlock in the Mushroom Kingdom vault: the three tutorial chests open again
* Fixed the cause behind it: v1.0 changed a script command the whole game uses, so other scripted chests and story scripts could also go wrong
* Fixed the Signal Ring staying silent
* The patch no longer changes game code; it changes one byte in each of 25 room scripts
* Anyone using v1.0 should replace it with a later version

v1.0

* First release

## What Is Covered

* All 39 hidden treasures are visible
* A visible hidden chest opens on the first hit; in the original the first hit only reveals it

## Visible

* Mushroom Kingdom: castle main hall; item shop basement (2)
* Bandit's Way: 1
* Rose Town: item shop; treasure house upstairs
* Forest Maze: 6 (new in v1.2)
* Pipe Vault: 2
* Yo'ster Isle: 1
* Booster Pass: 2 (new in v1.2)
* Booster Tower: 4 (new in v1.2)
* Marrymore: inn
* Sunken Ship: 1 (new in v1.2)
* Land's End: 3; underground path to Kero Sewers
* Belome Temple: 2
* Monstro Town: 1 (new in v1.2)
* Bean Valley: 3 (new in v1.2)
* Nimbus Land: item shop; castle (4)
* Smithy Factory: 1 (new in v1.2)

## Notes On The 18 Added Chests

* In the original these chests are not shown until their empty spot is bumped; v1.2 runs the game's own "show the chest" steps when the room loads
* 17 of them sit still, where the original chest bobs up and down once it has been revealed
* The sound the original plays when a spot is bumped is not played, since nothing has to be found
* Sunken Ship (mirror room): the hidden stepping block is visible from the start too, since the chest is reached from it; chest and block are in the same state as in the original after the block has been found

## This Does Not Affect

* Chest locations
* Chest rewards
* Chest collection flags or save behavior
* Super Jump
* Ultra Jump

## Testing

* Tested in Mesen on the clean USA ROM with v1.2 applied
* The test runs started inside each room from a new game, and a test tool placed Mario under each chest for the jump; this was not a normal playthrough
* Played: each of the 18 added chests opened on the first hit and raised the hidden treasure count by one
* Seen on screen as a closed chest before the hit: 10 of the 18; the other 8 were outside the test camera before the hit, so their "shown" state was read from the game's memory instead
* Played: the same 14 rooms entered with their chests already collected match the original game on screen, and nothing is counted twice
* Played: all three vault tutorial chests still open
* Played: 6 of the 21 chests from v1.1 opened on the first hit and counted again; these were the castle main hall (Mack invasion version of the room), Pipe Vault (2), Land's End (1) and Belome Temple (2)
* Checked by reading the game data only: the other 15 chests from v1.1 (their bytes are the same as in v1.1), every other scripted chest, the Signal Ring
* Checked: no bytes are shared with Helper Toad, Perfect Timing or Bully Boots apart from the checksum, and those patches leave the objects in the 14 changed rooms as they are; the combinations were not played
* Not tested: a full playthrough, reaching the Sunken Ship chest by hand from the block, real hardware, other emulators

## Compatibility

* Compatible with Helper Toad
* Compatible with Perfect Timing

## Checksum

* This IPS has a valid checksum when applied to the clean ROM
* Combining this release with another patch changes the checksum again
* Correct the checksum after the final patch when combining releases

## Credits

* IPS conversion, checksum correction, release packaging, and documentation by RetchERezzed

## Special Thanks

* Ugetab for discovering and publishing the hidden treasure visibility code that v1.0 was built on  
  Source: https://gamehacking.org/hackers/Ugetab

* Ramdemann for discovering and publishing the automatic standard weapon timed-hit code  
  Source: https://gamehacking.org/hackers/Ramdemann

* giango for discovering and publishing the automatic Super Jump and Ultra Jump codes used to confirm those moves remain untouched  
  Source: https://gamehacking.org/hackers/giango

* The unidentified original researcher for discovering the automatic timed-defense codes  
  Source: https://strategywiki.org/wiki/Super_Mario_RPG:_Legend_of_the_Seven_Stars/Codes

* GameHacking.org contributors for preserving and cataloging the original cheat codes  
  Source: https://gamehacking.org/?format=genie&game=44861&hacker=all

* StrategyWiki contributors for documenting the timed-hit and timed-defense codes  
  Source: https://strategywiki.org/wiki/Super_Mario_RPG:_Legend_of_the_Seven_Stars/Codes

* Yakibomb and the Lazy Shell Updated contributors for maintaining the editor and research resources used for Helper Toad and for the v1.1 and v1.2 script research  
  Source: https://github.com/Yakibomb/LAZYSHELL-UPDATED

* Motron Games for the inspiration and hours of entertainment  
  Source: https://www.youtube.com/@motrongames

## Source ROM

Super Mario RPG: Legend of the Seven Stars  
USA  
Clean unheadered ROM

## Patching

Apply SMRPG_Visible_Hidden_Treasures_v1.2.ips to the clean unheadered USA ROM using Floating IPS or another IPS patcher

Apply it to a clean ROM, not on top of v1.0 or v1.1

Keep a backup of your original ROM and save files

No game ROM is included

## Legal

Patch only. You need your own copy of the game; no ROM is included. See [LEGAL.md](LEGAL.md).

\*AI-Directed by Retch
