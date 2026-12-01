# Unit tests for the UKNCBTL emulation core

Status: phases 0 to 4 are implemented, phase 5 is optional and not started. The tests are a Windows-only unit test project built on the Microsoft Native Unit Test Framework (CppUnitTest), covering `emulator/emubase/`. Current numbers: 277 tests, 270 pass, 7 are ignored known-bug tests (see "Bugs found by the tests"); they run in Visual Studio 2015 and later, and in AppVeyor.

## Summary

| Item | What | Phase | Status |
|---|---|---|---|
| 1 | New project `tests/UKNCBTL-Tests.vcxproj` (native unit test DLL), added to `UKNCBTL-VS2015.sln` | 0 | done |
| 2 | `TestCommon.cpp`: test-side replacements for the UI-coupled functions of `Common.cpp` | 0 | done |
| 3 | Run the tests in AppVeyor with `vstest.console.exe` | 0 | done |
| 4 | Disassembler tests (table-driven) | 1 | done, 30 tests, all pass (the jump arrow tests include the absolute and the `JSR` forms, and the odd targets; two tests cover `Disasm_FloatToString`, the FIS number to string conversion: the usual numbers and the limits) |
| 4a | Instruction hint tests (`Disasm_GetHint`, and the wrappers `Disasm_GetInstructionHint`, `Disasm_GetJumpConditionHint`) | 1 | done, 39 tests (all pass; no known-bug test is left); they cover every addressing mode of `JMP`, `CALL` and `JSR`, the HALT-mode commands in both modes, `MARK`, `DIV`/`ASHC`, FIS (three lines: the register, and the two arguments as word pairs with the decoded value) and the `MFPS`/`MTPS`/`SXT`/`C=` additions |
| 5 | Test harness for CPU/PPU instructions, then instruction tests | 2 | done for the CPU, 80 tests |
| 6 | Memory controller and motherboard tests | 3 | done, 59 tests |
| 7 | Floppy, hard drive and sound chip tests on generated images | 4 | done, 67 tests |
| 8 | Optional: ROM-based golden tests | 5 | not started |

## Background

The repository has no unit tests. Regression and performance checks live in the separate `ukncbtl-testbench` project, which has its own copy of `emubase` and drives it as a console program. The Qt port has a `UnitTests.cpp` based on QTest, but it only checks a few helper functions from `Common`.

`emulator/emubase/` is about 10 000 lines in 7 `.cpp` files (`Board`, `Processor`, `Memory`, `Floppy`, `Hard`, `Disasm`, `SoundAY`). It is written in a mostly procedural style, with a small number of classes: `CMotherboard`, `CProcessor`, `CMemoryController`, `CFloppyController`, `CHardDrive`, `CSoundAY`. Most of the logic can be driven through public methods and plain data, which suits table-driven tests.

Decisions already made:

- The test project is Windows-only and uses the same `stdafx.h` as the emulator. No portability shims, no CMake.
- The tests of the Qt ports use QTest and live in the Qt repositories. They are out of scope here.
- CppUnitTest is the framework, because the project is Visual Studio based anyway and the framework needs no third-party code. Alternatives considered: doctest (single header, plain exe, no Test Explorer) and GoogleTest (heavier, newer versions need C++14/17). Both remain a fallback if CppUnitTest turns out to be a poor fit.

## Design

### Project layout

```
tests/
  UKNCBTL-Tests.vcxproj      native unit test project, DLL
  stdafx.cpp                 PCH create, same stdafx.h as the emulator
  TestCommon.cpp             replacements for the UI-coupled part of Common.cpp
  TestHelpers.h/.cpp         TestBoard fixture, TempFile, Eq(), module init
  DisasmTests.cpp            Disasm_*       disassembler, jump detection and FIS number conversion
  HintTests.cpp              Hint_*         instruction hints and jump hints of the disassembler view
  ProcessorTests.cpp         Processor_*    ALU and shift instructions, flags
  ProcessorControlTests.cpp  Processor_*    addressing modes, branches, jumps, traps, MUL/DIV/ASH
  ProcessorSystemTests.cpp   Processor_*    T-bit trace trap, RTI/RTT, WAIT, RESET
  MemoryTests.cpp            Memory_*       CPU and PPU memory maps, ports, bus errors
  BoardTests.cpp             Board_*        reset, loading, channels, timer, events, image
  FloppyTests.cpp            Floppy_*       floppy controller on generated .dsk/.rtd images
  HardDriveTests.cpp         Hdd_*          IDE hard drive on generated images
  SoundAYTests.cpp           SoundAY_*      AY-3-8910 tone, noise, volume, envelope
```

The project compiles `emulator/emubase/*.cpp` directly (relative paths), so the main `UKNCBTL-VS2015.vcxproj` is not modified and the test DLL does not depend on the emulator exe. `emulator/` is on the include path, so `stdafx.h` is found as usual. The test DLL has its own `stdafx.cpp` that creates the PCH from the shared `stdafx.h`.

### What cannot be reused: `Common.cpp`

`Common.cpp` includes `Main.h` and `Views.h`, and uses `g_hwnd`, `g_hwndConsole` and `MessageBox`. It cannot be linked into the tests. In particular, `ASSERT` in Debug calls `AssertFailedLine`, which opens a message box with Abort/Retry/Ignore and would hang a CI run.

`TestCommon.cpp` provides only the functions of `Common.h` that `emubase` really needs (the linker will list them; certainly `AssertFailedLine`, `DebugLog` and `DebugLogFormat`):

- `AssertFailedLine` reports the failure through `Assert::Fail()` with the file and line. An `ASSERT` hit inside the emulator then fails the current test instead of opening a dialog, so the existing assertions turn into free checks.
- `DebugLog` and `DebugLogFormat` write to `OutputDebugString` or are no-ops.

Known risk: an `ASSERT` can be reached legitimately by a test that feeds invalid input (odd addresses, wrong slot numbers). Such cases need either a precondition check in the test or a decision that the `ASSERT` is correct and the case is a bug.

### Build configurations and toolset

- The solution has `Debug`, `Release` and `Product` configurations (Win32). The test project gets the same three, so the solution builds as before. `Debug` matters most because `ASSERT` is active there; tests should run in `Debug` and `Release`.
- Character set: Unicode, as in the emulator. `Disasm` and the image-attach functions take `TCHAR`/`LPCTSTR`, so tests use `L"..."` strings and `Assert::AreEqual(const wchar_t*, ...)` directly.
- Toolset: the same as the main project (`v120_xp`) when built from Visual Studio 2015; newer Visual Studio versions use their default toolset. CppUnitTest needs the "Unit Test Tools for C++" component of Visual Studio; the AppVeyor image provides it.

### Test conventions

- One `TEST_CLASS` per area, one `TEST_METHOD` per behavior. Method names start with the area prefix (`Disasm_`, `Hint_`, `Processor_`, `Memory_`, `Board_`, `Floppy_`, `Hdd_`, `SoundAY_`), because Test Explorer lists them in one flat list. Table-driven checks are plain loops over an array of structs; on failure the message must include the case (for example the opcode and the expected text), because CppUnitTest has no parameterized tests.
- New files carry the standard LGPL header and follow the repository conventions (UTF-8 with BOM, CRLF, AStyle options from `astyle-cpp-options`).
- No large binaries are committed. Disk images are generated by the test into the temp directory (`GetTempPath`) with the `TempFile` helper, which deletes the file in its destructor, also when the test fails.
- Tests use only the public API of `emubase`. They do not reach into protected members.
- `uint8_t` and `uint16_t` values are compared with `Eq()` from `TestHelpers.h`: `Assert::AreEqual` has no `ToString` for them in Visual Studio 2015.
- A bug found by a test is written as a test that fails now: it is marked `TEST_IGNORE()` (reported as skipped), named `*_KnownBug`, commented, and listed in "Bugs found by the tests". When the bug is fixed, remove the attribute and the suffix.
- **Source of expected values.** Expected values must not be copied from the output of the emulator itself, otherwise the test only freezes the current behavior. Sources, in order of preference: real hardware traces (check `ukncbtl-testbench/realhardware`), the KM1801VM2 documentation, known PDP-11 behavior. KM1801VM2 differs from the standard PDP-11 in a number of places, so the PDP-11 handbook alone is not enough. A test that only pins the current behavior is allowed, but is named and commented as a characterization test.

### Test harness (phase 2)

`tests/TestHelpers.h` and `TestHelpers.cpp` hold the fixture that every CPU test uses:

```cpp
class TestBoard
{
public:
    TestBoard();                       // new CMotherboard, CPU in USER mode, flags and registers zero
    CMotherboard* Board();
    CProcessor* CPU();
    void SetWord(uint16_t address, uint16_t word);  // also SetByte, GetWord, GetByte
    void LoadProgram(uint16_t address, const uint16_t* words, size_t count);  // also sets PC
    void SetRegs(const uint16_t* regs);             // R0..R7
    void SetFlags(uint16_t flags);                  // TF_N, TF_Z, TF_V, TF_C
    uint16_t GetFlags();
    void Run(int instructions = 1);                 // CProcessor::CommandExecution() n times
    bool TakeInterrupt();                           // CProcessor::InterruptProcessing()
};
```

Instruction tests read as data: initial registers and flags, program words, expected registers, flags and memory words. Findings from building it:

- `CProcessor::Init()` builds the instruction table once per process; the harness calls it in a `TEST_MODULE_INITIALIZE`.
- `CMotherboard::Reset()` only starts the PPU. The CPU stays stopped, but `CommandExecution()` does not check the flag, so the tests call it directly and the stop state does not matter. `Execute()` would return at once.
- One `CommandExecution()` fetches and executes one instruction. `BPT`, `IOT`, `EMT`, `TRAP` and `HALT` interrupts are taken inside the same call. Reserved instructions and illegal addressing modes only raise a request; `TakeInterrupt()` takes it.
- The CPU sees RAM through plane 1 (even bytes) and plane 2 (odd bytes), not plane 0, so the harness writes memory through the CPU memory controller and never through `SetRAMWord(plan 0, ...)`.
- Programs use RAM only; the ROM is not loaded.

## Plan

**Phase 0: skeleton.** Add the project and the `TestCommon.cpp`, build it in the solution, and write one smoke test (create `CMotherboard`, `Reset()`, check the initial state of the processors). Wire up AppVeyor. Result: an empty but green pipeline. Status: done. Two smoke tests (now `Board_CreateAndReset` and `Board_RamWordRoundTrip`).

**Phase 1: disassembler.** `DisassembleInstruction` is a pure function over a memory image and gives the best return for the least effort. Cover all instruction groups of KM1801VM2 including the addressing modes, PC-based modes, the `MARK`/`SOB`/branch offsets and unknown opcodes. Add tests for `Disasm_CheckForJump`. `docs/hints-improvements.md` plans a number of fixes in `Disasm_GetHint` and the jump hints; these tests should exist before those changes, so that the fixes are verified and regressions are caught. The hint functions need a processor and a memory controller, so they come with the phase 2 harness. Status: done (`DisasmTests.cpp`): every instruction group, all addressing modes, PC-relative operands, branch offset extremes, `EMT`/`TRAP`, `JSR`/`CALL`, `SOB`, unknown opcodes, and `Disasm_CheckForJump`. The hint functions `Disasm_GetJumpConditionHint` and `Disasm_GetHint` need a processor and a memory controller, so they are tested in `HintTests.cpp` with the phase 2 `TestBoard` harness (phase 0 of `docs/hints-improvements.md`). 20 tests pass: register and memory addressing modes with word and byte operands (including odd addresses, negative indexes, the 16-bit wrap of an index, SP, and PC-relative operands after operands with extra words), two-operand instructions with index words on both sides (`CMP`, `BIT`, `BIC`, `BIS` and their byte forms too), the PC modes, `MUL`/`DIV`/`XOR`/`ASH`/`ASHC`, single-operand and carry instructions, `MTPS`/`MFPS`/`SXT`, the destinations of `CALL` and `JMP`, condition code instructions, the HALT-mode commands (`MFUS`, `MTUS`, `RCPC`, `RCPS`), and the jump hints of every conditional branch against the flag combinations (text and prediction), `SOB`, `JSR`, `RTS`/`RETURN`, `RTI`/`RTT` and the traps. Two ignored `Hint_*_KnownBug` tests describe the hint bugs that are still open (see below); the other five were fixed in Phase 3 of `docs/hints-improvements.md` and their tests pass. A case is data: the registers, the memory words, the PSW, the instruction words and the expected lines; a test stops at its first failing case. The third line of the hint (the operand of a deferred mode, including the `N/A` / `I/O` stop rule, `@X(PC)`, source and destination lines joined and aligned) and `Disasm_GetHint` (the jump flag and the prediction) have tests. Not covered yet: the PPU controller (the address types `ADDRTYPE_NONE` and `ADDRTYPE_DENY` for `N/A`), and everything `docs/hints-improvements.md` adds (the third line, the new hints); those tests come with the features. The view code (`DisasmView.cpp`) is out of scope of the test project.

**Phase 2: CPU and PPU instructions.** The harness above, then instruction groups: data movement (`MOV`, `CLR`, `SWAB`), arithmetic (`ADD`, `SUB`, `INC`, `DEC`, `NEG`, `ADC`, `SBC`, `MUL`, `DIV`, `ASH`, `ASHC`), logic and bit tests, shifts and rotates, conditional branches, `JMP`/`JSR`/`RTS`, `SOB`, `MARK`, traps, `RTI`/`RTT`, the privileged instructions of the HALT mode. Check flags exhaustively for the boundary values (`0`, `1`, `077777`, `0100000`, `0177777`). Status: done for the CPU in USER mode (`ProcessorTests.cpp`, `ProcessorControlTests.cpp`, `ProcessorSystemTests.cpp`): all two-operand and single-operand instructions with boundary flags, byte variants, every addressing mode, all conditional branches against all flag combinations, condition code instructions, `JMP`/`JSR`/`RTS`/`SOB`/`MARK`, traps with `RTI`, `MUL`/`DIV`/`ASH`/`ASHC`, `MFPS`/`MTPS`; and in `ProcessorSystemTests.cpp` the T-bit trace trap (taken after each instruction, the pushed PC and PSW, `EMT` with the T-bit), the difference between `RTI` (traps before the next instruction) and `RTT` (one instruction runs first), `WAIT` (stops the instruction flow, woken by an interrupt, not by a blocked interrupt or by the trace trap) and `RESET` (execution time 105 + 968 ticks from the technical description, channels and serial ports initialized, pending line clock request cancelled). All pass, so no emulator bug was found in this part. Not covered yet: the PPU (same instruction core, different memory map), HALT mode instructions, VIRQ/EVNT interrupts other than the ones above, instruction timing. To verify against hardware before adding tests: word access at an odd address does not raise a bus error in the emulator (`GetWordAddr` and the memory controller align the address silently).

**Phase 3: memory and board.** Address decoding for both memory controllers (CPU and PPU), access to RAM planes and ROM, port address ranges, bus errors on denied addresses, the channels between CPU and PPU, the timer, keyboard events, and the `SaveToImage`/`LoadFromImage` round trip with `UKNCIMAGE_SIZE`. Status: done (`MemoryTests.cpp`, `BoardTests.cpp`) for the CPU memory map in USER and HALT mode, the CPU plane registers, serial and network ports, the PPU memory map with ROM, RAM windows and cartridges, PPU plane registers, keyboard, mouse and the system control register that starts and stops the CPU, bus errors on unknown ports, the CPU-PPU channels with all their interrupt vectors, the timer with prescaler, overflow and interrupt, the 50 Hz event, ROM/RAM loading and the `SaveToImage`/`LoadFromImage` round trip. Not covered: sound and tape ports, the parallel port, floppy and hard drive ports (phase 4), `SystemFrame` (needs the ROM), key matrix scanning, the CPU `Processor timer` bus device that has no matching port.

**Phase 4: drives and sound.** Floppy: attach a generated `.dsk` and `.rtd` image, read-only detection, step and side commands, track read and write with flush. Hard drive: attach a generated image, `IDENTIFY DRIVE`, CHS addressing, sector read and write. `CSoundAY`: register writes, tone and noise periods, envelope, the mixer table. Status: done (`FloppyTests.cpp`, `HardDriveTests.cpp`, `SoundAYTests.cpp`). The floppy tests generate `.dsk` and `.rtd` images in the temp directory (`TempFile` in `TestHelpers`) and read them the way a disk driver does: search sync, then the words of the ID and data records; they check the track format, sector data of both sides and several tracks, drive selection, stepping and the track 0 flag, the index pulse (3125 periodic calls per revolution = 300 rpm), the 256 byte `.rtd` header, short images, read-only files, and writing a sector with the flush into the file (also beyond the end of the file). The hard drive tests use the IDE ports: attach checks, status after the reset, CHS addressing, multi-sector reads across heads and cylinders, inverted and non-inverted images, write, errors, IDENTIFY, SET CONFIG, and the ports through the PPU. The sound tests check the chip properties: tone frequency against the period, 3 dB volume steps, mixing by addition, noise, all the envelope shapes of the datasheet. Not covered: the HD-type (0x54A9) image detection, floppy writes with sync markers and CRC (the emulator uses stub CRC values), sound mixing in the board and the tape.

**Phase 5 (optional): golden tests with the ROM.** Boot the system ROM and run a fixed number of frames, then compare a hash of RAM or of the screen with a stored value. These need ROM files that must not be committed, so they either skip when the file is missing or stay in `ukncbtl-testbench`, where this kind of test already lives. Decide when phases 0 to 4 are done.

Out of scope: the Win32 UI (`*View.cpp`, dialogs), `util/BitmapFile` and `util/WavPcmFile` (can be added later, they are independent of the UI), the Qt and WASM ports.

## CI

`.appveyor.yml` builds `emulator\UKNCBTL-VS2015.sln` on the `Visual Studio 2015` image for Debug, Release and Product (x86). Once the test project is part of the solution, it is built by the existing `build` step. Running the tests needs one more step, not a new job. It is the `test_script` phase of AppVeyor:

```yaml
test_script:
  - if not "%CONFIGURATION%"=="Product" vstest.console.exe /Logger:Appveyor tests\%CONFIGURATION%\UKNCBTL-Tests.dll
```

The `Product` configuration builds a release-like binary and is not tested, only built. Verified on the AppVeyor run: the image has the C++ unit test component, `vstest.console.exe` is in `PATH`, the DLL is in `tests\<Configuration>\`, and the results are reported. A failing test fails the build.

## Bugs found by the tests

Emulator problems noticed while writing tests; the bugs of the instruction hints are in the next section. They are not fixed yet (the fixed ones are removed from the list: `MARK` hint, `SOB` and the read past the instruction in the disassembler); fix them in a later phase and add a test for each fix. A bug that a test can show is written as an ignored test (`TEST_IGNORE()`, named `*_KnownBug`); remove the attribute when the bug is fixed.

- **Odd byte of the channel 1 transmitter status** (`Memory.cpp`, `CFirstMemoryController::GetPortWord`). The case labels are `0176664` and `0177665`, a typo for `0176665`. Reading the byte at 176665 raises a bus error, while the same byte of the other channel status registers (177561, 177565, 176661, 176675) works. Ignored test: `Memory_CpuChannelStatusOddBytes_KnownBug`.
- **Overlapping bus device ranges** (`Board.cpp`). On the CPU bus "Network adapter" (176560-176567) and "Memory access" (176564-176567, comment "Console terminal registers") overlap; on the PPU bus "CPU-PPU channels" and "Programmable port" both claim 177100-177103. The device later in the list wins in the memory map. The console registers are at 177560, so `0176564` in the CPU "Memory access" range is probably a typo, and `0177100, 4` in the PPU "CPU-PPU channels" range looks like a copy of the next device. Ignored test: `Memory_BusDevicesDoNotOverlap_KnownBug`.
- **Write protect flag of the selected drive** (`Floppy.cpp`). `CFloppyController::AttachImage()` and `Reset()` set `FLOPPY_STATUS_WRITEPROTECT` from the current drive (`m_pDrive`), not from the drive that is being attached, and selecting a drive in `SetCommand()` does not update the flag. The status port reports the protection of the drive 0 (or of whatever drive was current when the last image was attached). Ignored test: `Floppy_WriteProtectFollowsTheSelectedDrive_KnownBug`.
- **IDENTIFY DEVICE data polarity** (`Hard.cpp`, `IdentifyDrive`). The buffer is complemented at the end of `IdentifyDrive()`, and `ReadPort()` complements the data once more for a non-inverted image, so for the same disk the host gets the IDENTIFY words complemented depending only on the polarity of the image file, and in the polarity opposite to the sector data of a non-inverted image. Ignored test: `Hdd_IdentifyDoesNotDependOnTheImagePolarity_KnownBug`.
- **Data request after the last written sector** (`Hard.cpp`, `WriteSectorDone`). The "buffer ready" (DRQ) flag is set after every written sector, including the last one, so the drive keeps asking for data when the command is complete. Ignored test: `Hdd_WriteCompleteClearsTheDataRequest_KnownBug`.
- **Failed hard drive attach keeps the slot occupied** (`Board.cpp`, `AttachHardImage`). The `CHardDrive` object is stored in the slot before the image is checked and is kept when the attach fails, so `IsHardImageAttached()` returns true for an empty slot; a drive that was in the slot before is leaked. Ignored test: `Hdd_FailedAttachLeavesTheSlotEmpty_KnownBug`.
- **Constant level of a muted channel** (`SoundAY.cpp`, `Callback`). A channel with the tone and noise disabled must output a constant level for any tone period. The emulator extends the tone counter by `length` units before the loop, but the loop consumes `2 * length * 2` units, so when the counter is small (the reset value of the period is 1) the output toggles and the level is halved; with long periods it drops after the counter expires. The board calls `Callback()` with 2 samples at each tick, and gets half of the level with the default period. Ignored test: `SoundAY_DisabledToneAndNoise_KnownBug`.

### Bugs of the instruction hints

Found while writing `HintTests.cpp`; the analysis and the fixes are in `docs/hints-improvements.md` (the item numbers are from there). All of them are fixed (1.1 to 1.7), so no `*_KnownBug` test is left in `HintTests.cpp`; the former known-bug tests are ordinary tests now. The expected text of each test is what the processor does with the operands (`GetWordAddr`, `GetByteAddr`, `ExecuteMARK`), not the output of the hint code. New hint cases follow the same rule.

## Risks and open questions

- **Expected values for KM1801VM2.** There is no complete reference; hardware traces are needed for the unusual cases (undefined instructions, `MUL`/`DIV` flags, interrupts during `WAIT`).
- **`ASSERT` as a test failure.** May expose existing assertion hits in the emulator; each one has to be triaged as a bug or as an invalid test input.
- **Duplicated `emubase` in other repositories.** `ukncbtl-qt`, `ukncbtl-wasm` and `ukncbtl-testbench` carry their own snapshots. These tests cover the Win32 snapshot only. If the table data (opcode, disassembly, expected state) is kept in a neutral format later, the Qt tests could reuse it. Not planned now.
- **"Processor timer" on the CPU bus.** `Board.cpp` lists the device (177710-177715) for both the CPU and the PPU, but `CFirstMemoryController` has no timer ports, so a CPU access to 177710 raises a bus error. Decide whether the CPU is meant to see the timer: either remove the device from the CPU list or add the ports. Then add a test.
- **Word access at an odd address.** The emulator aligns the address silently instead of raising a bus error (`GetWordAddr` and the memory controllers). Check what the hardware does before adding a test.
