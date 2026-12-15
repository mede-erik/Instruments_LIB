# COMMAND_NAMES.md

> **This is the canonical reference of the call names**, with their arguments, types and the mandatory/optional rule. The sources are the call schemas in `schema/`: the tables between the `GENERATED` markers are produced from them (`python3 schema/generate_command_names.py`, checked with `--check`). [`docs/COMMANDS.md`](docs/COMMANDS.md) is a companion: the SCPI syntax of each call per series, with hardware notes; the names in its tables are checked against the schemas by `Tests/test_library_data.py`.

Reference list of the **call names** (keys of `common_scpi_commands` / `scpi_commands`) that Open-Lab-Automation uses to reach the correct SCPI command on each instrument.

The software never builds SCPI strings by itself: it looks a call name up in `instruments_lib.json` and sends whatever syntax the library defines for that instrument. A call name therefore has to mean the same *action* on every instrument of a category, even if the SCPI syntax differs.

## 1. Rules

1. **Mandatory call**: the action is documented in **every** reference manual of the category. A series of that category must define it, otherwise the software cannot support the instrument.
2. **Non-mandatory (optional) call**: the action is documented in **at least one**, but not all, reference manuals of the category. A series defines it only if its own manual documents it.
3. **A command must be real.** A call is added to a series only when the command is documented in that series' manual (`documentation_path`). Nothing is added from memory or by analogy.
4. A call that is missing from the library must be treated by the software as "not supported by this instrument", never replaced by a guessed SCPI string.
5. Existing call names are not renamed. Where an older series uses a different name for the same action, it is listed under *Legacy names* in section 6.

### Naming convention

| Prefix | Meaning |
|---|---|
| `set_<x>` | write a setting (the `query` part of the same entry reads it back when the instrument supports it) |
| `query_<x>` | read a configuration or status value |
| `read_<x>` | read a measurement |
| `measure_<x>`, `configure_<x>` | one-shot measurement / function configuration (multimeters, dataloggers) |
| `enable_<x>`, `disable_<x>` | turn a feature on/off |
| `<x>_on`, `<x>_off` | switch an output/input on/off |

Channel, range and value placeholders use the names `channel_number`, `channels`, `value`.

## 2. Reference manuals used

| Category | Manuals read (`docs/`) | Status |
|---|---|---|
| Power supplies | OWON ODP, Keysight E36300, TDK-Lambda GEN (IEEE + LAN manual), R&S HMP, HP E3631A | complete |
| Electronic loads | Chroma 6330A, Keysight EL4900, Siglent SDL1000X | complete |
| Oscilloscopes | Tektronix 5 Series MSO, Rigol DS1000Z, Rigol DHO800/DHO900, Rigol MSO5000, Siglent SDS800X HD; Digilent WaveForms SDK (Analog Discovery 2: oscilloscope, tested on hardware; no logic analyzer) | complete |
| Multimeters | Agilent 34401A, HP 3478A | the 3478A PDF is a scanned image without text: its coverage comes from the existing library entries |
| Dataloggers | Keysight 34970A/34972A, Keysight DAQ970A/DAQ973A | complete |
| Switch units | Agilent 3499A | only one manual: the schema may change when more instruments are added |
| Vector network analyzers | Zenko LiteVNA 62/64/67, Siglent VNA Series Programming Guide (SNA5000A, SNA5000X-E, SNA6000A, SHN900A), R&S ZNB and ZNL/ZNLE, ZVA/ZVB/ZVT and ZVL manuals | **provisional, experimental**: no VNA has been tested on a real instrument. The Agilent E506x/E507x user guides contain no SCPI command reference (it is in the separate Programmer's Guide), the HP 8700 quick reference is a scanned image, the HP 8753C uses HP-IB mnemonics and the Agilent 871x a different SCPI dialect: none of them is used yet |
| Function generators | Digilent WaveForms SDK (Analog Discovery 2), Rigol DG1000 programming guide (DG1022, DG1022A), Rigol DG1000Z programming guide (DG1022Z, DG1032Z, DG1062Z), Agilent 33120A user's guide; read but without a command reference: FeelTech FY3200S user manual | Analog Discovery 2: supported, tested on hardware (sine, square, triangle, amplitude, offset, W1 and W2; the amplitude is peak-to-peak, the driver sends half of it). Rigol DG1022/DG1022A, DG1000Z and Agilent 33120A: **experimental**, not tested |
| Spectrum analyzers | Rigol DSA800 programming guide (DSA815, DSA832, DSA875, with and without tracking generator), Rigol RSA3000 programming guide (RSA3030, RSA3045), Siglent SSA3000X Plus programming guide | **experimental**: no instrument tested. Only the swept analysis of the three series is covered: sweep, bandwidths, amplitude, traces and markers; no tracking generator, measurement functions, demodulation or real-time mode |
| Logic analyzers | Digilent WaveForms SDK (Analog Discovery 2, DigitalIn); no manual for the WeAct Logic Analyzer V2: the protocol of its open source host driver, `docs/WeAct/LogicAnalyzerV2/PROTOCOL.md` | **experimental**: no instrument tested. One capture record (sample rate, length, trigger, start, read the 16-bit words); the WeAct trigger is done by the application on the stream |

## 3. Calls per category

The tables of mandatory and optional calls are **generated from the machine-readable call schemas** in `schema/` (one file per category, see `schema/README.md`); the schema file is the source of truth. Regenerate this document with `python3 schema/generate_command_names.py` and verify the library against the schemas with `python3 Tests/check_conformance.py`.

Calls shared by every category: `identification_query` and `reset` are mandatory everywhere (except `reset` for function generators: the Rigol DG1000 guide documents no `*RST`); `clear_status`, `error_query` and `self_test` are optional where a manual does not document them (see section 5).

<!-- BEGIN GENERATED power_supplies_series -->
### 3.1 Power supplies (`power_supplies_series`)

Generated from `schema/power_supply.json` — do not edit this section by hand. 6 mandatory and 76 optional calls.

Logical calls of programmable DC power supplies. channel_number is 1-based; the library selects the output (steps) or maps it to the instrument's own identifier.

Logical types:

* `bool`: true / false

**Mandatory**

| Call | Kind | Arguments | Result | Description |
|---|---|---|---|---|
| `set_voltage` | set | `channel_number` (int, 1.., optional)<br>`value` (float, V, 0..) |  | voltage setpoint of an output |
| `set_current` | set | `channel_number` (int, 1.., optional)<br>`value` (float, A, 0..) |  | current limit/setpoint of an output |
| `read_voltage` | query | `channel_number` (int, 1.., optional) | float, V | measured output voltage |
| `read_current` | query | `channel_number` (int, 1.., optional) | float, A | measured output current |
| `output_on` | action |  |  | enable the output(s) (all outputs of the instrument) |
| `output_off` | action |  |  | disable the output(s) (all outputs of the instrument) |

**Optional**

| Call | Kind | Arguments | Result | Description |
|---|---|---|---|---|
| `identification_query` | query |  | string | identification string (*IDN?) (optional: the pre-IEEE-488.2 supplies, such as the HP 6034A, have no identification command) |
| `reset` | action |  |  | restore factory defaults (optional: the HP 6034A resets with the HP-IB device clear, which is a bus message, not a text command) |
| `output_state_query` | query |  | bool | output state (true = on) (optional: the HP 6034A reports it only in the status byte of a serial poll) |
| `set_remote` | action |  |  | enter remote mode (optional: on the HP 6034A the remote state is set by the HP-IB bus, not by a text command) |
| `set_local` | action |  |  | return to local mode (optional: on the HP 6034A the local state is set by the HP-IB bus, not by a text command) |
| `clear_status` | action |  |  | clear status registers |
| `error_query` | query |  | string | read and clear the oldest error |
| `self_test` | query |  | int | run self test, 0 = pass |
| `read_power` | query | `channel_number` (int, 1.., optional) | float, W | measured output power |
| `select_channel` | set | `channel_number` (int, 1..) |  | select the output addressed by the following commands (low level; set_voltage etc. already select it) |
| `select_channel_numeric` | set | `channel_number` (int, 1..) |  | select the output by number (low level) |
| `select_channel_named` | set | `channel_number` (int, 1..) |  | select the output by name (low level) |
| `apply` | set | `channel_number` (int, 1..)<br>`voltage` (float, V)<br>`current` (float, A) |  | select an output and set voltage and current together |
| `apply_voltage` | set | `values` (string) |  | set the voltage of all channels without changing the selected channel; values is a comma separated list "CH1[,CH2[,CH3]]" (series-specific) |
| `apply_current` | set | `values` (string) |  | set the current of all channels without changing the selected channel; values is a comma separated list "CH1[,CH2[,CH3]]" (series-specific) |
| `read_voltage_all` | query |  | string | read the voltage measured on the output terminals of all channels (series-specific) |
| `read_current_all` | query |  | string | read the current measured on the output terminals of all channels (series-specific) |
| `set_channel_outputs` | set | `states` (string) |  | enable/disable the output of each channel without changing the selected channel; states is "CH1,CH2,CH3" with 1/0 or ON/OFF (series-specific) |
| `set_track_mode` | set | `state` (string) |  | enable/disable track mode of CH1 and CH2 (triple output models only) (series-specific) |
| `set_series_mode` | set | `state` (string) |  | enable/disable series mode of CH1 and CH2 (triple output models only) (series-specific) |
| `set_parallel_mode` | set | `state` (string) |  | enable/disable parallel mode of CH1 and CH2 (triple output models only) (series-specific) |
| `set_ovp_level` | set | `value` (float) |  | overvoltage protection (OVP) value of the selected channel (series-specific) |
| `set_ocp_level` | set | `value` (float) |  | overcurrent protection (OCP) value of the selected channel (series-specific) |
| `set_ovp_level_all` | set | `values` (string) |  | OVP value of all channels; values is "CH1[,CH2[,CH3]]" (series-specific) |
| `set_ocp_level_all` | set | `values` (string) |  | OCP value of all channels; values is "CH1[,CH2[,CH3]]" (series-specific) |
| `enable_ocp` | set |  |  | enable overcurrent protection on the selected channel (series-specific) |
| `disable_ocp` | action |  |  | disable overcurrent protection on the selected channel (series-specific) |
| `query_ovp_tripped` | query |  | int | 1 if the overvoltage protection has tripped on the selected channel (series-specific) |
| `query_ocp_tripped` | query |  | int | 1 if the overcurrent protection has tripped on the selected channel (series-specific) |
| `clear_protection` | action |  |  | clear tripped protections (OVP/OCP/OTP) on all outputs (series-specific) |
| `save_state` | set | `location` (int) |  | store the instrument state in a memory location (0-9) (series-specific) |
| `recall_state` | set | `location` (int) |  | recall the instrument state from a memory location (0-9) (series-specific) |
| `read_programmed_voltage` | query |  | float | read programmed voltage (series-specific) |
| `read_programmed_current` | query |  | float | read programmed current (series-specific) |
| `set_local_remote` | set | `mode` (int) |  | set local remote (series-specific) |
| `set_remote_lock` | action |  |  | remote mode with front panel local button disabled (local lockout) (series-specific) |
| `query_selected_channel` | query |  | string | query selected channel (series-specific) |
| `set_triggered_voltage` | set | `value` (float) |  | program pending triggered voltage level, transferred to output on trigger (series-specific) |
| `set_triggered_current` | set | `value` (float) |  | program pending triggered current level, transferred to output on trigger (series-specific) |
| `set_coupling` | set | `output_list` (string) |  | couple triggered levels between logical outputs (list of output identifiers) (series-specific) |
| `initiate_trigger` | action |  |  | initiate the trigger system (transfers triggered levels) (series-specific) |
| `set_trigger_source` | set | `source` (string) |  | select trigger source (default BUS at *RST) (series-specific) |
| `set_trigger_delay` | set | `seconds` (float) |  | delay between trigger detection and output change, 0..3600 s (bus trigger source only) (series-specific) |
| `trigger_bus` | action |  |  | generate a bus trigger (IEEE-488 GET); over RS-232 requires SYSTem:REMote (series-specific) |
| `operation_complete` | action |  |  | set Operation Complete bit (bit 0) of Standard Event register when pending operations complete (series-specific) |
| `operation_complete_query` | query |  | int | returns '1' when pending operations complete (series-specific) |
| `wait_to_complete` | action |  |  | wait for all pending operations to complete before executing further commands (series-specific) |
| `query_status_byte` | query |  | int | query Status Byte summary register (bit 3=QUES, 4=MAV, 5=ESB, 6=RQS) (series-specific) |
| `query_event_status_register` | query |  | int | query Standard Event register (bit 0=OPC, 2=QYE, 3=DDE, 4=EXE, 5=CME, 7=PON) (series-specific) |
| `enable_event_status_register` | set | `value` (int) |  | enable bits in the Standard Event enable register (series-specific) |
| `query_event_status_enable` | query |  | int | query Standard Event enable register (series-specific) |
| `set_service_request_enable` | set | `value` (int) |  | enable bits in the Status Byte enable register for SRQ generation (series-specific) |
| `query_service_request_enable` | query |  | int | query Status Byte enable register (series-specific) |
| `set_power_on_status_clear` | set | `state` (int) |  | power-on status clear: 1 clears enable masks at power-on, 0 preserves them (series-specific) |
| `set_display_state` | set | `state` (string) |  | turn front-panel display off or on (series-specific) |
| `display_text` | set | `text` (string) |  | display a message on the front panel (up to 12 characters) (series-specific) |
| `clear_display_text` | action |  |  | clear the message displayed on the front panel (series-specific) |
| `beep` | action |  |  | issue a single beep immediately (series-specific) |
| `query_scpi_version` | query |  | string | query SCPI language version, returns string YYYY.V (series-specific) |
| `set_local_mode` | action |  |  | return to local mode over RS-232 (GPIB uses GTL/Local key instead) (series-specific) |
| `set_remote_mode` | action |  |  | place in remote mode over RS-232 (must be sent before RS-232 programming) (series-specific) |
| `query_questionable_status` | query |  | int | query Questionable Status event register (bit 4=FAN, bit 13=ISUM); also clears it (series-specific) |
| `enable_questionable_status` | set | `value` (int) |  | enable bits in Questionable Status enable register (series-specific) |
| `query_questionable_instrument_status` | query |  | int | query Questionable Instrument event register (bit 1=+6V, bit 2=+25V, bit 3=-25V overload) (series-specific) |
| `enable_questionable_instrument_status` | set | `value` (int) |  | set Questionable Instrument enable register (series-specific) |
| `query_instrument_summary` | query | `channel_number` (int) | int | query Questionable Instrument ISUM event register for one output (bit 0=voltage unregulated, bit 1=current unregulated) (series-specific) |
| `query_instrument_summary_condition` | query | `channel_number` (int) | int | query CV/CC operating condition of one output: 0=off/unregulated, 1=CC, 2=CV, 3=hardware failure (series-specific) |
| `enable_instrument_summary` | set | `channel_number` (int)<br>`value` (int) |  | set Questionable Instrument ISUM enable register for one output (series-specific) |
| `calibration_count_query` | query |  | int | query number of times the unit has been calibrated (series-specific) |
| `calibration_secure_state` | set | `state` (string)<br>`code` (string) |  | secure/unsecure calibration (requires the security code) (series-specific) |
| `calibration_secure_code` | set | `code` (string) |  | change the calibration security code (series-specific) |
| `calibration_string` | set | `text` (string) |  | store/query calibration message (up to 40 characters) (series-specific) |
| `calibration_voltage_data` | set | `value` (float) |  | enter voltage value read from external meter for calibration (requires unsecured state) (series-specific) |
| `calibration_voltage_level` | set | `level` (string) |  | select voltage calibration point (MIN must be entered first, then MAX) (series-specific) |
| `calibration_current_data` | set | `value` (float) |  | enter current value read from external meter for calibration (requires unsecured state) (series-specific) |
| `calibration_current_level` | set | `level` (string) |  | select current calibration point (MIN must be entered first, then MAX) (series-specific) |

<!-- END GENERATED power_supplies_series -->

<!-- BEGIN GENERATED electronic_loads_series -->
### 3.2 Electronic loads (`electronic_loads_series`)

Generated from `schema/electronic_load.json` — do not edit this section by hand. 17 mandatory and 38 optional calls.

Logical calls of programmable DC electronic loads (single input).

Logical types:

* `bool`: true / false
* `load_mode`: `CC`, `CV`, `CR`, `CP`

**Mandatory**

| Call | Kind | Arguments | Result | Description |
|---|---|---|---|---|
| `identification_query` | query |  | string | identification string (*IDN?) |
| `reset` | action |  |  | restore factory defaults |
| `clear_status` | action |  |  | clear status registers |
| `load_on` | action |  |  | enable the load input |
| `load_off` | action |  |  | disable the load input |
| `query_input_state` | query |  | bool | input state (true = on) |
| `set_mode` | set | `mode` (load_mode) |  | operating mode: constant current/voltage/resistance/power |
| `query_mode` | query |  | load_mode | operating mode |
| `set_current_level` | set | `value` (float, A, 0..) |  | constant-current level |
| `set_voltage_level` | set | `value` (float, V, 0..) |  | constant-voltage level |
| `set_resistance_level` | set | `value` (float, Ohm, 0..) |  | constant-resistance level |
| `set_power_level` | set | `value` (float, W, 0..) |  | constant-power level |
| `read_voltage` | query |  | float, V | measured input voltage |
| `read_current` | query |  | float, A | measured input current |
| `read_power` | query |  | float, W | measured input power |
| `set_current_slew_rate_rise` | set | `value` (float, A/us, 0..) |  | current slew rate, rising edge |
| `set_current_slew_rate_fall` | set | `value` (float, A/us, 0..) |  | current slew rate, falling edge |

**Optional**

| Call | Kind | Arguments | Result | Description |
|---|---|---|---|---|
| `error_query` | query |  | string | read and clear the oldest error |
| `self_test` | query |  | int | run self test, 0 = pass |
| `set_dynamic_level_high` | set | `value` (float, A, 0..) |  | dynamic mode: high current level |
| `set_dynamic_level_low` | set | `value` (float, A, 0..) |  | dynamic mode: low current level |
| `set_dynamic_timing` | set | `frequency` (float, Hz, 0..)<br>`duty` (float, %, 0..100, default 50) |  | dynamic mode: repetition frequency and duty cycle (the library computes the instrument's own timing parameters) |
| `enable_dynamic_mode` | action |  |  | switch to the constant-current dynamic mode |
| `disable_dynamic_mode` | action |  |  | return to the static constant-current mode |
| `query_status_byte` | query |  | int | query status byte (series-specific) |
| `query_event_status_register` | query |  | int | query event status register (series-specific) |
| `enable_event_status_register` | set | `value` (int) |  | enable event status register (series-specific) |
| `query_event_status_enable` | query |  | int | query event status enable (series-specific) |
| `select_channel` | set | `channel_number` (int) |  | select channel (series-specific) |
| `enable_ovp` | action |  |  | enable ovp (series-specific) |
| `disable_ovp` | action |  |  | disable ovp (series-specific) |
| `set_ovp_level` | set | `value` (float) |  | set ovp level (series-specific) |
| `enable_ocp` | action |  |  | enable ocp (series-specific) |
| `set_ocp_level` | set | `value` (float) |  | set ocp level (series-specific) |
| `enable_opp` | action |  |  | enable opp (series-specific) |
| `set_opp_level` | set | `value` (float) |  | set opp level (series-specific) |
| `set_voltage_slew_rate` | set | `value` (float) |  | set voltage slew rate (series-specific) |
| `set_voltage_slew_rate_neg` | set | `value` (float) |  | set voltage slew rate neg (series-specific) |
| `set_current_slew_rate` | set | `value` (float) |  | set current slew rate (series-specific) |
| `set_current_slew_rate_neg` | set | `value` (float) |  | set current slew rate neg (series-specific) |
| `short` | action |  |  | short (series-specific) |
| `open` | action |  |  | open (series-specific) |
| `enable_ucp` | action |  |  | enable ucp (series-specific) |
| `set_ucp_level` | set | `value` (float) |  | set ucp level (series-specific) |
| `set_uvp_level` | set | `value` (float) |  | set uvp level (series-specific) |
| `enable_uvp` | action |  |  | enable uvp (series-specific) |
| `clear_protection_fault` | action |  |  | clear protection fault (series-specific) |
| `disable_ocp` | action |  |  | disable ocp (series-specific) |
| `disable_opp` | action |  |  | disable opp (series-specific) |
| `disable_ucp` | action |  |  | disable ucp (series-specific) |
| `disable_uvp` | action |  |  | disable uvp (series-specific) |
| `query_short_state` | query |  | int | query short state (series-specific) |
| `set_dynamic_mode_type` | set | `mode_type` (string) |  | transient operating mode of the constant-current function (series-specific) |
| `set_dynamic_width_high` | set | `value` (float) |  | transient level A width (s) (series-specific) |
| `set_dynamic_width_low` | set | `value` (float) |  | transient level B width (s) (series-specific) |

<!-- END GENERATED electronic_loads_series -->

<!-- BEGIN GENERATED oscilloscopes_series -->
### 3.3 Oscilloscopes (`oscilloscopes_series`)

Generated from `schema/oscilloscope.json` — do not edit this section by hand. 26 mandatory and 37 optional calls.

Logical calls every oscilloscope must implement (mandatory) or may implement (optional). Argument names and logical types are the same for all instruments.

Logical types:

* `bool`: true / false
* `coupling`: `DC`, `AC`, `GND`
* `slope`: `RISE`, `FALL`, `EITHER` (accepted aliases: `RISING`→`RISE`, `FALLING`→`FALL`, `BOTH`→`EITHER`, `ALTERNATE`→`EITHER`, `RIS`→`RISE`)
* `trigger_mode`: `AUTO`, `NORMAL`, `SINGLE` (accepted aliases: `NORM`→`NORMAL`, `SING`→`SINGLE`)
* `trigger_mode_state`: `AUTO`, `NORMAL`, `SINGLE`, `FORCED`
* `waveform`: dict with arrays "time" (s) and "voltage" (V) and the acquisition values: points, sample_interval, vertical_gain, vertical_offset, trigger_delay, timebase
* `trigger_status`: `ARMED`, `READY`, `AUTO`, `TRIGGERED`, `STOPPED`
* `acquisition_type`: `NORMAL`, `AVERAGE`, `PEAK`, `HIRES`
* `waveform_format`: `BYTE`, `WORD`, `ASCII`

**Mandatory**

| Call | Kind | Arguments | Result | Description |
|---|---|---|---|---|
| `identification_query` | query |  | string | identification string (*IDN?) |
| `reset` | action |  |  | restore factory defaults |
| `operation_complete_query` | query |  | int | 1 when all pending operations are complete |
| `auto_setup` | action |  |  | automatic setup of the instrument |
| `run_acquisition` | action |  |  | start continuous acquisition |
| `stop_acquisition` | action |  |  | stop acquisition |
| `acquire_single` | action |  |  | arm a single acquisition |
| `force_trigger` | action |  |  | force one triggered acquisition |
| `set_timebase_scale` | set | `value` (float, s/div) |  | horizontal scale |
| `set_timebase_delay` | set | `value` (float, s) |  | horizontal delay/offset (trigger point position) |
| `set_channel_state` | set | `channel_number` (int, 1..)<br>`state` (bool) |  | show/hide a channel |
| `set_channel_scale` | set | `channel_number` (int, 1..)<br>`value` (float, V/div) |  | vertical scale |
| `set_channel_offset` | set | `channel_number` (int, 1..)<br>`value` (float, V) |  | vertical offset |
| `set_channel_coupling` | set | `channel_number` (int, 1..)<br>`coupling_type` (coupling) |  | input coupling |
| `set_channel_bandwidth_limit` | set | `channel_number` (int, 1..)<br>`bandwidth` (float, Hz, 0..) |  | channel bandwidth limit; 0 = no limit (full bandwidth) |
| `set_probe_attenuation` | set | `channel_number` (int, 1..)<br>`value` (float, ratio) |  | probe attenuation ratio (10 = 10:1) |
| `set_trigger_source` | set | `channel_number` (int, 1..) |  | edge trigger source |
| `set_trigger_level` | set | `value` (float, V)<br>`channel_number` (int, 1.., optional) |  | edge trigger level; some instruments set it per channel, then channel_number is the trigger source channel |
| `set_trigger_slope` | set | `slope` (slope) |  | edge trigger slope |
| `set_trigger_mode` | set | `mode` (trigger_mode) |  | trigger sweep mode |
| `set_trigger_holdoff` | set | `value` (float, s) |  | trigger holdoff time |
| `query_trigger_status` | query |  | trigger_status | state of the triggering system |
| `set_acquisition_type` | set | `acquisition_type` (acquisition_type) |  | acquisition type |
| `set_acquisition_depth` | set | `depth` (int, points, 1..) |  | memory depth in points |
| `query_waveform_preamble` | query | `channel_number` (int, 1.., default 1, optional) | raw | scaling/descriptor of the waveform to transfer (model dependent: text for Tektronix, Rigol and GW Instek, a binary descriptor for Siglent) |
| `query_waveform_data` | query | `channel_number` (int, 1.., default 1, optional) | binary | waveform data of the selected source |

**Optional**

| Call | Kind | Arguments | Result | Description |
|---|---|---|---|---|
| `clear_status` | action |  |  | clear status registers |
| `error_query` | query |  | string | read and clear the oldest error |
| `self_test` | query |  | int | run self test, 0 = pass |
| `query_timebase_scale` | query |  | float, s/div | horizontal scale |
| `query_timebase_delay` | query |  | float, s | horizontal delay/offset |
| `query_channel_scale` | query | `channel_number` (int, 1..) | float, V/div | vertical scale |
| `query_channel_offset` | query | `channel_number` (int, 1..) | float, V | vertical offset |
| `query_channel_coupling` | query | `channel_number` (int, 1..) | coupling | input coupling |
| `set_channel_invert` | set | `channel_number` (int, 1..)<br>`state` (bool) |  | invert a channel |
| `set_channel_impedance` | set | `channel_number` (int, 1..)<br>`impedance` (string) |  | input impedance |
| `set_channel_unit` | set | `channel_number` (int, 1..)<br>`unit` (string) |  | channel unit |
| `query_trigger_source` | query |  | string | edge trigger source |
| `query_trigger_level` | query | `channel_number` (int, 1.., optional) | float, V | edge trigger level |
| `query_trigger_mode` | query |  | trigger_mode_state | trigger sweep mode |
| `set_trigger_type` | set | `trigger_type` (string) |  | trigger type |
| `set_trigger_coupling` | set | `coupling_type` (string) |  | trigger coupling |
| `query_sample_rate` | query |  | float, Sa/s | current sample rate |
| `set_waveform_source` | set | `channel_number` (int, 1..) |  | source of the waveform transfer |
| `set_waveform_format` | set | `format_type` (waveform_format) |  | format of the transferred waveform data |
| `read_waveform` | query | `channel_number` (int, 1..)<br>`bits` (int, 8..16, default 8, optional)<br>`start` (int, points, 0.., default 0, optional)<br>`points` (int, points, 0.., default 0, optional) | waveform | read a channel waveform as time and voltage arrays (needs a parser for the model) |
| `set_waveform_start` | set | `value` (int, points, 0..) |  | first point to transfer |
| `set_waveform_points` | set | `value` (int, points, 1..) |  | number of points to transfer |
| `set_waveform_interval` | set | `value` (int, points, 1..) |  | interval between transferred points |
| `query_waveform_max_points` | query |  | int, points | maximum number of points that can be transferred |
| `set_waveform_byte_order` | set | `order` (string) |  | byte order of transferred data |
| `query_status_byte` | query |  | int | status byte (*STB?) |
| `query_event_status_register` | query |  | int | standard event status register (*ESR?) |
| `enable_event_status_register` | set | `value` (int, 0..255) |  | standard event status enable mask (*ESE) |
| `query_event_status_enable` | query |  | int | standard event status enable mask (*ESE?) |
| `set_acquisition_stop_after` | set | `mode` (string) |  | acquisition end: keep running or stop after one sequence (model dependent, Tektronix) |
| `set_acquisition_mode` | set | `mode` (string) |  | legacy name of set_acquisition_type (Tektronix); use set_acquisition_type |
| `set_horizontal_mode` | set | `mode` (string) |  | horizontal mode (model dependent, Tektronix) |
| `query_waveform_all` | query |  | binary | preamble and data in one answer (model dependent, Tektronix) |
| `set_measurement_item` | set | `item` (string)<br>`state` (bool) |  | add/remove a built-in measurement |
| `set_measurement_source` | set | `channel_number` (int, 1..) |  | source of the built-in measurements |
| `query_measurement_value` | query | `item` (string) | float | value of a built-in measurement |
| `set_remote` | set | `state` (bool) |  | remote lock of the front panel |

<!-- END GENERATED oscilloscopes_series -->

<!-- BEGIN GENERATED multimeters_series -->
### 3.4 Multimeters (`multimeters_series`)

Generated from `schema/multimeter.json` — do not edit this section by hand. 8 mandatory and 125 optional calls.

Logical calls of bench digital multimeters (one input). Mandatory calls are those documented by every multimeter manual of the library and doable with text commands.

Logical types:

* `bool`: true / false
* `meter_function`: `DC_VOLTAGE`, `DC_VOLTAGE_RATIO`, `AC_VOLTAGE`, `DC_CURRENT`, `AC_CURRENT`, `RESISTANCE_2W`, `RESISTANCE_4W`, `FREQUENCY`, `PERIOD`, `CONTINUITY`, `DIODE`, `EXTENDED_RESISTANCE`
* `autozero_mode`: `OFF`, `ON`, `ONCE`
* `trigger_source`: `IMMEDIATE`, `BUS`, `EXTERNAL`
* `float_list`: list of readings

**Mandatory**

| Call | Kind | Arguments | Result | Description |
|---|---|---|---|---|
| `set_function` | set | `function` (meter_function) |  | select the measurement function |
| `set_range` | set | `function` (meter_function, optional)<br>`range` (float, 0..) |  | fixed measurement range: the smallest range of the instrument that contains this value (in the unit of the function) |
| `set_auto_range` | set | `function` (meter_function, optional)<br>`state` (bool) |  | autoranging on/off |
| `set_autozero` | set | `mode` (autozero_mode) |  | autozero mode |
| `set_trigger_source` | set | `source` (trigger_source) |  | trigger source |
| `read_measurement` | query |  | float | take (or read) one reading in the configured function |
| `clear_status` | action |  |  | clear the status registers |
| `error_query` | query |  | string | read one error (34401A error queue; HP 3478A error register, two octal digits) |

**Optional**

| Call | Kind | Arguments | Result | Description |
|---|---|---|---|---|
| `reset` | action |  |  | restore the power-on state (the HP 3478A needs the GPIB device clear, which is not a text command) |
| `trigger_bus` | action |  |  | software trigger (34401A *TRG; the HP 3478A needs the GPIB Group Execute Trigger, not a text command) |
| `identification_query` | query |  | string | identification string (*IDN?) |
| `query_function` | query |  | meter_function | measurement function in use |
| `query_trigger_source` | query |  | trigger_source | trigger source |
| `query_front_rear_input` | query |  | bool | front/rear input switch (true = front) |
| `fetch_readings` | query |  | float_list | readings stored by initiate_measurement |
| `self_test` | query |  | int | complete self test, returns 0 = pass, 1 = fail |
| `query_status_byte` | query |  | int | query status byte summary register |
| `query_event_status_register` | query |  | int | query standard event register (clears it) |
| `enable_event_status_register` | set | `enable_value` (int) |  | enable standard event register bits |
| `query_event_status_enable` | query |  | int | query standard event enable register |
| `enable_status_byte_register` | set | `enable_value` (int) |  | enable status byte register bits (SRQ) |
| `query_status_byte_enable` | query |  | int | query status byte enable register |
| `operation_complete` | action |  |  | set OPC bit (bit 0) in standard event register when done |
| `operation_complete_query` | query |  | int | returns 1 when all prior commands complete |
| `set_power_on_status_clear` | set | `state` (string) |  | power-on status clear: clear enable masks at power-on |
| `query_power_on_status_clear` | query |  | int | query power-on status clear |
| `measure_dc_voltage` | query | `range` (number_or_keyword, or MIN/MAX/DEF, default DEF)<br>`resolution` (number_or_keyword, or MIN/MAX/DEF, default DEF) | float | preset and measure DCV, single-shot to output buffer |
| `measure_dc_voltage_ratio` | query | `range` (number_or_keyword, or MIN/MAX/DEF, default DEF)<br>`resolution` (number_or_keyword, or MIN/MAX/DEF, default DEF) | float | preset and measure DC:DC ratio (range applies to Input terminals) |
| `measure_ac_voltage` | query | `range` (number_or_keyword, or MIN/MAX/DEF, default DEF)<br>`resolution` (number_or_keyword, or MIN/MAX/DEF, default DEF) | float | preset and measure ACV true RMS (resolution fixed at 6.5 digits) |
| `measure_dc_current` | query | `range` (number_or_keyword, or MIN/MAX/DEF, default DEF)<br>`resolution` (number_or_keyword, or MIN/MAX/DEF, default DEF) | float | preset and measure DCI |
| `measure_ac_current` | query | `range` (number_or_keyword, or MIN/MAX/DEF, default DEF)<br>`resolution` (number_or_keyword, or MIN/MAX/DEF, default DEF) | float | preset and measure ACI true RMS (ranges 1 A, 3 A only) |
| `measure_resistance` | query | `range` (number_or_keyword, or MIN/MAX/DEF, default DEF)<br>`resolution` (number_or_keyword, or MIN/MAX/DEF, default DEF) | float | preset and measure 2-wire ohms |
| `measure_resistance_4wire` | query | `range` (number_or_keyword, or MIN/MAX/DEF, default DEF)<br>`resolution` (number_or_keyword, or MIN/MAX/DEF, default DEF) | float | preset and measure 4-wire ohms |
| `measure_frequency` | query | `range` (number_or_keyword, or MIN/MAX/DEF, default DEF)<br>`resolution` (number_or_keyword, or MIN/MAX/DEF, default DEF) | float | preset and measure frequency, 3 Hz-300 kHz, returns 0 with no signal |
| `measure_period` | query | `range` (number_or_keyword, or MIN/MAX/DEF, default DEF)<br>`resolution` (number_or_keyword, or MIN/MAX/DEF, default DEF) | float | preset and measure period, 0.33 s-3.3 us, returns 0 with no signal |
| `measure_continuity` | query |  | float | preset and measure continuity (fixed 1 kOhm range, 5.5 digits) |
| `measure_diode` | query |  | float | preset and measure diode (fixed 1 Vdc range, 1 mA current source) |
| `configure_dc_voltage` | set | `range` (number_or_keyword, or MIN/MAX/DEF, default DEF)<br>`resolution` (number_or_keyword, or MIN/MAX/DEF, default DEF) |  | preset and configure DCV (no measurement initiated) |
| `configure_dc_voltage_ratio` | set | `range` (number_or_keyword, or MIN/MAX/DEF, default DEF)<br>`resolution` (number_or_keyword, or MIN/MAX/DEF, default DEF) |  | preset and configure DC:DC ratio |
| `configure_ac_voltage` | set | `range` (number_or_keyword, or MIN/MAX/DEF, default DEF)<br>`resolution` (number_or_keyword, or MIN/MAX/DEF, default DEF) |  | preset and configure ACV |
| `configure_dc_current` | set | `range` (number_or_keyword, or MIN/MAX/DEF, default DEF)<br>`resolution` (number_or_keyword, or MIN/MAX/DEF, default DEF) |  | preset and configure DCI |
| `configure_ac_current` | set | `range` (number_or_keyword, or MIN/MAX/DEF, default DEF)<br>`resolution` (number_or_keyword, or MIN/MAX/DEF, default DEF) |  | preset and configure ACI |
| `configure_resistance` | set | `range` (number_or_keyword, or MIN/MAX/DEF, default DEF)<br>`resolution` (number_or_keyword, or MIN/MAX/DEF, default DEF) |  | preset and configure 2-wire ohms |
| `configure_resistance_4wire` | set | `range` (number_or_keyword, or MIN/MAX/DEF, default DEF)<br>`resolution` (number_or_keyword, or MIN/MAX/DEF, default DEF) |  | preset and configure 4-wire ohms |
| `configure_frequency` | set | `range` (number_or_keyword, or MIN/MAX/DEF, default DEF)<br>`resolution` (number_or_keyword, or MIN/MAX/DEF, default DEF) |  | preset and configure frequency |
| `configure_period` | set | `range` (number_or_keyword, or MIN/MAX/DEF, default DEF)<br>`resolution` (number_or_keyword, or MIN/MAX/DEF, default DEF) |  | preset and configure period |
| `configure_continuity` | action |  |  | preset and configure continuity |
| `configure_diode` | action |  |  | preset and configure diode |
| `query_configuration` | query |  | string | query present configuration, returns quoted string |
| `query_range` | query | `function` (meter_function) | float | query range for selected function |
| `query_auto_range` | query | `function` (meter_function) | int | query autorange setting, returns 0 (OFF) or 1 (ON) |
| `set_frequency_input_range` | set | `range` (float) |  | set input-voltage range for frequency |
| `query_frequency_input_range` | query |  | float | query frequency input-voltage range |
| `set_period_input_range` | set | `range` (float) |  | set input-voltage range for period |
| `query_period_input_range` | query |  | float | query period input-voltage range |
| `set_frequency_input_auto_range` | set | `state` (string) |  | enable/disable autorange of frequency input voltage |
| `set_period_input_auto_range` | set | `state` (string) |  | enable/disable autorange of period input voltage |
| `set_resolution` | set | `function` (meter_function)<br>`resolution` (float) |  | set resolution in measurement units (not valid for FREQ/PER/RATIO) |
| `query_resolution` | query | `function` (meter_function) | float | query resolution |
| `set_measurement_rate` | set | `function` (meter_function)<br>`nplc` (string) |  | set integration time in PLC (DCV, ratio, DCI, 2W, 4W only; default 10) |
| `query_measurement_rate` | query | `function` (meter_function) | float | query NPLC integration time |
| `set_frequency_aperture` | set | `aperture` (string) |  | set frequency gate/aperture time (10 ms=4.5 digits, 100 ms=5.5 digits default, 1 s=6.5 digits) |
| `query_frequency_aperture` | query |  | float | query frequency aperture time |
| `set_period_aperture` | set | `aperture` (string) |  | set period gate/aperture time |
| `query_period_aperture` | query |  | float | query period aperture time |
| `set_ac_filter_bandwidth` | set | `bandwidth` (string) |  | select lowest expected input frequency: slow 3 Hz, medium 20 Hz (default), fast 200 Hz |
| `query_ac_filter_bandwidth` | query |  | int | query ac filter, returns 3, 20 or 200 |
| `query_autozero` | query |  | int | query autozero, returns 0 (OFF/ONCE) or 1 (ON) |
| `set_input_impedance_auto` | set | `state` (string) |  | input resistance auto: >10 GOhm on 100mV/1V/10V DCV ranges when ON, 10 MOhm fixed when OFF |
| `query_input_impedance_auto` | query |  | int | query input resistance mode, returns 0 (OFF) or 1 (ON) |
| `query_terminals` | query |  | string | query front/rear input terminals |
| `set_trigger_count` | set | `count` (string) |  | number of triggers before returning to idle (1-50000, INFinite = continuous) |
| `query_trigger_count` | query |  | string | query trigger count (INFinite returns 9.90000000E+37) |
| `set_trigger_delay` | set | `seconds` (float) |  | trigger delay in seconds (0-3600); selecting a value turns auto delay OFF |
| `query_trigger_delay` | query |  | float | query trigger delay |
| `set_trigger_delay_auto` | set | `state` (string) |  | automatic trigger delay based on function/range/integration/filter |
| `query_trigger_delay_auto` | query |  | int | query automatic trigger delay, returns 0 (OFF) or 1 (ON) |
| `set_sample_count` | set | `count` (string) |  | samples (readings) per trigger (1-50000) |
| `query_sample_count` | query |  | int | query sample count |
| `initiate_measurement` | action |  |  | arm: idle -> wait-for-trigger; readings stored in internal memory (max 512) |
| `query_reading_count` | query |  | int | number of readings stored in internal memory |
| `set_reading_memory` | set | `destination` (string) |  | store INITiate readings in memory (CALCulate) or not (empty string) |
| `query_reading_memory` | query |  | string | query reading memory state, returns CALC or empty string |
| `set_math_function` | set | `function` (string) |  | select math function (only one at a time, default NULL) |
| `query_math_function` | query |  | string | query math function, returns NULL, DB, DBM, AVER or LIM |
| `set_math_state` | set | `state` (string) |  | enable/disable the selected math function |
| `query_math_state` | query |  | int | query math state, returns 0 (OFF) or 1 (ON) |
| `set_nulls` | set | `value` (float) |  | store null value (0 to +/-120% of highest range; math must be ON) |
| `query_nulls` | query |  | float | query null value |
| `query_min_max_minimum` | query |  | float | minimum value found during min-max operation |
| `query_min_max_maximum` | query |  | float | maximum value found during min-max operation |
| `query_min_max_average` | query |  | float | average of all readings since min-max enabled |
| `query_min_max_count` | query |  | int | number of readings since min-max enabled |
| `set_db_reference` | set | `value` (float) |  | dB relative reference (-200 to +200 dBm; math must be ON) |
| `query_db_reference` | query |  | float | query dB relative value |
| `set_dbm_reference` | set | `value` (float) |  | dBm reference resistance (50-8000 ohm, non-volatile) |
| `query_dbm_reference` | query |  | float | query dBm reference resistance |
| `set_limit_low` | set | `value` (float) |  | set lower limit for limit test (0 to +/-120% of highest range) |
| `query_limit_low` | query |  | float | query lower limit |
| `set_limit_high` | set | `value` (float) |  | set upper limit for limit test (0 to +/-120% of highest range) |
| `query_limit_high` | query |  | float | query upper limit |
| `set_display_state` | set | `state` (string) |  | front-panel display off/on |
| `query_display_state` | query |  | int | query display state, returns 0 (OFF) or 1 (ON) |
| `display_text` | set | `message` (string) |  | display a message on front panel (12 chars max) |
| `query_display_text` | query |  | string | query the displayed message, returns quoted string |
| `clear_display_text` | action |  |  | clear the displayed message |
| `system_beep` | action |  |  | issue a single beep immediately |
| `set_beeper_state` | set | `state` (string) |  | enable/disable front-panel beeper (non-volatile) |
| `query_beeper_state` | query |  | int | query beeper state, returns 0 (OFF) or 1 (ON) |
| `query_scpi_version` | query |  | string | query SCPI version |
| `system_remote` | action |  |  | place instrument in remote state |
| `system_local` | action |  |  | place instrument in local state |
| `system_remote_lockout` | action |  |  | remote with local lockout |
| `enable_questionable_register` | set | `enable_value` (int) |  | enable bits in Questionable Data enable register |
| `query_questionable_enable` | query |  | int | query Questionable Data enable register |
| `query_questionable_event` | query |  | int | query Questionable Data event register (clears it) |
| `status_preset` | action |  |  | clear all bits in Questionable Data enable register |
| `calibration_query` | query |  | int | perform calibration using the value set by set_calibration_value (requires unsecured) |
| `query_calibration_count` | query |  | int | number of times instrument has been calibrated (non-volatile) |
| `set_calibration_security` | set | `state` (string)<br>`code` (string) |  | unsecure (OFF,code) or secure (ON,code) for calibration |
| `query_calibration_security` | query |  | int | query secured state, returns 0 (OFF) or 1 (ON) |
| `set_calibration_code` | set | `code` (string) |  | set new security code (up to 12 chars; must unsecure first) |
| `set_calibration_string` | set | `message` (string) |  | store calibration message (40 chars max) |
| `query_calibration_string` | query |  | string | query calibration message, returns quoted string |
| `set_calibration_value` | set | `value` (float) |  | specify value of the known calibration signal |
| `query_calibration_value` | query |  | float | query calibration value |
| `set_display_mode` | set | `display_mode` (int) |  | display mode (D mnemonic); D1 normal, D2 display text, D3 display text and stop display updating (faster) |
| `display_message` | set | `display_mode` (int)<br>`text` (string) |  | write text to the display (D2/D3 with data); up to 12 chars ASCII 32-95 |
| `execute_home_command` | set | `command` (int) |  | preset HOME commands (H mnemonic); H0 configures only and waits for trigger, H1-H7 take one reading each |
| `calibrate` | action |  |  | enter calibration (C mnemonic); procedure documented in the Service Manual |
| `query_binary_status` | query |  | string | output 5 binary bytes of programmed state (B mnemonic); also clears the error register |
| `set_srq_mask` | set | `mask` (string) |  | set SRQ mask to octal value (M mnemonic); bits 0-5 mask data ready, syntax error, hardware error, front panel SRQ, cal failure |
| `set_display_digits` | set | `digits` (int) |  | select number of digits displayed (N mnemonic); sets integration time (.1/1/10 PLC) |

<!-- END GENERATED multimeters_series -->

<!-- BEGIN GENERATED dataloggers_series -->
### 3.5 Dataloggers (`dataloggers_series`)

Generated from `schema/datalogger.json` — do not edit this section by hand. 57 mandatory and 121 optional calls.

Logical calls of data acquisition / datalogger mainframes (Keysight 34970A/34972A and DAQ970A/DAQ973A). Channels use the 3-digit form of the instrument, e.g. "101:120". Optional calls are generated from the library.

Logical types:

* `float_list`: list of numbers (readings of the scan list, in scan order)

**Mandatory**

| Call | Kind | Arguments | Result | Description |
|---|---|---|---|---|
| `reset` | action |  |  | Factory reset: abort scan, clear scan list, restore all measurement parameters to factory settings |
| `clear_status` | action |  |  | Clear event registers, error queue and alarm queue (does not clear enable registers) |
| `identification_query` | query |  | string | Identification query (HEWLETT-PACKARD,34970A,0,XX-Y-Z on the 34970A) |
| `self_test` | query |  | string | run the instrument self test (takes several seconds, may reset the instrument); 0 = pass |
| `operation_complete_query` | query |  | int | Operation complete query, returns 1 when the current operation completes |
| `trigger_bus` | action |  |  | Software (bus) trigger, used with TRIGger:SOURce BUS |
| `save_state` | set | `location` (int) |  | Save the present instrument state to the specified location |
| `recall_state` | set | `location` (int) |  | Recall the instrument state stored at the specified location |
| `abort` | action |  |  | Abort a measurement in progress from a scan (readings remain in memory) |
| `initiate_scan` | action |  |  | Change the triggering system from idle to wait-for-trigger state; readings are stored in memory |
| `fetch_readings` | query |  | float_list | Transfer readings from memory to the output buffer (list of readings) |
| `read_scan` | query |  | float_list | Place the instrument in the wait-for-trigger state, scan the present scan list once and send readings to the output buffer (list of readings) |
| `read_and_remove` | query | `max_count` (int) | float_list | Read and erase up to <max_count> readings from memory, starting with the oldest (list of readings) |
| `preset` | action |  |  | Instrument preset to a known configuration (aborts measurement, does not clear scan list) |
| `query_card_type` | query | `slot` (int) | string | identity of the module in a slot (slot = 1, 2 or 3; the 34970A addresses slots as 100, 200, 300) |
| `set_local` | action |  |  | Place the instrument in local mode (front panel fully functional; not allowed over GPIB on the 34970A) |
| `set_remote` | action |  |  | Place the instrument in remote mode (most front panel keys disabled) |
| `select_channels` | set | `channels` (string) |  | Select the channels to be included in the scan list (channels are 4-digit channel numbers in the (@ch_list) form, e.g. (@101:120); use ROUT:SCAN (@) to clear) |
| `query_scan_size` | query |  | int | Return the number of channels in the scan list |
| `close_channel` | set | `channels` (string) |  | Close the specified channels on a multiplexer or switch module |
| `close_channel_exclusive` | set | `channels` (string) |  | Open all channels on the module, then close the specified channels (one at a time) |
| `open_channels` | set | `channels` (string) |  | Open the specified channels on a multiplexer or switch module |
| `set_channel_advance_source` | set | `source` (string) |  | Select the channel advance source for external scanning (internal DMM disabled), {EXTernal\|BUS\|IMMediate} |
| `set_channel_delay` | set | `seconds` (float)<br>`channels` (string) |  | Add a delay (0 to 60 s, 1 ms resolution) between multiplexer channels in the scan list |
| `query_relay_done` | query |  | int | Return 1 when all relay operations on cards not involved in the scan are finished |
| `monitor_channel` | set | `channel` (string) |  | Select the channel to be displayed on the front panel (single channel, e.g. (@103)) |
| `query_monitor_data` | query |  | float_list | reading of the monitored channel (empty list when the monitor is off) |
| `set_monitor_state` | set | `mode` (string) |  | Enable/disable the Monitor mode (continuous measurements on a single channel) |
| `set_trigger_source` | set | `source` (string) |  | Select the trigger source for each sweep through the scan list |
| `set_trigger_count` | set | `count` (string) |  | Specify the number of times to sweep through the scan list |
| `set_trigger_timer` | set | `seconds` (number_or_keyword, or MIN/MAX)<br>`minmax` (string) |  | Set the trigger-to-trigger interval (0 to 359,999 s, 1 ms resolution) for the TIMer trigger source |
| `configure_dc_voltage` | set | `range` (number_or_keyword, or AUTO/MIN/MAX/DEF)<br>`resolution` (number_or_keyword, or AUTO/MIN/MAX/DEF)<br>`channels` (string) |  | Configure the specified channels for DC voltage measurements (does not initiate the scan) |
| `configure_ac_voltage` | set | `range` (number_or_keyword, or AUTO/MIN/MAX/DEF)<br>`resolution` (number_or_keyword, or AUTO/MIN/MAX/DEF)<br>`channels` (string) |  | Configure the specified channels for AC voltage measurements (resolution fixed at 6 1/2 digits) |
| `configure_dc_current` | set | `range` (number_or_keyword, or AUTO/MIN/MAX/DEF)<br>`resolution` (number_or_keyword, or AUTO/MIN/MAX/DEF)<br>`channels` (string) |  | Configure the specified channels (34901A/34902A ch 21/22 only) for DC current measurements |
| `configure_ac_current` | set | `range` (number_or_keyword, or AUTO/MIN/MAX/DEF)<br>`resolution` (number_or_keyword, or AUTO/MIN/MAX/DEF)<br>`channels` (string) |  | Configure the specified channels (34901A/34902A ch 21/22 only) for AC current measurements |
| `configure_resistance` | set | `range` (number_or_keyword, or AUTO/MIN/MAX/DEF)<br>`resolution` (number_or_keyword, or AUTO/MIN/MAX/DEF)<br>`channels` (string) |  | Configure the specified channels for 2-wire resistance measurements |
| `configure_fresistance` | set | `range` (number_or_keyword, or AUTO/MIN/MAX/DEF)<br>`resolution` (number_or_keyword, or AUTO/MIN/MAX/DEF)<br>`channels` (string) |  | Configure the specified channels for 4-wire resistance measurements (channels auto-paired with Bank 2) |
| `configure_frequency` | set | `range` (number_or_keyword, or AUTO/MIN/MAX/DEF)<br>`resolution` (number_or_keyword, or AUTO/MIN/MAX/DEF)<br>`channels` (string) |  | Configure the specified channels for frequency measurements |
| `configure_period` | set | `range` (number_or_keyword, or AUTO/MIN/MAX/DEF)<br>`resolution` (number_or_keyword, or AUTO/MIN/MAX/DEF)<br>`channels` (string) |  | Configure the specified channels for period measurements |
| `configure_temperature` | set | `probe_type` (string)<br>`type` (string)<br>`resolution` (number_or_keyword, or MIN/MAX/DEF)<br>`channels` (string) |  | Configure the specified channels for temperature measurements |
| `configure_totalize` | set | `mode` (string)<br>`channels` (string) |  | Configure the specified totalizer channels on the multifunction module (34907A) |
| `measure_dc_voltage` | query | `range` (number_or_keyword, or AUTO/MIN/MAX/DEF)<br>`resolution` (number_or_keyword, or AUTO/MIN/MAX/DEF)<br>`channels` (string) | float | Configure and measure DC voltage (equivalent to CONFigure:VOLTage:DC followed by READ?) |
| `measure_ac_voltage` | query | `range` (number_or_keyword, or AUTO/MIN/MAX/DEF)<br>`resolution` (number_or_keyword, or AUTO/MIN/MAX/DEF)<br>`channels` (string) | float | Configure and measure AC voltage |
| `measure_dc_current` | query | `range` (number_or_keyword, or AUTO/MIN/MAX/DEF)<br>`resolution` (number_or_keyword, or AUTO/MIN/MAX/DEF)<br>`channels` (string) | float | Configure and measure DC current (34901A/34902A ch 21/22 only) |
| `measure_ac_current` | query | `range` (number_or_keyword, or AUTO/MIN/MAX/DEF)<br>`resolution` (number_or_keyword, or AUTO/MIN/MAX/DEF)<br>`channels` (string) | float | Configure and measure AC current (34901A/34902A ch 21/22 only) |
| `measure_resistance` | query | `range` (number_or_keyword, or AUTO/MIN/MAX/DEF)<br>`resolution` (number_or_keyword, or AUTO/MIN/MAX/DEF)<br>`channels` (string) | float | Configure and measure 2-wire resistance |
| `measure_fresistance` | query | `range` (number_or_keyword, or AUTO/MIN/MAX/DEF)<br>`resolution` (number_or_keyword, or AUTO/MIN/MAX/DEF)<br>`channels` (string) | float | Configure and measure 4-wire resistance |
| `measure_frequency` | query | `range` (number_or_keyword, or AUTO/MIN/MAX/DEF)<br>`resolution` (number_or_keyword, or AUTO/MIN/MAX/DEF)<br>`channels` (string) | float | Configure and measure frequency |
| `measure_period` | query | `range` (number_or_keyword, or AUTO/MIN/MAX/DEF)<br>`resolution` (number_or_keyword, or AUTO/MIN/MAX/DEF)<br>`channels` (string) | float | Configure and measure period |
| `measure_temperature` | query | `probe_type` (string)<br>`type` (string)<br>`resolution` (number_or_keyword, or MIN/MAX/DEF)<br>`channels` (string) | float | Configure and measure temperature |
| `query_data_points` | query |  | int | Return the total number of readings currently stored in reading memory |
| `query_last_reading` | query | `num_rdgs` (int)<br>`channel` (string) | string | Return the most recent reading(s) taken on the specified channel during the scan |
| `display_text` | set | `quoted_string` (string) |  | Display a text message (up to 12 characters) on the front panel |
| `clear_display_text` | action |  |  | Clear the text message on the front-panel display |
| `set_temperature_unit` | set | `units` (string)<br>`channels` (string) |  | Select the temperature units (Celsius, Fahrenheit, Kelvin) on the specified channels |
| `set_function` | set | `function` (string)<br>`channels` (string) |  | Select the measurement function on the specified channels (function name in quotes, e.g. FUNC "VOLT:DC") |
| `error_query` | query |  | string | read and clear one error from the error queue (up to 20 errors, FIFO) |

**Optional**

| Call | Kind | Arguments | Result | Description |
|---|---|---|---|---|
| `query_status_byte` | query |  | int | Read the Status Byte Register |
| `query_event_status_register` | query |  | int | Read and clear the Standard Event Status Register |
| `enable_event_status_register` | set | `value` (int) |  | Enable bits in the Standard Event Status Register enable register |
| `query_event_status_enable` | query |  | int | Read the Standard Event Status Register enable register |
| `enable_service_request_enable` | set | `value` (int) |  | Enable bits in the Service Request Enable register |
| `query_service_request_enable` | query |  | int | Read the Service Request Enable register |
| `set_operation_complete` | action |  |  | Set Operation Complete bit (bit 0) in the Standard Event Register at the end of the current scan |
| `wait_to_continue` | action |  |  | Wait-to-continue: prevent further commands until all pending operations complete |
| `set_power_on_status_clear` | set | `state` (string) |  | Power-on status clear: enable/disable clearing of enable registers at power-on |
| `input_impedance_auto` | set | `state` (string)<br>`channels` (string) |  | Enable/disable automatic input resistance (>10 GOhm on 100 mV, 1 V, 10 V ranges) for DC voltage measurements |
| `card_power_on` | set | `slot` (string) |  | Reset the module in the specified slot to its power-on state |
| `set_date` | set | `year` (int)<br>`month` (int)<br>`day` (int) |  | Set/query the instrument calendar (readings and alarms are stored with date) |
| `set_time` | set | `hour` (int)<br>`minute` (int)<br>`second` (float) |  | Set/query the instrument time-of-day clock |
| `query_scan_start_time` | query |  | string | Return the time and date at the start of the most recent scan (yyyy,mm,dd,hh,mm,ss.sss) |
| `set_interface` | set | `interface` (string) |  | Select the remote interface (34970A only: GPIB or RS-232; only one interface enabled at a time) |
| `query_line_frequency` | query |  | int | Return the power-line reference frequency used for NPLC integration (50 or 60) |
| `query_scpi_version` | query |  | string | Return the version of the SCPI standard with which the instrument complies (1994.0) |
| `query_alarm` | query |  | string | Read one alarm event from the alarm queue (read and delete, FIFO, up to 20 alarms) |
| `set_remote_lock` | action |  |  | Local lockout mode (all front panel keys disabled) |
| `instrument_dmm` | set | `state` (string) |  | Disable/enable the internal DMM (changing state issues a Factory Reset) |
| `query_dmm_installed` | query |  | int | Return 1 if the internal DMM is installed |
| `set_channel_delay_auto` | set | `state` (string)<br>`channels` (string) |  | Enable/disable automatic channel delay on the specified channels |
| `set_four_wire` | set | `state` (string)<br>`channels` (string) |  | Configure the specified channels for 4-wire external scanning without the internal DMM (34901A/34902A only) |
| `configure_digital_byte` | set | `channels` (string) |  | Configure the instrument to scan the specified digital input channels (34907A) as byte data |
| `query_configuration` | query | `channels` (string) | string | Return the present function, range and resolution configuration on the specified channels |
| `measure_totalize` | query | `mode` (string)<br>`channels` (string) | float | Configure and measure totalizer count (34907A) |
| `measure_digital_byte` | query | `channels` (string) | int | Configure and measure digital input byte data (34907A) |
| `remove_readings` | query | `num_rdgs` (int) | string | Read and erase the specified number of readings from memory, starting with the oldest |
| `set_memory_threshold` | set | `num_rdgs` (int) |  | Set the number of readings that sets the Memory Threshold bit (bit 9) in the Standard Operation event register |
| `set_display` | set | `state` (string) |  | Disable/enable the front-panel display |
| `format_reading_alarm` | set | `state` (string) |  | Enable/disable the inclusion of alarm status information with retrieved readings |
| `format_reading_channel` | set | `mode` (string) |  | Enable/disable the inclusion of channel number information with retrieved readings |
| `format_reading_time` | set | `mode` (string) |  | Enable/disable the inclusion of a time stamp with retrieved readings |
| `format_reading_time_type` | set | `format` (string) |  | Select the time format for time stamps: absolute (time of day with date) or relative (seconds since start of scan) |
| `format_reading_unit` | set | `mode` (string) |  | Enable/disable the inclusion of measurement units (VDC, OHM, etc.) with retrieved readings |
| `set_alarm_mode` | set | `mode` (string) |  | Select the configuration of the four TTL alarm output lines: latch or track mode |
| `set_alarm_slope` | set | `edge` (string) |  | Select the slope of the pulse from the four TTL alarm outputs |
| `alarm_source` | set | `alarm` (int)<br>`channels` (string) |  | Assign one of four alarm numbers (1-4) to report any alarm conditions on the specified channels |
| `clear_alarms` | action |  |  | Clear all four alarm output lines |
| `clear_alarm` | set | `alarm` (int) |  | Clear the specified alarm output line |
| `set_voltage_range` | set | `range` (number_or_keyword, or MIN/MAX)<br>`channels` (string) |  | Set the DC voltage measurement range (100 mV to 300 V) |
| `set_voltage_range_auto` | set | `state` (string)<br>`channels` (string) |  | Enable/disable autoranging for DC voltage measurements |
| `set_voltage_resolution` | set | `resolution` (number_or_keyword, or MIN/MAX)<br>`channels` (string) |  | Set the DC voltage measurement resolution (setting resolution also sets integration time) |
| `set_voltage_nplc` | set | `plcs` (number_or_keyword, or MIN/MAX)<br>`channels` (string) |  | Set the integration time in number of power line cycles (PLCs) for DC voltage measurements |
| `set_voltage_aperture` | set | `time` (number_or_keyword, or MIN/MAX)<br>`channels` (string) |  | Enable the aperture mode and set the integration time in seconds for DC voltage measurements |
| `set_ac_voltage_range` | set | `range` (number_or_keyword, or MIN/MAX)<br>`channels` (string) |  | Set the AC voltage measurement range (100 mV to 300 V) |
| `set_ac_voltage_range_auto` | set | `state` (string)<br>`channels` (string) |  | Enable/disable autoranging for AC voltage measurements |
| `set_ac_bandwidth` | set | `filter` (number_or_keyword, or MIN/MAX)<br>`channels` (string) |  | Select the lowest expected input frequency (3, 20 or 200 Hz) to choose the AC filter for AC voltage measurements |
| `set_dc_current_range` | set | `range` (number_or_keyword, or MIN/MAX)<br>`channels` (string) |  | Set the DC current measurement range (10 mA to 1 A, ch 21/22 of 34901A/34902A) |
| `set_dc_current_range_auto` | set | `state` (string)<br>`channels` (string) |  | Enable/disable autoranging for DC current measurements |
| `set_dc_current_nplc` | set | `plcs` (number_or_keyword, or MIN/MAX)<br>`channels` (string) |  | Set the integration time in power line cycles for DC current measurements |
| `set_ac_current_range` | set | `range` (number_or_keyword, or MIN/MAX)<br>`channels` (string) |  | Set the AC current measurement range |
| `set_ac_current_range_auto` | set | `state` (string)<br>`channels` (string) |  | Enable/disable autoranging for AC current measurements |
| `set_ac_current_bandwidth` | set | `filter` (number_or_keyword, or MIN/MAX)<br>`channels` (string) |  | Select the lowest expected input frequency (3, 20 or 200 Hz) to choose the AC filter for AC current measurements |
| `set_resistance_range` | set | `range` (number_or_keyword, or MIN/MAX)<br>`channels` (string) |  | Set the 2-wire resistance measurement range |
| `set_resistance_range_auto` | set | `state` (string)<br>`channels` (string) |  | Enable/disable autoranging for 2-wire resistance measurements |
| `set_resistance_nplc` | set | `plcs` (number_or_keyword, or MIN/MAX)<br>`channels` (string) |  | Set the integration time in power line cycles for 2-wire resistance measurements |
| `set_resistance_resolution` | set | `resolution` (number_or_keyword, or MIN/MAX)<br>`channels` (string) |  | Set the 2-wire resistance measurement resolution in ohms |
| `set_fresistance_range` | set | `range` (number_or_keyword, or MIN/MAX)<br>`channels` (string) |  | Set the 4-wire resistance measurement range |
| `set_fresistance_range_auto` | set | `state` (string)<br>`channels` (string) |  | Enable/disable autoranging for 4-wire resistance measurements |
| `set_fresistance_nplc` | set | `plcs` (number_or_keyword, or MIN/MAX)<br>`channels` (string) |  | Set the integration time in power line cycles for 4-wire resistance measurements |
| `set_fresistance_resolution` | set | `resolution` (number_or_keyword, or MIN/MAX)<br>`channels` (string) |  | Set the 4-wire resistance measurement resolution in ohms |
| `set_frequency_range_lower` | set | `frequency` (number_or_keyword, or MIN/MAX)<br>`channels` (string) |  | Set the lowest expected input frequency (3 to 300,000 Hz) for frequency measurements |
| `set_frequency_aperture` | set | `seconds` (number_or_keyword, or MIN/MAX)<br>`channels` (string) |  | Set the aperture time in seconds for frequency measurements |
| `set_period_aperture` | set | `seconds` (number_or_keyword, or MIN/MAX)<br>`channels` (string) |  | Set the aperture time in seconds (default 100 ms) for period measurements |
| `set_temperature_nplc` | set | `plcs` (number_or_keyword, or MIN/MAX)<br>`channels` (string) |  | Set the integration time in power line cycles for temperature measurements |
| `set_temperature_aperture` | set | `seconds` (number_or_keyword, or MIN/MAX/DEF)<br>`channels` (string) |  | Enable the aperture mode and set the integration time in seconds for temperature measurements |
| `query_reference_junction` | query | `channels` (string) | float | Return the internal reference junction temperature |
| `set_temperature_transducer_type` | set | `type` (string)<br>`channels` (string) |  | Select the temperature transducer type: TCouple, RTD, FRTD or THERmistor |
| `set_tc_type` | set | `type` (string)<br>`channels` (string) |  | Select the thermocouple type (B, E, J, K, N, R, S, T) for temperature measurements |
| `set_rtd_type` | set | `type` (int)<br>`channels` (string) |  | Select the RTD type (85 or 91: 0.00385 or 0.00391 alpha) for temperature measurements |
| `set_frtd_type` | set | `type` (int)<br>`channels` (string) |  | Select the FRTD type (85 or 91) for temperature measurements |
| `set_thermistor_type` | set | `type` (int)<br>`channels` (string) |  | Select the thermistor type (2252, 5000 or 10000 ohms) for temperature measurements |
| `set_tc_rjunction` | set | `temperature` (number_or_keyword, or MIN/MAX)<br>`channels` (string) |  | Set the thermocouple reference junction temperature in Celsius |
| `set_tc_rjunction_type` | set | `type` (string)<br>`channels` (string) |  | Select the thermocouple reference junction type (fixed or internal) |
| `set_tc_check` | set | `state` (string)<br>`channels` (string) |  | Enable/disable the thermocouple open-check function |
| `query_digital_data` | query | `channels` (string) | int | Configure the specified channels as inputs and read an 8-bit byte or 16-bit word digital pattern (34907A) |
| `set_zero_auto` | set | `mode` (string)<br>`channels` (string) |  | Enable/disable the autozero mode on the specified channels |
| `set_totalize_type` | set | `mode` (string)<br>`channels` (string) |  | Select the totalizer mode (read or read-and-reset) on the specified channels (34907A) |
| `set_totalize_slope` | set | `edge` (string)<br>`channels` (string) |  | Configure the specified totalizer channels to count on the rising or falling edge (34907A) |
| `totalize_clear` | set | `channels` (string) |  | Clear the totalizer count on the specified channels (34907A) |
| `totalize_start` | set | `channels` (string) |  | Start the totalizer counting on the specified channels (34907A) |
| `totalize_stop` | set | `channels` (string) |  | Stop the totalizer counting on the specified channels (34907A) |
| `query_totalize_data` | query | `channels` (string) | int | Read the totalizer count on the specified channels (34907A) |
| `query_average` | query | `channels` (string) | float | Return the average (arithmetic mean) of readings on the specified channels |
| `query_average_min` | query | `channels` (string) | float | Return the minimum reading on the specified channels |
| `query_average_max` | query | `channels` (string) | float | Return the maximum reading on the specified channels |
| `query_average_count` | query | `channels` (string) | int | Return the number of readings taken on the specified channels |
| `query_average_ptpeak` | query | `channels` (string) | float | Return the peak-to-peak value of readings on the specified channels |
| `clear_average` | set | `channels` (string) |  | Clear all statistical (average) data on the specified channels |
| `set_lower_limit` | set | `lo_limit` (float)<br>`channels` (string) |  | Set the lower alarm limit on the specified channels |
| `set_lower_limit_state` | set | `mode` (string)<br>`channels` (string) |  | Enable/disable the lower alarm limit on the specified channels |
| `set_upper_limit` | set | `hi_limit` (float)<br>`channels` (string) |  | Set the upper alarm limit on the specified channels |
| `set_upper_limit_state` | set | `mode` (string)<br>`channels` (string) |  | Enable/disable the upper alarm limit on the specified channels |
| `set_scale_gain` | set | `gain` (float)<br>`channels` (string) |  | Set the Mx+B scaling gain on the specified channels |
| `set_scale_offset` | set | `offset` (float)<br>`channels` (string) |  | Set the Mx+B scaling offset on the specified channels |
| `null_offset` | set | `channels` (string) |  | Set the Mx+B scaling offset to the present reading on the specified channels |
| `set_scale_state` | set | `state` (string)<br>`channels` (string) |  | Enable/disable Mx+B scaling on the specified channels |
| `set_scale_unit` | set | `quoted_string` (string)<br>`channels` (string) |  | Set the Mx+B scaling measurement label (up to 3 characters) |
| `compare_data` | set | `data` (int)<br>`channels` (string) |  | Set the digital compare data pattern on the specified channels (34907A) |
| `compare_mask` | set | `mask` (int)<br>`channels` (string) |  | Set the digital compare mask on the specified channels (34907A) |
| `compare_state` | set | `state` (string)<br>`channels` (string) |  | Enable/disable the digital compare mode on the specified channels (34907A) |
| `compare_type` | set | `mode` (string)<br>`channels` (string) |  | Select the digital compare mode: EQUal or NEQual (34907A) |
| `query_alarm_condition` | query |  | int | Read the condition register for the Alarm Register group (uses only bit 4) |
| `enable_alarm_status` | set | `enable_val` (int) |  | Enable bits in the enable register for the Alarm Register group |
| `query_alarm_event` | query |  | int | Read and clear the event register for the Alarm Register group |
| `query_operation_condition` | query |  | int | Read the condition register for the Standard Operation Register group |
| `enable_operation_status` | set | `enable_val` (int) |  | Enable bits in the enable register for the Standard Operation Register group |
| `query_operation_event` | query |  | int | Read and clear the event register for the Standard Operation Register group |
| `query_questionable_condition` | query |  | int | Read the condition register for the Questionable Data Register group |
| `enable_questionable_status` | set | `enable_val` (int) |  | Enable bits in the enable register for the Questionable Data Register group |
| `query_questionable_event` | query |  | int | Read and clear the event register for the Questionable Data Register group |
| `status_preset` | action |  |  | Preset all status registers to a known state |
| `digital_output` | set | `data` (int)<br>`channels` (string) |  | Write an 8-bit byte or 16-bit word digital pattern to the specified digital I/O channels (34907A) |
| `query_digital_output_state` | query | `channels` (string) | int | Return the direction (input or output) of the specified digital I/O channels (34907A) |
| `set_analog_output` | set | `voltage` (float)<br>`channels` (string) |  | Set the analog output voltage (0 to +12 V) on the specified channels (34907A) |
| `operation_complete` | action |  |  | set the OPC bit when all pending operations complete |
| `set_trigger_delay` | set | `seconds` (number_or_keyword, or MIN/MAX/DEF) |  | delay between the trigger and the first channel of the scan, in seconds |
| `set_internal_dmm` | set | `state` (string) |  | enable/disable the internal DMM (the instrument issues a factory reset when the state changes) |
| `set_rtd_resistance` | set | `ohms` (float, ohm, 0.., default 100)<br>`channels` (string) |  | nominal resistance (Ro) of the 2-wire RTD on the specified channels; shared with the 4-wire RTD |
| `set_frtd_resistance` | set | `ohms` (float, ohm, 0.., default 100)<br>`channels` (string) |  | nominal resistance (Ro) of the 4-wire RTD on the specified channels; shared with the 2-wire RTD |

<!-- END GENERATED dataloggers_series -->

<!-- BEGIN GENERATED switch_units_series -->
### 3.6 Switch units (`switch_units_series`)

Generated from `schema/switch_unit.json` — do not edit this section by hand. 17 mandatory and 67 optional calls.

Logical calls of switch/control units (relay multiplexers and matrices, digital I/O cards). Channels use the form of the instrument (Agilent 3499A: slot digit + 2-digit channel, e.g. 101,105 or 100:107). Based on one manual (Agilent 3499A/B/C): the mandatory set is routing, scanning and the IEEE 488.2 basics.

**Mandatory**

| Call | Kind | Arguments | Result | Description |
|---|---|---|---|---|
| `identification_query` | query |  | string | identification query |
| `reset` | action |  |  | reset (clears system memory, digital config and error queue) |
| `clear_status` | action |  |  | clear event registers, status byte and error queue |
| `error_query` | query |  | string | query error queue (FIFO, max 10 entries) |
| `select_channels` | set | `channels` (string) |  | set scan list (switch channels, digital bits or stored setups; up to 200 entries) |
| `close_channel` | set | `channels` (string) |  | close the specified channels (relays); channels in the instrument form, e.g. 101,105 or 100:107 |
| `open_channels` | set | `channels` (string) |  | open the specified channels (relays) |
| `query_channel_closed_state` | query | `channels` (string) | string | closed state of the specified channels (1 = closed, 0 = open, comma separated in channel order) |
| `monitor_channel` | set | `channel` (string) |  | monitor a slot/channel/port, or -1 to disable (tree relays s98/s99 cannot be monitored) |
| `initiate_scan` | action |  |  | start a scanning cycle (always required to leave idle state) |
| `abort_scan` | action |  |  | abort a scan in progress (last channel stays closed; scan cannot resume) |
| `query_scan_size` | query |  | int | number of channels in the scan list |
| `set_trigger_source` | set | `source` (string) |  | trigger layer trigger source (channel advance) |
| `trigger_bus` | action |  |  | software trigger (BUS source in arm/trigger layer) |
| `set_channel_delay` | set | `seconds` (float)<br>`channels` (string) |  | delay (0 to 99999.999 s, 1 ms resolution) between the close of each listed channel of the scan list and the next operation |
| `set_local` | action |  |  | RS-232 only: local mode, all front-panel keys functional |
| `set_remote` | action |  |  | RS-232 only: remote mode, most front-panel keys disabled |

**Optional**

| Call | Kind | Arguments | Result | Description |
|---|---|---|---|---|
| `self_test` | query |  | int | self test (takes seconds, hangs the bus) |
| `query_status_byte` | query |  | int | query status byte register |
| `query_event_status_register` | query |  | int | query standard event register |
| `enable_event_status_register` | set | `value` (int) |  | set standard event enable mask |
| `query_event_status_enable` | query |  | int | query standard event enable mask |
| `enable_service_request` | set | `value` (int) |  | set service request enable mask |
| `query_service_request_enable` | query |  | int | query service request enable mask |
| `operation_complete` | action |  |  | set Operation Complete bit in Standard Event Register when done |
| `operation_complete_query` | query |  | int | returns +1 when pending operations complete |
| `wait_operation_complete` | action |  |  | wait until all operations complete |
| `save_state` | set | `mem` (int) |  | save current setup to memory location |
| `recall_state` | set | `mem` (int) |  | recall a saved setup |
| `delete_state` | set | `mem` (string) |  | delete one or all stored states |
| `query_closed_channels` | query |  | string | query all closed relays on all installed modules |
| `query_channel_open_state` | query | `channels` (string) | string | returns 1 for open, 0 for closed, comma-separated |
| `query_scan_list` | query |  | string | query scan list as comma-separated channel list |
| `clear_scan_list` | action |  |  | clear the scan list (the space between SCAN and CLEar is part of the command) |
| `set_arm_source` | set | `source` (string) |  | arm layer trigger source (sweep start) |
| `query_arm_source` | query |  | string | query arm layer trigger source |
| `set_arm_count` | set | `count` (int) |  | number of sweeps of the scan list (MIN=1, MAX=99999, INFinity=-1) |
| `query_arm_count` | query |  | int | query number of sweeps |
| `set_arm_timer` | set | `seconds` (float) |  | sweep-to-sweep interval, 0.000..99999.999 s, 1 ms resolution |
| `query_arm_timer` | query |  | float | query sweep-to-sweep interval in seconds |
| `query_trigger_source` | query |  | string | query trigger layer trigger source |
| `set_trigger_timer` | set | `seconds` (float) |  | channel-to-channel interval, 0.000..99999.999 s, 1 ms resolution |
| `query_trigger_timer` | query |  | float | query channel-to-channel interval in seconds |
| `trigger_immediate` | action |  |  | software trigger for HOLD source |
| `set_channel_delay_all` | set | `seconds` (float) |  | one delay (0 to 99999.999 s) for all the channels of the scan list |
| `query_channel_delay` | query | `channels` (string) | string | delay per channel as comma-separated values |
| `set_external_trigger_source` | set | `slot` (int) |  | select external trigger lines (slot 0 = rear-panel mini-DIN, or slot of 44474A) |
| `query_external_trigger_source` | query |  | int | query external trigger source slot |
| `enable_external_trigger_output` | set | `state` (string) |  | enable/disable trigger-out pulse after each channel close during scan |
| `query_external_trigger_output` | query |  | int | query trigger-out state (0 disabled, 1 enabled) |
| `pair_cards` | set | `slot1` (int)<br>`slot2` (int) |  | pair two identical modules (slot1,slot2) or cancel with -1 |
| `query_card_pair` | query |  | string | returns 4 comma-separated slot numbers (0,0,0,0 if none paired) |
| `set_function` | set | `slot` (int)<br>`mode` (string) |  | set function mode of N2260A/N2266A 40-channel MUX |
| `query_function` | query | `slot` (int) | string | query function mode of N2260A/N2266A |
| `query_module_type` | query | `slot` (int) | string | query card type and serial number in slot |
| `reset_module` | set | `slot` (string) |  | reset module(s) to power-on state without resetting the mainframe |
| `query_scpi_version` | query |  | string | query SCPI version string |
| `set_system_mode` | set | `mode` (string) |  | select SCPI or HP3488A mode (mode change resets the instrument; wait 5 s) |
| `query_system_mode` | query |  | string | query system mode |
| `set_remote_lock` | action |  |  | RS-232 only: remote mode with all front-panel keys locked |
| `display_message` | set | `message` (string) |  | write message to front-panel display (max 13 chars) |
| `enable_display` | set | `state` (string) |  | turn front-panel display on/off (annunciators remain active) |
| `query_display_state` | query |  | int | query display state |
| `query_monitor` | query |  | string | query monitored slot/channel/port (-1 if inactive) |
| `query_relay_cycles` | query | `channels` (string) | string | query relay cycle counts of channels (comma-separated; -1 if unsupported) |
| `query_relay_cycles_max` | query | `slot` (int) | int | query maximum relay cycle count on module in slot |
| `clear_relay_cycles` | set | `channels` (string) |  | reset relay cycle counter(s) to zero |
| `read_register` | query | `slot` (int)<br>`register` (int) | int | read 8-bit register on 44475A breadboard module (register 4) |
| `write_register` | set | `slot` (int)<br>`register` (int)<br>`data` (int) |  | write 8-bit data to register on 44475A breadboard module (register 0) |
| `set_digital_mode` | set | `port` (string)<br>`mode` (int) |  | set handshake mode 1..5 of a DIO port (not for built-in port 090) |
| `query_digital_mode` | query | `port` (string) | int | query handshake mode of a DIO port |
| `set_digital_control_polarity` | set | `slot` (int)<br>`polarity` (string) |  | set PCTL control line polarity |
| `set_digital_flag_polarity` | set | `slot` (int)<br>`polarity` (string) |  | set PFLG flag line polarity |
| `set_digital_io_polarity` | set | `slot` (int)<br>`polarity` (string) |  | set I/O direction line polarity |
| `set_digital_port_polarity` | set | `port` (string)<br>`polarity` (string) |  | set data line polarity of a port (BYTE/WORD/LWORD optional) |
| `write_digital_bit` | set | `bit_port` (string)<br>`state` (int) |  | write 0/1 to a digital I/O bit |
| `read_digital_bit` | query | `bit_port` (string) | int | read a digital I/O bit |
| `write_digital_port` | set | `port` (string)<br>`data` (int) |  | write value to a port (built-in port 090 accepts 0..15) |
| `read_digital_port` | query | `port` (string) | int | read a port as integer |
| `query_operation_condition` | query |  | int | query Operation Condition register (bit0 waiting in trigger layer, bit1 arm layer, bit4 scan started) |
| `query_operation_event` | query |  | int | query Operation Event register (clears bits) |
| `set_operation_enable` | set | `unmask` (int) |  | set Operation Enable register mask (applicable values 1, 2, 16) |
| `query_operation_enable` | query |  | int | query Operation Enable register |
| `status_preset` | action |  |  | clear Operation Status enable register bits |

<!-- END GENERATED switch_units_series -->

The 3499A keeps its model id `DL_Agilent_3499A` so saved projects stay valid.

<!-- BEGIN GENERATED network_analyzers_series -->
### 3.7 Vector network analyzers (`network_analyzers_series`)

Generated from `schema/vna.json` — do not edit this section by hand. 9 mandatory and 7 optional calls.

Logical calls of vector network analyzers (VNA). PROVISIONAL: written from the manuals of the Zenko LiteVNA, the Siglent SNA/SHN series and the Rohde & Schwarz ZNB/ZNL (mandatory = documented in every manual of the category). Complex results are returned as arrays of real and imaginary parts. Calibration is a flow: calibration_begin, calibration_measure (once per standard), calibration_apply.

Logical types:

* `sparameter`: `S11`, `S21`, `S12`, `S22`
* `sparameter_list`: list of S-parameters
* `calibration_standard`: `OPEN`, `SHORT`, `LOAD`, `THRU`, `REFLECT`, `LINE`, `TRL_THRU`, `UNKNOWN_THRU`, `ISOLATION`, `ATTENUATION`, `NETWORK`
* `calibration_kind`: `ONE_PORT`, `TRANSMISSION_RESPONSE`, `TWO_PORT`, `REFLECTION_OPEN`, `REFLECTION_SHORT`, `TRANSMISSION_RESPONSE_BOTH`, `ENHANCED_RESPONSE`, `TWO_PORT_UNKNOWN_THRU`, `TOM`, `TSM`, `TRM`, `TRL`, `TNA`
* `sparameters`: dict with "frequency" (array, Hz), "parameters" ({name: {"real": array, "imaginary": array}} for each selected S-parameter) and "calibrated" (bool: the calibration of the application or of the instrument was applied)
* `calibration_data`: calibration of an instrument whose calibration is computed by the driver (LiteVNA): grid (start Hz, step Hz, points), reflection error terms and transmission reference, as lists of [real, imaginary]
* `calibration_kit`: values of a calibration kit with parasitics, for instruments that calibrate in software: open_c0 (fF), open_c1 (1e-27 F/Hz), open_c2 (1e-36), open_c3 (1e-45), short_l0 (pH), short_l1 (1e-24 H/Hz), short_l2 (1e-33), short_l3 (1e-42), open_delay, short_delay, thru_delay (ps), open_loss, short_loss, thru_loss (Gohm/s), open_z0, short_z0, thru_z0 (ohm); a missing value is ideal
* `sweep_type`: `LINEAR`, `LOG`

**Mandatory**

| Call | Kind | Arguments | Result | Description |
|---|---|---|---|---|
| `identification_query` | query |  | string | instrument identification (manufacturer, model, hardware and firmware) |
| `set_frequency_sweep` | action | `start_frequency` (float, Hz, 0..)<br>`stop_frequency` (float, Hz, 0..)<br>`points` (int, points, 1..) |  | linear frequency sweep from start to stop frequency with a number of points |
| `run_sweep` | action |  |  | start a sweep and discard the data of the previous one (read_sparameters then returns this sweep) |
| `read_sparameters` | query | `sparameters` (sparameter_list) | sparameters | sweep (when the instrument needs it) and read the frequencies and the complex values of the asked S-parameters |
| `calibration_begin` | action | `kind` (calibration_kind)<br>`port` (int, 1..)<br>`port2` (int, 1.., optional) |  | choose the calibration and the ports; the standards are then measured with calibration_measure |
| `calibration_measure` | action | `standard` (calibration_standard)<br>`port` (int, 1..)<br>`port2` (int, 1.., optional) |  | measure a calibration standard connected to the port(s) given to calibration_begin |
| `calibration_apply` | action |  |  | compute the calibration from the measured standards and use it for the next read_sparameters |
| `set_correction_state` | action | `state` (bool) |  | use (true) or bypass (false) the calibration in read_sparameters |
| `calibration_clear` | action |  |  | forget the measured standards and the calibration |

**Optional**

| Call | Kind | Arguments | Result | Description |
|---|---|---|---|---|
| `set_sweep_type` | action | `sweep_type` (sweep_type) |  | linear or logarithmic frequency sweep; call it after set_frequency_sweep, which sets a linear sweep |
| `calibration_ecal` | action | `kind` (calibration_kind)<br>`port` (int, 1..)<br>`port2` (int, 1.., optional) |  | calibrate with an electronic calibration unit (ECal, automatic calibration unit) connected to the test ports: one call, no standards to connect or measure, no calibration_apply afterwards. Only for the kinds a model lists in its ecal_kinds |
| `set_calibration_kit` | action | `kit` (calibration_kit) |  | the calibration kit used by the next calibration (OPEN capacitance, SHORT inductance, offset delays and losses, THRU delay); an instrument that has its kit defined in its own settings does not take it |
| `calibration_export` | query |  | calibration_data | the calibration computed by the driver, to save it with the project (only for instruments that do not keep it themselves) |
| `calibration_import` | action | `data` (calibration_data) |  | restore a calibration exported by calibration_export for the same frequency sweep |
| `set_source_power` | action | `value` (float, dBm) |  | test signal power |
| `set_if_bandwidth` | action | `value` (float, Hz, 0..) |  | IF (resolution) bandwidth |

<!-- END GENERATED network_analyzers_series -->

<!-- BEGIN GENERATED function_generators_series -->
### 3.8 Function generators (`function_generators_series`)

Generated from `schema/function_generator.json` — do not edit this section by hand. 5 mandatory and 5 optional calls.

Logical calls of function / arbitrary waveform generators (one or more output channels). The amplitude is the peak-to-peak value the instrument is set to produce; what the circuit under test sees also depends on the output load setting of the instrument, which the application does not change.

Logical types:

* `bool`: true / false
* `waveform_shape`: `SINE`, `SQUARE`, `TRIANGLE`, `RAMP`, `PULSE`, `NOISE`, `DC`, `ARBITRARY`

**Mandatory**

| Call | Kind | Arguments | Result | Description |
|---|---|---|---|---|
| `identification_query` | query |  | string | identification string (*IDN?) |
| `set_frequency` | set | `channel_number` (int, 1.., default 1, optional)<br>`value` (float, Hz, 0..) |  | frequency of the waveform of an output |
| `set_amplitude` | set | `channel_number` (int, 1.., default 1, optional)<br>`value` (float, Vpp, 0..) |  | peak-to-peak amplitude of an output |
| `set_offset` | set | `channel_number` (int, 1.., default 1, optional)<br>`value` (float, V) |  | DC offset of an output |
| `set_waveform_shape` | set | `channel_number` (int, 1.., default 1, optional)<br>`shape` (waveform_shape) |  | waveform of an output |

**Optional**

| Call | Kind | Arguments | Result | Description |
|---|---|---|---|---|
| `reset` | action |  |  | restore factory defaults (*RST); some generators (Rigol DG1000) document no reset |
| `set_output_state` | set | `channel_number` (int, 1.., default 1, optional)<br>`state` (bool) |  | switch an output on or off; a measurement that needs it switches the outputs off before it starts and when it ends, also after an error. Some generators (Agilent 33120A) have no output switch in their command set |
| `clear_status` | action |  |  | clear status registers (*CLS) |
| `error_query` | query |  | string | read and clear the oldest error |
| `set_remote` | action |  |  | enter remote mode (serial connections of some generators need it) |

<!-- END GENERATED function_generators_series -->

<!-- BEGIN GENERATED rf_signal_generators_series -->
### 3.9 RF signal generators (`rf_signal_generators_series`)

Generated from `schema/rf_signal_generator.json` — do not edit this section by hand. 10 mandatory and 17 optional calls.

Logical calls of RF signal generators (a carrier with a frequency in Hz and a power in dBm, with or without modulation). The application sets the carrier and the output; the modulation formats are added later. Based on the Keysight X-Series (EXG and MXG) manuals.

Logical types:

* `bool`: true / false
* `modulation_kind`: `AM`, `FM`, `PM`, `PULSE`
* `modulation_source`: `INTERNAL`, `INTERNAL_2`, `EXTERNAL`
* `modulation_shape`: `SINE`, `TRIANGLE`, `SQUARE`
* `coupling`: `AC`, `DC`

**Mandatory**

| Call | Kind | Arguments | Result | Description |
|---|---|---|---|---|
| `identification_query` | query |  | string | identification string (*IDN?) |
| `reset` | action |  |  | restore the factory defaults (*RST): the RF output goes off |
| `clear_status` | action |  |  | clear the status registers and the event queue (*CLS) |
| `error_query` | query |  | string | read and clear the oldest error of the error queue |
| `set_frequency` | set | `value` (float, Hz, 0..) |  | carrier (CW) frequency; the range depends on the model and on its options |
| `query_frequency` | query |  | float | carrier (CW) frequency |
| `set_power_level` | set | `value` (float, dBm) |  | RF output power level (the level of the RF connector, with the attenuator included); the range depends on the model and on its options |
| `query_power_level` | query |  | float | RF output power level |
| `set_output_state` | set | `state` (bool) |  | switch the RF output on or off (the factory state is off) |
| `query_output_state` | query |  | bool | state of the RF output (true = on) |

**Optional**

| Call | Kind | Arguments | Result | Description |
|---|---|---|---|---|
| `set_modulation_output_state` | set | `state` (bool) |  | switch on or off the modulation of the RF output as a whole (the modulation formats keep their own on/off setting) |
| `query_modulation_output_state` | query |  | bool | state of the modulation of the RF output (true = on) |
| `set_modulation_state` | set | `kind` (modulation_kind)<br>`state` (bool) |  | switch one modulation format on or off (the RF output carries it only if the modulation of the output as a whole, set_modulation_output_state, is on) |
| `query_modulation_state` | query | `kind` (modulation_kind) | bool | state of one modulation format (true = on) |
| `set_modulation_source` | set | `kind` (modulation_kind)<br>`source` (modulation_source) |  | source of the modulating signal of an AM, FM or PM modulation (a single source at a time) |
| `set_modulation_rate` | set | `kind` (modulation_kind)<br>`value` (float, Hz, 0..)<br>`source` (modulation_source, default INTERNAL, optional) |  | frequency of an internal modulating generator of an AM, FM or PM modulation |
| `query_modulation_rate` | query | `kind` (modulation_kind)<br>`source` (modulation_source, default INTERNAL, optional) | float | frequency of an internal modulating generator |
| `set_modulation_waveform` | set | `kind` (modulation_kind)<br>`shape` (modulation_shape) |  | waveform of the second internal modulating generator of an AM, FM or PM modulation (the manuals document it for that generator) |
| `set_modulation_external_coupling` | set | `kind` (modulation_kind)<br>`coupling` (coupling) |  | coupling of the external input of an AM, FM or PM modulation |
| `set_am_depth` | set | `value` (float, %, 0..) |  | depth of the amplitude modulation, in percent |
| `query_am_depth` | query |  | float | depth of the amplitude modulation, in percent |
| `set_fm_deviation` | set | `value` (float, Hz, 0..) |  | peak deviation of the frequency modulation |
| `query_fm_deviation` | query |  | float | peak deviation of the frequency modulation |
| `set_pm_deviation` | set | `value` (float, rad, 0..) |  | peak deviation of the phase modulation |
| `query_pm_deviation` | query |  | float | peak deviation of the phase modulation |
| `operation_complete_query` | query |  | int | operation complete: returns 1 when the pending operations are finished (*OPC?) |
| `self_test` | query |  | int | run the instrument self test (*TST?); 0 = pass |

<!-- END GENERATED rf_signal_generators_series -->

<!-- BEGIN GENERATED spectrum_analyzers_series -->
### 3.10 Spectrum analyzers (`spectrum_analyzers_series`)

Generated from `schema/spectrum_analyzer.json` — do not edit this section by hand. 19 mandatory and 20 optional calls.

Logical calls of spectrum analyzers (swept and real-time): the frequency axis, the bandwidths, the amplitude, the sweep, the traces and the markers. Frequencies are in Hz, the amplitude in the unit of the instrument (dBm by default). Based on the Rigol DSA800 and RSA3000 and the Siglent SSA3000X Plus programming guides.

Logical types:

* `bool`: true / false
* `detector`: `POSITIVE`, `NEGATIVE`, `SAMPLE`, `NORMAL`, `AVERAGE`, `RMS`, `QUASI_PEAK`
* `trace_mode`: `WRITE`, `MAX_HOLD`, `MIN_HOLD`, `AVERAGE`, `VIEW`, `BLANK`
* `power_unit`: `DBM`, `DBMV`, `DBUV`, `V`, `W`
* `float_list`: list of numbers (the points of a trace, from the start to the stop frequency)

**Mandatory**

| Call | Kind | Arguments | Result | Description |
|---|---|---|---|---|
| `identification_query` | query |  | string | identification string (*IDN?) |
| `reset` | action |  |  | restore the factory state (*RST) |
| `set_center_frequency` | set | `value` (float, Hz, 0..) |  | set the center frequency |
| `set_span` | set | `value` (float, Hz, 0..) |  | set the frequency span (0 = zero span, the x axis becomes time) |
| `set_start_frequency` | set | `value` (float, Hz, 0..) |  | set the start frequency |
| `set_stop_frequency` | set | `value` (float, Hz, 0..) |  | set the stop frequency |
| `set_resolution_bandwidth` | set | `value` (float, Hz, 0..) |  | resolution bandwidth (RBW); the instrument takes the nearest value it has (1-3-10 steps) |
| `set_video_bandwidth` | set | `value` (float, Hz, 0..) |  | video bandwidth (VBW); the instrument takes the nearest value it has |
| `set_reference_level` | set | `value` (float) |  | reference level (the top of the screen), in the current amplitude unit (dBm by default) |
| `set_input_attenuation` | set | `value` (float, dB, 0..) |  | input attenuator, in dB (an integer on the models that have 1 dB or 5 dB steps) |
| `set_sweep_time` | set | `value` (float, s, 0..) |  | sweep time |
| `set_sweep_continuous` | set | `state` (bool) |  | continuous sweep (true) or single sweep (false) |
| `initiate_sweep` | action |  |  | start a sweep (in single sweep mode: one sweep); the readings are valid when it is done (operation_complete_query) |
| `read_trace` | query | `trace_number` (int, 1.., default 1, optional) | float_list | the points of a trace as numbers, in the amplitude unit, from the start to the stop frequency (the instrument is told to answer in ASCII first) |
| `set_marker_state` | set | `marker_number` (int, 1.., default 1, optional)<br>`state` (bool) |  | marker on or off (a marker that is switched on is a normal marker) |
| `set_marker_frequency` | set | `marker_number` (int, 1.., default 1, optional)<br>`value` (float, Hz, 0..) |  | place the marker at a frequency |
| `query_marker_frequency` | query | `marker_number` (int, 1.., default 1, optional) | float, Hz | frequency of the marker |
| `query_marker_amplitude` | query | `marker_number` (int, 1.., default 1, optional) | float | amplitude at the marker, in the current amplitude unit |
| `marker_peak_search` | action | `marker_number` (int, 1.., default 1, optional) |  | put the marker on the highest peak of its trace |

**Optional**

| Call | Kind | Arguments | Result | Description |
|---|---|---|---|---|
| `clear_status` | action |  |  | clear the status registers (*CLS) |
| `error_query` | query |  | string | read and clear the oldest error |
| `operation_complete_query` | query |  | int | 1 when the pending operations are finished (*OPC?) |
| `query_center_frequency` | query |  | float, Hz | the center frequency |
| `query_span` | query |  | float, Hz | the frequency span (0 = zero span, the x axis becomes time) |
| `query_start_frequency` | query |  | float, Hz | the start frequency |
| `query_stop_frequency` | query |  | float, Hz | the stop frequency |
| `set_full_span` | action |  |  | set the span to the whole frequency range of the instrument |
| `query_resolution_bandwidth` | query |  | float, Hz | resolution bandwidth |
| `set_resolution_bandwidth_auto` | set | `state` (bool) |  | automatic RBW (it follows the span) |
| `query_video_bandwidth` | query |  | float, Hz | video bandwidth |
| `set_video_bandwidth_auto` | set | `state` (bool) |  | automatic VBW |
| `query_reference_level` | query |  | float | reference level |
| `query_input_attenuation` | query |  | float, dB | input attenuator |
| `set_input_attenuation_auto` | set | `state` (bool) |  | automatic input attenuation |
| `query_sweep_time` | query |  | float, s | sweep time |
| `set_sweep_time_auto` | set | `state` (bool) |  | automatic sweep time |
| `set_detector` | set | `detector` (detector)<br>`trace_number` (int, 1.., default 1, optional) |  | detector of a trace; on the models with one detector for all the traces the trace number is ignored |
| `set_trace_mode` | set | `trace_number` (int, 1.., default 1, optional)<br>`mode` (trace_mode) |  | what a trace does with the new sweeps |
| `set_power_unit` | set | `unit` (power_unit) |  | unit of the amplitude axis, readings and reference level |

<!-- END GENERATED spectrum_analyzers_series -->

<!-- BEGIN GENERATED logic_analyzers_series -->
### 3.11 Logic analyzers (`logic_analyzers_series`)

Generated from `schema/logic_analyzer.json` — do not edit this section by hand. 12 mandatory and 6 optional calls.

Logical calls of logic analyzers (USB devices driven by an application driver: WeAct Logic Analyzer V2, Digilent Analog Discovery 2 digital inputs). The capture is one record: configure the sample rate, the record length and the trigger, start the capture, wait for the state DONE, read the samples. Channels are numbered from 1 (channel 1 is D0 / DIO 0). The samples of a record are packed in 16-bit words, see read_samples.

Logical types:

* `bool`: true / false
* `trigger_condition`: `NONE`, `RISING`, `FALLING`, `EITHER`, `HIGH`, `LOW`
* `capture_state`: `IDLE`, `ARMED`, `TRIGGERED`, `DONE`, `OVERRUN`
* `int_list`: list of integers (the samples of one channel: 0 or 1, in time order)

**Mandatory**

| Call | Kind | Arguments | Result | Description |
|---|---|---|---|---|
| `identification_query` | query |  | string | identification of the device: manufacturer, model and serial number (and the firmware version where the device gives it) |
| `reset` | action |  |  | stop a running capture and restore the default settings (the default sample rate, record length, no trigger, all the channels enabled) |
| `set_sample_rate` | set | `value` (float, Sa/s, 1..) |  | sample rate of the capture; a model uses the nearest rate it has not above the requested one, or refuses a rate outside its range (query_sample_rate gives the rate actually used) |
| `query_sample_rate` | query |  | float, Sa/s | sample rate actually used |
| `set_record_length` | set | `value` (int, points, 1..) |  | number of samples of one record (the pre-trigger samples included); a model with a limited buffer refuses a longer record |
| `query_record_length` | query |  | int, points | number of samples of one record |
| `set_trigger_condition` | set | `channel_number` (int, 1..)<br>`condition` (trigger_condition) |  | trigger condition of a channel (NONE removes it from the trigger) |
| `set_trigger_position` | set | `value` (int, points, 0..) |  | number of samples of the record that come before the trigger (the pre-trigger samples); 0 puts the trigger at the start of the record |
| `start_capture` | action |  |  | arm the capture (it starts at once if no channel is in the trigger); the call returns immediately, query_capture_state tells when the record is complete |
| `stop_capture` | action |  |  | stop the capture that is running; the samples already stored can still be read where the model keeps them |
| `query_capture_state` | query |  | capture_state | state of the capture |
| `read_samples` | query |  | binary | the samples of the record, one 16-bit word per sample in time order, as bytes in little-endian order: bit 0 of a word is channel 1, bit 15 is channel 16; a bit of a channel that is not enabled is 0. The record has the length given by query_record_length |

**Optional**

| Call | Kind | Arguments | Result | Description |
|---|---|---|---|---|
| `read_channel_samples` | query | `channel_number` (int, 1..) | int_list | the samples of one channel of the record as a list of 0 and 1, in time order (the same data as read_samples) |
| `set_channel_state` | set | `channel_number` (int, 1..)<br>`state` (bool) |  | enable or disable the capture of a channel; the models that capture 8 or 16 channels as a group use the highest enabled channel to choose the width |
| `set_threshold` | set | `value` (float, V, 0..) |  | input logic threshold, the voltage above which an input reads 1 |
| `query_threshold` | query |  | float, V | input logic threshold |
| `set_trigger_timeout` | set | `value` (float, s, 0..) |  | time after which the capture starts without a trigger (0 = wait for ever) |
| `query_maximum_sample_rate` | query |  | float, Sa/s | highest sample rate the device accepts with the current settings (the number of channels and the USB speed can change it) |

<!-- END GENERATED logic_analyzers_series -->

## 4. Translation layer (arguments and answers)

The same logical call has the same arguments and logical values for every brand; the library translates them for each instrument: `map` (argument values), `response_map` / `bool` / `split` / `as_list` (answers), `steps` (several commands), derived parameters (`from`, `expr`) and defaults. The format is described in `schema/README.md`.

## 5. Known gaps and legacy names

* **OWON ODP**: the manual does not document `*CLS`, `SYSTem:ERRor?` and `*TST?`. `clear_status`, `error_query` and `self_test` exist in the library but are **not confirmed by the manual** (to be verified on the instrument).
* **Agilent 34970A** (datalogger): tested on a real instrument over RS-232 (null-modem cable, 57600 baud, XON/XOFF): 38 of the 39 calls tried were accepted (the other, `fetch_readings`, needs fresh data) and the readings of the configured channels were correct in the application. It is no longer marked `experimental`. The 34972A (same series), DAQ970A and DAQ973A are still experimental.
* **Siglent SDS HD**: the programming guide documents only `*IDN`, `*OPC` and `*RST` as common commands. Tested on a real SDS824X HD (FW 4.8.12.1.1.6.5): `error_query` (`SYSTem:ERRor?` → `0,"No error"`) works and `clear_status` (`*CLS`) is accepted, so both are kept although the guide does not list them. `self_test` (`*TST?` → 0) also works. `query_trigger_mode` can answer `FTRIG` after a forced trigger; it is mapped to `FORCED`. Verified on the same instrument: `*IDN?`, `*OPC?`, trigger status and mode, timebase, vertical settings, sample rate, and the waveform transfer (`:WAVeform:PREamble?` is a 346-byte binary descriptor, `:WAVeform:DATA?` a binary block of 400 000 bytes = 10 divisions × 20 µs/div × 2 GSa/s).
* **Siglent SDS HD, applying a `.was` file** (tested on a real SDS824X HD): after `*RST` only CH1 is on, and the scope **ignores the settings of a channel that is off** (the scale of CH2 read back 1 V/div), so the application sends `set_channel_state` first, then `set_probe_attenuation` (`:CHANnel<n>:PROBe VALue,<ratio>`), then the scale. With that order CH2 turns on. Read back correctly: timebase, CH1 scale, trigger level and trigger mode. The trigger slope has no query call for this model: use `readback set_trigger_slope`.
* **Rigol DS1000Z**: the manual lists `RUN` as a trigger state without defining it; the library maps it to `ARMED` (to be verified).
* **Siglent SDS HD** `set_trigger_slope`: `EITHER` is mapped to `ALTernate`, which the guide describes as alternating edges.
* **Siglent SDS2000X HD** `set_acquisition_depth`: the table of memory depths is the union of the single-channel and dual-channel values of the guide.
* **Chroma 6330A** `set_mode`: the low range (`CCL`, `CRL`, `CPL`) is selected; the high range has no logical call yet.
* **Multimeters** (HP 3478A, Agilent 34401A): no instrument is available for testing. The library entries come from the manuals only and have never been run on a real instrument. Only calls that both manuals document and that are text commands are mandatory.
* **HP 3478A** bus messages: `read_measurement` is a `read` step (the 3478A talks when addressed, no command is sent). Device clear (`reset`), Group Execute Trigger (`trigger_bus`) and serial poll (`query_status_byte`) are GPIB bus messages, not text commands: the library has no entry for them until the executor can send bus messages. `set_resolution` of the 3478A selects digits, not a resolution in measurement units, so it is `set_display_digits`.
* **OWON ODP** `select_channel` uses `INST:NSEL` (numeric); by the convention of the other power supplies that should be `select_channel_numeric`. The by-name variant is `select_channel_named`.
* Legacy duplicates kept for compatibility: Tektronix `set_acquisition_mode` (same command as `set_acquisition_type`), HP E3631A `set_local_mode`/`set_remote_mode` (same commands as `set_local`/`set_remote`), TDK-Lambda GEN `set_local_remote`.

## 6. Model-specific commands

A series defines the calls shared by all its models (`common_scpi_commands`). When one model behaves slightly differently, the difference is written in that model's `scpi_commands`, keyed by the **same call name**. The software resolves the final command set of a model with `LoadInstruments.resolve_model_commands()` (also used by the remote panel), so the call names never change, only their definition.

Each entry of a model's `scpi_commands` has one of three forms:

| Form | Effect |
|---|---|
| a full definition (`"set"` and/or `"query"`, `"parameters"`) | **replaces** the series definition of that call |
| `null` | the call is **removed**: the model does not support it |
| `{"patch": {...}}` | the fields are **deep-merged** into the series definition (dicts are merged, lists and scalars replaced); use it to change only one syntax or one list of allowed values |

Examples (for a hypothetical model `X` whose memory depth allows other values and whose manual has no `force_trigger`):

```json
"scpi_commands": {
  "set_acquisition_depth": {
    "patch": { "parameters": { "depth": { "values": ["20k", "200k", "2M"] } } }
  },
  "set_trigger_holdoff": {
    "set": { "syntax": ":TRIGger:EDGE:HOLDoff {value}" },
    "query": { "syntax": ":TRIGger:EDGE:HOLDoff?", "return_type": "float" },
    "parameters": { "value": { "type": "float" } }
  },
  "force_trigger": null
}
```

Rules:
* Patching a call that the series does not define is ignored (a warning is logged); define the full call instead.
* Keep the parameter names of the series definition, so the software can fill the placeholders the same way on every model.
* A model-specific difference is written only when the model's manual documents it (rule 3 in section 1).
