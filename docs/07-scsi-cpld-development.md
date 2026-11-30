# Tima/Plus — CPLD SCSI hard-drive target development

**Status:** Exploratory design / future work, 30 November 2026. No implementation, hardware selection, ticket approval or release acceptance is implied.
**Physical target:** Original Macintosh Plus M0001AP; external narrow single-ended SCSI.
**Reference baseline:** `pre-release-umac`, inspected at `cb1404a047b25650b7075e08cf75558c39208b8f`.
**Related:** [Introduction](00-introduction.md), [Development roadmap](01-development-roadmap.md), [Unicorn–uMac floppy integration](02-unicorn-umac-integration.md).

## 1. Purpose and scope

Develop our own physical SCSI hard-drive replacement using a 128-macrocell CPLD and an STM32, with storage initially envisaged as an SD card containing a raw disk image. The objective is not another software-only SCSI emulator: uMac is the development and verification environment for the production Verilog, CPLD programming file and STM32 firmware binary. Use the original Macintosh ROM and System Software to exercise these deliverables before building a PCB or flashing the MCU.

This is a future peripheral project, independent of the existing floppy-first OS roadmap and its STM32 floppy milestone. It does not reopen the completed virtual SCSI tickets, alter the pre-release IWM acceptance gate, or authorize feature development on the parked release branch. A separate development branch should be chosen when implementation starts. The existing BlueSCSI option remains available; our own device is an additional development direction.

Potential future reuse: the M68K/AT could use a related SCSI engine as an initiator. That is a separate role and requires separate design and verification; it is not part of the initial target.

## 2. Hardware concept

```text
Macintosh Plus M0001AP / NCR5380
               |
       DB25 SCSI bus (8 data + parity + control)
               |
       Drivers, receivers, termination
               |
        ATF1508AS / EPM7128S
      SCSI target FSM, parity, SPI slave
               |
       MOSI MISO SCLK CS_N IRQ_N RESET_N
               |
             STM32
        SPI master, CDB and command FSM
        Sector buffers, storage management
               |
              SD card
```

**Owner preference:** investigate obtaining the 5 V ATF1508AS (or 5 V EPM7128S) rather than automatically using the existing ATF1508ASV-15JU84 stock. The 3.3 V ASV remains an alternative. The exact suffix, package, availability, tools and I/O supply arrangement remain open. The STM32 model is also open; the existing STM32F411 experience may be useful but is not a selection.

The 5 V CPLD does not eliminate the need to validate SCSI electrical drive, sink current, release behavior and termination. Do not assume CPLD outputs directly meet the single-ended SCSI specification. Select appropriate external drivers/receivers, confirm active-low wired-bus behavior, and verify bus loading, parity, input thresholds and power-off isolation. Investigate 3.3 V CPLD I/O supply on applicable 5 V parts, or appropriate direction-specific level shifting; verify the exact part data sheets and STM32 pin tolerances. Six MCU-facing wires make translation much cheaper than the previous 14-pin parallel proposal. Provide an independent CPLD system clock, fail-safe reset and switchable termination. Check Macintosh Plus TERMPWR limitations and plan externally powered termination with suitable protection; do not back-feed the Macintosh. Final electrical choices require separate review.

| Signal | Direction | Purpose |
| --- | --- | --- |
| MOSI | STM32 -> CPLD | Instructions / outgoing data |
| MISO | CPLD -> STM32 | Status / received data |
| SCLK | STM32 -> CPLD | SPI clock |
| CS_N | STM32 -> CPLD | Frame selection |
| IRQ_N | CPLD -> STM32 | Level-sensitive event / byte readiness |
| RESET_N | STM32 -> CPLD | Local controller reset |

Start with asynchronous narrow target operation, one configurable target ID (0–6; Macintosh initiator ID 7 in the current model), no synchronous negotiation, tagged queues or disconnect/reconnect. Support required message handling or defined rejection; assess ATN/MESSAGE OUT, parity and reset behavior against the Macintosh and SCSI requirements rather than silently ignoring them.

## 3. Responsibility split

| CPLD (synthesizable) | STM32 (production firmware) |
| --- | --- |
| Selection, BSY and bus release | Transaction/command state machine |
| Physical phases, direction and drive enables | CDB length, interpretation and LUN |
| REQ/ACK byte handshake and parity | Sense, status and message policy |
| Byte mailbox, readiness, first-byte marker | Byte counts and full sector buffers |
| SPI framing, control and IRQ | Disk capacity, LBA, SD card, image management |
| Independent SCSI reset handling | Recovery, storage error handling |

A complete CDB or sector FIFO in the CPLD is not the starting point: a 6-byte CDB alone needs 48 storage bits, a 10-byte CDB 80, and a sector 4096. The 128-macrocell constraint favors a single-byte mailbox, with possible sharing of receive/transmit storage if safe. Actual macrocell/product-term usage, clock-domain costs and fitter timing are unknown. Add a second buffer or more autonomous sequencing only if measured performance or correctness justifies it.

## 4. Byte-level transport and flow control

The target drives REQ; the initiator drives ACK. A SCSI command consists of multiple byte handshakes within the COMMAND phase, not separate selections. SCSI DATA IN and DATA OUT likewise transfer each byte through an asynchronous handshake.

### Host to device (COMMAND, DATA OUT, MESSAGE OUT)

1. CPLD detects valid selection, asserts BSY and sets the required phase (including any required message handling).
2. With a free receive mailbox, assert REQ. Macintosh presents data/parity and asserts ACK.
3. Latch the byte, check parity and release REQ in accordance with SCSI timing. Assert IRQ to indicate a pending event/byte. Wait for ACK to release before any next request or phase change.
4. STM32 reads the mailbox and metadata as SPI master. A complete valid SPI transaction explicitly consumes the byte; an aborted frame or status-only read must not consume it.
5. If firmware authorizes continuation, reassert REQ when the mailbox is free and ACK is released. Otherwise wait for the next firmware instruction.

Complete the physical handshake promptly; do not hold REQ merely while SPI is servicing the byte. Back-pressure is applied by withholding the *next* REQ.

### Device to host (DATA IN, STATUS, MESSAGE IN)

1. IRQ/readiness indicates the transmit mailbox can accept a byte, subject to the defined event/phase rules.
2. STM32 writes the byte over SPI; CPLD holds data and odd parity stable for the required setup time, then asserts REQ.
3. Macintosh asserts ACK; CPLD releases REQ and completes the handshake, including data hold and ACK release.
4. Mark the mailbox available and advertise readiness for another byte, or wait for the next phase instruction. Do not change phase or release BSY mid-handshake.

A selection event and a first-command-byte marker must be unambiguous. Preserve the first-command marker until its byte is successfully consumed, even if a status read or message precedes it. SCSI RST has priority over SPI and normal phases: release target-driven signals, invalidate stale mailboxes/frames and notify firmware of reset. Define interrupt acknowledgement, simultaneous events, reset epochs and timeout recovery before RTL implementation.

### Candidate SPI frame (not frozen)

Full-duplex 16-bit transactions, e.g. MISO = status header + byte; MOSI = operation + argument. The illustrative MISO header is:

| Bit | Meaning |
| --- | --- |
| 15 NEW | First command byte of newly selected transaction |
| 14 VAL | Valid received byte |
| 13 RST | Pending bus reset |
| 12 ERR | Parity/protocol error |
| 11 BSY | Connection active |
| 10 MSG | Phase bit (asserted = 1) |
| 9 C/D | Phase bit |
| 8 I/O | Phase bit |
| 7:0 | Data byte or defined status argument |

Transmit-ready/event discrimination, selection notification and error details need an explicit encoding (e.g. additional status operation or revised header); the table is not a complete protocol. Candidate operations: status/NOP, RX_CONTINUE, RX_PAUSE, SET_PHASE, TX_BYTE, COMPLETE, reset-event acknowledgement and ABORT. Distinguish safe release/recovery from successful completion. Status/message completion may be automated in RTL if it fits; STM32 retains SCSI semantic decisions.

SPI full duplex means MOSI control cannot depend on MISO data not yet received in the same frame. Pause on the first opcode or any undecided byte, then resume explicitly; the STM32 can predict the final CDB byte once length is known. For known data lengths, firmware can authorize continuation until the last byte. Define whether status is a frame-start snapshot and when writes commit; prevent duplicate/lost bytes across CS abort, reset and asynchronous clock crossings. IRQ is level-sensitive, not a short pulse. During bulk transfers it can serve as a polled readiness signal rather than requiring an ARM interrupt on every byte.

Do not assume an unpaced SPI DMA burst fits in a one-byte mailbox. DMA/streaming and extra buffering are optional later optimizations requiring demonstrated flow control.

## 5. Timing and the Macintosh Plus

Apple Technical Note DV24 gives a 6 microsecond maximum recommended inter-byte spacing for Plus blind transfers. The Plus may silently return incorrect data if the target cannot keep up (see DV14 and Inside Macintosh). A legal asynchronous SCSI stall is not necessarily compatible with the Macintosh's blind software path.

At 8 MHz a 16-bit SPI frame occupies 2 microseconds; at 16 MHz it occupies 1 microsecond, before CS gaps, synchronization, firmware/IRQ latency, and SCSI handshaking. Explore these rates rather than assume they are achievable. An initial engineering target is roughly 2–3 microseconds of controller-induced inter-byte delay, with margin against the Apple limit. Measure both total inter-byte spacing and individual contributors; test both transfer directions and sector boundaries.

Prefetch data before DATA IN, buffer DATA OUT in RAM, avoid blocking SD access during timing-critical transfers, and explore multi-sector buffering if needed. Independent SCSI logic must run even while SPI is stopped. Compare independent SPI/SYS_CLK domains with oversampled SPI; verify clock-domain crossings, synchronization, stable multi-bit mailbox data and reset behavior. Candidate clocks such as 32 MHz SYS_CLK and 8–16 MHz SPI are experiments, not hardware requirements or proven frequencies.

## 6. Existing uMac integration boundary

The inspected branch already has:
- `devel/umac/include/scsi5380.h` and `src/scsi5380.c`: NCR5380 register model, PIO ACK/REQ and pseudo-DMA entry points.
- `devel/umac/include/scsi_disk.h` and `src/scsi_disk.c`: software target with a 16-byte CDB buffer, 512-byte sector buffer and storage callbacks.
- `devel/umac/src/scsi_image.c`: raw image backend.
- `devel/umac/tests/test_scsi.c` and `CMakeLists.txt`: controller, disk and optional Plus ROM tests.

The current `scsi_target` contract exposes `reset`, `peek` and `transfer` callbacks, with the latter called per completed byte and returning the next phase. `scsi5380.c` generates REQ from its own connection/PIO-ACK state, and handles phase transitions and selection internally. Therefore replacing only `scsi_disk.c` would bypass the CPLD's real REQ/ACK and phase engine.

Introduce a selectable signal-level backend underneath the Macintosh-visible NCR5380 registers. In RTL mode, selection/BSY, REQ, phase, data/parity and release must come from the actual Verilated target, with initiator signals and drive enables resolved on a virtual bus. Model contention and released lines; advance the bus even without CPU register accesses. Preserve the current callback backend and its tests as the fast functional reference. Audit pseudo-DMA and blind reads/writes: do not silently wait for a target in an access where real Plus hardware would not wait. Test current NCR behavior before refactoring and retain guest-visible register semantics.

```text
Original ROM + System Software (uMac/Musashi 68000)
                          |
                   NCR5380 model
                          |
                Signal-level SCSI bus
                          |
              Verilated production RTL
                          |
          Six-wire SPI / IRQ / RESET model
                          |
      Native firmware core OR Unicorn STM32 binary
                          |
                  Storage model / image
```

## 7. Firmware development: native and Unicorn

Use common portable command, transaction and storage logic with small platform interfaces. A native host build provides rapid functional tests, source-level debugging, sanitizers and fault injection. The ARM build is the production firmware.

Then run the actual production STM32 binary under Unicorn, potentially in a dedicated worker thread. Load the production ELF/BIN (same build and corresponding symbols), model flash/SRAM and reset vectors, and implement the STM32 peripheral subset used by the chosen firmware: RCC, GPIO/EXTI, SPI, timers/SysTick, interrupt controller, DMA if used, and SD/SPI/SDIO storage as applicable. Unicorn CPU execution alone is not a complete STM32 model; exception delivery, interrupt latency and peripheral semantics must be explicitly verified.

The virtual SPI master must generate the same observable pin-level transfers as the hardware. The MCU firmware must see IRQ/readiness and real data from the RTL, not synthetic completed CDBs. For storage fidelity, distinguish fast block-image callbacks from an SD-card/peripheral model that exercises the actual production storage driver. Use the latter when claiming full binary-path coverage.

A shared deterministic virtual-time scheduler must coordinate Musashi, Verilator, SPI edges, peripheral events and the Unicorn worker. A thread is an implementation option, not a timing authority: no wall-clock sleeps or unsynchronized host thread races should define device behavior. Keep RTL evaluation single-owner or explicitly serialized; use bounded execution slices, synchronized event queues and repeatable seeds/traces. Model configurable CPU/peripheral latency and validate against real measurements later; Unicorn instruction execution does not establish Cortex-M cycle-accurate timing.

Provide ELF-symbol-aware debugging (e.g. debugger adapter or GDB remote stub if implemented), breakpoints, memory/register inspection, instruction traces and VCD/FST RTL waveforms on a shared time axis. Pause/resume coherently for debugging; a debugger pause must not be mistaken for a physical timing violation. Native and binary modes are complementary; neither alone proves electrical operation.

Unlike the floppy bridge in document 02, this project deliberately co-simulates production CPLD RTL and exposes signal-level timing. Do not change the floppy design's scope by implication.

## 8. Incremental implementation and acceptance

| Step | Planned work / evidence |
| --- | --- |
| 0 | Inspect NCR5380, disk command coverage, guest access timing and tests; specify signal and SPI contracts, clocks, error handling. |
| 1 | Standalone Verilator testbench for selection, reset, parity, REQ/ACK and SPI mailbox; random ACK/SPI latency, aborted CS, last byte and phase transitions. |
| 2 | Fit basic RTL early on 128-macrocell candidates; record macrocell, product-term, routing and timing evidence. Iterate without adding speculative features. |
| 3 | Add selectable uMac signal-level backend; preserve native SCSI controller/disk/ROM tests and compare command traces. |
| 4 | Native portable STM32 firmware core: implement required Macintosh disk commands, status/sense and sector/image access. Reuse/reference existing target logic only after reviewing its interface and suitability. |
| 5 | Boot original ROM/System Software via RTL target; run inquiry, capacity, read/write, format/driver compatibility where supported, reboot and persistence checks on disposable images. |
| 6 | ARM production build and Unicorn integration; exercise actual binary, SPI IRQ/polling and storage paths, with symbolic debugging. Compare native and binary traces and image contents. |
| 7 | Timing/fault stress: blind and polled transfers, delayed IRQ service, SPI speed/phase, SD delays, parity errors, reset mid-byte, timeouts, multi-sector boundaries and data integrity. Use independently checked hashes/readback, not just successful boot. |
| 8 | Choose final CPLD/STM32 and electrical interface from measured evidence; complete fit, timing constraints, schematic and PCB review. |
| 9 | Prototype on physical M0001AP; scope/logic analyzer measurements, termination/power validation, original-ROM boot and verified reads/writes on disposable media. |

Initial command candidates include TEST UNIT READY, REQUEST SENSE, INQUIRY, READ/WRITE(6), READ CAPACITY, READ/WRITE(10), MODE SENSE/SELECT, START STOP and FORMAT UNIT as required by the chosen Macintosh driver. Actual command support and semantics need verification; do not acknowledge unsupported destructive commands as successful.

Acceptance requires no dropped/duplicated bytes, no phase changes before a complete handshake, correct reset release, stable payload/metadata, reproducible traces, unchanged legacy backend regressions and matching expected disk contents. Test blind transfers with realistic host behavior and eventual hardware measurements; functional simulation cannot prove physical timing or electrical compliance.

## 9. Development environment and outputs

Use the established Cups OS split: authoritative repository, source, Verilator, native/ARM toolchains and debugger on `devel`; remote build-only `devel-rtl` for Yosys/atf15xx_yosys and Atmel fitting/JEDEC generation. If EPM7128S is selected, confirm a compatible legacy Quartus flow and use a suitable isolated build environment. Return build logs, reports and programming artifacts to the authoritative workspace. Pin tool versions and record source revisions, part/speed/package, constraints and artifact hashes.

Deliverables: synthesizable Verilog, testbenches and traces; CPLD programming file and fitter/timing reports; portable source and production STM32 ELF/BIN; uMac backend and optional Unicorn peripheral models/debugging support; disk integrity and timing regression suite; reviewed schematic/PCB and physical test evidence.

Open decisions: exact 5 V CPLD and electrical interface, STM32 model and clocks, SPI framing and readiness encoding, ATN/message support, mailbox size and polling/DMA strategy, storage interface, scheduler/peripheral implementation, source tree placement and implementation branch. No RTL or firmware work is authorized by this design note.

## References

- Apple Technical Note DV24, [Fear No SCSI](https://leopard-adc.pepas.com/technotes/dv/dv_24.html).
- Apple Technical Note DV14, [SCSI Bugs](https://leopard-adc.pepas.com/technotes/dv/dv_14.html).
- Apple, [Inside Macintosh: Devices — Using the SCSI Manager](https://leopard-adc.pepas.com/documentation/mac/Devices/Devices-122.html).
- [Unicorn Engine](https://www.unicorn-engine.org/) and its [API definitions](https://github.com/unicorn-engine/unicorn/blob/master/include/unicorn/unicorn.h).
- Existing uMac source and tests on the reference revision identified above; exact CPLD and STM32 data sheets and SCSI electrical specifications to be reviewed during implementation.
