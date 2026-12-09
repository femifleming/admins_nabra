# admins_nabra

Nabra, up close: the identical instrument (same engine, modules, recipes, help) with a zoom/pan view sized for laptops.
Pan: scroll / swipe / drag bare canvas / arrow keys. Zoom: pinch, cmd-scroll, -/+ buttons or keys. FIT (0) shows everything. Minimap in the top bar.

A VST3/AU instrument recreating the Nabra, the hanging "analog brain" tapestry synth from Peter Blasser's
thesis *Stores at the Mall* (Wesleyan, 2015), with a sewn-on MIDI-to-CV strip.

The 52 boards follow the thesis layout: Slope, Port, Shot, Dust, Stair, Rand, Trand, Swoop, Pulse,
Trang, Noise, Sine, Wave, Pow, Out. Patch cords are alligator cords that can carry an in-line part:
a wire, a resistor (1k/10k/100k), a capacitor or a diode. Open **? HELP** in the plug-in for the full guide.

## Getting it

Downloads for macOS, Windows and Linux are on the [releases page](https://github.com/femifleming/nabruh/releases):
the app, a VST3, and an Audio Unit (macOS) or LV2 (Linux). The macOS build is signed ad hoc, not notarised: clear the
download quarantine (`xattr -dr com.apple.quarantine Nabruh.app`) or right-click and choose Open the first time.

| | put it here |
|---|---|
| macOS | `Nabruh.app` in Applications, `Nabruh.vst3` in `~/Library/Audio/Plug-Ins/VST3`, `Nabruh.component` in `~/Library/Audio/Plug-Ins/Components` |
| Windows | `Nabruh.vst3` in `C:\Program Files\Common Files\VST3`; `Nabruh.exe` runs from anywhere |
| Linux | `Nabruh.vst3` in `~/.vst3`, `Nabruh.lv2` in `~/.lv2`; `Nabruh` runs from anywhere |

## Build

`cmake -B build -G Ninja -DCMAKE_BUILD_TYPE=Release && cmake --build build`
(JUCE 9.0.5 is downloaded unless a checkout sits in `./JUCE`; on a Mac the build installs the plug-ins to
`~/Library/Audio/Plug-Ins`, turn that off with `-DNABRA_COPY_PLUGINS=OFF`). Tests:
`build/NabruhTest_artefacts/Release/NabruhTest <outdir>` renders every recipe to WAV; `NabruhSnapshot <outdir>` renders
the window to PNG.

## Source

```
Source/Specs.cpp    module definitions, jack layout, help text, recipes
Source/Engine.cpp   per-sample DSP for every module (runs at 2x oversampling)
Source/Art.cpp      canvas splatter, photos, copper loops, tapes, cords
Source/Help.cpp     the help book
Resources/          board photos and diagrams extracted from the thesis PDF
```

## Nabra and Nabruh

[nabra](https://github.com/femifleming/nabra) is the main version of this instrument and has since gained its own
zoom, a manual and installers. Nabruh is the earlier zoomable twin, kept as it was.

## Credits and licence

The Nabra is Peter Blasser's instrument; the board photos and diagrams in `Resources/` come from his thesis
*Stores at the Mall* (Wesleyan University, 2015) and remain his. The code is under the AGPL-3.0 (`LICENSE`); it uses
[JUCE](https://juce.com) under the AGPL.
