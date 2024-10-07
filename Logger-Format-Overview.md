
# Log Lines

This is intended to be a comprehensive guide to log lines for Diablo 4.

It is a work in progress. Much of it was copy/pasted from my Lost Ark Logger wiki, so there will be remnants of that until it is finished.

## TOC

- [Log Line Overview](#log-line-overview)
  - [Line 01 InitEnv](#line-01-initenv)
  - [Line 02 NewPlayer](#line-02-newplayer)
  - [Line 03 NewNpc](#line-03-newnpc)
  - [Line 04 Death](#line-04-death)
  - [Line 05 SkillHit](#line-05-skill)
  - [Line 051 Damage](#line-051-damage)
  - [Line 06 Buff](#line-06-buff)
  - [Line 252 Debug](#line-252-debug)
  - [Line 253 Version](#line-253-version)
  - [Line 254 Error](#line-254-error)

<a name="log-line-overview"></a>
### Log Line Overview
Data on log lines is separated by vertical braces, i.e. `|`.
Log lines can contain the hash of that line at the end.

### Object/Actor/Entity/Mob/Combatant

These are all words used synonymously in this document to refer to an object
in the game that can use abilities and has stats.
This could be the player, a mercenary, a pet, an enemy, a training dummy.

### Object ID

Object ids are 8 byte identifiers used for all types of objects.
These are represented as hex in the log file.

### Skill ID

Skills, identified as "Powers", are the skills players use, the attacks enemies use, and all effects such as legendary affixes.

<a name="line01"></a>
### Line 01: InitEnv
This message is sent whenever the zone is changed, such as entering into a Nightmare Dungeon.
#### Structure
```log
01|[timestamp]|[playerid]
```
#### Examples
```log
1|2022-05-26T00:45:21.723Z|2B0100811|9bf835a38a3de5251990b542fbd93b91
```
<a name="line02"></a>
### Line 02: New Player
This message is sent when there's a new character to indicate the name, class, gear, skills, paragon points. This is also sent when there is a change.
#### Structure
```log
3|[timestamp]|id|name|classid|gear|skills|paragons
```
#### Examples
```log
TBD
```
<a name="line03"></a>
### Line 03: New NPC
This message is sent when there is a new enemy to indicate the name of the NPC, and base HP info.
#### Structure
```log
4|[timestamp]|id|npcid|name|currenthp|maxhp
```
#### Examples
```log
TBD
```
<a name="line04"></a>
### Line 04: Death
This message is sent when there's a new death of a player or npc.
#### Structure
```log
4|[timestamp]|id|name
```
#### Examples
```log
TBD
```
<a name="line05"></a>
### Line 05: SkillHit
This message is sent when there is damage from a skill. NOTE - this packet doesn't show the scaled damage, i.e. some skills have a multiplier.
#### Structure
```log
6|[timestamp]|id|name|skillid|skillname|skilleffectid|skilleffect|targetid|targetname|damage|modifier|currenthp|maxhp
```
#### Examples
```log
TBD
```
<a name="line051"></a>
### Line 051: Damage
This message is sent when there is damage displayed on the screen. This is present to get exact numbers until scaling is better calculated based on skills and paragon point multipliers.
#### Structure
```log
51|[timestamp]|id|name|skillid|skillname|skilleffectid|skilleffect|targetid|targetname|damage|modifier|currenthp|maxhp
```
#### Examples
```log
TBD
```
<a name="line252"></a>
### Line 252: Debug
This message is sent when logger sends a debug message and debugging is enabled.
#### Structure
```log
252|[timestamp]|message
```
#### Examples
```log
252|2024-05-26T01:28:41.862Z|New connection
```
<a name="line253"></a>
### Line 253: Version
This message is sent when logger opens and sends the logger version
#### Structure
```log
253|[timestamp]|message
```
#### Examples
```log
253|2024-05-26T01:28:41.862Z|0.0.0.12
```
<a name="line254"></a>
### Line 254: Error
This message is sent when logger has an error
#### Structure
```log
254|[timestamp]|message
```
#### Examples
```log
254|2024-05-26T01:28:41.862Z|Application Crash
```