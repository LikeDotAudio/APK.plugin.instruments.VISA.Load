# Manual: Load instruments

← [Manual and Artifacts](INDEX.md) · [Repo README](../../README.md)

## Purpose

This repository describes 4 electronic DC loads for the APK.audio bench. It holds their panel, their records and their command specifications.

## Before you start

- You need a running APK.audio system with the VISA plugin.
- The electronic load must be reachable over LAN, GPIB, USB or serial.
- Command tables in this family: 6060B.

## Install and start

The family is data. You do not start it on its own.

1. Clone the parent repository with its submodules.
2. Keep this folder at `INSTRUMENT.Load/` below the parent.
3. Start the APK.audio stacks that copy the instrument library.
4. Open the OS in a browser.

The node image and the OS API image hold a copy of the library. A change shows only after you build those images again.

## Operate

1. Find the load in the OS Instruments tab.

> **CAUTION:** Check the voltage and current limits of your source and of the load.

2. Open the touch panel.
3. Open LOAD SETTINGS and select CC, CR or CV mode.
4. Set the current, resistance or voltage.
5. Return to the first tab.

> **WARNING:** The load input can draw high current and become hot.

6. Switch LOAD INPUT on.
7. Read volts, amps and watts on the three meters.
8. Switch LOAD INPUT off when the test ends.

## Screen description

The tabs are LOAD INSTRUMENT, LOAD SETTINGS, PULSE and SETUP. The first tab has three needle meters and trend charts.

![The 6060B panel template, drawn by the Touch Panel runner from its BIM part. The picture has no connected unit.](../%F0%9F%93%B8Shots/panel-6060B.png)

*The 6060B panel template, drawn by the Touch Panel runner from its BIM part. The picture has no connected unit.*

![Also a template with no unit: the LOAD SETTINGS tab of the 6060B panel.](../%F0%9F%93%B8Shots/panel-6060B-settings.png)

*Also a template with no unit: the LOAD SETTINGS tab of the 6060B panel.*

The red NO BUS mark and the TEMPLATE mark show that the page sends nothing.

## Troubleshooting

| Problem | Cause | Action |
|---|---|---|
| `MODE CURR` returns -113 | The mode is a header on this instrument, not a parameter | Use `MODE:CURR`, as the table does |
| A chained measure query fails | Each query after `;` must start at the root | Use `Measure_All` |
| A protection stops the input | A limit tripped | Remove the cause, then send `Clear_Protection` |
| The panel does not appear | The node holds an older copy of the library | Build the node image again |
| A new panel edit disappears | The panels are generated from the BIM library | Edit the BIM part, then run the panel generator |

## Limits

- Only the 6060B has a `.komand` table. The other three models borrow it.
- The 6060B is a single load, so channel commands have no effect beyond channel 1.
- The library retires commands that the manual does not show. It does not delete them from the history.
