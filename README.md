# Player First Load

A [Nexus](https://raidcore.gg/Nexus) addon for Guild Wars 2 that gets you out of the loading
screen as soon as your character and camera are ready. Other players, models and scenery
keep loading in after you are already in the map.

> [!CAUTION]
> Modifying Guild Wars 2 with third-party software is not supported by ArenaNet.
> You use this addon at your own risk.

## What it does

Before the loading screen disappears, the game waits for map models, map assets and every
other character on the map, with timeouts of up to 60 seconds each. Once all of that is
done, it holds the loading screen for one more second while it places the camera.

Player First Load:

- shortens the waits for models, map assets and other characters to 150 ms by default
  (the same as Fast Load);
- cuts the final one-second camera wait to 50 ms;
- leaves the wait for **your own character** alone, so you always load in with it.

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

The first start creates `addons\PlayerFirstLoad\settings.ini`. Values are in milliseconds;
reload the addon in Nexus after editing.

| Setting | Default | What it waits for |
|---|---|---|
| `Models` | 150 | Map models such as buildings and props |
| `MapAssets` | 150 | Terrain and scenery |
| `Characters` | 150 | Other characters. Starts only once your character exists. Raise to 500–1500 if your character sometimes appears late. |
| `ReadyWait` | 50 | Camera placement (game default 1000, minimum 1) |
| `LogTimings` | 1 | Writes how long each loading stage took to the Nexus log |
| `Enabled` | 1 | Set to 0 to turn the addon off |

## Problems

Open an [issue](../../issues) with the `PlayerFirstLoad` lines from the Nexus log.

The source code is not public, following ArenaNet's request to other loading-screen addon
authors.
