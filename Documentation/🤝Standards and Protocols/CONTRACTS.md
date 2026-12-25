# Contracts: INSTRUMENT.Load

Every entry, one by one: [Command tables](COMMAND-TABLES.md).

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
- `Load_N.json`: the block that repeats for a bank (`ORCHESTRATOR.hunter.VISA/src/instruments/repeat.rs:34`).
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

## Model folders

A model is a folder that holds `<Model>.gui`. This family has 4. Every folder has `<Model>.gui` and `<Model>.api.json`; the table lists the other files.

| Model | Other files |
|---|---|
| `6060B` | `6060B.komand`, `6060B.scpi.json`, `SOURCES.md`, `commands_tree.md` |

`<Model>.scpi.json` is the SCPI tree of the model (`_komand/schemas/scpi.schema.json`, checked by `_komand/scpi_paths.py`). Keys used here: `manual`, `model`, `optional`, `roots`, `unresolved`.

## Argument and reply vocabulary of the command tables

- `arg` / `args` keys: `kind`, `limits`, `min`, `unit`, `values`.
- argument `kind` values: `bool`, `enum`, `integer`, `numeric`, `unknown`.
- `returns` keys: `count`, `fields`, `separator`, `type`, `unit`; `returns.type` values: `AARD`, `BOOL`, `CRD`, `ERROR`, `NR1`, `NR3`.
- `utopia` marks (the `UTOPIA` stacked read, `_komand/generate_device_apis.py:450`): none.

## Panel field contract

Keys and values that the files in `gui/` carry, with the line of the first use in that file. The reader column names one place in the code that uses the key.

### `gui/Load.cad.json` (238 lines)

- Widget `type`: `OcaBin` :3, `OcaTable` :12.
- Bus topics: `APK.audio/Gui/CaptureDrawing/Load/groups` :100 (and 4 more under `APK.audio/Gui/CaptureDrawing/Load/`); `APK.audio/System/CapturePoints/Load/<serial>/<terminal>` :86 (and 3 more under `APK.audio/System/CapturePoints/Load/`).

### `gui/Load.json` (2100 lines)

- Widget `type`: `OcaBin` :3, `OcaBlock` :15, `OcaSeparator` :2023, `_GuiAcquireLoop` :451, `_GuiActuator` :400, `_GuiButtonToggle` :573, `_GuiButtonToggler` :573, `_GuiFaderHorizontal` :812, `_GuiKnob` :826, `_GuiTrendChart` :315, `_Horizontal_with_dial_Value` :772, `_NeedleVUMeter` :98, `_TextInput` :2078, `_TrapezoidButton` :29, `_Value` :510.
- `komand_type`: `do` :121, `nab` :71, `set` :72.
- `sub_path`: `Load` :2.
- `command`: `Get_Curr` :855, `Get_Mode` :702, `Get_Res` :1094, `Get_Tran_Freq` :1816, `Get_Volt` :1247, `Measure_All` :77, `Read_IDN` :2035, `Reset_Device` :1980, `Set_Current_Level` :850, `Set_Current_Slew` :936, `Set_Inp` :74, `Set_Mode` :698, `Set_Resistance_Level` :1089, `Set_Tran_Stat` :1390, `Set_Transient_Duty` :1897, `Set_Transient_Freq` :1811, `Set_Transient_Level_A` :1623, `Set_Transient_Level_B` :1709, `Set_Transient_Mode` :1522, `Set_Voltage_Level` :1242.
- `readback`: `Measure_All` :77.
- `input_name`: `state` :75, `value` :59.
- `converter`: `bool_to_int` :76.
- Listen names: `Get_Curr` :855, `Get_Curr_Slew` :941, `Get_Curr_Tlev` :1714, `Get_Inp_Stat` :79, `Get_Mode` :702, `Get_Res` :1094, `Get_Tran_Dcyc` :1902, `Get_Tran_Freq` :1816, `Get_Tran_Mode` :1526, `Get_Tran_Stat` :1394, `Get_Volt` :1247, `Measure_All/current` :229, `Measure_All/mode` :540, `Measure_All/power` :296, `Measure_All/voltage` :162.

### `gui/Load.probe.json` (145 lines)

- Widget `type`: `OcaBin` :3, `OcaBlock` :12, `OcaTable` :36, `_GuiSweepStatus` :22.
- HTTP endpoints: `/api/discovery/sweep` :27, `/api/poke` :62.
- Bus topics: `APK.audio/Gui/CapturePoints/Load` :40; `APK.audio/System/CapturePoints/Load/<serial>/<terminal>` :84 (and 3 more under `APK.audio/System/CapturePoints/Load/`); `APK.audio/System/CapturePoints/Poke` :63; `APK.audio/System/CapturePoints/Sweep` :26.

### `gui/Load_N.json` (373 lines)

- Widget `type`: `OcaBin` :3, `OcaBlock` :15, `_GuiActuator` :86, `_GuiBankBars` :309, `_GuiButtonToggle` :29, `_GuiLinkGang` :297, `_Value` :137.
- `komand_type`: `nab` :127.
- `sub_path`: `Load` :2.
- `command`: `Measure_All` :130.
- Listen names: `Measure_All/current` :202, `Measure_All/power` :236, `Measure_All/voltage` :168.
- Placeholders: `${model}` :17, `${resource}` :17.
- Bus topics: `APK.audio/System/Protocols/visa/Device/Load/+/+/Reading/Measure_All/current` :336 (and 2 more under `APK.audio/System/Protocols/visa/`).

| Key | First use | A reader |
|---|---|---|
| `command` | `gui/Load.json:74` | `AUDIO.komand/src/models.rs:31` |
| `converter` | `gui/Load.json:76` | `AUDIO.komand/src/models.rs:35` |
| `enable` | `gui/Load.json:71` | `AUDIO.komand/src/models.rs:25` |
| `endpoint` | `gui/Load.probe.json:27` | `WEB.Frontend-Assets/SRC/FrontEnd/libControl/special/SweepStatus/SweepStatus.jsx:44` |
| `input_name` | `gui/Load.json:75` | `AUDIO.komand/src/models.rs:33` |
| `komand_handler` | `gui/Load.json:70` | `WEB.Frontend-Assets/SRC/FrontEnd/comMQTT/MqttProvider.jsx:82` |
| `komand_listen` | `gui/Load.json:79` | `ORCHESTRATOR.hunter.VISA/src/instruments/panel_template/bind_readout.rs:57` |
| `komand_nab_on_load` | `gui/Load.json:448` | `WEB.Frontend-Assets/SRC/FrontEnd/comMQTT/useMqttState.jsx:112` |
| `komand_readout` | `gui/Load.json:2086` | `WEB.Frontend-Assets/SRC/FrontEnd/comMQTT/useMqttState.jsx:144` |
| `komand_type` | `gui/Load.json:72` | `AUDIO.komand/src/models.rs:27` |
| `poke` | `gui/Load.probe.json:61` | `WEB.Frontend-Assets/SRC/FrontEnd/libControl/text/OcaTable/OcaTable.jsx:168` |
| `readback` | `gui/Load.json:77` | `AUDIO.komand/src/models.rs:50` |
| `refresh` | `gui/Load.cad.json:90` | `WEB.Frontend-Assets/SRC/FrontEnd/libControl/text/OcaTable/OcaTable.jsx:196` |
| `source` | `gui/Load.cad.json:91` | `WEB.Frontend-Assets/SRC/FrontEnd/libControl/text/OcaTable/OcaSchematicRail.jsx:36` |
| `stream` | `gui/Load.probe.json:63` | `WEB.Frontend-Assets/SRC/FrontEnd/libControl/text/OcaTable/OcaTable.jsx:409` |
| `sub_path` | `gui/Load.json:73` | `AUDIO.komand/src/models.rs:29` |

KOMAND converters are `mhz_to_hz`, `hz_to_mhz`, `khz_to_hz`, `hz_to_khz`, `v_to_mv`, `mv_to_v`, `bool_on_off`, `bool_to_int`, `bool_off_on`, `bool_1_0` (`AUDIO.komand/src/converters.rs`, `converter_power` and `apply_converter`).

## Audit coverage

Read (2026-12-24): `thing.json`, this page, and the parent library's Python tools, Rust crate and schemas. The 1 command table(s), the files in `gui/` and the `.scpi.json` files were analysed by script (keys, counts, values, line numbers), not read line by line; samples were read by eye. `<Model>.gui` and `api.json` files: counts and keys by script, a sample read. Not read: `README.md` (generated), `commands_tree.md`, most `SOURCES.md`, `.dxf` drawings and any spreadsheet.
