# SCPI command name reference — instruments_lib.json

> **The canonical reference of the call names is [`COMMAND_NAMES.md`](../COMMAND_NAMES.md)**, generated from the schemas in `schema/`. This file is its companion: it shows, for each call, the SCPI syntax that each series uses, plus notes on the instruments. Every call name in the tables below must exist in a schema (a test checks it); the syntax column is written by hand and follows `instruments_lib.json`.

This document lists the **canonical call names** (`common_scpi_commands` and `scpi_commands` in `instruments_lib.json`) and what they refer to.

The software that uses this library must call the instruments through these names: **same operation = same name** (at least within the same category). The underlying SCPI syntax varies from manufacturer to manufacturer and is given per series.

## Naming conventions

- `snake_case` with a verb prefix: `set_*` (setting), `query_*` (state/configuration query), `read_*` (reading of a measurement), `enable_*` / `disable_*` (enabling/disabling protections), `clear_*`, `force_*`, `select_*`, `trigger_*`
- Parameters use `{placeholder}` templates (e.g. `{value}`, `{channel_number}`)
- Same name in different series = same logical operation, but the SCPI syntax can (and normally must) differ
- **Intentional** differences between categories: `set_voltage`/`set_current` (power supplies) vs `set_voltage_level`/`set_current_level` (loads), `output_on`/`output_off` (power supplies) vs `load_on`/`load_off` (loads)

## Series abbreviations

| Abbreviation | Series | Category |
|---|---|---|
| OWON ODP | OWON_ODP_Series | Power supplies |
| K. E36300 | Keysight_E36300_Series | Power supplies |
| TDK GEN | TDK_Lambda_GEN_Series | Power supplies |
| R&S HMP | Rohde_Schwarz_HMP_Series | Power supplies |
| HP E3631A | HP_E3631A_Series | Power supplies |
| HP 6034A | HP_6030_Series | Power supplies |
| K. 3497X | Keysight_3497X_Series | Dataloggers |
| K. DAQ97x | Keysight_DAQ97x_Series | Dataloggers |
| A. 3499A | Agilent_3499A_Series | Switch units (`switch_units_series`) |
| HP 3478A | HP_3478A_Series | Multimeters |
| A. 34401A | Agilent_34401A_Series | Multimeters |
| Tek MSO5 | Tektronix_5_Series_MSO | Oscilloscopes |
| Rigol DS1000Z | Rigol_DS1000Z_Series | Oscilloscopes |
| Rigol DHO | Rigol_DHO800_DHO900_Series | Oscilloscopes |
| Rigol MSO5000 | Rigol_MSO5000_Series | Oscilloscopes |
| GW Instek GDS-1000B | GWInstek_GDS1000B_Series | Oscilloscopes |
| Sig. SDS HD | Siglent_SDS_HD_Series | Oscilloscopes |
| Chroma 6330A | Chroma_6330A_Series | Loads |
| K. EL4900 | Keysight_EL4900_Series | Loads |
| Sig. SDL1000X | Siglent_SDL1000X_E_Series | Loads |
| AD2 scope | Digilent_AnalogDiscovery_Scope_Series | Oscilloscopes |
| AD2 generator | Digilent_AnalogDiscovery_Series | Function generators (`function_generators_series`) |
| Rigol DG1000 | Rigol_DG1000_Series | Function generators |
| Rigol DG1000Z | Rigol_DG1000Z_Series | Function generators |
| A. 33120A | Agilent_33120A_Series | Function generators |
| Keysight EXG | Keysight_EXG_Series | RF signal generators (`rf_signal_generators_series`) |
| Rigol DSA800 | Rigol_DSA800_Series | Spectrum analyzers (`spectrum_analyzers_series`) |
| Rigol RSA3000 | Rigol_RSA3000_Series | Spectrum analyzers |
| Siglent SSA3000X Plus | Siglent_SSA3000X_Plus_Series | Spectrum analyzers |
| AD2 logic analyzer | Digilent_AnalogDiscovery_Logic_Series | Logic analyzers (`logic_analyzers_series`) |
| WeAct Logic Analyzer V2 | WeAct_LogicAnalyzer_V2_Series | Logic analyzers |
| Keysight MXG | Keysight_MXG_Series | RF signal generators |
| LiteVNA | Zenko_LiteVNA_Series | Network analyzers (`network_analyzers_series`) |
| Sig. SNA | Siglent_SNA_Series | Network analyzers |
| R&S ZN / ZV | Rohde_Schwarz_ZNx_Series, Rohde_Schwarz_ZVx_Series | Network analyzers |

## Common commands (IEEE-488.2 and status)

> **HP 3478A exception**: pre-IEEE-488.2 instrument — no `*RST`/`*IDN?`/`*CLS` commands. The corresponding functions use `CLEAR` (reset), `E` (errors, 2 octal digits), `K` (clear status), `SPOLL` (status byte), `GET` (trigger).

| Key | Description | SCPI syntax per series | Return type |
|---|---|---|---|
| `reset` | Instrument reset | `*RST` (all except HP 3478A, which uses `CLEAR`) | — |
| `clear_status` | Clear status registers | `*CLS` (all except HP 3478A, which uses `K`) | — |
| `identification_query` | Instrument identification | `*IDN?` (all except HP 3478A — it has no IDN) | string |
| `error_query` | Reads the error queue | `SYST:ERR?` (OWON, K. E36300, K. 3497X); `SYSTem:ERRor?` (TDK GEN, R&S HMP, A. 34401A, A. 3499A, Rigol, Sig. SDS HD); `EVMsg?` (Tek MSO5 — the SYSTem group does not exist); `E` (HP 3478A — 2 octal digits) | string |
| `self_test` | Self test | `*TST?` (all except Chroma, EL4900, HP 3478A) | int |
| `query_status_byte` | Status byte | `*STB?` (K. 3497X, Rigol, Chroma); `SPOLL` (HP 3478A) | int |
| `query_event_status_register` | Event status register | `*ESR?` (K. 3497X, Rigol, Chroma) | int |
| `enable_event_status_register` | Enables ESR bits | `*ESE {value}` (K. 3497X, Rigol, Chroma) | — |
| `query_event_status_enable` | Reads the ESE mask | `*ESE?` (K. 3497X, Rigol, Chroma) | int |
| `operation_complete_query` | Operation complete | `*OPC?` (Sig. SDS HD) | int |

## Power supplies (PSU)

### Voltage / current

| Key | Description | SCPI syntax per series | Return type |
|---|---|---|---|
| `set_voltage` | Sets the output voltage (selected channel) | `VOLT {value}` (OWON, K. E36300, TDK GEN, R&S HMP); `APPLy {output},{voltage}` (HP E3631A, output P6V/P25V/N25V) | — |
| `set_current` | Sets the current limit (selected channel) | `CURR {value}` (OWON, K. E36300, TDK GEN, R&S HMP); `APPLy {output},{voltage},{current}` (HP E3631A) | — |
| `read_voltage` | Measures the output voltage | `MEAS:VOLT?` (OWON, TDK GEN, R&S HMP); `MEAS:VOLT? CH{channel_number}` (K. E36300); `MEASure:VOLTage:DC?` (HP E3631A, selected channel) | float |
| `read_current` | Measures the output current | `MEAS:CURR?` (OWON, TDK GEN, R&S HMP); `MEAS:CURR? CH{channel_number}` (K. E36300); `MEASure:CURRent:DC?` (HP E3631A) | float |
| `read_power` | Measures the output power | `MEAS:POW?` (OWON) | float |
| `read_programmed_voltage` | Reads the programmed voltage | `VOLT?` (TDK GEN, R&S HMP); `APPLy? {output}` (HP E3631A) | float |
| `read_programmed_current` | Reads the programmed current | `CURR?` (TDK GEN, R&S HMP) | float |

### Output

| Key | Description | SCPI syntax per series | Return type |
|---|---|---|---|
| `output_on` | Turns the output on | `OUTP ON` (OWON, K. E36300, R&S HMP); `OUTPut:STATe ON` (TDK GEN); `OUTPut:STATe ON` (HP E3631A) | — |
| `output_off` | Turns the output off | `OUTP OFF` (OWON, K. E36300, R&S HMP); `OUTPut:STATe OFF` (TDK GEN); `OUTPut:STATe OFF` (HP E3631A) | — |
| `output_state_query` | Output state | `OUTP?` (OWON); `OUTPut?` (TDK GEN, R&S HMP, HP E3631A) | int (0/1) |

### Channels

| Key | Description | SCPI syntax per series | Return type |
|---|---|---|---|
| `select_channel` | Selects a channel by name | `INST:NSEL {channel_number}` (OWON); `INST:SEL CH{channel_number}` (K. E36300); `INST:SEL OUT{channel_number}` (R&S HMP); `INSTrument:SELect {output}` (HP E3631A: P6V, P25V, N25V) | — |
| `select_channel_numeric` | Selects a channel by number | `INST:NSEL {channel_number}` (K. E36300, query `INST:NSEL?`); `INSTrument:NSELect {channel_number}` (HP E3631A) | — |
| `query_selected_channel` | Selected channel | `INST:SEL?` (R&S HMP); `INSTrument:SELect?` (HP E3631A) | string |

### Other PSU functions

| Key | Description | SCPI syntax per series | Return type |
|---|---|---|---|
| `apply` | Sets voltage and current together | `APPL CH{channel_number}, {voltage}, {current}` (K. E36300, query `APPL? CH{channel_number}`); `APPLy {output},{voltage},{current}` (HP E3631A, query `APPLy? {output}`) | string |
| `set_local_remote` | Switches between local and remote | `SYSTem:SET {mode}` (TDK GEN, query `SYSTem:SET?`) | int |
| `set_ovp_level` | OVP threshold | `VOLT:PROTection:LEVel {value}` (TDK GEN, query `VOLT:PROTection:LEVel?`) | float |
| `query_ovp_tripped` | OVP trip state | `VOLT:PROTection:TRIPped?` (TDK GEN) | int |

> **Note on the HP 6034A** (pre-IEEE-488.2, HP-IB only): its language is single letters, sent as one write each. `set_voltage` is `P<value>V` then `G`, `set_current` is `C<value>A` then `G` (the supply stores the values and implements them at `G`), `output_on` is `R` and `output_off` is `S` (disable, 0 V). `read_voltage` and `read_current` send `T` and read the answer `<status><V|A><number>` (`N` normal, `L` limit mode, `F` fault): the supply reads only the quantity it does not regulate, so `read_current` works in voltage mode (the default) and `read_voltage` in current mode; the other one is refused. There is no `*IDN?`, no reset by text command (device clear is a bus message), no output state query and no remote/local commands: those calls are optional in the schema. The soft voltage and current limits (`U<value>V`, `U<value>A`) are not mapped yet.

## Electronic loads (EL)

### Input / mode

| Key | Description | SCPI syntax per series | Return type |
|---|---|---|---|
| `load_on` | Turns the load on | `LOAD ON` (Chroma); `INP\|OUTP ON` (K. EL4900); `INPut ON` (Sig. SDL1000X, query `INPut?`) | — |
| `load_off` | Turns the load off | `LOAD OFF` (Chroma); `INP\|OUTP OFF` (K. EL4900); `INPut OFF` (Sig. SDL1000X) | — |
| `query_input_state` | Input state | `LOAD?` (Chroma); `INP?` (K. EL4900) | int (0/1) |
| `set_mode` | Selects the operating mode | `MODE {mode}` (Chroma); `FUNC\|MODE {mode}` (K. EL4900: CURRent, VOLTage, POWer, RESistance, CVCC, CRCC, CVCR, AUTO); `FUNC {mode}` (Sig. SDL1000X: CURRent, VOLTage, POWer, RESistance, LED) | — |
| `query_mode` | Active mode | `MODE?` (Chroma) | string |
| `short` | Shorts the input | `INP\|OUTP:SHORt ON` (K. EL4900) | — |
| `open` | Opens the input | `INP\|OUTP:SHORt OFF` (K. EL4900) | — |
| `query_short_state` | Short state | `INP:SHORt?` (K. EL4900) | int (0/1) |

### Levels

| Key | Description | SCPI syntax per series | Return type |
|---|---|---|---|
| `set_current_level` | Current level | `CURR:STAT:L1 {value}` (Chroma, query `CURR:STAT:L1?`); `CURR {value}` (K. EL4900, Sig. SDL1000X) | float |
| `set_voltage_level` | Voltage level | `VOLT:L1 {value}` (Chroma, query `VOLT:L1?`); `VOLT {value}` (K. EL4900, Sig. SDL1000X) | float |
| `set_power_level` | Power level | `POW:STAT:L1 {value}` (Chroma, query `POW:STAT:L1?`); `POW {value}` (K. EL4900, Sig. SDL1000X) | float |
| `set_resistance_level` | Resistance level | `RES:L1 {value}` (Chroma, query `RES:L1?`); `RES {value}` (K. EL4900, Sig. SDL1000X) | float |

### Measurements

| Key | Description | SCPI syntax per series | Return type |
|---|---|---|---|
| `read_voltage` | Measures the input voltage | `MEAS:VOLT?` (Chroma, K. EL4900, Sig. SDL1000X) | float |
| `read_current` | Measures the input current | `MEAS:CURR?` (Chroma, K. EL4900, Sig. SDL1000X) | float |
| `read_power` | Measures the input power | `MEAS:POW?` (Chroma, K. EL4900, Sig. SDL1000X) | float |

### Slew rate

| Key | Description | SCPI syntax | Return type |
|---|---|---|---|
| `set_current_slew_rate` | Current slew rate (positive) | `CURR:SLEW {value}` (K. EL4900) | — |
| `set_current_slew_rate_neg` | Current slew rate (negative) | `CURR:SLEW:NEG {value}` (K. EL4900) | — |
| `set_voltage_slew_rate` | Voltage slew rate (positive) | `VOLT:SLEW {value}` (K. EL4900) | — |
| `set_voltage_slew_rate_neg` | Voltage slew rate (negative) | `VOLT:SLEW:NEG {value}` (K. EL4900) | — |

### Protections

| Key | Description | SCPI syntax | Return type |
|---|---|---|---|
| `enable_ovp` / `disable_ovp` | Enables/disables OVP | `VOLT:PROT:STAT ON/OFF` (K. EL4900) | — |
| `set_ovp_level` | OVP threshold | `VOLT:PROT {value}` (K. EL4900) | — |
| `enable_ocp` / `disable_ocp` | Enables/disables OCP | `CURR:PROT:STAT ON/OFF` (K. EL4900) | — |
| `set_ocp_level` | OCP threshold | `CURR:PROT {value}` (K. EL4900) | — |
| `enable_opp` / `disable_opp` | Enables/disables OPP | `POW:PROT:STAT ON/OFF` (K. EL4900) | — |
| `set_opp_level` | OPP threshold | `POW:PROT {value}` (K. EL4900) | — |
| `enable_ucp` / `disable_ucp` | Enables/disables UCP | `CURR:UND:PROT:STAT ON/OFF` (K. EL4900) | — |
| `set_ucp_level` | UCP threshold | `CURR:UND:PROT {value}` (K. EL4900) | — |
| `enable_uvp` / `disable_uvp` | Enables/disables UVP | `VOLT:UND:PROT:STAT ON/OFF` (K. EL4900) | — |
| `set_uvp_level` | UVP threshold | `VOLT:UND:PROT {value}` (K. EL4900) | — |
| `clear_protection_fault` | Clears the protection fault | `INP\|OUTP:PROTection:CLEar` (K. EL4900) | — |

### Channels / dynamic

| Key | Description | SCPI syntax | Return type |
|---|---|---|---|
| `select_channel` | Selects the channel/slot | `CHAN {channel_number}` (Chroma, query `CHAN?`) | int |
| `set_dynamic_level_high` | Dynamic high level | `CURR:DYN:L1 {value}` (Chroma, model) | — |
| `set_dynamic_level_low` | Dynamic low level | `CURR:DYN:L2 {value}` (Chroma, model) | — |

## Dataloggers (DL)

| Key | Description | SCPI syntax | Return type |
|---|---|---|---|
| `select_channels` | Selects the scan list | `ROUT:SCAN (@{channels})` (K. 3497X); `ROUTe:SCAN (@{channels})` (A. 3499A, `@snn` format) | — |
| `close_channel` | Closes one or more channels | `ROUT:CLOSe (@{channels})` (K. 3497X); `ROUTe:CLOSe (@{channels})` (A. 3499A) | — |
| `open_channels` | Opens the channels | `ROUT:OPEN (@{channels})` (K. 3497X); `ROUTe:OPEN (@{channels})` (A. 3499A) | — |
| `initiate_scan` | Starts the scan | `INITiate` (K. 3497X); `ROUTe:SCAN INITiate` (A. 3499A) | — |
| `read_scan` | Starts the scan and reads the measurements | `READ?` (K. 3497X — do not use with a BUS trigger, it causes a deadlock) | string |
| `fetch_readings` | Reads the measurements of the last scan | `FETCh?` (K. 3497X) | string |
| `set_trigger_source` | Trigger source | `TRIG:SOUR {source}` (K. 3497X: BUS, IMMediate, EXTernal, TIMer, ALARm1..4); `TRIGger:SOURce {source}` (A. 3499A: IMMediate, BUS, EXternal, TTLTrg0..2, STIMulus) | — |
| `set_trigger_count` | Number of triggers | `TRIG:COUN {count}` (K. 3497X). **Does NOT exist on the 3499A** (use `ARM:COUNt`) | — |
| `set_arm_count` | Number of arms of the 3499A | `ARM:COUNt {count}` (A. 3499A, only one: e.g. 1..99999, MAX, INFinity) | — |
| `trigger_bus` | Bus trigger | `*TRG` (K. 3497X, A. 3499A) | — |
| `configure_dc_voltage` | Configures a DCV measurement on the channels | `CONF:VOLT:DC {range},{resolution},(@{channels})` (K. 3497X) | — |
| `measure_dc_voltage` | Immediate DCV measurement | `MEAS:VOLT:DC? {range},{resolution},(@{channels})` (K. 3497X) | float |
| `set_voltage_range` | DCV measurement range | `SENS:VOLT:DC:RANG {range},(@{channels})` (K. 3497X) | — |

> **Note on the K. 3497X series** (models 34970A and 34972A): 172 commands checked against the dedicated manual (34970A/72A Command Reference): subsystems CALCulate (AVERage/LIMit/SCALe/COMPare), DATA (POINts?, REMove?, LAST?), DISPlay, FORMat:READing (ALARm/CHANnel/TIME/UNIT), OUTPut:ALARm*, ROUTe (CLOSe:EXCLusive, CHANnel:ADVance, MONitor), SOURce (34907A), UNIT:TEMPerature, TRIGger:TIMer. 3-digit channel format `(@101:120)`. `READ?` does not accept a scan list (34972A only).

> **Note on the K. DAQ97x series** (DAQ970A and DAQ973A): the channel settings the 34970A/34972A have are available with the same logical calls and arguments, built from the *DAQ970A/DAQ973A Programming Guide*: `set_voltage_nplc`, `set_dc_current_nplc`, `set_resistance_nplc`, `set_fresistance_nplc` (`plcs`, `channels`), `set_voltage_range`, `set_dc_current_range`, `set_resistance_range`, `set_fresistance_range` (`range`, `channels`), `input_impedance_auto` (`state`, `channels`, DC voltage), `null_offset`, `set_scale_state` and `set_scale_offset` (the mX+B scaling: `CALC:SCAL:OFFS:NULL`, `CALC:SCAL:STAT`, `CALC:SCAL:OFFS`). Differences from the 34970A/34972A that the manual states:
> - The integration times are 0.001, 0.002, 0.006, 0.02, 0.06, 0.2, 1, 2, 10, 20, 100 and 200 PLC, default 10 (34970A: 0.02 to 200, default 1). Only the whole cycles (1, 2, 10, 20, 100, 200) reject the line frequency.
> - The fixed ranges are 100 mV to 300 V (DC voltage), 1 µA to 1 A (DC current) and 100 Ω to 1 GΩ (resistance, shared by the 2-wire and 4-wire measurements). A fixed range disables autoranging.
> - The input impedance command is `[SENSe:]VOLTage[:DC]:IMPedance:AUTO` (there is no `INPut:IMPedance:AUTO`); the default is OFF (10 MΩ on every range) and `CONFigure` and `MEASure?` select OFF.
> - **Autozero** is per function (`VOLT:DC:ZERO:AUTO`, `CURR:DC:ZERO:AUTO`, `RES:ZERO:AUTO`, shared with `FRES`), accepts only `OFF` and `ON` (the 34970A `SENS:ZERO:AUTO` also has `ONCE`), and is `ON` by default. `CONFigure` and `MEASure?` turn it OFF when the integration time is less than 1 PLC. With autozero OFF the instrument keeps the last zero measurement and takes a new one when the function, the range or the integration time changes. There is no logical `set_zero_auto` for this series yet, because the command depends on the function.
> - The DC current inputs are channels 21 and 22 of the DAQM901A only (the 34970A entry says 34901A/34902A); the entries no longer restrict the channels to slot 1, so a list such as `121,122` or `221` is accepted.
> - `CONFigure` and `MEASure?` reset the mX+B scaling (gain 1, offset 0) and turn it off; so does a change of the measurement function. Set the offset (`null_offset`, then `set_scale_state ON`) after `CONFigure`, and read the channels through the scan list (`select_channels` + `read_scan`) so that nothing configures them again. The scaling function defaults to `SCALe` (mX+B); it is not supported in the DMM digitize mode.
> - Readings through the multiplexer need the internal DMM enabled (`set_internal_dmm`).

> **Temperature on the K. 3497X and K. DAQ97x series**: `configure_temperature` and `measure_temperature` take `probe_type` (`TCouple`, `RTD` 2-wire, `FRTD` 4-wire, `THERmistor`; the DAQ970A/973A also has `FTHermistor`, 4-wire), `type` and `resolution`. The sensor `type` is a thermocouple letter (`B`, `E`, `J`, `K`, `N`, `R`, `S`, `T`), an RTD **alpha** (`85` = 0.00385; the 34970A/34972A also has `91` = 0.00391; the DAQ970A/973A only `85`) or a thermistor resistance at 25 °C (`2252`, `5000`, `10000`); it is not the nominal resistance. The 34970A/34972A command has the fixed third parameter `1` (`CONF:TEMP RTD,85,1,DEF,(@103)`), the DAQ one has not. The integration time of the temperature channels is `set_temperature_nplc` (`plcs`, `channels`; the DAQ970A/973A list is 0.001 to 200 PLC, as for the other functions). The **nominal resistance of an RTD** (R0 at 0 °C) is `set_rtd_resistance` (2-wire) and `set_frtd_resistance` (4-wire), argument `ohms`, default 100 (a PT1000 needs 1000): `SENS:TEMP:TRAN:RTD:RES:REF {ohms},(@{channels})` and the same with `FRTD`; the 2-wire and 4-wire values are shared (setting one changes the other). The 34970A/34972A accepts 49 to 2100 ohm, the DAQ970A/973A 100 or 1000 ohm (±1 %), DAQM901A, DAQM902A and DAQM908A only. Set it after `CONFigure`.

> **Note on the 3499A**: switching/scanning mainframe **without a measurement engine** — no `MEASure?`/`FETCh?`/`READ?` commands; measurements are made on an external device.

## Multimeters (MTR)

### Function and range

| Key | Description | SCPI syntax per series | Return type |
|---|---|---|---|
| `set_function` | Selects the measurement function | `F{function}` (HP 3478A: F1=DC volts, F2=AC volts, F3=2-wire Ω, F4=4-wire Ω, F5=DC current, F6=AC current, F7=extended Ω); `FUNCtion "{function}"` (A. 34401A: DCV, ACV, DCI, ACI, RES, FRES, FREQ, PER, CONT, DIOD) | — |
| `query_function` | Current function | `FUNCtion?` (A. 34401A) | string |
| `set_range` | Measurement range (the smallest range that holds the value) | `R{range_code}` (HP 3478A: R-2 = 30 mV, R-1 = 0.3 V, R0 = 3 V, R1 = 30 V … R7 = 30 MΩ); `{function}:RANGe {range}` (A. 34401A, active function) | — |
| `set_auto_range` | Auto range | `RA` (HP 3478A; turning it off is done with `set_range`); `{function}:RANGe:AUTO {state}` (A. 34401A) | — |
| `set_resolution` | Resolution (A. 34401A) | `{function}:RESolution {resolution}` (A. 34401A) | — |
| `set_display_digits` | Digits displayed (HP 3478A only: it selects digits, not a resolution in measurement units) | `N{digits}` (HP 3478A: N3..N5 = 3½..5½ digits) | — |
| `set_measurement_rate` | Measurement rate | `{function}:NPLCycles {nplc}` (A. 34401A: 0.02..100) | — |

### Measurement

| Key | Description | SCPI syntax per series | Return type |
|---|---|---|---|
| `read_measurement` | Reads the measurement | no command on the HP 3478A: it talks when addressed (a `read` step, 13-byte ASCII); `READ?` (A. 34401A) | float |
| `measure_dc_voltage` | Immediate DCV measurement | `MEASure:VOLTage:DC? {range},{resolution}` (A. 34401A) | float |
| `measure_ac_voltage` | Immediate ACV measurement | `MEASure:VOLTage:AC? {range},{resolution}` (A. 34401A) | float |
| `measure_dc_current` | Immediate DCI measurement | `MEASure:CURRent:DC? {range},{resolution}` (A. 34401A) | float |
| `measure_ac_current` | Immediate ACI measurement | `MEASure:CURRent:AC? {range},{resolution}` (A. 34401A) | float |
| `measure_resistance` | Immediate Ω measurement | `MEASure:RESistance? {range},{resolution}` (A. 34401A) | float |
| `measure_resistance_4wire` | 4-wire Ω measurement | `MEASure:FRESistance? {range},{resolution}` (A. 34401A) | float |
| `measure_frequency` | Frequency measurement | `MEASure:FREQuency? {range},{resolution}` (A. 34401A) | float |
| `measure_period` | Period measurement | `MEASure:PERiod? {range},{resolution}` (A. 34401A) | float |
| `measure_continuity` | Continuity | `MEASure:CONTinuity?` (A. 34401A) | float |
| `measure_diode` | Diode test | `MEASure:DIODe?` (A. 34401A) | float |
| `fetch_readings` | Measurements from the last trigger | `FETCh?` (A. 34401A) | string |
| `query_reading_count` | Number of readings in memory | `DATA:POINts?` (A. 34401A) | int |

### Configuration and status

| Key | Description | SCPI syntax per series | Return type |
|---|---|---|---|
| `set_trigger_source` | Trigger source | `T{source}` (HP 3478A: T1 = internal, T2 = external, T4 = Group Execute Trigger, i.e. `BUS`); `TRIGger:SOURce {source}` (A. 34401A: BUS, IMMediate, EXTernal) | — |
| `trigger_bus` | Bus trigger | `*TRG` (A. 34401A). The HP 3478A's Group Execute Trigger is an HP-IB bus message, not a text command: not available yet | — |
| `set_autozero` | Autozero | `Z{autozero}` (HP 3478A: Z0=off, Z1=on); `SENSe:ZERO:AUTO {mode}` (A. 34401A) | — |
| `clear_status` | Clear status registers | `K` (HP 3478A); `*CLS` (A. 34401A) | — |
| `error_query` | Last error | `E` (HP 3478A — 2 octal digits); `SYSTem:ERRor?` (A. 34401A) | string |
| `query_status_byte` | Status byte | `*STB?` (A. 34401A). The HP 3478A's serial poll is an HP-IB bus message, not a text command: not available yet | int |
| `reset` | Instrument reset | `*RST` (A. 34401A). The HP 3478A's device clear is an HP-IB bus message, not a text command: not available yet | — |
| `set_math_function` | Math function | `CALCulate:FUNCtion {function}` (A. 34401A: NULL, DB, DBM, AVERage, LIMit — one at a time) | — |
| `set_sample_count` | Readings per trigger | `SAMPle:COUNt {count}` (A. 34401A) | — |
| `initiate_measurement` | Starts the triggered measurement | `INITiate` (A. 34401A) | — |
| `query_scpi_version` | SCPI version | `SYSTem:VERSion?` (A. 34401A) | string |

> **Note on the 3478A**: pre-IEEE-488.2 — classic HP command language, no `*IDN?`/`*RST`/SCPI. It is reached over HP-IB only. Its reset, Group Execute Trigger and serial poll are bus messages, which the library does not send yet. The 3478A manual in the repository is the service manual (scanned, no text).
>
> **Note on the 34401A**: the `measure_*` and `configure_*` calls take a number or `MIN`/`MAX`/`DEF` for range and resolution (default `DEF`), as in the manual.

## Oscilloscopes (OSC)

### Automatic setup

| Key | Description | SCPI syntax per series | Return type |
|---|---|---|---|
| `auto_setup` | Automatic setup | `AUTOSet EXECute` (Tek MSO5); `:AUToscale` (Rigol DS1000Z, MSO5000); `:AUToset` (Rigol DHO, Sig. SDS HD) | — |

### Channels

| Key | Description | SCPI syntax per series | Return type |
|---|---|---|---|
| `set_channel_coupling` | Channel coupling | `CH{channel_number}:COUPling {coupling_type}` (Tek: DC, AC, DCREJ); `:CHANnel{channel_number}:COUPling {coupling_type}` (Rigol, Sig.: AC, DC, GND) | — |
| `set_channel_scale` | Vertical scale | `CH{channel_number}:SCAle {value}` (Tek); `:CHANnel{channel_number}:SCALe {value}` (Rigol, Sig.) | — |
| `set_channel_offset` | Vertical offset | `CH{channel_number}:OFFSet {value}` (Tek); `:CHANnel{channel_number}:OFFSet {value}` (Rigol, Sig.) | — |
| `query_channel_scale` | Current vertical scale | `CH{channel_number}:SCAle?` (Tek); `:CHANnel{channel_number}:SCALe?` (Rigol, Sig.) | float |
| `query_channel_offset` | Current vertical offset | `CH{channel_number}:OFFSet?` (Tek); `:CHANnel{channel_number}:OFFSet?` (Rigol, Sig.) | float |

### Timebase

| Key | Description | SCPI syntax per series | Return type |
|---|---|---|---|
| `set_timebase_scale` | Horizontal scale | `HORizontal:MODE:SCAle {value}` (Tek); `:TIMebase:SCALe {value}` (Rigol, Sig.) | — |
| `query_timebase_scale` | Current horizontal scale | `HORizontal:MODE:SCAle?` (Tek); `:TIMebase:SCALe?` (Rigol, Sig.) | float |
| `set_timebase_delay` | Timebase delay | `:TIMebase:DELay {value}` (Sig. SDS HD) | — |
| `set_horizontal_mode` | Horizontal mode | `HORizontal:MODE {mode}` (Tek: AUTO, MANual) | — |

### Trigger

| Key | Description | SCPI syntax per series | Return type |
|---|---|---|---|
| `set_trigger_mode` | Trigger mode | `TRIGger:A:MODE {mode}` (Tek: AUTO, NORMal); `:TRIGger:MODE {mode}` (Rigol, Sig.) | — |
| `set_trigger_source` | Trigger source | `TRIGger:A:EDGE:SOUrce CH{channel_number}` (Tek); `:TRIGger:EDGE:SOURce CHAN{channel_number}` (Rigol); `:TRIGger:EDGE:SOURce C{channel_number}` (Sig.) | — |
| `set_trigger_slope` | Trigger slope | `TRIGger:A:EDGE:SLOpe {slope}` (Tek: RISe, FALL, EITher); `:TRIGger:EDGe:SLOPe {slope}` (Rigol: POSitive, NEGative, RFALl); `:TRIGger:EDGE:SLOPe {slope}` (Sig.: RISing, FALLing, ALTernate) | string (query) |
| `set_trigger_level` | Trigger level | `TRIGger:A:LEVel:CH{channel_number} {value}` (Tek); `:TRIGger:EDGE:LEVel {value}` (Rigol, Sig.) | — |
| `query_trigger_level` | Current trigger level | `TRIGger:A:LEVel:CH{channel_number}?` (Tek); `:TRIGger:EDGE:LEVel?` (Rigol, Sig.) | float |
| `set_trigger_type` | Trigger type | `TRIGger:A:TYPe {type}` (Tek: EDGE, WIDth, TIMEOut, RUNt, WINdow, LOGIc, SETHold, TRANsition, BUS) | — |
| `force_trigger` | Forces a trigger | `TRIGger FORCe` (Tek); `:TFORce` (Rigol) | — |
| `query_trigger_status` | Trigger/acquisition state | `:TRIGger:STATus?` (Rigol: TD, WAIT, RUN, AUTO, STOP) | string |

### Acquisition

| Key | Description | SCPI syntax per series | Return type |
|---|---|---|---|
| `run_acquisition` | Starts the acquisition | `ACQuire:STATE RUN` (Tek); `:RUN` (Rigol); `:TRIGger:RUN` (Sig.) | — |
| `stop_acquisition` | Stops the acquisition | `ACQuire:STATE STOP` (Tek); `:STOP` (Rigol); `:TRIGger:STOP` (Sig.) | — |
| `acquire_single` | Single-shot acquisition | `ACQuire:STATE RUN;*OPC` (Tek — requires `set_acquisition_stop_after SEQuence`); `:SINGle` (Rigol); `:TRIGger:MODE SINGle` (Sig.) | — |
| `set_acquisition_mode` | Sampling mode | `ACQuire:MODe {mode}` (Tek: SAMple, PEAKdetect, HIRes, AVErage, ENVelope) | — |
| `set_acquisition_stop_after` | Behaviour at the end of the sequence | `ACQuire:STOPAfter {mode}` (Tek: RUNSTop, SEQuence) | — |
| `set_acquisition_depth` | Memory depth | `:ACQuire:MDEPth {value}` (Rigol, query `:ACQuire:MDEPth?`); `:ACQuire:MDEPth {depth}` (Sig.) | int |

### Waveform

| Key | Description | SCPI syntax per series | Return type |
|---|---|---|---|
| `set_waveform_source` | Waveform data source | `DATa:SOUrce CH{channel_number}` (Tek, query `DATa:SOUrce?`); `:WAVeform:SOURce CHAN{channel_number}` (Rigol); `:WAVeform:SOURce C{channel_number}` (Sig.) | string |
| `set_waveform_format` | Waveform data format | `:WAVeform:FORMat {format_type}` (Rigol: ASCii, BYTE, WORD); `:WAVeform:WIDTh {format_type}` (Sig.: BYTE, WORD) | — |
| `query_waveform_preamble` | Waveform preamble | `WFMOutpre?` (Tek); `:WAVeform:PREamble?` (Rigol, Sig.) | string (CSV) |
| `query_waveform_data` | Waveform data | `CURVe?` (Tek — binary with a `#9` header); `:WAVeform:DATA?` (Rigol, Sig.) | string (binary/ASCII) |
| `query_waveform_all` | Preamble + data together | `WAVFrm?` (Tek) | string |

## Channel IDs (not standardized!)

Channels do not have uniform IDs: always check the series before using them.

| Manufacturer | Channel ID | Example |
|---|---|---|
| OWON | Numeric | `1`, `2`, `3` |
| Keysight (PSU) | `CH` + number | `CH1`, `CH2`, `CH3` |
| HP E3631A | Numeric + output identifier | `1`/`2`/`3`, selected with `INSTrument:SELect P6V|P25V|N25V` |
| Keysight (datalogger) | String range (slot + 3-digit channel) | `"101:120"` → `(@101:120)` |
| Agilent 3499A | `@snn` format (slot + 2-digit channel) | `"100:107"` → `(@100:107)` |
| HP/Agilent multimeters | Single channel (no channel parameter) | — |
| R&S | `OUT` + number | `OUT1`..`OUT4` |
| Tektronix | `CH` + number | `CH1`..`CH8` |
| Siglent | `C` + number | `C1`..`C4` |
| TDK-Lambda | `CH1` (single channel) | `CH1` |
| Digilent Analog Discovery 2 (scope and generator) | `CH1`, `CH2` (two inputs; two outputs W1 and W2 on the board) | `CH1` |
| Rigol DG1000 and DG1000Z (generator) | channel number 1 or 2 (a command suffix, no `CH` prefix in the library) | `1`, `2` |
| Agilent 33120A (generator) | single channel | `CH1` |

## Function generators (FGEN)

The logical calls and their SCPI syntax per series are in [COMMAND_NAMES.md](../COMMAND_NAMES.md), section 3.8 (generated from `schema/function_generator.json`). The Rigol DG1000Z (DG1022Z, DG1032Z, DG1062Z) uses `:SOURce[<n>]` and `:OUTPut[<n>]` (no suffix for channel 1, `2` for channel 2). `set_amplitude` sends `:SOURce[<n>]:VOLTage:UNIT VPP` first, then the amplitude; `TRIANGLE` is the ramp with a 50 % symmetry and `RAMP` the ramp with a 100 % symmetry (the percentage of the period the ramp rises); `ARBITRARY` is `USER`. The frequency limits depend on the waveform (a square wave is limited to 25 MHz); the instrument sets the nearest limit when a value is out of range. Points that are specific to the Analog Discovery 2:

- `set_amplitude` takes the **peak-to-peak** voltage. The driver sends half of it to the SDK (`PEAK_PER_VPP` = 0.5). Measured on an oscilloscope: 1 Vpp set gives 1.02 Vpp, 5 Vpp set gives 5.05 Vpp.
- The range of the amplitude (0.02 to 10 Vpp) and of the offset (±5 V) come from the device, not from the library: a value outside them is refused as `CALL-002`.
- `PULSE` and `ARBITRARY` waveforms are not handled; `set_waveform_shape` refuses them.
- `set_output_state` **without** `channel_number` starts all the channels that were given a setting through the driver with one start of the whole generator, so W1 and W2 start in phase (under 1° of spread over 10 starts; with one start per channel the spread was about 300°). With a `channel_number` only that channel changes. Without a channel and nothing configured, the first channel is used.

## RF signal generators (RFGEN)

The logical calls are in [COMMAND_NAMES.md](../COMMAND_NAMES.md), section 3.9, generated from `schema/rf_signal_generator.json`. The Keysight EXG (N5171B analog, N5172B vector) and MXG (N5181B analog, N5182B vector) share one SCPI command set. Their commands come from the *X-Series Signal Generators Programming Compatibility Guide* and the *Programming Guide*; the complete SCPI command reference is a separate document that is not in the repository, so only what those two document is covered: the carrier, the output, and the analog modulation (AM, FM, PM, pulse on/off). I/Q and digital modulation (N5172B, N5182B), sweeps, the pulse parameters and the low-frequency output are not covered yet.

| Key | Description | SCPI syntax | Return type |
|---|---|---|---|
| `set_frequency` | Carrier (CW) frequency, in Hz | `FREQuency:CW {value} Hz` | — |
| `query_frequency` | CW frequency | `FREQuency:CW?` | float |
| `set_power_level` | RF output level, in dBm | `POWer:AMPLitude {value} dBm` | — |
| `query_power_level` | RF output level | `POWer:AMPLitude?` | float |
| `set_output_state` | RF output on/off (off after `*RST`) | `OUTPut:STATe ON\|OFF` | — |
| `query_output_state` | RF output state | `OUTPut:STATe?` | int (0/1) → bool |
| `set_modulation_output_state` | Modulation of the output as a whole | `OUTPut:MODulation:STATe ON\|OFF` | — |
| `set_modulation_state` / `query_modulation_state` | One modulation on/off (`kind` AM, FM, PM, PULSE) | `AM\|FM\|PM\|PULM:STATe ON\|OFF` | int (0/1) → bool |
| `set_modulation_source` | Source of the modulating signal (`INTERNAL`, `INTERNAL_2`, `EXTERNAL`) | `AM\|FM\|PM:SOURce INTernal\|INTernal2\|EXTernal` (one source at a time) | — |
| `set_modulation_rate` / `query_modulation_rate` | Frequency of an internal modulating generator, in Hz (`source` `INTERNAL` by default, or `INTERNAL_2`) | `AM\|FM\|PM:INTernal[2]:FREQuency {value} Hz` | float |
| `set_modulation_waveform` | Waveform of the second internal generator (`SINE`, `TRIANGLE`, `SQUARE`) | `AM\|FM\|PM:INTernal2:FUNCtion:SHAPe` | — |
| `set_modulation_external_coupling` | Coupling of the external input (`AC`, `DC`) | `AM\|FM\|PM:EXTernal:COUPling` | — |
| `set_am_depth` / `query_am_depth` | AM depth, in percent | `AM:DEPTh {value} PCT` | float |
| `set_fm_deviation` / `query_fm_deviation` | FM peak deviation, in Hz | `FM:DEViation {value} Hz` | float |
| `set_pm_deviation` / `query_pm_deviation` | PM peak deviation, in radians | `PM:DEViation {value} RAD` | float |

Frequency range (data sheets): 9 kHz to 3 GHz (option 503) or 6 GHz (option 506), 7.2 GHz with option 506 + FRQ; the N5171B also has option 501 (1 GHz). Power: +19 to −144 dBm, +30 to −144 dBm with option 1EA. The library entries use the standard top values (6 GHz, +19 dBm); the instrument refuses a value its options do not allow. Transport: VXI-11 or sockets on port 5025 (LAN), USB-TMC, GPIB. The N5171B was tested on the real instrument from the remote control panel of the application (the signal and the modulation worked as expected); the N5172B, N5181B and N5182B share its command set and are supported without being tried individually: none of the four is experimental.

## Spectrum analyzers (SA)

The logical calls are in [COMMAND_NAMES.md](../COMMAND_NAMES.md), section 3.10, generated from `schema/spectrum_analyzer.json`: the frequency axis (`set_center_frequency`, `set_span`, `set_start_frequency`, `set_stop_frequency`, with the queries), the bandwidths (`set_resolution_bandwidth`, `set_video_bandwidth` and their auto switches), the amplitude (`set_reference_level`, `set_input_attenuation`, `set_power_unit`), the sweep (`set_sweep_time`, `set_sweep_continuous`, `initiate_sweep`), the traces (`set_detector`, `set_trace_mode`, `read_trace`) and the markers (`set_marker_state`, `set_marker_frequency`, `query_marker_frequency`, `query_marker_amplitude`, `marker_peak_search`). They were checked in the programming guides of the Rigol DSA800 and RSA3000 and of the Siglent SSA3000X Plus.

| Key | Rigol DSA800 | Rigol RSA3000 | Siglent SSA3000X Plus |
|---|---|---|---|
| `set_resolution_bandwidth` | `:SENSe:BANDwidth:RESolution` (10 Hz to 1 MHz) | `:SENSe:BANDwidth:RESolution` (10 Hz to 3 MHz; settable in the general purpose mode only) | `:SENSe:BWIDth:RESolution` (1 Hz to 1 MHz) |
| `set_input_attenuation` | `:SENSe:POWer:RF:ATTenuation` (0 to 30 dB) | the same (0 to 50 dB) | the same (0 to 51 dB) |
| `set_detector` | `:SENSe:DETector:FUNCtion` (one detector for all traces) | `:SENSe:DETector:TRACe<n>` | `:SENSe:DETector:TRACe<n>:FUNCtion` |
| `set_trace_mode` | `:TRACe<n>:MODE` (traces 1 to 3; `AVERAGE` is `VIDeoavg`) | `:TRACe<n>:MODE` (traces 1 to 6; no `VIEW` and `BLANK`) | `:TRACe<n>:MODE` (traces 1 to 4) |
| `read_trace` | `:FORMat:TRACe:DATA ASCii`, `:TRACe:DATA? TRACE<n>` | the same (traces 1 to 6) | `:FORMat:TRACe:DATA ASCii`, `:TRACe:DATA? <n>` |
| `marker_peak_search` | `:CALCulate:MARKer<n>:MAXimum:MAX` (markers 1 to 4) | the same (markers 1 to 8) | `:CALCulate:MARKer<n>:MAXimum` (markers 1 to 8) |
| `error_query` | `:SYSTem:ERRor?` | the same | not documented: not available |

`read_trace` returns the points as a list of numbers: the Rigol analyzers put a definite length block header in front of them, which the application's parser `spectrum_trace_ascii` drops. The reference level, the marker amplitude and the trace are in the current amplitude unit (dBm by default, `set_power_unit`). The tracking generator, the measurement functions (channel power, occupied bandwidth, ...), the demodulation and the real-time mode of the RSA3000 and of the SSA3000X-R are not covered. All the models are experimental.

## Logic analyzers (LA)

The logical calls are in [COMMAND_NAMES.md](../COMMAND_NAMES.md), section 3.11, generated from `schema/logic_analyzer.json`. Both models are driven by an application driver (`access: driver`): there is no SCPI text. A capture is one record: `set_sample_rate`, `set_record_length`, `set_trigger_condition` and `set_trigger_position`, then `start_capture`, wait for `query_capture_state` = `DONE` and `read_samples` (16-bit little-endian words, bit 0 = channel 1) or `read_channel_samples`.

| Call | Digilent Analog Discovery 2 (WaveForms `DigitalIn`) | WeAct Logic Analyzer V2 (USB protocol) |
|---|---|---|
| `identification_query` | `FDwfEnumDeviceName`, `FDwfEnumSN` | USB serial number, command `0xAC` (versions) |
| `reset` | `FDwfDigitalInReset` | `0xA3` and the default settings of the driver |
| `set_sample_rate`, `query_sample_rate` | internal clock / `FDwfDigitalInDividerSet` | rate index of the table (4 to 200 MHz, 25 steps on USB 3) in `0xA0` |
| `set_record_length` | `FDwfDigitalInBufferSizeSet` | counted by the host; the stream is stopped with `0xA3` |
| `set_trigger_condition`, `set_trigger_position` | `FDwfDigitalInTriggerSet`, `FDwfDigitalInTriggerPositionSet` | software trigger and pre-trigger in the driver |
| `start_capture`, `stop_capture` | `FDwfDigitalInConfigure` | `0xA2` / `0xA3` |
| `set_threshold` | not defined (no threshold in the SDK) | `0xA1`, 0.60 to 1.50 V |
| `set_channel_state` | masks the bits of the words | width 8 or 16 bit in `0xA0` |

The WeAct device has no manual: its protocol is the one of the open source host driver (`docs/WeAct/LogicAnalyzerV2/PROTOCOL.md`), with the unverified points listed there. Its stream (up to 400 MB/s) is read by a native capture core of the application, not by the Python driver. Both models are experimental.

## Network analyzers (VNA)

The logical calls are in [COMMAND_NAMES.md](../COMMAND_NAMES.md), section 3.7, generated from `schema/vna.json`. No network analyzer has been tested on a real instrument yet.

## Notes

- Models with `"experimental": false` are supported. `DL_Agilent_34970A` was tested over RS-232. `VNA_Zenko_LiteVNA67` was tested on hardware (one-port calibration included; two-port calibration and thru were not); the LiteVNA62 and LiteVNA64 entries are not tested. The Siglent `OSC_Siglent_SDS804X_HD`, `OSC_Siglent_SDS814X_HD` and `OSC_Siglent_SDS824X_HD` share one SCPI command set; the SDS824X HD was tested on hardware, the others were not tested individually. The Analog Discovery 2 models (`OSC_Digilent_AnalogDiscovery2`, `FGEN_Digilent_AnalogDiscovery2`) are supported for **the oscilloscope and the function generator only**: the logic analyzer is not supported yet, and the flag returns to `true` when a logic analyzer library is written and tested. Every other model has `"experimental": true`.
- The Analog Discovery 2 **scope**: the library reports the range of the device input. With a probe attenuation set (`set_probe_attenuation`) the scale limits are multiplied by it, and the upper limit is the range the device really gives (measured: 5.49 and 60.36 V at x1, 54.91 and 603.62 V at x10; a request is served by the first real range that is not smaller). A scale the device cannot give is refused, not rounded. The offset limit with a probe is not measured yet.
- The **Rigol DHO800/DHO900 and MSO5000** use the Rigol command family of the DS1000Z (`:CHANnel<n>`, `:TIMebase:MAIN`, `:TRIGger:EDGE`, `:WAVeform`), checked against their programming guides. Differences: the DHO's auto setup is `:AUToset`, its acquisition type has no `HRESolution` (`HIRES` is refused; it has `ULTRa`, which has no logical value), its memory depths go up to 25 Mpts (DHO800) and 50 Mpts (DHO900); on the MSO5000 the bandwidth limit is `20M` on the MSO5072/5074/5102/5104, `20M` and `100M` on the MSO5204 and `20M`, `100M` and `200M` on the MSO5354, and the memory depth is sent as `1k`…`200M`. Only the analog channels are covered (not the digital channels, the decoders or the waveform generator).
- The Siglent SDS HD **ignores the settings of a channel that is off**: enable the channel first (`set_channel_state`), then the probe and the scale.
- The GW Instek GDS-1000B has **no waveform source** and no format setting: the channel is part of the transfer command, `:ACQuire<X>:MEMory?`, which answers with the settings of the channel as text (`Vertical Scale,...;Sampling Period,...;...;Waveform Data;`) followed by a block of 16-bit signed samples (25 codes per division). `query_waveform_preamble` and `query_waveform_data` therefore take an optional `channel_number` (default 1) and each reads that one message, returning the text or the block; `read_waveform` reads it once and gives time and voltage (`gwinstek_waveform` parser). The two separate calls read the memory twice, so `read_waveform` is the efficient one. `set_waveform_source`, `set_waveform_format` and `query_sample_rate` are not defined for this series. The message is read in two steps (`until` the text `Waveform Data;`, then the block). The socket server port and the serial settings of the USB virtual COM port are not given in the manual, so the models have no `transports` yet.
- `query_waveform_data` with BYTE/WORD format returns binary data with a `#<n><len>` (TMC) header, not text.
- On Tektronix `error_query` uses `EVMsg?` because the `SYSTem` group does not exist.
