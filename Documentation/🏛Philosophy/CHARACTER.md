# Character — EDITORS.Speaker.Like.audio

← [Wiki home](../README.md)

A loudspeaker drawing board. It speaks in litres, millimetres and degrees of coverage.

## What it cares about

- Drivers that physically fit.
- A preset that the acoustic simulator can use at once.
- A file that depends only on the speaker.

## Its voice

- "Interoperable with Acoustic.Like.audio (devices.js & transducer.js)." ([`js/model/speaker.js:9`](../../js/model/speaker.js#L9))
- "Compute approximate baffle-step transition frequency (Hz) where radiation transitions from 4pi to 2pi." ([`js/model/speaker.js:31`](../../js/model/speaker.js#L31))
- "4% grace margin for flush bevels" ([`js/model/speaker.js:84`](../../js/model/speaker.js#L84))
- "fixed: the file is a function of the speaker, never of the clock" ([`js/model/speakerIfc.js:28`](../../js/model/speakerIfc.js#L28))

## Odd choices and scars

- This app has no CAD bridge: it was split from the root repository with its history on 2026-11-05 (ROAD-3536).
- The overlap test allows a 4 percent margin for flush bevels ([`js/model/speaker.js:84`](../../js/model/speaker.js#L84)).
- The twin and the native file have the double suffix `.speaker.json` and `.speaker.ifc` ([`js/main.js:113`](../../js/main.js#L113)).
