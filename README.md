<div align="center">

# ICsprout55 Open Source PDK Tests

**Test cases and verification resources for the ICsprout55 Open Source PDK.**

Digital · Analog · Mixed-signal

[Results](#results) · [Installation](#installation) · [Quick Start](#quick-start) · [Usage](#usage) · [License](#license)

</div>

---

## Results

The table summarizes digital, analog, and mixed-signal test cases for the ICS55 PDK. Each row links to a design directory and lists the design targets alongside the layout and signoff results. A dash (—) indicates that the image or result has yet to be published.

The [Quick Start](#quick-start) uses **LibreLane v3.0.19** as the reference version for the digital flow. When comparing signoff results, check the PDK revision, tool versions, operating conditions, and verification settings recorded for each run.

| Test directory | Description and specifications | Chip layout | Signoff results |
| --- | --- | :---: | :---: |
| [`dig/spm`](dig/spm/) | **Unsigned serial/parallel multiplier**<br>32-bit serial input × 32-bit parallel input, 64-bit serial output by default.<br>10 ns target clock period. | — | — |

## Installation

Clone the repository into your workspace. Each test directory contains its own design files and configuration, so you can browse the cases without a build step.

```bash
git clone https://github.com/myyerrol/icsprout55-pdk-tests.git
```

## Quick Start

This example takes the [serial/parallel multiplier](dig/spm/) from Verilog RTL to a routed layout using LibreLane's Nix shell and a manually installed `ics55llulpA` PDK. The PDK must include LibreLane configuration files for the technology and the selected standard cell library.

With Nix installed, start in the workspace where you cloned `icsprout55-pdk-tests/`. Clone LibreLane alongside it if you have not already done so, then enter the shell.

```bash
git clone https://github.com/librelane/librelane.git
nix-shell librelane/shell.nix
```

Inside the shell, set `PDK_ROOT` to the absolute path of the directory **containing** `ics55llulpA/`. For example, if the PDK is at `/opt/pdks/ics55llulpA/`, use `/opt/pdks`. Change into the test directory so LibreLane can read [`config.yaml`](dig/spm/config.yaml) and resolve the design files.

```bash
export PDK_ROOT=/opt/pdks
cd icsprout55-pdk-tests/dig/spm
```

Run the full RTL-to-GDSII flow. The `--manual-pdk` flag tells LibreLane to use the local PDK selected by `--pdk-root` and `--pdk`.

```bash
librelane --manual-pdk --pdk-root "$PDK_ROOT" --pdk ics55llulpA config.yaml
```

LibreLane writes each run to `runs/<run-tag>/` inside the test directory. After a successful run, look in `final/` under that run for the exported design files. To inspect the most recent run, stay in `dig/spm/` and choose one of the following commands.

Use **KLayout** to view the DEF layout with the PDK's layer mapping and inspect individual layers, pins, and routes.

```bash
librelane --manual-pdk --pdk-root "$PDK_ROOT" --pdk ics55llulpA \
  --last-run --flow openinklayout config.yaml
```

Use **OpenROAD** to explore the design database, trace timing paths, and inspect the clock tree or routing density.

```bash
librelane --manual-pdk --pdk-root "$PDK_ROOT" --pdk ics55llulpA \
  --last-run --flow openinopenroad config.yaml
```

## Usage

Choose a case from [Results](#results) and open its directory to find the design inputs and verification files. When comparing runs, record the PDK revision, tool versions, and test configuration alongside the reports so that differences can be traced to a specific change.

### Digital

Digital test cases are organized under [`dig/`](dig/), with one directory per design. Start by reviewing the RTL sources, design parameters, and clock and reset requirements. If the case includes a testbench, run it to check the design's behavior against the expected outputs.

For cases that use LibreLane, follow the [Quick Start](#quick-start) and substitute the selected design's directory for the example directory. Before running the flow, check the top-level module, source files, timing constraints, and pin assignments in the case configuration. After implementation, inspect the layout and compare the timing and physical verification reports with the design targets.

### Analog

**Planned.** Analog cases will live under `ana/`. Each case will describe the circuit, its bias conditions, and the measurements used to evaluate it. Results should identify the device models, process corner, supply voltage, and temperature so readers can reproduce the operating conditions.

### Analog and Mixed-Signal

**Planned.** The `ams/` cases will focus on interactions between analog circuits and digital logic. A test case might apply a digital control sequence to an analog block and check whether its output settles within the specified voltage range and time window.

### Regression Tests

**Planned.** Regression scripts will run a selection of cases against a PDK revision. The goal is to compare each case with a known baseline and trace a changed measurement or failed check back to the relevant log and design inputs.

### Continuous Integration

**Planned.** Continuous integration (CI) will automate selected regression checks when the repository changes. This section will document the workflow triggers, the cases covered by each job, and how to reproduce a failure locally.

## License

This repository is licensed under the [Apache License 2.0](LICENSE).
