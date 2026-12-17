# oegem: scenario tools for the Oxford Economics Global Economic Model

`oegem` is a Python toolkit, with a small MATLAB mirror, for the web API of the Oxford Economics Global Economic Model (GEM). It picks a model release, reads the release's catalog, data, variable metadata and equations, solves scenarios written in YAML or as `.3fs` command files, and turns the results into tables, workbooks and charts. It is meant for economists who run GEM scenarios from scripts and know some Python. An Oxford Economics subscription with API access is needed for live use. Every command also runs offline in demo mode, on a synthetic backend built into the toolkit, so the whole workflow can be tried without a token.

> **The codes in this README are fictional.** Indicator codes such as `AAA`, `BBB`, `FFF` and `LLL`, group codes `ALPHA`, `BETA` and `GAMMA`, and release names such as `Demo26_2 5yr` belong to the demo backend. They work only in demo mode. Real codes come from the user's own catalog (`python -m oegem catalogue search`). The shock sizes are round numbers that show the syntax.

## Contents

| Section | Sub-sections |
|---|---|
| [Requirements and setup](#requirements-and-setup) | [Python and dependencies](#python-and-dependencies), [Two ways to run the toolkit](#two-ways-to-run-the-toolkit), [A project folder outside the repository](#a-project-folder-outside-the-repository), [MATLAB setup](#matlab-setup), [TLS behind a corporate proxy](#tls-behind-a-corporate-proxy) |
| [Inputs the user supplies](#inputs-the-user-supplies) | |
| [The workflow at a glance](#the-workflow-at-a-glance) | |
| [Worked example in demo mode](#worked-example-in-demo-mode) | [Step 1: create a project folder](#step-1-create-a-project-folder), [Step 2: write the input files](#step-2-write-the-input-files), [Step 3: validate and show the scenarios](#step-3-validate-and-show-the-scenarios), [Step 4: dry run](#step-4-dry-run), [Step 5: run](#step-5-run), [Step 6: look at the run folder](#step-6-look-at-the-run-folder), [Step 7: report](#step-7-report), [Step 8: one chart](#step-8-one-chart) |
| [The same run on the live service](#the-same-run-on-the-live-service) | |
| [Input file reference](#input-file-reference) | [Run config](#run-config), [Scenario files](#scenario-files), [Shock types](#shock-types), [Profiles](#profiles), [Command files (.3fs)](#command-files-3fs), [resolve: levels](#resolve-levels), [Report config](#report-config), [Aggregate weights](#aggregate-weights) |
| [Other commands](#other-commands) | [auth](#auth), [releases](#releases), [catalogue](#catalogue), [data](#data), [meta](#meta), [profile](#profile), [equations, params and deps](#equations-params-and-deps), [scenario](#scenario), [plot](#plot), [compare-releases](#compare-releases), [workspace](#workspace), [check-leaks](#check-leaks) |
| [Use from Python](#use-from-python) | |
| [MATLAB mirror](#matlab-mirror) | |
| [Outputs and conventions](#outputs-and-conventions) | [The run folder](#the-run-folder), [The long frame](#the-long-frame), [Measure chains](#measure-chains), [Which deviation to use](#which-deviation-to-use), [Periods](#periods), [Run statuses](#run-statuses), [Exit codes](#exit-codes) |
| [Confidentiality](#confidentiality) | |
| [Troubleshooting](#troubleshooting) | |
| [Status and known limits](#status-and-known-limits) | |
| [License](#license) | |

### Command index

Every command runs as `python -m oegem <command>`. Add `--demo` (before or after the command name) to run it on the synthetic backend; `-v` logs more and `-vv` adds tracebacks.

| Command | What it does | Section |
|---|---|---|
| `auth status`, `auth token` | check the token and its expiry; fetch a token by password login | [auth](#auth) |
| `releases`, `releases resolve SPEC` | list model releases; show which release a spec picks | [releases](#releases) |
| `catalogue indicators\|groups\|shocks\|search` | list or search the indicator and group codes of a release | [catalogue](#catalogue) |
| `data` | fetch values (levels) of a release or solved forecast as a long table | [data](#data) |
| `meta` | variable metadata: units, scaling, history end, annualization, base years | [meta](#meta) |
| `profile` | one row per economy with a heuristic class: full, satellite, annual-only, aggregate | [profile](#profile) |
| `equations`, `params`, `deps` | export equations; list the numbers in them; trace what an equation uses | [equations, params and deps](#equations-params-and-deps) |
| `scenario validate\|show\|build\|diff` | check, print, convert and compare scenario files | [scenario](#scenario) |
| `run CONFIG` | solve the scenarios of a run config, fetch the results, write a manifest | [Step 5](#step-5-run), [Run config](#run-config) |
| `report CONFIG` | tables, workbook, Markdown, HTML and a PDF chart book from a run folder | [Step 7](#step-7-report), [Report config](#report-config) |
| `plot` | one chart of one indicator across groups | [plot](#plot) |
| `compare-releases A B` | two releases side by side, with the revision B minus A | [compare-releases](#compare-releases) |
| `workspace ls\|mkdir\|mv\|archive\|rm` | list and organize folders and forecasts in the API workspace | [workspace](#workspace) |
| `check-leaks` | scan files or git content for credentials and model content | [check-leaks](#check-leaks) |

## Requirements and setup

### Python and dependencies

Python 3.9 or newer; the test suite was last run on Python 3.14. The toolkit has no package metadata, so it is not installed with pip; only its dependencies are:

```bash
python -m pip install requests numpy pandas matplotlib openpyxl pyyaml
```

Optional extras:

```bash
python -m pip install truststore   # TLS behind a proxy that re-signs traffic (see below)
python -m pip install pyarrow      # .parquet output; csv and xlsx work without it
python -m pip install pytest       # the offline test suite
```

### Two ways to run the toolkit

The package is the folder `oegem/` at the root of the repository. Python finds it in either of two ways.

| Way | How |
|---|---|
| From the repository folder | `cd "<path-to>/OE-GEM-scenario-tools"`, then `python -m oegem ...` |
| From any folder | put the repository folder on `PYTHONPATH`, then `python -m oegem ...` from the project folder |

```powershell
# PowerShell, for the current session
$env:PYTHONPATH = "<path-to>/OE-GEM-scenario-tools"
```

```bash
# bash, zsh or Git Bash, for the current session
export PYTHONPATH="<path-to>/OE-GEM-scenario-tools"
```

Check the setup:

```bash
python -m oegem --version
```

```text
oegem 0.2.0
```

The offline test suite runs from the repository folder with `python -m pytest` (389 tests, all on the demo backend; no network access).

### A project folder outside the repository

Keep configs, scenario files and outputs in a project folder **outside** the repository and run the toolkit from there with `PYTHONPATH` set. The repository's `.gitignore` ignores outputs, data files and `.3fs` files, but not `.yaml` files, so scenario and run configs kept inside the repository could be committed by mistake. Relative paths inside a config file start from that file's folder, so the project folder can sit anywhere.

### MATLAB setup

MATLAB is optional. The functions in `matlab/` need no toolboxes. Add the folder to the path once per session:

```matlab
addpath('<path-to>/OE-GEM-scenario-tools/matlab')
```

The [MATLAB mirror](#matlab-mirror) section lists the functions. MATLAB has no demo mode.

### TLS behind a corporate proxy

Some corporate networks inspect encrypted traffic and re-sign it with their own certificate authority, which Python does not trust by default; API calls then fail with `CERTIFICATE_VERIFY_FAILED`. The `OE_TLS` environment variable chooses how certificates are checked. Verification stays on in every mode.

| `OE_TLS` | Effect |
|---|---|
| `auto` (default) | the operating system's certificate store through truststore when truststore is installed, else `default` |
| `truststore` | always the operating system's store; stops with a how-to if truststore is missing |
| `relaxed` | Python's standard checks without the strict X.509 flag that Python 3.13 and newer add; some proxy certificates fail that flag |
| `default` | leaves the settings of requests unchanged |

In most offices installing truststore and leaving `OE_TLS` unset is enough. If calls still fail, set `$env:OE_TLS = "relaxed"` (PowerShell) or `export OE_TLS=relaxed` (bash). `auth status` reports the mode in use. The client retries dropped connections and busy replies (HTTP 429, 502, 503, 504) up to five times.

## Inputs the user supplies

| Input | What it is | Where it goes | Required |
|---|---|---|---|
| API token | bearer token from the model API's get-token page; lasts about 24 hours | `OE_TOKEN` environment variable, nowhere else | live use |
| Release spec | the model release used as the input forecast: a path, a forecast id, a release name or `latest[:horizon]` | `model.release` (run config), `--release` (other commands), `OEGEM_RELEASE` | yes; live, a path or an id for now ([Status](#status-and-known-limits)) |
| Solve range | first and last period that the model solves | `solve.from`, `solve.to` (run config); `solve:` per scenario | yes |
| Fetch selection | indicators, groups and periods to download after the solves | `fetch.indicators`, `fetch.groups`, `fetch.from`, `fetch.to` (run config) | indicators and groups |
| Scenario definitions | the shocks: structured shocks, raw commands or `.3fs` files | a scenario file (YAML), `.3fs` files, or inline `scenarios:` in the run config | at least one scenario |
| Run config | ties release, solve range, scenarios, fetch and output together | `run.yaml` ([reference](#run-config)) | for `run` |
| Report config | which variables, transforms, periods, groups and files to produce | `report.yaml` ([reference](#report-config)) | for `report` |
| Aggregate weights | weighted averages over groups | a groupings file or inline `aggregates:` in the report config ([reference](#aggregate-weights)) | optional |
| Codes checked against the catalog | every indicator and group code used above | `catalogue search`, `scenario validate --catalogue` | before every live solve |
| Workspace folder | where solved forecasts are saved in the API workspace | `solve.output_folder` (default `/me/oegem-runs`) | optional |
| `OEGEM_RELEASE` | release spec used when `--release` is not given | environment | optional (default `latest:5yr`) |
| `OEGEM_DEMO` | `1` switches demo mode on, like `--demo` | environment | optional |
| `OE_TLS` | certificate checks: `auto`, `truststore`, `relaxed`, `default` | environment | optional |
| `OE_BASE_URL` | the API address (default `https://model.oxfordeconomics.com/api`) | environment | rarely |
| `OE_AUTH_DOMAIN`, `OE_AUTH_CLIENT_ID`, `OE_AUTH_AUDIENCE` | identity-provider settings for password login | environment | only for `auth token` |
| `OEGEM_DENY_FILE` | a local list of sensitive terms for `check-leaks` | environment | optional |

Set environment variables for the session only (`$env:NAME = "value"` in PowerShell, `export NAME=value` in bash), never in a file that could be committed.

## The workflow at a glance

| Step | Command | Reads | Writes |
|---|---|---|---|
| 1 | set `OE_TOKEN`, then `auth status` | the token | nothing (prints expiry and whether the API answers) |
| 2 | `releases resolve SPEC` | the release tree | nothing (prints name, path and forecast id) |
| 3 | `catalogue search TEXT`, `meta`, `profile` | the release's catalog and metadata | tables on screen, or files with `--out` |
| 4 | write `run.yaml`, `scenarios.yaml`, `report.yaml`, `groupings.yaml` | | the input files |
| 5 | `scenario validate`, `scenario show` | scenario files (and the catalog with `--catalogue`) | nothing |
| 6 | `run run.yaml --dry-run` | run config, scenario files, release | `outputs/<run_name>/scenarios/*.3fs` |
| 7 | `run run.yaml` | the same | solved forecasts in the workspace; `results.csv`, `manifest.json`, `metadata.csv` in the run folder |
| 8 | `report report.yaml` | the run folder, groupings | `report.xlsx`, `report.md`, `report.html`, `report_charts.pdf`, `csv/` |
| 9 | `plot` | the run folder | one `.png`, `.pdf` or `.svg` chart |
| 10 | `check-leaks` | files to be committed | nothing (lists findings) |

## Worked example in demo mode

The example solves five scenarios on fictional codes, then builds a report and a chart. Every command here was run as printed; the outputs are shortened. In demo mode nothing leaves the machine and the numbers are synthetic.

### Step 1: create a project folder

Create an empty folder outside the repository, put the repository on `PYTHONPATH`, and work from the new folder:

```powershell
mkdir demo_project
cd demo_project
$env:PYTHONPATH = "<path-to>/OE-GEM-scenario-tools"
```

### Step 2: write the input files

Five files go into the project folder. Copy them as they are.

`run.yaml` names the release, the solve range, where the solved forecasts go, what to fetch afterwards and where the results land:

```yaml
# run.yaml: solve every scenario in scenarios.yaml against one release, then fetch
# the baseline and the solved scenarios into outputs/starter/.
run_name: starter
description: Demo scenarios on fictional codes
model:
  release: "Extension/Demo26_2 5yr"   # a path below the release root; live: "Extension/<release name>"
solve:
  from: 2026Q3
  to: 2030Q4
  output_folder: /me/oegem-runs       # solves go to /me/oegem-runs/starter/<scenario>-<timestamp>
  max_parallel: 2                     # 1 to 4 solves in flight
fetch:
  indicators: [AAA, BBB, LLL]
  groups: [ALPHA, BETA, GAMMA]
  from: 2024Q1                        # early enough for growth rates in the first report year
  to: 2030Q4
scenario_files: [scenarios.yaml]      # relative to this file
output:
  dir: outputs/{run_name}             # relative to this file
  formats: [csv, xlsx]
```

`scenarios.yaml` holds five scenarios: a percent shock with a fading profile, an absolute shock to a rate, two residual shocks (one on the annual-only economy `BETA`, which takes years), a scenario read from a `.3fs` file, and a combination of the first two:

```yaml
# scenarios.yaml: shock sizes are round numbers that show the syntax.
scenarios:
  - name: price_up_20
    description: House price index 20% above baseline for a year, fading out over the next year
    shocks:
      - var: FFF:ALPHA
        type: pct                     # MULTIPLY by 1 + value/100, plus a FIX over the window
        start: 2027Q1
        profile: {kind: linear_fade, value: 20, hold: 4, fade: 4}

  - name: jobless_up_1pp
    description: Unemployment rate 1 percentage point higher for four quarters
    shocks:
      - {var: LLL:ALPHA, type: abs, start: 2027Q1, values: [1, 1, 1, 1]}

  - name: activity_down
    description: Weaker activity through the equation residual, in a quarterly and an annual-only economy
    shocks:
      - {var: AAA:ALPHA, type: residual, start: 2027Q1, values: [-0.5, -0.5, -0.5, -0.5]}
      - {var: AAA:BETA, type: residual, start: 2027, values: [-0.5, -0.5]}   # BETA takes years

  - name: wage_up
    file: wage_up.3fs                 # raw commands, relative to this file

  - name: price_and_jobs
    description: The first two scenarios in one solve
    include: [price_up_20, jobless_up_1pp]
```

`wage_up.3fs` is a command file, one command per line:

```text
# scenario: wage_up
# description: Wage level 2% above baseline in 2027
MULTIPLY CCC:ALPHA 2027Q1 4@1.02
FIX CCC:ALPHA 2027Q1:2027Q4
```

`report.yaml` says which tables and files to build from the run folder:

```yaml
# report.yaml: tables, workbook, web page and charts from the run folder.
title: Demo scenario report
input: outputs/starter                # the run folder (output.dir of run.yaml)
baseline: baseline
scenarios: all
groups: [ALPHA, BETA, GAMMA]          # table rows; aggregates follow them
aggregates: groupings.yaml
decimals: 2
mark_forecast: true                   # quarterly headers after the history end get an "f"
variables:
  - indicator: AAA
    label: Activity growth
    quarterly: [yoy]
    annual: [annual_avg, yoy]
    deviation: abs
  - indicator: BBB
    label: Price inflation
    annual: [annual, yoy]             # each series annualized with its own method
  - indicator: LLL
    name: JOBLESS
    label: Unemployment rate
    quarterly: [level]
    units: "%"                        # marks a rate: differences in percentage points
    decimals: 1
periods: {quarterly: "2026Q1:2028Q4", annual: "2026:2030"}
outputs: {dir: outputs/starter/report, xlsx: true, csv: true, markdown: true, html: true, charts: true}
```

`groupings.yaml` defines two weighted averages for the report:

```yaml
# groupings.yaml: weighted averages for reports. Weights need not add up to one;
# a list means equal weights.
PAIR:
  ALPHA: 2
  GAMMA: 1
ALL_THREE: [ALPHA, BETA, GAMMA]
```

### Step 3: validate and show the scenarios

Neither command needs a token or `--demo`: both read local files only.

```bash
python -m oegem scenario validate scenarios.yaml
python -m oegem scenario show scenarios.yaml --name price_and_jobs
```

```text
OK    scenarios.yaml :: price_up_20 (2 commands)
OK    scenarios.yaml :: jobless_up_1pp (2 commands)
OK    scenarios.yaml :: activity_down (2 commands)
OK    scenarios.yaml :: wage_up (2 commands)
OK    scenarios.yaml :: price_and_jobs (4 commands)
1 file(s), 5 scenario(s), 0 warning(s), 0 file(s) not parsed

# scenario: price_and_jobs
# description: The first two scenarios in one solve
MULTIPLY FFF:ALPHA 2027Q1 1.2, 1.2, 1.2, 1.2, 1.15, 1.1, 1.05, 1
FIX FFF:ALPHA 2027Q1:2028Q4
INCREASE LLL:ALPHA 2027Q1 1, 1, 1, 1
FIX LLL:ALPHA 2027Q1:2027Q4
```

To check the codes against the catalog of a release as well:

```bash
python -m oegem --demo scenario validate scenarios.yaml --catalogue --release "Extension/Demo26_2 5yr"
```

### Step 4: dry run

A dry run resolves the release, builds and checks every scenario and writes its `.3fs` file, then stops: no solve, no workspace folder, no `manifest.json`.

```bash
python -m oegem --demo run run.yaml --dry-run
```

```text
      scenario  status  commands seconds output failure
   price_up_20 Planned         2
jobless_up_1pp Planned         2
 activity_down Planned         2
       wage_up Planned         2
price_and_jobs Planned         4
output folder: ...\demo_project\outputs\starter
dry run: scenarios built, checked and written as .3fs files; nothing was solved.
```

Read the files in `outputs/starter/scenarios/` before the first real run.

### Step 5: run

```bash
python -m oegem --demo run run.yaml
```

```text
      scenario    status  commands  seconds                                                output failure
   price_up_20 Succeeded         2      0.1    /me/oegem-runs/starter/price_up_20-20261217-185740
jobless_up_1pp Succeeded         2      0.2 /me/oegem-runs/starter/jobless_up_1pp-20261217-185740
 activity_down Succeeded         2      0.1  /me/oegem-runs/starter/activity_down-20261217-185741
       wage_up Succeeded         2      0.2        /me/oegem-runs/starter/wage_up-20261217-185741
price_and_jobs Succeeded         4      0.1 /me/oegem-runs/starter/price_and_jobs-20261217-185741
output folder: ...\demo_project\outputs\starter
```

The runner solves up to `max_parallel` scenarios at a time, fetches the baseline and every solved scenario, and writes the run folder. A failed scenario does not stop the others; `run` then exits with status 1.

### Step 6: look at the run folder

```text
outputs/starter/
  results.csv, results.xlsx    baseline and scenarios in one long table
  manifest.json                release, solve range and, per scenario, status, workspace path and forecast id
  metadata.csv                 units, scaling, history end and annualization of each fetched series
  scenarios/*.3fs              the commands sent for each scenario, with a header
```

`results.csv` has one row per forecast, indicator, group and period, with the columns `forecast, indicator, group, period, freq, value, measure`. `BETA` has annual rows only (`freq` `A`, periods such as `2027`): it is annual-only, and the runner fetched it again at annual frequency when the quarterly request came back empty. [The run folder](#the-run-folder) describes every file.

### Step 7: report

```bash
python -m oegem --demo report report.yaml
```

```text
8 table(s): AAA_Q, AAA_Q_dev, AAA_A, AAA_A_dev, BBB_A, BBB_A_dev, JOBLESS_Q, JOBLESS_Q_dev
wrote ...\outputs\starter\report\report.xlsx
wrote ...\outputs\starter\report\csv\README.csv
...
wrote ...\outputs\starter\report\report_charts.pdf
```

The report reads local files only, so `--demo` changes nothing here. It also logs `WARNING: aggregate ALL_THREE: no data for member(s) BETA`: the annual-only member has no quarterly values, so the quarterly rows of `ALL_THREE` average the other two members. Each variable gives up to four tables, `<NAME>_Q`, `<NAME>_Q_dev`, `<NAME>_A` and `<NAME>_A_dev`, after a README sheet that lists the source, the measure of each table, the metadata and notes on each step.

### Step 8: one chart

```bash
python -m oegem --demo plot --input outputs/starter --indicator AAA --groups ALPHA,BETA,GAMMA --transforms annual_avg,yoy --deviation abs --out outputs/starter/aaa_growth_dev.png
```

This draws one panel per group: each scenario's annual growth of `AAA` minus the baseline's, in percentage points.

## The same run on the live service

The steps are the same as in demo mode, without `--demo`. Delete the demo results first (the folder `outputs/starter`), so that synthetic and real numbers never share a folder. Then replace every fictional code in the four YAML files and in `wage_up.3fs` with real codes from the catalog. Commands marked "live only" need a valid token.

**1. Get a token.** Sign in to the Oxford Economics account in a browser, open the get-token page of the model API, <https://model.oxfordeconomics.com/api/v1/swagger/get-token>, and copy the token shown there. Set it in the terminal where the toolkit runs:

| Shell | Set | Remove |
|---|---|---|
| PowerShell | `$env:OE_TOKEN = "<token>"` | `Remove-Item Env:OE_TOKEN` |
| bash, zsh, Git Bash | `export OE_TOKEN="<token>"` | `unset OE_TOKEN` |
| MATLAB | `setenv("OE_TOKEN", "<token>")` | `setenv("OE_TOKEN", "")` |

The token lasts about 24 hours and only in that terminal. A pasted `Bearer ` prefix and surrounding quotes are removed. Never put the token in a script, config, notebook or `.env` file.

**2. Check the token** (live only):

```bash
python -m oegem auth status
```

It prints whether the token is set, when it expires and whether the API answered, and never prints the token. Exit status 0 means set, unexpired and accepted. The demo version shows the layout:

```text
token:    present (demo token built at runtime; not a credential)
expires:  2026-12-18 15:57 UTC (in 24 h 0 min)
/me:      reachable at https://oegem-demo.invalid/api (TLS mode: demo)
```

**3. Choose the release.** For now, name the release by its path below the release root (as in the demo `run.yaml`), by its full path, or by its forecast id ([Status](#status-and-known-limits) explains why). Check what a spec picks (live only):

```bash
python -m oegem releases resolve "Extension/<release name>"
```

Set the same spec in `model.release` of `run.yaml`, and in `OEGEM_RELEASE` for the commands that take `--release`. Pin one release for a whole round of scenarios: `latest` moves to a new release as soon as one appears, and every scenario is then solved again.

**4. Check every code in the catalog** (live only):

```bash
python -m oegem catalogue search "<text>" --release "Extension/<release name>"
python -m oegem scenario validate scenarios.yaml --catalogue --release "Extension/<release name>"
```

Before sizing a residual shock, look at the equation and its residual type with `equations` (see [equations, params and deps](#equations-params-and-deps)).

**5. Dry run, then run** (live only):

```bash
python -m oegem run run.yaml --dry-run
python -m oegem run run.yaml
```

Each solve takes one to two minutes on the Oxford Economics service. The solved forecasts are saved in the workspace of the token's owner under `/me/oegem-runs/<run_name>/<scenario>-<timestamp>`, and the results land in the same local files as in demo mode. Test new scenarios in `/me` before writing to a shared folder.

**6. Resume, solve some, solve again** (live only):

```bash
python -m oegem run run.yaml                                   # resume: skips scenarios already solved
python -m oegem run run.yaml --only price_up_20                # solve one scenario, keep the others
python -m oegem run run.yaml --only price_up_20,price_and_jobs --no-resume   # solve these two again
python -m oegem run run.yaml --no-resume                       # solve everything again
```

Running a config again reuses a scenario when the run folder holds an earlier `manifest.json` with the same release, the same command text (compared by SHA-256), the same solve range and status `Succeeded`, and the forecast still exists at the recorded workspace path. Any change to a command, a value or the order of commands means a new solve. In demo mode on the command line every call starts a fresh backend, so earlier forecasts no longer exist there: `--only` then marks the other scenarios `Missing`. Resume and `--only` behave as described on the live service, and in Python with one `OEClient.demo()` ([Use from Python](#use-from-python)).

**7. Report** as in [Step 7](#step-7-report). The report reads only the local run folder.

## Input file reference

YAML files use UTF-8. Quote period ranges (`"2026:2030"`): unquoted, YAML reads them as numbers. Relative paths inside a config start from that config file's folder. JSON files with the same layout also work.

### Run config

The run config is a YAML (or JSON) file. Unknown keys, a missing required key, a scenario named `baseline` (reserved for the input forecast) and two scenario names that map to the same file name are rejected with a message that says what to change.

| Key | Default | Meaning |
|---|---|---|
| `run_name` | required | names the workspace subfolder and the default local folder; characters other than letters, digits, `_`, `.` and `-` become `_` in paths |
| `description` | `""` | free text |
| `model.release` | `latest:5yr` | the input forecast, as a release spec ([releases](#releases)) |
| `model.root` | `oxford-economics/releases/Global Economic Model` | the release tree that names and `latest` are looked up in |
| `solve.from`, `solve.to` | required | the solve range, such as `2026Q3` to `2030Q4`; a scenario's own `solve:` overrides it |
| `solve.output_folder` | `/me/oegem-runs` | workspace folder for solved forecasts; created if missing |
| `solve.max_parallel` | `1` | solves in flight at once, a whole number from 1 to 4 |
| `solve.resolve` | `commands` | `commands` sends the commands as written; `levels` first turns `pct`, `ratio` and `abs` shocks into `SET` levels ([resolve: levels](#resolve-levels)) |
| `solve.poll_seconds` | 10 live, 0 in demo mode | pause between status checks |
| `solve.timeout_seconds` | `3600` | how long to wait for one solve |
| `fetch.indicators` | required | indicator codes to fetch after the solves, or `all` |
| `fetch.groups` | required | group codes, or `all` |
| `fetch.from`, `fetch.to` | everything returned | period window of the fetch; start early enough for growth rates in the first reported year |
| `fetch.annual_fallback` | `true` | ask again at annual frequency for series that come back empty (annual-only economies) |
| `scenario_files` | none | YAML, JSON or `.3fs` files (a list or one path), read in the order listed |
| `scenarios` | none | inline scenarios in the [scenario file](#scenario-files) layout; at least one scenario overall |
| `output.dir` | `outputs/{run_name}` | the local run folder; `{run_name}` is the only placeholder |
| `output.formats` | `[csv]` | results files: `csv`, `xlsx`, `parquet` (`pq` also works) |

The demo `run.yaml` uses most keys. The others go in the same sections, for example:

```yaml
model:
  release: "Extension/Demo26_2 5yr"
  root: oxford-economics/releases/Global Economic Model
solve:
  from: 2026Q3
  to: 2030Q4
  resolve: levels
  poll_seconds: 10
  timeout_seconds: 3600
fetch:
  indicators: [AAA, FFF]
  groups: all
  annual_fallback: true
scenarios:
  - name: inline_example
    include: [price_up_20, activity_down]   # scenarios from scenario_files
```

### Scenario files

A scenario file holds a `scenarios:` list; a bare list or a single scenario mapping also works. The same entries can sit inline in a run config.

| Key | Meaning |
|---|---|
| `name` | required, unique; used in file names and workspace paths |
| `description` | free text, written into the `.3fs` header and the manifest |
| `include` | names of scenarios whose commands come first: from the same file, from files listed earlier in `scenario_files`, or (for inline `scenarios:`) from any scenario file of the run config |
| `file` | a `.3fs` file, relative to the YAML file |
| `commands` | raw command lines, as a text block or a list |
| `shocks` | structured shocks ([Shock types](#shock-types)) |
| `solve` | `{from: 2026Q3, to: 2029Q4}`: this scenario's solve range, overriding the run config |
| `meta` | free-form notes kept with the scenario |

Commands are assembled in the order include, file, commands, shocks. Include cycles and duplicate names are errors. `scenario validate A.yaml B.yaml` reads files in order, so B may include scenarios of A; `scenario show`, `build` and `diff` read one file at a time.

An example with every shock type and the remaining keys:

```yaml
scenarios:
  - name: every_type
    description: One shock of each type
    shocks:
      - {var: CCC:ALPHA, type: level, start: 2027Q1, values: [150, 150]}
      - {var: FFF:ALPHA, type: pct, start: 2027Q1, values: [10, 10]}
      - {var: GGG:ALPHA, type: ratio, start: 2027Q1, values: [1.05, 1.05]}
      - {var: LLL:ALPHA, type: abs, start: 2027Q1, values: [1, 1], fix: "2027Q1:2027Q4"}
      - {var: AAA:ALPHA, type: residual, start: 2027Q1, values: [-0.5, -0.5]}
      - {var: BBB:ALPHA, type: residual_ratio, start: 2027Q1, values: [0.99, 0.99]}
      - {var: EEE:ALPHA, type: fix, window: "2027Q1:2027Q4"}
      - {var: DDD:ALPHA, type: unfix, start: 2026Q3, end: 2028Q4}

  - name: raw_commands
    commands: |
      MULTIPLY FFF:ALPHA 2027Q1 4@1.2
      FIX FFF:ALPHA 2027Q1:2027Q4
    solve: {from: 2026Q3, to: 2029Q4}
    meta: {note: free text kept with the scenario}
```

### Shock types

Each item under `shocks:` has `var` (`CODE:GROUP`), `type` and `start`, exactly one of `values` (a list, one value per period from `start`) or `profile` (a mapping, see [Profiles](#profiles)), and optionally `fix` and `comment`. The types `fix` and `unfix` take `window: "FROM:TO"`, or `start` and `end`, instead.

| `type` | Command written | Values are | `FIX` added |
|---|---|---|---|
| `level` | `SET VAR` | levels | yes, by default |
| `pct` | `MULTIPLY VAR` by 1 + value/100 | percent difference from the input forecast | yes, by default |
| `ratio` | `MULTIPLY VAR` | factors (1.05 = 5% higher) | yes, by default |
| `abs` | `INCREASE VAR` | amounts added, in the variable's units (percentage points for a rate) | yes, by default |
| `residual` | `INCREASE &VAR` | amounts added to the equation residual | never |
| `residual_ratio` | `MULTIPLY &VAR` | factors on a multiplicative residual (1 = no change) | never |
| `fix` | `FIX VAR FROM:TO` | none | |
| `unfix` | `UNFIX VAR FROM:TO` | none | |

- **Value shocks** (`level`, `pct`, `ratio`, `abs`) impose a path. The `FIX` makes the variable exogenous over the window, so it follows the path exactly and the rest of the model responds to it. `fix: true` (default) fixes the shocked window, `fix: false` adds no `FIX` (validation then warns), and `fix: "2027Q1:2027Q4"` fixes that window instead.
- **Residual shocks** (`residual`, `residual_ratio`) push the equation and leave the variable endogenous, so the final change includes the model's feedback. They are in the units of the equation's residual, which depend on how the equation is written (a log or growth-rate equation has a residual in those units). Check the equation and its residual type with `equations` before sizing one. A `fix:` key on a residual shock is an error.
- **Annual-only economies** take years in their commands (`start: 2027`). A quarterly command on such an economy fails the solve.
- Two value commands on the same variable over overlapping periods trigger a validation warning: the later one applies on top of, or replaces, the earlier one. Send one value command per variable and period.

### Profiles

`profile:` builds the values from a shape, one value per period from `start`. `type:` works in place of `kind:`, and a hump takes `value:` in place of `peak:`.

| Kind | YAML | Values |
|---|---|---|
| `step` | `{kind: step, value: -0.5, n: 4}` | -0.5, -0.5, -0.5, -0.5 |
| `linear_fade` | `{kind: linear_fade, value: 20, hold: 4, fade: 4}` | 20, 20, 20, 20, 15, 10, 5, 0 |
| `decay` | `{kind: decay, value: -1.0, rho: 0.5, n: 4}` | -1, -0.5, -0.25, -0.125 (`rho` between 0 and 1) |
| `hump` | `{kind: hump, peak: 10, up: 2, hold: 1, fade: 2}` | 5, 10, 10, 5, 0 |
| `ramp` | `{kind: ramp, value: 1.0, n: 4}` | 0.25, 0.5, 0.75, 1 |

Fading profiles end at exactly 0, which means "no change" only for `pct`, `abs` and `residual`. Do not use them with `level`, `ratio` or `residual_ratio`, where 0 is a level or a factor.

### Command files (.3fs)

A `.3fs` file is an ordered list of commands, one per line. `#` starts a comment; the header lines `# scenario:`, `# description:` and `# solve: FROM:TO` are read back when the file is loaded.

| Verb | Example | Effect |
|---|---|---|
| `SET` | `SET CCC:ALPHA 2027Q1 150, 150` | sets the level in each period from the start period on |
| `MULTIPLY` | `MULTIPLY FFF:ALPHA 2027Q1 4@1.2` | multiplies the input-forecast values |
| `INCREASE` | `INCREASE LLL:ALPHA 2027Q1 1, 1` | adds to the input-forecast values, in the variable's units |
| `FIX` | `FIX LLL:ALPHA 2027Q1:2027Q4` | makes the variable exogenous over the window |
| `UNFIX` | `UNFIX DDD:ALPHA 2026Q3:2028Q4` | makes the variable endogenous over the window |
| `INCREASE &` | `INCREASE &AAA:ALPHA 2027Q1 -0.5, -0.5` | adds to the equation residual; the variable stays endogenous |
| `MULTIPLY &` | `MULTIPLY &BBB:ALPHA 2027Q1 0.99, 0.99` | scales a multiplicative residual; the variable stays endogenous |

- A target is `CODE:GROUP`; a leading `&` targets the residual of that variable's equation.
- Periods are quarters (`2027Q1`) or years (`2027`). A window is `FROM:TO`, both ends of one frequency.
- `SET`, `MULTIPLY` and `INCREASE` take a start period and one value per period; the number of values sets the window. Values are separated by commas or spaces, and `n@v` repeats a value (`4@1.2` is four times 1.2).
- `FIX` and `UNFIX` take a window and no values.

`scenario build` and `run` write such files with a header; `run` adds the release, the solve range and the resolve mode to it.

### resolve: levels

With `solve.resolve: levels` the runner fetches the input-forecast values of every variable shocked with `pct`, `ratio` or `abs` and sends `SET` commands with the resulting levels in place of `MULTIPLY` and `INCREASE`. Residual, `FIX` and `UNFIX` commands are sent unchanged. Each `.3fs` file in the run folder then states the exact levels the model received. The costs: even a dry run needs a data request (a token, or `--demo`); a missing value stops the run with the variable and period named; and the `.3fs` files then hold numbers derived from the model, which makes them licensed content.

### Report config

A report reads a run folder (`input:`) or fetches any forecasts (`forecasts:`); give exactly one of the two. Unknown keys in a report config are ignored rather than rejected, so check the spelling.

| Key | Default | Meaning |
|---|---|---|
| `title` | `Scenario report` | heads the README sheet, the Markdown and HTML pages and the PDF |
| `input` | | a run folder (holding `results.csv`, `.parquet` or `.xlsx`) or a results file |
| `forecasts` | | in place of `input`: `{label: release spec or workspace path}`, fetched when the report runs |
| `fetch` | | with `forecasts` only: `indicators` (default: the variables' indicators), `groups` (default: `groups` plus the aggregate members), `from`, `to`, `freq`, `annual_fallback`, `root` |
| `baseline` | `baseline` | the label that deviations are measured against |
| `scenarios` | `all` | the labels to report, or `all` (every label except the baseline) |
| `groups` | every group in the data | table rows, in this order; `all` also works |
| `aggregates` | none | a groupings file or an inline `{AGG: {GROUP: weight}}` ([Aggregate weights](#aggregate-weights)) |
| `decimals` | `2` | decimals in the files |
| `variables` | required | one entry per variable (keys below) |
| `periods` | everything | `{quarterly: "2026Q1:2028Q4", annual: "2026:2030"}`; years given for `quarterly` mean Q1 to Q4 |
| `outputs` | `{dir: report, xlsx: true}` | `dir`, `name` (file stem, default `report`) and the switches `xlsx` (on by default), `csv`, `markdown`, `html`, `charts` (off by default) |
| `mark_forecast` | `false` | `true` appends `f` to quarterly column headers later than the history end |
| `metadata` | `true` | `false` stops the report from reading or fetching variable metadata |

Keys of a `variables:` entry:

| Key | Default | Meaning |
|---|---|---|
| `indicator` | required | the indicator code |
| `label` | the indicator | text for titles |
| `name` | the indicator | table name prefix, cut to 25 characters and made unique |
| `quarterly` | none | the chain for quarterly tables, such as `[yoy]` or `[level]`; no annual steps |
| `annual` | none | the chain for annual tables, such as `[annual_avg, yoy]`; a chain without an annual step gets `annual_avg` in front |
| `deviation` | automatic | `abs`, `pct` or `none`; automatic is `abs` for growth chains and rates, `pct` for level chains |
| `units` | `""` | free text; `%`, `percent`, `per cent`, `pct`, `rate`, `pp`, `percentage points`, `% pa` and `% p.a.` mark a rate |
| `decimals` | the report's | decimals for this variable's tables |
| `transforms` | | older shorthand for one chain; fills `annual` when it has an annual step, else `quarterly` |

Each entry needs `quarterly`, `annual` or `transforms`. Deviation steps inside a chain are rejected with a hint to use `deviation:`. Transforms run on the full history before the period filter, so the first reported year has its lags.

A report straight from two releases, with no run folder:

```yaml
title: Two releases compared
forecasts:
  baseline: "Extension/Demo26_2 5yr"
  previous: "Extension/Demo26_1 5yr"
fetch: {groups: [ALPHA, BETA], from: 2024Q1, to: 2030Q4}
variables:
  - {indicator: AAA, label: Activity growth, annual: [annual_avg, yoy]}
periods: {annual: "2026:2030"}
outputs: {dir: outputs/two_releases, markdown: true}
```

### Aggregate weights

A groupings file maps aggregate names to member groups and weights, as in `groupings.yaml` above. Weights need not add up to one, and a list means equal weights. A CSV with the columns `aggregate,group,weight` (weight defaults to 1) and JSON also work. An aggregate name must not be a group code.

- Aggregates are weighted means of the members' transformed values and of their deviations. Aggregate growth rates, rates and deviations, never raw levels: levels of different economies are in different currencies and units.
- In each period the weights are renormalized over the members that have a value, so a missing member drops out (with a warning).
- Real weights come from the user's own data, usually shares of a common-currency series. In Python, `oegem.aggregate.weights_from_values(df, indicator, period, groups)` turns one period of a fetched series into shares.

## Other commands

The examples run in demo mode as printed, from the demo project folder. Drop `--demo` for live use. Commands that read a release take `--release SPEC` (default: `OEGEM_RELEASE`, else `latest:5yr`) and `--root PATH`; commands that print a table take `--out FILE`, whose extension picks the format (`.csv`, `.xlsx`, `.parquet`, `.md`, `.json`). On screen, tables stop at 60 rows and 12 columns.

### auth

```bash
python -m oegem --demo auth status
python -m oegem --demo auth token --username user@example.org --print
```

`auth status` is covered in [the live steps](#the-same-run-on-the-live-service). `auth token` fetches a token by password login and needs `OE_AUTH_DOMAIN`, `OE_AUTH_CLIENT_ID` and, where used, `OE_AUTH_AUDIENCE`; it works only where the account's identity provider accepts password logins, so the get-token page is the normal route. With `--print` it prints only the token, for capture into `OE_TOKEN`; the demo version prints a dummy token.

### releases

```bash
python -m oegem --demo releases --horizon 5yr --out outputs/releases.csv
python -m oegem --demo releases resolve "Extension/Demo26_1 5yr"
python -m oegem --demo releases resolve "oxford-economics/releases/Global Economic Model/Extension/Demo26_1 5yr"
python -m oegem --demo releases resolve latest:5yr
```

`releases` lists name, horizon, vintage, whether the release is a previous one, and the path below the root, newest first.

| Release spec | Picks |
|---|---|
| a path below the root, such as `"Extension/<release name>"` | that path below `model.root` |
| a full path: `oxford-economics/releases/...`, or any path starting with `/` | that resource |
| a workspace path: `/me/...` or `me/...` | a forecast in the workspace, such as a solved scenario |
| a forecast id | the forecast with that id; when the lookup is refused, the id is used as given |
| a release name, such as `"<release name>"` | that release, found by walking the release tree |
| `latest`, `latest:5yr`, `latest:25yr` | the newest dated release, of any horizon or of that horizon |

The last two forms walk the release tree and do not work on the live service for now ([Status](#status-and-known-limits)). `--depth N` sets how many folder levels `releases` walks (default 4). `--out` writes release ids: keep that file out of git.

### catalogue

```bash
python -m oegem --demo catalogue search "fictional" --in indicators
python -m oegem --demo catalogue indicators --search "index" --out outputs/indicators.csv
python -m oegem --demo catalogue shocks
```

`search` matches a regular expression against code and name, ignoring case (`--plain` for plain text); `--in indicators|groups|both` sets where it looks. `shocks` lists indicators whose code or name mentions a shock, residual, add factor or dummy. The demo catalog also holds placeholder entries that look like real codes; the examples here use only the fictional ones.

### data

```bash
python -m oegem --demo data --indicators AAA,BBB --groups ALPHA,BETA --from 2026Q1 --to 2027Q4
python -m oegem --demo data --indicators AAA --groups ALPHA,BETA --freq Annual --release "Extension/Demo26_1 5yr" --out outputs/aaa_annual.csv
```

On screen the values come as one row per series and one column per period; `BETA` fills only the annual columns.

`--indicators` and `--groups` take codes or `all`. `--freq Annual` asks for annual values everywhere; `--label` sets the `forecast` column; `--no-annual-fallback` stops the second, annual request for series that come back empty. A solved scenario can be fetched with its workspace path as `--release`.

### meta

```bash
python -m oegem --demo meta --indicators AAA,LLL --groups ALPHA,BETA
python -m oegem --demo meta --indicators AAA --groups ALPHA --out outputs/metadata.xlsx
```

The screen shows the main fields (description, unit, scaling, history end, annualization type, seasonal adjustment, base years); `--out` writes all of them. Contact names, e-mail addresses and internal ids of the vendor are left out unless `--keep-contacts` is given (the output then holds personal data).

### profile

```bash
python -m oegem --demo profile --groups ALPHA,BETA,GAMMA --indicators AAA,BBB,CCC,DDD,EEE,FFF --freq-indicator AAA
```

```text
group  n_variables  n_with_equation  n_with_residual  share_external_refs top_partners               residual_types frequency suggested_class
ALPHA            6                6                6                  0.0              Additive 3, Multiplicative 3         Q            full
 BETA            6                6                6                  0.0              Additive 3, Multiplicative 3         A     annual-only
GAMMA            6                3                3                  1.0    ALPHA (3) Additive 2, Multiplicative 1         Q       satellite
```

The class is a heuristic read from the equations and the data frequency, not vendor metadata. `--freq-indicator` names the series fetched once per group to tell quarterly from annual-only economies; its default is a code that must exist in the release, so give a code from the user's own catalog. `--groups all` profiles every group and sends many requests.

### equations, params and deps

```bash
python -m oegem --demo equations --groups ALPHA --indicators AAA,BBB --format md,xlsx --math --glossary
python -m oegem --demo equations --groups ALPHA,GAMMA --only-with-equations --name alpha_gamma
python -m oegem --demo params --groups ALPHA --indicators AAA,BBB --out outputs/params.csv
python -m oegem --demo deps --groups ALPHA,GAMMA --indicator AAA:ALPHA
python -m oegem --demo deps --groups ALPHA,GAMMA --indicator AAA:ALPHA --reverse --dot outputs/aaa.dot
```

| Command | Output |
|---|---|
| `equations` | each equation with its residual type, in `md`, `tex`, `xlsx` and/or `json`, under `outputs/equations/` (`--out-dir`, `--name`); `--math` adds a LaTeX rendering, `--glossary` a list of the codes referenced, `--only-with-equations` drops identities and exogenous series |
| `params` | the numbers in each equation, classed as constants, coefficients, exponents and arguments by a heuristic |
| `deps` | what the equation of `--indicator` refers to, with lags; `--reverse` lists the equations that use it; `--dot` writes a Graphviz graph `--depth` steps deep (default 2) |

Everything these commands write is licensed model content: keep it out of repositories and shared folders.

### scenario

```bash
python -m oegem scenario validate scenarios.yaml --strict
python -m oegem scenario show wage_up.3fs
python -m oegem scenario build scenarios.yaml --out-dir outputs/scenarios
python -m oegem scenario diff scenarios.yaml::price_up_20 scenarios.yaml::price_and_jobs --changes-only
```

```text
   target     verb  in_a  in_b  values_differ    status a                                    b
LLL:ALPHA INCREASE False  True          False only in b   INCREASE LLL:ALPHA 2027Q1 1, 1, 1, 1
LLL:ALPHA      FIX False  True          False only in b            FIX LLL:ALPHA 2027Q1:2027Q4
summary: 2 only in b
```

| Action | What it does |
|---|---|
| `validate FILE...` | parses `.yaml`, `.yml`, `.json` and `.3fs` files and lists warnings; `--strict` makes warnings fail; `--catalogue` also checks codes against a release (token or `--demo`) |
| `show FILE [--name NAME]` | prints the command lines each scenario sends |
| `build FILE` | writes one `.3fs` file per scenario (default folder `outputs/scenarios`) |
| `diff A B` | compares two scenarios command by command; A and B are files holding one scenario, or `FILE::NAME` |

Validation checks unknown verbs, malformed targets and periods, `FIX` or `UNFIX` without a window, value commands without an overlapping `FIX`, `FIX` on a residual, overlapping value commands on one target, a malformed solve range and, with `--catalogue`, unknown codes.

### plot

```bash
python -m oegem plot --input outputs/starter --indicator LLL --groups ALPHA --forecasts jobless_up_1pp,price_and_jobs --title "Unemployment rate" --out outputs/starter/lll_paths.pdf
```

| Flag | Meaning |
|---|---|
| `--input RUN_DIR\|FILE` | a run folder or results file (required) |
| `--indicator CODE` | the indicator code (required) |
| `--groups A,B` | one panel per group (default: every group in the data) |
| `--transforms STEPS` | a chain such as `annual_avg,yoy` (default: `level`) |
| `--deviation none\|abs\|pct` | `none` draws paths; `abs` or `pct` draws differences from the baseline |
| `--baseline LABEL`, `--forecasts A,B` | the baseline label (default `baseline`); only these scenarios |
| `--title TITLE`, `--ncols N` | figure title; panels per row (default 3) |
| `--out FILE` | `.png`, `.pdf` or `.svg` (required) |

`plot` reads local files only and needs no token.

### compare-releases

```bash
python -m oegem --demo compare-releases "Extension/Demo26_1 5yr" "Extension/Demo26_2 5yr" --indicators AAA,FFF --groups ALPHA --transforms annual_avg,yoy --from 2026 --to 2030
python -m oegem --demo compare-releases "Extension/Demo26_1 5yr" "Extension/Demo26_2 5yr" --indicators AAA,FFF --groups ALPHA --out outputs/revisions.csv
```

```text
period                          2026  2027  2028  2029  2030
indicator group forecast
AAA       ALPHA A:Demo26_1 5yr  2.47  3.03  3.21  2.40  2.34
                B:Demo26_2 5yr  2.57  3.13  3.31  2.40  2.34
                revision        0.10  0.10  0.10 -0.00  0.00
```

The transforms apply to both releases first; `--from` and `--to` filter afterwards. A warning names every series whose base year differs between the two releases, since level comparisons across a base-year change mean little.

### workspace

```bash
python -m oegem --demo workspace ls /me --depth 2
python -m oegem --demo workspace mkdir -p /me/oegem-runs/tests
python -m oegem --demo workspace mv /me/examples/demo-copy /me
python -m oegem --demo workspace archive demo-shared/team-scenarios/old-scenario 'demo-shared/team-scenarios/$Archive'
python -m oegem --demo workspace rm /me/examples/demo-copy --yes
```

| Action | What it does |
|---|---|
| `ls [PATH]` | lists a folder (default `/me`); `--depth N` levels (default 1); `--out FILE` |
| `mkdir PATH` | creates a folder; `-p` also creates missing parents |
| `mv PATH NEW_PARENT` | moves a folder or forecast into another folder |
| `archive PATH ARCHIVE_FOLDER` | moves an item into an archive folder, the only way to retire a shared item |
| `rm PATH --yes` | deletes a folder or forecast in the user's own area; refuses without `--yes` (exit 2) and cannot be undone |

Shared folders refuse deletes unless the item sits in an archive folder (`$Archive`): archive first. Quote paths that contain `$`. In Git Bash write `me/...` instead of `/me/...`, because Git Bash turns arguments that start with `/` into Windows paths. Each demo command starts a fresh synthetic workspace holding the items used above.

### check-leaks

```bash
python -m oegem check-leaks run.yaml scenarios.yaml report.yaml groupings.yaml wage_up.3fs
python -m oegem check-leaks --list-rules
python -m oegem check-leaks --tracked --history --repo "<path-to>/OE-GEM-scenario-tools"
python -m oegem check-leaks --staged --repo "<path-to>/OE-GEM-scenario-tools"
```

The first command reports one finding, the `.3fs` file, because command files are a model-output format that never goes into git. Exit status 0 means nothing was flagged, 1 that something was, 2 a usage error. Without a path it scans the tracked files of the current git repository, or the current folder. The rules flag tokens, credential assignments, identity-provider hosts, e-mail addresses, UUIDs (release and forecast ids), equation-like lines, rows of numbers with three or more decimals, output file formats, large files, and terms from a local deny list.

- **Deny list.** Sensitive names (an organization, internal projects, shared folders) stay out of the repository, so the checker reads them from `--deny FILE`, else `OEGEM_DENY_FILE`, else `.git/info/oegem-deny.txt` in the repository (git never commits files under `.git`). One term per line, `#` for comments, `re:<pattern>` for a regular expression; matching ignores case and treats spaces, hyphens and underscores alike.
- **False positives.** The comment `leakcheck: allow` on a line silences every rule on that line; use it rarely.

## Use from Python

The main functions take an `OEClient`: `OEClient()` reads `OE_TOKEN`, `OEClient.demo()` is the synthetic backend, and `OEClient.from_env()` picks the demo backend when `OEGEM_DEMO=1`. Run from the demo project folder after [Step 5](#step-5-run):

```python
from oegem import OEClient, Scenario, load_run, run
from oegem import profiles, report, transforms
from oegem.scenario import combine

# 1. Build a scenario in code and check it
price = Scenario("price_up_10", description="House price index 10% above baseline")
price.shift_pct("FFF:ALPHA", "2027Q1", profiles.linear_fade(10, hold=2, fade=2))
jobs = Scenario("jobless_up").shift_abs("LLL:ALPHA", "2027Q1", [1, 1])
both = combine("price_and_jobs_10", price, jobs)
print(both.commands_text())
print(both.validate())                      # [] when nothing looks wrong

# 2. Plan a run on the demo backend (OEClient() reads OE_TOKEN for live use)
client = OEClient.demo()
plan = run("run.yaml", client=client, dry_run=True)
print([(e["name"], e["status"]) for e in plan.scenarios])

# 3. Read the run folder back and tabulate a deviation
result = load_run("outputs/starter")
growth = transforms.apply(result.results, "annual_avg|yoy")
gap = transforms.deviation(growth, baseline="baseline", kind="abs")
print(report.table(gap, indicators="AAA", groups=["ALPHA", "BETA"],
                   forecasts=["activity_down"], start="2026", end="2029"))
```

```text
MULTIPLY FFF:ALPHA 2027Q1 1.1, 1.1, 1.05, 1
FIX FFF:ALPHA 2027Q1:2027Q4
INCREASE LLL:ALPHA 2027Q1 1, 1
FIX LLL:ALPHA 2027Q1:2027Q2
[]
[('price_up_20', 'Reuse'), ('jobless_up_1pp', 'Reuse'), ('activity_down', 'Reuse'), ('wage_up', 'Reuse'), ('price_and_jobs', 'Reuse')]
period                         2026  2027  2028  2029
indicator group forecast
AAA       ALPHA activity_down   0.0 -0.28  0.28  0.00
          BETA  activity_down   0.0 -0.37  0.01  0.37
```

`Reuse` means that the run folder already holds these solves. Other builders on `Scenario`: `set_level`, `scale`, `shift_residual`, `scale_residual`, `fix`, `unfix`, `extend` and `add` (raw command lines); each returns the scenario, so calls chain. `Scenario.from_3fs`, `to_3fs` and `load_scenarios` read and write files. `run()` raises `ValueError` for config problems and `OEError` when the API fails outside a solve; failed solves are listed in `result.failed`. `transforms.combine_marginals` adds up separately solved scenarios (ignoring their interactions) for comparison with a joint solve. The module docstrings (`help(oegem.config)`, `help(oegem.report)` and the others) document every function.

## MATLAB mirror

The `matlab/` folder covers the core workflow: pick a release, solve scenarios, fetch the results into the same long table, compute growth rates and deviations, and print tables. It writes the same `results.csv`, `scenarios/*.3fs` and `manifest.json` keys as the Python runner (without `metadata.csv`), so `load_run`, `report` and `plot` read MATLAB run folders. Every function has help text (`help oe_fetch`).

| Function | What it does |
|---|---|
| `oe_token` | reads the token from `OE_TOKEN` |
| `oe_login(username, password)` | password login with the `OE_AUTH_*` settings; without an output argument it sets `OE_TOKEN` |
| `oe_api(method, path, body, opts)` | one API request with retries; decodes JSON |
| `oe_resource(path)` | a release, forecast or workspace folder by path |
| `oe_quote_path(p)` | percent-encodes a resource path segment by segment |
| `oe_releases(root, maxDepth)` | table of releases: name, path, id, horizon, previous or current |
| `oe_release_sort_key(name)` | sortable `[year month n]` key of a dated release name |
| `oe_resolve_release(spec, releases)` | a path, release name, `latest[:horizon]` or forecast id to a resource struct |
| `oe_catalogue(forecastId, xlsxFile)` | indicator and group tables; optional workbook with a sheet of shock variables |
| `oe_fetch(forecastId, indicators, groups, opts)` | values as a long table, with the annual fallback |
| `oe_solve(inputPath, commands, solveFrom, solveTo, opts)` | submits one solve and waits for it; a failed solve warns rather than errors |
| `oe_run_scenarios(cfg)` | solves a list of scenarios, fetches baseline and results, writes the run folder |
| `oe_read_3fs(source)`, `oe_write_3fs(cmds, file, opts)` | read and write `.3fs` command files |
| `oe_period_range(from, to)` | quarterly or annual periods between two ends |
| `oe_transform(T, step, baselineLabel)` | `level`, `yoy`, `annual_avg`, `dev_pct`, `dev_abs`; chain with `\|` |
| `oe_table(T, indicator, opts)` | one indicator as a wide table, one column per period |
| `oe_equations(forecastId, groups, opts)` | equations, residual types and metadata |
| `oe_eq_latex(eq)` | equation text to LaTeX for display |

`cfg` fields of `oe_run_scenarios`: `release` (default `'latest:5yr'`), `solveFrom` and `solveTo` (required), `scenarios` (struct array with `name` and `commands` or `file`, optional `description`), `indicators` and `groups` (required), `from`, `to`, `outputFolder` (default `'/me'`), `runName` (default `'run'`), `outDir` (default `./oe_runs/<runName>`), `annualFallback` (default true), `writeXlsx` (default true). A live example with placeholder codes (live only):

```matlab
setenv("OE_TOKEN", "<token>")
rel = oe_resolve_release('Extension/<release name>');
scen = struct('name', {}, 'description', {}, 'commands', {}, 'file', {});
scen(1).name = 'shock_up_10';
scen(1).commands = {'MULTIPLY <CODE>:<GROUP> 2027Q1 1.1, 1.1, 1.1, 1.1'
                    'FIX <CODE>:<GROUP> 2027Q1:2027Q4'};
cfg = struct('release', rel.Path, 'solveFrom', '2026Q3', 'solveTo', '2030Q4', 'scenarios', scen, ...
             'indicators', {{'<CODE>'}}, 'groups', {{'<GROUP>'}}, 'from', '2025Q1', 'runName', 'example');
[T, manifest] = oe_run_scenarios(cfg);
dev = oe_transform(T, 'annual_avg|yoy|dev_abs');
disp(oe_table(dev, '<CODE>', struct('from', '2026', 'to', '2030', 'decimals', 2)))
```

`matlab/example_run.m` steps through a run section by section. The offline tests run with `cd matlab/tests; run_tests` (made-up codes and a fake HTTP transport; no API calls). Errors carry identifiers such as `oe:noToken`, `oe:http404`, `oe:badInput` and `oe:noRelease`. `oe_read_3fs` keeps the window end of `FIX` and `UNFIX` in the field `stop`, because `end` is a MATLAB keyword. To read a Python `results.csv` in MATLAB, set the text columns (`forecast`, `indicator`, `group`, `period`, `freq`, `measure`) to `char` with `detectImportOptions` and `setvartype`, or annual periods turn into numbers.

## Outputs and conventions

### The run folder

| Path | Content |
|---|---|
| `results.csv` (and `.xlsx`, `.parquet` per `output.formats`) | the long frame: baseline and every succeeded scenario |
| `manifest.json` | package version, run name, start and end times (UTC), the release (name, path, id), the solve and fetch settings, the files written and one entry per scenario |
| `metadata.csv` | variable metadata of the fetched series; best effort, a failure only logs a warning |
| `scenarios/<scenario>.3fs` | the commands sent for each scenario, with a header naming the release, solve range and resolve mode |

Each scenario entry of `manifest.json` holds `name`, `description`, `status`, `operation_id`, `output_path`, `forecast_id`, `seconds`, `n_commands`, `sha256` (of the command text), `failure`, `solve_from`, `solve_to`, `file`, `submitted_at`, `resumed` and `warnings`. The manifest is rewritten after every finished solve, so an interrupted run keeps its progress. It never contains the token, but it does contain forecast ids and workspace paths, and the results are model output: the whole run folder stays out of git.

### The long frame

Every function that returns data uses one table layout:

| Column | Content |
|---|---|
| `forecast` | `baseline`, a scenario name, a release name, or `A:<name>`, `B:<name>` and `revision` in a release comparison |
| `indicator` | the indicator code |
| `group` | the group code or an aggregate name |
| `period` | `2026Q1` or `2026` |
| `freq` | `Q` or `A` |
| `value` | the number; empty where there is none |
| `measure` | `level` for fetched values; transforms add their steps |

### Measure chains

Steps run left to right, written `annual_avg|yoy` (or as a YAML list), and the `measure` column records the chain: `annual_avg|yoy|dev_abs` is the annual average, its growth on the previous year, then the scenario minus the baseline.

| Step | Value |
|---|---|
| `level` | no change |
| `yoy` | percent change on the same period a year earlier (annual rows: the previous year) |
| `qoq`, `qoq_ann` | percent change on the previous quarter, and the same compounded to an annual rate |
| `diff`, `diffN` | change on the previous period, or on N periods earlier, in the series' own units |
| `annual_avg`, `annual_sum`, `annual_last` | mean, sum or fourth quarter of each complete calendar year |
| `annual` | each series with its own method from the variable metadata (mean where unknown) |
| `dev_abs` | scenario minus baseline |
| `dev_pct` | 100 * (scenario / baseline - 1) |

Lags are looked up by period, so a missing quarter gives an empty value and never a growth rate against the wrong quarter. Order matters: `annual_avg|yoy` is the growth of the annual average, `yoy|annual_avg` the average of four year-on-year rates. Annual-only series pass through the annual steps unchanged.

### Which deviation to use

| The measure is | Use | Result in |
|---|---|---|
| a rate (interest rate, unemployment rate) | `dev_abs` | percentage points |
| a growth rate made by `yoy`, `qoq` or `qoq_ann` | `dev_abs` | percentage points |
| a level (real output, a price index, an exchange rate) | `dev_pct` | percent of the baseline |
| a series that can be zero or change sign (a balance, a shock variable) | `dev_abs` | the series' own units |

A report picks the same way when `deviation` is left out, with `units:` marking the rates.

### Periods

Quarters are written `2026Q3` (also read: `2026q3`, `2026-Q3`, `Q3 2026`), years `2026`, ranges `"2026Q3:2031Q4"` or `"2026:2030"` with both ends included and of one frequency. A filter whose bounds have the other frequency compares by year: `--from 2026Q3` keeps the annual value for 2026.

### Run statuses

| Status | Meaning |
|---|---|
| `Planned`, `Reuse` | dry run: would be solved, or would be taken from an earlier run |
| `Succeeded` | solved or reused; its results are in the results file |
| `Failed` (or another final status from the API) | the model could not apply or solve the commands; `failure` holds the API's reason |
| `Queued`, `InProgress` | still running after `timeout_seconds`; look for the forecast later with `workspace ls` |
| `Error` | the submit was rejected or contact was lost; a solve request is never sent twice, so check the workspace before running again |
| `Missing` | a forecast kept from an earlier run no longer exists; solve it again with `--only NAME` |
| `NotRun` | left out by `--only`, with no earlier entry for this release |

### Exit codes

| Code | Meaning |
|---|---|
| 0 | success |
| 1 | the command ran but found problems: a scenario that did not succeed (`run`), a file that does not parse or, with `--strict`, a warning (`scenario validate`), a missing, expired or refused token (`auth status`), no values or metadata returned (`data`, `meta`), no releases found (`releases`), findings (`check-leaks`) |
| 2 | a usage error, bad input or an API error; also `workspace rm` without `--yes` |
| 130 | interrupted with Ctrl+C |

Errors print one `error:` line and one `hint:` line on standard error. Tables go to standard output and status lines to standard error, so `> file` captures the table alone.

## Confidentiality

The GEM is a licensed model. This repository holds code only; everything the model returns stays on the user's machine and in the API workspace.

| Never commit | Keep it here instead |
|---|---|
| tokens, passwords and the `OE_AUTH_*` values | environment variables |
| fetched values, results, reports, charts, run manifests | the project's `outputs/` folder, outside the repository |
| equations, coefficients, parameter tables, catalog dumps, metadata exports | the same |
| release ids and forecast ids | configs that name releases by path |
| scenario files with real codes or with levels derived from the model (`resolve: levels`) | the project folder, outside the repository |

- The repository's `.gitignore` ignores `outputs/`, `.oegem_cache/`, `.3fs` files, data and document formats (csv, xlsx, parquet, json, tex, html, pdf, png, svg and others) and credential files such as `.env`. It does not ignore `.yaml` files: keep configs in a project folder outside the repository.
- Run `python -m oegem check-leaks --tracked --history --repo "<path-to>/OE-GEM-scenario-tools"` before every push, and `check-leaks --staged` before a commit. There is no pre-commit hook; the check is run by hand.
- Solve new scenarios into `/me` first and look at the results before writing anything to a shared folder. Items in shared workspace folders cannot be deleted unless they sit in an archive folder; a wrong forecast there stays visible until it is archived.
- A solve submit is never retried automatically, so one request never starts two solves. When contact with a submitted solve is lost, check the workspace (`workspace ls`) before submitting again.
- If something leaks: amend or reset the commit before pushing; once pushed, rewrite the history and ask the host to purge cached copies; treat an exposed token as compromised until it expires.

## Troubleshooting

Add `-v` for more detail and `-vv` for a traceback. When a command fails live, try it with `--demo`: if it works there, the problem lies in access, rights or the real data; if not, in the files or the command line.

| Symptom | Cause | Fix |
|---|---|---|
| `No Oxford Economics API token found in the OE_TOKEN environment variable.` | `OE_TOKEN` is not set in this terminal | set it ([live step 1](#the-same-run-on-the-live-service)), or add `--demo` |
| `HTTP 401 ... (token missing, invalid or expired ...)` | the token expired (about 24 hours) or was pasted incompletely | get a fresh token from the get-token page; `auth status` shows the expiry |
| `TLS certificate verification failed (... CERTIFICATE_VERIFY_FAILED ...)` | a proxy re-signs traffic with a certificate Python does not trust | install truststore and leave `OE_TLS` unset; if that fails, `OE_TLS=relaxed` ([TLS](#tls-behind-a-corporate-proxy)) |
| `Unknown TLS mode '...'` | a typo in `OE_TLS` | use `auto`, `truststore`, `relaxed` or `default` |
| `Release '...' not found under ...`, or `No dated release matches 'latest...'` | a misspelled name, or (live, for now) a name or `latest` spec that needs the release tree | name the release by path or forecast id ([Status](#status-and-known-limits)) |
| `HTTP 403 ...` (not allowed on this resource) | no rights on that folder or release, a write into the release tree, or a delete in a shared folder | write to `/me`; archive shared items instead of deleting them |
| `HTTP 404 ... (not found ...)` | a wrong path or id, a missing parent folder, or `/me` rewritten by Git Bash | check with `workspace ls`; create parents with `workspace mkdir -p`; in Git Bash write `me/...` |
| a quarterly command fails the solve for an economy whose `data` shows annual periods only | the economy is annual-only | use years in that economy's commands; keep `annual_fallback` on |
| `HTTP 409` at submit, or a workspace path ending in `-2` or `-3` | the output path exists already; the API never writes over a forecast | nothing to do: `run` retries as `<path>-2`, then `<path>-3`, then records `Error` |
| `Failed` in the run table, exit status 1 | the model could not apply or solve the commands | read the `failure` text (also in `manifest.json`); run `scenario validate --catalogue`; check that shocks fall inside the solve range; fix and run again (resume skips the solved ones) |
| `Still InProgress after ... s` | the solve outlasted `timeout_seconds` | look for the forecast later with `workspace ls`; raise `solve.timeout_seconds` |
| `Lost contact with solve '...'` | the connection broke while waiting | check the output path with `workspace ls` before resubmitting |
| `no values returned: check the codes ...` | the code is not in this release, or the period range lies outside the data | `catalogue search`; widen `--from` and `--to` |
| `could not parse YAML: ...` | wrong indentation, a tab, or an unquoted range | fix the indentation; quote ranges such as `"2026:2030"` |
| `file not found: ...` | a relative path from another folder; on Windows, a full path of 260 characters or more | paths on the command line start from the current folder, paths in a config from its folder; use a shorter project folder |
| `cannot write or read ...: permission denied` | the file is open in Excel | close it and run again; the manifest keeps the finished solves |
| `Parquet files need a parquet engine ...` | pyarrow is missing | `python -m pip install pyarrow`, or write csv or xlsx |
| `ModuleNotFoundError: No module named 'oegem'` | Python cannot see the repository folder | run from the repository folder or set `PYTHONPATH` ([Two ways to run](#two-ways-to-run-the-toolkit)) |

## Status and known limits

Status on 17 December 2026.

- Everything is tested offline on the synthetic demo backend: 389 Python tests (`python -m pytest`).
- Testing against the live service is not complete. The token check (`auth status`) has been run live and works.
- In the first live check, `releases` did not descend into the sub-folders of the release tree, so `latest`, `latest:5yr` and bare release names found no release. Until this is fixed, name the release by a path (below the release root, or in full) or by a forecast id: these two forms do not use the tree listing.
- Solves, data fetches, metadata, equations and economy profiles have not yet been run live through this toolkit, and the thresholds of the economy-profile classes are untested on a real release.

## License

The code is released under the MIT License ([LICENSE](LICENSE)). The license covers the code only. Model output, data and equations obtained through the API remain under the user's agreement with Oxford Economics.
