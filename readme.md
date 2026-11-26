# mtech Library

Library for accessing market data, corporate actions, corporate financials, security information, universe management, return analytics, risk decomposition, and statistical utilities.

---

## Table of Contents

- [Installation](#installation)
- [Classes Overview](#classes-overview)
- [Quick Start](#quick-start)
- [DateTime](#datetime)
- [Region](#region)
- [DateUtils](#dateutils)
- [Universe](#universe)
- [UniverseBucketing](#universebucketing)
- [MarketData](#marketdata)
- [CorporateActions](#corporateactions)
- [CorporateData](#corporatedata)
- [SecurityInfo](#securityinfo)
- [Returns](#returns)
- [RiskDecomposition](#riskdecomposition)
- [StatHelpers](#stathelpers)
- [MFData](#mfdata)
- [UserData](#userdata)
- [Constants &amp; Columns](#constants--columns)
- [Enums](#enums)

---

## Installation

Import the classes you need:

```python
from mtech import MarketData
from mtech import CorporateActions
from mtech import CorporateData
from mtech import SecurityInfo
from mtech import Universe
from mtech import UniverseBucketing
from mtech import DateTime
from mtech import DateUtils
from mtech import Region
from mtech import Returns
from mtech import RiskDecomposition
from mtech import StatHelpers
from mtech import MFData
from mtech import UserData
from mtech import constants as cns
from mtech import columns as col
from mtech.enums import VOLUME_TYPE
from mtech.enums import FinancialReportType
from mtech.enums import FinancialReportPeriod
from mtech.enums import FinancialReportMetric
from mtech.enums import FinancialType
from mtech.enums import UniverseType
```

---

## Classes Overview

| Class                 | Purpose                                                             |
| --------------------- | ------------------------------------------------------------------- |
| `DateTime`          | Timezone-aware datetime object                                      |
| `Region`            | Exchange and timezone metadata for a region                         |
| `DateUtils`         | Business date arithmetic and calendar utilities                     |
| `Universe`          | Full, coverage, and estimation universes                            |
| `UniverseBucketing` | Bucket securities by market cap, liquidity, risk, sector, earnings and IPO windows, and instrument type |
| `MarketData`        | Prices, volumes, returns, market cap, futures, options, delivery percentage, block and bulk deals |
| `CorporateActions`  | Splits, bonuses, dividends                                          |
| `CorporateData`     | Financial statements, shareholding                                  |
| `SecurityInfo`      | Security lookups, symbol/ISIN/ukey mapping                          |
| `Returns`           | Forward, daily, cumulative, and category returns                    |
| `RiskDecomposition` | Risk-model data, portfolio risk, attribution, and event sensitivity |
| `StatHelpers`       | Winsorization, standardization, correlation, and regression helpers |
| `MFData`            | Mutual fund schemes, NAVs, returns, holdings, AUM, and trades       |
| `UserData`          | Datasets uploaded by your organisation in the Alpha Machine         |
| `constants`         | Constant Variables                                                  |
| `columns`           | Column Variables                                                    |

---

## Quick Start

Many security-level methods accept `ukeys` — unique integer keys that identify securities. The standard way to obtain them is to initialise a universe for a date and extract the keys from it. Everything else follows from there.

```python
from mtech import Universe
from mtech import DateTime
from mtech import Region
from mtech import columns as col
from mtech.enums import UniverseType

# 1. Define your date and region
sdate = DateTime("20240101")
region = Region("IN")

# 2. Get the universe and extract ukeys
univ  = Universe(region).get_universe(univ_type=UniverseType.NIFTY500, date=sdate)
ukeys = univ[col.MSYMBOL_UKEY].tolist()
```

`ukeys` is now a plain Python list of integers that can be passed to security-level methods in `MarketData`, `CorporateActions`, `CorporateData`, `SecurityInfo`, and `Returns`, or embedded in `RiskDecomposition` portfolio weight records.

---

## DateTime

A timezone-aware datetime object. Supports arithmetic, formatting, and epoch conversions. Defaults to `Asia/Kolkata`.

```python
from mtech import DateTime

sdate = DateTime("20240101")
edate = DateTime("20240630")
```

### Constructor

```python
DateTime(input: str, input_tz: str = "Asia/Kolkata", store_tz: str = "Asia/Kolkata")
```

| Parameter    | Type    | Description                                                |
| ------------ | ------- | ---------------------------------------------------------- |
| `input`    | `str` | Date/datetime string                                       |
| `input_tz` | `str` | Timezone of the input string (default: `"Asia/Kolkata"`) |
| `store_tz` | `str` | Timezone to store internally (default: `"Asia/Kolkata"`) |

### Class Methods

#### `DateTime.from_epoch_days(epoch_days)`

| Parameter      | Type    | Description                            |
| -------------- | ------- | -------------------------------------- |
| `epoch_days` | `int` | Integer count of days since Unix epoch |

```python
dt = DateTime.from_epoch_days(19723)
```

### Properties

| Property   | Type    | Description            |
| ---------- | ------- | ---------------------- |
| `year`   | `int` | Year component         |
| `month`  | `int` | Month component        |
| `day`    | `int` | Day component          |
| `hour`   | `int` | Hour component         |
| `minute` | `int` | Minute component       |
| `second` | `int` | Second component       |
| `native` | any     | Native datetime object |

### Methods

| Method                  | Returns  | Description                            |
| ----------------------- | -------- | -------------------------------------- |
| `to_epoch()`          | `int`  | Unix timestamp in seconds              |
| `to_epoch_days()`     | `int`  | Days since Unix epoch                  |
| `datetime(tz)`        | datetime | Native datetime in given timezone      |
| `str_format(fmt, tz)` | `str`  | Formatted string (e.g. `"%Y-%m-%d"`) |
| `input_tz()`          | `str`  | Input timezone string                  |
| `store_tz()`          | `str`  | Storage timezone string                |

### Operators

`DateTime` supports `==`, `<`, `<=`, `hash()`, and `str()`.

```python
sdate = DateTime("20240101")
edate = DateTime("20240630")

sdate < edate        # True
str(sdate)           # "2024-01-01 ..."
sdate.to_epoch()     # 1704067200
```

---

## Region

Provides metadata about exchanges, countries, and timezones for a geographic/market region.

```python
from mtech import Region

region = Region("IN")
```

### Constructor

| Parameter  | Type    | Description               |
| ---------- | ------- | ------------------------- |
| `region` | `str` | Region code e.g. `"IN"` |

### Properties

| Property                   | Type     | Description              |
| -------------------------- | -------- | ------------------------ |
| `name`                   | `str`  | Region identifier        |
| `countries`              | `list` | Countries in the region  |
| `exchanges`              | `list` | All exchanges            |
| `common_stock_exchanges` | `list` | Primary equity exchanges |
| `primary_exchange`       | `str`  | The main exchange        |
| `timezone`               | `str`  | e.g. `"Asia/Kolkata"`  |

```python
print(region.primary_exchange)   # "NSE"
print(region.timezone)           # "Asia/Kolkata"
```

---

## DateUtils

Business date arithmetic, calendar queries, and period boundary helpers.

```python
from mtech import DateUtils

du = DateUtils()
```

### Methods

#### Date Checking

| Method                                              | Parameters                                                           | Returns            | Description                     |
| --------------------------------------------------- | -------------------------------------------------------------------- | ------------------ | ------------------------------- |
| `now(region)`                                     | `region: Region`                                                   | `DateTime`       | Current date and time           |
| `is_busdate(date, region)`                        | `date: DateTime`, `region: Region`                               | `bool`           | Check if date is a business day |
| `get_busdate(date, region, next)`                 | `date: DateTime`, `region: Region`                               | `DateTime`       | Next or previous business date  |
| `shift_busdate(date, region, n)`                  | `date: DateTime`, `region: Region`, `n: int`                   | `DateTime`       | Shift by N business days        |
| `get_busdate_range(start_date, end_date, region)` | `start_date: DateTime`, `end_date: DateTime`, `region: Region` | `List[DateTime]` | All business dates in range     |
| `get_all_busdates(region)`                        | `region: Region`                                                   | `List[DateTime]` | All known business dates        |

```python
region = Region("IN")
sdate  = DateTime("20240101")

du.now(region=region)                                                    # 20260328 11:52:02
du.is_busdate(sdate, region=region)                                      # True
du.get_busdate(sdate, region=region)
du.shift_busdate(sdate, region=region, n=-5)                             # 20231225
du.get_busdate_range(sdate, DateTime("20240105"), region=region)         # [20240101, ..., 20240105]
du.get_all_busdates(region=region)                                       # list of all business datetimes
```

---

#### Calendar Periods

All period methods return `(DateTime, DateTime)` tuples for start and end. The `n` parameter shifts by that many periods (e.g. `n=-1` for previous period, `n=1` for next).

| Method                                            | Description               |
| ------------------------------------------------- | ------------------------- |
| `get_week_start_end(date, region, n)`           | Week boundaries           |
| `get_month_start_end(date, region, n)`          | Month boundaries          |
| `get_quarter_start_end(date, region, n)`        | Quarter boundaries        |
| `get_semi_annual_start_end(date, region, n)`    | Half-year boundaries      |
| `get_financial_year_start_end(date, region, n)` | Financial year boundaries |
| `get_calendar_year_start_end(date, region, n)`  | Calendar year boundaries  |

| Parameter  | Type         | Description                                                       |
| ---------- | ------------ | ----------------------------------------------------------------- |
| `date`   | `DateTime` | Reference date                                                    |
| `region` | `Region`   | Region object (default: `Region("IN")`)                         |
| `n`      | `int`      | Period offset — `0` = current, `-1` = previous, `1` = next |

```python
region = Region("IN")
sdate  = DateTime("20240501")

start, end = du.get_quarter_start_end(sdate, region=region, n=0)         # 20240401, 20240630
start, end = du.get_financial_year_start_end(sdate, region=region, n=-1) # 20230401, 20240331
```

Each has a corresponding `get_all_*` variant that returns a list of `(start, end)` tuples across a date range:

| Method                                                             | Parameters                                                           |
| ------------------------------------------------------------------ | -------------------------------------------------------------------- |
| `get_all_week_start_end(start_date, end_date, region)`           | `start_date: DateTime`, `end_date: DateTime`, `region: Region` |
| `get_all_month_start_end(start_date, end_date, region)`          | `start_date: DateTime`, `end_date: DateTime`, `region: Region` |
| `get_all_quarter_start_end(start_date, end_date, region)`        | `start_date: DateTime`, `end_date: DateTime`, `region: Region` |
| `get_all_semi_annual_start_end(start_date, end_date, region)`    | `start_date: DateTime`, `end_date: DateTime`, `region: Region` |
| `get_all_financial_year_start_end(start_date, end_date, region)` | `start_date: DateTime`, `end_date: DateTime`, `region: Region` |
| `get_all_calendar_year_start_end(start_date, end_date, region)`  | `start_date: DateTime`, `end_date: DateTime`, `region: Region` |

```python
quarters = du.get_all_quarter_start_end(DateTime("20230101"), DateTime("20241231"), region=Region("IN"))
# [(DateTime, DateTime), ...]
```

---

#### Other Utilities

| Method                                                     | Parameters                                                                               | Returns            | Description                         |
| ---------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ------------------ | ----------------------------------- |
| `exchange_calendar(region, force_query)`                 | `region: Region`, `force_query: bool`                                                | `pd.DataFrame`   | Exchange holiday calendar           |
| `epoch_to_datetime(epoch, tz)`                           | `epoch: int`, `tz: str`                                                              | `DateTime`       | Convert Unix epoch to DateTime      |
| `get_last_thurs_of_month(date, region)`                  | `date: DateTime`, `region: Region`                                                   | `DateTime`       | Last Thursday of the month          |
| `add_mins(date, mins)`                                   | `date: DateTime`, `mins: int`                                                        | `DateTime`       | Add minutes to a DateTime           |
| `get_intervals(start_date, end_date, region, step_mins)` | `start_date: DateTime`, `end_date: DateTime`, `region: Region`, `step_mins: int` | `List[DateTime]` | Intraday intervals at fixed step    |
| `get_quarter_index(date, region)`                        | `date: DateTime`, `region: Region`                                                   | `int`            | Quarter number (1–4)               |
| `get_dt_obj_with_filler(date_str, default_date)`         | `date_str: str`, `default_date: str`                                                 | `DateTime`       | Return default if date_str is blank |

```python
region = Region("IN")
sdate  = DateTime("20240115")

du.exchange_calendar(region=region)
du.epoch_to_datetime(1704067200, tz="Asia/Kolkata")
du.get_last_thurs_of_month(sdate, region=region)
du.add_mins(DateTime("20240115 09:30:00"), mins=30)
du.get_intervals(DateTime("20240115 09:15:00"), DateTime("20240115 15:30:00"), region=region, step_mins=5)
du.get_quarter_index(sdate, region=region)
du.get_dt_obj_with_filler("", default_date="20240101")
```

---

## Universe

Manage and retrieve security universes scoped to a `Region`.

```python
from mtech import Universe
from mtech import Region
from mtech import DateTime
from mtech import columns as col
from mtech.enums import UniverseType

region = Region("IN")
sdate  = DateTime("20240101")

univ  = Universe(region).get_universe(univ_type=UniverseType.NIFTY500, date=sdate)
ukeys = univ[col.MSYMBOL_UKEY].tolist()
```

### Methods

#### `get_universe(univ_type, date)`

| Parameter     | Type             | Description                                                                           |
| ------------- | ---------------- | ------------------------------------------------------------------------------------- |
| `univ_type` | `UniverseType` | Universe type e.g. `UniverseType.NIFTY500, UniverseType.BSE500, UniverseType.NIFTY` |
| `date`      | `DateTime`     | Reference date                                                                        |

```python
univ  = Universe(region).get_universe(univ_type=UniverseType.NIFTY500, date=sdate)
ukeys = univ[col.MSYMBOL_UKEY].tolist()
```

---

#### `full_universe(date)`

| Parameter | Type         | Description    |
| --------- | ------------ | -------------- |
| `date`  | `DateTime` | Reference date |

```python
df = Universe(region).full_universe(sdate)
```

---

#### `coverage_universe(date)`

| Parameter | Type         | Description    |
| --------- | ------------ | -------------- |
| `date`  | `DateTime` | Reference date |

```python
df = Universe(region).coverage_universe(sdate)
```

---

#### `estimation_universe(date)`

| Parameter | Type         | Description    |
| --------- | ------------ | -------------- |
| `date`  | `DateTime` | Reference date |

```python
df = Universe(region).estimation_universe(sdate)
```

---

#### `get_universe_map()`

Returns a dictionary mapping universe type names to their definitions. No parameters.

```python
universe_map = Universe(region).get_universe_map()
```

---

## UniverseBucketing

Assign each security in a universe to a bucket: market cap, liquidity (ADTV), risk, GICS sector/industry, earnings window, IPO window, or instrument type. Use it to break down returns, exposures, or portfolio holdings by group.

```python
from mtech import UniverseBucketing
from mtech import Universe
from mtech import DateTime
from mtech import Region
from mtech import columns as col
from mtech.enums import UniverseType

region = Region("IN")
sdate  = DateTime("20240102")

univ  = Universe(region).get_universe(univ_type=UniverseType.NIFTY500, date=sdate)
ukeys = univ[col.MSYMBOL_UKEY].tolist()

ub = UniverseBucketing(region)
```

### Constructor

```python
UniverseBucketing(region: Region = Region("IN"))
```

| Parameter    | Type       | Description                    |
| ------------ | ---------- | ------------------------------ |
| `region`   | `Region` | Region used for business dates (default: `Region("IN")`) |

### How bucketing works

- **One row per input ukey.** Every method returns a row for each ukey in `univ`. A security that cannot be bucketed (no data on the date) gets `"Unknown"` (`cns.UNKNOWN`) in place of a bucket.
- **No look-ahead.** ADTV, market cap, and earnings dates are taken from the business day **before** `date`. Risk uses `date`.
- **Quantile buckets run from small to large.** Where `num_buckets` applies, buckets are labelled `1` … `num_buckets`, and `1` holds the **lowest** values (smallest market cap, least liquid, lowest risk).
- **`ref_univ` sets the comparison group.** By default the quantile cut-offs are computed within `univ` alone. Pass a `UniverseType` (e.g. `UniverseType.NIFTY500`) to compute them over that universe plus `univ`; the result is still returned only for `univ`. This keeps buckets comparable when `univ` is small, such as a 30-stock portfolio.

### Methods

#### `by_market_cap(date, univ, num_buckets=5, ref_univ=None, use_standardized_buckets=False, in_crores=False)`

Buckets securities by market cap. There are three modes:

| Mode | Set | Bucket values |
| --- | --- | --- |
| Quantile (default) | — | `1` … `num_buckets` (`1` = smallest) |
| Standard size classes | `use_standardized_buckets=True` | `"Large Cap"` (top 100 by market cap), `"Mid Cap"` (101–250), `"Small Cap"` (the rest) |
| Fixed size bands | `in_crores=True` | `"(A) > 1L Crores"`, `"(B) 50K - 1L Crores"`, `"(C) 35K - 50K Crores"`, `"(D) 25K - 35K Crores"`, `"(E) 10K - 25K Crores"`, `"(F) 5K - 10K Crores"`, `"(G) < 5K Crores"` |

The standard classes and fixed bands rank against the whole market, so `num_buckets` and `ref_univ` apply only in quantile mode. If both flags are `True`, `use_standardized_buckets` wins.

| Parameter                    | Type             | Description                                                            |
| ---------------------------- | ---------------- | ---------------------------------------------------------------------- |
| `date`                     | `DateTime`     | Reference date                                                         |
| `univ`                     | `List[int]`    | Security keys to bucket                                                |
| `num_buckets`              | `int`          | Number of quantile buckets (default: `5`)                            |
| `ref_univ`                 | `UniverseType` | Universe used to set quantile cut-offs (optional)                      |
| `use_standardized_buckets` | `bool`         | Use Large / Mid / Small Cap classes (default: `False`)               |
| `in_crores`                | `bool`         | Use fixed market-cap bands in ₹ crores (default: `False`)            |

```python
df = ub.by_market_cap(
    date=sdate,
    univ=ukeys,
    use_standardized_buckets=True,
)
# returns pd.DataFrame -> [col.MSYMBOL_UKEY, col.MARKET_CAP]   (col.MARKET_CAP holds the bucket)
```

---

#### `by_adtv(date, univ, num_buckets=5, ref_univ=None, lookback_period=63)`

Buckets securities into quantiles of Average Daily Trading Volume (multi-exchange, by value) over `lookback_period` trading days.

| Parameter           | Type             | Description                                       |
| ------------------- | ---------------- | ------------------------------------------------- |
| `date`            | `DateTime`     | Reference date                                    |
| `univ`            | `List[int]`    | Security keys to bucket                           |
| `num_buckets`     | `int`          | Number of quantile buckets (default: `5`)       |
| `ref_univ`        | `UniverseType` | Universe used to set quantile cut-offs (optional) |
| `lookback_period` | `int`          | ADTV lookback in trading days (default: `63`)   |

```python
df = ub.by_adtv(
    date=sdate,
    univ=ukeys,
    num_buckets=5,
    ref_univ=UniverseType.NIFTY500,
)
# returns pd.DataFrame -> [col.UNDERLYING_MSYMBOL_UKEY, col.ADTV, col.MSYMBOL_UKEY]   (col.ADTV holds the bucket, 1 = least liquid)
```

---

#### `by_risk(date, univ, risk_model="INEC1", risk_type=col.TRISK, num_buckets=5, ref_univ=None)`

Buckets securities into quantiles of risk-model volatility.

| Parameter       | Type             | Description                                                                 |
| --------------- | ---------------- | --------------------------------------------------------------------------- |
| `date`        | `DateTime`     | Reference date                                                              |
| `univ`        | `List[int]`    | Security keys to bucket                                                     |
| `risk_model`  | `str`          | Risk model name (default: `"INEC1"`)                                      |
| `risk_type`   | `str`          | `col.TRISK` (total risk, default) or `col.SRISK` (specific / idiosyncratic risk) |
| `num_buckets` | `int`          | Number of quantile buckets (default: `5`)                                 |
| `ref_univ`    | `UniverseType` | Universe used to set quantile cut-offs (optional)                           |

```python
df = ub.by_risk(
    date=sdate,
    univ=ukeys,
    risk_type=col.SRISK,
    num_buckets=3,
)
# returns pd.DataFrame -> [col.MSYMBOL_UKEY, <risk_type>]   (e.g. col.SRISK holds the bucket, 1 = lowest risk)
```

Any other `risk_type` raises a `ValueError`.

---

#### `by_industry_level(date, univ, category=col.GICS_SECTOR)`

Returns the GICS classification of each security.

| Parameter    | Type          | Description                                                                                  |
| ------------ | ------------- | -------------------------------------------------------------------------------------------- |
| `date`     | `DateTime`  | Reference date                                                                               |
| `univ`     | `List[int]` | Security keys to bucket                                                                      |
| `category` | `str`       | `col.GICS_SECTOR` (default), `col.GICS_GROUP`, `col.GICS_INDUSTRY`, or `col.GICS_SUB_INDUSTRY` |

```python
df = ub.by_industry_level(
    date=sdate,
    univ=ukeys,
    category=col.GICS_INDUSTRY,
)
# returns pd.DataFrame -> [col.MSYMBOL_UKEY, <category>]
```

---

#### `by_earnings_window(date, univ, window_start_days=-5, window_end_days=5)`

Flags securities whose nearest earnings release (previous or upcoming quarter) is within `[window_start_days, window_end_days]` days of `date`. Negative values are days before the release, positive values days after.

| Parameter             | Type          | Description                               |
| --------------------- | ------------- | ----------------------------------------- |
| `date`              | `DateTime`  | Reference date                            |
| `univ`              | `List[int]` | Security keys to check                    |
| `window_start_days` | `int`       | Start of the window (default: `-5`)     |
| `window_end_days`   | `int`       | End of the window (default: `5`)        |

```python
df = ub.by_earnings_window(
    date=sdate,
    univ=ukeys,
    window_start_days=-5,
    window_end_days=5,
)
# returns pd.DataFrame -> [col.MSYMBOL_UKEY, col.EARNINGS]   (bool: True = inside the window)
```

---

#### `by_ipo_window(date, univ, holding_period_days=21)`

Flags securities that listed within the last `holding_period_days` business days, up to and including `date`.

| Parameter               | Type          | Description                                     |
| ----------------------- | ------------- | ----------------------------------------------- |
| `date`                | `DateTime`  | Reference date                                  |
| `univ`                | `List[int]` | Security keys to check                          |
| `holding_period_days` | `int`       | Window length in business days (default: `21`) |

```python
df = ub.by_ipo_window(
    date=sdate,
    univ=ukeys,
    holding_period_days=21,
)
# returns pd.DataFrame -> [col.MSYMBOL_UKEY, col.IPO_WINDOW]   ("In IPO Window [21D]" or "Not in IPO Window")
```

---

#### `by_financial_type(date, univ)`

Returns the instrument type of each security (e.g. equity, futures). The cash ukey (`cns.CASH_MSYMBOL_UKEY`, `-1`) is labelled `"Cash"`, so portfolio weights that include cash can be grouped directly.

| Parameter | Type          | Description             |
| --------- | ------------- | ----------------------- |
| `date`  | `DateTime`  | Reference date          |
| `univ`  | `List[int]` | Security keys to bucket |

```python
df = ub.by_financial_type(date=sdate, univ=ukeys)
# returns pd.DataFrame -> [col.MSYMBOL_UKEY, col.FINANCIAL_TYPE_NAME]
```

---

### Standard Categories

Two methods give a fixed set of named groupings with fixed settings, so results line up across portfolios and dates. `category` must be one of:

| `category`             | Bucket values                                  | Built from                                                                 |
| ---------------------- | ---------------------------------------------- | -------------------------------------------------------------------------- |
| `"Market Cap"`         | `"Large Cap"`, `"Mid Cap"`, `"Small Cap"`      | `by_market_cap(use_standardized_buckets=True)`                           |
| `"Liquidity"`          | `"Low"`, `"Medium"`, `"High"`                  | `by_adtv` — 3 buckets, 63-day lookback, `ref_univ=UniverseType.RM_STANDARD` |
| `"Total Risk"`         | `"Low"`, `"Medium"`, `"High"`                  | `by_risk` — `col.TRISK`, `"INEC1"`, 3 buckets, `ref_univ=UniverseType.RM_STANDARD` |
| `"Idiosyncratic Risk"` | `"Low"`, `"Medium"`, `"High"`                  | `by_risk` — `col.SRISK`, `"INEC1"`, 3 buckets, `ref_univ=UniverseType.RM_STANDARD` |
| `"Sector"`             | GICS sector names                              | `by_industry_level(category=col.GICS_SECTOR)`                            |
| `"Industry"`           | GICS industry names                            | `by_industry_level(category=col.GICS_INDUSTRY)`                          |

Any other `category` raises a `ValueError`.

#### `get_standard_category_data(date, category, univ)`

Returns the bucket of each security for one standard category.

| Parameter    | Type          | Description                          |
| ------------ | ------------- | ------------------------------------ |
| `date`     | `DateTime`  | Reference date                       |
| `category` | `str`       | One of the standard categories above |
| `univ`     | `List[int]` | Security keys to bucket              |

```python
df = ub.get_standard_category_data(
    date=sdate,
    category="Liquidity",
    univ=ukeys,
)
# returns pd.DataFrame -> [col.MSYMBOL_UKEY, col.BUCKET]
```

---

#### `get_securities_in_standard_category_bucket(date, category, bucket, univ)`

Returns the ukeys in `univ` that fall in one bucket of a standard category.

| Parameter    | Type          | Description                                          |
| ------------ | ------------- | ---------------------------------------------------- |
| `date`     | `DateTime`  | Reference date                                       |
| `category` | `str`       | One of the standard categories above                 |
| `bucket`   | `str`       | Bucket value, e.g. `"Mid Cap"`, `"High"`, `"Financials"` |
| `univ`     | `List[int]` | Security keys to filter                              |

```python
mid_caps = ub.get_securities_in_standard_category_bucket(
    date=sdate,
    category="Market Cap",
    bucket="Mid Cap",
    univ=ukeys,
)
# returns List[int]
```

---

## MarketData

Fetch price, volume, return, market cap, futures, options, delivery percentage, and block and bulk deal data for securities.

```python
from mtech import MarketData
from mtech import Universe
from mtech import DateTime
from mtech import Region
from mtech import columns as col
from mtech.enums import UniverseType
from mtech.enums import VOLUME_TYPE
from mtech.enums import FuturesTerm
from mtech.enums import OptionType

region = Region("IN")
sdate  = DateTime("20240101")
edate  = DateTime("20240630")

univ   = Universe(region).get_universe(univ_type=UniverseType.NIFTY500, date=sdate)
ukeys  = univ[col.MSYMBOL_UKEY].tolist()

md = MarketData()
```

### Methods

#### `get_unadjusted_price(date_times, ukeys)`

| Parameter      | Type               | Description            |
| -------------- | ------------------ | ---------------------- |
| `date_times` | `List[DateTime]` | List of dates to query |
| `ukeys`      | `List[int]`      | List of security keys  |

```python
df = md.get_unadjusted_price(
    date_times=[sdate],
    ukeys=ukeys
)
# returns pd.DataFrame -> [col.DATETIME, col.MSYMBOL_UKEY, col.HIGH_PRICE, col.LOW_PRICE, col.OPEN_PRICE, col.CLOSE_PRICE]
```

---

#### `get_adjusted_price(date_times, ukeys)`

| Parameter      | Type               | Description            |
| -------------- | ------------------ | ---------------------- |
| `date_times` | `List[DateTime]` | List of dates to query |
| `ukeys`      | `List[int]`      | List of security keys  |

```python
df = md.get_adjusted_price(
    date_times=[sdate],
    ukeys=ukeys
)
# returns pd.DataFrame -> [col.DATETIME, col.MSYMBOL_UKEY, col.HIGH_PRICE, col.LOW_PRICE, col.OPEN_PRICE, col.CLOSE_PRICE]
```

---

#### `get_daily_returns(date_times, ukeys)`

| Parameter      | Type               | Description            |
| -------------- | ------------------ | ---------------------- |
| `date_times` | `List[DateTime]` | List of dates to query |
| `ukeys`      | `List[int]`      | List of security keys  |

```python
df = md.get_daily_returns(
    date_times=[sdate],
    ukeys=ukeys
)
# returns pd.DataFrame -> [col.DATETIME, col.MSYMBOL_UKEY, col.RETURN, col.RETURN_CTO, col.RETURN_OTC]
```

---

#### `get_unadjusted_volume(date_times, ukeys, volume_type)`

| Parameter       | Type               | Description                                                              |
| --------------- | ------------------ | ------------------------------------------------------------------------ |
| `date_times`  | `List[DateTime]` | List of dates to query                                                   |
| `ukeys`       | `List[int]`      | List of security keys                                                    |
| `volume_type` | `VOLUME_TYPE`    | Volume aggregation type (default: `VOLUME_TYPE.MULTI_EXCHANGE_VOLUME`) |

```python
df = md.get_unadjusted_volume(
    date_times=[sdate],
    ukeys=ukeys,
    volume_type=VOLUME_TYPE.EXCHANGE_VOLUME,
)
# returns pd.DataFrame -> [col.DATETIME, col.MSYMBOL_UKEY, col.VOLUME_SHS, col.VOLUME_NTL]
```

---

#### `get_adjusted_volume(date_times, ukeys, volume_type)`

| Parameter       | Type               | Description                                                              |
| --------------- | ------------------ | ------------------------------------------------------------------------ |
| `date_times`  | `List[DateTime]` | List of dates to query                                                   |
| `ukeys`       | `List[int]`      | List of security keys                                                    |
| `volume_type` | `VOLUME_TYPE`    | Volume aggregation type (default: `VOLUME_TYPE.MULTI_EXCHANGE_VOLUME`) |

```python
df = md.get_adjusted_volume(
    date_times=[sdate],
    ukeys=ukeys,
    volume_type=VOLUME_TYPE.MULTI_EXCHANGE_VOLUME,
)
# returns pd.DataFrame -> [col.DATETIME, col.MSYMBOL_UKEY, col.VOLUME_SHS, col.VOLUME_NTL]
```

---

#### `get_adtv(date_times, ukeys, volume_type, lookback_days)`

Returns Average Daily Trading Volume (ADTV) over a lookback window. Default lookback is 63 days.

| Parameter         | Type               | Description                                                              |
| ----------------- | ------------------ | ------------------------------------------------------------------------ |
| `date_times`    | `List[DateTime]` | List of dates to query                                                   |
| `ukeys`         | `List[int]`      | List of security keys                                                    |
| `volume_type`   | `VOLUME_TYPE`    | Volume aggregation type (default: `VOLUME_TYPE.MULTI_EXCHANGE_VOLUME`) |
| `lookback_days` | `int`            | Lookback window in trading days (default: `63`)                        |

```python
df = md.get_adtv(
    date_times=[sdate],
    ukeys=ukeys,
    volume_type=VOLUME_TYPE.MULTI_EXCHANGE_VOLUME,
    lookback_days=63
)
# returns pd.DataFrame -> [col.DATETIME, col.MSYMBOL_UKEY, col.ADTV]
```

---

#### `get_market_cap(date_times, ukeys)`

| Parameter      | Type               | Description            |
| -------------- | ------------------ | ---------------------- |
| `date_times` | `List[DateTime]` | List of dates to query |
| `ukeys`      | `List[int]`      | List of security keys  |

```python
df = md.get_market_cap(
    date_times=[sdate],
    ukeys=ukeys
)
# returns pd.DataFrame -> [col.DATETIME, col.MSYMBOL_UKEY, col.SHARES_OUTSTANDING, col.MARKET_CAP]
```

---

#### `get_cumulative_daily_returns(start_date, end_date, ukeys, daily_ret_winz_lb, daily_ret_winz_ub)`

Returns cumulative daily returns over a date range. Supports winsorization bounds (default: -10.0 to +10.0).

| Parameter             | Type          | Description                                    |
| --------------------- | ------------- | ---------------------------------------------- |
| `start_date`        | `DateTime`  | Start of the date range                        |
| `end_date`          | `DateTime`  | End of the date range                          |
| `ukeys`             | `List[int]` | List of security keys                          |
| `daily_ret_winz_lb` | `float`     | Lower winsorization bound (default: `-10.0`) |
| `daily_ret_winz_ub` | `float`     | Upper winsorization bound (default: `10.0`)  |

```python
df = md.get_cumulative_daily_returns(
    start_date=sdate,
    end_date=edate,
    ukeys=ukeys,
    daily_ret_winz_lb=-10.0,
    daily_ret_winz_ub=10.0
)
# returns pd.DataFrame -> [col.MSYMBOL_UKEY, col.MISSING_DATA_PERCENTAGE, col.RETURN]
```

#### `get_futures_price(date_times, ukeys, futures_terms)`

Returns OHLC prices and open interest of the near-month, next-month and far-month futures contracts for each underlying. Contracts trading on a date are ranked by expiration date: the nearest-expiring is near-month, the next is next-month, the one after is far-month.

| Parameter | Type | Description |
|---|---|---|
| `date_times` | `List[DateTime]` | List of dates to query |
| `ukeys` | `List[int]` | Security keys of the underlying (e.g. a stock or index). A stock's ukey is mapped to its underlying automatically |
| `futures_terms` | `List[FuturesTerm]` | Terms to return (default: all three — `NEAR_MONTH`, `NEXT_MONTH`, `FAR_MONTH`) |

```python
df = md.get_futures_price(
    date_times=[sdate],
    ukeys=ukeys,
    futures_terms=[FuturesTerm.NEAR_MONTH, FuturesTerm.NEXT_MONTH, FuturesTerm.FAR_MONTH]
)
# returns pd.DataFrame -> [col.DATETIME, col.UNDERLYING_MSYMBOL_UKEY, col.UNDERLYING_MSYMBOL, col.FUTURES_TERM, col.MSYMBOL_UKEY, col.MSYMBOL, col.EXPIRATION_DATE, col.OPEN_INTEREST, col.HIGH_PRICE, col.LOW_PRICE, col.OPEN_PRICE, col.CLOSE_PRICE]
```

- One row per date, underlying and term. `col.FUTURES_TERM` holds `"near_month"`, `"next_month"` or `"far_month"`; `col.MSYMBOL_UKEY` / `col.MSYMBOL` identify the futures contract.
- Prices are unadjusted. `col.OPEN_INTEREST` is in shares, not lots.
- Underlyings with no futures on a date return no rows; underlyings with fewer than three contracts return fewer rows.

---

#### `get_futures_returns(date_times, ukeys, futures_terms)`

Returns daily returns of the near-month, next-month and far-month futures contracts for each underlying. Each return is for the same contract over the day (previous close to close), so there is no jump when the near-month contract rolls over at expiry.

| Parameter | Type | Description |
|---|---|---|
| `date_times` | `List[DateTime]` | List of dates to query |
| `ukeys` | `List[int]` | Security keys of the underlying (e.g. a stock or index). A stock's ukey is mapped to its underlying automatically |
| `futures_terms` | `List[FuturesTerm]` | Terms to return (default: all three — `NEAR_MONTH`, `NEXT_MONTH`, `FAR_MONTH`) |

```python
df = md.get_futures_returns(
    date_times=[sdate],
    ukeys=ukeys,
    futures_terms=[FuturesTerm.NEAR_MONTH]
)
# returns pd.DataFrame -> [col.DATETIME, col.UNDERLYING_MSYMBOL_UKEY, col.UNDERLYING_MSYMBOL, col.FUTURES_TERM, col.MSYMBOL_UKEY, col.MSYMBOL, col.EXPIRATION_DATE, col.OPEN_INTEREST, col.RETURN, col.RETURN_CTO, col.RETURN_OTC]
```

- `col.RETURN` is close-to-close, `col.RETURN_CTO` close-to-open, `col.RETURN_OTC` open-to-close — same as `get_daily_returns`.
- On a contract's first trading day there is no previous close, so its return is `0`.

---

#### `get_options_chain(as_on_date, ukeys, option_type, expiration_date)`

Returns the options chain for the given securities as on a single date.

| Parameter | Type | Description |
|---|---|---|
| `as_on_date` | `DateTime` | Reference date |
| `ukeys` | `List[int]` | List of security keys |
| `option_type` | `OptionType` | Filter by option type (optional) |
| `expiration_date` | `List[DateTime]` | Filter by expiration dates (optional). Pass a list, even for a single date |

```python
df = md.get_options_chain(
    as_on_date=sdate,
    ukeys=ukeys,
)
# returns pd.DataFrame
```

---

#### `get_options_returns(date_times, ukeys, option_type, expiration_date)`

Returns options contract returns for each of the given dates.

| Parameter | Type | Description |
|---|---|---|
| `date_times` | `List[DateTime]` | List of dates to query |
| `ukeys` | `List[int]` | List of security keys |
| `option_type` | `OptionType` | Filter by option type (optional) |
| `expiration_date` | `List[DateTime]` | Filter by expiration dates (optional). Pass a list, even for a single date |

```python
df = md.get_options_returns(
    date_times=[sdate],
    ukeys=ukeys,
)
# returns pd.DataFrame
```

---

#### `get_fno_ban_list(date_times)`

Returns all securities in the NSE F&O ban period on each date (source: NSE daily `fo_secban` file). Takes no `ukeys` — it returns every banned security.

| Parameter | Type | Description |
|---|---|---|
| `date_times` | `List[DateTime]` | List of dates to query |

```python
df = md.get_fno_ban_list(
    date_times=[sdate, edate]
)
# returns pd.DataFrame -> [col.DATETIME, col.UNDERLYING_MSYMBOL_UKEY, col.UNDERLYING_MSYMBOL, col.UNDERLYING_EXCHANGE_SYMBOL]
```

- One row per banned security per date. Dates with no securities in ban return no rows.
- To flag futures in ban, merge on `[col.DATETIME, col.UNDERLYING_MSYMBOL_UKEY]` with the output of `get_futures_price` / `get_futures_returns`.

---

#### `delivery_percentage(date_times, ukeys=None)`

Returns delivery percentage data: the share of traded quantity marked for delivery.

| Parameter | Type | Description |
|---|---|---|
| `date_times` | `List[DateTime]` | List of dates to query |
| `ukeys` | `List[int]` | List of security keys (optional) |

```python
df = md.delivery_percentage(
    date_times=[sdate],
    ukeys=ukeys
)
# returns pd.DataFrame
```

---

#### `block_deal(date_times, ukeys=None)`

Returns block deals: large trades executed in the exchange's separate block deal window.

| Parameter | Type | Description |
|---|---|---|
| `date_times` | `List[DateTime]` | List of dates to query |
| `ukeys` | `List[int]` | List of security keys (optional) |

```python
df = md.block_deal(
    date_times=[sdate],
    ukeys=ukeys
)
# returns pd.DataFrame
```

---

#### `bulk_deal(date_times, ukeys=None)`

Returns bulk deals: trades where a client's total quantity in a stock exceeds 0.5% of its listed equity shares.

| Parameter | Type | Description |
|---|---|---|
| `date_times` | `List[DateTime]` | List of dates to query |
| `ukeys` | `List[int]` | List of security keys (optional) |

```python
df = md.bulk_deal(
    date_times=[sdate],
    ukeys=ukeys
)
# returns pd.DataFrame
```

---

## CorporateActions

Fetch data on stock splits, bonuses, and dividends.

```python
from mtech import CorporateActions
from mtech import Universe
from mtech import DateTime
from mtech import Region
from mtech import columns as col
from mtech.enums import UniverseType

region = Region("IN")
sdate  = DateTime("20240101")
edate  = DateTime("20240630")

univ   = Universe(region).get_universe(univ_type=UniverseType.NIFTY500, date=sdate)
ukeys  = univ[col.MSYMBOL_UKEY].tolist()

ca = CorporateActions()
```

### Methods

#### `get_splits_bonuses_data(date_times, ukeys, filter_for_fin_types)`

| Parameter                | Type               | Description                                            |
| ------------------------ | ------------------ | ------------------------------------------------------ |
| `date_times`           | `List[DateTime]` | List of dates to query                                 |
| `ukeys`                | `List[int]`      | List of security keys                                  |
| `filter_for_fin_types` | `bool`           | Filter results by financial instrument type (optional) |

```python
df = ca.get_splits_bonuses_data(
    date_times=[sdate],
    ukeys=ukeys,
    filter_for_fin_types=True
)
# returns pd.DataFrame -> [col.DATETIME, col.MSYMBOL_UKEY, col.SPLIT_RATIO]
```

---

#### `get_cumulative_splits_bonuses_data(start_date, end_date, ukeys, filter_for_fin_types)`

| Parameter                | Type          | Description                                            |
| ------------------------ | ------------- | ------------------------------------------------------ |
| `start_date`           | `DateTime`  | Start of the date range                                |
| `end_date`             | `DateTime`  | End of the date range                                  |
| `ukeys`                | `List[int]` | List of security keys                                  |
| `filter_for_fin_types` | `bool`      | Filter results by financial instrument type (optional) |

```python
df = ca.get_cumulative_splits_bonuses_data(
    start_date=sdate,
    end_date=edate,
    ukeys=ukeys
)
# returns pd.DataFrame -> [col.MSYMBOL_UKEY, col.SPLIT_RATIO]
```

---

#### `get_dividends_data(date_times, date_col)`

| Parameter      | Type               | Description                                                                                          |
| -------------- | ------------------ | ---------------------------------------------------------------------------------------------------- |
| `date_times` | `List[DateTime]` | List of dates to query                                                                               |
| `date_col`   | `str`            | col.EX_DIVIDEND_DATE, col.DIVIDEND_RECORD_DATE, col.DIVIDEND_PAY_DATE, col.DIVIDEND_DECLARATION_DATE |

```python
df = ca.get_dividends_data(
    date_times=[sdate],
    date_col=col.DIVIDEND_DECLARATION_DATE
)
# returns pd.DataFrame -> [col.MSYMBOL_UKEY, col.DATETIME, col.DIVIDEND_TYPE, col.DIVIDEND_PER_SHARE]
```

---

## CorporateData

Access financial statement metrics and shareholding data.

```python
from mtech import CorporateData
from mtech import Universe
from mtech import DateTime
from mtech import Region
from mtech import columns as col
from mtech.enums import UniverseType
from mtech.enums import FinancialReportType
from mtech.enums import FinancialReportPeriod
from mtech.enums import FinancialReportMetric

region = Region("IN")
sdate  = DateTime("20240101")

univ   = Universe(region).get_universe(univ_type=UniverseType.NIFTY500, date=sdate)
ukeys  = univ[col.MSYMBOL_UKEY].tolist()

cd = CorporateData()
```

### Methods

#### `get_financial_statement_metric_as_on_date(as_on_date, report_type, report_period, report_metric, ukeys, lookback_periods, fallback_to_annual)`

Fetches the most recent available value of a financial metric as of a given date.

| Parameter              | Type                      | Description                                                                              |
| ---------------------- | ------------------------- | ---------------------------------------------------------------------------------------- |
| `as_on_date`         | `DateTime`              | Reference date                                                                           |
| `report_type`        | `FinancialReportType`   | e.g. `FinancialReportType.INCOME_STATEMENT`, `FinancialReportType.BALANCE_SHEET`     |
| `report_period`      | `FinancialReportPeriod` | e.g. `FinancialReportPeriod.QUARTERLY`, `FinancialReportPeriod.ANNUAL`               |
| `report_metric`      | `FinancialReportMetric` | e.g. `FinancialReportMetric.TOTAL_REVENUE`, `FinancialReportMetric.PROFIT_AFTER_TAX` |
| `ukeys`              | `List[int]`             | List of security keys                                                                    |
| `lookback_periods`   | `int`                   | How many periods to look back (default: `2`)                                           |
| `fallback_to_annual` | `bool`                  | Fall back to annual if quarterly unavailable (default: `False`)                        |

```python
df = cd.get_financial_statement_metric_as_on_date(
    as_on_date=sdate,
    report_type=FinancialReportType.INCOME_STATEMENT,
    report_period=FinancialReportPeriod.QUARTERLY,
    report_metric=FinancialReportMetric.TOTAL_REVENUE,
    ukeys=ukeys,
    lookback_periods=2,
    fallback_to_annual=True
)
# returns pd.DataFrame -> [col.MSYMBOL_UKEY, col.PERIOD, col.METRIC, col.VALUE, col.SOURCE]
```

---

#### `get_financial_statement_raw_metric_for_periods(as_on_date, report_type, report_period, report_metric, ukeys, periods)`

Fetches raw metric values for specific reporting periods.

| Parameter         | Type                      | Description                                                                              |
| ----------------- | ------------------------- | ---------------------------------------------------------------------------------------- |
| `as_on_date`    | `DateTime`              | Reference date                                                                           |
| `report_type`   | `FinancialReportType`   | e.g. `FinancialReportType.INCOME_STATEMENT`, `FinancialReportType.BALANCE_SHEET`     |
| `report_period` | `FinancialReportPeriod` | e.g. `FinancialReportPeriod.QUARTERLY`, `FinancialReportPeriod.ANNUAL`               |
| `report_metric` | `FinancialReportMetric` | e.g. `FinancialReportMetric.TOTAL_REVENUE`, `FinancialReportMetric.PROFIT_AFTER_TAX` |
| `ukeys`         | `List[int]`             | List of security keys                                                                    |
| `periods`       | `List[DateTime]`        | Specific reporting periods as DateTime objects                                           |

```python
df = cd.get_financial_statement_raw_metric_for_periods(
    as_on_date=sdate,
    report_type=FinancialReportType.INCOME_STATEMENT,
    report_period=FinancialReportPeriod.QUARTERLY,
    report_metric=FinancialReportMetric.REVENUE,
    ukeys=ukeys,
    periods=[DateTime("20231231"), DateTime("20221231")],
)
# returns pd.DataFrame -> [col.MSYMBOL_UKEY, col.PERIOD, col.METRIC, col.VALUE, col.SOURCE]
```

---

#### `get_share_holding_aggregate_data_as_on_date(as_on_date, ukeys, lookback_periods)`

| Parameter            | Type          | Description                                    |
| -------------------- | ------------- | ---------------------------------------------- |
| `as_on_date`       | `DateTime`  | Reference date                                 |
| `ukeys`            | `List[int]` | List of security keys                          |
| `lookback_periods` | `int`       | How many periods to look back (default: `2`) |

```python
df = cd.get_share_holding_aggregate_data_as_on_date(
    as_on_date=sdate,
    ukeys=ukeys,
    lookback_periods=2
)
# returns pd.DataFrame -> [col.MSYMBOL_UKEY, col.DATETIME, col.PERIOD, col.DATA_AVAILABILITY_DATE, col.PROMOTER_SHAREHOLDING_PCT, col.RETAIL_SHAREHOLDING_PCT, col.FII_SHAREHOLDING_PCT, col.MF_SHAREHOLDING_PCT, col.OTHER_DOMESTIC_SHAREHOLDING_PCT, col.OTHERS_SHAREHOLDING_PCT, col.DII_SHAREHOLDING_PCT]
```

---

#### `get_share_holding_aggregate_data_for_periods(as_on_date, ukeys, periods)`

| Parameter      | Type               | Description                                    |
| -------------- | ------------------ | ---------------------------------------------- |
| `as_on_date` | `DateTime`       | Reference date                                 |
| `ukeys`      | `List[int]`      | List of security keys                          |
| `periods`    | `List[DateTime]` | Specific reporting periods as DateTime objects |

```python
df = cd.get_share_holding_aggregate_data_for_periods(
    as_on_date=sdate,
    ukeys=ukeys,
    periods=[DateTime("20231231"), DateTime("20221231")],
)
# returns pd.DataFrame -> [col.DATETIME, col.PERIOD, col.DATA_AVAILABILITY_DATE, col.MSYMBOL_UKEY, col.PROMOTER_SHAREHOLDING_PCT, col.RETAIL_SHAREHOLDING_PCT, col.FII_SHAREHOLDING_PCT, col.MF_SHAREHOLDING_PCT, col.OTHER_DOMESTIC_SHAREHOLDING_PCT, col.OTHERS_SHAREHOLDING_PCT, col.DII_SHAREHOLDING_PCT]
```

---

## SecurityInfo

Look up securities, map identifiers, and retrieve metadata.

```python
from mtech import SecurityInfo
from mtech import Universe
from mtech import DateTime
from mtech import Region
from mtech import columns as col
from mtech.enums import UniverseType
from mtech.enums import FinancialType

region = Region("IN")
sdate  = DateTime("20240101")

univ   = Universe(region).get_universe(univ_type=UniverseType.NIFTY500, date=sdate)
ukeys  = univ[col.MSYMBOL_UKEY].tolist()

si = SecurityInfo()
```

### Methods

#### `get_sec_data(as_on_date, msymbols, ukeys, exchange_symbols)`

| Parameter            | Type          | Description              |
| -------------------- | ------------- | ------------------------ |
| `as_on_date`       | `DateTime`  | Reference date           |
| `msymbols`         | `List[str]` | List of master symbols   |
| `ukeys`            | `List[int]` | List of security keys    |
| `exchange_symbols` | `List[str]` | List of exchange symbols |

```python
df = si.get_sec_data(
    as_on_date=sdate,
    ukeys=ukeys,
)
# returns pd.DataFrame -> [col.EXCHANGE_SYMBOL, col.EXCHANGE_NAME, col.FINANCIAL_TYPE_NAME, col.MSYMBOL, col.MSYMBOL_UKEY, col.UNDERLYING_EXCHANGE_SYMBOL, col.UNDERLYING_MSYMBOL_UKEY, col.UNDERLYING_MSYMBOL, col.DATETIME_FORMATTED, col.EFFECTIVE_DATE, col.EXPIRATION_DATE]
```

---

#### `get_exchange_symbol_to_ukey_map(exchange_symbols)`

| Parameter            | Type             | Description                                                               |
| -------------------- | ---------------- | ------------------------------------------------------------------------- |
| `exchange_symbols` | `pd.DataFrame` | DataFrame with columns `[col.EXCHANGE_SYMBOL, col.FINANCIAL_TYPE_NAME]` |

```python
df = si.get_exchange_symbol_to_ukey_map(
    exchange_symbols=df_exchange_symbols
)
```

---

#### `get_isin_to_exchange_symbol_map(isins, exchange_names)`

| Parameter          | Type          | Description                         |
| ------------------ | ------------- | ----------------------------------- |
| `isins`          | `List[str]` | List of ISIN strings                |
| `exchange_names` | `List[str]` | Filter by exchange names (optional) |

```python
df = si.get_isin_to_exchange_symbol_map(
    isins=["INE002A01018"],
    exchange_names=["NSE"]
)
# Index(['datetime', 'exchange_name', 'exchange_symbol', 'isin', 'datetime_formatted'], dtype='object')
```

---

#### `get_ukey_to_isin_map(ukeys, exchange_names)`

| Parameter          | Type          | Description                         |
| ------------------ | ------------- | ----------------------------------- |
| `ukeys`          | `List[int]` | List of security keys               |
| `exchange_names` | `List[str]` | Filter by exchange names (optional) |

```python
df = si.get_ukey_to_isin_map(ukeys=ukeys)
# Index(['msymbol_ukey', 'exchange_name', 'isin'], dtype='object')
```

---

#### `get_all_issues_for_underlying(as_on_date, underlying_msymbols, underlying_ukeys, underlying_exchange_symbols, financial_types)`

| Parameter                       | Type                    | Description                                                                         |
| ------------------------------- | ----------------------- | ----------------------------------------------------------------------------------- |
| `as_on_date`                  | `DateTime`            | Reference date (optional)                                                           |
| `underlying_msymbols`         | `List[str]`           | Underlying master symbols (optional)                                                |
| `underlying_ukeys`            | `List[int]`           | Underlying security keys (optional)                                                 |
| `underlying_exchange_symbols` | `List[str]`           | Underlying exchange symbols (optional)                                              |
| `financial_types`             | `List[FinancialType]` | Filter by instrument type e.g. `[FinancialType.EQ, FinancialType.FUT]` (optional) |

```python
df = si.get_all_issues_for_underlying(
    as_on_date=sdate,
    underlying_ukeys=ukeys,
)
# Index(['exchange_symbol', 'exchange_name', 'financial_type_name', 'msymbol',
#        'msymbol_ukey', 'underlying_exchange_symbol', 'underlying_msymbol_ukey',
#        'underlying_msymbol', 'datetime_formatted', 'effective_date',
#        'expiration_date'], dtype='object')
```

---

#### `map_ukey_to_underlying_ukeys(data, as_on_date, financial_types)`

| Parameter           | Type                    | Description                          |
| ------------------- | ----------------------- | ------------------------------------ |
| `data`            | `pd.DataFrame`        | DataFrame containing ukeys to map    |
| `as_on_date`      | `DateTime`            | Reference date                       |
| `financial_types` | `List[FinancialType]` | Filter by instrument type (optional) |

```python
df = si.map_ukey_to_underlying_ukeys(
    data=univ,
    as_on_date=sdate,
    financial_types=[FinancialType.EQ]
)
```

---

#### `get_ipo_dates(ukeys)`

| Parameter | Type          | Description           |
| --------- | ------------- | --------------------- |
| `ukeys` | `List[int]` | List of security keys |

```python
df = si.get_ipo_dates(ukeys=ukeys)
# Index(['msymbol_ukey', 'ipo_date'], dtype='object')
```

---

#### `get_company_metadata(ukeys)`

| Parameter | Type          | Description           |
| --------- | ------------- | --------------------- |
| `ukeys` | `List[int]` | List of security keys |

```python
df = si.get_company_metadata(ukeys=ukeys)
# Index(['msymbol_ukey', 'company_name', 'gics_sector', 'gics_group',
#        'gics_industry', 'gics_sub_industry'], dtype='object')
```

---

#### `closest_match_to_underlying_ukeys(date, names, derivatives)`

| Parameter       | Type          | Description                                         |
| --------------- | ------------- | --------------------------------------------------- |
| `date`        | `DateTime`  | Reference date                                      |
| `names`       | `List[str]` | Company names to fuzzy-match                        |
| `derivatives` | `bool`      | Include derivative instruments (default: `False`) |

```python
df = si.closest_match_to_underlying_ukeys(
    date=sdate,
    names=["Reliance Industries", "Infosys"],
    derivatives=False
)
# Index(['company_name', 'underlying_msymbol_ukey'], dtype='object')
```

---

#### `get_active_futures_contracts_for_underlying(as_on_date, underlying_ukeys)`

| Parameter            | Type          | Description                      |
| -------------------- | ------------- | -------------------------------- |
| `as_on_date`       | `DateTime`  | Reference date                   |
| `underlying_ukeys` | `List[int]` | List of underlying security keys |

```python
df = si.get_active_futures_contracts_for_underlying(
    as_on_date=sdate,
    underlying_ukeys=ukeys
)
# Index(['datetime', 'exchange_symbol', 'exchange_name', 'msymbol',
#        'msymbol_ukey', 'underlying_exchange_symbol', 'underlying_msymbol',
#        'underlying_msymbol_ukey', 'effective_date', 'expiration_date',
#        'lot_size', 'datetime_formatted'], dtype='object')
```

---

#### `get_margin_pct(as_on_date, ukeys)`

| Parameter      | Type          | Description           |
| -------------- | ------------- | --------------------- |
| `as_on_date` | `DateTime`  | Reference date        |
| `ukeys`      | `List[int]` | List of security keys |

```python
df = si.get_margin_pct(
    as_on_date=sdate,
    ukeys=ukeys
)
# Index(['msymbol_ukey', 'financial_type_name', 'margin_pct'], dtype='object')
```

---

## Returns

Compute forward, daily, cumulative, category-level returns.

```python
from mtech import Returns
from mtech import DateTime
from mtech import Region
from mtech import Universe
from mtech import columns as col
from mtech import constants as cns
from mtech.enums import UniverseType
from mtech.enums import ReturnType
from mtech.enums import ForwardReturnHorizon
from mtech.enums import PortfolioWeights

returns = Returns(Region("IN"))
sdate = DateTime("20240101")
edate = DateTime("20240630")

univ = Universe(Region("IN")).get_universe(
    univ_type=UniverseType.NIFTY500,
    date=sdate,
)
ukeys = univ[col.MSYMBOL_UKEY].tolist()
```

### Constructor

```python
Returns(region: str, base_url: str = None)
```

| Parameter    | Type       | Description                                                 |
| ------------ | ---------- | ----------------------------------------------------------- |
| `region`   | `Region` | Region code used for business-date calendars, e.g. `"IN"` |
| `base_url` | `str`    | Optional API base URL override                              |

### Accepted Calculation Values

`ReturnType` supports `"TOTAL"` and `"RESIDUAL"`. A `risk_model` must be supplied for residual returns.

`horizon` supports ForwardReturnHorizon from enums:

```textA
ForwardReturnHorizon.FWD_1D,
ForwardReturnHorizon.FWD_1D_2D,
ForwardReturnHorizon.FWD_2D_3D,
ForwardReturnHorizon.FWD_3D_5D,
ForwardReturnHorizon.FWD_5D_21D,
ForwardReturnHorizon.FWD_21D_63D,
ForwardReturnHorizon.FWD_63D_126D,
ForwardReturnHorizon.FWD_126D_252D,
ForwardReturnHorizon.FWD_1D_21D,
ForwardReturnHorizon.FWD_1D_63D,
ForwardReturnHorizon.FWD_1D_126D,
ForwardReturnHorizon.FWD_1D_252D,
```

### Methods

#### `forward_total_returns(date_times, horizon, ukeys=None)`

Compounds daily total returns over the requested forward business-day horizon.

| Parameter      | Type                     | Description                                                                       |
| -------------- | ------------------------ | --------------------------------------------------------------------------------- |
| `date_times` | `List[DateTime]`       | Dates queried for forward return.                                                 |
| `horizon`    | `ForwardReturnHorizon` | One of the supported forward-horizon values above                                 |
| `ukeys`      | `List[int]`            | Optional security filter; `None` or an empty list means no explicit ukey filter |

```python
df = returns.forward_total_returns(
    date_times=[sdate],
    horizon=ForwardReturnHorizon.FWD_5D_21D,
    ukeys=ukeys,
)
# returns pd.DataFrame -> [col.DATETIME, col.HORIZON_START_DATE, col.HORIZON_END_DATE, col.MSYMBOL_UKEY, col.RETURN]

```

---

#### `forward_residual_returns(date_times, horizon, risk_model, ukeys=None)`

Compounds security-level residual returns from the risk model over the requested business days and horizon.

| Parameter      | Type                     | Description                                       |
| -------------- | ------------------------ | ------------------------------------------------- |
| `date_times` | `List[DateTime]`       | Dates queried for forward return.                 |
| `horizon`    | `ForwardReturnHorizon` | One of the supported forward-horizon values above |
| `risk_model` | `str`                  | Risk model , e.g. `"INEC1"`                     |
| `ukeys`      | `List[int]`            | Optional security filter                          |

```python
df = returns.forward_residual_returns(
    date_times=[sdate],
    horizon=ForwardReturnHorizon.FWD_5D_21D,
    risk_model="INEC1",
    ukeys=ukeys,
)
# returns pd.DataFrame -> [col.DATETIME, col.HORIZON_START_DATE, col.HORIZON_END_DATE, col.MSYMBOL_UKEY, col.RESIDUAL_RETURN]

```

---

#### `daily_returns(date_times, return_type, ukeys=None, filter_for_fin_types=None, risk_model=None)`

Returns daily total or residual returns.

| Parameter                | Type               | Description                                                 |
| ------------------------ | ------------------ | ----------------------------------------------------------- |
| `date_times`           | `List[DateTime]` | Dates to query                                              |
| `return_type`          | `ReturnType`     | `ReturnType.TOTAL or ReturnType.RESIDUAL`                 |
| `ukeys`                | `List[int]`      | Optional security filter                                    |
| `filter_for_fin_types` | `List[str]`      | Optional financial-type filter, e.g. `[cns.COMMON_STOCK]` |
| `risk_model`           | `str`            | Required when `return_type=ReturnType.RESIDUAL`           |

```python
df = returns.daily_returns(
    date_times=[sdate],
    return_type= ReturnType.TOTAL,
    ukeys=ukeys,
    filter_for_fin_types = None,
    risk_model="INEC1",
)
# returns pd.DataFrame -> [col.DATETIME, col.MSYMBOL_UKEY, col.RETURN]
```

---

#### `cumulative_returns(start_date, end_date, return_type, ukeys=None, filter_for_fin_types=None, risk_model=None)`

Compounds the available daily returns for each security across the business-date range using `prod(1 + return) - 1`.

| Parameter                | Type           | Description                                 |
| ------------------------ | -------------- | ------------------------------------------- |
| `start_date`           | `DateTime`   | Start of the date range                     |
| `end_date`             | `DateTime`   | End of the date range                       |
| `return_type`          | `ReturnType` | ``ReturnType.TOTAL or ReturnType.RESIDUAL`` |
| `ukeys`                | `List[int]`  | Optional security filter                    |
| `filter_for_fin_types` | `List[str]`  | Optional financial-type filter              |
| `risk_model`           | `str`        | Required when `return_type="residual"`    |

```python
df = returns.cumulative_returns(
    start_date=sdate,
    end_date=edate,
    return_type=ReturnType.TOTAL,
    ukeys=ukeys,
)
# returns pd.DataFrame -> [col.MSYMBOL_UKEY, col.RETURN]
```

---

#### `category_cumulative_returns(start_date, end_date, return_type, category_col, weight_type, ukeys=None, filter_for_fin_types=None, risk_model=None)`

Calculates daily weighted returns within a company-metadata category, compounds them over the date range, and maps each category result back to its securities.

| Parameter                | Type                 | Description                                                         |
| ------------------------ | -------------------- | ------------------------------------------------------------------- |
| `start_date`           | `DateTime`         | Start of the date range                                             |
| `end_date`             | `DateTime`         | End of the date range                                               |
| `return_type`          | `ReturnType`       | `ReturnType.TOTAL` or `ReturnType.RESIDUAL`                     |
| `category_col`         | `str`              | Company-metadata column used for grouping, e.g. `col.GICS_SECTOR` |
| `weight_type`          | `PortfolioWeights` | `PortfolioWeights.EQUAL` or `PortfolioWeights.MARKET_CAP`       |
| `ukeys`                | `List[int]`        | Optional security filter                                            |
| `filter_for_fin_types` | `List[str]`        | Optional financial-type filter                                      |
| `risk_model`           | `str`              | Required when `return_type="residual"`                            |

```python
df = returns.category_cumulative_returns(
    start_date=sdate,
    end_date=edate,
    return_type=ReturnType.TOTAL,
    category_col=col.GICS_SECTOR,
    weight_type=PortfolioWeights.MARKET_CAP,
    ukeys=ukeys,
)
# returns pd.DataFrame -> [col.MSYMBOL_UKEY, col.GICS_SECTOR, col.RETURN]
```

---

#### `returns_rsquared(date_times, return_type, ukeys=None, filter_for_fin_types=None, risk_model=None)`

| Parameter                | Type               | Description                                     |
| ------------------------ | ------------------ | ----------------------------------------------- |
| `date_times`           | `List[DateTime]` | Dates used to construct the return path         |
| `return_type`          | `ReturnType`     | `ReturnType.TOTAL` or `ReturnType.RESIDUAL` |
| `ukeys`                | `List[int]`      | Optional security filter                        |
| `filter_for_fin_types` | `List[str]`      | Optional financial-type filter                  |
| `risk_model`           | `str`            | Required when `return_type="residual"`        |

```python
df = returns.returns_rsquared(
    date_times=[sdate],
    return_type=ReturnType.TOTAL,
    ukeys=ukeys,
)
# returns pd.DataFrame -> [col.MSYMBOL_UKEY, col.RSQUARED]
```

---

## RiskDecomposition

Access risk-model data and calculate portfolio exposures, volatility, variance contributions, model P&L, event sensitivity, and equal-risk weights.

```python
from mtech import RiskDecomposition
from mtech import DateTime
from mtech import columns as col

risk = RiskDecomposition(model_name="INEC1")
date = DateTime("20240131")
univ = Universe(Region("IN")).get_universe(
    univ_type=UniverseType.NIFTY500,
    date=sdate,
)
ukeys = univ[col.MSYMBOL_UKEY].tolist()
```

The current implementation supports the `"INEC1"` model.

### Constructor

```python
RiskDecomposition(model_name: str, base_url: str = None)
```

| Parameter      | Type    | Description                            |
| -------------- | ------- | -------------------------------------- |
| `model_name` | `str` | Risk-model name, currently `"INEC1"` |
| `base_url`   | `str` | Optional API base URL override         |

Common date parameters use the following public types:

| Parameter       | Type               | Description                                                                         |
| --------------- | ------------------ | ----------------------------------------------------------------------------------- |
| `date_times`  | `List[DateTime]` | One or more business dates                                                          |
| `date`        | `DateTime`       | single business date                                                                |
| `wide_format` | `bool`           | Return matrix-like factor columns instead of long-form records (default: `False`) |

### Model Data Methods

All methods in this table return a `pd.DataFrame`.

| Method                                                 | Description                                                                            | Output                                                                                            |
| ------------------------------------------------------ | -------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| `get_universe(date_times)`                           | Get model securities and estimation-universe membership                                | `[col.DATETIME, col.MSYMBOL_UKEY, col.IN_ESTU]`                                                 |
| `get_factor_map()`                                   | Map each factor to its Market, Style, or Industry factor type                          | `[col.FACTOR_TYPE, col.FACTOR_NAME]`                                                            |
| `get_factor_loadings(date_times, wide_format=False)` | Get security factor loadings; pivot to one column per factor when `wide_format=True` | Long form: `[col.DATETIME, col.FACTOR_NAME, col.IN_ESTU, col.MSYMBOL_UKEY, col.FACTOR_LOADING]` |
| `get_factor_returns(date_times)`                     | Get daily factor returns and model-fit statistics                                      | `[col.DATETIME, col.FACTOR_NAME, col.FACTOR_RETURN, col.TSTAT, col.RSQUARED, col.ADJ_RSQUARED]` |
| `get_residual_returns(date_times)`                   | Get the security-level return unexplained by the model                                 | `[col.DATETIME, col.MSYMBOL_UKEY, col.RETURN, col.FACTOR_RETURN, col.RESIDUAL_RETURN]`          |
| `get_factor_vol(date_times)`                         | Get annualized factor volatility                                                       | `[col.DATETIME, col.FACTOR_NAME, col.FACTOR_VOL]`                                               |
| `get_factor_covariance(date_times)`                  | Get factor covariance in long or matrix-like wide form                                 | Long form: `[col.DATETIME, col.FACTOR_NAME_1, col.FACTOR_NAME_2, col.FACTOR_COVARIANCE]`        |
| `get_srisk(date_times)`                              | Get security-specific risk used as idiosyncratic volatility                            | `[col.DATETIME, col.MSYMBOL_UKEY, col.SRISK]`                                                   |
| `get_trisk(date_times)`                              | Get security-level total risk                                                          | `[col.DATETIME, col.MSYMBOL_UKEY, col.TRISK]`                                                   |
| `get_beta(date_times)`                               | Get security-level model beta                                                          | `[col.DATETIME, col.MSYMBOL_UKEY, col.BETA]`                                                    |

`wide_format=True` produces:

- factor loadings: `[col.DATETIME, col.MSYMBOL_UKEY, col.IN_ESTU, <one column per factor>]`
- factor covariance: `[col.DATETIME, col.FACTOR_NAME_1, <one column per factor>]`

```python
factor_map = risk.get_factor_map()
loadings = risk.get_factor_loadings(
    date_times=[date],
    wide_format=False,
)
covariance = risk.get_factor_covariance(
    date_times=[date],
    wide_format=True,
)
```

### Portfolio Input

Portfolio methods accept a DataFrame which has relevant columns. Each weight record requires `col.MSYMBOL_UKEY` and `col.WEIGHT`. Calls can be more optimized by using groupby_cols which allow unique portfolios to be analyzed at once. eg:- groupby_cols=[col.DATETIME,col.PORTFOLIO_TYPE]

| Parameter        | Type             | Description                                                                    |
| ---------------- | ---------------- | ------------------------------------------------------------------------------ |
| `date`         | `DateTime`     | Portfolio analysis date                                                        |
| `weights`      | `pd.DataFrame` | Security weight records                                                        |
| `groupby_cols` | `List[str]`    | Optional record fields used to calculate separate portfolios (default: `[]`) |
| `aggregate`    | `bool`         | Aggregate factor exposures to portfolio/group level (default: `True`)        |

### Portfolio Exposure and Volatility Methods

The output of each grouped calculation begins with the requested `groupby_cols`.

| Method                                                                             | Calculation                                                  | Output after `groupby_cols`                                                                      |
| ---------------------------------------------------------------------------------- | ------------------------------------------------------------ | -------------------------------------------------------------------------------------------------- |
| `get_portfolio_beta(date, weights, groupby_cols=[])`                             | Sum of `weight * beta`                                     | `[col.BETA]`                                                                                     |
| `get_portfolio_stock_level_beta(date, weights, groupby_cols=[])`                 | Per-security                                                 | `[col.MSYMBOL_UKEY, col.BETA_EXP]`                                                               |
| `get_portfolio_factor_exposures(date, weights, groupby_cols=[], aggregate=True)` | Weighted factor loadings,                                    | `[col.FACTOR_NAME, col.FACTOR_EXPOSURE]` when aggregated                                         |
| `get_portfolio_factor_vol(date, weights, groupby_cols=[])`                       | Factor volatility,                                           | `[col.FACTOR_VOL]`                                                                               |
| `get_portfolio_factor_group_vol(date, weights, groupby_cols=[])`                 | Separate Market, Style, and Industry factor-block volatility | `[col.MARKET_VOL, col.STYLE_VOL, col.INDUSTRY_VOL]`                                              |
| `get_portfolio_idio_vol(date, weights, groupby_cols=[])`                         | Idiosyncratic volatility,                                    | `[col.IDIO_VOL]`                                                                                 |
| `get_portfolio_total_vol(date, weights, groupby_cols=[])`                        | Factor, factor-group, idiosyncratic, and total volatility    | `[col.FACTOR_VOL, col.MARKET_VOL, col.STYLE_VOL, col.INDUSTRY_VOL, col.IDIO_VOL, col.TOTAL_VOL]` |

```python
portfolio_risk = risk.get_portfolio_total_vol(
    date=date,
    weights=weights,
    groupby_cols=[col.PORTFOLIO_TYPE],
)
# returns pd.DataFrame -> [col.PORTFOLIO_TYPE, col.FACTOR_VOL, col.MARKET_VOL,
#                          col.STYLE_VOL, col.INDUSTRY_VOL,
#                          col.IDIO_VOL, col.TOTAL_VOL]
```

### Variance Attribution and P&L Methods

| Method                                                                                         | Description                                                                       | Output after `groupby_cols`                                                                             |
| ---------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| `get_portfolio_marginal_idio_var_contribution(date, weights, groupby_cols=[])`               | Per-security idiosyncratic variance and its share of group idiosyncratic variance | `[col.MSYMBOL_UKEY, col.WEIGHT, col.MARGINAL_IDIO_VAR, col.MARGINAL_IDIO_VAR_CONTRIB]`                  |
| `get_portfolio_marginal_factor_var_contribution(date, weights, groupby_cols=[])`             | Per-factor marginal variance and its share of total factor variance               | `[col.FACTOR_NAME, col.MARGINAL_FACTOR_VAR, col.MARGINAL_FACTOR_VAR_CONTRIB]`                           |
| `get_portfolio_marginal_stock_level_factor_var_contribution(date, weights, groupby_cols=[])` | Per-security, per-factor marginal factor variance                                 | `[col.MSYMBOL_UKEY, col.FACTOR_NAME, col.MARGINAL_FACTOR_VAR]`                                          |
| `get_portfolio_marginal_total_var_contribution(date, weights, groupby_cols=[])`              | Per-security factor-group, idiosyncratic, and total variance attribution          | See the expanded schema below                                                                             |
| `get_portfolio_stock_level_risk_model_pnl(date, weights, groupby_cols=[])`                   | Same-date weighted residual and factor P&L, with factor P&L split by type         | `[col.MSYMBOL_UKEY, col.RESIDUAL_PNL, col.FACTOR_PNL, col.MARKET_PNL, col.STYLE_PNL, col.INDUSTRY_PNL]` |

`get_portfolio_marginal_total_var_contribution` returns:

```text
groupby_cols
+ [col.MSYMBOL_UKEY,
   col.MARGINAL_FACTOR_VAR,   col.MARGINAL_FACTOR_VAR_CONTRIB,
   col.MARGINAL_MARKET_VAR,   col.MARGINAL_MARKET_VAR_CONTRIB,
   col.MARGINAL_STYLE_VAR,    col.MARGINAL_STYLE_VAR_CONTRIB,
   col.MARGINAL_INDUSTRY_VAR, col.MARGINAL_INDUSTRY_VAR_CONTRIB,
   col.MARGINAL_IDIO_VAR,     col.MARGINAL_IDIO_VAR_CONTRIB,
   col.MARGINAL_TOTAL_VAR,    col.MARGINAL_TOTAL_VAR_CONTRIB]
```

```python
contributions = risk.get_portfolio_marginal_total_var_contribution(
    date=date,
    weights=weights,
    groupby_cols=groupby_cols,
)
```

### Equal-Risk Portfolio

#### `build_equal_risk_portfolio(date, ukeys, risk_type="total")`

Builds a long-only, fully invested portfolio whose securities have approximately equal total-risk contributions.

| Parameter     | Type          | Description                 |
| ------------- | ------------- | --------------------------- |
| `date`      | `DateTime`  | Portfolio construction date |
| `ukeys`     | `List[int]` | Candidate security keys     |
| `risk_type` | `str`       | Risk objective; `"total"` |

```python
equal_risk_weights = risk.build_equal_risk_portfolio(
    date=date,
    ukeys=ukeys,
    risk_type="total",
)
# returns pd.DataFrame -> [col.MSYMBOL_UKEY, col.WEIGHT]
```

---

## StatHelpers

apply common statistical tools to help with data analysis on your scores: median absolute deviation, winsorization by percentile or by MAD, standardization, Spearman and Pearson correlation, and growth-rate regression.

```python
import pandas as pd

from mtech import StatHelpers
from mtech import DateTime
from mtech import columns as col

stats = StatHelpers()
```

Input DataFrames are serialized as records and returned transformations are reconstructed as new DataFrames. The caller's local DataFrame is therefore not modified by these API methods.

### Constructor

```python
StatHelpers(base_url: str = None)
```

| Parameter    | Type    | Description                    |
| ------------ | ------- | ------------------------------ |
| `base_url` | `str` | Optional API base URL override |

### Methods

#### `median_absolute_deviation(data, col_to_winsorize, scale=1.4826)`

Returns the scaled median absolute deviation:

```text
scale * median(abs(x - median(x)))
```

| Parameter            | Type             | Description                             |
| -------------------- | ---------------- | --------------------------------------- |
| `data`             | `pd.DataFrame` | Input records                           |
| `col_to_winsorize` | `str`          | Numeric column used for the calculation |
| `scale`            | `float`        | MAD scale factor (default: `1.4826`)  |

```python
data = pd.DataFrame({"score": [1.0, 2.0, 3.0, 100.0]})

mad = StatHelpers().median_absolute_deviation(
    data=data,
    col_to_winsorize="score",
)
# returns float
```

If the unscaled MAD is zero, the method returns `0.0`.

MAD uses a direct median calculation; remove or fill missing target values first if NaNs should not propagate.

---

#### `winsorize_by_mad(data, col_to_winsorize, num_stdev=3.0, remove_zeros=True)`

Clips the target column to `median +/- num_stdev * scaled_MAD`.

| Parameter            | Type             | Description                                                          |
| -------------------- | ---------------- | -------------------------------------------------------------------- |
| `data`             | `pd.DataFrame` | Input records                                                        |
| `col_to_winsorize` | `str`          | Numeric column to clip                                               |
| `num_stdev`        | `float`        | Number of scaled MADs used for each bound (default: `3.0`)         |
| `remove_zeros`     | `bool`         | Exclude zeros when estimating the median and MAD (default: `True`) |

```python
winsorized = StatHelpers().winsorize_by_mad(
    data=data,
    col_to_winsorize="score",
    num_stdev=3.0,
    remove_zeros=True,
)
# returns pd.DataFrame with the same columns as data
```

`remove_zeros=True` affects bound estimation only; clipping is applied to every original row, including rows whose value is zero. If the bounds sample is empty or its MAD is zero, the values are returned unchanged.

---

#### `winsorize_by_percentile(data, col_to_winsorize, lower_quantile=0.01, upper_quantile=0.99, remove_zeros=True, bounds_filter_col=None)`

Clips the target column to lower and upper percentile bounds.

| Parameter | Type | Description |
|---|---|---|
| `data` | `pd.DataFrame` | Input records |
| `col_to_winsorize` | `str` | Numeric column to clip |
| `lower_quantile` | `float` | Lower bound quantile (default: `0.01`) |
| `upper_quantile` | `float` | Upper bound quantile (default: `0.99`) |
| `remove_zeros` | `bool` | Exclude zeros when estimating bounds (default: `True`) |
| `bounds_filter_col` | `str` | Optional boolean column; only `True` rows are used to estimate bounds |

```python
data = pd.DataFrame({
    "score": [0.0, 1.0, 2.0, 3.0, 100.0],
    "in_bounds_sample": [False, True, True, True, True],
})

winsorized = StatHelpers().winsorize_by_percentile(
    data=data,
    col_to_winsorize="score",
    lower_quantile=0.01,
    upper_quantile=0.99,
    bounds_filter_col="in_bounds_sample",
)
# returns pd.DataFrame with the same columns as data
```

The optional filter and `remove_zeros` restrict only the rows used to estimate bounds. The resulting bounds are applied to the full target column.

---

#### `standardize_scores(data, date, col_to_standardize, remove_zeros=True, market_cap_weighted_mean=False, estu_filter=False)`

Standardizes a score as `(value - mean) / sample_standard_deviation`.

| Parameter                    | Type             | Description                                                                                 |
| ---------------------------- | ---------------- | ------------------------------------------------------------------------------------------- |
| `data`                     | `pd.DataFrame` | Input records                                                                               |
| `date`                     | `str`          | Date used when market-cap data is required                                                  |
| `col_to_standardize`       | `str`          | Numeric column to standardize                                                               |
| `remove_zeros`             | `bool`         | Exclude zeros from moment estimation and leave zero positions unchanged (default: `True`) |
| `market_cap_weighted_mean` | `bool`         | Use a market-cap-weighted mean (default: `False`)                                         |
| `estu_filter`              | `bool`         | Estimate moments using only rows where `col.IN_ESTU` is `True` (default: `False`)     |

```python
scores = pd.DataFrame({
    # Obtain real ukeys from Universe as shown in Quick Start.
    col.MSYMBOL_UKEY: ukeys[:3],
    col.IN_ESTU: [True, True, False],
    "score": [1.2, 2.4, 0.0],
})

standardized = StatHelpers().standardize_scores(
    data=scores,
    date=DateTime("20240131"),
    col_to_standardize="score",
    remove_zeros=True,
    market_cap_weighted_mean=True,
    estu_filter=True,
)
# returns pd.DataFrame with "score" standardized
```

`estu_filter=True` requires `col.IN_ESTU`. `market_cap_weighted_mean=True` requires `col.MSYMBOL_UKEY` and uses a weighted mean but an unweighted sample standard deviation.

---

#### `spearman_rank_correlation(data, col_x, col_y)`

Computes Spearman rank correlation and its p-value, omitting missing pairs.

| Parameter | Type             | Description           |
| --------- | ---------------- | --------------------- |
| `data`  | `pd.DataFrame` | Input observations    |
| `col_x` | `str`          | First numeric column  |
| `col_y` | `str`          | Second numeric column |

```python
correlation_data = pd.DataFrame({
    "signal": [0.2, 0.8, 0.5, 0.1],
    "forward_return": [0.01, 0.04, 0.02, -0.01],
})

result = StatHelpers().spearman_rank_correlation(
    data=correlation_data,
    col_x="signal",
    col_y="forward_return",
)
# returns pd.DataFrame -> [col.CORRELATION, col.P_VALUE]
```

---

#### `pearson_rank_correlation(data, col_x, col_y)`

Computes the Pearson product-moment correlation coefficient.

| Parameter | Type             | Description           |
| --------- | ---------------- | --------------------- |
| `data`  | `pd.DataFrame` | Input observations    |
| `col_x` | `str`          | First numeric column  |
| `col_y` | `str`          | Second numeric column |

```python
correlation_data = pd.DataFrame({
    "signal": [0.2, 0.8, 0.5, 0.1],
    "forward_return": [0.01, 0.04, 0.02, -0.01],
})

result = StatHelpers().pearson_rank_correlation(
    data=correlation_data,
    col_x="signal",
    col_y="forward_return",
)
# returns pd.DataFrame -> [col.CORRELATION, col.P_VALUE]
```

---

#### `growth_rate_regression(data, lhs_col, rhs_col)`

Fits an equal-weight linear regression:

```text
lhs = intercept + beta * rhs + error
```

The method does not convert either input to a growth rate; callers must supply the intended transformed values.

| Parameter   | Type             | Description                 |
| ----------- | ---------------- | --------------------------- |
| `data`    | `pd.DataFrame` | Regression observations     |
| `lhs_col` | `str`          | Dependent-variable column   |
| `rhs_col` | `str`          | Independent-variable column |

```python
regression_data = pd.DataFrame({
    "earnings_growth": [0.08, 0.12, 0.18, 0.21],
    "revenue_growth": [0.05, 0.09, 0.13, 0.17],
})

result = StatHelpers().growth_rate_regression(
    data=regression_data,
    lhs_col="earnings_growth",
    rhs_col="revenue_growth",
)
# returns pd.DataFrame -> [col.BETA, col.LHS_AVERAGE]
```

---

## MFData

Access mutual fund scheme metadata, NAVs, returns, holdings, AUM, benchmarks, expenses, and trades through the MF data API.

```python
from mtech import MFData
from mtech import DateTime
from mtech.enums import MFPlanType, MFOptionType, MFDistributionType

mf = MFData()
date = DateTime("20240628")
```

### Scheme and Fund Discovery

| Method                                                                                                      | Parameters                                                                      | Returns          | Description                                      |
| ----------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ---------------- | ------------------------------------------------ |
| `get_scheme_master_data()`                                                                                | —                                                                              | `pd.DataFrame` | Retrieve scheme master data                      |
| `get_all_fund_schemes()`                                                                                  | —                                                                              | `pd.DataFrame` | Retrieve all fund-scheme combinations            |
| `get_all_funds(short_name=False)`                                                                         | `short_name: bool`                                                            | `List[str]`    | Get all fund names, optionally using short names |
| `get_all_categories()`                                                                                    | —                                                                              | `List[str]`    | Get all scheme categories                        |
| `get_all_schemes_for_fund(fund_name, curr_scheme_flag=True, short_fund_name=False)`                       | `fund_name: str`, `curr_scheme_flag: bool`, `short_fund_name: bool`       | `pd.DataFrame` | Get schemes belonging to a fund                  |
| `get_all_fund_schemes_for_scheme_category(scheme_category, curr_scheme_flag=True, short_fund_name=False)` | `scheme_category: str`, `curr_scheme_flag: bool`, `short_fund_name: bool` | `pd.DataFrame` | Get fund-scheme combinations for a category      |

### Scheme Metadata and Benchmarks

| Method                                                                                          | Parameters                                                                                                       | Returns          | Description                                  |
| ----------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- | ---------------- | -------------------------------------------- |
| `get_scheme_meta_data(fund_scheme_names=[], override_amfi_codes=[])`                          | `fund_scheme_names: List[Tuple[str, str]]`, `override_amfi_codes: List[int]`                                 | `pd.DataFrame` | Retrieve scheme metadata                     |
| `get_scheme_benchmark_details(fund_scheme_names, override_amfi_codes=[])`                     | `fund_scheme_names: List[Tuple[str, str]]`, `override_amfi_codes: List[int]`                                 | `pd.DataFrame` | Retrieve benchmark details for schemes       |
| `get_scheme_benchmark_constituents(date, fund_scheme_names, override_amfi_codes=[])`          | `date: DateTime`, `fund_scheme_names: List[Tuple[str, str]]`, `override_amfi_codes: List[int]`             | `pd.DataFrame` | Retrieve benchmark constituents as of a date |
| `get_scheme_benchmark_daily_returns(date_times, fund_scheme_names, override_amfi_codes=None)` | `date_times: List[DateTime]`, `fund_scheme_names: List[Tuple[str, str]]`, `override_amfi_codes: List[int]` | `pd.DataFrame` | Retrieve daily benchmark returns             |

`fund_scheme_names` is a list of `(fund_name, scheme_name)` tuples. `override_amfi_codes` can be used to query by AMFI scheme codes.

### NAV and Returns

The NAV and return methods accept scheme filters and plan/option/distribution filters. The defaults are direct plan, growth option, and not-applicable distribution type.

| Method                                                                                                                                                                                                                           | Parameters                                                                              | Returns          | Description                                                |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | ---------------- | ---------------------------------------------------------- |
| `get_nav(date_times, fund_scheme_names=[], plan_types=[MFPlanType.DIRECT], option_types=[MFOptionType.GROWTH], distribution_types=[MFDistributionType.NOT_APPLICABLE], override_amfi_codes=[])`                                | Dates, optional scheme tuples, plan/option/distribution types, optional AMFI codes      | `pd.DataFrame` | Retrieve NAV observations                                  |
| `get_daily_returns(date_times, fund_scheme_names=[], plan_types=[MFPlanType.DIRECT], option_types=[MFOptionType.GROWTH], distribution_types=[MFDistributionType.NOT_APPLICABLE], override_amfi_codes=[])`                      | Same filters as `get_nav`                                                             | `pd.DataFrame` | Retrieve daily scheme returns                              |
| `get_cumulative_daily_returns(start_date, end_date, fund_scheme_names=[], plan_types=[MFPlanType.DIRECT], option_types=[MFOptionType.GROWTH], distribution_types=[MFDistributionType.NOT_APPLICABLE], override_amfi_codes=[])` | `start_date: DateTime`, `end_date: DateTime`, plus scheme and plan filters          | `pd.DataFrame` | Retrieve cumulative daily scheme returns over a date range |
| `get_cumulative_daily_benchmark_returns(start_date, end_date, fund_scheme_names=[], override_amfi_codes=[])`                                                                                                                   | `start_date: DateTime`, `end_date: DateTime`, optional scheme tuples and AMFI codes | `pd.DataFrame` | Retrieve cumulative benchmark returns over a date range    |

```python
nav = mf.get_nav(
    date_times=[date],
    fund_scheme_names=[("Axis Asset Management", "Large Cap Fund")],
)
returns = mf.get_daily_returns(date_times=[date])
```

### Holdings, AUM, Expenses, and Trades

| Method                                                                                                                                                                      | Parameters                                                                                    | Returns          | Description                         |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | ---------------- | ----------------------------------- |
| `get_holdings(date_times, fund_scheme_names=[], override_amfi_codes=[], curr_scheme_flag=True, aggregate=False, use_original_company_names=False, short_fund_name=False)` | Dates, optional scheme tuples/AMFI codes, current-scheme flag, aggregation and naming options | `pd.DataFrame` | Retrieve scheme holdings            |
| `get_active_holdings(date_times, fund_scheme_names=[], override_amfi_codes=[], curr_scheme_flag=True, aggregate=False)`                                                   | Dates, optional scheme tuples/AMFI codes, current-scheme flag and aggregation option          | `pd.DataFrame` | Retrieve active holdings            |
| `get_fund_scheme_aum(date_times, fund_scheme_names=[], override_amfi_codes=[], curr_scheme_flag=True)`                                                                    | Dates, optional scheme tuples/AMFI codes and current-scheme flag                              | `pd.DataFrame` | Retrieve fund-scheme AUM            |
| `get_expense_ratio_data(date_times, fund_scheme_names=[], override_amfi_codes=[])`                                                                                        | Dates, optional scheme tuples and AMFI codes                                                  | `pd.DataFrame` | Retrieve expense-ratio data         |
| `get_trades(date_times, fund_scheme_names=[], override_amfi_codes=[], curr_scheme_flag=True, aggregate=False)`                                                            | Dates, optional scheme tuples/AMFI codes, current-scheme flag and aggregation option          | `pd.DataFrame` | Retrieve scheme trades              |
| `get_scheme_start_end_dates(fund_scheme_names=[], override_amfi_codes=[], curr_scheme_flag=True, short_fund_name=False)`                                                  | Optional scheme tuples/AMFI codes, current-scheme flag and short-name option                  | `pd.DataFrame` | Retrieve scheme start and end dates |

### Usage Notes

- `date_times` is a list of `DateTime` objects.
- `fund_scheme_names` is a list of `(fund_name, scheme_name)` tuples.
- `override_amfi_codes` is a list of integer AMFI scheme codes.
- Methods that accept `curr_scheme_flag` can filter to current schemes when it is `True`.
- Methods that accept `aggregate` provide an option to aggregate the returned holdings, active holdings, or trades.
- The methods return either a `pd.DataFrame` or, for fund/category name lists, a `List[str]`.

---

## UserData

Read datasets uploaded through the Alpha Machine (**Upload Dataset**). Datasets belong to an organisation — the domain of the username (`name@company.com` → `company.com`) — so you can read any dataset uploaded by anyone in your organisation, and only those. 

```python
from mtech import UserData
from mtech import DateTime
from mtech import Region

ud = UserData()               # defaults to Region("IN")
# ud = UserData(Region("IN"))
```

### Constructor

| Parameter    | Type       | Default         | Description             |
| ------------ | ---------- | --------------- | ----------------------- |
| `region`   | `Region` | `Region("IN")` | Region of the datasets  |
| `base_url` | `str`    | `None`         | Override the API URL    |

### Methods

| Method                                          | Parameters                                    | Returns          | Description                                    |
| ----------------------------------------------- | --------------------------------------------- | ---------------- | ---------------------------------------------- |
| `get_user_uploaded_data(dataset_name, date)`  | `dataset_name: str`, `date: DateTime`     | `pd.DataFrame` | Rows of the uploaded dataset dated `date`    |

```python
df = ud.get_user_uploaded_data("my_signals", DateTime("20240628"))
# returns pd.DataFrame with the dataset's columns; the date column is a YYYYMMDD string
```

### Usage Notes

- Returns only the rows for that one day; the result is empty if the dataset has no rows on `date`.
- While a new upload is In Progress, the dataset returns its data as of the last completed upload.

---

## Constants & Columns

Two pre-instantiated objects expose defined constants and standard column names as attributes.

```python
from mtech import constants as cns
from mtech import columns as col

print(cns.IST_TZ)  # "Asia/Kolkata"
print(col.UKEY)    # "ukey"
print(col.DATE)    # "date"
```

These are loaded automatically on import.

---

## Enums

Enum types are used as typed parameters across several classes. Import them from `mtech.enums`:

```python
from mtech.enums import VOLUME_TYPE
from mtech.enums import FinancialReportType
from mtech.enums import FinancialReportPeriod
from mtech.enums import FinancialReportMetric
from mtech.enums import FinancialType
from mtech.enums import UniverseType
from mtech.enums import FuturesTerm
from mtech.enums import OptionType
```

### `VOLUME_TYPE`

Used in `MarketData` volume methods.

| Value                                 | Description                                    |
| ------------------------------------- | ---------------------------------------------- |
| `VOLUME_TYPE.MULTI_EXCHANGE_VOLUME` | Combined volume across all exchanges (default) |
| `VOLUME_TYPE.EXCHANGE_VOLUME`       | Volume on the primary exchange only            |

---

### `FinancialReportType`

Used in `CorporateData` financial statement methods.

| Value                                    | Description             |
| ---------------------------------------- | ----------------------- |
| `FinancialReportType.INCOME_STATEMENT` | Profit & Loss statement |
| `FinancialReportType.BALANCE_SHEET`    | Balance sheet           |
| `FinancialReportType.CASH_FLOW`        | Cash flow statement     |

---

### `FinancialReportPeriod`

Used in `CorporateData` financial statement methods.

| Value                               | Description      |
| ----------------------------------- | ---------------- |
| `FinancialReportPeriod.QUARTERLY` | Quarterly report |
| `FinancialReportPeriod.ANNUAL`    | Annual report    |

---

### `FinancialReportMetric`

Used in `CorporateData` financial statement methods.

---

### `OptionType`

Used in `MarketData` options methods.

---

### `FinancialType`

Used in `SecurityInfo` methods to filter by instrument type.

| Value                 | Description           |
| --------------------- | --------------------- |
| `FinancialType.EQ`  | Equity / common stock |
| `FinancialType.FUT` | Futures contract      |
| `FinancialType.OPT` | Options contract      |

---

### `UniverseType`

Used in `Universe.get_universe()` and as the `ref_univ` argument of `UniverseBucketing` methods. `UniverseType.RM_STANDARD` is the risk-model standard universe used by the `UniverseBucketing` standard categories.

### 'ReturnType'

Used in 'Returns' methods to get total or residual returns.

| Value                   | Description      |
| ----------------------- | ---------------- |
| `ReturnType.TOTAL`    | Total Returns    |
| `ReturnType.RESIDUAL` | Residual Returns |
