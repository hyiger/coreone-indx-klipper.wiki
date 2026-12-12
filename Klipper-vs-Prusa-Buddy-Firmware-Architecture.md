hyiger · 2026-12-12 · revision 3 (checked against Klipper `9ef7a5b01`, Moonraker `73e8d7976` and Prusa Buddy firmware v9.1.0; see [Revision notes](#8-revision-notes))

---

## Contents

1. [Summary](#1-summary)
2. [Klipper architecture](#2-klipper-architecture)
3. [Prusa Buddy (Marlin-based) architecture](#3-prusa-buddy-marlin-based-architecture)
4. [Life of a print](#4-life-of-a-print)
5. [Comparison](#5-comparison)
6. [Choosing between the approaches](#6-choosing-between-the-approaches)
7. [References](#7-references)
8. [Revision notes](#8-revision-notes)

---

## 1. Summary

Klipper and Prusa's Buddy firmware both turn G-code into coordinated motion and thermal control. They differ in where the planning happens.

- **Klipper plans on a Linux host.** A general-purpose computer parses G-code, plans motion, runs kinematics, input shaping and pressure advance, and runs the heater control loops. It sends compressed, clock-relative step queues to one or more microcontrollers (MCUs). The MCUs execute those queues against their own hardware clocks and report sensor readings.
- **Buddy plans on the printer's main board, with no general-purpose host.** The main board (Buddy on the MINI, xBuddy on the MK3.5, MK4 and CORE One families, xlBuddy on the XL) runs a Prusa-modified Marlin 2 core alongside the network stack, PrusaLink, the Connect client, the GUI and storage, all as FreeRTOS tasks and interrupts in one firmware image. Step generation and execution are local to that board. Depending on the model, the main board also coordinates peripheral controllers ("puppies"): the xBuddy Extension on the CORE One family, an AC bed controller on the CORE One L, the INDX head on CORE One INDX builds, and on the XL, Dwarf toolhead boards and the Modularbed. The Dwarfs, the Modularbed and the INDX head regulate temperature locally from targets the main board sends.

So the distinction is about **where planning and step generation live**, not about how many chips are in the printer. Klipper puts planning on a host and execution on MCUs. Buddy keeps planning and step execution on one main board, and on some models delegates parts of thermal and I/O control to peripheral boards.

---

## 2. Klipper architecture

### 2.1 Component diagram

This diagram shows a typical Mainsail/Fluidd installation. Dashed outlines mark optional components.

```mermaid
flowchart TB
    subgraph Clients["Clients"]
        direction LR
        UI["Mainsail / Fluidd<br/>browser SPA"]
        KS["KlipperScreen<br/>touchscreen UI"]
        MOB["Mobile apps<br/>Mobileraker, etc."]
        SL["Slicer upload<br/>PrusaSlicer / Orca"]
    end

    subgraph Host["Host computer: Linux (typical Mainsail/Fluidd install)"]
        direction TB
        NGINX["nginx (optional)<br/>static UI + reverse proxy"]
        MR["Moonraker<br/>REST + WebSocket API :7125"]
        CAM["Crowsnest (optional)<br/>webcam streaming"]
        PD[("printer_data<br/>config, G-code files, logs")]
        KL["Klippy (klippy.py + C helpers)<br/>parse, plan, kinematics,<br/>input shaping, PA, heater control"]
        HMCU["klipper_mcu (optional)<br/>host GPIO / SPI as an MCU"]
    end

    subgraph MCUs["Microcontrollers: Klipper MCU firmware"]
        direction LR
        MB["Mainboard MCU<br/>USB / UART"]
        TH["Toolhead board (optional)<br/>CAN bus"]
        OM["Other MCUs (optional)<br/>accelerometer, probe, MMU"]
    end

    HW["Steppers · TMC drivers · heaters · fans · thermistors · endstops"]

    UI --> NGINX
    NGINX --> MR
    NGINX -. "webcam stream" .-> CAM
    KS --> MR
    MOB --> MR
    SL --> MR
    MR -- "Unix socket klippy.sock<br/>commands, status" --> KL
    MR --- PD
    PD -- "config + G-code file reads" --> KL
    KL --> HMCU
    KL -- "binary protocol over serial / USB / CAN<br/>clock-relative step queues, clock sync" --> MB
    KL --> TH
    KL --> OM
    MB --> HW
    TH --> HW
    OM --> HW

    classDef client fill:#EEEDFE,stroke:#534AB7,color:#3C3489
    classDef host fill:#E1F5EE,stroke:#0F6E56,color:#085041
    classDef mcu fill:#FAECE7,stroke:#993C1D,color:#712B13
    class UI,KS,MOB,SL client
    class NGINX,MR,CAM,PD,KL,HMCU host
    class MB,TH,OM mcu
    style NGINX stroke-dasharray: 5 5
    style CAM stroke-dasharray: 5 5
    style HMCU stroke-dasharray: 5 5
    style TH stroke-dasharray: 5 5
    style OM stroke-dasharray: 5 5
```

Klipper doesn't require this stack. Other front ends (e.g., OctoPrint connecting to Klippy's pseudo-serial port) are also supported.

### 2.2 Components

**Clients**

- **Mainsail / Fluidd.** Single-page web apps. In this deployment nginx serves their static files and proxies their HTTP/WebSocket traffic to Moonraker and, when configured, the webcam stream from Crowsnest.
- **KlipperScreen.** A Python/GTK touchscreen interface that uses Moonraker's API.
- **Mobile apps** (e.g., Mobileraker) and **slicer upload.** Both use Moonraker's API. Moonraker also offers an OctoPrint-compatible upload endpoint.
- **OctoPrint** (alternative front end). Can connect to Klippy's pseudo-serial port (`comms/klippy.serial`) instead of going through Moonraker.

**Host services**

- **nginx** (optional). Static file server and reverse proxy.
- **Moonraker.** A Python API server. It handles file management for `printer_data`, job queue and history, update management, authorization, power devices, webcam configuration, and integrations such as Spoolman. It talks to Klippy over the Unix domain socket `comms/klippy.sock`.
  - **Starting a print:** Moonraker sends `SDCARD_PRINT_FILE` with the filename. Klippy's `virtual_sdcard` module then opens the G-code file on the host, reads it and dispatches the lines itself.
  - **Interactive G-code:** console commands, macros run from the UI, and similar are sent through Moonraker's G-code script API as a separate path.
- **Klippy.** The Klipper host process:
  - Parses `printer.cfg`, which defines the hardware mapping, kinematics, MCUs and macros, and builds the printer object model.
  - Parses G-code and expands Jinja2 macros.
  - Runs lookahead and motion planning, then kinematics using an iterative solver in C helpers.
  - Applies input shaping and pressure advance during step generation.
  - **Heater control.** Upstream Klipper offers PID and `watermark` (bang-bang) control, both computed on the host. Model-predictive control (MPC) is a feature of the Kalico fork, not upstream Klipper. The MCU receives scheduled output updates.
  - **Step compression and scheduling.** Each `queue_step` command carries a stepper object ID, `interval`, `count` and `add`. The `interval` is measured in MCU clock ticks from that stepper's previous scheduled step, so the queue is clock-relative. Klippy uses its clock-synchronization model to compute these sequences and anchor them to the MCU's clock (e.g., via `reset_step_clock`).
- **klipper_mcu** (optional). A Linux process that exposes the host's GPIO, SPI and I²C as another MCU.
- **Crowsnest** (optional). Webcam streaming. Clients reach the stream through the nginx proxy configured by the install.

**Transport**

- Serial over USB or UART, or CAN bus. CAN toolhead boards are optional and connect through a USB-CAN adapter or a mainboard running as a USB-to-CAN bridge.
- The protocol is a compact binary format with CRC and sequence numbers. The MCU reports its command set and constants as a data dictionary when Klippy connects.
- Klippy keeps a clock-synchronization estimate for every MCU, so several MCUs can act on one shared timeline.

**MCU firmware**

- C firmware built and flashed for a specific MCU target and transport (`make menuconfig`). It contains no planning logic. It executes step queues, sets outputs, samples ADCs, monitors endstops, and passes UART/SPI traffic to TMC drivers.
- **Heater safety:** the `max_duration` limit is configured on the MCU output object. Klippy's scheduled updates keep refreshing it. If they stop arriving, the MCU shuts down.
- **Temperature limits:** ADC range checks configured on the MCU (from each sensor's `min_temp`/`max_temp`) can trigger an MCU shutdown independently of the host-side `verify_heater` checks.
- **Katapult** (optional). A bootloader used on supported boards to update MCU firmware over CAN or USB. How you enter it and flash depends on the board and transport.

**Host hardware**

Klipper's host can be any supported Linux machine. The Klipper FAQ notes that Klipper has real-time scheduling requirements: an intensive general-purpose task on the host during a print (its examples are disk defragmentation, 3D rendering and heavy swapping) can cause Klipper to report print errors, and slow boards such as the Raspberry Pi 1, 2 and Zero commonly stall. Host choice and load matter.

---

## 3. Prusa Buddy (Marlin-based) architecture

Prusa Buddy firmware is the shared codebase for Prusa's 32-bit printers. Examples include the MINI/MINI+, MK3.5/MK3.9, MK4/MK4S, XL and the CORE One family; check the release notes of a given firmware release for its exact list of supported printers. It is based on Marlin 2 and runs on FreeRTOS.

### 3.1 Peripheral controllers by model

| Model family | Main board | Peripheral controllers (examples) | What runs on the peripheral |
|---|---|---|---|
| MINI / MINI+ | Buddy | None | Not applicable |
| MK3.5 / MK3.9 / MK4 / MK4S | xBuddy | MMU3 (optional), on the main board's UART | MMU3: its own firmware (8-bit ATmega) |
| CORE One | xBuddy | xBuddy Extension; MMU3 (optional), through the Extension | Extension: accessory I/O, and the bridge that carries the MMU3's UART over Modbus |
| CORE One L | xBuddy | xBuddy Extension; separate AC bed controller; MMU3 (optional), through the Extension | AC bed controller: bed heater power stage and control |
| CORE One INDX | xBuddy | xBuddy Extension; INDX head | INDX head: receives nozzle temperature targets and regulates the induction heater with its own PID loop. It also carries the loadcell, accelerometer and fans. INDX builds have no MMU support |
| XL | xlBuddy | Dwarf (one per toolhead); Modularbed | Dwarf: receives nozzle temperature targets and regulates locally. Modularbed: local bed control |

These peripherals communicate with the main board using Modbus over RS-485 (the "puppy bus"). The xBuddy Extension is present on every CORE One family build, not only some variants. Prusa documents "puppy" communication errors for both the XL and the CORE One family. When a required puppy stops responding, the printer stops with a puppy error (for example, "Puppy # not responding") instead of continuing.

The table is not the full list. The v9.1.0 source also defines other puppy boards (an NFC reader, a tool offset sensor, an XL `HTCONTROLLER` board and an XL-CAN bridge), a `COREONEL_INDX` build target that combines the CORE One L and INDX rows, and a Cyphal-over-CAN stack reached through a bridge board. None of them changes the comparison, so they are left out here.

### 3.2 Component diagram

```mermaid
flowchart TB
    subgraph Clients["Clients"]
        direction LR
        PL["PrusaLink UI / upload<br/>browser, LAN"]
        PCC["Prusa Connect<br/>cloud service"]
        LCD["LCD + knob<br/>local UI"]
        STICK["USB stick"]
    end

    subgraph MAIN["Main board (Buddy / xBuddy / xlBuddy): FreeRTOS, one firmware image"]
        direction TB
        subgraph Tasks["Tasks and services"]
            direction TB
            NET["Network stack (lwIP)<br/>Ethernet / ESP Wi-Fi"]
            LINK["PrusaLink HTTP server<br/>local uploads, API"]
            CONN["Connect client<br/>outbound: commands, downloads"]
            GUI["GUI task"]
            STORE[("USB storage<br/>.gcode / .bgcode")]
            PREF["Media prefetch reader"]
            MSRV["Marlin server task<br/>G-code queue, planner,<br/>idle() → manage_heater()"]
            PUPT["Puppies task<br/>peripheral transactions"]
        end
        subgraph ISRs["Interrupts"]
            direction LR
            MOVE["Move ISR (Precise Stepping)<br/>step generators incl.<br/>input shaper, pressure advance"]
            STEP["Step ISR<br/>executes queued step events"]
            PHASE["Phase stepping, X/Y<br/>(supported printers)"]
            TEMP["Temperature ISR<br/>ADC sampling, soft PWM<br/>where configured"]
        end
    end

    subgraph Local["Local hardware"]
        direction LR
        DRV["TMC drivers<br/>SPI config · step/dir"]
        HEAT["Local heaters / fans<br/>hardware or soft PWM"]
        MMU["MMU3<br/>MK3.5 / MK4 / CORE One / CORE One L"]
    end

    subgraph Pups["Peripheral controllers by model (Modbus)"]
        direction LR
        XBE["xBuddy Extension<br/>CORE One family"]
        ACB["AC bed controller<br/>CORE One L"]
        INDX["INDX head<br/>CORE One INDX: local nozzle regulation"]
        DWF["Dwarf per toolhead<br/>XL: local nozzle regulation"]
        MBED["Modularbed<br/>XL: local bed control"]
    end

    PL --> NET
    PCC <--> NET
    NET --> LINK
    NET --> CONN
    LINK -- "upload" --> STORE
    CONN -- "download" --> STORE
    STICK --> STORE
    LCD --> GUI
    GUI --> MSRV
    LINK -- "start / control" --> MSRV
    CONN -- "start / control" --> MSRV
    STORE --> PREF
    PREF -- "G-code" --> MSRV
    MSRV -- "planner blocks" --> MOVE
    MOVE --> STEP
    MOVE --> PHASE
    STEP -- "step/dir" --> DRV
    PHASE -- "SPI" --> DRV
    MSRV -. "driver configuration over SPI" .-> DRV
    TEMP -- "ADC samples" --> MSRV
    MSRV -- "heater output" --> HEAT
    TEMP -. "soft PWM" .-> HEAT
    MSRV <--> PUPT
    PUPT --> XBE
    PUPT --> ACB
    PUPT --> INDX
    PUPT --> DWF
    PUPT --> MBED
    MSRV -- "UART<br/>(MK3.5 / MK4)" --> MMU
    XBE -. "Modbus-to-UART bridge<br/>(CORE One, CORE One L)" .-> MMU

    classDef client fill:#EEEDFE,stroke:#534AB7,color:#3C3489
    classDef mcu fill:#FAECE7,stroke:#993C1D,color:#712B13
    classDef periph fill:#EFEFEF,stroke:#5E5E5E,color:#2C2C2C
    classDef pup fill:#FBEAF0,stroke:#993556,color:#72243E
    class PL,PCC,LCD,STICK client
    class NET,LINK,CONN,GUI,STORE,PREF,MSRV,PUPT,MOVE,STEP,PHASE,TEMP mcu
    class DRV,HEAT,MMU periph
    class XBE,ACB,INDX,DWF,MBED pup
```

The colors match the Klipper diagram: **purple** for clients and **coral** for code on the main microcontroller. **Pink** marks peripheral controllers with their own firmware. Only the ones present on a given model apply.

### 3.3 Components

**Clients**

- **PrusaLink.** The local web UI and API, served by the firmware itself, including local uploads.
- **Prusa Connect.** A cloud service. The printer's Connect client keeps the connection and handles print commands and file downloads. Supported transfers can begin printing while the file is still downloading.
- **LCD, knob and USB stick.** The local GUI runs on the main board, and USB mass storage is the print media.

**Tasks and services** (FreeRTOS, on the main board)

The entries below are functional components, and several share a task. In v9.1.0 `src/buddy/main.cpp` creates the tasks `marlin`, `display` (the GUI), `network`, `connect`, `puppies`, `usb_device`, `acfault` (power panic) and `rtt_metrics`, some of them only on builds that have the feature.

- **Network stack.** lwIP over on-board Ethernet or an ESP Wi-Fi module. On Wi-Fi models the ESP acts as a network interface; the IP stack runs on the main MCU.
- **PrusaLink server and Connect client.** Separate roles: local HTTP uploads and API on one side, the outbound cloud client on the other. The PrusaLink server runs in the `network` task with the network stack, and the Connect client has its own `connect` task.
- **Storage and media prefetch.** Plain G-code and binary G-code (`.bgcode`) on USB storage. A prefetch reader decodes and buffers commands ahead of Marlin's G-code queue, on a background worker instead of a task of its own.
- **Marlin server task.** Runs Marlin's main loop: G-code queue, command execution and planner. Marlin's `idle()` calls `manage_heater()`, which does local temperature regulation and thermal protection in task context.
- **Puppies task.** Handles Modbus transactions with peripheral controllers on models that have them, including temperature targets sent to XL Dwarfs, the Modularbed and the INDX head, and the MMU3 link through the xBuddy Extension on the CORE One and CORE One L.
- **GUI task.** Menus, status screens, wizards and calibrations.

**Interrupts**

- **Move ISR (Precise Stepping).** Consumes planner blocks and runs the step generators. Input shaping and pressure advance are implemented as step generators, so they run here, after the planner.
- **Step ISR.** Executes the step events queued by the move ISR and drives step/direction signals.
- **Phase stepping** (supported printers, X and Y axes). A periodic timer interrupt takes targets from the step generators and writes coil currents to the TMC driver over SPI (XDIRECT mode) instead of sending step/direction pulses. The source also has a burst-stepping variant that sends step bursts instead, which is off in the default build presets.
- **Temperature ISR.** Samples ADCs and runs software PWM for outputs configured that way. Some heater outputs use hardware PWM instead.

**Local hardware**

- **TMC drivers.** Configured over SPI. Motion is delivered by step/direction signals or by phase stepping.
- **MMU3.** Connects to the main board's UART on the MK3.5 and MK4 families. On the CORE One and CORE One L that UART carries the puppy bus, so the MMU3 goes through the xBuddy Extension's Modbus-to-UART bridge. INDX builds have no MMU support. The MMU3 runs its own 8-bit firmware.

**Configuration model**

- Hardware configuration (which boards, pins, drivers and peripherals) is compiled per printer model.
- Runtime behavior is adjusted through on-screen settings, stored parameters and G-code, much of it sent by slicer profiles. Motion tuning is available at runtime on supported builds, e.g. `M572` for pressure advance and `M593` for input shaping.

---

## 4. Life of a print

### 4.1 Klipper

```mermaid
sequenceDiagram
    participant UI as Mainsail
    participant MR as Moonraker
    participant KL as Klippy (host)
    participant FS as Host G-code file
    participant MCU as MCU firmware
    participant M as Motors / heaters

    UI->>MR: Start print (HTTP / WebSocket)
    MR->>KL: Start file by name (SDCARD_PRINT_FILE)
    KL->>FS: virtual_sdcard opens file
    loop For each G-code line, e.g. G1 X100 Y50 E2 F12000
        FS-->>KL: Read next line
        KL->>KL: Parse, expand macros, dispatch
        KL->>KL: Lookahead planning, kinematics
        KL->>KL: Input shaping, pressure advance, step compression
        KL->>MCU: Send clock-relative step queues (queue_step oid interval count add)
        MCU->>M: Emit steps on the MCU clock
    end
    par Heater control runs alongside motion
        MCU-->>KL: ADC temperature reports
        KL->>KL: PID or watermark control (host)
        KL->>MCU: Scheduled heater output updates (refresh max_duration window)
    end
    Note over MR,KL: Interactive G-code (console, macros) is a separate optional path via Moonraker's G-code script API
```

The example `G1` commands motion, including extrusion. It doesn't change any heater target. Heater regulation runs as its own loop alongside the move.

### 4.2 Prusa Buddy

```mermaid
sequenceDiagram
    participant U as User / slicer
    participant PL as PrusaLink server
    participant CC as Connect client
    participant FS as USB storage
    participant PF as Media prefetch
    participant MS as Marlin server task
    participant MV as Move ISR
    participant ST as Step ISR / phase stepping
    participant M as Motors / heaters

    alt Local upload via PrusaLink
        U->>PL: Upload .gcode or .bgcode
        PL->>FS: Write file
        U->>PL: Start print
    else Prusa Connect
        CC->>CC: Receive print command from cloud
        CC->>FS: Download file (print-while-downloading on supported transfers)
    end
    FS->>PF: Read file
    PF->>MS: Decoded commands into Marlin G-code queue
    loop For each command, e.g. G1 X100 Y50 E2 F12000
        MS->>MS: Parse, planner
        MS->>MV: Planner blocks
        MV->>MV: Step generators incl. input shaper, pressure advance
        MV->>ST: Queued step events
        ST->>M: Step/dir pulses or phase stepping
    end
    par Heater control runs alongside motion
        M-->>MS: Temperature ISR samples ADCs
        MS->>MS: idle() → manage_heater() regulation and thermal protection
        MS->>M: Heater output (hardware or soft PWM)
    end
    Note over MS,M: On XL (Dwarfs, Modularbed) and CORE One INDX (INDX head), targets go out through the puppies task and the peripheral regulates locally
```

Both pipelines run the same stages: read, parse, plan, shape, step. They differ in where each stage runs and what lies between them. In Klipper, the boundary between planning and execution is a serial or CAN link, and clock-relative step queues cross it. In Buddy, the boundary is between a task and interrupts on the same main board: planner blocks go to the move ISR, which runs the step generators and feeds the step ISR or phase stepping.

---

## 5. Comparison

### 5.1 At a glance

| Aspect | Klipper | Prusa Buddy (Marlin-based) |
|---|---|---|
| Where planning runs | Linux host (Python + C helpers) | Main board MCU (C/C++), Marlin server task |
| Where step generation runs | Host (step compression) | Main board, move ISR (Precise Stepping) |
| Where steps execute | MCU(s), from clock-relative queues | Main board step ISR or phase stepping |
| Heater regulation | Host PID / watermark; MCU applies outputs with `max_duration` | Main board task (`manage_heater()`); local on XL Dwarfs / Modularbed and on the INDX head |
| Hardware configuration | `printer.cfg` on the host; MCU firmware built per target and transport | Compiled per printer model |
| Runtime motion tuning | `SET_PRESSURE_ADVANCE`, `SET_INPUT_SHAPER`, etc. | `M572`, `M593`, etc. on supported builds |
| Algorithm changes | Host-side code (Python/C helpers); MCU reflash only if MCU code changes | Firmware rebuild and flash |
| Web/API | Moonraker (+ nginx in typical installs); Mainsail/Fluidd/KlipperScreen | PrusaLink built into firmware |
| Cloud | Third-party integrations | Native Connect client |
| Multiple controllers | Peer MCUs on one timeline via clock sync | Main board plus model-specific peripheral controllers over Modbus |
| Peripheral firmware | Flashed per MCU (optionally via Katapult) | Bundled with main firmware on puppy-based models |
| Hardware scope | Many MCU architectures (see Klipper's Features page) | Prusa printers (official targets) |
| Startup path | Host OS boot, Klipper services, MCU connection | Main board firmware init, plus puppy discovery on puppy-based models |

### 5.2 Division of labor and real-time behavior

**Klipper** separates compute-heavy planning from execution that has to be precisely timed. The host computes step sequences ahead of time and sends them as clock-relative queues. The MCU executes them against its hardware clock. Buffering lets the system tolerate short host or link delays, but Klippy still has scheduling deadlines. If work arrives too late, or the link stops responding, the printer shuts down instead of moving unpredictably. Two common errors have different causes:

- **"Timer too close"** comes from the MCU's scheduler. A newly scheduled timer is already in the past under the conditions `sched_add_timer()` checks.
- **"Lost communication with MCU"** is raised by Klippy when its clock-synchronization exchange with an MCU times out.

The Klipper FAQ warns that an intensive general-purpose task on the host during a print can cause Klipper to report print errors.

**Buddy** keeps planning, step generation and step execution on the main board. The Marlin server task feeds planner blocks to the move ISR, which runs the step generators and queues events for the step ISR or phase stepping. No external link sits in the motion path. Networking, GUI, storage, planning and stepping all share the main board's MCU. On puppy-based models (the XL and the CORE One family), communication with those boards is part of normal operation, and a required puppy that stops responding stops the printer with a puppy error.

### 5.3 Motion features

Both implement input shaping, pressure advance and modern acceleration control.

- **Klipper.** These run during host-side step generation. Changing or adding algorithms usually needs only host-side code, because the MCU only executes step queues. Resonance measurement with an accelerometer is integrated.
- **Buddy.** Input shaping and pressure advance are step generators in the main board's move ISR. Prusa integrates them with its hardware: loadcell probing, phase stepping on supported printers, and factory defaults. Changing the algorithms requires a firmware build.

### 5.4 Configuration and extensibility

It helps to separate three layers.

| Layer | Klipper | Buddy |
|---|---|---|
| Hardware configuration | `printer.cfg` maps pins, drivers, kinematics, MCUs; MCU firmware is built and flashed per target and transport | Compiled per printer model |
| Runtime tuning | G-code commands such as `SET_PRESSURE_ADVANCE`, `SET_INPUT_SHAPER`; macros | G-code such as `M572`, `M593` on supported builds; on-screen settings; stored parameters |
| Algorithm / feature changes | Host-side Python/C helper code, "extras" modules, Jinja2 macros, Moonraker components | Firmware source changes, rebuild, flash |

Both systems allow live motion tuning, and both have a firmware build step. Klipper's build boundary is the MCU firmware, and most changes to behavior happen on the host. Buddy's build boundary covers everything except stored settings and runtime G-code.

### 5.5 Networking, UI and services

- **Klipper** front ends run as ordinary Linux services, so a host can also run cameras, timelapse encoding or other software. That adds load the user has to manage (see §5.2). Moonraker supports authorization options, including trusted clients, API keys and user login.
- **Buddy** provides networking inside the firmware: lwIP, PrusaLink and the Connect client. PrusaLink has its own authentication. The set of services is whatever ships in the firmware release.

This report makes no comparative security claim. That would need an assessment of exposed interfaces, authentication settings and deployment for named configurations.

### 5.6 Multi-board systems

- **Klipper** treats every MCU as a peer on one timeline. Toolhead boards, mainboards and accelerometer boards are all MCUs in `printer.cfg`, and one move can involve steppers on different MCUs, coordinated through clock synchronization.
- **Buddy** uses a main board plus model-specific peripheral controllers over Modbus. Planning and step execution stay on the main board. Some peripherals own part of the thermal or I/O control: XL Dwarfs and the INDX head regulate nozzle temperature from targets the main board sends, the Modularbed runs local bed control, and the CORE One L uses a separate AC bed controller. On puppy-based models the main firmware bundles the puppy firmware and flashes the peripherals when needed.

### 5.7 Safety and failure modes

| Situation | Klipper | Buddy |
|---|---|---|
| Host or main firmware stalls | MCU heater outputs time out (`max_duration`) and the MCU shuts down | Watchdog and in-firmware thermal protection on the main board |
| Link or peripheral loss | "Lost communication with MCU" (clock-sync timeout) → shutdown | No external link in the motion path; on puppy-based models, a required puppy that stops responding → puppy error, printer stops |
| Late scheduling | "Timer too close" from the MCU scheduler → shutdown | Not applicable in the same form; planner and ISRs share one board |
| Temperature out of range | MCU ADC range checks trigger shutdown independently; host `verify_heater` checks heating progress | `manage_heater()` thermal protection; local protection on peripherals that regulate temperature |
| Power loss mid-print | No built-in resume in upstream Klipper | Power panic recovery on current models except the MINI |
| Storage dependency | Host OS and G-code files live on the host's storage | Firmware in MCU flash; G-code on USB storage |

### 5.8 Ecosystem and hardware scope

- **Klipper** supports many MCU architectures and kinematics, and is the base for several vendors' factory firmware, some heavily patched. Forks such as Kalico add features not in upstream, MPC heater control for example.
- **Buddy** targets Prusa printers. Features, calibration wizards, error codes and help articles are written for specific known hardware.

### 5.9 Trade-offs summarized

| Klipper strengths | Klipper costs |
|---|---|
| Planning on a general-purpose computer with room for new algorithms | Requires a host and a Linux service stack to maintain |
| Hardware configured through `printer.cfg` and macros | Behavior depends on the host's load and on the link to the MCUs |
| Supports many MCU targets and kinematics | Results depend on the user's configuration and tuning |
| Open, extensible service ecosystem | More software layers between the user and the printer |

| Buddy strengths | Buddy costs |
|---|---|
| No general-purpose host; one firmware image per printer | Planner, step generation, networking and UI share the main board's resources |
| Integrated with Prusa hardware (loadcell, phase stepping, peripheral boards) | Hardware configuration and algorithm changes require a firmware build |
| Built-in PrusaLink and Connect | Services limited to what each firmware release includes |
| Peripheral firmware managed by the main firmware on puppy-based models | Official targets are Prusa printers only |

---

## 6. Choosing between the approaches

- **Klipper fits best** for custom or modified machines, multi-MCU setups such as CAN toolheads and accelerometers, frequent changes to motion settings or macros, and integration with other services. It suits someone comfortable administering a Linux host.
- **Buddy fits best** on Prusa hardware when the goal is a low-maintenance printer, especially if you rely on Prusa-specific features (loadcell probing, phase stepping, XL and INDX toolchanging, MMU3, CORE One peripherals, Prusa Connect) that the firmware integrates end to end.

The underlying choice is where planning and step generation live. Klipper puts them on a general-purpose host and keeps the MCUs simple and precisely timed. Buddy keeps them on one main board and delegates selected thermal and I/O functions to model-specific peripheral controllers.

---

## 7. References

### Klipper and Moonraker

Code links are pinned to Klipper `9ef7a5b01` and Moonraker `73e8d7976`, the heads of their default branches on 2026-12-12.

- [Klipper code overview and timing model](https://www.klipper3d.org/Code_Overview.html)
- [Klipper MCU commands (`queue_step`, common micro-controller objects)](https://www.klipper3d.org/MCU_Commands.html)
- [Klipper G-code reference](https://www.klipper3d.org/G-Codes.html)
- [Klipper installation (building and flashing the MCU; front ends)](https://www.klipper3d.org/Installation.html)
- [Klipper features (supported MCU architectures)](https://www.klipper3d.org/Features.html)
- [Klipper FAQ (host workload)](https://www.klipper3d.org/FAQ.html)
- [Klipper Linux secondary MCU (`klipper_mcu`)](https://www.klipper3d.org/RPi_microcontroller.html)
- [Klipper CAN bus](https://www.klipper3d.org/CANBUS.html)
- [Klipper `virtual_sdcard` file reader](https://github.com/Klipper3d/klipper/blob/9ef7a5b018ce7e5c35ea1a5f25ffe332d9bf9247/klippy/extras/virtual_sdcard.py#L240-L288)
- [Klipper heater implementation (PID, watermark)](https://github.com/Klipper3d/klipper/blob/9ef7a5b018ce7e5c35ea1a5f25ffe332d9bf9247/klippy/extras/heaters.py#L48-L63)
- [Klipper step compressor](https://github.com/Klipper3d/klipper/blob/9ef7a5b018ce7e5c35ea1a5f25ffe332d9bf9247/klippy/chelper/stepcompress.c#L349-L368)
- [Klipper MCU scheduler (`sched_add_timer`)](https://github.com/Klipper3d/klipper/blob/9ef7a5b018ce7e5c35ea1a5f25ffe332d9bf9247/src/sched.c#L84-L102)
- [Klipper MCU ADC range checks](https://github.com/Klipper3d/klipper/blob/9ef7a5b018ce7e5c35ea1a5f25ffe332d9bf9247/src/adccmds.c#L47-L59)
- [Klippy MCU timeout handler](https://github.com/Klipper3d/klipper/blob/9ef7a5b018ce7e5c35ea1a5f25ffe332d9bf9247/klippy/mcu.py#L909-L918)
- [Moonraker print start handler](https://github.com/Arksine/moonraker/blob/73e8d797660c157ba5740820bef4238c5537e731/moonraker/components/klippy_apis.py#L127-L149)
- [Moonraker authorization](https://moonraker.readthedocs.io/en/latest/external_api/authorization/)
- [Katapult bootloader](https://github.com/Arksine/katapult)
- [Kalico MPC (fork feature)](https://docs.kalico.gg/MPC.html)

### Prusa Buddy firmware

Code references are from the Prusa-Firmware-Buddy release [v9.1.0](https://github.com/prusa3d/Prusa-Firmware-Buddy/tree/v9.1.0) (commit `d63d016c5`, published 2026-12-03):

- Board features and peripheral options: [`ProjectOptions.cmake`](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v9.1.0/ProjectOptions.cmake) (board features; AC controller and bridge options; MMU transport selection)
- Task creation: [`src/buddy/main.cpp`](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v9.1.0/src/buddy/main.cpp)
- Puppies task, MMU bridge pass-through: [`src/puppies/puppy_task.cpp`](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v9.1.0/src/puppies/puppy_task.cpp)
- xBuddy Extension MMU UART: [`src/puppy/xbuddy_extension/hal_mmu.cpp`](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v9.1.0/src/puppy/xbuddy_extension/hal_mmu.cpp)
- Dwarf temperature targets: [`src/puppy/dwarf/modbus/ModbusControl.cpp`](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v9.1.0/src/puppy/dwarf/modbus/ModbusControl.cpp)
- Modularbed control: [`src/puppy/modularbed/control/ControlLogic.cpp`](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v9.1.0/src/puppy/modularbed/control/ControlLogic.cpp)
- Marlin idle loop: [`lib/Marlin/Marlin/src/Marlin.cpp`](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v9.1.0/lib/Marlin/Marlin/src/Marlin.cpp)
- Heater management and temperature ISR: [`lib/Marlin/Marlin/src/module/temperature.cpp`](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v9.1.0/lib/Marlin/Marlin/src/module/temperature.cpp)
- Local hotend PWM: [`src/common/tool/hotend/hotend/local_hotend.cpp`](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v9.1.0/src/common/tool/hotend/hotend/local_hotend.cpp)
- Precise Stepping move ISR and step generator selection: [`lib/Marlin/Marlin/src/feature/precise_stepping/precise_stepping.cpp`](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v9.1.0/lib/Marlin/Marlin/src/feature/precise_stepping/precise_stepping.cpp)
- Phase stepping refresh and XDIRECT output: [`lib/Marlin/Marlin/src/feature/phase_stepping/phase_stepping.cpp`](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v9.1.0/lib/Marlin/Marlin/src/feature/phase_stepping/phase_stepping.cpp)
- INDX head heater regulation: [`src/puppy/indx_head/src/heater.cpp`](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v9.1.0/src/puppy/indx_head/src/heater.cpp)
- INDX head, main-board side: [`include/puppies/INDX.hpp`](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v9.1.0/include/puppies/INDX.hpp)
- `M572` pressure advance: [`lib/Marlin/Marlin/src/gcode/feature/pressure_advance/M572.cpp`](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v9.1.0/lib/Marlin/Marlin/src/gcode/feature/pressure_advance/M572.cpp)
- `M593` input shaper: [`lib/Marlin/Marlin/src/gcode/feature/input_shaper/M593.cpp`](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v9.1.0/lib/Marlin/Marlin/src/gcode/feature/input_shaper/M593.cpp)
- PrusaLink upload handler: [`lib/WUI/nhttp/gcode_upload.cpp`](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v9.1.0/lib/WUI/nhttp/gcode_upload.cpp)
- Connect start command: [`src/connect/planner.cpp`](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v9.1.0/src/connect/planner.cpp)
- Print-while-downloading: [`src/transfers/transfer.cpp`](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v9.1.0/src/transfers/transfer.cpp)
- Media prefetch reader: [`src/common/media_prefetch/media_prefetch.cpp`](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v9.1.0/src/common/media_prefetch/media_prefetch.cpp)
- Marlin queue handoff: [`src/common/marlin_server.cpp`](https://github.com/prusa3d/Prusa-Firmware-Buddy/blob/v9.1.0/src/common/marlin_server.cpp)

Documentation and other sources:

- [Prusa-Firmware-Buddy releases (supported printers per release)](https://github.com/prusa3d/Prusa-Firmware-Buddy/releases)
- [Prusa MINI firmware overview (MINI-scoped architecture document)](https://prusa3d.github.io/Prusa-Firmware-Buddy-Doc/)
- [Open source at Prusa Research (FreeRTOS basis)](https://www.prusa3d.com/page/open-source-at-prusa-research_236812/)
- [Dev diary: Wi-Fi support for the Original Prusa MINI (ESP as network interface for lwIP)](https://blog.prusa3d.com/dev-diary-what-it-took-to-bring-wi-fi-support-to-original-prusa-mini_70615/)
- [Puppy error, CORE One / CORE One L / CORE One INDX](https://help.prusa3d.com/article/puppy-error-31514-core-one-35514-core-one-l-36514-core-one-indx_861484)
- [Puppy error, XL ("Puppy # not responding")](https://help.prusa3d.com/article/puppy-error-17514-xl_398624)
- [PrusaLink troubleshooting and authentication](https://help.prusa3d.com/article/prusalink-troubleshooting_304411)
- [Prusa-Bootloader-Puppy](https://github.com/prusa3d/Prusa-Bootloader-Puppy)
- [Prusa-Firmware-MMU](https://github.com/prusa3d/Prusa-Firmware-MMU)

---

## 8. Revision notes

Revision 3 (2026-12-12) is a full review of revision 2 against the sources in section 7. Every link was fetched, and each cited code range was read at its pinned commit. What changed:

- **Firmware pin.** Revision 2 cited Buddy commit `3a3360dcd` against the `prusa3d` repository, but that commit exists only on a branch of a personal fork. The references now point at the upstream release v9.1.0, where all cited paths exist, and each path is a link.
- **Main boards.** The MINI's Buddy board was missing from the summary and the model table. The table now also covers the MK3.5 and MK3.9.
- **xBuddy Extension.** It is part of every CORE One family build, not only some variants.
- **MMU3 transport.** The MK3.5 and MK4 families use the main board's UART. The CORE One and CORE One L always go through the xBuddy Extension bridge, because the UART carries the puppy bus there. INDX builds have no MMU support.
- **INDX head.** It regulates the induction-heated nozzle locally with its own PID loop from a target the main board sends, as the XL Dwarfs do, and carries the loadcell, accelerometer and fans. Revision 2 described it only as "toolhead-side functions" and credited local regulation to the XL alone.
- **Puppy firmware bundling** applies to every puppy-based model, not only the XL.
- **Tasks.** The list in 3.3 mixes tasks and components. It now says so and names the tasks the firmware creates.
- **Phase stepping** covers the X and Y axes and has a burst-stepping build variant.
- **Power panic** is available on every current model except the MINI.
- **Klipper FAQ.** The wording now follows what the FAQ says about host load.
- Em-dashes were removed and the reference list was converted to links.
