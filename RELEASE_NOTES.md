# Clipper1 release notes

## v0.1.2

- Link: with Link on, a Threshold or Ceiling change made by host automation could go wrong when the
  host's message thread was late, for example during an offline bounce or at small buffer sizes. The
  other control fell back to its old value (6 dB louder after a 6 dB Threshold change, up to 14 dB
  on a Threshold ramp) and then moved Threshold or Ceiling by itself (a Threshold set to -12 dB
  ended at -18 dB). The two controls now stay together however late the message thread runs.
  Link off is not affected, and turning Link on still never changes the sound. Parameters, ranges
  and defaults are unchanged.
- Checked for this version on macOS (Apple Silicon): CTest 2/2 (clipper1_test 77 checks, 0 failures;
  link_test 2100 randomised host/message-thread interleavings, 0 failures); editor snapshot rendered
  and identical to docs/editor.png; AU and VST3 slices arm64 + x86_64 (lipo); the built VST3 loaded
  in a test host, 26 Link checks passed, including an offline render with the message loop not
  pumped, a ramped Threshold and a 200 ms message-thread stall at 64-sample blocks.
- Windows x64: VST3 built natively with MSVC on windows-2022; CTest 2/2 (clipper1_test and link_test, 0 failures) passed there. Requires the Microsoft Visual C++ x64 Redistributable.

## v0.1.1

- Meters: the Clip meter and the input/output peak meters now show every clip and peak between two
  screen refreshes. Before, a short clip (a snare hit among fast kicks) could be missed by the
  display. Audio is unchanged.
- Link between Threshold and Out Ceiling is now on by default for new instances; saved sessions keep
  their setting.
- Checked before release: CTest 1/1 (clipper1_test, ALL PASSED, 0 failures); editor snapshot rendered
  and identical to the development build's docs/editor.png; AU and VST3 slices arm64 + x86_64.
- Windows x64: VST3 built natively with MSVC on windows-2022; CTest 1/1 (clipper1_test, 0 failures) passed there. Requires the Microsoft Visual C++ x64 Redistributable.

## v0.1.0

Clipper1 is a stereo clipper with a Threshold, an Out Ceiling, an adjustable soft knee and 2x, 4x or
8x oversampling. It is an independent plug-in identity (`com.c0dypeng.clipper1`, `Cdpg` / `Clp1`).

- macOS Universal: AU and VST3, arm64 + x86_64.
- Windows x64: VST3, built natively with MSVC on windows-2022; CTest 1/1 (clipper1_test, 0 failures)
  passed there. Requires the Microsoft Visual C++ x64 Redistributable.
- macOS bundles are ad-hoc signed, not notarized. Windows builds are unsigned.
- Checked before release: CTest 1/1 (clipper1_test: 77 checks, 0 failures); editor snapshot rendered; AU and VST3 slices arm64 + x86_64; ad-hoc signatures, ZIP integrity and SHA-256 verified by the packaging script.

Known limits: the ceiling is a sample-value ceiling at the plug-in's own rate (a final clip enforces
it in every mode); between-sample (true-peak) overs are not controlled. Aliasing is reduced, not
removed. Latency is 0 / 49 / 61 / 65 samples for Off / 2x / 4x / 8x and is reported to the host. After
a change the ceiling follows its smoothed value for about 50 ms, and an oversampling change fades the
sound for about 10 ms.

Each ZIP includes installation instructions, dependency notices and build provenance, with a
SHA-256 checksum companion. No DAW-host test has been run.
