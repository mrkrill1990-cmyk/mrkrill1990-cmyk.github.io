# G4L OSLO

A GTA 2-inspired, top-down browser game with original pixel graphics, detailed city rooftops,
cars, headlights, traffic, a GPS minimap, street trading, supplier contacts,
five multi-step story jobs, and police who leave their cars to pursue and arrest you.
Produced by **C.Mikkelsen alias Mr.Krill**.
The browser edition is self-contained and works offline with no dependencies.
It includes a pistol, an automatic SMG, and an original 90 BPM G-funk soundtrack.
Original rap verses use a local English synthesized voice when available; otherwise the beat plays instrumentally.
The sound button mutes both music and effects.

## Play the graphical version

Double-click **`start.bat`** or open **`index.html`** in a modern browser.
Click **HIT THE STREETS**, then press **E** to enter the turquoise car beside you.
Follow the GPS route, then press **F** or tap **TALK** beside a contact to accept or settle a job.
Jobs include customer sales, sealed consignments, a vehicle-bound studio delivery, and police escapes.
Rewards range from **800 to 3,000 NOK**. Completing the story leaves the city open for free roam.
You start with **600 NOK**, a 30-unit bag, and Niko's supply contact.

Talk to street dealers to buy fictional arcade units of crack, cocaine, or cannabis.
Customers request specific stock and pay for it; filled orders refresh after a break.
Suppliers offer cheaper stock, with Leila's wholesale contact opening after the Brugata job.
Press **B** or tap **BAG** for your inventory, job cargo, and GPS contact tracking.
Products and prices are fictional game mechanics, not real-world trading information.

Police leave their patrol cars for on-foot pursuit. Keep moving to break their arrest hold;
buildings block sight, and wanted stars drop when you are no longer seen.
A bust confiscates personal stock and part of your cash. **BACK TO THE STREETS** releases you
at the Loft, keeping completed jobs but restarting the current job.

| Control | On foot | In a car |
|---|---|---|
| WASD / arrow keys | Walk | Up: accelerate; down: brake / reverse; left / right: steer |
| E | Enter a nearby parked car | Exit after slowing down |
| Space | Fire in your facing direction; hold for continuous fire | Handbrake |
| Mouse | Aim and hold left click to fire | — |
| F | Talk, buy/sell, accept jobs, hand over cargo | Talk after stopping; some jobs require you on foot |
| B | Inventory and supplier/contact GPS | Inventory and supplier/contact GPS |
| Q / 1 / 2 | Switch between pistol and SMG | Select your holstered gun |
| R | Reload; empty magazines also reload automatically | — |
| Shift | Sprint | — |
| P / Escape | Pause / resume | Pause / resume |

Touch devices have a movement joystick and **ENTER / EXIT** and **FIRE / BRAKE** buttons.
On foot, aim by facing with the joystick and hold **FIRE** to shoot. Tap the gun name to switch weapons.
Use the joystick up / down for throttle and reverse, and left / right for steering.
The browser must have the file locally; this version is not published online.

## Legacy terminal version

The original Node.js terminal game is preserved and can still be run separately:

```bat
node g4l-oslo.js        :: terminal edition (requires an interactive terminal)
```

Terminal alternatives:

```bat
node g4l-oslo.js --demo              :: automatic demo (prints a JSON summary on exit)
node g4l-oslo.js --selftest          :: built-in checks (city, missions, car physics, police)
node g4l-oslo.js --demo --render     :: demo with rendering (to pipe/file)
node g4l-oslo.js --ticks 30000       :: number of ticks before the demo stops
node g4l-oslo.js --tick-ms 1         :: milliseconds per tick (50 = normal speed)
node g4l-oslo.js --help              :: help
```

## Controls

| Key | Action |
|---|---|
| Arrow keys / WASD | walk or drive |
| E | enter / exit car |
| SPACE | hit nearby pedestrians / police |
| P | pause |
| R | restart |
| Q | quit |

## Gameplay

- **Goal:** reach the 5 yellow markers (`◆`) — one mission at a time. Each pickup pays
  **+1000 kr**. Complete all 5 to win.
- **Cars:** parked cars (`□`) can be entered with `E`. Traffic (`↔`/`↕`) hurts.
- **Crime:** running over pedestrians (`p`) = +200 kr, running over police (`§`) = +500 kr —
  but you gain a **wanted level (★)**.
- **Police:** spawn when you are wanted, chase you, and bust you on foot. In a car they
  damage it instead. Stay out of their sight for ~8 seconds without a nearby cop and your
  stars fade.
- **Health:** 5 hearts. High-speed crashes, being run over, and police attacks cost hearts.
  At 0 health you are busted (in demo mode you respawn instead).
- **Street names:** the top line shows where you are — downtown street names, districts from
  Majorstuen to Bjørvika, and the fjord to the south.

## Technical overview

- **City generation:** seeded (1997 = the year GTA1 shipped) — a road grid, blocks with
  buildings/parks, and the fjord in the south. The same city every run in demo/selftest.
- **Physics:** axis-separated movement with stepwise collision (0.1 tile) giving lateral wall
  sliding; cars have acceleration, friction, and a top speed.
- **Pathfinding:** BFS over walkable tiles, used by the demo bot and by police (a distance
  field from the player).
- **Rendering:** alternate screen buffer, ANSI colors, camera, a character grid built first
  and colored afterwards (avoids ANSI byte-offset bugs), flicker-free updates with
  `\x1b[H` + `\x1b[K`.
- **Autopilot:** `--demo` BFS-navigates between missions, fights nothing (no crime) and
  finishes the city automatically — used as an automated test.
- **Selftest:** `--selftest` verifies the city is fully connected (1368 walkable tiles),
  all missions are reachable, the car accelerates and stops at walls, police spawn on crime,
  and missions count up to victory.

## Files

```run
g4l-oslo/
├─ index.html    graphical browser game, including all pixel art and game logic
├─ g4l-oslo.js   preserved terminal edition, demo bot, and selftests
├─ start.bat     opens the graphical game in your default Windows browser
└─ README.md     this file
```
