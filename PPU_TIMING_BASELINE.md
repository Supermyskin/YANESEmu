# PPU timing ROM baseline

This baseline uses the public-domain NTSC VBL/NMI test ROMs by blargg from the
[`nes-test-roms` collection](https://github.com/christopherpow/nes-test-roms/tree/master/vbl_nmi_timing).
The ROMs print their results on screen and test VBL/NMI behavior to single-PPU-dot
precision. Run them in order because later ROMs rely on earlier behavior.

## Run

The test runner can boot one external timing ROM for 120 frames and save the last
frame as a BMP. For example:

```sh
YANESEMU_PPU_ROM=/path/to/1.frame_basics.nes \
YANESEMU_PPU_FRAME_OUTPUT=/tmp/ppu-frame-basics.bmp \
dotnet run --project tests/YANESEmu.Tests
```

Set `YANESEMU_PPU_FRAME_COUNT` to change the frame count (1–1000). Test ROMs
remain outside the repository.

## Current results

Recorded with the dot-timed background pipeline and sprite evaluation enabled.
Each ROM ran 120 frames; each run completed the regular core checks successfully.
The results below are observations from this build, not a passing timing baseline.
Since the suite expects tests to pass in order, results after an earlier failure
are not conclusive in isolation.

| ROM | Observed screen result | Notes |
| --- | --- | --- |
| `1.frame_basics.nes` | Uniform gray; no readable result | Inconclusive. |
| `2.vbl_timing.nes` | `FAILED #4` | The ROM says the flag read 2 PPU clocks before VBL should be clear. |
| `3.even_odd_frames.nes` | `FAILED #2` | The ROM says the all-rendering-disabled pattern should not skip a clock. Earlier ROM 2 failed, so this result needs a clean prerequisite run. |
| `4.vbl_clear_timing.nes` | Uniform gray; no readable result | Inconclusive. |
| `5.nmi_suppression.nes` | `FAILED #5` | The ROM says a status read 2 PPU clocks before VBL should not suppress NMI. Earlier prerequisites failed. |
| `6.nmi_disable.nes` | `FAILED #7` | The ROM says disabling NMI 2 PPU clocks after VBL should still allow NMI. Earlier prerequisites failed. |
| `7.nmi_timing.nes` | `FAILED #3` | The ROM says NMI occurred 2 PPU clocks too early. Earlier prerequisites failed. |

The automated checks cover basic VBL/NMI assertion and status-read clearing,
sprite rendering and overflow cases. They pass, but do not validate VBL/NMI
timing to an individual PPU dot. The external timing suite currently exposes
remaining timing work.

## Implementation points

- VBL is raised at scanline 241, dot 2, and cleared at scanline 261, dot 3 in
  [`Ppu.cs`](Ppu.cs).
- A `$2002` read during scanline 241, dots 0–1 suppresses that frame's VBL set.
- CPU bus accesses advance the PPU by three dots. NMI output is sampled after
  bus accesses and instruction-cycle catch-up in [`Emulator.cs`](Emulator.cs)
  and [`Cpu.cs`](Cpu.cs).
- Background tile fetches and scroll updates run at PPU dot phases. Secondary
  OAM clearing, sprite evaluation, and the diagonal overflow scan also advance
  during their PPU dot windows.
