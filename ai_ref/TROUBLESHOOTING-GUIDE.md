---
title: LTspice Troubleshooting Guide
description: Convergence failures, wrong component values from a mis-encoded µ, debugging, and simulator options — diagnosing and fixing common simulation problems.
version: "26+"
---

[← AI Reference](README.md)

# LTspice Troubleshooting Guide

Diagnosing and fixing convergence failures, wrong component values, performance issues, and common simulation problems.

---

## Table of Contents

1. [Diagnostic Information Collection](#diagnostic-information-collection)
2. [Convergence](#convergence)
   - [Symptoms of Convergence Failure](#symptoms-of-convergence-failure)
   - [Common Sources of Convergence Failure](#common-sources-of-convergence-failure)
   - [Debugging with Convergence Reports](#debugging-with-convergence-reports)
   - [Fix the Circuit](#fix-the-circuit)
   - [Improve DC Operating Point Convergence](#improve-dc-operating-point-convergence)
   - [Improve Transient Convergence](#improve-transient-convergence)
3. [Integration Methods](#integration-methods)
4. [Use Initial Conditions (UIC)](#use-initial-conditions-uic)
5. [Waveform Compression](#waveform-compression)
6. [Steady-State Detection](#steady-state-detection)
7. [Memory and Performance](#memory-and-performance)
8. [Mis-Encoded Micro Sign](#mis-encoded-micro-sign-values-a-million-times-too-large)
9. [Sweep Directive Errors](#sweep-directive-errors)
10. [Checking an FRA Result](#checking-an-fra-result)

---

## Diagnostic Information Collection

When troubleshooting LTspice issues (especially [FRA](#checking-an-fra-result), convergence, or model-related problems), collect this diagnostic information first:

### 1. LTspice Version
- Go to **Help → About LTspice**
- Note the full version string (e.g., "Version (x64): 26.0.2")

### 2. Component Library Update Status
- Check date of most recent model update by going to **Help → Show Model Change Log**
  - The most recent entry shows the last update date
- Note the date of the last successful update
- If outdated (>30 days), run the update (**Tools → Update Components**) before continuing troubleshooting

### 3. SPICE Settings
- Go to **Tools → Settings**
- Click the **SPICE** settings tab
- Screenshot or document all settings, especially:
  - Integration method (Trapezoidal vs. Gear)
  - Maximum timestep
  - Any custom tolerance settings (abstol, reltol, gmin, etc.)
  - Convergence-related options (cshunt, gshunt, itl4)

### 4. Error Messages and Logs
- Go to **View → SPICE Output Log** (Ctrl+L)
- Copy the full error output, especially:
  - Convergence failure messages
  - Time step information
  - Problem instance/node names
  - Any warnings about models or components

### 5. Circuit Context
- Note what analysis is failing (DC op point, transient, AC, etc.)
- If transient: at what simulation time does failure occur?
- Recent changes to circuit before problem appeared
- Whether the issue is reproducible

### 6. Component Values in the Netlist
- Go to **View → SPICE Netlist** (or call `get_schematic_netlist` through MCP)
- Read each component value as LTspice will: a number, then a multiplier from the
  [multiplier table](SPICE-SYNTAX-REFERENCE.md#engineering-multipliers)
- Look for `Â` in a value. `Âµ` in place of `µ` (`4.7Âµ`, `10Âµ`), or `Âu` in place of `u`,
  means the value is a million times too large — see
  [Mis-Encoded Micro Sign](#mis-encoded-micro-sign-values-a-million-times-too-large)
- Do this even when the reported problem is something else, such as an output that stays near
  0 V, an oscillation, or a circuit copied from a datasheet that does not behave like the datasheet

---

## Convergence

### Symptoms of Convergence Failure

#### Simulation Stops with Errors

| Error Message | Meaning |
|---------------|---------|
| `Time step too small` | Simulator cannot find a solution at the current timepoint |
| `Singular matrix` | Circuit topology problem (floating node, voltage source loop) |
| `Iteration limit reached` | Exceeded max Newton-Raphson iterations |
| `Failure to find initial operating point` | Cannot solve DC bias point |

Example error output:
```
Convergence Failure: Time step too small; time = 1.0005e-06, timestep = 1.25e-19: trouble with instance "A2"
Simulation Failed: Iteration limit reached
```

#### Simulation Runs but is Slow

- Very small time steps / slow transient speed
- Very slow pseudo-transient while finding operating point
- Borderline circuits may converge or fail depending on minor changes

These are symptoms of a *convergence* problem — the remedies are in the sections below. If instead
the simulation is healthy and simply takes longer than you want, see
[Speeding Up Simulations](FAQ-AND-TIPS.md#speeding-up-simulations), which collects the run-time
measures documented across this reference.

### Common Sources of Convergence Failure

1. **Discontinuities in I-V curve** — abrupt changes in device behavior
2. **Instantaneous changes** — zero rise/fall times
3. **Discontinuities in first derivative** — kinks in device characteristics
4. **Extremely high-impedance nodes** — nodes with zero capacitance to ground
5. **Immediate local feedback** — behavioral sources feeding back instantaneously

### Debugging with Convergence Reports

Enable convergence reporting to identify problem devices and nodes:

```spice
.tran 10u convreport
```

Or add as a simulator option:
```spice
.options debugtran
```

#### Reading the Report

The report assigns difficulty scores to devices and nodes:

```
Device Convergence Difficulty Score:
  m5:gcapgd      : 55.276382
  m3:gcapgd      : 54.522613

Node Convergence Difficulty Score:
  s3#current     : 76.884422
  s4#current     : 61.557789
```

**Interpretation**:
- Scores below 1: negligible, ignore
- Scores above ~50: problematic, investigate these devices/nodes
- Higher scores = more convergence difficulty

**Note**: Enabling convergence reports slows the simulation.

### Fix the Circuit

These circuit-level changes resolve most convergence problems:

#### 1. Add Capacitance to High-Impedance Nodes

Even tiny capacitance (1f to 1p) helps the simulator:
```spice
C_fix high_z_node 0 1f
```

#### 2. Avoid Discontinuities

**Ideal diodes**: Add/increase the `epsilon` parameter or increase `Ron`:
```spice
.model MySwitch SW(Vt=0 Vh=-0.1 Ron=10m)
```

**Logic gates**: Always define `trise` (10n is a good starting point):
```spice
A1 in 0 0 0 0 out 0 0 BUF Trise=10n
```

**Avoid extreme non-physical values** (e.g., diode emission coefficient n=0.001).

#### 3. Avoid Instantaneous Feedback

- Don't model a capacitor with a behavioral current source — use Nonlinear Capacitor (`Q=` syntax)
- Don't connect logic gate output directly back to its input without delay

#### 4. Add Series Resistance to Signal Sources

```spice
V1 in 0 PULSE(0 5 0 1n 1n 0.5u 1u) Rser=1 Cpar=1p
```

Not recommended for power supplies or when monitoring source current.

### Improve DC Operating Point Convergence

Try these in order (least to most aggressive):

#### Circuit Directives

| Method | Syntax | Description |
|--------|--------|-------------|
| Nodeset | `.nodeset V(node)=<val>` | Suggest initial guess (recommendation only) |
| Initial condition | `.ic V(node)=<val>` | Force initial node voltage |
| Startup ramp | `.tran 1m startup` | Ramp external sources from zero over first 20u |

#### Simulator Options

| Option | Default | Try | Effect |
|--------|---------|-----|--------|
| `solver` | norm | alt | Higher precision (slower) |
| `abstol` | 1e-12 | 1e-10 | Loosen current tolerance |
| `reltol` | 0.001 | 0.005 | Loosen relative tolerance |
| `gmin` | 1e-12 | 1e-10 | More conductance on PN junctions |
| `gshunt` | 0 | 1e-15 | Conductance from every node to ground |

**Example**:
```spice
.options gshunt=1e-15 reltol=0.003
.ic V(vout)=3.3 V(sw_node)=12
```

### Improve Transient Convergence

#### Simulator Options (listed in recommended order to try)

Increasing the value of these numerical options (except `itl4`) sacrifices accuracy for the sake of convergence.

| Option | Default | Try | Effect |
|--------|---------|-----|--------|
| `method` | trap | gear | Gear dampens oscillations (slower) |
| `itl4` | 10 | 50 | More iterations per timepoint |
| `cshunt` | 0 | 1e-15 | Capacitance from every node to ground |
| `abstol` | 1e-12 | 1e-10 | Loosen current tolerance |
| `gshunt` | 0 | 1e-15 | Conductance from every node to ground |
| `reltol` | 0.001 | 0.005 | Loosen relative tolerance |
| `maxstep` | tstop/1024 | explicit | Limit maximum step size |
| `solver` | norm | alt | Higher precision solver |

**Example**:
```spice
.options method=gear itl4=50 cshunt=1f
```

#### State Save/Load for Partial Relaxation

Temporarily loosen tolerances for startup, then reload state and continue with tight tolerances. Only one `.tran` command can be active at a time — comment out the previous one for each run:

```spice
; Run 1: loose tolerances to get past startup
.options reltol=0.01
.tran 1m savestate

; Run 2: comment out the above .tran, then use:
; .options reltol=0.001
; .tran 10m loadstate
```

`savestate` writes the full solution state of the run to a `.state` file and `loadstate` resumes
from it. Written as `.tran` options they are the same mechanism as the standalone
`.savestate`/`.loadstate` directives, and produce interchangeable files — see
[State Management](SIMULATION-COMMANDS-REFERENCE.md#state-management) for the full syntax,
including `savestatetime=<time>` to save at a chosen time rather than at the end of the run.

---

## Integration Methods

LTspice offers two integration methods (set via `.options method=`):

### Trapezoidal (trap) — Default

- Fastest for equivalent accuracy
- Most accurate
- Can produce "trap ringing" — oscillations timestep-to-timestep around true solution

### Gear

- Requires more time steps for same accuracy
- Generally slower
- Imposes artificial numerical dampening
- **Warning**: Can make unstable circuits appear stable in simulation
- Use when trap ringing is problematic

**Recommendation**: Start with default (trap). Switch to `gear` if you see ringing artifacts or need additional convergence help.

---

## Use Initial Conditions (UIC)

```spice
.tran 1m uic
```

**What it does**: Skips DC operating point analysis and uses user-specified initial conditions on components.

**Why it's NOT recommended**:
- Creates nonphysical initial state
- Voltage source in parallel with uncharged capacitor → infinite current in first timestep
- Often results in "time step too small" errors
- **Not a viable workaround for DC operating point convergence problems**

**When to use**: Only when you specifically need to study startup behavior from a known initial state and have properly set all initial conditions.

**Better alternatives for operating point problems**:
- `.nodeset` / `.ic` directives
- `startup` modifier
- `.options` adjustments (see above)
- `loadstate` from a previous successful simulation

---

## Waveform Compression

LTspice can compress waveform data as it writes the `.raw` file. The compression is **lossy**:
the saved waveforms keep fewer points than were simulated, so some fidelity is lost. Compression
is **off by default**, and it is usually best to leave it off.

### Prefer `.save` or `Tstart` for Disk Space

Compression exists to reduce disk usage. If disk space is a problem, reach for these first — they
shrink the file without degrading the data that is kept:

- **`.save`** to write only the signals you need
- **`Tstart`** in `.tran` to discard data before the interval of interest

See [Reducing Data Size](#reducing-data-size).

Compression is particularly harmful when:
- Using `.four` statements
- Doing FFT in post-analysis
- Exact sample-by-sample data is needed
- Precise `.meas` results are required — `.meas` runs in post processing on the saved
  waveform data, so its accuracy is limited by that data after compression

### Enabling and Disabling

Turn compression on or off in **Tools > Settings > Compression**. To override that setting for one
schematic, add an `.options` directive to it:

```spice
.options plotwinsize=0         ; disable compression for this schematic
```

If you do enable it, the tolerances that control how much it discards are listed under
[Waveform Compression](SIMULATION-COMMANDS-REFERENCE.md#waveform-compression) in the `.OPTIONS`
reference.

---

## Steady-State Detection

Stop simulation automatically when steady state is reached.

```spice
.tran 10m steady
```

### Configuration Options

| Option | Default | Description |
|--------|---------|-------------|
| `sstol` | 0.001 | Fraction of peak current considered "zero" |
| `ststdelay` | 0 | Time to wait before starting detection |
| `ststclocks` | 10 | Clock cycles after detection before stopping |

### Interactive Steady-State Specification

1. Start simulation
2. **Simulate > Efficiency Calculation > Mark Start** — tells LTspice you're specifying limits manually
3. Wait for circuit to reach steady state visually
4. Execute **Mark Start** again — clears history, restarts efficiency calculation
5. Wait 10+ clock cycles
6. **Simulate > Efficiency Calculation > Mark End**

### Tips

- Use `.ic` to set initial node voltages and inductor currents to reduce startup time
- Combine with `savestate` to capture the settled state — `steady` ends the run at steady state
  and `savestate` defaults to saving on completion, so `.tran 10m steady savestate` stores the
  settled state without your having to guess a time for it. Later runs `loadstate` instead of
  repeating the startup. See
  [State Management](SIMULATION-COMMANDS-REFERENCE.md#state-management).
- Each Mark Start execution clears waveform history (helps limit file size)
- Required for efficiency calculation reports

---

## Memory and Performance

This section covers memory and stored data. For run time, see
[Speeding Up Simulations](FAQ-AND-TIPS.md#speeding-up-simulations) — in particular `loadstate`,
which avoids simulating the startup transient rather than merely discarding its data.

### System Requirements

If you can run Windows, you can run LTspice. Significant effort is spent minimizing memory usage.

### Waveform Storage

- All waveform data stored on **disk** during simulation
- Only plotted traces loaded into RAM
- No particular file size limit — can handle multi-gigabyte `.raw` files
- Marching waveforms (plotting while the simulation runs) has a negligible effect on both run time
  and memory, so turning it off is not worth doing for performance

### Reducing Data Size

1. **Disable subcircuit internals** in Settings > Save Defaults: uncheck "Save Subcircuit Node Voltages" and "Save Subcircuit Device Currents"

2. **Use `.save`** to limit saved traces:
   ```spice
   .save V(out) V(fb) I(L1)
   ```

3. **Limit simulation time** or use `Tstart` parameter:
   ```spice
   .tran 0 10m 9m    ; only save last 1ms of 10ms simulation
   ```

4. **Skip the startup transient with `loadstate`** — save the state once the circuit has settled,
   then start later runs from it:
   ```spice
   .tran 1m savestate   ; run once
   .tran 10m loadstate  ; subsequent runs start already settled
   ```
   Unlike `Tstart`, which simulates the startup and merely discards the data, this does not
   simulate it at all — so it saves run time as well as disk. See
   [State Management](SIMULATION-COMMANDS-REFERENCE.md#state-management).

5. **Enable waveform compression** only as a last resort — it is lossy and off by default. See
   [Waveform Compression](#waveform-compression).

### Emergency: Running Out of Disk Space

During transient analysis, press the **`0` key** to discard past waveform data and reset the time axis to t=0 at the current simulation time. This frees disk space immediately.

---

## Mis-Encoded Micro Sign: Values a Million Times Too Large

A schematic whose micro sign `µ` was saved as UTF-8 simulates with every such value a million
times too large. LTspice reports no error and no warning. The sign of it is `Âµ` where `µ`
belongs: `4.7Âµ`, `10Âµ`.

**`Âµ` is not `µ`.** Do not read `4.7Âµ` as 4.7 micro. LTspice reads it as 4.7.

### Symptoms

The simulation runs, but the circuit behaves as if each capacitor, inductor or resistor valued
with `µ` were in whole farads, henries or ohms:

- Outputs that never rise or settle within the run
- Supply currents of amps where milliamps are expected
- A regulator or reference held in current limit by its own output capacitor

### Cause

LTspice always reads a schematic (`.asc`) as Windows-1252; it does not detect UTF-8 there, as it
does for a netlist (see [File Encoding](SCHEMATIC-REFERENCE.md#file-encoding--critical)). In a
schematic saved as UTF-8, `µ` is the two bytes `C2 B5`, which LTspice reads as the two characters
`Âµ`. The value `4.7µ` becomes `4.7Âµ`. `Â` is not a multiplier, and
[unrecognized letters after a number are ignored](SPICE-SYNTAX-REFERENCE.md#important-rules), so
the value is 4.7.

The Greek letter `μ` (U+03BC), a different character from the micro sign `µ` (U+00B5), fails the
same way: saved as UTF-8 in a schematic it reads as `Î¼`.

This happens to a schematic that has been written as UTF-8 text by something other than LTspice:
a text editor, a script, an AI tool, or a system the file was uploaded to or sent through.

### How to Recognize It

The netlist shows `Âµ`. Look at **View > SPICE Netlist**, or `get_schematic_netlist` through MCP:

```
C8 N002 0 10Âµ V=10 Irms=0 Rser=0.01 Lser=251p
```

`get_design_content` shows the same `Âµ` in the schematic text.

Two things to keep straight when reading a netlist:

- **A plain `µ` is normal.** The netlist shows micro as `µ` even when the schematic says `u`.
  Only `µ` with `Â` in front of it is the fault.
- **With the netlist option Convert 'µ' to 'u' turned on, the fault shows as `Âu`**
  (`10Âu`) instead of `Âµ`. The option does not repair the value: it is still a million times
  too large.

### Confirm with reject_number_tails

Add this directive and run again:

```spice
.options reject_number_tails
```

The run stops at the first mis-encoded value. The number in parentheses is the line of the
netlist:

```
C:\path\to\circuit.net(4): Syntax error. (Note: option "reject_number_tails" is set.)
```

A correctly encoded `µ` passes this check, so a syntax error here points to a mis-encoded
value and not to `µ` itself. `µ` is still not recommended; write `u`.

### Fix

Retype each affected value with `u` in place of `Âµ`: `4.7u`, `10u`. `u` is plain ASCII and
cannot be mis-encoded. Check every value in the schematic, since each `µ` in the file is affected,
including those inside a `SpiceLine` and in `.param` or other directives.

Converting the file from UTF-8 back to Windows-1252 also repairs it, but only if nothing else in
the file was lost on the way.

---

## Sweep Directive Errors

These errors are reported before the simulation starts. The run is **abandoned
entirely** — no `.raw` file is written, so the waveform viewer stays empty and
there is no partial data to inspect.

### .STEP Rejected Before Simulating

Every `.step` must produce at least two distinct steps. A spec resolving to a
single step is rejected with one of these messages, which name the offending
directive and mark the problem with a caret:

| Error Message | Cause | Example |
|---------------|-------|---------|
| `This results in only one step.` | `list` given a single value | `.step param Rx list 1k` |
| `This results in only one step.` | `start` equals `end` | `.step param Rx 1k 1k 1k` |
| `Only duplicate values listed.` | All `list` values identical | `.step param Rx list 1k 1k` |
| `Increment must not be zero.` | Zero increment | `.step param Rx 1k 3k 0` |
| `Expected list numbers here.` | `list` with no values, or `{}` expressions | `.step param Rx list` |
| `Expected "(" here.` | Missing `param` keyword | `.step Rx 1k 3k 1k` |
| `Expected number here.` | `oct\|dec\|lin` placed after the item | `.step param Rx dec 1k 100k 10` |

Example output:
```
C:\path\to\circuit.net(5): This results in only one step.
.step param Rx list 1k
      ^^^^^^^^^^^^^^^^
```

**Fixes**:

- Give `list` two or more distinct values — a single-value sweep is not a sweep.
  To run once at a non-default value, use `.param` (or `.temp` for temperature)
  instead of `.step`.
- Make `start` and `end` differ, and give a non-zero increment.
- Add the required `param` keyword: `.step param Rx …`, not `.step Rx …`.
- Move `oct|dec|lin` before the item: `.step dec param freq …`.

See [SIMULATION-COMMANDS-REFERENCE.md](SIMULATION-COMMANDS-REFERENCE.md#step--parameter-sweeps)
for the full `.step` grammar.

### .DC Rejected Before Simulating

`.dc` enforces the same two-point minimum, but reports it with different wording
than `.step`. It also accepts a narrower set of sweep items.

| Error Message | Cause | Example |
|---------------|-------|---------|
| `This sweep spec results in only one point.` | Single `list` value, or `start` equal to `stop` | `.dc V1 list 1` |
| `Only duplicate values listed.` | All `list` values identical | `.dc V1 list 1 1` |
| `Increment must not be zero.` | Zero increment | `.dc V1 0 2 0` |
| `Expected list of expressions/numbers here.` | `list` with no values | `.dc V1 list` |
| `DC sweep source must be an independent source.` | Sweeping a passive component | `.dc R1 1k 3k 1k` |
| `Expected expression or literal here.` | `param`/model form, or `oct\|dec\|lin` after the source | `.dc param Rx 1k 3k 1k` |
| `syntax error` | More than 3 nested sweeps | `.dc V1 … V2 … V3 … V4 …` |

**Fixes**:

- Sweep an **independent source** (`V…`/`I…`) or `temp`. To sweep a resistance or
  a model parameter, use `.step` — `.dc` has no `param` or model-parameter form.
- Give `list` two or more distinct values, make `start` and `stop` differ, and use
  a non-zero increment.
- Place `oct|dec|lin` before the source name: `.dc dec V1 1 100 10`.
- Keep nested sweeps to 3 or fewer.

See [SIMULATION-COMMANDS-REFERENCE.md](SIMULATION-COMMANDS-REFERENCE.md#dc--dc-sweep)
for the full `.dc` grammar.

---

## Checking an FRA Result

A Bode plot that appears complete and plausible can still be wrong. The usual causes are an
analysis that started before the circuit had settled (steady-state detection fired too
early, or `delay` was too early) and an FRA device that is not placed correctly
([Step 2](FAQ-AND-TIPS.md#step-2-insert-fra-component)). A stimulus amplitude, `tsettle`
or `tavgmin` set by hand can also be wrong; left out, LTspice chooses them. The log warns
about some of these, not all. Follow
[SMPS Bode Plots (FRA)](FAQ-AND-TIPS.md#smps-bode-plots-fra) — read the log
([Step 4](FAQ-AND-TIPS.md#step-4-check-the-log)) and check in the waveform that the circuit
had settled before the stimulus started
([Step 5](FAQ-AND-TIPS.md#step-5-check-steady-state-in-the-waveform)) — rather than
trusting the first plot that appears.

---

*See also: [SIMULATION-COMMANDS-REFERENCE.md](SIMULATION-COMMANDS-REFERENCE.md) for .OPTIONS details, [CIRCUIT-ELEMENTS-REFERENCE.md](CIRCUIT-ELEMENTS-REFERENCE.md) for component parameters*
---

*Documentation source: [github.com/analogdevicesinc/ltspice-reference](https://github.com/analogdevicesinc/ltspice-reference)*
