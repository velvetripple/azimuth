# Azimuth

**A joystick spatialiser after the Azimuth Co-ordinator, the quad panner Abbey Road engineer Bernard Speight built for Pink Floyd.**
AU · VST3 · Standalone, for macOS and Windows. By Vrish / Velvet Ripple.

![Azimuth](docs/azimuth.png)

In 1967 Pink Floyd played *Games for May* at the Queen Elizabeth Hall with speakers at the back of the room as well as the front. Rick Wright moved the sound between them with a joystick on a box built at EMI by Bernard Speight. Behind the joystick were four rotary rheostats, one per bank of speakers. With the stick centred, every speaker played equally. That box, the Azimuth Co-ordinator, was the first quadraphonic panner. The 1969 version is now in the V&A in London.

Nobody had made a plugin of it, so this is one. You fly sound round a concert hall with a stick. On headphones the four stacks are placed round your head (binaural), so the hall surrounds you on an ordinary stereo track. On a quad bus they are four real speakers.

## Install

Download the latest version from the [Releases page](../../releases/latest).

- **Mac:** unzip `Azimuth-macOS-AU.zip` into `~/Library/Audio/Plug-Ins/Components` (and/or the VST3 zip into `~/Library/Audio/Plug-Ins/VST3`). The builds aren't notarized, so clear the download flag once in Terminal:
  `xattr -dr com.apple.quarantine ~/Library/Audio/Plug-Ins/Components/Azimuth.component`
- **Windows:** unzip `Azimuth-Windows-VST3.zip` and copy `Azimuth.vst3` into `C:\Program Files\Common Files\VST3`.

In Logic: **Audio FX > Audio Units > Velvet Ripple > Azimuth**.

## What it does

- **The hall pad.** Drag a stick and the sound goes where you put it. The four corner stacks light up with what they are playing, rings ripple out from the sound, and a trail shows where it has been.
- **Two sticks.** *Linked*: your stereo track rides stick A, with left and right spread either side of it. *Twin*: left rides A and right rides B, as on the original, which also had two joysticks.
- **Three ways to move.** *Hand*: where you put it. *Orbit*: circle, figure 8, spiral, pendulum or drift round the cross you place, free-running or locked to the song in bars. *Loop*: press **REC**, draw a path on the hall, and it loops. With **SYNC** on, the loop is rounded to whole bars and follows the song position.
- **The law.** *1969* rebuilds the original's wiring: two wirewound pan-pots per stick, one per axis, with the lever stopping at an octagonal gate. The image leans rather than jumps, and the far stacks never go fully silent. *Focus* is a tight, modern constant-power pan that reaches the corners. You can blend between the two.
- **Comet.** Up to six echoes, each panned to where the sound was when it left. A moving sound leaves a trail of itself round the room, like the Binson echoes chasing round the hall on a Floyd night.
- **The room.** An eight-line hall reverb fed by the four stacks. *Width* sets where the virtual stacks stand around you.
- **Out.** Headphones (binaural), two speakers (the rear pair folded in later, darker and quieter), or a quad bus.

## The interface

Azimuth is drawn as a piece of hardware. The hall is a printed chart on warm paper behind glass, lit from behind like a VU meter: the stacks glow with what they play, the sticks are glossy ball-tops casting shadows on the chart, and the four stack meters are needle meters under one glass. Bakelite knobs with brass caps, latching keys and jewel lamps do the rest. It is all drawn in code, with no bitmaps.

## How it works

| Part | What it is |
|---|---|
| Pan law, 1969 | Each stick turns two wirewound rheostats wired as pan-pots, one for left/right and one for front/back. A speaker feed sees the track between the wiper and its end in series with the amplifier input, so gain = Z/(Z+R) with R linear in stick angle. Left/right and front/back multiply. The lever stops at an octagonal gate (\|x\| + \|y\| ≤ √2), so a corner push lands on the diagonal flat. With the track at 3× the load, full throw leaves the far side 12 dB down. A corner push gives the near stack 0 dB, its two neighbours -7.9 dB and the opposite stack -15.7 dB. Power is then normalised. |
| Pan law, Focus | The product of two constant-power pans (left/right × front/back). It plays one stack at a corner and never more than two along an edge. |
| Headphones | A structural head model (Brown & Duda, IEEE 1998) applied to four virtual stacks at ±45° and ±135°. A spherical head gives each ear its own delay (Woodworth) and its own head-shadow shelf, the shelf's phase pushes the low-frequency ITD up to Kuhn's 3a/c·sinθ as a real sphere does, five pinna echoes supply front/back notches, and a shelf darkens anything behind. It uses no measured HRTF data, so there is nothing to license. |
| Hall | 8-line feedback delay network with Householder feedback and damping, 0.6–4.6 s. |
| Comet | Six taps on a delay line per channel. Each tap is panned from a history of the source's position, so an echo stays where the sound was when it set off. |
| Motion | Control rate is every 32 samples, with gains interpolated per sample. Orbits and synced loops read the host's song position. Loops are stored in the session. |

Checked by the test suite:
- The centre is equal (0.5 per stack) under both laws, and power stays constant across the pad to within 10⁻⁴.
- The octagonal gate stops a corner push at (±0.707, ±0.707). Full throw leaves the far side 12.0 dB down, and no stack ever goes silent.
- The ITD at 45° is 0.57 ms (sphere theory: 0.54 ms). The ILD is 16.7 dB at 4–10 kHz and 0.5 dB below 400 Hz.
- Rear stacks are 2.6 dB darker above 3 kHz.
- Headphone level matches speaker level to within about 1 dB.
- The hall T60 is 3.9 s at full size.
- A synced orbit lands on the beat.
- The engine stays stable with random settings at 44.1 to 192 kHz and odd block sizes.

pluginval passes at strictness 10. CPU use is about 1.5% of one core.

## Sources and what 1.2 corrected

Version 1.2 was checked against the V&A's catalogue record for the surviving unit (object S.294-1980, made by Bernard Speight at Abbey Road, introduced at the Royal Festival Hall in April 1969) and the published histories.

| What the sources say | 1.1 | 1.2 |
|---|---|---|
| Four large rheostats, converted from 270° to 90° of travel, worked by **two** joysticks | One rheostat per speaker, on a curved taper | Two rheostats per stick, one per axis, wired as pan-pots with a linear wirewound track |
| Each lever comes up through an **octagonal hole** in the top plate | The stick reached the corners | The lever stops at an octagonal gate, drawn on the chart. The Focus law still reaches the corners |
| A rheostat pan-pot has no off position | The far corner went silent | The far side always leaks, 12 dB down at full throw |
| Equal output from every speaker with the stick centred; four speaker banks, one per corner | Yes | Yes |

**What is still my judgement:**
- **Resistor values.** Nobody published them, and they set how far the far side drops. Azimuth uses a track of 3× the load.
- **The eight buttons and two knobs.** The surviving unit has eight push buttons in the middle of the top panel and two bakelite knobs on the front. Their function isn't documented, so Azimuth doesn't guess at them.
- **Speaker count.** Some accounts say up to six speakers; the V&A says four banks, one per corner. Azimuth follows the V&A.
- **Power normalisation.** A passive network would get about 2 dB louder at the edges. Azimuth holds the level constant instead.
- **The extras.** The comet echoes, the hall and the headphone renderer are additions, not part of the original.

## Credits

- The Azimuth Co-ordinator was designed and built by Bernard Speight at EMI Studios for Pink Floyd. This project has no connection to EMI, Abbey Road, the V&A or Pink Floyd. Their names appear only to tell the history.
- The head model follows C. P. Brown & R. O. Duda, *A structural model for binaural sound synthesis* (1998).
- Built with JUCE. Typefaces: Gloock, Boldonse, Instrument Sans and Geist Mono (SIL OFL 1.1).
- © 2026 Vrishabh Gupta / Velvet Ripple. All rights reserved; see [Licence](#licence).

## Licence

Azimuth is free to use. It is not open source, and its source code is not published. Under the [Velvet Ripple Software Licence](LICENSE) you may:
- use it on any number of your computers, for any music, including paid and commercial work (what you make with it is yours)

You may not modify it, reverse-engineer it, reuse any part of it, redistribute it, sell it, rebrand it or present it as your own. Ask for written permission if you want to do any of those.

JUCE is used under a JUCE licence. The typefaces stay under the SIL Open Font License.

