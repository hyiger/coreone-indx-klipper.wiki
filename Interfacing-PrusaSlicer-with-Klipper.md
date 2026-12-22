hyiger · 2026-12-12 · revision 4 (checked against PrusaSlicer 2.9.8, Klipper `9ef7a5b01` and Moonraker `73e8d7976`; see [Revision notes](#revision-notes))

## Overview

PrusaSlicer 2.9.8 uploads G-code to Klipper through its native **Klipper (via Moonraker)** host type, which talks to Moonraker's own API. Moonraker stores the file where Klipper's virtual SD card reads it, and Mainsail or Fluidd can start it. The OctoPrint host type with Moonraker's `[octoprint_compat]` remains an alternative.

The design principle is thin slicer G-code. The slicer's start and end hooks call Klipper macros and pass values such as temperatures, and the printer-specific sequence lives in `printer.cfg`. Responsibilities are split like this:

| Concern | Owner |
| --- | --- |
| Initial bed and nozzle targets | `PRINT_START`, from values the slicer passes |
| Later temperature changes during the print | PrusaSlicer, e.g. `M104`/`M140` at layer 2 when first-layer and other-layer temperatures differ |
| Pressure advance during the purge | `PRINT_START`, set before priming from its PA parameter, else the pressure\_advance in printer.cfg |
| Pressure advance per filament for the print | Filament start G-code, which runs after `PRINT_START` |
| Homing, leveling, purge, park, pause, cancel | The printer's macros |

**Scope of the sample macros.** They assume a single-extruder printer with a rectangular reachable area, a configured Z probe and known offsets. For other machines (toolchangers, delta or other non-rectangular kinematics, gantry leveling), have `PRINT_START` and `PRINT_END` call the printer's existing homing, leveling, purge and park routines. The Core One with INDX on this fork is set up differently: see [Core One with INDX (this fork)](#core-one-with-indx-this-fork).

This guide assumes a working Klipper + Moonraker installation with Mainsail or Fluidd.

## Moonraker and Klipper prerequisites

Klipper plays files from its virtual SD card, so `printer.cfg` needs a `[virtual_sdcard]` section. Its `path` is the directory Klipper reads for file playback, and it must be the directory Moonraker uploads into (typically `~/printer_data/gcodes`):

```ini
[virtual_sdcard]
path: ~/printer_data/gcodes
```

**Authorization.** Use Moonraker's API key by default when API-key access is enabled (`enable_api_key`, on by default). If you deliberately trust the slicer's machine instead, list only that one address, not a whole subnet. Trusted clients get full API access without logging in, and `force_logins` overrides IP-based trust once a Moonraker user exists.

```ini
[authorization]
trusted_clients:
    192.168.1.50
```

**OctoPrint compatibility (optional).** Only the OctoPrint host type and other OctoPrint-API clients, such as Cura with its OctoPrint plug-in, need it. The native Moonraker host type does not.

```ini
[octoprint_compat]
```

## PrusaSlicer physical printer

A physical printer profile holds the connection details, separate from the printer preset that drives slicing.

1. In **Printer Settings**, click the cog next to the printer preset and choose **Add physical printer**.
2. Name it and pick the Klipper printer preset (see Printer profile settings).
3. Set **Host type** to **Klipper (via Moonraker)**. Its **Test** button queries Moonraker's `/server/info`, and uploads go to `/server/files/upload`.
4. In **Hostname, IP or URL**, enter the printer's address, such as `printer.local` behind nginx, or `printer.local:7125` to reach Moonraker directly.
5. **API key:** paste Moonraker's API key. Leave it blank only if this machine's address is in `trusted_clients`; the native client then sends no key header.
6. Click **Test**, then **OK**.

**Alternative:** host type **OctoPrint**, which requires `[octoprint_compat]` in `moonraker.conf`.

**Upload versus print start.** The **Send G-code** button opens the upload dialog. **Upload** stores the file in Moonraker's G-code directory. **Upload and Print** also asks Moonraker to start it, but storing the file and starting the print are separate outcomes:

- If Klipper is busy or the start fails, the file stays stored and nothing prints.
- If `queue_gcode_uploads: True` is set in Moonraker's `[file_manager]` section (it is off by default), a job that could not start is added to the job queue instead.
- Moonraker refuses an upload that would overwrite the file that is printing or paused.

After an upload, check the printer state or the job queue in Mainsail or Fluidd.

## Printer profile settings

Start from a generic or custom printer preset, not a Prusa system preset, so profile updates don't overwrite your changes. Turning off binary G-code matters most: Klipper can't read `.bgcode`, and Prusa-derived presets often enable it.

| Setting | Location | Value for Klipper | Klipper side |
| --- | --- | --- | --- |
| Supports binary G-code | Printer Settings → General | Off | None |
| G-code flavor | Printer Settings → General | Klipper | None |
| G-code thumbnails | Printer Settings → General | `32x32/PNG, 400x300/PNG` | Shown by Mainsail and Fluidd |
| Label objects | Print Settings → Output options | Firmware-specific (PrusaSlicer 2.7.0+) | `[exclude_object]` |
| Emit temperature commands automatically | Printer Settings → Custom G-code | Off. This suppresses only the automatic startup heating; later temperature changes from the slicer remain | Initial heating happens in `PRINT_START` |
| How to apply limits | Printer Settings → Machine limits | Use for time estimate, with values copied from `printer.cfg` | Limits live in `[printer]` |
| Use relative E distances | Printer Settings → General | On | `M83` in `PRINT_START` |
| Use firmware retraction | Printer Settings → General | Off, unless you choose firmware retraction | `[firmware_retraction]` if on |
| Arc fitting | Print Settings → Advanced | Off, or on with Klipper support | `[gcode_arcs]` if on |

Use retraction in the slicer or firmware retraction in Klipper, not both. Mainsail's PrusaSlicer page documents the flavor, thumbnail and object-label settings ([Mainsail](https://docs.mainsail.xyz/slicers/prusaslicer/)).

## Removing Prusa-firmware G-code

Prusa's stock custom G-code targets Prusa firmware and hardware, so most of it should go. Klipper accepts common commands natively, for example G0/G1, G4, G21, G28, G90, G91, G92, M82, M83, M104, M105, M109, M140, M190, M106, M107, M18, M84, M112, M114, M115, M204, M220, M221 and M400. Others need a config section or a macro ([Klipper G-Codes](https://www.klipper3d.org/G-Codes.html)).

| Prusa G-code | Purpose on Prusa firmware | On Klipper |
| --- | --- | --- |
| `M862.x` | Printer model, nozzle and firmware checks | Remove |
| `M555` | Print area for adaptive routines | Remove |
| `G80`, `G29` with Prusa parameters | Mesh bed leveling | `BED_MESH_CALIBRATE` in `PRINT_START` |
| `G76` | PINDA probe temperature calibration (8-bit firmware of the MK3 family; Buddy firmware has no `G76`) | No direct equivalent; follow the target printer's probe setup |
| `M201`, `M203`, `M205` | Machine limits | Remove; limits belong in `[printer]`, or use `SET_VELOCITY_LIMIT` |
| `M900`, `M572` (often in **filament** start G-code) | Linear advance, pressure advance | Corresponding feature: `SET_PRESSURE_ADVANCE ADVANCE=<value>`. Buddy firmware's `M572 S` is in seconds, as Klipper's value is, and can serve as a starting point; what an `M900 K` means depends on the firmware's linear advance version. Calibrate on Klipper for the final value |
| Hardcoded purge line | Sized for a Prusa bed | Move into the printer's purge routine |
| `M601` | Pause | `PAUSE` (needs `[pause_resume]`) |
| `M600` | Color change | An `M600` macro that pauses for a manual swap |
| `M17` | Enable motors | Remove; Klipper enables motors on move |
| `M486` | Object labels | Remove; use firmware-specific labels (`EXCLUDE_OBJECT`) |
| `M73`, `M117` | Progress, display message | Kept; handled by `display_status` |

Check the filament profiles as well as the printer profile. Prusa's filament presets often carry `M900`/`M572` lines in their own start G-code.

## Slicer custom G-code

Each hook is one or two lines that call a macro. PrusaSlicer fills in its placeholders (`[...]`, `{...}`) before upload, and Klipper's macros see only the parameters on the command line.

**Start G-code** (Printer Settings → Custom G-code)

```
SET_PRINT_STATS_INFO TOTAL_LAYER=[total_layer_count]
SET_PRINT_STATS_INFO CURRENT_LAYER=1
PRINT_START BED=[first_layer_bed_temperature] EXTRUDER=[first_layer_temperature[initial_extruder]]
```

The `CURRENT_LAYER=1` line is there because the after-layer-change hook first reports layer 2.

Klipper splits parameters on spaces, so an unquoted value containing a space breaks the command. For example, a filament type `PETG CF` produces `FILAMENT=PETG CF`, which Klipper rejects as malformed. To pass a material to the macro, prefer a controlled identifier you define without spaces or quotes, such as `FILAMENT=PETG_CF`, for instance by naming filament types that way in your profiles. Quoting, as in `FILAMENT="[filament_type[initial_extruder]]"`, works only for values that contain no quote or backslash characters; outer quotes don't escape embedded ones.

**End G-code**

```
PRINT_END
; total layers count = [total_layer_count]
```

The comment line is file metadata. Moonraker's PrusaSlicer metadata parser reads the layer total from it for the file list, while `SET_PRINT_STATS_INFO` updates Klipper's live state.

**After layer change G-code**

```
SET_PRINT_STATS_INFO CURRENT_LAYER={layer_num + 1}
```

**Pause print G-code:** `PAUSE`

**Color change G-code:** `M600`, defined as a macro in Klipper that pauses for a manual filament swap.

**Filament start G-code** (Filament Settings → Custom G-code), per filament:

```
SET_PRESSURE_ADVANCE ADVANCE=0.035
```

The value is an example; use a pressure advance calibrated on Klipper for that filament and nozzle. The filament start G-code runs after `PRINT_START`, so the current filament's value takes effect after the purge. During the purge, `PRINT_START` applies its `PA` parameter if you add one to the start hook (for example `PA=0.035` in a printer preset dedicated to one material), otherwise the `pressure_advance` from `printer.cfg`.

The layer-info lines follow Mainsail's recommended setup ([Mainsail](https://docs.mainsail.xyz/slicers/prusaslicer/#layer-information)).

## Klipper macros and config sections

The sample macros cover the scope in the Overview: a single-extruder printer with a rectangular reachable area, a configured Z probe and known offsets. They also assume the probe was calibrated with the bed at print temperature and the nozzle at about 150 °C. On other machines, or if your probe is temperature-sensitive and calibrated differently, keep the slicer hooks and have these macros call the printer's existing calibrated homing, leveling, purge and park routines. Every position, height and time below is a variable to verify on your printer.

**Config sections the setup relies on** (`printer.cfg`)

| Section | Needed for |
| --- | --- |
| `[virtual_sdcard]` | File playback; `path` is the directory Moonraker uploads into |
| `[exclude_object]` | Firmware-specific object labels; adaptive meshing |
| `[bed_mesh]` | `BED_MESH_CALIBRATE` |
| `[pause_resume]` | `PAUSE`, `RESUME`, `CANCEL_PRINT`, and the `M600` macro |
| `[display_status]` | `M73` progress and `M117` messages on printers without a `[display]` |
| `[gcode_arcs]` | Only if arc fitting is on (G2/G3) |
| `[firmware_retraction]` | Only if firmware retraction is on (G10/G11) |

**Macros**

```ini
[gcode_macro PRINT_START]
# Verify every value on your printer before use
variable_purge_x: 40        # purge strip start X (G-code coordinates)
variable_purge_y: 20        # purge strip Y
variable_purge_len: 100     # strip length along +X
variable_travel_z: 5        # verified clearance height for travel to the strip
variable_soak_s: 0          # bed soak after reaching temperature, in seconds
gcode:
    {% set BED = params.BED|default(60)|float %}
    {% set EXTRUDER = params.EXTRUDER|default(215)|float %}
    {% set PA = params.PA|default(printer.configfile.settings.extruder.pressure_advance)|float %}
    {% set mmin = printer.configfile.settings.bed_mesh.mesh_min %}
    {% set mmax = printer.configfile.settings.bed_mesh.mesh_max %}
    {% set off = printer.gcode_move.homing_origin %}
    {% set x0 = purge_x + off.x %}
    {% set x1 = purge_x + purge_len + off.x %}
    {% set y0 = purge_y + off.y %}
    {% if x0 < mmin[0] or x1 > mmax[0] or y0 < mmin[1] or y0 > mmax[1] %}
    {action_raise_error("PRINT_START: purge strip lies outside bed_mesh mesh_min/mesh_max")}
    {% endif %}
    G90
    M83
    M140 S{BED}
    M104 S150                  ; warm the nozzle below ooze temperature
    M190 S{BED}                ; bed at temperature before homing and probing
    {% if soak_s > 0 %}
    G4 P{soak_s * 1000}
    {% endif %}
    G28
    ; printer-specific leveling goes here (e.g. Z_TILT_ADJUST or QUAD_GANTRY_LEVEL,
    ; then G28 Z if that printer requires a Z rehome)
    BED_MESH_CALIBRATE         ; full mesh; strip checked against its bounds above
    M109 S{EXTRUDER}
    SET_PRESSURE_ADVANCE ADVANCE={PA}   ; purge PA: PA parameter, else printer.cfg value
    G1 Z{travel_z} F600        ; rise to clearance first
    G1 X{purge_x} Y{purge_y} F6000
    G1 Z0.3 F600               ; descend only above the strip
    G1 X{purge_x + purge_len} E15 F1500
    G1 Z{travel_z} F600

[gcode_macro PRINT_END]
# Park position (G-code coordinates) and Z headroom; verify on your printer
variable_park_x: 10
variable_park_y: 10
variable_headroom: 2.0      # mm kept below Z max; at least the spread of your mesh corrections
gcode:
    {% set max_z = printer.toolhead.axis_maximum.z %}
    {% set cur_z = printer.toolhead.position.z %}
    {% set lift = [10, max_z - cur_z - headroom]|min %}
    M400
    G91
    G1 E-2 F2400
    G90
    TURN_OFF_HEATERS           ; shutdown first, independent of the park
    M107
    {% if lift > 0 %}
    G91
    G1 Z{lift} F600
    G90
    G1 X{park_x} Y{park_y} F6000
    {% endif %}
    M84

[gcode_macro M600]
gcode:
    PAUSE
```

**Heating, homing and leveling order.** The bed reaches temperature, plus an optional soak, before homing and probing, so the mesh is measured under printing conditions. The nozzle sits at 150 °C during probing. Some probes read differently as they warm ([Klipper probe temperature bias](https://www.klipper3d.org/Probe_Calibrate.html#temperature-bias)), so match this order to how your probe was calibrated. A gantry-leveling step goes at the marked point, with that printer's thermal stabilization and any Z rehome it needs.

**Purge strip and mesh.** A full mesh covers only `mesh_min` to `mesh_max`, which can be smaller than the printable area. Outside that grid Klipper applies the nearest edge's correction. Before heating anything, the macro checks both ends of the strip, in toolhead coordinates including any G-code offset, against those bounds and stops with an error if either is outside. Travel to the strip happens at `travel_z`, and the nozzle descends only above the strip. Use `BED_MESH_CALIBRATE ADAPTIVE=1` only if your purge routine places the strip inside the adaptive mesh area (the objects' bounds plus `adaptive_margin`).

**Pressure advance during the purge.** The macro sets PA explicitly before priming: the `PA` parameter if the slicer passes one, otherwise the `pressure_advance` in `printer.cfg`. Without that line the purge would inherit whatever value was last active, from the configuration or the previous print. The current filament's PA, from its filament start G-code, takes effect after the purge.

**Shutdown and park.** Heaters and the part fan turn off before any park move, so shutdown doesn't depend on the park succeeding. The lift leaves `headroom` below Z max, because the mesh correction can raise machine Z as the toolhead moves in XY. Set `headroom` to at least the spread between your mesh's highest and lowest points. If the toolhead is already within `headroom` of Z max, the macro skips the lift and park. The XY park is an absolute G-code move, so active `SET_GCODE_OFFSET` values shift it; choose `park_x`/`park_y` so the point is reachable for your kinematics, or call your printer's tested park routine instead.

**Pause, color change and cancel.** Bare Klipper `PAUSE` stops file playback and saves state. Parking, retracting and the filament swap come from the printer's installed pause macros and the operator, so the `M600` here is a pause for a manual swap. A canceled print never reaches `PRINT_END`, and bare Klipper `CANCEL_PRINT` only stops the file and clears the pause state. It leaves the heaters and the fan on. Heater shutdown and any cancel parking have to come from a `CANCEL_PRINT` macro, such as the one in Mainsail's `client.cfg`, which parks, then runs `TURN_OFF_HEATERS` and `M106 S0`. Reuse or extend the `PAUSE`, `RESUME` and `CANCEL_PRINT` macros you already have, including ones brought in by includes.

## Core One with INDX (this fork)

The rest of this page describes thin slicer G-code: short hooks that call macros. The INDX profile of this fork does the opposite on purpose, and this section says where it differs. The details are in [`coreone/slicer/README.md`](https://github.com/hyiger/coreone-indx-klipper/blob/main/coreone/slicer/README.md) and [`coreone/docs/INDX.md`](https://github.com/hyiger/coreone-indx-klipper/blob/main/coreone/docs/INDX.md).

**Why the sequences stay in the slicer.** On Prusa's firmware a tool change of the INDX is not one firmware command. Prusa's printer profile spells it out in its tool change G-code: retract on the way to the dock, park, pick, enter the nozzle cleaner, eject the old pellet, purge, wipe, leave. This fork implements the commands that profile uses, so the profile's start, tool change, layer and end G-code are kept step for step, and only what Klipper cannot take is changed. There is no `PRINT_START` or `PRINT_END` macro.

**What has run.** The dated record of test prints is kept with the profile, at the top of `coreone/slicer/README.md`, and is not repeated here. At the time of this revision it lists two-tool prints on 2026-12-11 and 2026-12-12 and a four-tool Benchy on 2026-12-13, all on one printer and in PLA. Treat anything beyond that as untested.

### Making the profile

Export the configuration you print with on Prusa's firmware (printer, print and filament profile in one file) and convert it with the script in `coreone/slicer`:

```
PrusaSlicer --printer-profile "Prusa CORE One INDX 8T HF0.4 nozzle" \
    --print-profile "0.20mm Balanced ★ @COREONEINDX HF0.4" \
    --material-profile "Generic PLA @COREONEINDX HF0.4" --save prusa.ini
python3 make_profile.py prusa.ini klipper.ini
```

Then slice with it (`PrusaSlicer --load klipper.ini --export-gcode model.3mf`), or load it with **File → Import → Import Config** and save the printer preset under a name of its own. Prusa's print and filament presets stay as they are; only the printer preset differs.

`make_profile.py` replaces the five custom G-code fields (start, end, tool change, before layer change, after layer change) with the fork's versions, and sets:

| Setting | Value | Why |
| --- | --- | --- |
| G-code flavor | Klipper | As in [Printer profile settings](#printer-profile-settings) |
| Supports binary G-code | Off | Klipper reads text |
| How to apply limits | Use for time estimate | PrusaSlicer writes no machine limits for the Klipper flavor; the start G-code carries the `M201` it needs |
| Color change G-code | `M600` | With the macros of `coreone/macros` (part of the stock configuration), `M600` is a guided filament change: the tool that prints unloads at the waste bin, the printer asks for the new filament, then loads, purges and resumes. Without such a macro, `[indx_gcode]` takes `M600` as a plain pause. Needs `[pause_resume]` |
| Pause print G-code | `PAUSE` | A plain pause. Needs `[pause_resume]` |

Upload works as described under [PrusaSlicer physical printer](#prusaslicer-physical-printer): the INDX changes nothing there.

### What differs from the general advice on this page

| General advice above | With the INDX profile of this fork |
| --- | --- |
| Start and end hooks call `PRINT_START` / `PRINT_END` | Prusa's start, tool change and end sequences, adapted; no such macros |
| Remove `M201`, `M203`, `M205` | `M201` and `M204` are kept and handled by `[indx_gcode]`: they are capped by `max_accel` of `[printer]`, so a printer configured to move slowly stays slow |
| Replace `M572` with `SET_PRESSURE_ADVANCE` and a newly calibrated value | `M572 S` from Prusa's filament presets is kept: `[indx_gcode]` passes it to `SET_PRESSURE_ADVANCE` unchanged (both are in seconds), and `W` as the smooth time. The `M573 R` that follows it restores a measured value: with `[indx_pressure_advance]` (in the stock `machine.cfg`), the value that `M574` measured with the load cell for that tool replaces the filament's `M572`. Without that section, `M573 R` does nothing |
| Homing, leveling and purge live in macros | `G28 X Y`, `G28 Z`, one `BED_MESH_CALIBRATE` over the first layer's area (Prusa: four `G29`), and the purge in the nozzle cleaner (`G12`, `G750` from `[indx_nozzle_cleaner]`) are in the start G-code |
| Remove `M862.x`, `M555` | Kept: `M862.1` for every tool the print uses (the nozzle check of `[indx_nozzles]`: a file sliced for another nozzle diameter, high flow or a hardened nozzle is stopped before anything heats), and `M574` for every tool that is not flexible (`[indx_pressure_advance]` measures its pressure advance in the waste bin when the tool is first picked). Left out: `M862.2` to `M862.6`, `M115 U`, `M555`, `M591`, `M141`/`M191`, `M569` and `G29 G`. A file sliced with Prusa's own profile still works with the stock configuration: `M862.2`/`M862.3` go to `[indx_model]`, `M555` to `[indx_gcode]`, and `M141`/`M191` to `[chamber_cooling]` |
| Arc fitting off, or on with `[gcode_arcs]` | Prusa's print presets have it on: `[gcode_arcs]` is required |
| A single extruder | `T<n>` and `P0` with `S`, `L` and `D`, and `G27 W3` (to the dock, with the filament pulled back on the way), come from `[indx_toolchanger]` |

Three more differences from Prusa's firmware that show in the G-code:

- **Tool offsets are not measured at the start of a print.** Prusa's start G-code has `G427`; here the offsets are those of the printer configuration. Measure them with `INDX_TOOL_OFFSET_CALIBRATE` and keep them with `SAVE_CONFIG`.
- **An empty nozzle for the mesh, and after the print.** Prusa's firmware pulls the filament back by itself before it probes and at the end of a print. Here the start G-code asks for it with `INDX_RETRACT_FOR_PROBING` and the end G-code with `INDX_AUTO_RETRACT` (`[indx_auto_retract]`).
- **The bed goes down by 50 mm at the end**, after the tool is parked, so the sheet can be taken out. A cancelled print never reaches its end G-code. Instead, with Mainsail's `mainsail.cfg` and the cancel hook in `coreone/macros/client.cfg`, `coreone/macros/cancel.cfg` lowers the bed and closes the chamber vent after a cancel. There is no macro to copy: include the files as `coreone/macros/README.md` describes.

The fan of the docks is run by the after-layer-change G-code, as in Prusa's profile: `M106 P6`, which `[indx_gcode]` sends to `[fan_generic dock_fan]`. Without `[indx_gcode]` Klipper would take it for the print fan.

### Config sections the INDX profile relies on

Besides the sections for the head, the tool changer, Z homing and the bed mesh that `coreone/docs/INDX.md` describes:

| Section | Needed for |
| --- | --- |
| `[indx_gcode]` | `M201`, `M204`, `M572`, `M906 P`, `M106 P6` |
| `[indx_nozzle_cleaner]` | `G12`, `G750`: enter, purge, wipe, leave |
| `[indx_auto_retract]` | `INDX_RETRACT_FOR_PROBING`, `INDX_AUTO_RETRACT` |
| `[indx_nozzles]` | `M862.1`, the nozzle check (without it the lines do nothing) |
| `[indx_pressure_advance]` | `M574` and `M573 R`, pressure advance measured with the load cell (without it they do nothing) |
| The macros of `coreone/macros` | `M600` as a guided filament change, and the bed and vent after a cancel |
| `[fan_generic dock_fan]` | The fan of the docks |
| `[gcode_arcs]` | `G2`/`G3` from arc fitting |
| `[exclude_object]` | The object labels PrusaSlicer writes for Klipper |
| `[virtual_sdcard]`, `[pause_resume]` | File playback, `PAUSE` |
| `[heater_bed]`, `[bed_mesh]` | `M140`/`M190`, `BED_MESH_CALIBRATE` |
| `[extruder]` with `max_extrude_cross_section: 50` and `max_extrude_only_distance: 100` | A purge is a lot of filament on a short way |

### Models to try it with

`coreone/slicer/make_multicolor_3mf.py` writes a 3MF project without settings, to slice with the converted profile:

```
python3 make_multicolor_3mf.py boxes.3mf --boxes 20,20,0.6 --tools 1,2
python3 make_multicolor_3mf.py block.3mf --block 40,40,4.8 --tools 1,2 --checker 2,2,2
python3 make_multicolor_3mf.py benchy.3mf --stl 3DBenchy.stl --tools 1,2 --checker 2,2,4
```

The first is two boxes side by side, one per tool: the smallest print with tool changes. The other two cut a block or a model into cells that take turns between the tools along X, Y and Z. Every layer then has every tool in it, and a tool offset that is wrong shows as a step where two cells meet: on the walls for X and Y, on the bottom and the top for Z.

## Troubleshooting

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| **Test** fails, host type Klipper (via Moonraker) | Moonraker's `/server/info` unreachable, wrong port, or authorization refused | Check the address and `:7125`; enter the API key, or add this machine's single address to `trusted_clients`; if a Moonraker user exists, `force_logins` may override IP trust |
| **Test** fails, host type OctoPrint | `[octoprint_compat]` missing, or the same authorization issues | Add the section and restart Moonraker; then check authorization as above |
| Upload succeeds but the print doesn't start | Klipper busy, start failed, or job queued (`queue_gcode_uploads`) | Check the printer state and Moonraker's job queue in Mainsail or Fluidd; start or dequeue the job |
| Upload refused with "File is loaded, upload not permitted" | The file being replaced is the one that is printing or paused | Wait for the print to finish or cancel it, or upload under another name |
| Heaters stay on after a cancel | Bare `CANCEL_PRINT` doesn't turn heaters off | Use a `CANCEL_PRINT` macro that runs `TURN_OFF_HEATERS`, such as the one in Mainsail's `client.cfg` |
| Upload succeeds but the file won't print | Binary G-code (`.bgcode`) uploaded, or `[virtual_sdcard]` `path` isn't Moonraker's G-code directory | Turn off **Supports binary G-code** and re-slice; check `path` |
| `PRINT_START` rejected as a malformed command | A parameter value with a space, such as an unquoted filament type | Remove the parameter, use an identifier without spaces, or quote the value |
| Bed and nozzle heat before `PRINT_START` runs | PrusaSlicer emitted its own startup `M190`/`M109` | Turn off **Emit temperature commands automatically** |
| Temperatures change at layer 2 | First-layer and other-layer temperatures differ in the filament profile | Expected; PrusaSlicer owns later temperature changes |
| The current filament's pressure advance isn't active during the purge | Expected: filament start G-code runs after `PRINT_START`, which purges with its `PA` parameter or the `printer.cfg` value | Pass `PA=` on the `PRINT_START` line if the purge needs a specific value |
| Console shows `Unknown command` for `M201`, `M900`, `M862.x` and similar | Prusa-specific G-code left in printer or filament profiles | Remove it or replace it with the Klipper feature |
| No thumbnail in Mainsail or Fluidd | Thumbnail format or size not set | Set `32x32/PNG, 400x300/PNG` |
| Exclude Object list is empty | Object labels off, or `[exclude_object]` missing | Set **Label objects** to Firmware-specific and add the config section |
| `PAUSE` or `M600` errors | `[pause_resume]` missing | Add the section and restart Klipper |
| Errors on `G2`/`G3` | Arc fitting on without `[gcode_arcs]` | Add the section or turn arc fitting off |
| Layer total missing in the file list | Metadata comment missing | Add `; total layers count = [total_layer_count]` after `PRINT_END` |
| Current layer missing in the UI | Layer-info lines missing | Add the `SET_PRINT_STATS_INFO` lines |
| PRINT\_START stops with "purge strip lies outside bed\_mesh" | Purge strip extends past mesh\_min/mesh\_max, after G-code offsets | Move the strip inside the mesh bounds, or call your printer's purge routine |
| End-of-print park skipped | Toolhead was within headroom of Z max | Expected; heaters still turn off. Lower headroom only if your mesh spread allows |

## Sources

Code links are pinned to PrusaSlicer `version_2.9.8`, Klipper `9ef7a5b01` and Moonraker `73e8d7976`. The cited PrusaSlicer files are identical in 2.9.7 and 2.9.8, so the line ranges hold for both.

- [PrusaSlicer 2.9.8 release](https://github.com/prusa3d/PrusaSlicer/releases/tag/version_2.9.8)
- [PrusaSlicer host types](https://github.com/prusa3d/PrusaSlicer/blob/version_2.9.8/src/libslic3r/PrintConfig.cpp#L2501-L2515)
- [PrusaSlicer native Moonraker client](https://github.com/prusa3d/PrusaSlicer/blob/version_2.9.8/src/slic3r/Utils/Moonraker.cpp#L92-L175) and its [API key handling](https://github.com/prusa3d/PrusaSlicer/blob/version_2.9.8/src/slic3r/Utils/Moonraker.cpp#L240-L245)
- [PrusaSlicer upload dialog buttons](https://github.com/prusa3d/PrusaSlicer/blob/version_2.9.8/src/slic3r/GUI/PrintHostDialogs.cpp#L116-L143)
- [PrusaSlicer after-layer-change hook (skipped on the first layer)](https://github.com/prusa3d/PrusaSlicer/blob/version_2.9.8/src/libslic3r/GCode.cpp#L2694-L2702)
- [PrusaSlicer layer-two temperature logic](https://github.com/prusa3d/PrusaSlicer/blob/version_2.9.8/src/libslic3r/GCode.cpp#L2704-L2728)
- [Mainsail: PrusaSlicer](https://docs.mainsail.xyz/slicers/prusaslicer/)
- [Mainsail client macros (`client.cfg`)](https://github.com/mainsail-crew/mainsail-config/blob/master/client.cfg)
- [Fluidd: Slicer uploads](https://docs.fluidd.xyz/features/slicer-uploads/)
- [Moonraker: Configuration (`[authorization]`, `[octoprint_compat]`)](https://moonraker.readthedocs.io/en/latest/configuration/)
- [Moonraker upload outcomes](https://github.com/Arksine/moonraker/blob/73e8d797660c157ba5740820bef4238c5537e731/moonraker/components/file_manager/file_manager.py#L896-L935)
- [Moonraker `queue_gcode_uploads` option](https://github.com/Arksine/moonraker/blob/73e8d797660c157ba5740820bef4238c5537e731/moonraker/components/file_manager/file_manager.py#L106)
- [Moonraker metadata parser](https://github.com/Arksine/moonraker/blob/73e8d797660c157ba5740820bef4238c5537e731/moonraker/components/file_manager/metadata.py#L702-L703)
- [Klipper: G-Codes](https://www.klipper3d.org/G-Codes.html)
- [Klipper: `[virtual_sdcard]`](https://www.klipper3d.org/Config_Reference.html#virtual_sdcard)
- [Klipper: Adaptive meshes](https://www.klipper3d.org/Bed_Mesh.html#adaptive-meshes)
- [Klipper: `gcode_move` status (coordinate frames)](https://www.klipper3d.org/Status_Reference.html#gcode_move)
- [Klipper: Pressure advance](https://www.klipper3d.org/Pressure_Advance.html)
- [Klipper extended-command parser](https://github.com/Klipper3d/klipper/blob/9ef7a5b018ce7e5c35ea1a5f25ffe332d9bf9247/klippy/gcode.py#L266-L280)
- [Klipper pause and cancel](https://github.com/Klipper3d/klipper/blob/9ef7a5b018ce7e5c35ea1a5f25ffe332d9bf9247/klippy/extras/pause_resume.py#L60-L97)
- [Prusa: Buddy firmware G-code commands](https://help.prusa3d.com/article/buddy-firmware-specific-g-code-commands_633112)

Motion and pressure-advance references:

- [Klipper: Rectangular mesh bounds](https://www.klipper3d.org/Bed_Mesh.html#rectangular-beds)
- [Klipper: Probe temperature bias](https://www.klipper3d.org/Probe_Calibrate.html#temperature-bias)
- [Klipper mesh move transform](https://github.com/Klipper3d/klipper/blob/9ef7a5b018ce7e5c35ea1a5f25ffe332d9bf9247/klippy/extras/bed_mesh.py#L208-L230) and [boundary lookup](https://github.com/Klipper3d/klipper/blob/9ef7a5b018ce7e5c35ea1a5f25ffe332d9bf9247/klippy/extras/bed_mesh.py#L1427-L1472)
- [Klipper Cartesian travel checks](https://github.com/Klipper3d/klipper/blob/9ef7a5b018ce7e5c35ea1a5f25ffe332d9bf9247/klippy/kinematics/cartesian.py#L100-L121)
- [Klipper runtime pressure advance state](https://github.com/Klipper3d/klipper/blob/9ef7a5b018ce7e5c35ea1a5f25ffe332d9bf9247/klippy/kinematics/extruder.py#L67-L104)

## Revision notes

Revision 5 (2026-12-21) brings the section [Core One with INDX (this fork)](#core-one-with-indx-this-fork) up to the current profile (issue #207). It was checked against `coreone/slicer/make_profile.py`, `coreone/slicer/klipper_start.gcode`, `coreone/slicer/README.md` and `coreone/config` at `main` `0dd9c9b2`. It was not checked against a freshly exported and converted profile. Changes: colour change (`M600`) and pause (`PAUSE`) are separate rows; `M862.1`, `M574` and `M573 R` are listed as kept and explained; the cancel note points at `coreone/macros/cancel.cfg`; the dated test history is referred to the slicer README; two config sections and the macros are added to the table. The rest of the page is unchanged.

Revision 4 (2026-12-12) corrects two rows of the table under [Removing Prusa-firmware G-code](#removing-prusa-firmware-g-code). `G76` was attributed to Buddy firmware; it belongs to the 8-bit firmware of the MK3 family, and the Buddy source (checked at a v8.0.1-based tree) does not handle it. The pressure advance row said that Prusa's values don't carry over; Buddy's `M572 S` has the same unit as Klipper's pressure advance, so it is a usable starting value.

Revision 3 (2026-12-12) adds the section [Core One with INDX (this fork)](#core-one-with-indx-this-fork) and a pointer to it in the Overview. It is written from `coreone/slicer/README.md` and `coreone/docs/INDX.md` at `main` `2bf00b9c`. Nothing else was changed.

Revision 2 (2026-12-12) is a full review of revision 1 against the sources above. Every link was fetched, and each cited code range was read at its pinned version. What changed:

- **PrusaSlicer version.** 2.9.8 was released on 2026-12-10. The page now names it, and the code links are pinned to it. The cited files are unchanged from 2.9.7.
- **Upload dialog.** The plater button is **Send G-code**, and the dialog's buttons are **Upload** and **Upload and Print**. Revision 1 called the first one "Send to printer", which is the label PrusaSlicer uses for resin printers.
- **Job queue.** Queueing an upload that could not start depends on `queue_gcode_uploads` in `[file_manager]`, which is off by default. Revision 1 said only that the job queue had to be configured.
- **Cancel.** Bare Klipper `CANCEL_PRINT` does not turn heaters off. Revision 1 implied that it did.
- **Metadata parser link.** The line range pointed at the neighboring functions and now points at `parse_layer_count`.
- Two troubleshooting rows were added (upload refused for the file in use, heaters on after a cancel), and em-dashes were removed.

Checked and left as written: the host type name and endpoints, API key handling, every setting's location in the UI, the `CURRENT_LAYER=1` line (the after-layer-change hook is skipped on the first layer), the layer-two temperature behavior, Klipper's parameter parsing, and the macros' use of `mesh_min`/`mesh_max`, `homing_origin` and `axis_maximum`.
