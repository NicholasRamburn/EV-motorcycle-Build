# 72V Electric Motorcycle Build

> Custom ground-up EV conversion — battery pack, BMS, BLDC drivetrain, and
> chassis integration on a Yamaha WR250F donor frame.

---

## System Overview

| Spec | Detail |
|------|--------|
| Platform | Yamaha 2017 WR250F |
| Motor | QS 138 70H V3 (BLDC) |
| Controller | Fardriver ND72850 |
| Battery | RS50 21700 cells — 20s10p configuration |
| Nominal voltage | 72V |
| Estimated range | 130 km |
| Estimated top speed | 100–110 km/h |

---

## Why I built this

This build isn't just something to sit on a resume. My whole life I've been
fascinated with movement and how society shapes transportation. I built this
project as a practical exercise in engineering problem-solving — and to
materialise my ideal mode of transportation: something clean, quick, simple,
and efficient. Every decision reflects a tradeoff, not just a parts list.

---

## Key design decisions

Every choice in this build was made with simplicity and efficiency in mind.

**Motor:** The QS 138 is widely used in motorcycle conversions and has solid
aftermarket support, giving flexibility in implementation. The motor mounts
are CNC machined and designed to fit near-universally in 250cc and 450cc
dirt bike frames.

**Controller:** The Fardriver ND72850 was chosen for its headroom above my
operating current — it's rated well above what I'm running, which eliminates
controller overheating as a concern and leaves room for future power upgrades
without needing to swap hardware.

**Battery architecture:** The internal cell layout was designed around a
standard rectangular steel case, meaning the pack can be transplanted to
other builds in the future. The 20s10p configuration gives a good balance of
voltage headroom and capacity for the intended use.

**Donor frame:** The WR250F has strong OEM and aftermarket parts availability,
keeping maintenance straightforward. Newer model aluminium frames save weight
over steel, improving power efficiency and range — letting me sqeeze as much
value from the powertrain as possible.

---

## Problems I solved

**Mechanical — controller placement:** The controller had no viable mounting
space within the main frame triangle. I fabricated custom mounts and relocated
it to the subframe under the seat, where it gets good ventilation and stays
protected from road debris.

**Mechanical — battery enclosure:** Rather than a complex welded internal
frame, I designed a panel-based structure that bolts together using the
frame's existing mounts. The panels will be CNC cut from high-strength
aluminium — lighter than steel, easier to assemble, and fully modular.
I'm currently modelling the panels in Fusion 360 before sending for cutting.

**Electrical — ignition circuit fault:** On first power-up the system failed
to boot — the Bluetooth diagnostics transmitter wasn't sending a signal, and the small LED on the transmitter wasnt blinking. Knowing the LED would still turn on regardless of the bluetooth function, I suspected the controller wasn't receiving power correctly and in turn not feeding the transmitter. After
researching the Fardriver's boot sequence and checking the wiring diagram, I
identified the root cause: the controller requires a completed circuit across
the ignition wires to initialise. The ignition hadn't been wired into the
circuit yet. I sourced a compatible ignition switch, wired it in according to
the wiring diagram, and verified the circuit was complete before retrying.
The system booted correctly on the next attempt with all accessories
initialising as expected.

---

## Build photos

## Build photos

### 01 — Donor bike acquired
![Yamaha WR250F donor bike as acquired](photos/01-donor-bike-acquired.jpg)

### 02 — Frame stripped
![Frame fully stripped and on the lift ready for conversion](photos/02-frame-stripped.jpg)

### 03 — Motor mounted
![QS138 BLDC motor mounted in frame triangle with drive sprocket](photos/03-motor-mounted.jpg)

### 04 — Controller fabrication
![Fardriver ND72850 controller with custom aluminium mount bracket](photos/04-controller-fabrication.jpg)

### 05 — Battery enclosure
![Modular bolted aluminium battery enclosure panel structure](photos/05-battery-enclosure.jpg)

### 06 — Drivetrain installed
![Motor and controller installed with phase wiring routed](photos/06-motor-controller-installed.jpg)

### 07 — Current build state
![Build current state — reassembly in progress](photos/07-build-current-state.jpg)

---

## About this project

Active build — documentation and photos will be added as each stage completes.
Questions about component choices or build decisions? Open an issue.
