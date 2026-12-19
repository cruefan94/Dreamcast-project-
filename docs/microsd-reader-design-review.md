# Custom Dreamcast microSD Reader — Design Review

**Status:** Preliminary design review; **not approved for fabrication**
**Scope:** Custom, serviceable microSD reader compatible with the original
iceGDROM FPGA and firmware. No FPGA pin changes or firmware changes are
proposed.

**Repository status:** A later, more complete source audit is in
[sega-documents-cn5-power-review.md](sega-documents-cn5-power-review.md).
It records the open branch/PR status and supersedes any earlier prose that
states CN5.1 has no selectable 3.3 V connection. The review below remains
preliminary until physical CN5, JP1, card-detect, rail, and enclosure checks
are complete.

## Decision summary

Use a small, replaceable front-panel carrier with a native 3.3 V microSD socket,
short SPI routing, a low-capacitance ESD array at the card contacts, and a
keyed connection to the riser. Keep the existing CN5 SPI pins and PB7 card
detect unchanged. Do not fit level translators or an SD-module regulator
unless measurements show one is required.

The reference files establish the SPI signals and most of CN5. CN5 pad 1 is
the center net of JP1, which can select `+3V3` or `+3V3_FPGA`; R7 (10 kΩ)
biases PB7 from that selected net. CN5 pad 9 is directly PB7. The existing
firmware uses PB7 as active-low card detect. The fitted JP1 position and the
existing reader module’s power source must be traced and measured before wiring
or releasing a schematic.

## A. Original iceGDROM interface analysis

The reference is `zeldin/iceGDROM`, source revision
[`80a9fa6`](https://github.com/zeldin/iceGDROM/tree/80a9fa6c8f287ae26b7a5ffd3c6002794bb29ae0).
Its README describes a separate SD Card module connected to CN5; the reference
design does **not** put a microSD socket on the riser.

The RV32 firmware configures SPI through the FPGA’s SD-card peripheral. In
`rv32/source/sdcard.c`, initialization uses a 249 kHz SPI clock
(39.5136 MHz / 159), then switches to 13.2 MHz (39.5136 MHz / 3) for reads.
`fpga/source/sdcard/sdcard_spi.v` holds SCLK low when idle and samples MISO on
the rising edge: SPI mode 0 (CPOL=0, CPHA=0). Chip select is active low and is
released high between transactions. The implementation uses CMD0, CMD8,
ACMD41, and CMD58 initialization, recognizes SDSC versus SDHC block
addressing, and reads 512-byte sectors with CRC checking.

Firmware’s card-detect input is PB7. `SD_CD_PIN_ACTIVE_HIGH` defaults to 0;
`main.c` treats a low PB7 as “inserted”. Do not change that polarity or the
SPI pin mapping as part of this PCB.

## B. CN5 connector pinout

This table follows the CN5 footprint pad-to-net mapping in `riser.kicad_pcb`
and the signal labels in `riser.sch`. Numbering is the **CN5 footprint pad
number**, not a generic SD-module header convention.

| CN5 pad | Reference net / label | Proposed use |
|---:|---|---|
| 1 | `Net-(CN5-Pad1)`; JP1 center pad; connected to PB7 through R7, 10 kΩ | JP1-selectable 3.3 V supply node; verify fitted jumper and module wiring |
| 2 | GND | Ground reference |
| 3 | PB3 / D0 / MISO | Card DO to FPGA MISO |
| 4 | PB2 / CMD / MOSI | FPGA MOSI to card CMD |
| 5 | PB1 / CLK / SCLK | FPGA SCLK to card CLK |
| 6 | PB6 / D3 / CS | Active-low chip select |
| 7 | PB5 / D2 | Unused in SPI mode |
| 8 | PB4 / D1 | Unused in SPI mode |
| 9 | PB7 / CD | Active-low card-detect input in the default firmware |

**Electrical gate:** The PCB net list assigns CN5.1 to JP1 pin 2, while JP1
pin 1 is `+3V3` and JP1 pin 3 is `+3V3_FPGA`. Pad 1 is therefore a selectable
3.3 V supply node, not a verified module pinout or a 5 V rail. The fitted
jumper position and external module wiring remain unverified. Before
connecting a custom reader, trace CN5 pads 1 and 9 on the physical riser,
identify how the existing module is powered, and measure its power and logic
rails. The custom design must get card power from a verified 3.3 V source with
adequate current capacity and share the riser ground.

## C. Existing schematic and PCB review

- `pcb/riser/riser.sch` describes CN5 as a generic 1×9, 2.54 mm header. The
  BOM calls it a 9-pin header; the README calls the attached device an “SD Card
  module” but does not identify its manufacturer, power wiring, or pinout.
- The PCB is a 2-layer, 1.6 mm board with a 100 × 90 mm outline. It has no
  copper zones/ground plane. CN5 is a through-hole header; there is no
  dedicated microSD socket, card-contact ESD array, or level translator shown
  at CN5. R7 is 10 kΩ between PB7 and CN5 pad 1; JP1 connects CN5 pad 1 to
  `+3V3` or `+3V3_FPGA`, but the actual jumper position remains unverified.
- The FPGA signals are direct GPIO-level connections; no dedicated voltage
  translation is shown for the SD interface. Keep the card interface at the
  verified FPGA I/O voltage (expected to be 3.3 V) and confirm this at the
  actual board. Do not attach a 5 V SPI module.
- The riser layout and silk are insufficient to establish the electrical
  connection of “SDCARD 3.3V”; inspect the existing assembly and check
  continuity/voltage before reusing that label as a design assumption.

## D. Proposed reader schematic (concept)

This is the review-level connection proposal, not a released KiCad schematic.
J1 retains CN5’s verified signal assignments. J_PWR is provisional and may be
unneeded if the fitted JP1 rail is sufficient and physically verified; its
source, connector, and rating must be approved after measuring the riser.

```text
                         U1: low-capacitance ESD protection
J1.3 PB3 / MISO  <-------+---------------------- SD DAT0 / DO
J1.4 PB2 / MOSI  --------+---------------------> SD CMD / DI
J1.5 PB1 / SCLK  --------+---------------------> SD CLK
J1.6 PB6 / CS    --------+---------------------> SD DAT3 / CS
                         |
                         +-- R1 47 kΩ (candidate) -- verified +3V3

J1.9 PB7 / CD    <------------------------------ socket detect switch
J1.2 GND         -------------------------------- socket VSS / ESD GND
J1.1 AUX          NC pending trace; do not connect to socket
J1.7 PB5 / DAT2   NC in SPI mode
J1.8 PB4 / DAT1   NC in SPI mode

J_PWR.1 verified +3V3 -------------------------- socket VDD
                            |-- C1 100 nF --|
                            |-- C2 1 µF ----|-- GND
J_PWR.2 GND ------------------------------------ socket VSS
```

Use a native 3.3 V socket and no level shifter. Put U1 immediately beside the
socket as a shunt to ground, not in series with the SPI signals. The six U1
channels are proposed for the six SD signal contacts (DAT0–DAT3, CMD, CLK);
DAT1/DAT2 remain disconnected from the host. Protection for the socket detect
switch and VDD contact must be finalized during schematic capture. Place C1 beside the socket
VDD pin; C2 is a local bulk bypass candidate. R1 is only a candidate pull-up
to keep CS inactive during reset; verify the existing module and boot behavior
before fitting it. Do not add pull-ups to other SPI lines without a demonstrated
need. Wire the socket’s card-detect switch so insertion pulls PB7 low, matching
the existing firmware.

## E. Proposed PCB placement and routing

```text
             Enclosure panel / card opening
       ┌─────────────────────────────────────┐
       │ microSD socket J2   U1 (ESD)        │
       │     ┌───────┐      [near contacts]  │
       │     └───────┘                       │
       │ C1/C2   short SPI fanout     J1     │
       │         (top layer)        1×9      │
       │      bottom-layer ground plane      │
       │     o                         o     │  mounting features TBD
       └─────────────────────────────────────┘
          J_PWR to verified 3.3 V and GND
```

Recommended approach: a replaceable panel-mounted carrier, with the socket
opening aligned to a protected enclosure cutout and a short keyed harness to
CN5 plus a separately verified power connection. This makes the card
accessible with the Dreamcast assembled and lets the reader be serviced
without disturbing the FPGA/riser. Add an insulating backer or cover so the
card and solder joints cannot reach motherboard components or conductive
enclosure surfaces.

Use a continuous bottom ground plane and short, direct SCLK/CS/MOSI/MISO
routing. Keep the SPI group together with a nearby ground return; avoid stubs
and unnecessary vias. Put the ESD array at the socket, not at the riser end.
Keep the socket power path short and decoupled. Final trace lengths, board
outline, slot cutout, hole coordinates, and connector orientation are **not
specified yet**: the repository has no enclosure measurements, console
revision, mounting datum, or cable route. Do not infer them from the riser
outline.

## F. Candidate components and datasheets

These are candidates for review, not a purchasing or fabrication BOM. Exact
packages, footprints, ratings, alternates, and connector part numbers must be
checked against the latest manufacturer drawings and the measured enclosure.

| Ref. | Candidate | Purpose | Datasheet / source |
|---|---|---|---|
| J2 | Hirose DM3AT-SF-PEJM5 | Top-mount, push-push microSD socket; card-detect switch | [Hirose product page](https://www.hirose.com/product/p/CL0609-0031-0-00?lang=en); [mechanical drawing](https://www.mouser.com/datasheet/3/731/1/DM3AT_SF_PEJM5_CL0609_0031_0_00_2DDrawing_0000947170.pdf) |
| U1 | TI TPD6E05U06 (package/orderable variant TBD) | Six-channel, low-capacitance ESD protection for the SD signal contacts | [TI product page](https://www.ti.com/product/TPD6E05U06); [datasheet](https://www.ti.com/lit/ds/symlink/tpd6e05u06.pdf) |
| J1 | 1×9, 2.54 mm keyed harness/header (exact part TBD) | Preserve CN5 signals and orientation | Original footprint/BOM is reference-only; verify the mating connector |
| J_PWR | Two-pin keyed power connector (TBD) | Verified 3.3 V and common ground, separate from CN5 | Select only after riser rail/current verification |
| C1 | 100 nF X7R ceramic (candidate) | Local high-frequency bypass | Select package/voltage rating during schematic capture |
| C2 | 1 µF X7R ceramic (candidate) | Local bulk bypass | Select package/voltage rating during schematic capture |
| R1 | 47 kΩ (candidate) | CS pull-up to verified 3.3 V | Fit only after reset/boot compatibility review |

The SD Association publishes its [Physical Layer Simplified
Specification](https://www.sdcard.org/downloads/pls/). The selected socket
footprint and switch contacts must be taken from the manufacturer’s current
recommended land pattern, not a generic microSD footprint.

## G. Electrical and firmware compatibility

| Item | Finding / design requirement |
|---|---|
| Card supply | 3.3 V nominal. CN5.1 is selectable through JP1 between `+3V3` and `+3V3_FPGA`; verify the installed jumper and rail/current first. |
| SPI logic | Direct 3.3 V-compatible logic is expected from the FPGA GPIO interface; confirm the actual riser/breakout I/O rail. No 5 V connection or level conversion is proposed. |
| SPI mode | Mode 0, idle-low SCLK, sample on rising edge. |
| SPI clock | 249 kHz during initialization; 13.2 MHz for normal reads, per firmware divider values. |
| CS | PB6 / CN5.6, active low during commands/read; high between transactions. Candidate 47 kΩ pull-up requires review. |
| MOSI / MISO | FPGA PB2 → card CMD/DI; card DAT0/DO → FPGA PB3. |
| Ground | CN5.2 is GND. All socket, ESD, power-input, and FPGA returns need the same ground reference. |
| Card detect | PB7 / CN5.9, active low by default. Socket switch must preserve this polarity. R7 is 10 kΩ to CN5.1; JP1 selects whether CN5.1 uses `+3V3` or `+3V3_FPGA`. |
| Signal length | Reference does not specify the SD module cable length or trace-length constraint. Keep reader routes short and avoid uncharacterized extension cables. |
| Card addressing | Source supports SDSC byte addressing and SDHC block addressing; 32-bit sector numbers imply a theoretical 2 TiB address ceiling with 512-byte sectors, not a tested card-size guarantee. |
| Filesystem | Firmware parses FAT16/FAT32 with 512-byte sectors; FAT12 is explicitly rejected. exFAT is not supported. Use tested FAT16/FAT32 media and the expected `DISC0000.GI0`, `DISC0001.GI0`, … naming/image format. Do not claim out-of-box SDXC/exFAT compatibility. |
| Signal conditioning | No dedicated level shifter, ESD array, or card-socket decoupling is shown on the riser at CN5. Add only the reviewed ESD and local passive components proposed above. |

## H. Enclosure and serviceability

Select a front or rear panel location only after inspecting the exact Dreamcast
revision and measuring the case. The preferred solution is the replaceable
panel carrier described above, rather than a loose internal socket or an
unrestrained extension. The card should eject far enough to grip without
removing the enclosure; the push-push action must not project into a nearby
board or wall. Provide a screw-secured carrier, insulating rear cover, clear
“microSD”/orientation marking, and clearance from motherboard cooling paths.

No enclosure CAD, physical dimensions, chosen mounting datum, or card-slot
position is present in the repository. Those items are approval blockers, not
dimensions to guess.

## I. Test and validation procedure

Perform these stages in order; do not connect the custom reader to the FPGA
until the standalone stage passes.

1. **Design release check:** approve the pinout, socket drawing/footprint,
   resolved CN5 pad 1/pad 9 behavior, verified power source, ESD choice,
   enclosure dimensions, and schematic/layout. Run electrical-rule and
   design-rule checks on the KiCad source before releasing manufacturing files.
2. **Unpowered inspection:** inspect soldering and orientation; check for
   shorts between 3.3 V, ground, and every signal; verify ground continuity;
   verify each CN5-to-socket route and card-detect switch continuity. Confirm
   DAT1/DAT2 are intentionally unconnected in SPI mode.
3. **Power-only test:** with the card removed and the reader isolated from the
   FPGA, current-limit the verified 3.3 V bench supply. Measure socket VDD
   under load and check for heating or unexpected current. Confirm there is no
   5 V on any card contact.
4. **Standalone SPI test:** use a dedicated 3.3 V SPI test host (not the
   Dreamcast FPGA and not a Raspberry Pi writer connected at the same time).
   Verify mode 0, 249 kHz initialization, card detect polarity, initialization,
   and readback of known 512-byte sectors with CRC verification.
5. **Filesystem/image test:** on the isolated test host, mount test FAT16 and
   FAT32 media, read the expected game-image filenames, and compare known
   sectors/checksums. Exercise sustained reads and repeated insertions and
   power cycles; record card model, capacity, filesystem, clock, duration, and
   results. Establish a tested capacity limit rather than relying on the
   theoretical addressing ceiling.
6. **FPGA integration:** only after steps 1–5 pass, connect to the riser with
   power off. Confirm 3.3 V logic, CS idle-high, PB7 active-low detect, card
   initialization, image recognition, game reads, and repeated Dreamcast
   power cycles. Do not change FPGA pins or firmware as part of this test.
7. **Enclosure check:** confirm card access with the case assembled, retention,
   insulation, screw security, and no contact with the motherboard or airflow
   obstruction.

### Card transfer between Dreamcast and Raspberry Pi

The Dreamcast reader and Pi writer are separate interfaces. Never connect the
Dreamcast FPGA and Pi to the card simultaneously.

1. Shut down the Dreamcast and remove power.
2. Remove the microSD card.
3. Insert it into the Raspberry Pi’s dedicated card reader/writer.
4. Transfer game images and verify the resulting files/checksums.
5. Safely eject/unmount the card.
6. Reinsert it into the Dreamcast reader.
7. Restart the Dreamcast.

No automated transfer circuit is proposed. Revisit only if a future design
provides hardware isolation and interlocking that prevents simultaneous host
access.

## Deliverable status and approval gates

This document is the first review deliverable. The proposed schematic and
placement are intentionally conceptual; they are not editable CAD sources or
manufacturing outputs. After the review gates are closed and the design is
approved, create the KiCad schematic/PCB, BOM with selected orderable parts,
assembly instructions, ERC/DRC reports, and electrical test record. Generate
Gerber, drill, and pick-and-place files only from that approved revision.

**No PCB has been fabricated or ordered. Do not fabricate until the design is
reviewed and approved.**

## Reference files

- [Riser schematic](https://github.com/zeldin/iceGDROM/blob/80a9fa6c8f287ae26b7a5ffd3c6002794bb29ae0/pcb/riser/riser.sch)
- [Riser PCB](https://github.com/zeldin/iceGDROM/blob/80a9fa6c8f287ae26b7a5ffd3c6002794bb29ae0/pcb/riser/riser.kicad_pcb)
- [Riser BOM](https://github.com/zeldin/iceGDROM/blob/80a9fa6c8f287ae26b7a5ffd3c6002794bb29ae0/pcb/riser/bom.txt)
- [iceGDROM SD firmware](https://github.com/zeldin/iceGDROM/blob/80a9fa6c8f287ae26b7a5ffd3c6002794bb29ae0/rv32/source/sdcard.c)
- [Filesystem implementation](https://github.com/zeldin/iceGDROM/blob/80a9fa6c8f287ae26b7a5ffd3c6002794bb29ae0/rv32/source/fatfs.c)
- [FPGA SPI implementation](https://github.com/zeldin/iceGDROM/blob/80a9fa6c8f287ae26b7a5ffd3c6002794bb29ae0/fpga/source/sdcard/sdcard_spi.v)
- [FPGA peripheral pin mapping](https://github.com/zeldin/iceGDROM/blob/80a9fa6c8f287ae26b7a5ffd3c6002794bb29ae0/fpga/source/top.pcf)
