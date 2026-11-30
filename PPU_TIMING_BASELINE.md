# PPU timing baseline

This baseline uses the public-domain NTSC VBL/NMI test ROMs by blargg from the
[`nes-test-roms` collection](https://github.com/christopherpow/nes-test-roms/tree/master/vbl_nmi_timing).
The ROMs print their results on screen and test VBL/NMI behavior to single-PPU-dot
precision. Run them in order because later ROMs rely on earlier behavior.

## First run

The test runner can boot one external timing ROM for 120 frames and save the last
frame as a BMP. For example:

```sh
YANESEMU_PPU_ROM=/path/to/1.frame_basics.nes \
YANESEMU_PPU_FRAME_OUTPUT=/tmp/ppu-frame-basics.bmp \
dotnet run --project tests/YANESEmu.Tests
```

Set `YANESEMU_PPU_FRAME_COUNT` to change the frame count (1–1000). Test ROMs
remain outside the repository.

## Recorded result

| ROM | Coverage | Result |
| --- | --- | --- |
| `1.frame_basics.nes` | VBL flag basics and frame length with rendering enabled and disabled | Ran 3,571,259 CPU cycles and produced 120 frames. The saved frame was uniformly black, with no readable test result. **Inconclusive:** the emulator did not provide a usable visual result, so this run cannot establish the ROM's pass/fail status. |

The existing automated checks pass for basic VBL/NMI assertion and status-read
clearing, and for synthetic sprite rendering and overflow cases. They do not
check timing to an individual PPU dot. The frame-basics ROM should be made
visually readable first; then run the remaining suite in order and record each
screen result. The suite's later ROMs cover VBL edge timing, odd/even frame dot
skipping, VBL clear timing, NMI suppression, NMI disable timing, and NMI entry
timing.

## Existing implementation points to compare

- VBL is raised at scanline 241, dot 2, and cleared at scanline 261, dot 2 in
  [`Ppu.cs`](Ppu.cs).
- A `$2002` read during scanline 241, dots 0–2 clears VBL in
  [`Ppu.cs`](Ppu.cs); verify edge cases against the ROMs before changing it.
- Explicit CPU bus accesses advance three PPU dots, while the remaining
  instruction cycles are advanced at instruction completion in
  [`Emulator.cs`](Emulator.cs) and [`Cpu.cs`](Cpu.cs).
- Background pixels are calculated from nametable and CHR memory when the pixel
  is rendered in [`Ppu.cs`](Ppu.cs). The black captured frame makes this path a
  first investigation target before relying on visual timing-ROM outcomes.
