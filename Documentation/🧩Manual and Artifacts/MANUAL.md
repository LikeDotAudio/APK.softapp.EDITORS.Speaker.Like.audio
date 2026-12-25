# Speaker CAD Builder — user manual

← [Wiki home](../README.md)

This manual is in ASD-STE100 Simplified Technical English.

## Purpose

Use this app to design a loudspeaker: the cabinet, the drivers on the front baffle, the crossover bands and the datasheet. It makes a preset for Acoustic.Like.audio.

## Before you start

- Use a current web browser.
- Serve the files from a web server. The browser does not load the modules from a `file:` address.

## Start the app

1. In the APK.audio OS, open the **Design** group.
2. Select **Speaker CAD Builder**.

As an alternative, open `index.html` through your web server. The app then runs standalone.

This app does not connect to the CAD. **Save File** writes files to your computer.

## The screen

![Speaker CAD Builder](../%F0%9F%93%B8Shots/speaker.png)

*Screenshot of `index.html` served standalone: no CAD and no message broker. The speaker is the built-in Reference 82 Nearfield template.*

| Area | Contents |
|---|---|
| Top bar | Template list, Save File, Open File, Copy Preset |
| Stage | Front baffle with drivers and dimensions in mm |
| Right panel | Cabinet, Components and Datasheet tabs |
| Bottom | Frequency bands with crossovers, and horizontal and vertical coverage |

## Operate the app

### Start

1. Select a template. It replaces the current speaker.

### Set the cabinet

1. Open the **Cabinet** tab.
2. Type width, height, depth and wall thickness in mm.
3. Read the net volume and the baffle step frequency.

### Place drivers

1. Drag a driver on the baffle. It snaps to the centre line within 5 mm.
2. Open the **Components** tab to add, remove or edit a driver.

### Save and share

1. Fill in the **Datasheet** tab.
2. Select **Save File** to write the `.speaker.json` and `.speaker.ifc` files.
3. Select **Copy Preset**, then paste it into Acoustic.Like.audio.

## Troubleshooting

| Problem | Cause | Action |
|---|---|---|
| The clipboard is refused | The browser allows a write only directly after a click | Select **Copy Preset** again. |
| A card reports a driver outside the baffle or an overlap | The driver does not fit | Move the driver or change the cabinet. |
| A file does not open | It has no `cabinet` and `drivers`, and no loudspeaker type | Open a file that this app saved. |

## Limits

- The volume ignores the drivers, ports and bracing.
- The baffle step is an estimate: 115 divided by the width in metres.
- The maximum level is a calculation from sensitivity and power, not a measurement.
- The templates are examples, not products.
