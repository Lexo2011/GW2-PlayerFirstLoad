# Player First Load

A [Nexus](https://raidcore.gg/Nexus) addon for Guild Wars 2 that gets you out of the loading
screen as soon as your character and camera are ready. Other players, models and scenery
keep loading in after you are already in the map.

> [!CAUTION]
> Modifying Guild Wars 2 with third-party software is not supported by ArenaNet.
> You use this addon at your own risk.

## What it does

Before the loading screen disappears, the game waits for map models, map assets and every
other character on the map, with timeouts of up to two minutes. Once all of that is
done, it holds the loading screen for one more second while it places the camera.

Player First Load:

- shortens the waits for map models and map assets to 150 ms by default (the same as
  Fast Load);
- ends the wait for characters as soon as **your own** character and the world around you
  are ready, so the camera follows you the moment the loading screen drops; other players
  load in after;
- while your character loads, sets Character Model Limit to Lowest so other players do not
  compete with it, and puts your own setting back the moment your character is ready (your
  saved graphics options are not changed);
- cuts the final one-second camera wait to 50 ms.

In a test with about 60 players nearby, Fast Load dropped the loading screen after about
2.5 s, but the character was still loading for several seconds after that (frozen camera and
minimap). Player First Load dropped it after 3.5 to 4.5 s with the character ready to play.

Loading screens are not skipped entirely: the map still has to download, and the server
still limits how quickly you can change maps.

## Limits

- Does nothing on PvP and WvW maps, except the lounges Armistice Bastion and Mistlock
  Sanctuary, and Obsidian Sanctum.
- Does nothing while **Fast Load** is loaded, because both change the same timers.
  Use one or the other.
- If a game update changes the loading code, the addon writes a message to the Nexus log
  and does nothing until it is updated.

## Install

1. In Nexus, disable Fast Load if you use it.
2. Download `PlayerFirstLoad.dll` from the [latest release](../../releases/latest) and put it in
   `<Guild Wars 2>\addons\`.
3. Start the game and enable Player First Load in Nexus.

Nexus checks this repository for new releases and offers updates automatically.

## Settings

The first start creates `addons\PlayerFirstLoad\settings.ini`. Times are in milliseconds.
Changes apply a few seconds after you save the file.

| Setting | Default | What it waits for |
|---|---|---|
| `Models` | 150 | Map models such as buildings and props |
| `MapAssets` | 150 | Terrain and scenery |
| `PlayerFirst` | 1 | 1: end the characters wait once your own character and the world are ready |
| `CharactersMax` | 15000 | Longest wait for your character when `PlayerFirst=1` |
| `LowerModelLimit` | 1 | 1: Character Model Limit is Lowest during the loading screen, so your character loads first. Your own setting comes back as soon as your character has loaded; your saved options are not changed. |
| `Characters` | 150 | Fixed characters wait when `PlayerFirst=0`. The camera may lag behind your character for a moment. |
| `ReadyWait` | 50 | Camera placement (game default 1000, minimum 1) |
| `Enabled` | 1 | Set to 0 to turn the addon off |

## Problems

Open an [issue](../../issues) with any `PlayerFirstLoad` warnings from the Nexus log
(`addons\Nexus\Nexus.log`).

The source code is not public, following ArenaNet's request to other loading-screen addon
authors.
