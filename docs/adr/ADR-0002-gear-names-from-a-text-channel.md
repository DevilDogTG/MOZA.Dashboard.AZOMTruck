# ADR-0002: Show the gear names SimHub reads from the game through a built-in text channel

**Date:** 2026-12-18
**Status:** accepted (supersedes ADR-0001 for the gear only); revised 2026-12-20, see Revision
**Deciders:** Supawat Tanmanee (maintainer)

## Context
ADR-0001 kept every channel numeric and worked the gear letters out in the `.mzdash`: `C1`/`C2` crawlers guessed
from a 13 or 14-speed box, `DD`/`OD` from the top gear's ratio (`GearRatioType`). That guess is not what the trucks'
own dashboards show. The Scania Opticruise OD box names its gears `C 1..12 OD`; the guess showed `C1 C2 1..10 DD OD`.
No truck dashboard in the game shows `DD`.

SimHub 9.13.12 publishes `DataCorePlugin.GameData.GearDisplayName`: the gear as the truck's dashboard names it. It
comes from the user's corrections in SimHub's ETS2/ATS settings (Gear names), then SimHub's built-in list of
gearboxes, then plain numbers with `R` or `R1..Rn`. The text cannot reach the wheel through the built-in `Gear`
channel (an integer: the MOZA plugin turns `"R"` into -1, `"N"` into 0 and any other text into 0) or through a
borrowed channel (numeric only).

The MOZA plugin's catalog has built-in string channels. It sends them every 250 ms when their text changes,
starting from the first non-empty value, and applies the dashboard's mapping set to them like any other channel.

## Options Considered

### Option B: Carry `GearDisplayName` in a built-in text channel
Map `VehicleTag1` to `DataCorePlugin.GameData.GearDisplayName` and show its text.
- **Pros:** the wheel shows exactly what the truck's dashboard shows, including the user's own Gear names
  corrections; the dashboard's gear logic goes.
- **Cons:** the channel name says nothing about gears (the README mapping table documents it); a text channel
  updates every 250 ms at most; needs SimHub 9.13.12.

### Option C: Keep the numeric channels and the guess
- **Pros:** nothing to change; works with any SimHub.
- **Cons:** keeps showing the wrong names on gearboxes the guess does not fit.

### Option D: A numeric code channel decoded in the dashboard
Encode the name as a number in a `js:` mapping (kind and gear number) and decode it in the `.mzdash`.
- **Pros:** stays within ADR-0001.
- **Cons:** covers only the name patterns the code knows, not arbitrary corrections; logic on both sides.

## Decision
Option B (maintainer, 2026-12-18: "Option B, text channel"): the gear is the text SimHub reads from the game,
carried by `VehicleTag1`, because only a text channel can carry the names the trucks actually use. ADR-0001 still
holds for every other piece of text on the dashboard.

## Consequences
**Easier:** the gear matches the game and Trucker Information 2.6.0, and a wrong name is corrected in SimHub's
Gear names panel, not in the dashboard. `ForwardGearCount` and `GearRatioType` are no longer needed.

**Harder:** the dashboard needs SimHub 9.13.12 and the `VehicleTag1` mapping in both games' `AZOM Truck` sets.
Without it, `Current gear number` shows SimHub's default names from `Gear` (`N`, `R` or `R1..Rn`, the number).
Each of the two gear elements reads one driving channel, so they keep working whether the wheel re-evaluates a
binding for every channel it read or only for the first.

**Follow-up:** check the gear on the wheel in ETS2 and ATS (listed and unlisted trucks, reverse, crawler, OD).

## Revision (2026-12-20)
In game the Scania Opticruise OD gearbox showed `13` where the truck shows `12`. SimHub's list of gearbox names never
applies: it compares truck ids exactly, and the game reports them with a `vehicle.` prefix (`vehicle.scania.r_2016`
against the list's `scania.r_2016`; still so in SimHub 9.13.13). So `GearDisplayName` gives plain numbers for every
truck unless the user names its gears in SimHub's Gear names panel.

The game names gears from each gearbox's data: `crawls` (one crawler gear `C`, two `C1` `C2`) and, on the Scania OD
box only, `transmission_names` (`C 1..12 OD`); telemetry carries neither. In ETS2 and ATS 1.62 every gearbox with
crawler gears has 13 or 14 forward gears and is told apart by its first ratio and the game.

The maintainer chose "our own rule" (over the old guess, SimHub's names, or a DevDogs plugin reading the game files):
`VehicleTag1` stays the text channel, but its mapping is now a `js:` formula shared with Trucker Information 2.6.1.
SimHub's `GearDisplayName` wins when it differs from the plain number (a correction, or SimHub's list once fixed);
otherwise the rule names crawler gears from the gear count, first ratio and game. It matches all 376 gearboxes of both
games. A gearbox added later, or a mod, gets the plain numbers past any crawler gears the rule recognises, until it is
named in SimHub.
