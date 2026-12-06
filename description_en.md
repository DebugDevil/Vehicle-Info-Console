# VehicleInfoConsole (vic)

VehicleInfoConsole is an on-board computer for GTA V, developed for ScriptHookVDotNet Enhanced (ScriptHookVDotNet3) and running with both GTA V Legacy and GTA V Enhanced. The mod permanently manages multiple vehicles: it hacks locked vehicles, locks and unlocks them, disarms alarms, remembers equipment, paint, licence plate and fuel level, and restores a vehicle at its last saved position on the next start. While driving, a dedicated interface shows the trip log, zones, fuel consumption and vehicle data; in addition, parking sensors, ambient lighting, comfort lighting and automatic door locking are available. All controls are on the controller; the interface is currently in German, an English version is planned.

German original: [Beschreibung.md](Beschreibung.md)

## Features

- **Vehicle key** – Hold RB near a vehicle and press A: the mod disarms the alarm, unlocks the car and plays the key animation. For vehicles that are already managed, the same combination toggles between locking and unlocking; an open vehicle that is not yet managed is taken over and locked in the process.
- **Vehicle collection** – Managed vehicles persist beyond the game session. On the next start, saved vehicles are recreated at their last position as soon as the player approaches. If a vehicle is already present in the world – for example after a script reload or when loading a savegame – it is adopted instead of being spawned a second time.
- **Quick unlock** – Handbrake and B (keyboard: Space + X) unlock the current vehicle at low speed without opening the GUI.
- **Removing vehicles** – Vehicles can only be removed in the GUI under "Saved vehicles", individually or all at once; removing all vehicles requires a second press of "Remove all vehicles", which is labelled "Confirm deletion" until then.
- **Trip log** – Total distance, total time, trip distance, trip time, top and average speed, most visited and current zone as well as main and cross street are recorded continuously.
- **Fuel system** – Consumption depends on tank volume and driving style; a fuel gauge and a low-level warning are available. Electric cars show "Electric" instead of a fuel level and consume no fuel. At every petrol station a green marker highlights the pump. Driving into it and pressing A refuels (still) without an additional animation; the tank fills up while the gauge is displayed. At a low level the gauge turns red, a warning tone sounds and a message appears. Below 5 percent the gauge flashes.
- **Automatic door locking** – The vehicle locks when driving off above a configurable speed (10 to 30).
- **Walk-away alarm** – When the player moves further away than the configured distance (2 to 6), the alarm is armed; optionally the lights flash and an alarm tone sounds. If the walk-away alarm is switched off, the alarm remains permanently disarmed, even when the vehicle is locked. Optionally **Auto-unlock** unlocks the vehicle automatically when returning; auto-locking and auto-unlocking do not change the engine state.
- **Door markers** – On request, arrows on nearby vehicles mark the driver and passenger door; at night they can be dimmed.
- **Comfort lighting** – When leaving the vehicle, the headlights stay on for a configurable duration (5 to 25 seconds); RB and D-pad right also activate it manually. Optionally the lights come on when unlocking for the same duration, so the vehicle can be found in the dark. When locking they stay active until the time has elapsed. If a lock or unlock flash sequence is running at the same time, the headlights of the comfort lighting stay on; only the indicators flash.
- **Comfort control** – On convertibles, holding RB and D-pad right closes an open roof or opens a closed one. The player may be outside the vehicle. An animation and a sound are played.
- **Ambient lighting** – When unlocking and entering, a freely selectable colour (red, orange, yellow, green, cyan, blue, magenta) fades up with adjustable brightness and fade time.
- **Parking sensors** – When manoeuvring, a short beep warns of obstacles behind the vehicle; at close range it turns into a continuous tone. The measurement also reliably detects parked vehicles whose collision hull lies behind the visible bumper. Range and the distance for the continuous tone can be set via `PARKING RANGE` and `PARKING CONTINUOUS DISTANCE` in the INI.
- **Marker editor** – F9 opens an editor for all locations with a fixed menu on the left edge: select a location, teleport, create a new main location or a new action marker, move as a separate mode, and delete. Action markers are automatically numbered as secondary coordinates and attached to the selected main location.
- **Vehicle services** – In "Nearest" mode the interface finds the next petrol station, the next repair service, the next workshop or the next car wash from the location list (74 destinations), shows street and area and sets a coloured route: green for petrol stations (blip and marker), blue for car services, orange for workshops and pink for car washes. At all four destination types a coloured ring pulses with a column of light rising from the ground. At petrol stations, car services and car washes the hint "Press A …" appears in the cone at the top left (keyboard: Enter); for workshops the cone only serves as orientation. Via `MODERN MARKERS` in the INI the classic, slightly hovering ground cones can be enabled instead. Car washes gradually lower the dirt level with a water mist, car services repair; progress is shown as an overlay without the player having to leave the vehicle. Refuelling, washing and repairing take at most 12 seconds from 0 to 100 percent and depend on the missing value. At workshops the cone is only an orientation: it disappears as soon as you drive into the workshop, where the vehicle is customised in the game as usual. In "All" mode no waypoint is set; instead all locations of the selected service appear as blips with a common name ("Petrol station", "Repair service", "Workshop" or "Car wash"), which can be cycled through in the map list like the Los Santos Customs blips, and the count is shown in the centre of the menu (for example "10 petrol stations available"). The mode is stored separately for each service; the last shown address or availability remains visible after closing the menu until another service or "Reset service" is selected.
- **Test key** – F15 alternately sets the tank to 11 and 5 percent (for testing only).
- **Saved vehicles** – Paint including custom paint colours, wheels, attachments including variants, extras, licence plate, radio, fuel, tank volume, electric status and dirt level are saved and restored when the vehicle reappears. The vehicle list shows ID, vehicle, licence plate, mileage, tank, zone and street; running and saved vehicles are marked in full text. Every configuration carries a stable profile ID; the runtime handle is not part of the saved identity. Duplicate configurations and old files are cleaned up when loading.
- **Interface** – A dedicated menu with system settings, vehicle features, vehicle services, controls and saved vehicles; animations, colour scheme and overlay are configurable. In unfamiliar vehicles that have not been collected, the interface does not open. On the first opening on a real calendar day a short splash screen runs, after which the main menu appears at the top of the screen. The key assignment is displayed at the bottom edge as a game symbol and switches automatically between controller and keyboard symbols. The controls menu is laid out in two columns: on the left the normal functions with "Reload INI" first, on the right the marker editor functions. The highlighted entry is additionally shown as native GTA help text with the matching input symbols.
- **Time and unit display** – Game or system time, 12- or 24-hour format as well as metric or imperial units.

## Controls

- **RB + D-pad down** – Open or close the interface (keyboard: Q + ↓).
- **RB + A** – Unlock, lock or hack the vehicle; open vehicles are taken over and locked (keyboard: Q + Shift).
- **RB + D-pad right** – Switch on comfort lighting; hold on convertibles for comfort control (keyboard: Q + →; open or close the roof).
- **Handbrake + B** – Quick unlock at low speed (keyboard: Space + X).
- **D-pad** – Navigate in the interface, **A** confirms (keyboard: Enter), **B** goes one level back (keyboard: Backspace/Esc). The interface is opened and closed exclusively with RB + D-pad down (keyboard: Q + ↓). Vehicles can only be removed in the interface under "Saved vehicles".

The complete list of all key combinations and menus is available in the project documentation `info/Tastenbelegung-und-Funktionen.md`.

## Settings

Settings are changed directly in the interface; A changes the highlighted value, B leaves the menu and writes the INI. Vehicle-related values are additionally stored in the vehicle file.

| Setting | Values | Effect |
|---|---|---|
| Time format | 12h / 24h | Display of the clock time |
| Time source | Game / System | Use game time or system time |
| Units | Metric / Imperial | Kilometres or miles, litres or gallons |
| Interface colour | Yellow, Red, Purple, Green, Grey, Brown, Black, Blue, Custom | Colour scheme of the interface |
| Animations | On / Off | Animated interface backgrounds (takes effect after the next start) |
| Overlay | PNG files from `overlay/` | Background graphic of the interface, switchable immediately (default: `vic_overlay.png`) |
| Automatic locking | On / Off | Lock when driving off |
| Lock from speed | 10, 15, 20, 25, 30 | Speed threshold |
| Door markers | On / Off | Arrows on the doors of nearby vehicles |
| Dim markers at night | On / Off | Brightness of door markers at night |
| Walk-away alarm | On / Off | Alarm when moving away from the vehicle |
| Walk-away distance | 2, 3, 4, 5, 6 | Distance until arming |
| Auto-unlock | On / Off | Unlocks an automatically locked vehicle when returning |
| Flash lights | On / Off | Flashing lights on alarm (default: OFF) |
| Play sound | On / Off | Horn and locking tones |
| Comfort lighting | On / Off | Automatic follow-home lighting |
| Comfort lighting duration | 5, 10, 15, 20, 25 | Follow-home duration in seconds |
| Parking sensors | On / Off | Acoustic parking aid |
| Airbags | On / Off | Airbag simulation |
| Door warning | On / Off | Door-open warning |
| Indicators | On / Off | Left/right indicators with automatic cancellation via steering angle |
| Distance sensor | On / Off | Distance sensor/brake assist |
| Cruise control | On / Off | Disable or set cruise control |
| Ambient lighting | On / Off | Lighting when unlocking |
| Fade-in time | 5, 10, 15, 20, 30 | Duration until full brightness |
| Colour | Red to Magenta | Colour of the ambient lighting |
| Maximum brightness | 10, 25, 50, 75, 100 | Brightness in percent |
| Fade | On / Off | Soft fade-in and fade-out |
| Fade time | 5, 10, 15, 20, 30 | Duration of the fade |

## Configuration (INI)

On first start the mod creates the folder `VehicleInfoConsole` in the script folder (usually `scripts`) and inside it the file `VehicleInfoConsole.ini`, and adds missing keys on later starts. The exact data folder is shown as a notification on start and is also written to the mod log. The sections are ordered so that `[SETTINGS]` comes first; then `[FUEL]` and the sections also reachable through the interface follow alphabetically. `[CUSTOM UI COLOURS]` and the `[EXCLUDED VEHICLES ...]` sections are at the very bottom. The order is `[SETTINGS]`, `[FUEL]`, `[ALARM]`, `[AMBILIGHTS]`, `[DOORS]`, `[GMHL]`, `[PARKING]`, `[SAFETY]`, `[SYSTEM]`, `[CUSTOM UI COLOURS]`, `[EXCLUDED VEHICLES TREVOR]`, `[EXCLUDED VEHICLES FRANKLIN]` and `[EXCLUDED VEHICLES MICHAEL]`. Missing keys are added; after loading and saving the file is brought into this order. The first four lines contain the mod name and version, the creation date, the date of the last addition with the newly added keys, and a note about boolean values. Sections no longer carry comments. Boolean values may be written as `true`/`false`, `1`/`0`, `ja`/`nein`, `an`/`aus`, `on`/`off`, `yes`/`no`, regardless of case. Under `[EXCLUDED VEHICLES TREVOR]`, `[EXCLUDED VEHICLES FRANKLIN]` and `[EXCLUDED VEHICLES MICHAEL]` there are licence plates that are not managed; further vehicles can be added as additional `VEHICLE` lines. Important keys:

| Key | Section | Meaning |
|---|---|---|
| `UNITS` | `SYSTEM` | `Metric` or `Imperial`; persists after a restart |
| `TIME FORMAT` | `SYSTEM` | `Time12` or `Time24` |
| `TIME SOURCE` | `SYSTEM` | `Game` or `System` |
| `COLOUR THEME` | `SYSTEM` | Colour scheme of the interface (`Yellow`, `Red`, `Purple`, `Green`, `Grey`, `Brown`, `Black`, `Blue`, `Custom`; default `Yellow`) |
| `UI ANIMATIONS` | `SYSTEM` | Switch animations on or off |
| `OVERLAY` | `SYSTEM` | File name of the background graphic from `VehicleInfoConsole/overlay/` (default `vic_overlay.png`) |
| `AUTO ENGINE` | `SETTINGS` | Start the engine after reappearing |
| `SPAWN DISTANCE` | `SETTINGS` | Distance for restoring in metres (default 200) |
| `SPAWN RESET` | `SETTINGS` | Reset the vehicle when restoring |
| `OLD XML FILES` | `SETTINGS` | Handling of old configuration files (`Rename`, `Recycle`, `Delete`) |
| `COLLECT NEW VEHICLES` | `SETTINGS` | `false` pauses the collection of new vehicles |
| `USE INDICATORS` | `SETTINGS` | Switch the indicator function on or off (default: OFF) |
| `WASH COOLDOWN` | `SETTINGS` | Waiting time after refuelling, washing or repairing in seconds (default 60) |
| `WASH MIN DIRT` | `SETTINGS` | Minimum dirt level for a new wash (default 1.0) |
| `MARKER RING HEIGHT` | `SETTINGS` | Height/thickness of the ring graphic (default `0.10`) |
| `MARKER RING POSZ` | `SETTINGS` | Height of the ring above the ground (default `-0.80`) |
| `MARKER CONE HEIGHT` | `SETTINGS` | Length of the light column (default `2.5`) |
| `MARKER CONE POSZ` | `SETTINGS` | Height of the light column above the ground (default `-1.80`) |
| `MODERN MARKERS` | `SETTINGS` | `true` for animated rings, `false` for classic ground cones |
| `SERVICE MODE GAS STATION` | `SETTINGS` | Mode of the petrol station search (`Nearest` or `All`) |
| `SERVICE MODE REPAIR SERVICE` | `SETTINGS` | Mode of the repair service search (`Nearest` or `All`) |
| `SERVICE MODE WORKSHOP` | `SETTINGS` | Mode of the workshop search (`Nearest` or `All`) |
| `SERVICE MODE CAR WASH` | `SETTINGS` | Mode of the car wash search (`Nearest` or `All`) |
| `LAST INTRO DATE` | `SETTINGS` | Date of the last shown splash screen (internal) |
| `AUTO DOOR LOCK` | `DOORS` | Automatic locking |
| `AUTO DOOR LOCK SPEED` | `DOORS` | Speed threshold (10, 15, 20, 25 or 30) |
| `DOOR MARKERS` | `DOORS` | Door markers |
| `DIM NIGHT MARKERS` | `DOORS` | Dim markers at night |
| `WALK AWAY ALARM` | `ALARM` | Walk-away alarm |
| `WALK AWAY DISTANCE` | `ALARM` | Distance in metres (2 to 6) |
| `AUTO UNLOCK` | `ALARM` | Unlock an automatically locked vehicle when returning (default: OFF) |
| `FLASH LIGHTS` | `ALARM` | Flash lights (default: OFF) |
| `PLAY SOUND` | `ALARM` | Alarm and locking tones |
| `UNLOCK FLASH FIRST` | `ALARM` | Duration of the first flash when unlocking in milliseconds (default 250) |
| `UNLOCK FLASH PAUSE` | `ALARM` | Pause between first and second flash when unlocking in milliseconds (default 150) |
| `UNLOCK FLASH SECOND` | `ALARM` | Duration of the second flash when unlocking in milliseconds (default 250) |
| `AUTO GUIDE ME HOME LIGHTS` | `GMHL` | Comfort lighting automatically |
| `GUIDE ME HOME LIGHTS TIME` | `GMHL` | Duration in seconds (5 to 25) |
| `APPROACH LIGHTS` | `GMHL` | Lights when unlocking for the comfort duration |
| `AMBIENT LIGHTS` | `AMBILIGHTS` | Ambient lighting |
| `AMBILIGHTS ENTRY TIME` | `AMBILIGHTS` | Duration until full brightness in seconds (5 to 30) |
| `AMBILIGHTS COLOUR` | `AMBILIGHTS` | Colour name (`Red`, `Orange`, `Yellow`, `Green`, `Cyan`, `Blue`, `Magenta`) |
| `AMBILIGHTS MAX LEVEL` | `AMBILIGHTS` | Brightness in percent (10, 25, 50, 75 or 100) |
| `AMBILIGHTS BLEND` | `AMBILIGHTS` | Switch colour change on or off |
| `AMBILIGHTS BLEND TIME` | `AMBILIGHTS` | Duration of the colour change in seconds (5 to 30) |
| `PARKING SENSORS` | `PARKING` | Parking sensors |
| `PARKING RANGE` | `PARKING` | Detection range of the parking sensors in metres (default 1.8; 0.5 to 4.0) |
| `PARKING CONTINUOUS DISTANCE` | `PARKING` | Distance in metres at which the continuous tone starts (default 0.15; 0.05 to 1.0) |
| `AIRBAGS` | `SAFETY` | Switch the airbag simulation on or off |
| `DOOR WARNING` | `SAFETY` | Switch the door-open warning on or off (default: OFF) |
| `DISTANCE SENSOR` | `SAFETY` | Distance sensor/brake assist |
| `CRUISE CONTROL` | `SAFETY` | Cruise control (default: ON; in the vehicle with A or Enter above 29 km/h; deactivation only via brake or handbrake, 500 ms lockout; the switch in the sensors menu enables or blocks the function) |
| `FUEL MULTIPLIER` | `FUEL` | Consumption factor |
| `LOW FUEL PERCENT` | `FUEL` | Warning threshold in percent; below it the gauge and warning tone are triggered, below 5 percent it flashes |
| `GAUGE COLOUR` | `FUEL` | Colour of the fuel gauge (colour name or `R,G,B`) |
| `DIRT GAUGE COLOUR` | `FUEL` | Colour of the dirt bar (default `LimeGreen`) |
| `CONDITION GAUGE COLOUR` | `FUEL` | Colour of the condition bar (default `LimeGreen`) |
| `USE SERVICE COLOR` | `FUEL` | Fuel, dirt and condition display in the colours of the service markers (petrol station, car wash, repair service); warning colours of the fuel gauge are kept (default: ON) |
| `SHOW PERCENT` | `FUEL` | Show the fill level of the gauges in percent |
| `SHOW GAUGE` | `FUEL` | Fuel gauge |
| `SHOW STATUS GAUGE` | `FUEL` | Switch the shared condition/dirt display on or off |
| `STATUS GAUGE INTERVAL` | `FUEL` | Switching interval between fuel and status display in seconds (default 10) |
| `BACKGROUND` | `CUSTOM UI COLOURS` | Background colour of the custom scheme |
| `ANIMATION SHAPES` | `CUSTOM UI COLOURS` | Colour of the animation elements |
| `BUTTON BACKGROUND` | `CUSTOM UI COLOURS` | Surface of the buttons |
| `BUTTON BORDER` | `CUSTOM UI COLOURS` | Border of the buttons |
| `BUTTON HIGHLIGHT` | `CUSTOM UI COLOURS` | Colour of the selected button |
| `BUTTON TEXT` | `CUSTOM UI COLOURS` | Text colour of the buttons |
| `BUTTON TEXT HIGHLIGHT` | `CUSTOM UI COLOURS` | Text colour of the selected button |
| `SYSTEM TEXT` | `CUSTOM UI COLOURS` | Text colour of the system lines |
| `VEHICLE` | `EXCLUDED VEHICLES ...` | Licence plates that are not tracked |

## Requirements

- GTA V (Legacy or Enhanced) on PC.
- ScriptHookV matching the game version.
- ScriptHookVDotNet Enhanced with `ScriptHookVDotNet3.dll`.
- .NET Framework 4.8 (included in Windows 10 and 11).

## Permissions

No special permissions required. The mod only reads and writes files inside the script folder.

## Technical details

- Target framework: .NET Framework 4.8, output as a class library (`VehicleInfoConsole.dll`).
- Script API: ScriptHookVDotNet3 from ScriptHookVDotNet Enhanced.
- All paths are resolved relative to the script folder (usually `scripts`); the mod creates its folder `VehicleInfoConsole` there and therefore works in any script folder.
- Configuration: XML per vehicle under `VehicleInfoConsole/vehicles/`, settings in `VehicleInfoConsole/VehicleInfoConsole.ini`.
- Log: `VehicleInfoConsole/VehicleInfoConsole.log`.
- Audio files: WAV files under `VehicleInfoConsole/sounds/`; if a file is missing, the mod uses the version embedded in the DLL.
- Location search: a dedicated, static list for petrol stations, car services, workshops and car washes. The data was extracted from the WorldGuide 1.5.4 file `locations.dat` and contains all fuel pumps as well as all service businesses. A readable version is included in the project as `info/Standorte.csv`. The editable runtime data is stored in `VehicleInfoConsole/locations.xml`. Neon colour and neon areas are saved with the vehicle and restored; the airbag simulation is included as well.
- Interface: a dedicated drawing routine based on `GTA.UI`; the background graphic is preferably loaded from `VehicleInfoConsole/overlay/` in the script folder. All PNG files located there appear in the system settings under "Overlay" and can be switched in-game. If the selected file is missing, `vic_overlay.png` is used; if that is missing too, the mod automatically extracts a copy embedded in the DLL.
- Custom overlays: PNG with transparency in a 5:3 ratio, for example 500 × 300 or 1000 × 600 pixels. The menu background lies in a 1000 × 600 graphic at 960 × 560 pixels with a 20 px border all around; outside this rectangle the overlay may be transparent, the rectangle corners at (20, 20), (980, 20), (20, 580) and (980, 580) must be covered by the opaque frame.
- Vehicle files remain in XML format: the existing serialiser works without an additional library, the files are readable, and older configurations are automatically migrated to the stable profile ID when loading. Duplicate files are merged, temporary and old backup files are removed regularly. JSON would offer no advantage here.

## Example file structure

```
<Script folder>/
├── VehicleInfoConsole.dll
└── VehicleInfoConsole/
    ├── VehicleInfoConsole.ini
    ├── VehicleInfoConsole.log
    ├── overlay/
    │   ├── vic_overlay.png
    │   └── <custom overlay>.png
    ├── sounds/
    │   ├── car_lock.wav
    │   ├── car_unlock.wav
    │   ├── door_lock.wav
    │   ├── door_unlock.wav
    │   ├── car_hack.wav
    │   └── parking_beep_loop_lower.wav
    ├── locations.xml
    └── vehicles/
        └── <profile ID>.xml
```

## Notes

- On first start default values are written to the INI; the mod also adds missing keys to an existing file.
- Vehicle configurations are assigned via a stable profile ID. When adopting an existing vehicle, model and licence plate are matched; the runtime handle is only used for management in memory. Excluded licence plates are listed in the INI.
- Missing folders and files are created by the mod itself on start. Custom audio files can replace the included WAV files in the `sounds` folder.
- When a vehicle service is selected, the mod sets a coloured route to the destination; the colour distinguishes the four service types. "Reset service" removes route and destination.
- After a game update, ScriptHookV and ScriptHookVDotNet Enhanced must match the new game version.
