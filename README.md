# Instruments_LIB

Data-only JSON library that acts as a **rule engine** for a Python SCPI driver. It contains no code: the file `instruments_lib.json` describes the series, models, SCPI commands, physical interfaces and hardware limits of every instrument, so that the driver can validate data, format requests, manage connections and interpret responses dynamically.

To check the library against a real instrument see [TESTING.md](TESTING.md).

## File structure

The file `instruments_lib.json` is a single object with the key `instrument_library`, containing 11 categories:

| Key | Category | Examples |
|---|---|---|
| `power_supplies_series` | Power supplies | OWON ODP, Keysight E36300, TDK-Lambda GEN, R&S HMP, HP E3631A, HP 6034A |
| `dataloggers_series` | Data loggers (mainframes) | Keysight 34970A/34972A, Keysight DAQ970A |
| `switch_units_series` | Switch units (no measurement engine) | Agilent 3499A |
| `datalogger_modules` | Datalogger cards (modules) | Keysight 34901A, 34902A, 34908A, DAQM900A, DAQM901A |
| `multimeters_series` | Multimeters | HP 3478A, Agilent 34401A |
| `oscilloscopes_series` | Oscilloscopes | Tektronix 5 Series MSO, Rigol DS1000Z, Rigol DHO800/DHO900, Rigol MSO5000, Siglent SDS HD, GW Instek GDS-1000B |
| `electronic_loads_series` | Electronic loads | Chroma 6330A, Keysight EL4900, Siglent SDL1000X-E |
| `network_analyzers_series` | Vector network analyzers | Zenko LiteVNA 62/64/67, Siglent SNA/SHN, R&S ZNB/ZNL/ZVA/ZVB/ZVL |
| `function_generators_series` | Function generators | Digilent Analog Discovery 2 (generator), Rigol DG1022/DG1022A, Rigol DG1022Z/DG1032Z/DG1062Z, Agilent 33120A |
| `rf_signal_generators_series` | RF signal generators | Keysight EXG N5171B/N5172B, Keysight MXG N5181B/N5182B |
| `spectrum_analyzers_series` | Spectrum analyzers | Rigol DSA800, Rigol RSA3000, Siglent SSA3000X Plus |
| `logic_analyzers_series` | Logic analyzers | WeAct Logic Analyzer V2, Digilent Analog Discovery 2 (digital inputs) |

```json
{
  "instrument_library": {
    "power_supplies_series": [],
    "dataloggers_series": [],
    "switch_units_series": [],
    "datalogger_modules": [],
    "multimeters_series": [],
    "oscilloscopes_series": [],
    "electronic_loads_series": [],
    "network_analyzers_series": [],
    "function_generators_series": [],
    "rf_signal_generators_series": [],
    "spectrum_analyzers_series": [],
    "logic_analyzers_series": []
  }
}
```

## Standard structure: Series → Models

All categories (except the dataloggers, see below) follow the same two-level scheme: a **series** that groups instruments sharing the same set of SCPI commands, and a list of **models** that specify the hardware variants.

### The series

```json
{
  "series_id": "OWON_ODP_Series",
  "series_name": "OWON ODP Series Programmable DC Power Supplies",
  "common_scpi_commands": { ... },
  "models": [ ... ]
}
```

| Field | Type | Description |
|---|---|---|
| `series_id` | string | Unique identifier of the series |
| `series_name` | string | Readable name of the series |
| `common_scpi_commands` | object | SCPI commands shared by all models of the series |
| `models` | array | List of the models of the series |

### The model

```json
{
  "id": "PSU_OWON_ODP3033",
  "name": "OWON ODP3033",
  "manufacturer": "OWON Technology",
  "model": "ODP3033",
  "documentation_path": "docs/OWON/ODP_Series/ODP_Series_Power_Supply_Programming_Manual.pdf",
  "interface": { ... },
  "capabilities": { ... },
  "scpi_commands": {},
  "experimental": true
}
```

| Field | Type | Required | Description |
|---|---|---|---|
| `id` | string | yes | Unique identifier, format `{TYPE}_{MANUFACTURER}_{MODEL}` |
| `name` | string | yes | Commercial name |
| `manufacturer` | string | yes | Manufacturer |
| `model` | string | yes | Model code |
| `documentation_path` | string | yes | Path of the PDF manual |
| `interface` | object | yes | Supported connection types |
| `capabilities` | object | yes | Physical limits and features |
| `scpi_commands` | object | no | Model-specific commands: they replace, remove (`null`) or modify (`{"patch": {...}}`) those of the series, see `COMMAND_NAMES.md` section 7 |
| `experimental` | bool | yes | `true` = not yet validated on real hardware; `false` = supported (see the notes below) |

## The `interface` block

Defines the supported communication protocols. Each connection type is an object with:

| Field | Description |
|---|---|
| `type` | Protocol: `LXI`, `USB-TMC`, `SERIAL`, `GPIB` |
| `visa_resource_id_template` | VISA identification template |
| `address_format_example` | Example of the pyvisa connection string |

```json
"interface": {
  "supported_connection_types": [
    {
      "type": "LXI",
      "visa_resource_id_template": "LXI_PSU_{unique_id}",
      "address_format_example": "TCPIP0::{IP_ADDRESS}::inst0::INSTR"
    },
    {
      "type": "USB-TMC",
      "visa_resource_id_template": "USB_PSU_{serial_number}",
      "address_format_example": "USB0::{VENDOR_ID}::{PRODUCT_ID}::{SERIAL_NUMBER}::INSTR"
    },
    {
      "type": "SERIAL",
      "visa_resource_id_template": "SERIAL_PSU_{unique_id}",
      "address_format_example": "ASRL{COM_PORT}::INSTR"
    }
  ]
}
```

## The `capabilities` block

Contains the physical limits of the instrument, used by the driver to validate user input before sending commands. The fields vary by category:

**Power supplies** — channels with limits per output:
```json
"capabilities": {
  "number_of_channels": 3,
  "channels": [
    {
      "channel_id": "1",
      "label": "CH1 (30V/3A)",
      "voltage_output": { "min": 0, "max": 30 },
      "current_output": { "min": 0, "max": 3 }
    }
  ],
  "trigger_output": false
}
```

**Oscilloscopes** — acquisition specifications:
```json
"capabilities": {
  "number_of_channels": 4,
  "bandwidth_mhz": 50,
  "sample_rate_gsa_s": 1.0,
  "memory_depth_mpts": 12,
  "measurement_types": ["VMAX", "VMIN", "VPP", "RMS", "FREQ"],
  "trigger_modes": ["EDGE", "PULS", "VIDeo"],
  "waveform_formats": ["ASCii", "BYTE", "WORD"],
  "channels": [
    { "channel_id": "CHAN1", "label": "Channel 1" }
  ]
}
```

**Electronic loads** — operating modes and power limits:
```json
"capabilities": {
  "number_of_channels": 1,
  "operating_modes": ["CC", "CV", "CR", "CP"],
  "max_voltage_v": 30,
  "max_current_a": 30,
  "max_power_w": 150,
  "current_slew_rate_a_per_ms": 2500
}
```

`current_slew_rate_a_per_ms` (optional) is the fastest change of the current that the load can make, on its largest current range, from the data sheet. Leave it out when it depends on something the model does not say, such as the modules of a mainframe (Chroma 6330A).

## The `common_scpi_commands` block

This is the heart of the rule engine. Each command is an object with three phases: **write** (`set`), **read** (`query`) and **validation** (`parameters`).

### Write phase (`set`)

```json
"set_voltage": {
  "description": "set voltage",
  "set": {
    "syntax": "VOLT {value}",
    "args": ["value"]
  },
  "query": null,
  "parameters": {
    "value": { "type": "float" }
  }
}
```

| Field | Description |
|---|---|
| `syntax` | Raw SCPI string with `{name}` placeholders |
| `args` | Ordered list of the variables to inject into the string |

### Read phase (`query`)

```json
"read_voltage": {
  "description": "read voltage",
  "set": null,
  "query": {
    "syntax": "MEAS:VOLT?",
    "return_type": "float"
  }
}
```

The `return_type` field tells the driver how to convert the response:

| `return_type` | Conversion |
|---|---|
| `string` | No conversion |
| `int` | Cast to integer |
| `float` | Cast to decimal number |
| `binary` | Block read (e.g. waveforms) |

### Validation phase (`parameters`)

| Field | Description |
|---|---|
| `type` | Data type: `int`, `float`, `string` |
| `values` | Fixed list of allowed values (static constraint) |

```json
"parameters": {
  "source": {
    "type": "string",
    "values": ["IMMediate", "BUS", "EXTernal", "TIMer", "MANual"]
  }
}
```

A command can be `set` only (`query: null`), `query` only (`set: null`), or both.

## Special structure: the Data Loggers

The dataloggers are split into **two separate categories**: the mainframe (`dataloggers_series`) and the interchangeable cards (`datalogger_modules`).

### The mainframe (`dataloggers_series`)

It follows the standard series → models structure. The mainframe model declares the slots and the compatible modules:

```json
"capabilities": {
  "number_of_slots": 3,
  "compatible_modules": ["34901A", "34902A", "34908A"]
}
```

The SCPI commands that operate on channels use the Keysight **3-digit** range format (slot + channel, Keysight 3497X for the 34970A and 34972A): `"101:120"` → `(@101:120)`:
```json
"select_channels": {
  "set": {
    "syntax": "ROUT:SCAN (@{channels})",
    "args": ["channels"]
  },
  "parameters": {
    "channels": { "type": "string" }
  }
}
```

> **Agilent 3499A exception** (category `switch_units_series`, see below): it uses the `@snn` format (slot + 2-digit channel, e.g. `(@101)`, `(@100:107)`). The value of `capabilities.channels` is a string like `"100:107"` — the `@` is part of the SCPI syntax (`(@{channels})`), not of the channel ID. The 3499A is also a switching mainframe **without a measurement engine** (no `MEAS?`/`FETCh?`/`READ?`).

### The cards (`datalogger_modules`)

Flat array of interchangeable modules, **without** SCPI commands of their own (they work through the mainframe commands). All physical limits are inside `capabilities`:

```json
{
  "id": "34901A",
  "name": "Keysight 34901A 20-Channel Multiplexer Module",
  "capabilities": {
    "number_of_channels": 20,
    "measurement_types": ["VOLT:DC", "VOLT:AC", "TEMP"],
    "max_voltage": 300.0,
    "speed": 60
  },
  "documentation_path": "docs/HP_Agilent_Keysight/3497X_Series/34901A_manual.pdf"
}
```

| Field | Description |
|---|---|
| `id` | Module identifier (e.g. `34901A`) |
| `name` | Full name of the module |
| `capabilities.number_of_channels` | Number of channels |
| `capabilities.measurement_types` | Supported measurement types (e.g. `VOLT:DC`, `TEMP`) |
| `capabilities.max_voltage` | Maximum voltage |
| `capabilities.speed` | Scan speed (channels/s) |
| `not_enabled` | `true` = module not yet defined/fully described |
| `documentation_path` | Percorso del manuale PDF |

Modules that are not yet enabled (e.g. switches and RF matrices) still keep the minimal structure:

```json
{
  "id": "34903A",
  "name": "Keysight 34903A 20-Channel Actuator/GP Switch Module",
  "not_enabled": true,
  "capabilities": {
    "number_of_channels": 20
  }
}
```

## Naming conventions

### Model IDs

IDs follow `{TYPE}_{MANUFACTURER}_{MODEL}`:

| Type | Prefix | Example |
|---|---|---|
| Power supply | `PSU_` | `PSU_OWON_ODP3033` |
| Data logger | `DL_` | `DL_Keysight_34972A` |
| Multimeter | `MTR_` | `MTR_Agilent_34401A` |
| Oscilloscope | `OSC_` | `OSC_Tek_MSO54`, `OSC_Digilent_AnalogDiscovery2` |
| Electronic load | `EL_` | `EL_Chroma_6330A` |
| Network analyzer (VNA) | `VNA_` | `VNA_Zenko_LiteVNA62` |
| Function generator | `FGEN_` | `FGEN_Digilent_AnalogDiscovery2`, `FGEN_Rigol_DG1022` |
| RF signal generator | `RFGEN_` | `RFGEN_Keysight_N5172B` |
| Spectrum analyzer | `SA_` | `SA_Rigol_DSA815` |
| Logic analyzer | `LA_` | `LA_WeAct_LogicAnalyzerV2`, `LA_Digilent_AnalogDiscovery2` |

### Channel IDs

**They are not standardized** — they depend on the manufacturer and must be checked in the series:

| Manufacturer | Channel ID | Example |
|---|---|---|
| OWON | Numeric | `1`, `2`, `3` |
| Keysight (PSU) | `CH` + number | `CH1`, `CH2`, `CH3` |
| Keysight (datalogger) | String range (slot + 3-digit channel) | `"101:120"` → `(@101:120)` |
| Agilent 3499A | `@snn` format (slot + 2-digit channel) | `"100:107"`, `"101"` — rendered `(@100:107)` |
| HP/Agilent multimeters | Single channel (no channel parameter) | — |
| R&S | `OUT` + number | `OUT1`..`OUT4` |
| Tektronix | `CH` + number | `CH1`..`CH8` |
| Siglent | `C` + number | `C1`..`C4` |
| TDK-Lambda | `CH1` (single channel) | `CH1` |
| Digilent Analog Discovery 2 (scope and generator) | `CH1`, `CH2` (the two inputs and the two outputs of the device) | `CH1` |
| Rigol DG1000 and DG1000Z (generator) | channel number 1 or 2 (a command suffix, no `CH` prefix in the library) | `1`, `2` |
| Agilent 33120A (generator) | single channel | `CH1` |
| Keysight EXG / MXG (RF signal generator) | single RF output (no channel parameter) | — |
| Spectrum analyzers | one RF input; traces and markers are numbers (`trace_number`, `marker_number`) | `1` |
| Logic analyzers | channel number from 1 (1 = D0 or DIO 0) | `1`..`16` |

## The `experimental` flag

- Most models have `"experimental": true` = **not yet validated on real hardware** — the SCPI commands may differ from the manual. What "tested" means, who records it and when the flag changes: [TESTING.md](TESTING.md), section 9.
- Models with `"experimental": false` are considered supported. `DL_Agilent_34970A` was tested over RS-232. `OSC_Siglent_SDS804X_HD`, `OSC_Siglent_SDS814X_HD` and `OSC_Siglent_SDS824X_HD` use the same SCPI command set; the SDS824X HD was tested on hardware, the other two were not tested individually.
- The Analog Discovery 2 models (`OSC_Digilent_AnalogDiscovery2` and `FGEN_Digilent_AnalogDiscovery2`) are not experimental: the oscilloscope and the generator were tested on real hardware. The logic analyzer of the same device is a separate model, `LA_Digilent_AnalogDiscovery2` (category logic analyzers), and it is experimental until it is tested.
- The Keysight EXG and MXG models (`RFGEN_Keysight_N5171B`, `N5172B`, `N5181B`, `N5182B`) are not experimental: they share one SCPI command set and the N5171B was tested on the real instrument (signal and modulation); the other three were not tried individually.
- The Zenko `VNA_Zenko_LiteVNA67` is not experimental: it was tested on the real instrument through the whole library path (sweep, S11/S21, one-port calibration); the LiteVNA 62 and 64 entries are still experimental.
- Every other model has `"experimental": true` (not yet validated on real hardware).
- The models that are **not** experimental are exactly: `DL_Agilent_34970A`, `OSC_Siglent_SDS804X_HD`, `OSC_Siglent_SDS814X_HD`, `OSC_Siglent_SDS824X_HD`, `OSC_Digilent_AnalogDiscovery2`, `FGEN_Digilent_AnalogDiscovery2`, `VNA_Zenko_LiteVNA67`, `RFGEN_Keysight_N5171B`, `RFGEN_Keysight_N5172B`, `RFGEN_Keysight_N5181B` and `RFGEN_Keysight_N5182B`. `Tests/test_library_data.py` checks that the list in this section and the flags of the JSON agree.

### Tested models per series

"Tested" means that the commands were run on a real instrument. Models that are not listed as tested are either `experimental` or supported by the same command set as a tested model (see the `experimental` notes above).

The columns: **Series** is the series (or the group of series) of the library; **Model tested** is the model that was run on an instrument (`—` = no model of the series was tested); **How it was tested** says what was run and what was not. A model marked as supported without being tested individually (the SDS804X HD, SDS814X HD, N5172B, N5181B and N5182B) shares the command set of a tested model and is written in the last column. The test results are recorded in the pull request that changed the flag and in the "Software test status" of the application README.

| Series | Model tested | How it was tested |
|---|---|---|
| OWON ODP | — | none |
| Keysight E36300 | — | none |
| TDK-Lambda GEN | — | none |
| R&S HMP | — | none |
| HP E3631A | — | none |
| HP 6030 series (6034A) | — | none (a test on the instrument is planned) |
| Keysight 3497X | 34970A | RS-232 (57600 baud, XON/XOFF): 38 of 39 calls accepted; the 34972A is not tested |
| Keysight DAQ97x | — | none (DAQ970A, DAQ973A) |
| Agilent 3499A | — | none (no instrument available; the schema is built from the manual) |
| Datalogger modules (34901A..34908A) | — | none tested on their own |
| HP 3478A | — | none (no instrument available; the service manual is a scanned image) |
| Agilent 34401A | — | none |
| Tektronix 5 Series MSO | — | none |
| Rigol DS1000Z | — | none |
| Rigol DHO800 / DHO900 | — | none (the same command set as the DS1000Z with the differences of its manual) |
| Rigol MSO5000 | — | none |
| GW Instek GDS-1000B (GDS-1052B/1072B/1102B/1054B/1074B/1104B) | — | none |
| Siglent SDS800X HD | SDS824X HD | real instrument (firmware 4.8.12.1.1.6.5); the SDS804X and SDS814X are not tested |
| Siglent SDS1000X/SDS2000X HD | — | none |
| Chroma 6330A | — | none |
| Keysight EL4900 | — | none |
| Siglent SDL1000X | — | none |
| Digilent Analog Discovery 2, scope (supported) | Analog Discovery 2 (USB) | real device through the WaveForms runtime, with the driver `ola/drivers/waveforms.py` called directly; the path from the library entry (`Instrument` → `driver_for`) is not yet tested |
| Digilent Analog Discovery 2, generator (supported) | Analog Discovery 2 (USB) | real device: sine, square and triangle from 1 kHz to 1 MHz, amplitude, offset, W1 and W2 independent, out-of-range values refused |
| Rigol DG1022 / DG1022A / DG1022Z / DG1032Z / DG1062Z | — | none |
| Agilent 33120A | — | none |
| Keysight EXG N5171B | N5171B | real instrument, from the remote control panel of the application: the signal (carrier, power, RF output) and the modulation worked as expected |
| Rigol DSA800, RSA3000 and Siglent SSA3000X Plus (spectrum analyzers) | — | none (no instrument available) |
| WeAct Logic Analyzer V2 | — | none (the instrument is ordered; the protocol comes from the open source host driver) |
| Digilent Analog Discovery 2, logic analyzer | — | none (the device is the same as the scope and the generator; the DigitalIn part is not tested) |
| Keysight EXG N5172B, MXG N5181B/N5182B | — | not tried individually: they share the command set of the N5171B (supported); carrier, output and AM/FM/PM/pulse on-off only |
| Zenko LiteVNA 67 | LiteVNA 67 (USB, hardware 2, firmware 2.2) | real instrument through the whole library path: sweep, S11/S21, one-port calibration (open, short, load) and restore; not tested: two-port calibration, thru, calibrated S21, a real calibration kit |
| Zenko LiteVNA 62 / 64 | — | none |
| Siglent SNA / SHN | — | none |
| Rohde & Schwarz ZNB/ZNL/ZVA/ZVB/ZVT/ZVL | — | none |

The results of the 34970A and of the SDS824X HD are described in [COMMAND_NAMES.md](COMMAND_NAMES.md), section 5. The results of the Analog Discovery 2 are described in the notes of [docs/COMMANDS.md](docs/COMMANDS.md) (section *Function generators* and *Oscilloscopes*).

## Documentation

- **`COMMAND_NAMES.md`** — **the canonical reference of the call names**: the complete list of the logical calls per category, with arguments and the mandatory/optional rule, generated from the call schemas in `schema/` (the sections between the `GENERATED` markers are rebuilt with `python3 schema/generate_command_names.py`; do not edit them by hand). Use these names to call the instruments: same operation = same name.
- **`docs/COMMANDS.md`** — the companion of `COMMAND_NAMES.md`: the SCPI syntax of each call for each series, and notes on the instruments. Its call names are checked against the schemas.
- **`schema/`** — one JSON schema per category: the logical calls, their arguments and their result types. `schema/README.md` describes the format.
- **`TESTING.md`** — how to check the library against a real instrument; **`Tests/README.md`** — the test script for the SCPI commands.
- The PDF manuals live in `docs/{Manufacturer}/{Series}/`. HP, Agilent and Keysight instruments share one folder, `docs/HP_Agilent_Keysight/`, because the brand changed but the instruments are the same family; a manual that covers several series (the Siglent VNA guide) sits in the manufacturer folder.

All `documentation_path` values referenced by the JSON now point to PDFs that really exist in the repository. The manual `docs/Tektronix/4-5-6-Series-MSO_Programmer_077189804.pdf` is present as an additional secondary reference.
