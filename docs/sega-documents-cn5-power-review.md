# NC Dreamcast SD-ODE — Sega References & CN5 Power/Card-Detect Review

**Review status:** Documentation/source audit complete; physical verification
blocked. **Not approved for connection, purchase, or fabrication.**

## 1. Executive summary

- **[SOURCE-CONFIRMED]** Repository work is split across `main` and remote
  branch [`copilot/custom-dreamcast-microsd-reader-design`](https://github.com/cruefan94/Dreamcast-project-/tree/copilot/custom-dreamcast-microsd-reader-design).
  Open pull request
  [`#1 Add preliminary Dreamcast microSD reader design review`](https://github.com/cruefan94/Dreamcast-project-/pull/1)
  contains an earlier plaintext review. It has not been merged or approved.
  The Markdown reports on `main` are the consolidated source/constraint summary;
  no production manufacturing files exist.
- **[BLOCKED] Console and GD-ROM revisions are not identified.** The project
  repository contains no board photographs, serial/model data, GD-ROM label,
  or physical measurements. The Sega VA0, VA1, XU937, and XV779 references
  below are alternatives; none is assigned to this unit.
- **[SOURCE-CONFIRMED]** The iceGDROM riser exposes a 1×9, 2.54 mm CN5 header.
  Its PCB net data assigns CN5.1 to a separate net that connects through R7
  (10 kΩ) to PB7; CN5.9 connects directly to PB7. JP1 can connect that same
  CN5.1 net to `+3V3` or `+3V3_FPGA`, but the fitted jumper position and rail
  state remain physically unverified.
- **[SOURCE-CONFIRMED]** iceGDROM firmware treats PB7 as active-low card
  detect by default. `main.c` configures PB7 as an input without enabling the
  FPGA soft-core GPIO pull-up. R7 is 10 kΩ between PB7 and the JP1-selected
  CN5.1 supply net.
- **[SOURCE-CONFIRMED]** JP1 pin 2 is tied to the CN5.1 net. JP1 pin 1 is
  `+3V3`; JP1 pin 3 is `+3V3_FPGA`. A two-position jumper can select only one
  of those rails for CN5.1. R7 is 10 kΩ from that selected rail through the
  CN5.1 net to PB7.
- **[BLOCKED]** The original SD module’s supply and logic circuits are
  undocumented in the iceGDROM files reviewed. No regulator, module part
  number, wiring diagram, or physical module is available here. Do not assume
  the module has an onboard regulator or level shifter.
- **[PROPOSED]** Preserve PB1–PB6 SPI assignments and PB7 active-low detect.
  Before drawing a production schematic, identify the module and verify the
  3.3 V source, CN5.1 role, and detect bias on the physical assembly. If the
  source is incomplete, use one verified, current-capable 3.3 V source with
  reverse-current isolation and local decoupling; do not parallel it with an
  existing rail.
- **[BLOCKED]** No meter readings, physical continuity checks, photographs,
  or enclosure dimensions were supplied. No physical verification is claimed.

No FPGA connection, hardware change, order, fabrication, or firmware change
was made.

## 2. Evidence labels

- **SOURCE-CONFIRMED:** explicitly present in an identified schematic, PCB
  file, firmware source, or listed document.
- **PHYSICALLY-MEASURED:** obtained by a recorded measurement on the actual
  project hardware. There are no such findings in this review.
- **INFERRED:** interpretation consistent with source evidence but not
  explicitly stated or physically confirmed.
- **PROPOSED:** a candidate design decision, not an approved circuit.
- **UNVERIFIED:** not determined from available sources or hardware.
- **BLOCKED:** requires hardware identification, photographs, safe
  measurements, or owner approval.

## 3. Source-document register

| ID | Reference | What it covers | Review status / applicability |
|---|---|---|---|
| A | [Sega Dreamcast EU Service Manual 022-EU](https://retrotechwiki.com/Sega_Dreamcast_EU_Service_Manual_%28022-EU%29) · [PDF in `luckyseoul/dreamcast-docs`](https://github.com/luckyseoul/dreamcast-docs/blob/main/files/service/Sega_Dreamcast_EU_Service_Manual_022-EU.pdf) | Sega Enterprises, Ltd., October 1999, 90-page scan. VA1-era European assemblies; main-board schematic sets, signal cross-connect lists, and reference PCB photographs. | **SOURCE-CONFIRMED:** document identity and index. Use only if this console is confirmed as a covered VA1 assembly. |
| B | [Sega Dreamcast VA0 Schematics](https://retrotechwiki.com/Sega_Dreamcast_VA0_Schematics) · [service-document directory](https://github.com/luckyseoul/dreamcast-docs/tree/main/files/service) | VA0 block diagram; CPU/DRAM, GPU/VRAM, video DAC, ROM/flash/I/O, connectors, sound/clock, and PSU sheets. PSU is marked Sega 837-13570. | **SOURCE-CONFIRMED:** listed sheets and VA0 context. Use only if the physical board is confirmed VA0; not applied to this unit. |
| C | [ConsoleMods motherboard information](https://consolemods.org/wiki/Dreamcast:Motherboard_Information) | Lists `Dreamcast VA0 FULL.pdf`, `Dreamcast VA1 FULL.pdf`, `Dreamcast GD-ROM XU937.pdf`, and `Dreamcast GD-ROM XV779.pdf`. | **SOURCE-CONFIRMED:** these are separate alternatives. Actual motherboard and drive type are **BLOCKED** pending inspection; no pinout from one revision is applied to another. |
| D | [Original `zeldin/iceGDROM` reference at commit `80a9fa6`](https://github.com/zeldin/iceGDROM/tree/80a9fa6c8f287ae26b7a5ffd3c6002794bb29ae0) | Riser schematic, PCB, BOM, README, SPI firmware, card-detect code, and FPGA pin constraints. | **SOURCE-CONFIRMED:** primary evidence for CN5 and firmware behavior. It is separate from Sega’s Dreamcast motherboard/GD-ROM schematics. |

## 3A. Current repository workstream

| Item | Current status | Deliverable status |
|---|---|---|
| `main` at `e877603` | Consolidated Markdown reports and README links. | **SOURCE AUDIT / NOT APPROVED** |
| Remote branch `copilot/custom-dreamcast-microsd-reader-design` at `3a4ccdf` | Earlier plaintext design review plus README link. | **PROPOSED / NOT APPROVED** |
| Pull request #1 | Open branch-to-main review. It is not merged. | Review required before resolution |
| iceGDROM reference | Commit `80a9fa6c8f287ae26b7a5ffd3c6002794bb29ae0` investigated. | Source evidence established |
| Hardware, firmware, and PCB | No files for physical results or editable KiCad source exist in `main`. | **BLOCKED** |

The branch report and the Markdown reports overlap. The branch report is
preserved as current work; this document is the more complete current audit.
Any later merge or design release must reconcile the two files rather than
silently duplicate them.

### Document page and sheet pointers

- **A:** The published index identifies section 8-1 through 8-24 as four
  six-sheet main-board schematic sets for assemblies 837-13820,
  837-13820/01, 837-13883, and 837-13883/01 (scan pages 11–34); section 9-1
  through 9-9 as signal cross-connect lists (scan pages 36–44); and section
  10-1 reference PCB photographs for PCB 171-7965C (scan pages 45–47). The
  document therefore covers multiple VA1-era board assemblies, not one
  automatically applicable connector map.
- **B:** The VA0 block diagram is service sheet 7-1. The source collection
  identifies separate VA0 CPU/DRAM and GPU/VRAM sheets and the other listed
  functional sheets. The PSU drawing is a separate one-sheet schematic marked
  Sega 837-13570. Its published description identifies the PSU output header
  CN3 as 12 V, GND, GND, GND, 5 V, 3.3 V, and the logic-board CN101 input as
  3.3 V, 5 V, GND, GND, GND, 12 V. These are VA0-specific source references,
  not an SD-reader supply recommendation. No other VA0 page numbers are
  assigned here where the scanned sheet title/index has not been verified.
- **C:** The ConsoleMods page lists the four named PDF files but does not
  establish which motherboard or GD-ROM drive is installed in this project.
  The XV779 PDF is also indexed as “DipTrace Schematic - XV779.dch Sheet 1”.
  The XU937 file is referenced by name on the index page; this review does not
  infer its direct media path or merge its nets with XV779.

The Sega references concern the Dreamcast motherboard, power supply, and
GD-ROM interface. **They do not define the iceGDROM riser’s CN5 power or
microSD module wiring.** CN5 must be resolved from the iceGDROM source and
actual riser/module, not from a Sega GD-ROM connector pinout.

## 4. Dreamcast motherboard and GD-ROM revision

- **[BLOCKED] Motherboard revision:** unknown. The project README describes
  using an original Dreamcast board but provides no VA0/VA1 marking, PCB
  number, serial, region, or photograph.
- **[BLOCKED] GD-ROM assembly:** unknown. No drive label or XU937/XV779
  identification is present.
- **[SOURCE-CONFIRMED]** Manual A is VA1-oriented; reference B is VA0-only;
  reference C separates VA0, VA1, XU937, and XV779 schematics.
- **[PROPOSED]** Once the console is available, photograph the motherboard
  board-number/VA marking and GD-ROM assembly label. Select the matching
  source set and record its exact board/assembly number before using any Sega
  connector assignment. Until then, VA0/VA1 and XU937/XV779 assignments remain
  comparative references only.

## 5. Original iceGDROM schematic, PCB, and firmware review

### Riser assembly

- **[SOURCE-CONFIRMED]** The README calls for a separate “SD Card module” to
  connect to CN5; it does not specify a module manufacturer, circuit,
  regulator, level shifter, or cable pinout.
- **[SOURCE-CONFIRMED]** `pcb/riser/riser.sch` defines CN5 as
  `Connector_Generic:Conn_01x09`, footprint `Pin_Header_Straight_1x09`.
  The PCB footprint is a through-hole, single-row 2.54 mm header.
- **[SOURCE-CONFIRMED]** The riser PCB source is a two-layer, 1.6 mm board.
  Its KiCad file has zero copper zones. No microSD socket, dedicated SD
  regulator, or dedicated level shifter is shown at CN5. This says nothing
  about circuitry on an external module.
- **[SOURCE-CONFIRMED]** CN5 signals are routed as PB GPIO nets. The riser
  shows no dedicated level-translation circuit on those CN5 lines. Actual
  logic voltage on the assembled FPGA board is **UNVERIFIED**.
- **[SOURCE-CONFIRMED]** The BOM lists R7 as 10 kΩ. The schematic also labels
  R7 “10k”.
- **[SOURCE-CONFIRMED]** The PCB silk contains “SDCARD 3.3V”, but the PCB
  electrical net list does not assign CN5.1 to `+3V3` or `+3V3_FPGA`.
  Therefore this text cannot establish that the riser sources 3.3 V on CN5.1.

### SPI implementation

- **[SOURCE-CONFIRMED]** Firmware names PB6 as CS, PB3 as MISO, PB2 as MOSI,
  and PB1 as SCK in `rv32/source/sdcard.c`.
- **[SOURCE-CONFIRMED]** Initialization uses 249 kHz
  (39.5136 MHz / 159); normal reads use 13.2 MHz
  (39.5136 MHz / 3). The FPGA SPI engine idles SCLK low and captures MISO on
  the rising transition: mode 0. CS is asserted low for commands and released
  high afterward.
- **[SOURCE-CONFIRMED]** `fpga/source/top.pcf` maps PORTB1–PORTB7 to FPGA
  package pins R1, P1, P2, N3, N2, M2, and M1 respectively. This is the
  reference FPGA pin constraint, not a measurement of the installed board.
- **[SOURCE-CONFIRMED]** Firmware issues CMD0, CMD8, ACMD41, and CMD58, handles
  SDSC byte addressing and SDHC block addressing, and reads 512-byte sectors
  with CRC checks. Filesystem code accepts FAT16/FAT32 with 512-byte sectors,
  rejects FAT12, and does not implement exFAT. The image scan expects
  `DISC0000.GI0`, `DISC0001.GI0`, etc. No actual card capacity is validated.

## 6. CN5 pinout and connector orientation

The table below is the **source-CAD electrical map**, not physical
continuity. The reference schematic’s notes/labels, PCB pad-net assignments,
and FPGA pin constraints agree for pads 2–9.

| Physical row position* | Schematic pin | PCB pad | PCB net / schematic label | Signal function | FPGA endpoint in reference | Voltage status | Evidence |
|---|---:|---:|---|---|---|---|---|
| Pad 1 end; square pad | 1 | 1 | `Net-(CN5-Pad1)`; R7 end; JP1 center pad | JP1-selectable 3.3 V supply for card/module and R7 bias rail | Through R7 10 kΩ to PB7 | Reference rails documented; fitted jumper and measured voltage **BLOCKED** | **SOURCE-CONFIRMED** CAD/JP1 net; physical state **BLOCKED** |
| Next | 2 | 2 | GND | Ground | Riser ground | Physical potential **UNVERIFIED** | **SOURCE-CONFIRMED** CAD |
| Next | 3 | 3 | PB3 / D0 / MISO | Card DO/MISO to FPGA | PORTB3, FPGA package P2 | **UNVERIFIED** physical level; direct GPIO in schematic | **SOURCE-CONFIRMED** |
| Next | 4 | 4 | PB2 / CMD / MOSI | FPGA MOSI to card CMD/DI | PORTB2, FPGA package P1 | **UNVERIFIED** physical level; direct GPIO in schematic | **SOURCE-CONFIRMED** |
| Next | 5 | 5 | PB1 / CLK / SCLK | SPI clock | PORTB1, FPGA package R1 | **UNVERIFIED** physical level; direct GPIO in schematic | **SOURCE-CONFIRMED** |
| Next | 6 | 6 | PB6 / D3 / CS | Active-low SPI chip select | PORTB6, FPGA package M2 | **UNVERIFIED** physical level; direct GPIO in schematic | **SOURCE-CONFIRMED** |
| Next | 7 | 7 | PB5 / D2 | SD DAT2; unused for firmware SPI | PORTB5, FPGA package N2 | **UNVERIFIED** physical level | **SOURCE-CONFIRMED** |
| Next | 8 | 8 | PB4 / D1 | SD DAT1; unused for firmware SPI | PORTB4, FPGA package N3 | **UNVERIFIED** physical level | **SOURCE-CONFIRMED** |
| Pad 9 end | 9 | 9 | PB7 / CD | Card-detect input; firmware expects active low by default | PORTB7, FPGA package M1 | **UNVERIFIED** physical level | **SOURCE-CONFIRMED** |

\* CAD convention: the row is a 1×9, 2.54 mm-pitch footprint; pad 1 is square.
**[BLOCKED]** The actual installed connector’s viewing side, mating-face
orientation, keying, and orientation relative to the enclosure cannot be
confirmed without a photograph. Do not use a generic module pinout as a
substitute.

```text
Reference-CAD numbering only — view from the PCB component side:

pad 1 (square)  1 — 2 — 3 — 4 — 5 — 6 — 7 — 8 — 9  pad 9
                 2.54 mm pitch; physical case orientation not verified
```

### Source locations

- Schematic CN5 symbol: [`riser.sch`, around CN5 and its notes](https://github.com/zeldin/iceGDROM/blob/80a9fa6c8f287ae26b7a5ffd3c6002794bb29ae0/pcb/riser/riser.sch#L600).
- Schematic CN5 signal notes and labels: [same file, CN5 labels](https://github.com/zeldin/iceGDROM/blob/80a9fa6c8f287ae26b7a5ffd3c6002794bb29ae0/pcb/riser/riser.sch#L632).
- PCB CN5 pads 1–9: [`riser.kicad_pcb`, CN5 footprint](https://github.com/zeldin/iceGDROM/blob/80a9fa6c8f287ae26b7a5ffd3c6002794bb29ae0/pcb/riser/riser.kicad_pcb#L643).
- JP1 selectable supply: [`riser.kicad_pcb`, JP1 footprint](https://github.com/zeldin/iceGDROM/blob/80a9fa6c8f287ae26b7a5ffd3c6002794bb29ae0/pcb/riser/riser.kicad_pcb#L1265) and [JP1 schematic](https://github.com/zeldin/iceGDROM/blob/80a9fa6c8f287ae26b7a5ffd3c6002794bb29ae0/pcb/riser/riser.sch#L1171).
- PCB R7 pads and values: [R7 footprint](https://github.com/zeldin/iceGDROM/blob/80a9fa6c8f287ae26b7a5ffd3c6002794bb29ae0/pcb/riser/riser.kicad_pcb#L946) and [BOM](https://github.com/zeldin/iceGDROM/blob/80a9fa6c8f287ae26b7a5ffd3c6002794bb29ae0/pcb/riser/bom.txt).
- Firmware SD signal defines: [`sdcard.c`](https://github.com/zeldin/iceGDROM/blob/80a9fa6c8f287ae26b7a5ffd3c6002794bb29ae0/rv32/source/sdcard.c#L12).
- Card detect polarity and GPIO init: [`config.h`](https://github.com/zeldin/iceGDROM/blob/80a9fa6c8f287ae26b7a5ffd3c6002794bb29ae0/rv32/source/config.h#L8), [`hardware.h`](https://github.com/zeldin/iceGDROM/blob/80a9fa6c8f287ae26b7a5ffd3c6002794bb29ae0/rv32/source/hardware.h#L1), and [`main.c`](https://github.com/zeldin/iceGDROM/blob/80a9fa6c8f287ae26b7a5ffd3c6002794bb29ae0/rv32/source/main.c#L60).
- FPGA package pin constraints: [`top.pcf`](https://github.com/zeldin/iceGDROM/blob/80a9fa6c8f287ae26b7a5ffd3c6002794bb29ae0/fpga/source/top.pcf#L14).

## 7. CN5 pad 1 investigation

- **[SOURCE-CONFIRMED]** PCB pad 1 is assigned to `Net-(CN5-Pad1)`, not a
  permanent raw rail name. It connects to R7’s second pad and JP1 pin 2.
  The other R7 pad is `/PB7`.
- **[SOURCE-CONFIRMED]** JP1 pin 1 is `+3V3`; JP1 pin 2 is
  `Net-(CN5-Pad1)`; JP1 pin 3 is `+3V3_FPGA`. A two-position jumper can
  connect CN5.1/R7 to one of those rails.
- **[SOURCE-CONFIRMED]** The layout is therefore not a 5 V supply net. Its
  source is a selectable 3.3 V rail, but the populated board's selected rail
  is not recorded in this repository.
- **[UNVERIFIED]** Whether the actual board uses a jumper, whether the module
  has additional power wiring, and whether there are assembly modifications.
- **[BLOCKED]** Do not connect CN5.1 to a new supply or to socket VDD until the
  physical board, JP1 position, rail voltages, and module wiring are traced
  and measured.

## 8. CN5 pad 9, R7, and PB7 card detect

- **[SOURCE-CONFIRMED]** PCB pad 9 is directly on `/PB7`; R7 is **not** in
  series with CN5.9. R7 connects CN5.1 to PB7.
- **[SOURCE-CONFIRMED]** The schematic notes identify the CN5.9/PB7 signal as
  `CD`. `hardware.h` defines `SD_CD_PIN` as `PINB` and `SD_CD_BIT` as `PIN7`.
- **[SOURCE-CONFIRMED]** `config.h` defaults `SD_CD_PIN_ACTIVE_HIGH` to 0.
  The firmware comment defines 0 as “CD pin shorted to GND when the card is
  inserted”; `main.c` therefore recognizes inserted when PB7 is low.
- **[SOURCE-CONFIRMED]** Firmware initializes PORTB to zero and DDRB to input,
  then makes PB1, PB2, and PB6 outputs for SPI. PB7 remains an input with no
  firmware-enabled pull-up.
- **[SOURCE-CONFIRMED]** R7 is 10 kΩ from PB7 to CN5.1. CN5.1 is tied to
  either `+3V3` or `+3V3_FPGA` through JP1, as selected by the jumper.
- **[INFERRED]** With JP1 selecting a valid 3.3 V source, R7 provides a
  10 kΩ pull-up for PB7. Without a high-level source on CN5.1, R7 is not a
  guaranteed pull-up or pull-down; the “card removed = high” state could
  float unless the module supplies a bias.
- **[BLOCKED]** Actual PB7 voltage with a card inserted/removed, switch
  contact wiring, and the high-state bias source require physical
  measurement. Preserve active-low behavior; do not change firmware polarity
  to mask an unresolved circuit.

## 9. SD module power and logic compatibility

| Electrical item | Source finding | Status |
|---|---|---|
| SD-card VDD | CN5.1 is the selectable 3.3 V side of JP1 and R7. The selected rail and the populated module wiring still require physical measurement. | **SOURCE-CONFIRMED** source CAD; fitted state **BLOCKED** |
| SD-module input | README names an “SD Card module” but provides no module model, circuit, or power source. | **UNVERIFIED** |
| FPGA SPI logic | CN5 signal lines are direct PB GPIO nets; no dedicated voltage translator is shown at CN5. Actual installed I/O-bank voltage is not measured. | **SOURCE-CONFIRMED** routing; voltage **UNVERIFIED** |
| Card-detect level | PB7 is active-low in firmware. A high level when removed needs a valid external bias; the role of CN5.1/R7 is unresolved. | Firmware polarity **SOURCE-CONFIRMED**; physical levels **BLOCKED** |
| Regulator/level shifting/pull-ups in module | No module make/model or module schematic is in the project source. | **UNVERIFIED** |
| Current capacity/power sequencing | No source, card model, rail-current budget, or startup measurement is recorded. | **BLOCKED** |

The three voltage questions are separate: card VDD, module input voltage, and
FPGA SPI logic voltage. Card-detect bias is a fourth circuit question. Do not
assume all four are 3.3 V merely because the silk contains “3.3V”.

### Conditional corrected-power proposal

This is **[PROPOSED]**, not a released circuit:

1. First verify the installed JP1 jumper and the voltage/current at CN5.1.
   Confirm whether the module receives CN5.1 directly and whether R7 is
   intended as the PB7 bias.
2. If the selected 3.3 V rail is rated for the selected card/module’s peak
   current and has acceptable sequencing/ripple, use that single source for
   the socket with local decoupling. Preserve the existing R7-to-PB7 path.
3. If no suitable source is present, use one separately verified regulated
   3.3 V source for the socket, with current capacity chosen from the selected
   card/module datasheets. Include local decoupling and reverse-current
   protection/isolation so it cannot back-feed the riser or another module.
   The PB7 pull-up must be connected to the same verified 3.3 V domain only
   after confirming the FPGA input tolerance.
4. Do not tie an external 3.3 V source directly to CN5.1 while another source
   may drive it. Do not add a regulator, diode, or pull-up value until the
   upstream source, card current, and voltage limits are known.
5. Connect grounds at the verified common reference; maintain one defined
   power source and a documented power-up/down sequence.

## 10. Review-level wiring diagram

The following is a conditional wiring concept; it is not a KiCad schematic or
permission to connect hardware.

```text
               ORIGINAL RISER / ICEGDROM             READER (PROPOSED)

CN5.3 PB3 / MISO  <-------------------------------> SD DAT0 / DO
CN5.4 PB2 / MOSI  -------------------------------> SD CMD / DI
CN5.5 PB1 / SCLK  -------------------------------> SD CLK
CN5.6 PB6 / CS    -------------------------------> SD DAT3 / CS
CN5.7 PB5 / DAT2  - - - - - - - - - - - - - - -> NC in SPI mode
CN5.8 PB4 / DAT1  - - - - - - - - - - - - - - -> NC in SPI mode
CN5.9 PB7 / CD    <------------------------------- socket detect switch
                                                    closes to GND when inserted
CN5.2 GND         -------------------------------- SD VSS / ESD return

CN5.1 AUX/possible external 3.3 V:
       CN5.1 ---- R7 10 kΩ on original riser ---- PB7
       Use as reader VDD only if source/direction/current are verified.

Verified single 3.3 V source ---> isolation (if a second source exists)
                              ---> local decoupling ---> SD VDD
```

**[PROPOSED]** Use a native 3.3 V microSD socket, low-capacitance ESD
protection at exposed signal contacts, short SPI routes, and a ground return
plane. Use no 5 V interface and no level translator unless the measured
FPGA/module electrical specifications require it. A CS pull-up and any
additional PB7 pull-up are candidates only after checking the existing
module’s bias and reset behavior. The actual schematic must wait for the
power and card-detect findings.

## 11. Physical measurements and evidence

No original riser, SD module, Dreamcast motherboard, or measurement
photographs were supplied for this task. No electrical measurement was made.

| Required item | Result | Meter / mode / conditions | Status |
|---|---|---|---|
| CN5 pads 1–9 continuity to destinations | No physical readings | Not supplied | **BLOCKED** |
| CN5.1 trace and continuity across R7 | Source CAD only; no physical readings | Not supplied | **BLOCKED** |
| CN5.9 to R7/PB7 continuity | Source CAD says CN5.9 is PB7 direct; no physical readings | Not supplied | **BLOCKED** |
| Resistance across R7 | Published nominal 10 kΩ only | Meter/model/mode not supplied | **BLOCKED** physically |
| SD module VDD and module-input voltage | No module model or reading | Not supplied | **BLOCKED** |
| FPGA-side supply and SPI logic levels | No reading | Not supplied | **BLOCKED** |
| Card-detect voltage, inserted and removed | Firmware says active-low inserted; no reading | Not supplied | **BLOCKED** |
| Board/module component-side and solder-side images | None supplied | N/A | **BLOCKED** |

**Safety:** Never use resistance/continuity mode on an energized circuit.
Avoid probing adjacent 2.54 mm header pins in a way that could bridge them.
Do not probe the primary/mains side of a Dreamcast PSU; PSU investigation
requires appropriate expertise and isolation. Source inspection is not
physical verification.

## 12. Unverified items and blockers

1. **[BLOCKED]** Actual Dreamcast VA0/VA1/other revision and board number.
2. **[BLOCKED]** GD-ROM assembly identifier XU937/XV779/other.
3. **[BLOCKED]** CN5 physical orientation and installed connector mating side.
4. **[BLOCKED]** Whether pad 1 is intentionally used as an external 3.3 V
   feed, auxiliary line, or another function in the assembled setup.
5. **[BLOCKED]** Physical CN5.1 and CN5.9 traces; actual continuity across R7.
6. **[BLOCKED]** SD module manufacturer/model, VDD, onboard regulator, logic
   translator, pull-ups, and card-detect contact arrangement.
7. **[BLOCKED]** Current capacity and source/power sequencing for the reader.
8. **[BLOCKED]** Actual PB7 high and low levels with card absent/present.
9. **[BLOCKED]** Motherboard/riser/FPGA breakout photos and case dimensions.
10. **[BLOCKED]** Card capacity/filesystem limits validated on physical media.

To unblock physical verification, collect component-side and solder-side
photos of the riser, a close-up of CN5 with pad 1 orientation visible, R7
close-up, and front/back photos plus part markings of the SD module. Record
meter make/model, mode, probe points, readings, and whether the circuit was
powered for each measurement.

## 13. Enclosure and mechanical requirements

**[BLOCKED]** No dimensions are specified because no measured console,
motherboard, FPGA breakout, riser, fan, or panel geometry is available.
Required measurements before board layout:

- motherboard and riser outlines, heights, mounting points, and component
  keep-outs;
- FPGA breakout and cable connector clearances;
- fan inlet/outlet and airflow paths;
- panel location, wall thickness, opening geometry, and card insertion/ejection
  clearance;
- mounting-hole centers, screw sizes, insulation clearance, and service access;
- cable route, connector clearance, and minimum bend radius;
- clearance from conductive surfaces and exposed motherboard components.

**[PROPOSED]** Prefer a replaceable, screw-mounted panel carrier with a
protected slot opening and insulated rear surface. Select push-push versus
push-pull only after evaluating access and retention in the measured case.
Do not set board size or hole dimensions from the riser outline.

## 14. Component and circuit recommendations

These are requirements for a later schematic, not an approved BOM.

| Function | Recommendation | Status / constraint |
|---|---|---|
| Card socket | Native 3.3 V microSD socket with card-detect switch; use manufacturer land pattern and switch pinout | **PROPOSED**; exact part/footprint TBD |
| VDD source | One current-qualified 3.3 V source for the selected card/module | **PROPOSED**; source, peak current, and regulator TBD |
| Isolation | Reverse-current protection if reader supply could meet another powered rail | **PROPOSED**; choose topology after source tracing |
| Decoupling | Local ceramic bypass at socket VDD; value/package from socket/card and regulator guidance | **PROPOSED**; no values finalized |
| ESD | Low-capacitance protection at externally accessible card signal contacts with short ground return | **PROPOSED**; part/package TBD |
| SPI signals | Preserve CN5.3–CN5.6 mappings and mode 0 | **SOURCE-CONFIRMED** compatibility requirement |
| Card detect | Preserve PB7 active-low insertion behavior; retain/replace bias only after measuring CN5.1/R7/module | **SOURCE-CONFIRMED** behavior; circuit TBD |
| Pull-ups | No additional pull-up values approved; R7 is already 10 kΩ to CN5.1 | **BLOCKED** until bias source is known |
| Cable/connector | Keyed 1×9 connection matching reference pitch and orientation; keep SPI short | **PROPOSED**; exact mating connector/cable TBD |

The original external module is not identified, so no statement is made that
it is a bare socket, a 3.3 V module, a 5 V module, or a module with onboard
regulation/level shifting. Do not substitute a generic SD module based only on
similar-looking header labels.

## 15. Risks and safety considerations

- Applying 5 V to an FPGA GPIO or native microSD contact can damage hardware.
- Feeding a second 3.3 V source into CN5.1 or another rail can cause
  back-powering or rail contention.
- An un-biased PB7 input can float and cause false card insertion/removal.
- A wrong connector orientation can swap power, ground, or SPI signals.
- Using a motherboard/GD-ROM schematic for the wrong VA revision can lead to
  incorrect connector assignments.
- ESD and decoupling must be placed based on the final socket and actual
  return path; schematic-only assumptions do not establish protection.
- None of the Sega schematics identifies the SD module supply; they must not be
  used to infer CN5 power.

No reader-to-FPGA connection, order, fabrication, firmware change, or hardware
modification is authorized by this review.

## 16. Final approval checklist

- [ ] Photograph and identify Dreamcast motherboard and GD-ROM assembly.
- [ ] Select the applicable VA0/VA1 and XU937/XV779 reference set.
- [ ] Photograph original riser and SD module, both sides, with CN5 orientation.
- [ ] Record the JP1 jumper position and whether it selects `+3V3` or
      `+3V3_FPGA` for CN5.1/R7.
- [ ] Measure CN5.1, CN5.9, R7, module supply, FPGA supply, and detect states
      with instrument details and powered/unpowered conditions.
- [ ] Confirm CN5.1 source/direction and whether R7 is the actual PB7 pull-up.
- [ ] Confirm card/module current and FPGA logic voltage/tolerance.
- [ ] Approve a single-source, no-backfeed 3.3 V circuit and decoupling.
- [ ] Approve the revised schematic, connector orientation, and wiring diagram.
- [ ] Measure enclosure, card access, fan, cable, mounting, and keep-out geometry.
- [ ] Complete editable KiCad source and review ERC/DRC before manufacturing
      outputs are considered.
- [ ] Explicitly approve any hardware connection or fabrication as a separate
      next step.

## 17. Reference paths

- Sega EU manual details and page index: [RetroTechCollection manual page](https://retrotechwiki.com/Sega_Dreamcast_EU_Service_Manual_%2822-EU%29) and [source PDF](https://github.com/luckyseoul/dreamcast-docs/blob/main/files/service/Sega_Dreamcast_EU_Service_Manual_022-EU.pdf).
- VA0 schematic descriptions: [RetroTechCollection VA0 page](https://retrotechwiki.com/Sega_Dreamcast_VA0_Schematics) and [source service directory](https://github.com/luckyseoul/dreamcast-docs/tree/main/files/service).
- VA0/VA1 and GD-ROM alternatives: [ConsoleMods motherboard information](https://consolemods.org/wiki/Dreamcast:Motherboard_Information), [VA0 full schematic](https://consolemods.org/wiki/images/e/e1/Dreamcast_VA0_FULL.pdf), [VA1 full schematic](https://consolemods.org/wiki/images/2/27/Dreamcast_VA1_FULL.pdf), [XV779 schematic](https://consolemods.org/wiki/images/f/f6/Dreamcast_GD-ROM_XV779.pdf), and the XU937 file listed on the index page.
- Original riser: [`riser.sch`](https://github.com/zeldin/iceGDROM/blob/80a9fa6c8f287ae26b7a5ffd3c6002794bb29ae0/pcb/riser/riser.sch), [`riser.kicad_pcb`](https://github.com/zeldin/iceGDROM/blob/80a9fa6c8f287ae26b7a5ffd3c6002794bb29ae0/pcb/riser/riser.kicad_pcb), [`bom.txt`](https://github.com/zeldin/iceGDROM/blob/80a9fa6c8f287ae26b7a5ffd3c6002794bb29ae0/pcb/riser/bom.txt), and [README](https://github.com/zeldin/iceGDROM/blob/80a9fa6c8f287ae26b7a5ffd3c6002794bb29ae0/README.md).
- Firmware/FPGA: [`sdcard.c`](https://github.com/zeldin/iceGDROM/blob/80a9fa6c8f287ae26b7a5ffd3c6002794bb29ae0/rv32/source/sdcard.c), [`config.h`](https://github.com/zeldin/iceGDROM/blob/80a9fa6c8f287ae26b7a5ffd3c6002794bb29ae0/rv32/source/config.h), [`hardware.h`](https://github.com/zeldin/iceGDROM/blob/80a9fa6c8f287ae26b7a5ffd3c6002794bb29ae0/rv32/source/hardware.h), [`main.c`](https://github.com/zeldin/iceGDROM/blob/80a9fa6c8f287ae26b7a5ffd3c6002794bb29ae0/rv32/source/main.c), [`sdcard_spi.v`](https://github.com/zeldin/iceGDROM/blob/80a9fa6c8f287ae26b7a5ffd3c6002794bb29ae0/fpga/source/sdcard/sdcard_spi.v), and [`top.pcf`](https://github.com/zeldin/iceGDROM/blob/80a9fa6c8f287ae26b7a5ffd3c6002794bb29ae0/fpga/source/top.pcf).

**STOP:** Findings and conditional proposal are presented for review. Await
explicit approval before any hardware connection, modification, or fabrication.
