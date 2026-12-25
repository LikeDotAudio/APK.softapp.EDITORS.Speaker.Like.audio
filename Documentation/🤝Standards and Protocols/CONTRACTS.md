# Contracts — EDITORS.Speaker.Like.audio

← [Wiki home](../README.md)

Each row names the code that keeps the contract. Line numbers are correct for the commit that wrote this page.

## Speaker file

`{id, name, maker, kind, cabinet: {w, h, d, wallThickness, type, volumeLitres, baffleColor}, drivers: [{id, role, name, x, y, diameter, mouthWidth?, mouthHeight?, fLow, fHigh, sensitivity, watts, impedance}], crossovers: [{f, slope, type}], specs, directivity}` ([`js/model/speaker.js:149`](../../js/model/speaker.js#L149), [`js/model/speaker.js:341`](../../js/model/speaker.js#L341)). Units are mm; `x` is from the centre line and `y` from the bottom.

## Acoustic preset

`exportToAcousticPreset(speaker)` gives `{label, maker, model, driver, litres, pattern, hCov, vCov, sensitivity, watts, maxSpl, fLow, fHigh, omniBelow, fCross, lowpass, color, geometry}`; geometry is in metres ([`js/model/speaker.js:101`](../../js/model/speaker.js#L101)).

## Exported functions

`computeVolumeLitres`, `computeBaffleStepHz`, `computeMaxSpl`, `validateDriverPlacement`, `createDefaultSpeaker` and `DRIVER_ROLES` ([`js/model/speaker.js:22`](../../js/model/speaker.js#L22)).

## IFC twin

`IfcAudioVisualApplianceType` SPEAKER with `APK_LoudspeakerType` and `APK_SpeakerBuild`; any IFC with a loudspeaker type also opens ([`js/model/speakerIfc.js:74`](../../js/model/speakerIfc.js#L74), [`js/model/speakerIfc.js:210`](../../js/model/speakerIfc.js#L210)).

## CAD block bridge

This app does not connect to the CAD. It reads and writes files and the clipboard only.

## Problem reports on the bus

A problem card also publishes a retained record on `APK.audio/System/Problems/{source}/{key}` and a log line on `APK.audio/System/Log/{source}/{level}` ([`vendor/apk-softapp/apk-softapp.js:1153`](../../vendor/apk-softapp/apk-softapp.js#L1153)). Without a broker the app sends nothing.

## Loaded scripts and shared contracts

| File | Origin |
|---|---|
| `/FrontEnd/shared/apk-bus.js` | the site root; not part of this repository |
| `vendor/apk-contracts/` | generated from the APK.audio `contracts/` tree |
| `vendor/apk-softapp/` | generated from `shared/apk-softapp/` ([`vendor/apk-softapp/apk-softapp.js:3`](../../vendor/apk-softapp/apk-softapp.js#L3)) |

## The app description

`APKSoftapp.describe()` declares the inputs, outputs and controls, and the **?** panel shows them ([`js/main.js:16`](../../js/main.js#L16)). The package script `npm test` runs the node test files.

## OS registration

`display.json` gives the name, icon and menu group to the OS ([`display.json:2`](../../display.json#L2)).

## External standards

| Standard | Use here |
|---|---|
| ISO 16739-1:2024 (IFC4X3_ADD2) | the `.ifc` twin of the saved model |
| Linkwitz-Riley and Butterworth crossovers | datasheet words |

## Other contracts

| Item | Contract | Kept by |
|---|---|---|
| Save File | `<name>.speaker.json` and `<name>.speaker.ifc` | [`js/main.js:112`](../../js/main.js#L112) |
| template keys | `nearfield2way`, `midfield3way`, `coaxial12`, `mainHorn`, `subwoofer15` | [`js/model/speaker.js:149`](../../js/model/speaker.js#L149) |
| import rule | a file must have `cabinet` and `drivers` | [`js/model/speaker.js:341`](../../js/model/speaker.js#L341) |
| clipboard | Copy Preset writes the preset JSON; on refusal it goes to the console | [`js/main.js:169`](../../js/main.js#L169) |
| exports | `speakerStem`, `speakerTypeOf`, `speakerToIfc` | [`js/model/speakerIfc.js:48`](../../js/model/speakerIfc.js#L48) |

## Audit coverage

Line-by-line audit of the source. Files under `vendor/` and `Documentation/` are not included.

Read: display.json, js/main.js, js/model/speaker.js, js/model/speakerIfc.js lines 1-106, scripts/vendor-ifc.mjs.

Not read: the rest of js/model/speakerIfc.js, js/ui/*.js, index.html, css/app.css, package.json, tests/*, README.md.

Rows above that concern the files that were not read were not re-checked.
