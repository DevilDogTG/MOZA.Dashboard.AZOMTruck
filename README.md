# MOZA Dashboard: AZOM Truck

A 780x248 single-screen MOZA dashboard for the W17 wheel display in Euro Truck Simulator 2 and American Truck
Simulator: speed, cruise control, navigation speed limit, RPM, gear (named as on the truck) and gearbox type, fuel and range,
oil and water temperatures, air pressure, warning lights, truck and trailer damage, axle lift, game clock and rest time.

It carries the information of the SimHub dashboard
[Trucker Information](https://github.com/DevilDogTG/SimHub.Dashboards.TruckerInfomation) in a smaller layout: the top
bar indicators, the damage section, the gear names, the units and the oil and air gauges follow it.

![AZOM Truck](src/AZOM%20Truck/1.png)

## Requirements

- MOZA Pit House, with a wheel that has the W17 display (the dashboard targets `W17 Display`, hardware
  `RS21-W17-HW RGB-DU-V11`)
- ETS2 or ATS telemetry reaching the wheel as `v1/gameData/*` channels, through the MOZA SimHub plugin with the
  [channel mappings](#channel-mappings) below
- Optional: the [DevDogs Truck Simulator](https://github.com/DevilDogTG/SimHub.Plugins.TruckSimulator) SimHub plugin
  1.2.0 or later, for the AUTO high beam icon (`AutoHighBeam`). Without it the high beam icon shows plain On.
- Optional: the same plugin 1.5.0 or later, for values in the game's units (the `Units...` channels). Without it the
  dashboard shows metric units.
- Optional: the same plugin 1.18.0 or later, for the air gauge's full tank per truck model (`AirPressureMax`) and for
  hiding the air gauge in a vehicle with no air system (`NoAirSystem`). Without it see [Oil and air](#oil-and-air).

## Units

As in Trucker Information, the speed, speed limit, cruise speed, fuel range, fuel in the tank and the oil and water
temperatures follow the game's Regional settings (Options): mph and miles, US or imperial gallons, °F. The plugin
reads them from the loaded profile and publishes a factor for each; the `Units...` channels carry those factors and
the dashboard multiplies by them. A `Units...` channel that is not mapped counts as metric. The gauges and the warning
thresholds stay metric, so a gauge reads the same whatever the units.

## Gear

As in Trucker Information, the gear is named the way the truck's own dashboard names it: crawler gears `C` (one) or
`C1` `C2` (two), then `1`, `2`...; `OD` on Scania's Opticruise overdrive gearbox; `R` or `R1`, `R2`... for reverse.
The game keeps these names in each gearbox's data, not in telemetry, so the `VehicleTag1` mapping (JavaScript, below,
the same rule as Trucker Information's) recognises the gearboxes that have crawler gears by their gear count and first
ratio (every gearbox in ETS2 and ATS 1.62). A name set in SimHub's ETS2/ATS game settings (Gear names, SimHub 9.13.12
or later) takes precedence, for a modded gearbox for example. The built-in text channel `VehicleTag1` carries the name
to the wheel, which shows it as it is (text channels update up to four times a second). While `VehicleTag1` is not
mapped, the dashboard shows plain names from the `Gear` number instead. Why a text channel:
[ADR-0002](docs/adr/ADR-0002-gear-names-from-a-text-channel.md).

## Oil and air

As in Trucker Information, the oil temperature gauge runs from 40 to 150 °C (the game's own ATS oil gauges run 38-149
°C), so normal running sits mid-gauge. The game gives no oil temperature warning, so the dashboard sets its own: the
Hot icon, the gauge's red colour and the Caution warning come on above 120 °C, and the Caution light turns critical
above 130 °C.

The air pressure gauge runs from the truck's emergency brake level (`AirPressureMin`; an empty gauge means the brakes
lock) to its full tank (`AirPressureMax`). The game does not report how much the tank holds, so the DevDogs plugin
learns it for each truck model and keeps it after SimHub restarts (`Air.TankMax`, plugin 1.18.0 or later). With an
older plugin the mapping starts at the game's own tank (ETS2 10 bar, ATS 8.5 bar) and grows to the highest pressure
seen on the truck while SimHub runs. In a vehicle with no air system (the ATS Road Trip cars) `NoAirSystem` hides the
gauge and the air warning icons and keeps air out of the Caution light. While these channels are not mapped, the
gauge starts at 0, its full scale is 145 psi and the air shows as before.

## Channel mappings

The plugin feeds each `v1/gameData/<name>` channel from a SimHub property or formula. Built-in channels have a plugin
default; custom ones show nothing until they are mapped. The plugin keeps a mapping set for this dashboard
(`AZOM Truck`) and starts a new set from its ETS2 master defaults, so keep every mapping in the master defaults. A
channel that a newer version adds is not copied into a set that already exists: map it in the `AZOM Truck` set as
well. A borrowed (custom) channel is numeric only, so text is worked out in the dashboard, not in a mapping
([ADR-0001](docs/adr/ADR-0001-compute-display-text-in-the-dashboard.md)); the gear name is the one exception, carried by
the built-in text channel `VehicleTag1`.

The plugin keeps the dashboard choice and the mapping set per game profile, so setting up ETS2 does not set up ATS.
If the ATS profile does not use the AZOM Truck dashboard or has no `AZOM Truck` set, only the built-in channels reach
the wheel in ATS and every custom channel stays at 0: the values stay metric and the custom fields stay empty. Give
the ATS profile the AZOM Truck dashboard and the same mappings as ETS2.

Paths are relative to `DataCorePlugin.GameRawData.`, except those that start with a plugin's name
(`DataCorePlugin.GameData.`, `DDTruckPlugin.`).

| Channel | Kind | Mapping |
|---|---|---|
| `AirPressure` | built-in | `TruckValues.CurrentValues.MotorValues.BrakeValues.AirPressure` |
| `AirPressureCritical` | custom | `TruckValues.CurrentValues.DashboardValues.WarningValues.AirPressureEmergency` |
| `AirPressureMax` | custom | JavaScript, below |
| `AirPressureMin` | custom | `isnull([TruckValues.ConstantsValues.WarningFactorValues.AirPressureEmergency], 0)` |
| `AirPressureWarning` | custom | `TruckValues.CurrentValues.DashboardValues.WarningValues.AirPressure` |
| `AutoHighBeam` | custom | `isnull([DDTruckPlugin.Lights.AutoHighBeam], false)` |
| `BatteryVoltageWarning` | custom | `TruckValues.CurrentValues.DashboardValues.WarningValues.BatteryVoltage` |
| `BeaconLight` | built-in | `TruckValues.CurrentValues.LightsValues.Beacon` |
| `Brake` | built-in | plugin default |
| `CruiseControlSpeedKmh` | custom | `TruckValues.CurrentValues.DashboardValues.CruiseControlSpeed.Kph` |
| `DamageCabin` | custom | `[TruckValues.CurrentValues.DamageValues.Cabin] * 100` |
| `DamageCargo` | custom | `[TrailerValues01.DamageValues.Cargo] * 100` |
| `DamageChassis` | custom | `[TruckValues.CurrentValues.DamageValues.Chassis] * 100` |
| `DamageEngine` | custom | `[TruckValues.CurrentValues.DamageValues.Engine] * 100` |
| `DamageTrailer` | custom | `[TrailerValues01.DamageValues.Body] * 100` |
| `DamageTrailerTyre` | custom | `[TrailerValues01.DamageValues.Wheels] * 100` |
| `DamageTransmission` | custom | `[TruckValues.CurrentValues.DamageValues.Transmission] * 100` |
| `DamageTyre` | custom | `[TruckValues.CurrentValues.DamageValues.WheelsAvg] * 100` |
| `DifferentialLock` | custom | `TruckValues.CurrentValues.DifferentialLock` |
| `ElectricEnabled` | custom | `TruckValues.CurrentValues.ElectricEnabled` |
| `EngineBrake` | built-in | `TruckValues.CurrentValues.MotorValues.BrakeValues.MotorBrake` |
| `Fuel` | built-in | `TruckValues.CurrentValues.DashboardValues.FuelValue.Amount` |
| `FuelCapacity` | built-in | `TruckValues.ConstantsValues.CapacityValues.Fuel` |
| `FuelRange` | built-in | `TruckValues.CurrentValues.DashboardValues.FuelValue.Range` |
| `GameClockHH` | custom | `format([TimeAbsolute],'hh')` |
| `GameClockMM` | custom | `format([TimeAbsolute],'mm')` |
| `Gear` | built-in | `TruckValues.CurrentValues.DashboardValues.GearDashboards` |
| `GearboxTypeAutomatic` | custom | `[TruckValues.ConstantsValues.MotorValues.ShifterTypeValue]='Automatic' or [TruckValues.ConstantsValues.MotorValues.ShifterTypeValue]='Arcade'` |
| `GearboxTypeHShifter` | custom | `[TruckValues.ConstantsValues.MotorValues.ShifterTypeValue]='HShifter'` |
| `GearboxTypeSequential` | custom | `[TruckValues.ConstantsValues.MotorValues.ShifterTypeValue]='Manual'` |
| `HazardLight` | custom | `TruckValues.CurrentValues.LightsValues.HazardWarningLights` |
| `HighBeamLight` | built-in | `TruckValues.CurrentValues.LightsValues.BeamHigh` |
| `LBlinker` | built-in | `TruckValues.CurrentValues.LightsValues.BlinkerLeftOn` |
| `LowBeamLight` | built-in | `TruckValues.CurrentValues.LightsValues.BeamLow` |
| `NavigationSpeedLimit` | built-in | `NavigationValues.SpeedLimit.Kph` |
| `NoAirSystem` | custom | `if(isnull([DDTruckPlugin.Air.HasAir], true), 0, 1)` |
| `OilPressureWarning` | custom | `TruckValues.CurrentValues.DashboardValues.WarningValues.OilPressure` |
| `OilTemperature` | custom | `TruckValues.CurrentValues.DashboardValues.OilTemperature` |
| `ParkLight` | custom | `TruckValues.CurrentValues.LightsValues.Parking` |
| `ParkingBrake` | built-in | `TruckValues.CurrentValues.MotorValues.BrakeValues.ParkingBrake` |
| `RBlinker` | built-in | `TruckValues.CurrentValues.LightsValues.BlinkerRightOn` |
| `RestTimeHH` | custom | `format([CommonValues.NextRestStop.Time], 'hh')` |
| `RestTimeLeft` | custom | `CommonValues.NextRestStop.Minutes` |
| `RestTimeMM` | custom | `format([CommonValues.NextRestStop.Time], 'mm')` |
| `RetarderLevel` | built-in | `TruckValues.CurrentValues.MotorValues.BrakeValues.RetarderLevel` |
| `ReverseGearCount` | custom | `TruckValues.ConstantsValues.MotorValues.ReverseGearCount` |
| `Rpm` | built-in | `Drivetrain.EngineRpm` |
| `SpeedKmh` | built-in | `TruckValues.CurrentValues.DashboardValues.Speed.Kph` |
| `Throttle` | built-in | plugin default |
| `TrailerAttached` | custom | `TrailerValues01.Attached` |
| `TrailerAxleLifted` | custom | `TruckValues.CurrentValues.TrailerLiftAxleIndicator` |
| `TruckAxleLifted` | custom | `TruckValues.CurrentValues.LiftAxleIndicator` |
| `UnitsDistanceFactor` | custom | `isnull([DDTruckPlugin.Units.DistanceFactor], 1)` |
| `UnitsFahrenheit` | custom | `isnull([DDTruckPlugin.Units.Fahrenheit], false)` |
| `UnitsSpeedFactor` | custom | `isnull([DDTruckPlugin.Units.SpeedFactor], 1)` |
| `UnitsVolumeFactor` | custom | `isnull([DDTruckPlugin.Units.VolumeFactor], 1)` |
| `VehicleTag1` | built-in | JavaScript, below (text) |
| `WaterTemperature` | custom | `TruckValues.CurrentValues.DashboardValues.WaterTemperature` |
| `WaterTemperatureWarning` | custom | `TruckValues.CurrentValues.DashboardValues.WarningValues.WaterTemperature` |
| `Wipers` | built-in | `TruckValues.CurrentValues.DashboardValues.Wipers` |

`VehicleTag1` is the gear's name, worked out SimHub-side by the same rule as Trucker Information's gear: SimHub's
`GearDisplayName` when it holds a name of its own (a Gear names correction), else crawler gears from the gear count,
the first gear ratio and the game, else the plain number. Its mapping, in full:

```text
js:var t = 'DataCorePlugin.GameRawData.TruckValues.'; var gear = $prop(t + 'CurrentValues.DashboardValues.GearDashboards'); if (gear === null || gear === undefined) return ''; var rev = $prop(t + 'ConstantsValues.MotorValues.ReverseGearCount') || 0; var plain = gear == 0 ? 'N' : (gear < 0 ? (rev == 1 ? 'R' : 'R' + (-gear)) : String(gear)); var named = $prop('DataCorePlugin.GameData.GearDisplayName'); if (named !== null && named !== undefined && String(named) !== '' && String(named) !== plain) return String(named); if (gear <= 0) return plain; var fwd = $prop(t + 'ConstantsValues.MotorValues.ForwardGearCount') || 0; var first = $prop(t + 'ConstantsValues.MotorValues.GearRatiosForward01') || 0; var crawls = 0; if (fwd == 14) { if (Math.abs(first - 20.81) < 0.005) { if ($prop('DataCorePlugin.CurrentGame') == 'ETS2') return gear == 1 ? 'C' : (gear == 14 ? 'OD' : String(gear - 1)); } else if (Math.abs(first - 13.28) >= 0.005) { crawls = 2; } } else if (fwd == 13 && Math.abs(first - 19.38) < 0.005) { crawls = 1; } if (gear <= crawls) return crawls == 1 ? 'C' : 'C' + gear; return String(gear - crawls);
```

`AirPressureMax` is the air gauge's full scale in psi, as in Trucker Information: the DevDogs plugin's `Air.TankMax`
(the tank it learned for this truck model) when there is one, else the game's own tank (ETS2 145.04, ATS 123.28) or
the highest reading seen on the current truck, whichever is higher. Readings of 250 and above are ignored as glitches.
The dashboard shows the air pressure as a share of the span from `AirPressureMin` to it, and takes 145.04 when the
channel is not mapped. Its mapping, in full:

```text
js:var tank = $prop('DDTruckPlugin.Air.TankMax'); if (tank != null && tank > 0) return tank; var truck = $prop('DataCorePlugin.GameRawData.TruckValues.ConstantsValues.Id') || ''; var p = $prop('DataCorePlugin.GameRawData.TruckValues.CurrentValues.MotorValues.BrakeValues.AirPressure') || 0; var peaks = typeof root === 'undefined' ? {} : (root['airPeaks'] = root['airPeaks'] || {}); var peak = peaks[truck] || 0; if (p > peak && p < 250) { peak = p; peaks[truck] = peak; } var floor = $prop('DataCorePlugin.CurrentGame') == 'ATS' ? 123.28 : 145.04; return Math.max(floor, peak);
```

## Layout

| Path | What it is |
|---|---|
| `src/AZOM Truck/AZOM Truck.mzdash` | The dashboard: pretty-printed JSON, so it diffs as text |
| `src/AZOM Truck/1.png` | The preview image Pit House shows |
| `src/AZOM Truck/Resource/MD5/` | Every image the dashboard uses, named by the MD5 of its content |

Release `.mzdash` files are not tracked; they are attached to GitHub releases.

## Editing with Dashboard Studio

Edit in MOZA Dashboard Studio, save so that `src/AZOM Truck/` holds the result, and commit from the repo.

- Studio copies each imported image into `Resource/MD5/` under its hash, so changing an image adds a new file.
  Delete the old file only once no `MD5/...` entry in the `.mzdash` `imageResources` list names it.
- `lastModified` in the `.mzdash` changes on every save, so expect that line in every diff.
- The wheel updates a binding only for the channels its first evaluation read. A binding that combines channels
  must therefore read all of them every time, before any `&&`, `||`, `?:` or `if`: pass them as arguments to an
  arrow function, the channel that changes most first:

  ```js
  ((on, electric) => electric > 0 && on > 0)(Number(Telemetry.get("v1/gameData/LowBeamLight").value), Number(Telemetry.get("v1/gameData/ElectricEnabled").value))
  ```

  Written inline as `electric > 0 && on > 0` and loaded with the electrics off, it never reads the light channel,
  and the icon freezes at whatever it showed when the electrics came on. That is how the light icons and the
  caution stuck on in 1.2.0 and in early 1.2.1 testing.
- The off-screen `Data <name>` labels below the canvas (y 300 and down) bind channels plainly
  (`Telemetry.get("v1/gameData/<name>").value` as the whole first method), so every channel the logic uses is read
  as soon as the dashboard loads. Without them 1.2.0 lost the gear's crawler and DD/OD text. Add one when new logic
  reads a channel nothing else binds plainly, and never delete them as leftovers: remove one only with the last logic
  that reads its channel (1.5.0 removed `ForwardGearCount` and `GearRatioType` with the old gear logic).
- In calculations, read `.value` (not `?.value`) and test on/off channels with `Number(x) > 0`, not `!!x`, which is
  true for the text `"0"`.

Unlike the SimHub dashboard repos there is no link script: Pit House's installed copy
(`%LOCALAPPDATA%\MOZA Pit House\_dashes\<id>\AZOM Truck\`) does not keep the `Resource/` folder, so it cannot simply be
pointed at this repo.

## Releasing

Every PR that bumps the version is released once it merges. PRs without a bump are not released.

The version is the `"version"` field at the end of `AZOM Truck.mzdash`, `X.Y.Z`, bumped in the PR that makes the change:

| Bump | When |
|---|---|
| X | A deliberate major release, decided by the maintainer |
| Y (Z resets to 0) | A new feature, or a dependency update: Pit House or the wheel display firmware |
| Z | A fix to something that already exists |
| None | Hidden elements, refactors with no visible change, repo tooling |

The release file is the `.mzdash` on its own: Pit House and the MOZA SimHub plugin both upload a bare `.mzdash`, not
a zip, the same way MOZA ships its built-in dashboards. Copy it from a clean checkout of the merged commit rather than
exporting it from Studio, so it is byte-for-byte what is tracked (a PowerShell `>` redirect of `git show` would
re-encode it):

```powershell
git switch --detach <commit>
git status --short   # must print nothing
Copy-Item "src/AZOM Truck/AZOM Truck.mzdash" "AZOM.Truck.v<version>.mzdash"
git switch main
```

Tag that commit and publish the release with the file attached:

```powershell
git tag -a v<version> <commit> -m "release: v<version>"
git push origin v<version>
gh release create v<version> --title "v<version>" --notes-file <notes.md> --verify-tag "AZOM.Truck.v<version>.mzdash"
```

The release notes state the Pit House version the dashboard was saved with.
