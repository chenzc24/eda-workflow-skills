---
name: spectre-simulation
description: Reminders for configuring, running and auditing Cadence Spectre transistor-level simulations from the command line. Covers engine and preset choice (Spectre, APS, Spectre X, FastSPICE), netlist views, parasitic handling (extracted netlists, DSPF, model-vs-PEX double counting), model sections and parameter precedence, tolerances, integration methods, time step, convergence, Monte Carlo, and post-run log checks. Use when writing or reviewing a Spectre deck, comparing pre- and post-layout results, or checking what a finished run actually did.
---

# Spectre Simulation Configuration Reference

A reminder for agents that build, run and audit transistor-level pre-layout and post-layout simulations with Spectre from the command line. Each matrix gives what a setting changes, when to use it, its pitfalls, and where to check it.

Judge what a run did from the deck that was actually submitted (`input.scs` and everything it includes) and the Spectre log of that run. Saved setup files come next; descriptions of a setup by people or GUIs are never enough on their own. When this document and `spectre -h` of the version in use disagree, `spectre -h` wins.

---

## 1. Overview

| Dimension | Main options | What it changes | Most common pitfall | Where to check |
|---|---|---|---|---|
| Simulator engine | Spectre, APS, Spectre X, XPS, UltraSim, AMS | Algorithms, accuracy, capacity | Comparing results from different engines or presets as if equal | Launch command in the log |
| Circuit source | Netlister view lists, config, direct netlist | Which implementation each instance uses | A sub-block still schematic in a "post-layout" run | `View name:` above each `subckt` |
| Parasitics | None, extracted netlist, DSPF | Whether layout R/C are included, and how they connect | Wrong port order; wrong ground net | Netlist; DSPF lines in the log |
| Model sections | Process corner, device family, statistics, pre/post sections | Which model cards load | Families on different corners; a section left out | `include ... section=` in the deck |
| Device parameters | Instance, global, model default | Parameters each device actually uses | Global switches and instance values overriding each other | Device lines in the netlist; model file |
| Temperature | `temp`, `tnom` | Simulation and parameter measurement temperature | Changing `tnom` when the model card sets its own | Options printed in the log |
| Analysis | dc / ac / noise / tran / pss / montecarlo | Which equations are solved | AC and noise depend on the operating point | Analysis statements |
| Accuracy preset | `errpreset`, Spectre X `+preset`, APS `++aps` | Bundle of tolerances, method, step limit | Spectre X ignores netlist solver options by default | Effective settings in the log |
| Tolerances | `reltol`, `vabstol`, `iabstol`, `relref`, `lteratio` | Newton and truncation-error tests | Reading `reltol=0.1%` as 0.1% accuracy | Log |
| Integration method | euler / trap / gear2 and "only" variants | Numerical damping and ringing | Trap ringing raises the FFT floor; Gear hides instability | Log |
| Time step and sampling | `maxstep`, breakpoints, strobe, `outputstart` | Where time points fall | FFT samples taken from interpolated points | Log; time axis of results |
| Convergence and initial state | `nodeset`, `ic`, `gmin`, `homotopy`, `skipdc` | OP and transient start | `gmin` adds fake leakage; DC ignores `ic` | OP in the log |
| Statistics and sweeps | `sweep`, `alter`, `altergroup`, `montecarlo` | Combinations of repeated runs | Seed, corner or mismatch scope not recorded | Deck |

---

## 2. Simulator engines

### 2.1 Engines and what they change

| Engine | Invocation | Accuracy model | Capacity | Notes |
|---|---|---|---|---|
| SPICE2 / SPICE3 / HSPICE | Separate simulators | Check only the Newton update criterion, so slow progress can look converged; truncation error controlled on charge | — | `tstep` is an upper bound and print interval, unlike Spectre's `step`. When porting decks, expect different convergence and step behaviour |
| Spectre (baseline) | `spectre` | Checks update and residue; truncation error controlled on voltage | Reference accuracy | Baseline for all comparisons |
| Spectre APS | `+aps` (more accurate) or `++aps` (faster); `+postlayout`, `+lite`, `+mt=N` | Baseline accuracy, core time-step algorithm unchanged; designed to give identical results | Much faster than baseline; tens of millions of RCs without reduction | Better convergence than baseline |
| Spectre X | `+preset=cx\|ax\|mx\|lx\|vx`, `+mt`, `+xdp` (distributed), `+postlpreset` | Presets trade accuracy for speed from cx to vx; netlist solver options ignored unless `-preset_override` | Higher performance and capacity than baseline | See §7.1 |
| Spectre XPS | `+xps +mt=N +cktpreset=… +speed=…` | FastSPICE: partitions and simplifies the circuit | Large circuits; `+cktpreset` targets dram, sram, sram_pwr, pcram, flash | Options for parasitic reduction, partitioning and analog accuracy. Static and dynamic circuit checks run only on APS and XPS |
| UltraSim | Input file `input.ckt`, not `input.scs` | FastSPICE | — | Cannot be the AMS solver for Monte Carlo |
| AMS Designer | Spectre or APS as the analog solver; co-simulates with Xcelium | Accuracy of the chosen solver | Mixed analog and RTL | Monte Carlo only with a Spectre or APS solver |
| SpectreRF | `pss`, `pnoise` analyses on Spectre or APS | Periodic steady state and periodic noise | — | Optional add-on |

### 2.2 Which engine for which job

| Job | Engine | Rule |
|---|---|---|
| Precision analog: FFT, noise floor, settling, offset | Spectre, APS `+aps`, or Spectre X cx/ax | Prove accuracy by tightening one point (§12) |
| Large post-layout analog | APS `++aps +postlayout`, or Spectre X with `+postlpreset` | Keep the post-layout mode fixed across comparisons (§4.4) |
| Large digital or memory, functional | XPS or UltraSim (FastSPICE) | Cross-check precision analog metrics on a full-accuracy engine |
| Mixed analog + RTL | AMS Designer | — |
| Sampled or periodic noise, RF | SpectreRF analyses | — |
| Monte Carlo; device checks (`assert`, `checklimit`) | Spectre, APS, or AMS with a Spectre/APS solver | — |

- The same netlist can give different results on different engines or presets. Record the full launch command with every result.
- Compare two results only when engine and preset match, or after showing the metric does not move between them.

---

## 3. Netlist generation and hierarchy

A deck generated from Virtuoso reflects the netlister's view selection. Use the rules below to interpret it, then check the netlist itself.

| Mechanism | How the implementation is chosen | Pitfalls |
|---|---|---|
| Switch / stop view lists | For each instance the netlister takes the first existing view in the switch list. If that view is also in the stop list, it writes the instance and does not descend | An instance with none of the listed views is an error; view lists can be set per instance by property |
| config view | Default view lists plus bindings by cell, instance or occurrence, stored in the config (`expand.cfg`) | Two occurrences of one cell can bind to different views; only the netlist shows the result |
| Direct netlist | `include` a written subcircuit | Port order is not checked; verify it yourself |

Check `View name:` for each key block, and compare each `subckt` port list with the instance that uses it.

---

## 4. Parasitics

### 4.1 How parasitics enter

| Method | Devices from | R/C from | How ports map | Good for | Pitfalls |
|---|---|---|---|---|---|
| Schematic netlist | Schematic | None, except model-side estimates | Schematic ports | Pre-layout | Pre-layout model sections may include parasitic estimates (4.3) |
| Extracted netlist (`include`, or an extracted view bound at netlisting) | Layout extraction | Netlist | `subckt` port **order** | Post-layout | If the order differs from the testbench instance, signals are miswired; the extraction must match the current layout and runset |
| DSPF: `dspf_include "x.dspf" port_order=sch` | Layout extraction (in the DSPF) | DSPF | `port_order=sch` (default) follows the schematic subcircuit and needs the same port count and names; `port_order=spf` uses the DSPF order | Large netlists; RC reduction | Check the file with `spfchecker`; confirm the substitution in the log. Other parameters: `extra_port`, `bus_delim`, `case_sensitive`, `selected_inst`, `shortPins` |
| Hand-written estimates in an included file | Schematic | Estimates | Node names | Before layout exists | Remove once layout exists, or they add to the extraction |

### 4.2 Extraction types

| Type | Contains | Good for | Cost and risk |
|---|---|---|---|
| Devices only | Layout devices and LDE parameters | Layout effects on devices | No wiring parasitics |
| C (to ground) | Each net's capacitance to ground | Load, power, ordinary delay | No crosstalk; zero wire resistance |
| C + CC | Ground plus coupling capacitance | Charge injection, switch coupling, capacitor arrays | Large netlist; no resistance |
| R | Wire resistance | IR drop, power networks | No time constants |
| RC | Resistance plus ground capacitance | RC delay on long wires | No crosstalk |
| RCC | Resistance, ground and coupling capacitance | Precision analog, sampling, clocks | Largest netlist; tiny resistors slow convergence |

**Tiny resistors:** resistors below `minr` are raised to `minr` (default 1 mΩ; do not lower it). With many tiny resistors, loosen `iabstol`.

### 4.3 Who models what: double counting and omission

For one physical parasitic:

| | PEX does not extract it | PEX extracts it |
|---|---|---|
| **Model side on** | Counted once by the model ✔ | **Counted twice** ✘ |
| **Model side off** | **Missing** ✘ | Counted once by PEX ✔ |

"On" or "off" means the value **each instance actually uses**. An explicit instance parameter overrides the subcircuit or model default. For a global parameter defined twice, see 5.2.

Items that commonly overlap (details depend on the PDK and runset):

| Physical item | Model side | PEX side | How to check |
|---|---|---|---|
| Gate resistance | BSIM `rgatemod`, or a PDK switch | Gate poly and contact resistance | Resistors on gate nodes (`*_g`); switch value on the instance |
| S/D diffusion and contact resistance | `rdsmod`, `nrd`/`nrs` × sheet resistance | Contact and diffusion resistance | `nrd/nrs` and model switches; resistors on S/D nodes |
| Junction capacitance | From instance `ad/as/pd/ps` | Usually not extracted again | Instances carry area and perimeter; schematics should too |
| Gate-contact and poly-contact coupling | PDK pre-layout switches | Coupling caps near the device | Switch value; caps next to the device |
| LOD / WPE | Instance `sa/sb/sca/scb/scc…`; defaults in pre-layout | Written by LVS extraction | Present on post-layout device lines. Not a parasitic, but a pre/post difference |
| MOM / MIM capacitors | Device model includes internal coupling | Rules exclude the device region by marker | A custom capacitor with the marker but no recognised device may lose its capacitance **silently** |
| Resistor devices | Body plus end resistance | Rules exclude the body | Device value vs extracted wire resistance |

**Pre/post sections:** some PDKs provide sections that switch on model-side estimates of these items for pre-layout. The extracted netlist then switches them off per instance. Section names are PDK-specific; check item by item.

### 4.4 Post-layout solver modes

| Option | Effect | Note |
|---|---|---|
| APS `+postlayout[=hpa\|upa\|legacy\|legacy_rf]` | `hpa` includes RC reduction; `upa` has hpa accuracy with reduction off | Keep fixed in pre/post comparisons, or reduction error mixes into the difference |
| Spectre X `+postlpreset=off\|cx\|ax\|mx\|lx\|vx` | Spectre X post-layout preset | Same |

---

## 5. Model cards and sections

### 5.1 Kinds of section

| Kind | Example (PDK-defined names) | Role | Pitfall |
|---|---|---|---|
| Process corner | `tt` `ss` `ff` `sf` `fs` | Global process shift | — |
| Device-family sections | MOS, resistor, MOM, BJT/diode, inductor | One corner often needs several | All on the same corner; a missing one leaves a device type without a model or with the wrong one |
| Top-level wrapper | e.g. `top_tt` including the family sections | One line per corner | An expanded deck no longer shows the wrapper; follow what it includes |
| Statistical sections or switches | process / mismatch distributions | For `montecarlo` | The chosen `variations` must exist in the included statistics |
| Pre/post sections | PDK-specific | Model-side parasitic estimates on/off | See 4.3 |

### 5.2 Rules

| Rule | Detail |
|---|---|
| Included files | An included file starts in SPICE mode, so a Spectre file must begin with `simulator lang=spectre`. A section may itself include more files or sections |
| Instance override | An explicit instance parameter overrides the default. Judge two decks equivalent by effective device parameters, not by what they include |
| Redefinition | A global parameter defined twice: with the default `redefinedparams=error` the run stops (SFE-59); with `warning` or `ignore` only the **last** definition is kept; `redefinableparams` lists exempt parameters. A scope option such as `scalefactor` set twice gives SFE-1131 and the last value is used |
| Temperature | `options temp=` is the simulation temperature; `options tnom` is only the default measurement temperature, and a model card's own `tnom` wins |
| Scaling | `scale` scales instances, `scalem` models, `scalefactor` is technology scaling for model providers; effective scale = `scale × scalefactor`; `scalefactor` cannot be swept or altered. Shrink-process model files may set `scalefactor`; the extracted netlist must use the schematic's dimension convention, or sizes scale twice |
| Binning | Selected when `lmin ≤ l < lmax` and `wmin ≤ w < wmax`; first match wins; the instance must give `l` and `w`. Check the behaviour when nothing matches before relying on it |
| SOA checks | Model cards can set `vgs_max`, `vds_max`, `vgd_max`, `vbd_max`, `vgb_max`, … (default infinity); exceeding one gives `CMI-275x`. `options soa_warn=no` disables the check; `maxwarns` limits warnings per analysis. Decide whether a warning is real stress or a limit near the nominal supply. `+param` soft limits catch wrong device types and W/L in the wrong unit |
| Old models | Meyer capacitance does not conserve charge; tighter `reltol` reduces but cannot remove the error |

---

## 6. Analysis types

| Analysis | Prerequisite | Key parameters | Pitfalls |
|---|---|---|---|
| `dc` (OP) | Caps open, inductors shorted; `ic` and time-varying parts ignored | `nodeset`, `homotopy` | In multistable circuits the guess picks the solution |
| `dc` sweep | Each point starts from the previous | `param=`, `start/stop/step` | Large steps can jump branches |
| `ac` | OP first | `mag=`, `start/stop/dec` | Source DC values change the OP and the result |
| `noise` | As ac | `(out 0)`, `iprobe=` | Integrate the PSD (V²/Hz), never rms; input-referred = output PSD / \|gain\|² |
| `tran` | From the DC OP or `ic` | §7 | Accuracy = tolerances + method + step |
| `tran` + transient noise | — | `noisefmax` (nonzero enables), `noisefmin` (default 1 Hz), `noiseseed`, `noisescale` | Bandwidth must cover the circuit's noise bandwidth; max step limited to **0.5/noisefmax**; one seed is one sample |
| `pss` + `pnoise` | Stable period | `period` (or `fund`), `harms` | Suited to switched/sampled circuits; faster and more repeatable than transient noise; needs SpectreRF |
| `montecarlo` | Models with statistics | `numruns` (default 100, nominal excluded), `firstrun`, `seed`, `variations=process\|mismatch\|all` (default process), `sampling=standard\|lhs\|lds`, `donominal` | Same `seed` and `firstrun` reproduce a run |
| `alter` / `altergroup` | — | `param=`, `dev=` | Analyses run in netlist order; `altergroup` not inside subcircuits, its options support only `temp`, `tnom`, `scale` |
| `info` | — | `what=oppoint` (default), `where=…` (default logfile) | — |

---

## 7. Accuracy, integration method and time step

### 7.1 Presets

**`errpreset`** (check `spectre -h tran`; the table has changed between versions):

| errpreset | reltol | lteratio | relref | method | maxstep |
|---|---|---|---|---|---|
| liberal | ×10 | 3.5 | sigglobal | trapgear2 | (tstop−tstart)/50 |
| moderate (default) | unchanged | 3.5 | sigglobal | traponly | (tstop−tstart)/50 |
| conservative | ×0.1 | 10 | alllocal | gear2only | (tstop−tstart)/100 |

- After scaling, `reltol` is capped at 0.01; `maxstep` never exceeds the table value.
- Explicit options override the preset. Start unfamiliar circuits with conservative.

**Fast-simulator presets**

| Preset | Effect | Note |
|---|---|---|
| APS `+aps` / `++aps=liberal\|moderate\|conservative` | `++aps` is faster | Start at moderate; relax toward liberal if accuracy is good, tighten toward conservative if not |
| Spectre X `+preset=cx\|ax\|mx\|lx\|vx` | Accuracy falls, speed rises from cx to vx | Ignores netlist solver options (`errpreset`, `maxstep`, `reltol`, …) by default. `-preset_override` honours all; `-preset_override="reltol,method"` honours only those listed. Even with the override, effective values can differ from the table (e.g. `errpreset=conservative` logged as `conservative_sigglobal`, relref sigglobal instead of alllocal); read them from the log |

### 7.2 Tolerances

| Parameter | Role | Default | When to change |
|---|---|---|---|
| `reltol` | Relative tolerance for Newton and truncation-error tests | 1e-3 | Tighten first for error-sensitive circuits; typical range 1e-6 to 1e-2 |
| `vabstol` | Absolute voltage tolerance (SPICE `vntol`) | 1 µV | Loosen for high-voltage circuits |
| `iabstol` | Absolute current tolerance (SPICE `abstol`) | 1 pA | Loosen for power circuits or many tiny resistors |
| `relref` | Reference: pointlocal / alllocal / sigglobal / allglobal | From the preset | Local when levels differ widely between nodes; alllocal for macromodels with huge internal values |
| `lteratio` | Loosening factor in the truncation test; half of SPICE `trtol` | From the preset | Never below 1, rarely tightened; for charge conservation tighten `reltol` and loosen `lteratio` by the same factor |
| `maxiters` | Newton limit per point | 150 for DC | About 50 can help transient convergence |

- Absolute tolerance ≈ 1e-6 of the largest similar quantity, never below 1e-9 of it.
- `reltol=0.1%` does not mean 0.1% accuracy.

### 7.3 Integration methods

| method | Behaviour | Damping | Good for | Risk |
|---|---|---|---|---|
| `euler` | Backward Euler only | Heavy | Near discontinuities; DC through transient | Low accuracy; smears oscillation |
| `trap` | Trapezoidal where possible, BE where needed | None | General circuits | Alternating ringing on stiff circuits |
| `traponly` | Almost always trapezoidal; BE at breakpoints | None | High-Q, oscillators, FFT | Ringing raises the FFT floor and corrupts capacitor currents |
| `gear2` | Gear2 where possible, BE where needed | Some | Looser tolerances | Lowers apparent Q; can hide instability |
| `gear2only` | Almost always Gear2 | Some | Slow transients with supply-current ringing | Prettier is not more accurate |
| `trapgear2` | Alternates trapezoidal and Gear2 | Medium | Compromise; used by liberal | — |

Without `method`, `errpreset` decides; moderate gives `traponly`.

### 7.4 Time step and breakpoints

| Item | Rule |
|---|---|
| `maxstep` | Easily overused; tighten `reltol` first. Needed for oscillator start-up (≤ 1/10 period), sinusoidal circuits (10–20 points per period) and Fourier analysis |
| `step` | In Spectre the **minimum** step, for algebraic signals; SPICE `tstep` is an upper bound and print interval |
| Breakpoints | A time point lands on every source corner, with BE there. PWL corners in different sources that are close but unequal force many tiny steps, since the step at most doubles per step |
| Transient noise | Max step = 0.5/noisefmax, so higher `noisefmax` means smaller steps |

### 7.5 FFT and distortion from transient

- Strobe so each sample is a real time point, not an interpolation; otherwise `maxstep ≤ T/100` with a tight `reltol`.
- Strobe parameters: `strobeperiod` (interval), `skipstart` / `skipstop` (range), `strobedelay` (first-sample offset from `skipstart`), `strobeoutput=strobeonly|all|none` (default strobeonly).
- Keep breakpoints and abrupt activity anywhere in the circuit out of the window; they raise the noise floor.
- Use `traponly` or `gear2only` and a tight `reltol`.
- Each extra time constant simulated before the window lowers the residual transient by about 10 dB.

---

## 8. Convergence and initial state

| Tool | Effect | Note |
|---|---|---|
| `nodeset` | Initial DC guess through 1 Ω × `rforce`, then released; result is still an equilibrium | Needed for multistable circuits; asymmetric nodesets on symmetric circuits |
| `force` | Stays connected for the whole DC solve | Result is not an equilibrium; avoid |
| `ic` | Transient start voltages, not released; DC OP and sweeps ignore it | Spectre warns if computed values differ from those given |
| `skipdc` | `yes` / `waveless` / `rampup` / `autodc` | Initialisation must then be defined otherwise |
| `gmin` | 1/gmin across potentially floating nodes and MOS drain–source | Default 1e-12 S adds pA to off devices, which can be a large share of real leakage. A gmin that helps convergence also hurts accuracy |
| `homotopy` | On failure tries gmin / source / dptran / ptran | Fix one only after it proves reliable |
| `rforce` | Resistance for nodesets and ics; default 1 Ω | Lower it with very small node resistances |
| `cmin` | Minimum node capacitance (~1 fF) | Helps transient convergence |
| DC through transient | Ramp sources, `method=euler`, `lteratio` 50–500, then `writefinal` / `readns` | — |
| Diagnosis | `diagnose=yes`, `+param`, `info what=nodes` | The parameter sanity check fixes many convergence problems |

Common causes: netlist or parameter errors, floating subcircuits, inductor loops, idealised devices, model discontinuities.

---

## 9. Output and saving

| Item | Options | Note |
|---|---|---|
| What to save | `save=all\|lvl\|allpub\|lvlpub\|selected\|none\|nooutput` (default selected; becomes allpub if nothing is named); `nestlvl` (1 = top); `currents=all\|nonlinear\|selected\|none` | More saved = more disk and time; hierarchical signals by netlist path |
| Start of saving | `outputstart`: output saved only after this time | Saving only, not solving |
| Format | `-format psfxl\|psfbin\|psfascii\|nutbin\|fsdb…`, `-raw <file or dir>` | — |

---

## 10. Sweeps, corners and Monte Carlo

| Mechanism | Good for | Note |
|---|---|---|
| `sweep param=… { analyses }` | Nested sweeps, including `param=temp` | — |
| `alter` / `altergroup` | Rerun with changed device or model parameters | Netlist order; `altergroup` limits in §6 |
| One deck per PVT corner | Process corner via `section=`, voltage via `parameters`, temperature via `options temp=` | Record corner, deck hash and log per point |
| `montecarlo` | Mismatch, yield | Record `seed`, `firstrun`, `variations` and any mismatch scope |
| RC corner | Pick the extraction for that corner | Independent of the device process corner; record both |

---

## 11. Decks generated by ADE / Maestro

| What | Where | Use |
|---|---|---|
| Deck actually simulated | Under the run's results directory (`…/results/data/<history>/`), each point and test has a `netlist/` directory with `input.scs` and the circuit netlist, plus a `psf/` result directory. Layout varies by version: `find <history> -name input.scs` | Ground truth |
| View bindings | The config view's `expand.cfg` | Which view each cell was netlisted from |
| Model files, sections, corners | The saved ADE/Maestro state (e.g. `maestro/active.state`) | What the setup intended, to compare with the deck |
| Rerun | `spectre` on the saved `input.scs` with the launch options from the original log | Reproduce without the GUI |

---

## 12. Checklist

`input.scs` is the entry deck, `<netlist>` the circuit netlist, `spectre.out` the log.

- Version: `grep -m1 '^Version' spectre.out`
- Launch options: `grep -nE '\+preset=|\+\+?aps|-preset_override|\+postl' spectre.out`
- Spectre X honouring netlist options: `grep -nE 'Spectre X preset=|preset_override enabled' spectre.out`
- Effective transient settings: `grep -nE '^\s*(errpreset|reltol|method|maxstep|lteratio|relref) =' spectre.out` (`reltol` appears twice: the option, then the effective transient value)
- Views: `grep -n 'View name:' <netlist>`
- Model sections: `grep -nE '^\s*include .*section=' input.scs`
- Parasitic switches: PDK switch values on device lines; resistors touching gate nodes: `grep -E '^\s*r' <netlist> | grep -cE '_g[ )]'`
- Extraction contents: `grep -cE '^\s*r' <netlist>`, `grep -cE '^\s*c' <netlist>`, and caps between two non-ground nets
- Redefinition: `grep -nE 'SFE-1131|SFE-59|SFE-2297' spectre.out`
- SOA and hidden warnings: `grep -c 'CMI-275' spectre.out`; `grep -n 'warnings suppressed' spectre.out`
- DSPF substitution: `grep -nE 'Processing DSPF file|Reading file: .*\.dspf' spectre.out`
- Completion: `grep -nE 'spectre completes with|Number of accepted tran steps' spectre.out`
- Accuracy: rerun one point with `reltol` ÷10, a stricter preset, or a smaller `maxstep`, and compare the final metric
- Statistics: `grep -nE 'noiseseed|seed=|firstrun' input.scs`
- Reproduction record: deck and netlist hashes, model paths, launch command, log, raw directory
