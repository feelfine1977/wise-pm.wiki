# WISE: from process expectations to investigation priorities

**WISE (Weighted Insights for Evaluating Efficiency)** is a Python library for assessing event logs against explicit expectations and identifying business groups to investigate. It connects a versioned process norm, case-level evidence, stakeholder perspectives and explained priorities.

Use WISE to answer:

- **What deserves attention?** Identify the criteria and layers contributing to an assessment.
- **Where should we investigate?** Group cases by vendor, company, team, process type or other case attributes.
- **Why does this group receive priority?** Inspect its support, score gap and contributing layers.
- **How does the perspective matter?** Apply alternative weights to the same assessed behaviour.

[Source code](https://github.com/feelfine1977/wise-pm) · [Library guide](https://github.com/feelfine1977/wise-pm/blob/main/packages/wise-pm/README.md) · [Dataset evaluation](https://github.com/feelfine1977/wise-pm/blob/main/packages/wise-pm/evaluation/README.md) · [Report an issue](https://github.com/feelfine1977/wise-pm/issues)

## Contents

- [How WISE works](#how-wise-works)
- [Install from the repository](#install-from-the-repository)
- [Run the built-in example](#run-the-built-in-example)
- [Assess your own event log](#assess-your-own-event-log)
- [Interpret the outputs](#interpret-the-outputs)
- [Choose norms and views](#choose-norms-and-views)
- [Reproduce dataset evaluations](#reproduce-dataset-evaluations)
- [Use the Jupyter notebook](#use-the-jupyter-notebook)
- [Develop and test](#develop-and-test)
- [Citation and licence](#citation-and-licence)

## How WISE works

1. **Define the assessment.** State the expected behaviour, the cases each criterion applies to, and how recorded evidence determines its severity.
2. **Organise the criteria.** Group related criteria into named layers and define views that express different preferences.
3. **Score cases.** WISE evaluates bounded violations and combines them into a score for each case and view.
4. **Prioritise groups.** Aggregate cases into business-relevant groups, called *slices*, and compare them with a declared reference.
5. **Inspect the explanation.** Follow priorities back to layers, criteria and case evidence, then use domain knowledge to plan the investigation.

A business objective such as reducing handling effort motivates the assessment. The application still needs explicit observable criteria, thresholds and preferences. These choices are part of the versioned norm.

## Install from the repository

The core library requires **Python 3.10+**. Use **Python 3.11+** if you also want to run the dataset evaluation tools.

Clone the current workspace and create an environment:

```bash
git clone https://github.com/feelfine1977/wise-pm.git
cd wise-pm
python -m venv .venv
```

Activate it on macOS or Linux:

```bash
source .venv/bin/activate
```

Or in Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

Install the library from its package directory:

```bash
python -m pip install -e "./packages/wise-pm[io,stats]"
python -c "import wise; print(wise.__version__)"
```

The distribution is named `wise-pm`; the Python import is `wise`. The repository root is a workspace, so install `packages/wise-pm` rather than the root directory. Always run installation and scripts with the same Python environment.

| Extra | Purpose |
|---|---|
| `io` | Parquet input through pyarrow |
| `stats` | SciPy-backed correlation measures for comparing views |
| `pm4py` | Optional process-mining integration, including XES import |

## Run the built-in example

This synthetic purchase-to-pay example runs without downloading a dataset:

```python
import wise

log = wise.running_p2p_log()
norm = wise.running_p2p_norm()

result = wise.score(log, norm)
backlog = wise.prioritize(result, by="company", view="Finance", gamma=1.0)

print(result.scores.round(4))
print(backlog[["n_cases", "mean_score", "PI", "stable_PI"]].round(4))
print(wise.layer_drivers(result, by="company", view="Finance"))
print(wise.constraint_drivers(result, "Finance", {"company": "B"}))

result.check_decomposition()
```

`check_decomposition()` checks that the reported layer contributions reconstruct case penalties. The extended [quickstart script](https://github.com/feelfine1977/wise-pm/blob/main/packages/wise-pm/examples/quickstart.py) also shows individual cases and norm serialization.

## Assess your own event log

Start with a pandas DataFrame containing one row per event. Declare the case identifier, activity and timestamp columns explicitly. Add case attributes for the groupings and scope conditions you want to use.

The example below assesses recorded invoice presence and the elapsed time from order creation to invoice receipt. Its thresholds are illustrative.

```python
import pandas as pd
import wise

events = pd.DataFrame([
    ("P1", "Order created", "2026-01-01", "A"),
    ("P1", "Invoice received", "2026-01-02", "A"),
    ("P2", "Order created", "2026-01-01", "B"),
    ("P2", "Invoice received", "2026-01-05", "B"),
    ("P3", "Order created", "2026-01-01", "B"),
    ("P3", "Invoice received", "2026-01-07", "B"),
], columns=["case_id", "activity", "timestamp", "vendor"])

log = wise.EventLog(
    events, case_col="case_id", activity_col="activity",
    timestamp_col="timestamp", case_attributes=["vendor"], utc=True,
)
norm = wise.Norm.loads('''{
  "schema_version": 2,
  "name": "Invoice assessment", "version": "1", "scoring_mode": "flat",
  "layers": [{"id": "completeness"}, {"id": "timeliness"}],
  "views": [{"name": "Operations", "constraint_weights": {"invoice": 1, "delay": 1}}],
  "constraints": [
    {"id": "invoice", "layer": "completeness", "type": "presence",
     "params": {"activity": "Invoice received", "m": 1}},
    {"id": "delay", "layer": "timeliness", "type": "lag",
     "params": {"a": "Order created", "b": "Invoice received",
                "delta": 2, "width": 4, "unit": "D"}}
  ]
}''')

assert norm.check(log) == []
result = wise.score(log, norm)
result.check_decomposition()

backlog = wise.prioritize(result, by="vendor", view="Operations", gamma=0)
print(result.scores)
print(backlog[["n_cases", "mean_score", "PI"]])
print(wise.constraint_drivers(result, "Operations", {"vendor": "B"}))
```

The lag severity is zero through two days and reaches one at six days. With the two checks weighted equally, cases P1, P2 and P3 score **1.00, 0.75 and 0.50**. Vendor B has two cases, a mean score of **0.625**, and PI **0.25** against the population mean of **0.75**. The criterion summary shows its within-group penalty composition; the relative priority comes from the comparison with the population.


For a CSV input, replace the constructed DataFrame with `events = pd.read_csv("my_event_log.csv")` and map the actual column names in `wise.EventLog(...)`. Case attributes should have a deliberate case-level interpretation. The wrapper uses the first non-null value per case and reports variation through `log.validate()`.

Keep activity labels consistent with the norm. Decide how lifecycle transitions, equal timestamps, missing timestamps and observation windows should be handled before interpreting the resulting scores. The [EventLog implementation and API documentation](https://github.com/feelfine1977/wise-pm/blob/main/packages/wise-pm/src/wise/log.py) describe these input options.

## Interpret the outputs

| Output | Meaning |
|---|---|
| `result.violations` | Severity of each evaluated criterion, bounded between 0 and 1 |
| `result.in_scope` | Whether each criterion concerns each case |
| `result.scores` | Case scores by view; higher values indicate lower assessed violation |
| `result.contributions[view]` | Case-level layer penalties that reconstruct `1 - score` |
| `wise.prioritize(...)` | Groups ranked by their stabilised Priority Index |
| `wise.layer_drivers(...)` | Group layer profile and differences from the current scored population |
| `wise.constraint_drivers(...)` | Criterion-level summaries within a selected group |
| `result.worst_cases(...)` | Lower-scoring cases for closer inspection |

With default case-count volume and no shrinkage, the Priority Index is:

```text
PI = scored case count × max(reference mean score − group mean score, 0)
```

The default reference is the mean over all scored cases in the selected view. Setting `gamma > 0` shrinks group means towards that reference; `stable_PI` records the resulting priority and controls the returned ordering. When `gamma = 0`, `PI` and `stable_PI` agree.

Priority combines the size of a group with its excess assessed concern. A group with a high average concern can therefore rank below a larger group with a smaller score gap. `wise.penalty_mass(...)` answers a different question: total assessed penalty within a group.

For signed layer explanations of count-based, unshrunk priority, use the same scored population reference and retain negative offsets before clipping the sum. If you provide a custom scalar `baseline`, the classic `layer_drivers` output still uses the current population layer profile; it does not automatically explain the custom target's gap.

Missing or unevaluable severity is not a satisfied criterion. A case with no positively weighted evaluable criterion receives a missing score and is excluded from priority aggregates. The evaluation package also reports weighted evidence coverage alongside its assessments.

These outputs explain the configured assessment and guide investigation. Establishing process causes, intervention effects or achievable savings requires additional domain evidence.

## Choose norms and views

A `wise.Norm` contains layers, constraints, applicability conditions, views and the scoring mode. JSON schema version 2 supports saving, loading and fingerprinting the configuration:

```python
norm.dump("my_norm.json")
loaded = wise.Norm.load("my_norm.json")
print(loaded.describe())
print(loaded.fingerprint())
```

Available criterion families include Presence, Lag, Balance, Singularity, Exclusion, Precedence and Metric. Their exact endpoint and missingness rules matter; consult the [constraint definitions](https://github.com/feelfine1977/wise-pm/blob/main/packages/wise-pm/src/wise/constraints.py) when building a norm.

Two scoring modes are available:

- **`flat`:** renormalise raw criterion weights over the evaluated criteria for each case.
- **`layer_balanced`:** normalise within evaluated layers and then combine the layers carrying weight.

Choose the mode explicitly when designing an assessment. The built-in running example uses `flat`. The historical [BPIC19 example norm](https://github.com/feelfine1977/wise-pm/blob/main/packages/wise-pm/examples/bpic19_norm.json) and the newer ten-criterion [evaluation configuration](https://github.com/feelfine1977/wise-pm/tree/main/packages/wise-pm/evaluation) are separate artifacts.

Native norms under `evaluation/norms/native/` consume **prepared criterion severities and scope flags**. Their corresponding dataset adapters define how those values are extracted from raw records. Use the matching adapter and prepared-data format when replaying these norms.

## Reproduce dataset evaluations

The evaluation package contains **15 declared configurations and 44 primary views**, spanning procurement, service management, lending, expense declarations and healthcare inputs. The collection includes overlapping exports and a small workbook fixture; the configuration count is not a count of independent organisational studies.

| Material | Repository location |
|---|---|
| Input identities, origins and checksums | `packages/wise-pm/evaluation/data_catalog.json` |
| Raw-event adapters and domain rules | `packages/wise-pm/evaluation/adapters/` |
| Loadable prepared-assessment norms | `packages/wise-pm/evaluation/norms/native/` |
| Compact expected results | `packages/wise-pm/evaluation/expected/` |
| Evaluation tests | `packages/wise-pm/evaluation/tests/` |
| Interactive notebook | `packages/wise-pm/evaluation/notebooks/Dataset_Evaluation.ipynb` |

From the repository root, with the environment activated, install the evaluation dependencies:

```bash
python -m pip install -r packages/wise-pm/evaluation/requirements.txt
```

Obtain the inputs identified by the [data catalogue](https://github.com/feelfine1977/wise-pm/blob/main/packages/wise-pm/evaluation/data_catalog.json). Preserve the declared source layout and use inputs matching the recorded hashes. Import and verify them, replacing the example source path with your own:

```bash
python packages/wise-pm/evaluation/data_manager.py import --source-root "/path/to/Datasets"
python packages/wise-pm/evaluation/data_manager.py verify
```

Run the raw adapters followed by native scoring and comparison:

```bash
python packages/wise-pm/evaluation/run.py --output packages/wise-pm/evaluation/results/first-run
```

Choose a new, empty output directory for each run. The pipeline preserves previous results and records its configuration and execution evidence in the output directory.

To reuse an existing prepared assessment collection:

```bash
python packages/wise-pm/evaluation/run.py --prepared-root packages/wise-pm/evaluation/data/prepared --output packages/wise-pm/evaluation/results/prepared-replay
```

The default `data/prepared` collection must already be available locally. A fresh raw run instead writes its prepared adapter outputs under that run's `raw/` directory, which can also be passed as `--prepared-root`.

Raw inputs, prepared case records and complete generated results are **local, ignored directories**. Cloning the repository provides the code, catalogue and norms; it does not download the datasets. Source-data terms remain separate from the software licence.

The [native replay guide](https://github.com/feelfine1977/wise-pm/blob/main/packages/wise-pm/evaluation/NATIVE_REPLAY.md) describes the comparison boundary: native scoring and prioritisation are checked on prepared assessments, while adapters own the raw-event interpretation. See the [evaluation guide](https://github.com/feelfine1977/wise-pm/blob/main/packages/wise-pm/evaluation/README.md) for complete reproduction details.

## Use the Jupyter notebook

Open [Dataset_Evaluation.ipynb](https://github.com/feelfine1977/wise-pm/blob/main/packages/wise-pm/evaluation/notebooks/Dataset_Evaluation.ipynb) in Jupyter or VS Code, selecting the same Python environment used above.

To make that environment available as a named kernel:

```bash
python -m ipykernel install --user --name wise-pm --display-name "Python (WISE)"
```

To reuse the raw run above, set `PREPARED = EVALUATION / "results/first-run/raw"` in the notebook and leave `REBUILD_RAW = False`.

The notebook defaults to replaying local prepared inputs. Set `REBUILD_RAW = True` to rebuild from imported raw inputs. Use `DATASET` and `VIEW` to select the result to inspect; the execution step runs the configured evaluation collection. You can then inspect scores, group priorities, contributions and evidence coverage.

## Develop and test

Evaluation contract tests run without the external datasets:

```bash
python -m pytest packages/wise-pm/evaluation/tests -q
```

For the locked development environment, use the repository's [contribution guide](https://github.com/feelfine1977/wise-pm/blob/main/CONTRIBUTING.md). With `uv` installed, the CI-style commands are:

```bash
uv sync --frozen --all-packages --group dev
uv run --frozen --no-sync pytest -m "not bench and not bpic19" -q
```

The full development checks include linting, formatting, types, import boundaries and hooks. On systems with `make`, run `make check` after the development setup.

When reporting an issue, include the installed version, Python version, operating system, minimal input and norm, the command used, and the traceback. Retain the norm fingerprint and input identity when reporting a reproduction difference.

## Citation and licence

Use [CITATION.cff](https://github.com/feelfine1977/wise-pm/blob/main/CITATION.cff) for the software and method citation. Record the version or commit and the assessment configuration used in an experiment.

The `wise-pm` Python distribution is released under the [MIT licence](https://github.com/feelfine1977/wise-pm/blob/main/packages/wise-pm/LICENSE). Refer to the repository's [licensing information](https://github.com/feelfine1977/wise-pm/blob/main/COMMERCIAL_LICENSING.md) for the scope of separately licensed components.
