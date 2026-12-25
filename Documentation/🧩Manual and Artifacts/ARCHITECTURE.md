# Architecture — EDITORS.Speaker.Like.audio

← [Wiki home](../README.md)

Plain web files with no build step. `index.html` loads the shared classic scripts, then one ES module.

## Modules

| Module | Role |
|---|---|
| `js/main.js` | wiring, templates, save, open, copy preset |
| `js/model/speaker.js` | model, formulas, templates, preset |
| `js/model/speakerIfc.js` | speaker to IFC and back |
| `js/ui/baffleCanvas.js` | the baffle drawing and drag |
| `js/ui/datasheetPanel.js` | right-hand panel |
| `js/ui/visualizer.js` | bands and polar plots |

## Flow

A template or a file makes the speaker object. The canvas, panel and plots redraw from it. Save and Copy Preset read it.

## Tests

`npm test` runs node's test runner. 17 tests in `tests/`: formulas, placement and IFC round trip.
