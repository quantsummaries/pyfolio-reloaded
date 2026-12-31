# Pyfolio Reloaded User Guide

This guide covers the essentials of `src/pyfolio/tears.py` and how its tear-sheet entry points compose plotting, analytics, and reporting helpers.
Code repository: https://github.com/quantsummaries/pyfolio-reloaded

## Table of contents

- [tears.py](#tearspy)
  - [Dependency-based reading roadmap for tears](#dependency-based-reading-roadmap-for-tears)
  - [Functional categorization of documented functions](#functional-categorization-of-documented-functions)
  - [`timer`](#timer)
  - [`create_full_tear_sheet`](#create_full_tear_sheet)
  - [`create_simple_tear_sheet`](#create_simple_tear_sheet)
  - [`create_returns_tear_sheet`](#create_returns_tear_sheet)
  - [`create_position_tear_sheet`](#create_position_tear_sheet)
  - [`create_txn_tear_sheet`](#create_txn_tear_sheet)
  - [`create_round_trip_tear_sheet`](#create_round_trip_tear_sheet)
  - [`create_interesting_times_tear_sheet`](#create_interesting_times_tear_sheet)
  - [`create_capacity_tear_sheet`](#create_capacity_tear_sheet)
  - [`create_perf_attrib_tear_sheet`](#create_perf_attrib_tear_sheet)
- [wrapper.py](#wrapperpy)
  - [Dependency-based reading roadmap for wrapper](#dependency-based-reading-roadmap-for-wrapper)
  - [Functional categorization of documented functions](#functional-categorization-of-documented-functions-1)
  - [`return_stats_wrapper`](#return_stats_wrapper)
  - [`intraday_to_daily_port_rets`](#intraday_to_daily_port_rets)

## tears.py
[Back to TOC](#table-of-contents)

`pyfolio.tears` is the high-level orchestration layer for strategy diagnostics. It produces tear sheets by combining performance tables and multi-panel figures from `plotting`, `pos`, `txn`, `round_trips`, `capacity`, and `perf_attrib`.

Most public functions are decorated with `@plotting.customize`, which means they accept `set_context` as an extra keyword argument via the decorator wrapper even when it is not present in the raw function signature.

### Dependency-based reading roadmap for tears
[Back to TOC](#table-of-contents)

Read `pyfolio.tears` in the order below so orchestration logic is understood before specialized subreports.

| Stage | Functions to read | What to understand |
| --- | --- | --- |
| 1. Helper + orchestrator | `timer`, `create_full_tear_sheet` | Timing helper behavior and the conditional dispatch rules that choose which tear sheets run from available inputs. |
| 2. Core risk/return views | `create_simple_tear_sheet`, `create_returns_tear_sheet` | Baseline performance statistics and return-path plotting layout. |
| 3. Holdings + trading diagnostics | `create_position_tear_sheet`, `create_txn_tear_sheet` | Exposure, concentration, holdings, turnover, and transaction-timing analysis. |
| 4. Advanced diagnostics | `create_round_trip_tear_sheet`, `create_interesting_times_tear_sheet`, `create_capacity_tear_sheet`, `create_perf_attrib_tear_sheet` | Trade-lifecycle analysis, stress-period behavior, liquidity/capacity constraints, and factor attribution. |

The graph below shows direct calls inside this module:

```mermaid
flowchart TD
    Ret["create_returns_tear_sheet"] --> Full["create_full_tear_sheet"]
    Stress["create_interesting_times_tear_sheet"] --> Full
    Pos["create_position_tear_sheet"] --> Full
    Txn["create_txn_tear_sheet"] --> Full
    RT["create_round_trip_tear_sheet"] --> Full
    Cap["create_capacity_tear_sheet"] --> Full
    Attr["create_perf_attrib_tear_sheet"] --> Full
```

### Functional categorization of documented functions
[Back to TOC](#table-of-contents)

The documented `tears` functions can be grouped by analytical purpose:

- **Orchestration:** `create_full_tear_sheet`
- **Core performance summary:** `create_simple_tear_sheet`, `create_returns_tear_sheet`
- **Portfolio structure diagnostics:** `create_position_tear_sheet`
- **Transaction diagnostics:** `create_txn_tear_sheet`
- **Trade lifecycle diagnostics:** `create_round_trip_tear_sheet`
- **Stress-event diagnostics:** `create_interesting_times_tear_sheet`
- **Liquidity/capacity diagnostics:** `create_capacity_tear_sheet`
- **Factor attribution diagnostics:** `create_perf_attrib_tear_sheet`
- **Timing utility:** `timer`

### `timer`
[Back to TOC](#table-of-contents)

**Signature:** `timer(msg_body: str, previous_time: float) -> float`

Prints elapsed time as `Finished <msg_body> (required N.NN seconds).` and returns the current timestamp (`time.time()` value). It is a standalone utility and is not called by other functions in `tears.py`.

### `create_full_tear_sheet`
[Back to TOC](#table-of-contents)

**Signature:** `create_full_tear_sheet(returns: pd.Series, positions: pd.DataFrame | None = None, transactions: pd.DataFrame | None = None, market_data: pd.DataFrame | None = None, benchmark_rets: pd.Series | None = None, slippage: float | int | None = None, live_start_date: Any = None, sector_mappings: Mapping[str, str] | pd.Series | None = None, round_trips: bool = False, estimate_intraday: str | bool = "infer", hide_positions: bool = False, cone_std: float | tuple[float, ...] = (1.0, 1.5, 2.0), bootstrap: bool = False, unadjusted_returns: pd.Series | None = None, turnover_denom: str = "AGB", set_context: bool = True, factor_returns: pd.DataFrame | None = None, factor_loadings: pd.DataFrame | None = None, pos_in_dollars: bool = True, header_rows: Mapping[str, Any] | None = None, factor_partitions: Mapping[str, Sequence[str]] | None = FACTOR_PARTITIONS) -> None`

Primary orchestrator that dispatches sub-tear-sheets based on which optional inputs are provided.

**Behavior**

- If `slippage` and `transactions` are passed and `unadjusted_returns` is not, it stores a copy of raw returns and applies `txn.adjust_returns_for_slippage(...)`.
- Resolves intraday handling through `utils.check_intraday(...)`.
- Always calls:
  - `create_returns_tear_sheet(...)`
  - `create_interesting_times_tear_sheet(...)`
- If `positions` is present, also calls `create_position_tear_sheet(...)`.
- If `positions` and `transactions` are present, also calls `create_txn_tear_sheet(...)`.
- If `round_trips=True`, also calls `create_round_trip_tear_sheet(...)`.
- If `market_data` is present, also calls `create_capacity_tear_sheet(...)`.
- If both `factor_returns` and `factor_loadings` are present, also calls `create_perf_attrib_tear_sheet(...)`.

**Returns**

No value. Produces tables/figures through side effects.

### `create_simple_tear_sheet`
[Back to TOC](#table-of-contents)

**Signature:** `create_simple_tear_sheet(returns: pd.Series, positions: pd.DataFrame | None = None, transactions: pd.DataFrame | None = None, benchmark_rets: pd.Series | None = None, slippage: float | int | None = None, estimate_intraday: str | bool = "infer", live_start_date: Any = None, turnover_denom: str = "AGB", header_rows: Mapping[str, Any] | None = None) -> None`

Compact single-figure summary version of the full tear sheet.

**Behavior**

- Runs intraday normalization (`utils.check_intraday(...)`).
- Optionally adjusts returns for slippage when `slippage` and `transactions` are present.
- Builds a dynamic subplot grid based on:
  - `benchmark_rets` (adds rolling beta),
  - `positions` (adds exposures/top positions/holdings/long-short holdings),
  - `transactions` (adds turnover + transaction timing).
- Always renders cumulative returns, rolling Sharpe, underwater chart, and summary performance stats.

**Returns**

No value. Produces one composed figure plus printed stats tables.

### `create_returns_tear_sheet`
[Back to TOC](#table-of-contents)

**Signature:** `create_returns_tear_sheet(returns: pd.Series, positions: pd.DataFrame | None = None, transactions: pd.DataFrame | None = None, live_start_date: Any = None, cone_std: float | tuple[float, ...] = (1.0, 1.5, 2.0), benchmark_rets: pd.Series | None = None, bootstrap: bool = False, turnover_denom: str = "AGB", header_rows: Mapping[str, Any] | None = None, return_fig: bool = False) -> plt.Figure | None`

Comprehensive return-path, risk, and drawdown report.

**Behavior**

- Clips returns to benchmark range when `benchmark_rets` is present (`utils.clip_returns_to_benchmark`).
- Raises `ValueError` if `returns` is empty.
- Prints/show tables with `plotting.show_perf_stats(...)` and `plotting.show_worst_drawdown_periods(...)`.
- Plots rolling/cumulative returns (standard, vol-matched, log-scale), daily returns, rolling volatility, rolling Sharpe, drawdown charts, and monthly/annual return views.
- With `benchmark_rets`, adds rolling beta.
- With `bootstrap=True`, requires `benchmark_rets`; otherwise raises `ValueError`.

**Returns**

- `plt.Figure` when `return_fig=True`
- `None` otherwise

### `create_position_tear_sheet`
[Back to TOC](#table-of-contents)

**Signature:** `create_position_tear_sheet(returns: pd.Series, positions: pd.DataFrame, show_and_plot_top_pos: int = 2, hide_positions: bool = False, sector_mappings: Mapping[str, str] | pd.Series | None = None, transactions: pd.DataFrame | None = None, estimate_intraday: str | bool = "infer", return_fig: bool = False) -> plt.Figure | None`

Portfolio-structure diagnostics for exposures and concentration.

**Behavior**

- Applies intraday normalization.
- Forces `show_and_plot_top_pos=0` when `hide_positions=True`.
- Always plots exposures, top positions, concentration, holdings, long/short holdings, and gross leverage.
- If `sector_mappings` is provided and mapped sectors are available, computes sector allocations and adds a sector-allocation panel.

**Returns**

- `plt.Figure` when `return_fig=True`
- `None` otherwise

### `create_txn_tear_sheet`
[Back to TOC](#table-of-contents)

**Signature:** `create_txn_tear_sheet(returns: pd.Series, positions: pd.DataFrame, transactions: pd.DataFrame, turnover_denom: str = "AGB", unadjusted_returns: pd.Series | None = None, estimate_intraday: str | bool = "infer", return_fig: bool = False) -> plt.Figure | None`

Transaction-focused diagnostics.

**Behavior**

- Applies intraday normalization.
- Always plots turnover, daily volume, turnover histogram, and transaction timing histogram.
- If turnover histogram generation fails, emits `UserWarning` and continues rendering the rest.
- If `unadjusted_returns` is provided, also plots slippage sweep and slippage sensitivity.

**Returns**

- `plt.Figure` when `return_fig=True`
- `None` otherwise

### `create_round_trip_tear_sheet`
[Back to TOC](#table-of-contents)

**Signature:** `create_round_trip_tear_sheet(returns: pd.Series, positions: pd.DataFrame, transactions: pd.DataFrame, sector_mappings: Mapping[str, str] | pd.Series | None = None, estimate_intraday: str | bool = "infer", return_fig: bool = False, hide_positions: bool = False) -> plt.Figure | None`

Round-trip trade lifecycle analysis (duration/frequency/profitability).

**Behavior**

- Applies intraday normalization.
- Adds closing transactions and extracts round trips using beginning-of-day portfolio value.
- If fewer than 5 round trips are found, emits `UserWarning` and exits early.
- Prints round-trip statistics.
- Shows per-symbol profit attribution unless `hide_positions=True`.
- If `sector_mappings` is provided, computes sector-level round-trip attribution.
- Plots round-trip lifetimes, probability of profitable trades, holding-time distribution, and PnL distributions in dollars and percent.

**Returns**

- `plt.Figure` when `return_fig=True`
- `None` otherwise

### `create_interesting_times_tear_sheet`
[Back to TOC](#table-of-contents)

**Signature:** `create_interesting_times_tear_sheet(returns: pd.Series, benchmark_rets: pd.Series | None = None, periods: Mapping[str, Any] | None = None, legend_loc: Any = "best", return_fig: bool = False) -> plt.Figure | None`

Stress-event performance diagnostics.

**Behavior**

- Extracts predefined/custom event windows with `timeseries.extract_interesting_date_ranges(...)`.
- If no overlap exists, emits `UserWarning` and exits early.
- Prints event-level summary stats (`mean/min/max`).
- For each event, plots cumulative strategy returns; if benchmark is provided, overlays benchmark cumulative returns and legend.

**Returns**

- `plt.Figure` when `return_fig=True`
- `None` otherwise

### `create_capacity_tear_sheet`
[Back to TOC](#table-of-contents)

**Signature:** `create_capacity_tear_sheet(returns: pd.Series, positions: pd.DataFrame, transactions: pd.DataFrame, market_data: pd.DataFrame, liquidation_daily_vol_limit: float = 0.2, trade_daily_vol_limit: float = 0.05, last_n_days: int = utils.APPROX_BDAYS_PER_MONTH * 6, days_to_liquidate_limit: int = 1, estimate_intraday: str | bool = "infer", return_fig: bool = False, hide_positions: bool = False) -> plt.Figure | None`

Liquidity and capacity constraints report.

**Behavior**

- Applies intraday normalization.
- Unless `hide_positions=True`, prints:
  - max days-to-liquidate tables (whole backtest and trailing `last_n_days`),
  - low-liquidity transaction tables where consumed bar percent exceeds threshold.
- Computes backtest starting capital from first-day positions and returns.
- Plots capacity sweep (`plotting.plot_capacity_sweep`) over portfolio values from 100k to 300M in 1M steps.

**Returns**

- `plt.Figure` when `return_fig=True`
- `None` otherwise

### `create_perf_attrib_tear_sheet`
[Back to TOC](#table-of-contents)

**Signature:** `create_perf_attrib_tear_sheet(returns: pd.Series, positions: pd.DataFrame, factor_returns: pd.DataFrame, factor_loadings: pd.DataFrame, transactions: pd.DataFrame | None = None, pos_in_dollars: bool = True, factor_partitions: Mapping[str, Sequence[str]] | None = FACTOR_PARTITIONS, return_fig: bool = False) -> plt.Figure | None`

Factor-attribution report combining cumulative attribution and exposure views.

**Behavior**

- Computes `portfolio_exposures` and `perf_attrib_data` via `perf_attrib.perf_attrib(...)`.
- Displays section header text in notebook output.
- Prints aggregated attribution stats via `perf_attrib.show_perf_attrib_stats(...)`.
- Always plots aggregate attributable returns.
- If `factor_partitions` is provided:
  - plots partitioned cumulative factor-contribution panels per partition family,
  - plots partitioned risk-exposure panels per partition family.
- If `factor_partitions is None`, uses unpartitioned all-factor plots.

**Returns**

- `plt.Figure` when `return_fig=True`
- `None` otherwise

## wrapper.py
[Back to TOC](#table-of-contents)

`pyfolio.wrapper` provides file-output-oriented wrappers around tear-sheet and performance utilities. It bridges raw return series/dataframes into persisted artifacts (`.png` and `.parquet`) and tabular performance outputs.

### Dependency-based reading roadmap for wrapper
[Back to TOC](#table-of-contents)

Read `pyfolio.wrapper` in this order:

| Stage | Functions to read | What to understand |
| --- | --- | --- |
| 1. Single-series pipeline | `return_stats_wrapper` | Validation rules, branch by trading frequency, artifact writing, atomic image persistence, and figure lifecycle management. |
| 2. Batch feature/horizon pipeline | `intraday_to_daily_port_rets` | Intraday-to-daily compounding, per-feature/per-horizon iteration, and aggregation of per-series statistics. |

Direct call graph:

```mermaid
flowchart TD
    Single["return_stats_wrapper"] --> Batch["intraday_to_daily_port_rets"]
    RetSheet["tears.create_returns_tear_sheet"] --> Single
    Perf["timeseries.perf_stats"] --> Single
    Roll["plotting.plot_rolling_returns"] --> Single
```

### Functional categorization of documented functions
[Back to TOC](#table-of-contents)

- **Per-series reporting + persistence:** `return_stats_wrapper`
- **Batch conversion + orchestration:** `intraday_to_daily_port_rets`

### `return_stats_wrapper`
[Back to TOC](#table-of-contents)

**Signature:** `return_stats_wrapper(port_rets: pd.Series, freq: int, output_dir: Path | str, benchmark_rets: pd.Series = None) -> pd.DataFrame`

Generate a returns chart and persist return/statistics artifacts for one named return series.

**How it differs from `tears.create_returns_tear_sheet`**

- `return_stats_wrapper` is a higher-level orchestration/persistence helper:
  - validates inputs (`freq`, `port_rets.name`),
  - branches on trading frequency (`freq == 1` full tear sheet, `freq > 1` rolling-returns-only view),
  - computes perf stats via `timeseries.perf_stats(...)`,
  - writes image and parquet outputs to `output_dir`,
  - and manages figure lifecycle cleanup.
- `tears.create_returns_tear_sheet` is a lower-level analysis/plotting function:
  - builds the multi-panel returns tear-sheet figure and prints/shows summary stats and drawdown tables,
  - optionally returns the figure when `return_fig=True`,
  - but does not write output files or manage output paths itself.

**Behavior**

- Validates:
  - `freq` must be a positive integer (`numbers.Integral` and `>= 1`), otherwise `ValueError`.
  - `port_rets.name` must be set, otherwise `ValueError` (used in output filenames).
- Converts `output_dir` to `Path`.
- Tracks pre-existing figure IDs and closes only figures created in this call (`finally` block).
- If `freq == 1`:
  - creates a full returns tear-sheet figure through `tears.create_returns_tear_sheet(..., return_fig=True)`,
  - computes performance statistics via `timeseries.perf_stats(...)`,
  - returns a dataframe with columns `metric`, `value`.
- If `freq > 1`:
  - creates a simple rolling-returns figure via `plotting.plot_rolling_returns(..., cone_std=None)`,
  - returns an empty dataframe with columns `metric`, `value`.
- Persists artifacts:
  - writes image `returns_tear_sheet_<name>.png` atomically using a `.partial` temp file then rename/replace,
  - writes `returns_<name>.parquet`,
  - when `freq == 1`, writes `perf_stats_<name>.parquet`,
  - when `freq > 1`, removes any stale `perf_stats_<name>.parquet`.

**Returns**

- `pd.DataFrame` with `metric`/`value` rows when `freq == 1`
- empty `pd.DataFrame(columns=["metric", "value"])` when `freq > 1`

**Example input and output**

Example `port_rets` numeric values used below: `[0.0100, -0.0040, 0.0065]` (i.e., +1.00%, -0.40%, +0.65%).

```python
import pandas as pd
from pathlib import Path
from pyfolio.wrapper import return_stats_wrapper

dates = pd.to_datetime(["2026-01-02", "2026-01-05", "2026-01-06"])
port_rets = pd.Series([0.0100, -0.0040, 0.0065], index=dates, name="alpha_1d")
benchmark_rets = pd.Series([0.0080, -0.0030, 0.0050], index=dates, name="spy")

stats = return_stats_wrapper(
    port_rets=port_rets,
    freq=1,
    output_dir=Path("outputs/pyfolio"),
    benchmark_rets=benchmark_rets,
)

print(stats.head())
```

Example returned dataframe shape/content (illustrative):

```text
           metric     value
0   Annual return   0.1234
1  Cumulative returns 0.0125
2  Annual volatility  0.1456
3   Sharpe ratio      0.8421
...
```

Artifacts written to `outputs/pyfolio` for this call:

- `returns_tear_sheet_alpha_1d.png`
- `returns_alpha_1d.parquet`
- `perf_stats_alpha_1d.parquet` (because `freq == 1`)

If called with `freq > 1`, the function still writes the PNG + returns parquet, but returns an empty dataframe with columns `metric`, `value` and removes any stale `perf_stats_<name>.parquet`.

### `intraday_to_daily_port_rets`
[Back to TOC](#table-of-contents)

**Signature:** `intraday_to_daily_port_rets(intraday_port_rets: pd.DataFrame, output_dir: Path) -> pd.DataFrame`

Convert grouped intraday return columns to daily returns, run per-series reporting, and aggregate performance statistics.

**Behavior**

- Determines return columns as all columns except `date` and `feature`.
- Groups input by `feature` (preserving input order with `sort=False`).
- For each feature:
  - reindexes on `date` and sorts,
  - compounds intraday to daily returns per column using `(1 + r)` product by normalized date, then subtracts 1.
- For each horizon/return column:
  - builds a named daily `pd.Series` as `<feature>_<horizon>`,
  - calls `return_stats_wrapper(..., freq=1, output_dir=output_dir)`,
  - if stats are non-empty, renames `value` to `<feature>_<horizon>` and appends by metric index.
- Concatenates all collected stats on columns and resets index.

**Returns**

- Combined dataframe with `metric` plus one column per `<feature>_<horizon>` when data exists
- empty dataframe when no statistics were produced

**Example input and output**

```python
import pandas as pd
from pathlib import Path
from pyfolio.wrapper import intraday_to_daily_port_rets

intraday_port_rets = pd.DataFrame(
    {
        "date": pd.to_datetime(
            [
                "2026-01-02 10:00", "2026-01-02 15:30", "2026-01-05 11:00",
                "2026-01-02 10:00", "2026-01-02 15:30", "2026-01-05 11:00",
            ]
        ),
        "feature": ["mom", "mom", "mom", "value", "value", "value"],
        "ret_1d": [0.0020, -0.0010, 0.0030, 0.0015, 0.0005, -0.0020],
        "ret_5d": [0.0040, -0.0020, 0.0060, 0.0030, 0.0010, -0.0035],
    }
)

perf = intraday_to_daily_port_rets(
    intraday_port_rets=intraday_port_rets,
    output_dir=Path("outputs/pyfolio"),
)

print(perf.head())
```

Example input (tabular):

```text
date                 feature  ret_1d   ret_5d
2026-01-02 10:00     mom      0.0020   0.0040
2026-01-02 15:30     mom     -0.0010  -0.0020
2026-01-05 11:00     mom      0.0030   0.0060
2026-01-02 10:00     value    0.0015   0.0030
2026-01-02 15:30     value    0.0005   0.0010
2026-01-05 11:00     value   -0.0020  -0.0035
```

Example returned dataframe shape/content (illustrative):

```text
               metric  mom_ret_1d  mom_ret_5d  value_ret_1d  value_ret_5d
0       Annual return      0.1120      0.1680        0.0870        0.1300
1  Cumulative returns      0.0040      0.0080       -0.0000        0.0005
2   Annual volatility      0.1420      0.1490        0.1260        0.1330
...
```

Artifacts written in `outputs/pyfolio` are generated per `<feature>_<horizon>` series through `return_stats_wrapper` (PNG + returns parquet + perf-stats parquet when `freq=1`).
