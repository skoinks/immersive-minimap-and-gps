# Immersive Minimap and GPS

![Immersive Minimap and GPS](images/banner.png)

**Discord: [Skoinks's Tech Emporium](https://discord.gg/5sax6hjRY)**

A minimap for SnowRunner, in the corner of the screen and on a GPS in the cab. Your game files are not changed.

![Driving a Scout 800 with the GPS on the dash](images/gps_in_the_cab.gif)

- The garage sells the GPS for the inside of the cab. It fits all 120 trucks in the game, and the map is on its screen.
- In the outside view the map is in the corner of the screen.
- Routes: set a GPS waypoint on the game's map and follow the way along the roads, on the GPS, the minimap and the game's map.
- 3D or from above, with trees and buildings. It turns with your truck, or north stays up.
- It uses the game's own map and its fog of war, so places you haven't found stay dark.
- It shows trucks and trailers in their own shape and color, your route, the tracked task, garages, fuel, watchtowers, cargo and upgrades. Each can be turned off.
- In co-op, the other players' names are over their trucks.

![The minimap in the outside view, zooming out and in](images/minimap_outside.gif)

## Routes

![Setting a GPS waypoint on the map, and the route to it on the GPS and the minimap](images/gps_route.gif)

1. Open the game's map and point at the place you want to go to.
2. Press **P**. The blue line is the way there.
3. Press P somewhere else to move the waypoint, or on it to remove it. It also goes away when you get there.

- The route follows roads and tracks, and knows about water, rocks and broken bridges. When you drive another way, it changes with you.
- It only uses land you have found. From there on it's a dashed straight line.
- To go a certain way, press **O** on the map to add midway points. The route goes through them in order. O on one removes it.
- **Route type** in MODS changes it to the shortest way or a straight line.
- Each map has its own waypoint, and they are kept for each saved game. Your save isn't changed.
- In a truck without the GPS the route is still on the game's map.

![A route from the garage to the fuel station on the game's map](images/gps_route_map.jpg)

The game's own waypoints are on the GPS and the minimap too, joined by straight lines.

## The minimap

The game's own panels are drawn over it:

![The panel with the truck's name is in front of the minimap](images/under_panels.jpg)

## The GPS

In the garage: **Customization**, the inside of the cab, **GADGETS**. It costs 2500.

![The GPS in the garage's shop](images/gps_shop.jpg)

![The GPS in a Navistar 5000-MV](images/gps_navistar.jpg)

![The GPS in an ANK MK38](images/gps_ank_mk38.jpg)

Each truck needs its own. A truck without it has no minimap, unless you turn off **Needs the GPS** in MODS. Then every truck has the map in the corner.

![A Scout with the GPS and the minimap, then a truck without them](images/gps_per_truck.gif)

**Only want a minimap?** Turn off **GPS in the garage** in the main menu under MODS, and restart the game. There is then no GPS and no GADGETS, and every truck has the map in the corner of the screen, in the cab too. Sell the GPS you have first.

### Trucks from mods

The GPS fits all of the game's trucks. A truck from a mod needs a place for it in its own XML file, in `classes/trucks` inside the mod's `.pak`. If you don't want to edit files, turn off
**Needs the GPS**: the truck then has the map in the corner.

1. Make a copy of the mod's `.pak`.
2. In the truck's XML, find `StuffDashboard`. That's the bobblehead's place on the dash.
3. Copy its whole block, from `<AddonSockets>` to `</AddonSockets>`, and paste it right below.
4. In the copy, change `Names` to `SrGadget` and `Dir` to `(0.57; 0; 0.82)`. Add `Dir` if there's none, and leave `ParentFrame` as it is.
5. Set `Offset`. The bobblehead's numbers are already a spot on the dash, so start from them and change the last one a little, or the two stand in each other. The numbers are metres: forward, up, and left from the middle of the truck.
6. You can add a camera for the garage. Without it, the bobblehead's camera is used. Paste the `CameraPos` line below right above `</CustomizationCameras>`. With `Offset="(A; B; C)"`, its numbers are:
   - `Position`: `(A - 0.55; B + 0.35; -C - 0.4)`
   - `InterestPosition`: `(A + 22.35; B - 9.05; 16.5 - C)`
7. In the garage, buy the GPS under **GADGETS**.

For example, a bobblehead at `(3.145; 1.825; -0.05)` gives:

```xml
<AddonSockets>
  <Socket InCockpit="true" Names="SrGadget" Offset="(3.145; 1.825; 0.2)" Dir="(0.57; 0; 0.82)" UpDir="(0.25; 1; 0.085)" ParentFrame="BoneCabin_cdt" />
</AddonSockets>
```

And its camera, if you want one:

```xml
<CameraPos Name="sr_gps" Interior="true" FOV="32.0" InterestPosition="(25.495; -7.225; 16.3)" Position="(2.595; 2.175; -0.6)" />
```

`Dir` turns the GPS, and `UpDir` tilts it with the dash. If the truck has no `StuffDashboard`, go by another `<Socket>` with `InCockpit="true"`. An update of the truck's mod undoes the change.

## Keys

| What | Keyboard |
|---|---|
| Show or hide the minimap | Home |
| Zoom in | Page Up |
| Zoom out | Page Down |
| Reset the zoom | Insert |
| Set or remove the GPS waypoint, on the map | P |
| Add or remove a midway point, on the map | O |

You can change them in MODS, for a controller too. On a controller the GPS waypoint is Menu + B, and a midway point is Menu + right stick click.

## Settings

They are under **MODS**, in the main menu or the in-game Settings. While you drive, open them from the pause menu to see each change on the minimap.

![Changing the settings, and the minimap changes with them](images/settings.gif)

| Setting | Default | What it does |
|---|---|---|
| GPS in the garage | On | Off: no GPS in the game, only the minimap. Can only be changed in the main menu, and takes a restart |
| Needs the GPS | On | Only trucks with the GPS have the minimap |
| View | 3D | From above or in 3D |
| North up | Off | On: north stays at the top. Off: the map turns with your truck |
| Zoom | 100 m | How much of the map is across the minimap when you start: 50 m to 1600 m, or the whole map |
| Fog where you have been | Light | How dark the map is where you have been but no truck is now: Off, Light, Medium or Dark |
| Trees and buildings | On | Shows trees, buildings, rocks and poles |
| Minimap size | 100% | 50% to 150% |
| Turns on with the engine | Off | On: the minimap has a black screen until you start the engine, like the GPS in the cab |
| Route type | Roads first | The way to the GPS waypoint: Roads first, Shortest or Straight line |
| Route color | Blue | The color of the way, on the map, the GPS and the minimap |
| Frame | Simple | Immersive: the case of the GPS. Simple: a thin border that takes less room |
| Minimap X, Minimap Y | 1, 2 | Where the minimap is on the screen |
| Your indicator | Truck | Your truck as an arrow or as a small model of it |
| Arrow color | White | Seven colors |
| Player indicator size, Icon size | 100% | 50% to 200% |
| Trucks | Small trucks | The other trucks: Off, Icons or Small trucks |
| Trailers | Small trailers | Off, Icons or Small trailers |
| Player names, Player name size | On, 100% | The other players' names in co-op. Needs Trucks on |
| Your route, Tasks, Garages and fuel, Watchtowers, Cargo stations, Cargo on the ground, Upgrades, Tunnels | On | What else the map shows |

## Co-op

Co-op is untested. With GPS in the garage on, everyone in the game needs this mod: a player with it and one without it probably can't join each other. With it off, that should work.

## Requirements

- SnowRunner on PC, Steam or Epic, the current version. With another version the mod stays off and says so. The Microsoft Store version (Xbox app, Game Pass) is not supported.
- [Ultimate ASI Loader](https://github.com/ThirteenAG/Ultimate-ASI-Loader), 64-bit, as `dinput8.dll` in `SnowRunner\Sources\Bin`.

Sideloader, the mod loader, is included.

## Install

1. Close the game.
2. Download the zip from Releases.
3. Copy its `scripts` folder into `SnowRunner\Sources\Bin`.
4. Start the game. **MODS** in the main menu has the settings and the keys.

It also installs through Spotter Launcher: add [Sideloader](https://github.com/skoinks/sideloader) there too. The `.modinfo.json` and `.banner.png` files in the zip are for it.

On Linux or a Steam Deck, Proton doesn't load `dinput8.dll` by itself. In Steam, set the game's launch options to:

```
WINEDLLOVERRIDES="dinput8=n,b" %command%
```

To update, copy the new `scripts` folder over the old one.

`srloader.asi` is the same file in all my mods, so replace the one you have. The newest version is always on the
[Sideloader page](https://github.com/skoinks/sideloader/releases/latest).

## Uninstall

1. In the garage, take the GPS off every truck that has one, and sell it.
2. Close the game.
3. Delete `scripts\srmods\minimap.srmod` and `scripts\sr_minimap.asi`. If you have no other Sideloader mods, delete `scripts\srloader.asi` too.

If you can't sell the GPS first, it should still be safe to remove the mod: the truck loads without the GPS, and you lose what it cost. The same goes for switching the mod off in MODS.

## Known limits

- Maps from mods have no minimap and no routes.
- The route is the same for every truck. It doesn't know how much mud yours can take.
- Trucks from mods have no place for the GPS until you [add one](#trucks-from-mods). With Needs the GPS off, they have the map in the corner.
- In the Jeep CJ7 Renegade, EarthRoamer LTi, Neo Falcon 2000 and Voron D-53233 you have to turn your head to see the GPS.

## Languages

The mod follows the game's language: English, Brazilian Portuguese, Chinese (Simplified and Traditional), Czech, French, German, Italian, Japanese, Korean, Polish and Spanish.

The translations are made by AI, and corrections are welcome. The texts are in [translations](translations): open an issue here or leave a
comment on mod.io with the better wording.

## Problems

- **No MODS entry in the main menu:** check that `dinput8.dll` is next to `SnowRunner.exe`, and `srloader.asi` is in
  `Sources\Bin\scripts`.
- **No minimap:** press Home once or twice. A line at the bottom of the screen says why there's none.
- **The garage has no GADGETS:** check that `sr_minimap.asi` is in `Sources\Bin\scripts` too. If it is, `sr_minimap.log` says what went wrong.
- **The minimap slows the game down:** turn off Trees and buildings.

Report problems in Issues and attach `srloader.log` and `sr_minimap.log` from `Documents\My Games\SnowRunner`. If the GPS sits badly in a truck, tell me which truck.

## My other mods

- [Gearbox Overhaul](https://github.com/skoinks/gearbox-overhaul): real gear shifters
- [Overdue Maintenance](https://github.com/skoinks/overdue-maintenance): QoL and bugfix pack for SnowRunner
- [Gauges Overhaul](https://github.com/skoinks/exterior-gauges): the truck's own dials in the outside view
- [Weather and Effects Overhaul](https://github.com/skoinks/weather-effects-overhaul): weather, wipers, smoke, mud and headlights
- [Paint Shop Overhaul](https://github.com/skoinks/paint-shop-overhaul): paint for addons, rims and trailers
- [Seat and Mirror Adjustment](https://github.com/skoinks/seat-and-mirror-adjustment): move the driver's seat and turn the mirrors
- [Tank Tracks](https://github.com/skoinks/tank-tracks): tracked vehicles
- [Sideloader](https://github.com/skoinks/sideloader): the mod loader, included in the zip

## Terms

Free to use. Please don't reupload or modify it. The source code is not included.
