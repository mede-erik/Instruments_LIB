# Testing the instrument library

This guide explains how anyone can check the library (`instruments_lib.json` and `schema/`) against a **real instrument**, and how to report what was found. You do not need to know SCPI: the test tool uses the same *logical calls* as the application and shows the exact commands it sends.

Three levels, from safest to most invasive. Do them in order and stop at the level your situation allows.

| Level | Needs hardware | Changes the instrument | What it proves |
|---|---|---|---|
| 1. Offline checks | no | no | the library files are consistent with the schemas and the planner |
| 2. Dry run | no | no | the commands a call would send (read them against the manual) |
| 3. Live test | yes | read-only first, then optionally writes | the commands work and the answers are understood |

## 1. Setup

You need the application repository (it contains the test tool) with the library as its `Instruments_LIB` submodule.

```bash
git clone --recurse-submodules https://github.com/mede-erik/Open-Lab-Automation
cd Open-Lab-Automation
pip install -r requirements.txt
```

To test a library branch that is not merged yet:

```bash
cd Instruments_LIB
git fetch
git checkout <branch>
git pull
cd ..
```

The tool prints the library file it uses when it starts (`Library: ...`). **Check that line**: an old checkout of the submodule is the most common reason for a missing model or call.

Requirements: a recent Python 3; `pyvisa`, `pyvisa-py` and `pyserial` (installed by `requirements.txt`). A vendor VISA (NI-VISA, Keysight) is optional; without it the tool uses `pyvisa-py`.

## 2. Level 1: offline checks

Run these after any change to the library or the schemas. They need no instrument.

```bash
# in Instruments_LIB
python3 Tests/check_conformance.py --strict   # library against schema/*.json, must print 0 errors, 0 todo
python3 schema/generate_command_names.py --check   # COMMAND_NAMES.md is up to date
python3 -m pytest Tests -q                    # structure: ids, steps, placeholders, transports, docs (needs pytest)

# in Open-Lab-Automation
python3 -m pytest -q tests                    # planner, parsers, tester, instrument handle
```

The same checks run automatically on every push and pull request (`.github/workflows/ci.yml`),
together with the application's test suite run against the changed library: a library change
that makes a call of any model impossible to plan, or breaks an example project, fails there.

`check_conformance.py` reports:

* **ERROR**: a mandatory call is missing, an argument name is not in the schema, or a call has the wrong half (set/query).
* **TODO**: the library still gives vendor values where the schema defines logical ones (it needs a `map`), or a call is not in the schema. `--strict` makes TODO fail too.

## 3. Level 2: dry run (no hardware)

Shows the commands a call would send, so you can compare them with the programming manual.

```bash
python3 scripts/dry_run_call.py --model OSC_Siglent_SDS824X_HD --call set_channel_scale \
    --arg channel_number=1 --arg value=0.5

# translate the answer of a query (--answer is what the instrument would send)
python3 scripts/dry_run_call.py --model OSC_Tek_MSO54 --call query_trigger_status --answer TRIGGER

# every call of a project file
python3 scripts/dry_run_call.py --model OSC_Rigol_DS1054Z --was project.was
```

Model ids are in the library (`id` of each model) and listed by the interactive tool.

## 4. Level 3: live test with the interactive tool

```bash
python3 scripts/instrument_shell.py          # real instrument
python3 scripts/instrument_shell.py --sim    # same menus with a fake instrument (to learn the tool)
```

The tool asks for the **category**, the **model** and the **interface**, then the connection address.

### Connection examples

| Interface | Address example | Notes |
|---|---|---|
| LAN (LXI / VXI-11) | `TCPIP0::192.168.1.222::inst0::INSTR` | the instrument and the PC on the same network |
| LAN (LXI / HiSLIP) | `TCPIP0::192.168.1.222::hislip0::INSTR` | only instruments with a HiSLIP server (port 4880): R&S ZNB, ZNL and ZNLE, Keysight DAQ970A and DAQ973A |
| LAN raw socket | the tool asks for the host (`192.168.1.222`) and the port (default from the library, for example 5025) | |
| USB-TMC | `USB0::<vendor>::<product>::<serial>::INSTR` | list the resources with `python3 -c "import pyvisa; print(pyvisa.ResourceManager().list_resources())"` |
| RS-232 | VISA address of the port: `ASRL/dev/ttyUSB0::INSTR` (Linux, pyvisa-py), `ASRL3::INSTR` (Windows, NI-VISA, port number) | see below |

### RS-232 (serial) tips

* The settings (baud rate, data bits, parity, stop bits, flow control, terminators) come from the library when the manual gives them. The instrument's own menu may differ: set it to the same values, or change them in the tool with the `serial` command. Many instruments ship with other defaults than the manual's.
* Most benchtop instruments are **DTE** and need a **null-modem** cable (crossed TX/RX). A straight cable gives timeouts on every query. If every query times out, try `loopback` (join pins 2 and 3 of the adapter: `hello` must come back) to check the adapter, then `probe` to search the baud rate and flow control the instrument answers to.
* With NI-VISA the serial ports are numbered `ASRL1`, `ASRL2`; on Linux the tool uses `pyvisa-py` and addresses like `ASRL/dev/ttyUSB0::INSTR`.
* Put the instrument in remote mode if the manual says so (the 34970A needs `SYSTem:REMote`; the library call is `set_remote`).

### Commands inside the tool

| Command | What it does |
|---|---|
| `calls` | the calls this model defines (`[M]` mandatory, `[O]` optional) |
| `missing` | mandatory calls the model does not define |
| `plan NAME [a=v ...]` | the commands a call would send, **without sending them** |
| `call NAME [a=v ...]` | run a call; missing arguments are asked |
| `readback NAME [a=v]` | read back the value of a `set_...` call |
| `test` | run every query that needs no argument (read-only) |
| `test writes` | also the actions that need no argument, and `self_test` (**changes the instrument**, asks to confirm) |
| `test all` | also list the calls that were skipped, and why |
| `raw TEXT` | send a text as it is and show the answer (debugging) |
| `save FILE.csv [N]`, `stats` | save / summarise the last waveform |
| `was FILE.was [plan]` | apply an oscilloscope `.was` file call by call (`plan`: only show the commands) |
| `calibrate [PROJECT.json]` | guided calibration of a network analyzer: asks the kind (one port, transmission, two ports), the ports and the sweep, the calibration kit (ideal standards, a JSON file or typed values: the capacitance of the OPEN, the inductance of the SHORT, the offset delays; only for instruments that calibrate in software), then what to connect, one standard at a time; the record is saved in a `calibrations` folder next to the project and listed in the project file. `calibrate restore FILE` restores a software calibration (LiteVNA) for the same sweep |
| `serial`, `probe`, `loopback` | RS-232 settings and diagnostics |
| `reconnect`, `quit` | |

The up and down arrows recall earlier commands (also from earlier sessions, kept in `~/.ola_instrument_shell_history`) and Tab completes command and call names. On Windows this needs `pyreadline3` (in `requirements.txt`).

Every call shows `commands:` (what was sent) and `result:` (what the library translated the answer into).

### Recommended procedure

1. `missing`: the list must be empty, otherwise the model lacks mandatory calls (report it).
2. `call error_query` and `call clear_status`: confirms that the link works and the instrument reports errors.
3. `test`: every read-only call. Read the **commands** column against the manual and check each **result** with the instrument's display or settings. A call that fails is a library problem or an unsupported feature, not necessarily a defect of your instrument.
4. Compare values with what you see on the instrument (for example `query_timebase_scale` against the screen). A number that is consistent but wrong (wrong unit, a factor 2 or 256) is the typical library error and is not detected by `check_conformance.py`.
5. Only if you accept that settings change: set a value and read it back, for example
   ```
   call set_channel_scale channel_number=1 value=0.5
   readback set_channel_scale channel_number=1
   ```
   then `test writes` for the actions.
6. For calls with a translation (`map`), try every logical value the schema lists and check the instrument really changed.

### Safety

* `test writes` and `call set_...` **change the instrument**. Do not run them on an instrument used in a running experiment.
* **Power supplies and electronic loads**: disconnect the load (or the device under test) before any write test. Output-enable, setpoint and mode changes are real. Start with the output off and low limits.
* **Switch units / relays**: disconnect the signals before switching tests.
* `self_test` can take about a minute and may reset the instrument; it is excluded from `test` and runs only with `test writes`.

## 5. Checklists by instrument type

Each list gives a safe order. Replace the channel numbers and values with ones that suit your setup. `plan` shows the commands without sending them, so use it first when a value could be dangerous.

### Oscilloscope

1. `call error_query`, `call clear_status`, `test` (read-only).
2. Horizontal and vertical settings: `call set_timebase_scale value=1e-3`, `readback set_timebase_scale`, then the same for `set_channel_scale channel_number=1`, `set_channel_offset`, `set_channel_coupling` (try every logical value: `DC`, `AC`, `GND`).
3. Trigger: `set_trigger_source`, `set_trigger_level`, `set_trigger_slope` (`RISE`, `FALL`, `EITHER`), `set_trigger_mode` (`AUTO`, `NORMAL`, `SINGLE`), then `call query_trigger_status` while the instrument is running, stopped and after `call force_trigger`. A state the library does not know gives `CALL-005`: report its exact text.
4. Waveform transfer, with the probe-compensation signal (about 3 V peak-peak, 1 kHz) connected to channel 1 and the acquisition stopped (`call stop_acquisition`) so that every read comes from the same capture:
   ```
   call read_waveform channel_number=1
   stats
   save wave.csv 5000
   ```
   Check against the instrument: peak-peak voltage (about 3 V), the time span (`points` x `sample_interval` must equal 10 x the timebase when the whole screen is transferred), and the `vertical_gain` printed against `call query_channel_scale channel_number=1`. A peak-peak value wrong by a constant factor (2, 256, ...) means a wrong scale in the parser or in the library entry.
5. Long memories: if the instrument can transfer fewer points than its memory depth, read the blocks with `start`, for example `call read_waveform channel_number=1 start=5000000`, and check that the time axis of the second block continues after the first. The 16-bit format is `bits=16` (default is 8).
   To read the whole memory in one go use `fullwave 1 bits=16`: it stops the acquisition, reads the blocks of the model's maximum transfer size up to the memory depth and joins them (`stats` and `save` then work on the joined waveform; the acquisition stays stopped, start it again with `call run_acquisition`). Check that `points` equals the memory depth and that the time span equals the memory depth x `sample_interval`.

### Power supply

Disconnect the load first. Keep the output off while setting values.

1. `call identification_query`, `call output_state_query` (must be off), `test`.
2. `call set_voltage channel_number=1 value=1.0`, `call set_current channel_number=1 value=0.1`, `readback` both.
3. `call output_on`, `call read_voltage`, `call read_current`, `call output_off`. Compare `read_voltage` with the display and with an external multimeter if you have one.
4. Several channels: repeat for each channel number the model has, and check that the right channel changed on the front panel.

### Electronic load

Connect a power source that suits the load, with current limited, only for the steps that need input.

1. `test`, `call query_mode`, `call query_input_state` (must be off).
2. `call set_mode mode=CC` and each other mode of the schema (`CV`, `CR`, `CP`); a mode the model does not support must answer `CALL-002`, not change the instrument.
3. `call set_current_level value=0.1`, `call load_on`, `call read_voltage`, `call read_current`, `call read_power`, `call load_off`.
4. Slew rate and dynamic (pulse) calls only after the static ones work.

### Datalogger

1. `call identification_query`, `call self_test` (about a minute, may reset the instrument), `call query_card_type slot=1`.
2. Configure the channels with a `configure_...` call and `select_channels`, then `call read_scan`. Check each value against a known source (a shorted input reads about 0 V, a resistor reads its value).
3. `fetch_readings` returns the last scan: run it after `read_scan`.
4. Switching calls (`close_channel`, `open_channels`) only with the signals disconnected.

### Multimeter

Use a known source: a stable DC voltage (a battery or a reference), a resistor of known value, a frequency from a function generator. Never measure above the range of the instrument.

1. `call identification_query`, `call error_query`, `call clear_status`, `test` (read-only).
2. DC voltage: `call set_function function=DC_VOLTAGE`, `readback` it with `call query_function`, then `call set_range range=10`, `call set_auto_range state=true`, `call read_measurement`. Compare with the display of the instrument and with a second meter.
3. The other functions the model has (`AC_VOLTAGE`, `DC_CURRENT`, `RESISTANCE_2W`, `RESISTANCE_4W`, `FREQUENCY`): the same three steps for each, with a source that suits it. A function the model does not have must answer `CALL-002`, not change the instrument.
4. `plan set_function function=DC_VOLTAGE` shows the commands first (an older instrument such as the HP 3478A takes a letter code like `F1`: check it against its manual).
5. Triggers and readings in memory (`set_trigger_source`, `call trigger_bus`, `call fetch_readings`) only after the single reading works.

### Switch unit

Follow the same pattern: `test` first, then open and close one channel with the signals disconnected. This category is not yet fully covered by the schema: report what is missing.

### Network analyzer (VNA)

Use short, good cables and a known device (a 50 ohm load, a short, an open, a cable of known length). The software calibration or the one in the instrument is used for the readings that are meant to be exact.

1. `call identification_query`, `test` (read-only). A model driven by a driver (the LiteVNA) has no SCPI text: the driver answers the same calls.
2. Sweep: `call set_frequency_sweep start_frequency=1e6 stop_frequency=100e6 points=201`, then `call run_sweep` and `call read_sparameters sparameters=S11`. With an open or a load on the port, `S11` must be near +1 (open) or near 0 (load) at low frequency. Optional calls: `set_sweep_type sweep_type=LOG` (`LINEAR` or `LOG`), `set_source_power`, `set_if_bandwidth`.
3. Several parameters and ports: `call read_sparameters sparameters=S11,S21` with a thru between the ports; `S21` near 0 dB, and `S11` low.
4. Calibration, through the tool: `calibrate` asks the kind (one port, transmission, two ports), the ports, the sweep and the kit, then what to connect, one standard at a time. After it, the same sweep reads the standards correctly (`S11` of the load below -40 dB). A model that calibrates inside the instrument keeps the calibration there and the tool says it is lost at power-off; a model that calibrates in software saves a record (`calibrate restore FILE` puts it back for the same sweep).
5. Switch the correction off and on: `call set_correction_state state=false` and `state=true` change the reading by the correction.
6. What was not tried is written down: two-port calibration, thru, a real kit with the values of its offsets (see section 9).

### Logic analyzer

Used by `LA_WeAct_LogicAnalyzerV2` and `LA_Digilent_AnalogDiscovery2`. Both are driver models: no SCPI text, the driver answers the logical calls. The tool (`python -m ola.tester`) is used as for the VNA. A **reference signal** is needed: the waveform generator of an Analog Discovery 2 (W1: square wave, a known frequency) or a microcontroller board that outputs a 16-bit counter on 16 pins, one bit per pin (bit 0 = pin 1). The counter makes lost samples visible: consecutive samples differ by exactly one count when the counter is clocked by the sample rate or a divisor of it.

**A. Offline (no instrument).** The conformance check, `python3 -m pytest Tests`, and the driver tests of the application (a simulated device that gives a known pattern: the packing of the words, the trigger, the pre-trigger, the overrun).

**B. Common checks (both models).**
1. `call identification_query`, `call reset`, `call query_capture_state` (`IDLE`).
2. `call set_sample_rate value=1e6`, `readback set_sample_rate`; a rate the model does not have is rounded down and `query_sample_rate` says which one; a rate below the lowest or above the highest is refused.
3. A capture with no trigger: `call set_record_length value=4000`, `call start_capture`, wait for `call query_capture_state` = `DONE`, `call read_samples`. `points` must be 4000 words (the buffer of the Analog Discovery 2 is 4096 samples as the driver opens it); `call read_channel_samples channel_number=1` has 0 and 1 only.
4. Frequency: the square wave of 100 kHz on channel 1, sampled at 10 MHz, gives 100 samples per period (a tolerance of the reference clock).
5. Channel mapping: one pin at a time driven high, the others low: only that bit of the words is set (channel 1 is bit 0). Then with `set_channel_state state=false` on a channel: its bit is 0.
6. Trigger: `call set_trigger_condition channel_number=1 condition=RISING`, `call set_trigger_position value=1000`, capture. The rising edge is at sample 1000 of the record (pre-trigger samples before it). Try `FALLING`, `EITHER`, `HIGH` and `LOW`, and a second channel at the same time (a level on one channel with an edge on another; on the Analog Discovery two edge channels are refused with `CALL-002`, because the device ORs them).
7. The trigger never comes (a static signal): the capture stays `ARMED`; with `set_trigger_timeout value=0.5` it ends after 0.5 s; `stop_capture` ends an armed capture.
8. Refusals: a record longer than the model can store, a channel above 16, a call the model does not have (`CALL-001`).

**C. Analog Discovery 2.** The checks of B, with the signal of the same device (W1 on DIO 0 with a wire) through the WaveForms runtime. Also: the buffer size (`query_record_length` after setting the largest record the model accepts), `query_maximum_sample_rate` (100 MHz expected), and the same capture through the application (`ProjectConnector`) as through the tool.

**D. WeAct Logic Analyzer V2.** The checks of B, with the USB cable on a USB 3.0 port and then on a USB 2.0 port (or a hub). In addition:
1. `identification_query`: the serial number starts with `b5`, the firmware and hardware versions are read.
2. The 25 rates of USB 3 (and the 6 or 8 of USB 2): for each one a 16-bit counter capture of 1 million samples. The counter is incrementing by the same amount at every sample, with no jumps; the signal frequency measured in the record matches the rate.
3. The order of the bytes and bits of the 16-bit samples (the counter shows it at once: low byte first and bit 0 = D0 are expected; write down what is found) and the 8-bit width (channels 1 to 8 only enabled).
4. Threshold: `set_threshold` 0.60, 1.00 and 1.50 V with a signal of known amplitude and an adjustable level: the point where the input flips matches the setting.
5. **Throughput (the hard part).** 16 channels at 200 MHz: records of 1 second at the 25 rates, and of 10 seconds up to 20 MHz (a record has at most 200 million samples: 1 second at 200 MHz), the counter with no jumps and the state never `OVERRUN`; for a longer stream at 200 MHz, leave the capture `ARMED` for 60 seconds on a trigger that does not come, then give the trigger: no `OVERRUN`, and the counter with no jumps in the record; at the rates where it fails, write down the highest rate that is lossless for 8 and for 16 channels, on USB 3 and on USB 2. Run it with nothing else using the USB controller (other devices on the same controller change the result). The report gives the computer, the USB controller and the CPU use during the capture.
6. Stop and restart: `stop_capture` during a long capture, then a new capture right away; the unplug of the cable during a capture gives an error, not a hang.
7. The key and the LED of the board are not used by the library.

Report in the format of section 6. For the throughput the table "rate, channels, USB speed, seconds, lost samples" is the result that decides when the model stops being experimental (section 9): a model that is lossless only up to a lower rate may still be accepted, with the limit written in the README.

### Checking a translation

When a call has a `map`, test **every** logical value in the schema, not only one: a missing or wrong value shows up as `CALL-002` (not handled) or as the wrong behaviour on the instrument. Use `plan NAME ...` to see the text sent, `readback` to see that the instrument holds the value, and compare with the front panel.

## 6. Reporting results

Please send, for each instrument tested:

* the model id and the firmware (the answer of `*IDN?`, printed when the tool connects);
* the interface and, for RS-232, the settings and the cable type;
* the output of the session (copy the terminal text; for a large waveform use `stats` and `save FILE.csv 5000`, not the full file);
* for every failing or doubtful call: the call name, the `commands:` line, the `result:` or error line (for example `[CALL-005] ...`), and what the manual or the instrument display says it should be.

Error codes start with `CALL-`: `CALL-001` the model does not support the call, `CALL-002` a value is not handled by the model, `CALL-003` invalid argument, `CALL-004` a command failed (see the transport message), `CALL-005` the answer was not recognised. The full list is in `ERROR_CODES.md` of the application.

Results that are confirmed on real hardware are recorded in `COMMAND_NAMES.md`, section *Known gaps and legacy names*, so the next person knows what is verified and what is only taken from the manual.

## 7. Troubleshooting

| Symptom | Likely cause |
|---|---|
| a model or category is missing from the menu | old `Instruments_LIB` checkout: see *Setup* and check the `Library:` line |
| `VI_ERROR_RSRC_NFOUND` | wrong address, or (serial) `pyserial` not installed / port not accessible (on Linux add your user to `dialout`) |
| every query ends in a timeout (RS-232) | straight instead of null-modem cable, wrong baud rate or flow control: use `loopback` and `probe` |
| timeout only on one long call | the call needs more time (for example a large waveform, a self test); report it |
| `[CALL-001] ... is not supported` | the library has no command for this model; if the manual documents one, report it |
| `[CALL-005] answer not recognised` | the instrument answered with a text the library does not know; report the exact text |
| binary data cut or garbled | the answer is a binary block: the library entry must declare `returns: binary` |
| waveform values wrong by a constant factor | check the scale fields against the screen; report gain, offset and a screenshot |
| a call works from `raw` but not from `call` | the library syntax differs from what you typed; compare `plan NAME` with your text |

## 8. Adding or correcting a command

A command goes into the library **only if it is documented in the instrument's manual or verified on the instrument**. See `COMMAND_NAMES.md` for the call names (mandatory and optional per category), `schema/README.md` for the entry format (`steps`, `map`, `response_map`, `parse`), and run level 1 before opening a pull request.

To ask for a new instrument, open an issue with the **New instrument** template (`.github/ISSUE_TEMPLATE/new-instrument.yml`): it asks for the manual, the interfaces and the connection details, and whether you can test it on the real instrument.

## 9. When a model stops being experimental

The `"experimental"` flag of a model changes only by a pull request, and only for a model that was run on the **real instrument**. A simulated run, a dry run and the offline checks do not count.

**What "tested" means.** Through the whole library path (the library entry, the connection that the application opens, the logical call), at least:

* the identification (`identification_query`) and, if the model has it, the error query after a call;
* the main function of the category with the instrument doing what the call says: for example a setting and its readback, an output or a measurement, a waveform or a sweep read;
* the refusals: a value the model does not handle (`CALL-002`) and a call it does not have (`CALL-001`) answer with a clear message, not a wrong command.

What was **not** tried is written, not hidden: the model keeps the flag at `false` with the limits in the tested-models table of the README (see the LiteVNA 67: one-port calibration tried, two-port calibration and thru not).

**Models that share the command set** of a tested one (for example the other SDS800X HD, the EXG and MXG family) may go to `false` when the manual of the family gives them the same commands and the maintainer agrees; the table says which one was run.

**Who records it.** The owner of the instrument or the person who ran the test sends the report in the format of section 6. The maintainer decides, and the pull request that changes the flag contains: the model id, the firmware, the interface, the report (or a link to it) and the update of the "Tested models per series" table and of the list in the README section "The `experimental` flag" (`Tests/test_library_data.py` fails if the JSON and that list differ). A report from a test agent working for the maintainer is evidence, and the maintainer approves the change.

**When the flag goes back to `true`.** If the scope of a model grows with calls that were not tested (a new function added to a model that was already tested), the flag returns to `true` until that part is tested.
