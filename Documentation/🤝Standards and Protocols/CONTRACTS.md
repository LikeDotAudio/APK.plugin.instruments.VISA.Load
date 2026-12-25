# Contracts: INSTRUMENT.Load

← [Repo README](../../README.md)

Paths that start with `_komand/` or name another stack are in the parent repository or in the APK.audio tree. Line numbers are as of this page.

## `thing.json` (authored)

| Field | Value here |
|---|---|
| `family` | `Load` |
| `folder` | `INSTRUMENT.Load` |
| `roles` | inputs, metering |
| `about` | Electronic DC loads: they sink a supply and meter it. |

Read by `_komand/family_sdk_docs.py` (`_komand/family_sdk_docs.py:391`) and by WEB.OsApi at `/api/instrument/families`.

## Family entry in the parent `manifest.json`

- `tab` = `7_Load`. The leading digit fixes the port lane (`_komand/generate_device_apis.py:159`).
- `bim.models`: 7 keys that map a model name to a BIM part.
- `groups[]`: `0_Bank_All` (station `Load_Bank`, id `50.100.7.9`, over `devices` by `type`).

## `<Model>.gui` (model record)

Schema: `_komand/schemas/gui.schema.json`. Required: `model`, `manufacturer`, `type`, `notes`. Keys used in this family: `model`, `manufacturer`, `type`, `notes`, `vocabulary`.
`manufacturer`, `type` and `notes` must agree with `_komand/knownDevices.json` (`_komand/generate_device_apis.py:75`).

## `<Model>.komand` (command table)

Schema: `_komand/schemas/komand.schema.json` and `command.schema.json`. Top level: `model`, `family`, `set`, `do`, `rig`, `nab`.
Each command: `scpi`, `description`; optional `scpiFast`, `arg`, `args`, `returns`, `group`, `subsystem`, `notes`, `unverified`, `alias_of`, `retired`, `retired_because`, `model_only`, `utopia`.
The AUDIO.komand agent loads the file (`AUDIO.komand/src/repository.rs:121`).

| Table | set | do | rig | nab | unverified | retired |
|---|---:|---:|---:|---:|---:|---:|
| 6060B | 55 | 40 | 1 | 50 | 104 | 1 |

## `<Model>.api.json` (generated)

Top level: `api_version`, `model`, `family`, `manufacturer`, `notes`, `inherited_from`, `service`, `transport`, `verb_mapping`, `summary`, `endpoints`. Do not edit it.

| Model | Port | Commands from | get | set | nab | rig | do |
|---|---:|---|---:|---:|---:|---:|---:|
| 6060B | 15700 | own table | 47 | 55 | 49 | 1 | 40 |
| 6063B | 15701 | `6060B` | 47 | 55 | 49 | 1 | 40 |
| EL30000 | 15702 | `6060B` | 47 | 55 | 49 | 1 | 40 |
| N3300A | 15703 | `6060B` | 47 | 55 | 49 | 1 | 40 |

The port is `15000 + 7 * 100 + model index` (`_komand/generate_device_apis.py:115`). It is an address in the specification. No per-model process listens on it.

### HTTP (served by WEB.OsApi)

- `GET /api/instrument/api?model=<Model>&family=Load`: the whole command surface.
- `GET /api/instrument/Load/<Model>`, `…/<verb>/<command>`, `…/health`: descriptions only.
- `GET /api/instrument/status?protocol=visa&resource=…`: one discovered box and its write topic.
- `POST /api/instrument/send`: one SCPI command; the reply returns in the response.
- Each `api.json` also names `/ws/instrument/Load/<Model>` and `/run/apk/instruments/Load.<Model>.sock` (`_komand/generate_device_apis.py:195`).

### Instrument transport (outbound)

VISA resource templates for LAN, raw socket, HiSLIP, GPIB, USB and serial. Socket ports: raw SCPI 5025, HiSLIP 4880, VXI-11 111, telnet 5024 (`_komand/generate_device_apis.py:138`).

## Bus (MQTT)

| Topic | Direction | Retained | Payload |
|---|---|---|---|
| `APK.audio/Gui/Komands/Load/<Command>` | in | no | `{"command": …}` or a control value |
| `<control>/config` | in | as the panel sends it | `komand_handler`: `enable`, `komand_type`, `command`, `model`, `input_name`, `target` |
| `APK.audio/System/Protocols/visa/Device/Load/<Model>/<Dev>/Write` | out to the box | no | SCPI text |
| `…/<Dev>/Reading/<command>` | out | yes | the split reply |
| `APK.audio/System/Gui/Panels/<device>` | out | yes | the stamped panel |

KOMAND never acts on a retained publish (`AUDIO.komand/src/mqtt.rs:10`). The device root is defined at `PLUGIN.VISA/SRC/src/bus_topics.rs:28`. Panels are published at `ORCHESTRATOR.hunter.VISA/src/instruments/present.rs:183`.

## Panel files (`gui/`)

Files: `Load.cad.json`, `Load.dxf`, `Load.json`, `Load.probe.json`, `Load_N.json`.

- `Load.json`: an OCA-style tree (`OcaBin`, `OcaBlock`, fields). The orchestrator stamps it once per device.
- `Load_N.json`: the block that repeats for a bank (`instruments/repeat.rs:20`).
- `.cad.json`, `.probe.json`, `.dxf`: the drawing, its probe points and the DXF export.
- Commands that the panel files name: `Get_Curr`, `Get_Mode`, `Get_Res`, `Get_Tran_Freq`, `Get_Volt`, `Measure_All`, `Read_IDN`, `Reset_Device`, `Set_Current_Level`, `Set_Current_Slew`, `Set_Inp`, `Set_Mode`, `Set_Resistance_Level`, `Set_Tran_Stat`, `Set_Transient_Duty`, `Set_Transient_Freq`, `Set_Transient_Level_A`, `Set_Transient_Level_B`, `Set_Transient_Mode`, `Set_Voltage_Level`.

The panels and tables come from the BIM part (ROAD-3565). `generate_panels.py --check` in DATABASE.server.BIM compares them.

## Checks

- `python3 _komand/generate_device_apis.py --check`
- `python3 _komand/family_sdk_docs.py --check Load`
- `_komand/check.sh` runs all checks of the library.

## External standards

- SCPI-99: header paths, short forms and the `;` path rule (`_komand/scpi_paths.py`).
- IEEE 488.2: common commands such as `*IDN?`; `*IDN?` goes last in a stacked message.
- VISA resource strings for LAN, GPIB, USB and serial.
