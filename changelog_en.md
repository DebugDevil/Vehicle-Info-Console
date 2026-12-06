# Changelog – VehicleInfoConsole

**Status:** 0.22.3 (05 December 2026)  
**Basis for comparison:** DriverInfoSystem 1.1.8  
**Character:** VehicleInfoConsole is the ported and considerably extended successor of DriverInfoSystem. It is not a mere version update, but a new mod with a new interface, a new data model, a new configuration folder and a different technical foundation.

German original: [Changelog.md](Changelog.md)

The complete version history with all intermediate steps is kept in the project as `info/Versionshistorie.md`. The current feature set is documented in [Description (German)](Beschreibung.md) and [description_en.md](description_en.md).

## Overview

- Migration from ScriptHookVDotNet2 to **ScriptHookVDotNet Enhanced / ScriptHookVDotNet3**.
- Support for **GTA V Legacy and GTA V Enhanced**.
- New name and new data folder: **VehicleInfoConsole** instead of DriverInfoSystem.
- New German interface.
- Vehicle management with a stable profile ID instead of handle-based file names.
- Existing vehicles are adopted on start, after a script reload and when loading a savegame instead of being spawned twice.
- New vehicle services with 74 locations, routes and map blips (petrol stations, repair services, car washes and workshops).
- In-game marker editor with F9.
- Extensive new vehicle features and displays.

## Highlights compared to DriverInfoSystem

VehicleInfoConsole is not a mere port of DriverInfoSystem 1.1.8. Parking sensors and indicators in particular show the difference: simple add-on functions became independent systems with their own detection, operation and configuration.

### Parking sensors: from distance measurement to an assistance system

**DriverInfoSystem 1.1.8 (basis):** Two measuring rays at the rear of the vehicle with a fixed radius and a fixed close range; only the collision surface was measured. Beep and continuous tone were hard-wired, there was no configuration.

**VehicleInfoConsole:**
- Three measuring rays (left, right, centre) instead of two; narrow obstacles and motorcycles are also detected in the centre.
- Measuring radius reduced from 25 cm to 10 cm so that the ray start no longer "eats up" the last centimetres.
- Additional, synchronous distance measurement to vehicles via their model dimensions (bounding box). The continuous tone therefore comes before contact even with parked cars, although their collision hull lies clearly behind the visible bumper.
- 150 ms carry-over against flickering caused by the asynchronous raycast.
- Faster beep sequence down to 150 ms; continuous tone from 15 cm.
- Range (`PARKING RANGE`, default 1.8 m) and continuous-tone distance (`PARKING CONTINUOUS DISTANCE`, default 0.15 m) configurable in the INI.
- Beeps without holding the reverse/brake key as long as reverse gear is engaged; now silent in the pause menu.
- Sound from the included WAV files with fallback to the version embedded in the DLL (can simply be replaced by your own sound in the folder).

### Indicators: from a simple flashing display to a direction-dependent indicator system

**DriverInfoSystem 1.1.8 (basis):** Simple indicator function with automatic cancellation.

**VehicleInfoConsole:**
- Real vehicle indicators left/right via the game natives, independent of the hazard lights.
- Controller: D-pad up/down; keyboard: left/right arrow.
- Pressing the same side again switches off, the other side changes the direction.
- Automatic cancellation via the actual steering angle in degrees: armed from 6° in the indicator direction, off below 2°, with a 150 ms minimum run time. This works the same with controller, keyboard and steering wheel.
- Sign calibration via the yaw rate so that cancellation triggers on the correct side regardless of the engine's convention.
- Can be switched on and off in the sensors menu, saved per vehicle (`USE INDICATORS`, default OFF).
- Deactivated while the GUI is open and while the vehicle is not standing on all wheels.

## Fixes

- RB+A also adopts open, non-alarmed vehicles and locks them.
- The walk-away alarm re-arms after a remote control action.
- The list of saved vehicles stays up to date when deleting; "Remove all vehicles" also covers vehicles that appeared in the meantime.
- Restoration loads models over several frames and no longer blocks the mod.
- The airbag is measured again on every entry.
- Driving into a service deletes neither its own route nor the GPS waypoint; "All" blips remain until a manual selection.
- Cruise control and distance display no longer depend on the fuel gauge, but remain hidden when the minimap is missing.
- Service colours are defined centrally; markers, rings, cones and service bars use the same values.
- Time, zone and INI processing are protected against invalid values and encoding loss.

## Added

### Vehicle management and persistence

- **Stable profile ID** per vehicle configuration. The runtime handle is no longer part of the saved identity.
- XML files are saved as `<profile ID>.xml`.
- Automatic migration of older handle-based file names to the profile ID.
- **Adoption of existing vehicles** instead of double spawning:
  - on game start,
  - after a script reload (Insert),
  - when loading a savegame,
  - when the vehicle is already present in the world.
- Matching via model and licence plate, additionally via the profile ID.
- Adoption of the current player vehicle has priority.
- **Auto-unlock** for vehicles that were locked automatically by walking away.
- **Regular saving of position and state** while driving.
- **INI and data folder** reliably located in the `scripts` folder; the AppData assembly cache is ignored.
- **INI note on boolean values** directly in the header.
- Cleanup of duplicate configurations when loading.
- Automatic deletion of `.tmp`, `.bak` and `.del` files that are no longer needed.
- Atomic writing of the XML files via temporary files and backup copies.
- Quarantine for corrupted XML files (`.bad`).
- Configuration folder relative to the DLL; the mod therefore works in any script folder.

### Interface and controls

- New German interface with its own UI kit.
- Main menu with:
  - system settings,
  - vehicle features,
  - vehicle services,
  - controls,
  - saved vehicles.
- Uniform settings menus with ON/OFF and multiple choice.
- Colour schemes: yellow as default, plus red, purple, green, grey, brown, black, blue and custom.
- Configurable units (metric/imperial), time format (12h/24h) and time source (game/system).
- Animated backgrounds, can be switched off.
- Splash screen once per real calendar day.
- Footer with native GTA input tokens that switch automatically between controller and keyboard.
- Controls menu with six simultaneously visible control lines, two columns and scrolling.
- Vehicle list with ID, vehicle, licence plate, mileage, fuel level, zone and street.
- Vehicle list with seven clearly separated detail lines.
- "Delete vehicle" and "Remove all vehicles" with a confirmation prompt.
- Custom overlay graphic, preferably from `overlay/vic_overlay.png`, with an embedded replacement copy.
- **Overlay selection** in the system settings: all PNG files from `VehicleInfoConsole/overlay/` are selectable; the selection is applied immediately and saved as `OVERLAY`.

### Vehicle features

- Alarm system with walk-away alarm, configurable distance, flashing lights and optional sound.
- Automatic door locking from a configurable speed.
- Quick unlock via handbrake + B or Space + X.
- Door markers at the driver and passenger door, dimmable at night.
- Comfort lighting after getting out and optionally when unlocking.
- Comfort control for convertibles (outside the vehicle): open/close the roof with a held key combination.
- Ambient lighting with colour, brightness, switch-on time and fade.
- Parking sensors with three measuring rays, detection of vehicles via their model dimensions, a short beep and a continuous tone at close range (details under "Highlights compared to DriverInfoSystem").
- Airbag simulation.
- Door-open warning with a Ford tone after 10 seconds and then every 4 seconds.
- Indicators with automatic cancellation via the steering angle, operated via D-pad or arrow keys.
- Distance sensor/brake assist with HUD warning bar.
- Cruise control via A/Enter from 29 km/h, deactivation via brake or handbrake.
- Electric cars without fuel consumption and with the display "Electric".
- Fuel system with fuel gauge, range consumption, low level and flashing warning.
- Shared status display for fuel, vehicle condition and dirt level.
- Display of dirt level and vehicle condition in the vehicle information.
- Trip information: total distance, total time, trip distance, trip time, top speed, average speed, most visited zone, current zone, main and cross street.
- "Reset trip" with confirmation.
- Saving and restoring of:
  - position and orientation,
  - paint and custom paint colours,
  - wheels, attachments and variants,
  - extras and toggle mods,
  - livery,
  - licence plate,
  - radio,
  - fuel level and tank volume,
  - electric status,
  - dirt level,
  - condition of body, engine and tank,
  - roof state, locking and alarm system,
  - ambient light, comfort light, parking sensors, airbags, door warning, indicators, distance sensor and cruise control.

### Vehicle services and locations

- 74 vehicle destinations:
  - petrol stations,
  - car services,
  - workshops,
  - car washes.
- "Nearest" mode with coloured route and waypoint.
- "All" mode with map blips for all locations.
- Blips with a common name per service and cycling in the map list.
- "Reset service".
- Green, blue, orange and pink markers (with pulsing rings and light column) and routes (colours freely selectable).
- Classic ground cones selectable via `MODERN MARKERS`.
- Refuelling with a filling fuel gauge.
- Car service with repair including windows, lights and bumpers.
- Car wash with water mist, decreasing dirt level, cooldown and minimum dirt.
- Workshop as orientation; customisation takes place in the game as usual.

### Marker editor

- F9 opens and closes the marker editor.
- Fixed control bar on the left edge of the screen.
- The nearest location is preselected on opening.
- Select locations, switch categories and move markers.
- Teleport to the selected location.
- Create new main locations and new fuel pumps.
- Fuel pumps are numbered automatically and assigned to the main location.
- Only self-created markers can be deleted.
- Saved in `locations.xml`.
- When moving: WASD/left stick, Shift for larger steps, A applies, B discards.

### Configuration and maintenance

- INI with a fixed section order and short comments.
- Missing keys are added when loading.
- Boolean values accept `true`/`false`, `1`/`0`, `ja`/`nein`, `an`/`aus`, `on`/`off`.
- Header with mod name, version, creation date and date of the last addition.
- Separate sections for system, settings, doors, alarm, comfort light, ambient light, sensors, safety, fuel, custom UI colours and excluded licence plates.
- Three separate flash times for unlocking (flash duration 1, flash pause, flash duration 2).
- Configurable marker height, marker position and service colours.
- Automatic log size limit with an `.old` file.
- Custom sound files in the `sounds` folder with an embedded fallback.
- Detailed error logs instead of a game crash for typical errors.

## Changed

- **Name:** DriverInfoSystem → **VehicleInfoConsole**.
- **Data folder:** `scripts\DriverInfoSystem` → `VehicleInfoConsole` next to the DLL.
- **Target framework:** .NET Framework 4.5.2 → **.NET Framework 4.8**.
- **Script API:** ScriptHookVDotNet2 → **ScriptHookVDotNet3 / Enhanced**.
- **Vehicle management:** `HackedCar` → `ManagedVehicle`.
- **On-board computer:** `DISComputer` → `VehicleComputer`.
- **Configuration:** `VehicleConfig`/`GTAVehicleConfig` → `VehicleProfile`/`VehicleState`.
- **Door markers:** `HCDoorMarker` → `DoorMarker`.
- **Menus:** `PersistentVehiclesMenu` → `SavedVehiclesMenu`, `GMHLMenu` → `ComfortLightingMenu`, `AmbilightsMenu` → `AmbientLightsMenu`.
- **Location search:** external WorldGuide DLL → `ServiceLocationGuide` with a static list.
- **Storage:** GTA decorators → XML files with a profile ID.
- **Vehicle files:** handle-based file names → stable GUID file names.
- **Vehicle list:** handle display → profile ID and seven detail lines.
- **Fuel gauge:** percentage is calculated from the current level and the saved tank volume.
- **Fuel, cruise control and distance display:** hidden together when the minimap is hidden.
- **GUI animation:** opening/closing only after the animation has finished; no flickering on fast toggling.
- **Auto-lock/unlock:** no longer affects the engine state; only locking with the key stops the engine, depending on the comfort lighting.
- **INI order:** `[SETTINGS]` first, then `[FUEL]` and the GUI sections alphabetically; `[CUSTOM UI COLOURS]` and the excluded vehicles at the very bottom.
- **INI defaults:** metric, flash lights/door warning/indicators/ambient off, cruise control on, service colours on, status interval 10 seconds.
- **Tank volume:** now saved in addition to the level.
- **Dirt level:** additionally written and rounded when saving periodically.
- **Vehicle spawn:** existing vehicles are adopted; a new one is only created if none is present.
- **Spawn messages:** exact indication of vehicle, licence plate and reason instead of a generic message.
- **Controls menu:** all key combinations for keyboard and controller, as well as the option to reload the INI without performing a script reset.
- **UI colour scheme:** yellow is the default; eight fixed accent schemes plus custom.
- **Input hints:** native GTA tokens and automatic controller/keyboard switching.
- **Service destinations:** complete static list instead of an external WorldGuide query.
- **Service actions:** refuelling, washing and repairing run without getting out and with a progress display; the hint states the reason directly when there is no need, and completions are reported with mod name and version. All three actions use the same service cooldown.
- **Marker cone:** `MARKER CONE POSZ` defaults to `-1.8`.
- **Vehicle state:** paint, mods, extras, radio, fuel, dirt and settings are saved completely.
- **Error handling:** crash protection, ModLog, quarantine and atomic file operations.
- **Version scheme:** new independence with `0.x` versions instead of continuing the old `1.x` line.

## Fixed

- **Duplicate vehicles after Insert/script reload:** the vehicle that is already present is now adopted instead of being spawned again at the old location.
- **Duplicate vehicles when loading a savegame:** the vehicle from the savegame is recognised and adopted.
- **Duplicate vehicles due to outdated positions:** matching is done via model, licence plate and profile ID, not only via the saved position.
- **Ghost XMLs:** new profiles that were not adopted are removed; after spawning the file remains with the running vehicle.
- **Duplicate configuration files:** identical model/licence plate combinations are cleaned up.
- **Old handle-based file names:** automatically migrated to the profile ID.
- **Wrong spawn message:** "Spawn moved" was replaced by exact reasons, e.g. blocked location, distance too large or model not loadable.
- **Position after reload/crash:** saved regularly and updated when adopting.
- **Vehicle lost on reappearance:** the model is loaded completely before the vehicle is created.
- **Radio not restored:** station index and station name are saved and set again.
- **Fuel gauge with hidden radar:** hidden; cruise control and distance display now follow the same state.
- **Reloading the INI:** uses the correct script folder; changes to service colours and status interval are applied.
- **GUI flickering:** fast closing and reopening no longer starts overlapping animations.
- **Auto-lock/unlock:** no longer starts or stops the engine.
- **Locking with the key:** stops the engine unless the comfort lighting is still active and its interval is running.
- **Vehicle state and dirt:** saved, restored and shown in the list.
- **Old profiles without tank volume:** show `Fuel: –` instead of a misleading litre value.
- **Collection switch:** A and left/right no longer reset the state in the next frame.
- **Menu selection:** stable vehicle lists without index errors.
- **Marker editor:** saves reliably and releases the player character again.
- **Settings:** saved completely; missing INI keys are added.
- **Fuel calculation on long trips:** protected; errors are logged instead of terminating the game.
- **Service actions:** check level, repair need, dirt and cooldown and show matching hints.
- **Crouching at service markers:** `A`/Enter only triggers the action; crouching and jumping are also blocked during the running action.
- **Service completion:** the notification shows mod name and version in yellow, then in white "Refuelling complete", "Wash complete" or "Repair complete".
- **Marker cone position:** changes to `MARKER CONE POSZ` are applied directly after "Reload INI".
- **Vehicle services:** waypoint and blip are removed when driving in; "All" sets no waypoint.
- **Door markers and door warning:** work reliably after getting out and with an open door.
- **Indicators:** set in time with the tone when locking and unlocking.
- **Parking sensors:** short tone with minimum distance, continuous tone at close range. Distance optimised. Tones fall silent in the pause menu.
- **Comfort light:** retained when locking as long as the configured time is running.
- **Convertible roof:** comfort control opens and closes as a toggle again.
- **Stability:** numerous null, index and resource errors caught.

## Removed

- **External MenuV** as a UI dependency; the interface is now drawn entirely by the mod itself.
- **TouchKeyboardInterface**.
- **GTAVDebugClasses**, debug windows, `cDebugLog` and the old debug configuration list.
- **DecoratorExtensions** and GTA decorators for saving the vehicle state; XML profiles instead.
- **External VehicleExtensions DLL**; the required extensions are now part of the project.
- **External WorldGuide DLL**; the location list is integrated.
- **ScriptHookVDotNet2**; the mod relies on ScriptHookVDotNet3/Enhanced.
- **Handle-based vehicle identity** in XML file names and in the interface.
- **`DeleteOnExit` / MiniGamesExtended special logic** that deleted the vehicle on handbrake + getting out.
- **Old DIS names** such as `HackedCar`, `DISComputer`, `GTAVehicleConfig`, `HCDoorMarker`, `GMHLMenu`, `AmbilightsMenu` and `PersistentVehiclesMenu`.
- **Old debug and post-build paths** from the Visual Studio era.
- **Old decorator and debug dependencies** and helper classes no longer needed.
- **Old handle-based deletion and search logic** for vehicle files.

## Compatibility and notes

- **DriverInfoSystem 1.1.8 configurations are not migrated automatically.** The mod works with the new `VehicleInfoConsole` folder and the new XML data model. The old `DriverInfoSystem.ini` is not read either; the settings are created anew in the new folder.
- **VehicleInfoConsole profiles before 0.18.0** are migrated to the stable profile ID. If the tank volume is missing in such an old profile, the list shows `Fuel: –`. The profile can be deleted in the menu or updated by saving the vehicle again.
- **Duplicate vehicles that already exist physically** in a savegame are not deleted automatically. The XML duplicates are cleaned up, and new duplicates should no longer occur. An old copy in the savegame may have to be removed manually once.
- **Requirements:** GTA V Legacy or Enhanced, ScriptHookV, ScriptHookVDotNet Enhanced with `ScriptHookVDotNet3.dll`, .NET Framework 4.8.
- **Data folder:** `VehicleInfoConsole` in the `scripts` folder with `VehicleInfoConsole.ini`, `VehicleInfoConsole.log`, `vehicles`, `sounds` and `overlay`.
- **Output:** the finished DLL and the accompanying files are located under `outputs/`.

## Further documentation

- [Beschreibung.md](Beschreibung.md) – current feature set and configuration (German)
- [description_en.md](description_en.md) – current feature set and configuration (English)
