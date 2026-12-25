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
