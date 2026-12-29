# mtech Library

Python client for Method Tech's data and analytics: market data (prices, volumes, returns, futures, options, deals), corporate actions, company financials and shareholding, security reference data, universes and bucketing, return analytics, the INEC1 risk model, statistical helpers, mutual fund data, options analytics (implied volatility, greeks, volatility metrics), F&O exchange margins, and your organisation's uploaded datasets.

Every call is sent to the Method Tech API and comes back as a pandas DataFrame (or a plain Python value where noted), so nothing has to be computed or downloaded locally.

---

## Table of Contents

- [Installation](#installation)
- [Classes Overview](#classes-overview)
- [Quick Start](#quick-start)
- [Conventions](#conventions)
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
- [MFMetricLibrary](#mfmetriclibrary)
- [OptionsData](#optionsdata)
- [OptionsMargin](#optionsmargin)
- [UserData](#userdata)
- [AbstractFactor](#abstractfactor)
- [s3_helper](#s3_helper)
- [Constants &amp; Columns](#constants--columns)
- [Enums](#enums)

---

## Installation

The library is pre-installed in the code editor. Import the classes you need:

```python
from mtech import (
    DateTime, Region, DateUtils,
    Universe, UniverseBucketing,
    MarketData, CorporateActions, CorporateData, SecurityInfo,
    Returns, RiskDecomposition, StatHelpers,
    MFData, MFMetricLibrary, OptionsData, OptionsMargin, UserData,
)
from mtech.abstract_factor import AbstractFactor
from mtech import s3_helper as s3
from mtech import constants as cns
from mtech import columns as col
from mtech.enums import UniverseType, VOLUME_TYPE, FuturesTerm, OptionType, MarginBasis   # and any other enum you need
```

---

## Classes Overview

| Class                 | Purpose                                                                                              |
| --------------------- | ---------------------------------------------------------------------------------------------------- |
| `DateTime`          | Timezone-aware date / datetime used for every date argument                                          |
| `Region`            | Exchanges, countries and timezone of a market (`"IN"`)                                               |
| `DateUtils`         | Business days, exchange calendar, and week / month / quarter / year boundaries                       |
| `Universe`          | Index and risk-model universes (NIFTY 50, NIFTY 500, F&O, estimation universe, ...)                  |
| `UniverseBucketing` | Bucket securities by market cap, liquidity, risk, sector, earnings and IPO windows, instrument type  |
| `MarketData`        | Prices, volumes, ADTV, market cap, returns, futures, options, F&O ban list, delivery %, block / bulk deals |
| `CorporateActions`  | Splits, bonuses and dividends                                                                        |
| `CorporateData`     | Financial statement metrics, shareholding pattern and earnings (results) dates                       |
| `SecurityInfo`      | Security master lookups: symbols, ISINs, ukeys, derivatives of an underlying, company metadata       |
| `Returns`           | Daily, cumulative, forward, category and residual returns                                            |
| `RiskDecomposition` | INEC1 risk model data and portfolio risk: exposures, volatility, variance attribution, P&L, event sensitivity |
| `StatHelpers`       | Winsorization, standardization, correlation and regression helpers                                  |
| `MFData`            | Mutual fund schemes, NAVs, returns, benchmarks, holdings, AUM, expense ratios and trades              |
| `MFMetricLibrary`   | Mutual fund metrics: performance, risk, attribution, flows, holdings, manager skill and behaviour     |
| `OptionsData`       | NSE options analytics: implied volatility, greeks, forwards, chains, smiles, volatility metrics, IV rank, portfolio greeks |
| `OptionsMargin`     | NSE F&O exchange margins (SPAN + exposure) for portfolios of futures and options                     |
| `UserData`          | Datasets uploaded by your organisation in the Alpha Machine                                          |
| `AbstractFactor`    | Base class to compute, backfill and publish your own factor                                          |
| `s3_helper`         | List, read, save and delete files in the code editor's S3 folders                                    |
| `constants`         | Named constants (e.g. `cns.COMMON_STOCK`)                                                            |
| `columns`           | Standard column names (e.g. `col.MSYMBOL_UKEY`)                                                      |

---

## Quick Start

Most security-level methods take `ukeys`: integer keys that identify securities. The standard way to get them is from a universe on a date.

```python
from mtech import Universe, MarketData, DateTime, Region
from mtech import columns as col
from mtech.enums import UniverseType

sdate  = DateTime("20240628")
region = Region("IN")

# 1. The NIFTY 50 constituents on the date, as ukeys
ukeys = Universe(region).get_ukeys(univ_type=UniverseType.NIFTY, date=sdate)

# 2. Use them anywhere a ukey list is accepted
prices = MarketData().get_adjusted_price(date_times=[sdate], ukeys=ukeys)
```

To find the ukey of a particular stock, look it up by its NSE symbol:

```python
from mtech import SecurityInfo
from mtech import constants as cns

sec = SecurityInfo().get_sec_data(as_on_date=sdate, exchange_symbols=["RELIANCE", "INFY"])
sec = sec[sec[col.FINANCIAL_TYPE_NAME] == cns.COMMON_STOCK]
reliance = int(sec.loc[sec[col.EXCHANGE_SYMBOL] == "RELIANCE", col.MSYMBOL_UKEY].iloc[0])   # 1162500
```

---

## Conventions

These hold across the whole library.

- **Dates in.** Every date argument is a `DateTime` (e.g. `DateTime("20240628")`); lists of dates are `List[DateTime]`. Data starts on `cns.GLOBAL_DATA_START_DATE` (`"20100104"`); an earlier date raises a `ValueError`. The exceptions are `OptionsMargin`, which works from 1 Jan 2008 (NSE's SPAN file archive), and `OptionsData`, which starts on 1 Jan 2012.
- **Dates out.** Date columns come back as `YYYYMMDD` strings (e.g. `"20240628"`). Use `DateTime(value)` to turn one back into a `DateTime`.
- **ukeys out.** `msymbol_ukey` columns (and the list from `Universe.get_ukeys`) can come back as floats (`47253.0`). They are accepted as input as they are; cast with `.astype(int)` / `int(x)` if you need integers, e.g. to merge with another table.
- **Enums out.** Enum values in results are strings such as `"MFPlanType.DIRECT"` or `"DividendType.ANNUAL"`.
- **Column names.** Results use the plain names shown in this guide (`"msymbol_ukey"`, `"close_price"`, ...). Each also exists as a constant in `columns` (`col.MSYMBOL_UKEY == "msymbol_ukey"`), so `df[col.CLOSE_PRICE]` and `df["close_price"]` are the same.
- **DataFrame inputs** (positions, weights, scores) are sent as records; your DataFrame is not modified.
- **Errors.** An invalid input (a date before the data starts, a column missing, a contract or symbol that does not exist on the date, ...) raises a `ValueError` with the reason; an error while computing raises a `RuntimeError` whose message starts `API Error (...)` and names the error type and message.
- **Missing values.** Missing values come back as `None` / `NaN` - e.g. `option_type` and `strike_price` of a future - not as the strings `"None"` / `"nan"`.
- **Region.** The data is for India (`Region("IN")`), which is the default wherever a region is accepted.

---

## DateTime

A timezone-aware date or datetime. All dates in the library are `DateTime`s; the default timezone is `Asia/Kolkata`.

```python
from mtech import DateTime

sdate = DateTime("20240628")              # a date
t     = DateTime("20240628 09:15:00")     # a date and time
d     = DateTime("2024-06-28")            # other common formats are read too
```

### Constructor

```python
DateTime(input: str, input_tz: str = "Asia/Kolkata", store_tz: str = "Asia/Kolkata")
```

| Parameter    | Type    | Description                                                         |
| ------------ | ------- | ------------------------------------------------------------------- |
| `input`    | `str` | Date or datetime string, e.g. `"20240628"`, `"20240628 09:15:00"` |
| `input_tz` | `str` | Timezone the input is in (default: `"Asia/Kolkata"`)              |
| `store_tz` | `str` | Timezone the value is held in (default: `"Asia/Kolkata"`)         |

### Class Methods

#### `DateTime.from_epoch_days(epoch_days)`

The date `epoch_days` days after 1970-01-01.

```python
DateTime.from_epoch_days(19902)    # 20240628
```

#### `DateTime.list_to_datetime(inputs, input_tz="Asia/Kolkata", store_tz="Asia/Kolkata")`

Builds many `DateTime`s in one call (faster than one `DateTime(...)` per string).

```python
dates = DateTime.list_to_datetime(["20240628", "20240701"])    # [20240628, 20240701]
```

### Properties

| Property   | Type    | Example (`DateTime("20240628")`) |
| ---------- | ------- | ---------------------------------- |
| `year`   | `int` | `2024`                           |
| `month`  | `int` | `6`                              |
| `day`    | `int` | `28`                             |
| `hour`   | `int` | `0`                              |
| `minute` | `int` | `0`                              |
| `second` | `int` | `0`                              |
| `native` | any     | the native datetime value          |

### Methods

| Method                                    | Returns               | Description                                                     |
| ----------------------------------------- | --------------------- | --------------------------------------------------------------- |
| `str_format(fmt, tz="Asia/Kolkata")`    | `str`               | Formatted string, e.g. `str_format("%Y-%m-%d")` → `"2024-06-28"` |
| `to_epoch()`                            | `int`               | Unix timestamp in seconds                                       |
| `to_epoch_days()`                       | `int`               | Days since 1970-01-01 (`19902` for 20240628)                  |
| `datetime(tz="Asia/Kolkata")`           | `datetime.datetime` | Native Python datetime in `tz`                                |
| `input_tz()` / `store_tz()`           | `str`               | The input / storage timezone                                    |

### Operators

`DateTime` supports `==`, `<`, `<=`, `hash()` (so it can be a dict key or in a set) and `str()`.

```python
sdate = DateTime("20240628")
edate = DateTime("20240731")

sdate < edate                    # True
str(sdate)                       # "20240628"
str(DateTime("20240628 09:15:00"))  # "20240628 09:15:00"
sdate.str_format("%d-%b-%Y")     # "28-Jun-2024"
```

---

## Region

Exchanges, countries and timezone of a market.

```python
from mtech import Region

region = Region("IN")
```

| Property                   | Type     | Value for `Region("IN")`                          |
| -------------------------- | -------- | --------------------------------------------------- |
| `name`                   | `str`  | `"IN"`                                            |
| `countries`              | `list` | `["India"]`                                       |
| `exchanges`              | `list` | `["NSE", "NSE_IDX", "NFO", "BSE", "BSE_IDX"]`     |
| `common_stock_exchanges` | `list` | `["NSE", "BSE"]`                                  |
| `primary_exchange`       | `str`  | `"NSE"`                                           |
| `timezone`               | `str`  | `"Asia/Kolkata"`                                  |

---

## DateUtils

Business-day arithmetic, the exchange calendar, and period boundaries. A business day is a day on which the region's exchanges trade.

```python
from mtech import DateUtils, DateTime, Region

du     = DateUtils()
region = Region("IN")
sdate  = DateTime("20240628")    # a Friday
```

Every method takes `region` (default `"IN"`); it is shown explicitly below.

### Business days

| Method                                              | Returns            | Description                                                                         |
| --------------------------------------------------- | ------------------ | ----------------------------------------------------------------------------------- |
| `now(region, fmt=None)`                           | `DateTime` / `str` | Current date and time in the region; a formatted string if `fmt` is given          |
| `is_busdate(date, region)`                        | `bool`           | Whether `date` is a business day                                                    |
| `get_busdate(date, region, next=True)`            | `DateTime`       | `date` if it is a business day, else the next one (`next=False`: the previous one) |
| `shift_busdate(date, region, n=0)`                | `DateTime`       | `date` moved by `n` business days (negative = back)                                |
| `get_busdate_range(start_date, end_date, region)` | `List[DateTime]` | All business days from `start_date` to `end_date`, inclusive                     |
| `get_all_busdates(region)`                        | `List[DateTime]` | Every business day in the calendar (from 1980)                                      |
| `exchange_calendar(region, force_query=False)`    | `pd.DataFrame`   | One row per calendar day: `datetime`, `is_holiday`, `holiday_type`, `holiday_name` |

```python
du.now(region)                                                 # 20261208 03:17:06
du.now(region, fmt="%Y%m%d")                                   # "20261208"
du.is_busdate(DateTime("20240629"), region)                    # False (a Saturday)
du.get_busdate(DateTime("20240629"), region, next=True)        # 20240701
du.get_busdate(DateTime("20240629"), region, next=False)       # 20240628
du.shift_busdate(sdate, region, n=-5)                          # 20240621
du.get_busdate_range(sdate, DateTime("20240705"), region)      # [20240628, 20240701, ..., 20240705]

cal = du.exchange_calendar(region)
holidays = cal[cal["is_holiday"]]
```

### Period boundaries

Each returns a `(start, end)` tuple of `DateTime`s for the period containing `date`; `n` moves to another period (`0` = current, `-1` = previous, `1` = next).

| Method                                            | Period                           | `date=20240628, n=0`        |
| ------------------------------------------------- | -------------------------------- | ----------------------------- |
| `get_week_start_end(date, region, n=0)`         | Week (business days)             | `(20240624, 20240628)`      |
| `get_month_start_end(date, region, n=0)`        | Month (first and last business day) | `(20240603, 20240628)`   |
| `get_quarter_start_end(date, region, n=0)`      | Calendar quarter                 | `(20240401, 20240630)`      |
| `get_semi_annual_start_end(date, region, n=0)`  | Half year (Jan–Jun, Jul–Dec)    | `(20240101, 20240630)`      |
| `get_financial_year_start_end(date, region, n=0)` | Indian financial year (Apr–Mar) | `(20240401, 20250331)`   |
| `get_calendar_year_start_end(date, region, n=0)` | Calendar year                   | `(20240101, 20241231)`      |

Weeks and months run between business days; quarters, half years and years between calendar dates.

```python
start, end = du.get_quarter_start_end(sdate, region, n=-1)            # (20240101, 20240331)
start, end = du.get_financial_year_start_end(sdate, region, n=-1)     # (20230401, 20240331)
```

Each has a `get_all_*` variant, `get_all_<period>_start_end(start_date, end_date, region)`, that returns the list of `(start, end)` tuples of every period overlapping the range:

```python
du.get_all_quarter_start_end(DateTime("20240101"), DateTime("20241231"), region)
# [(20240101, 20240331), (20240401, 20240630), (20240701, 20240930), (20241001, 20241231)]

du.get_all_financial_year_start_end(DateTime("20220101"), DateTime("20241231"), region)
# [(20210401, 20220331), (20220401, 20230331), (20230401, 20240331), (20240401, 20250331)]
```

Available: `get_all_week_start_end`, `get_all_month_start_end`, `get_all_quarter_start_end`, `get_all_semi_annual_start_end`, `get_all_financial_year_start_end`, `get_all_calendar_year_start_end`.

### Other utilities

| Method                                                     | Returns            | Description                                                              |
| ---------------------------------------------------------- | ------------------ | ------------------------------------------------------------------------ |
| `epoch_to_datetime(epoch, tz="Asia/Kolkata")`            | `DateTime`       | A Unix timestamp **in milliseconds** as a `DateTime`                   |
| `get_last_thurs_of_month(date, region)`                  | `DateTime`       | Last Thursday of `date`'s month (the old monthly F&O expiry day)       |
| `add_mins(date, mins)`                                   | `DateTime`       | `date` plus `mins` minutes                                             |
| `get_intervals(start_date, end_date, region, step_mins=1)` | `List[DateTime]` | Timestamps from `start_date` to `end_date` every `step_mins` minutes; times that fall on a non-business date move to the next business date (same time of day). Market hours are not applied |
| `get_quarter_index(date, region)`                        | `int`            | Financial-year quarter of `date`: 1 = Apr–Jun, 2 = Jul–Sep, 3 = Oct–Dec, 4 = Jan–Mar |
| `get_dt_obj_with_filler(date_str, default_date)`         | `DateTime`       | `DateTime(date_str)`, or `DateTime(default_date)` if `date_str` is empty |

```python
du.epoch_to_datetime(1719532800000)                              # 20240628 05:30:00 (milliseconds)
du.get_last_thurs_of_month(sdate, region)                        # 20240627
du.add_mins(DateTime("20240628 09:15:00"), 30)                   # 20240628 09:45:00
du.get_dt_obj_with_filler("", "20240101")                        # 20240101
du.get_quarter_index(sdate)                                      # 1 (Apr-Jun)
du.get_quarter_index(DateTime("20250115"))                       # 4 (Jan-Mar)
du.get_intervals(DateTime("20240628 09:15:00"), DateTime("20240628 10:15:00"), step_mins=15)
# [20240628 09:15:00, 20240628 09:30:00, 20240628 09:45:00, 20240628 10:00:00, 20240628 10:15:00]
du.get_intervals(DateTime("20240628 23:00:00"), DateTime("20240701 01:00:00"), step_mins=30)
# [20240628 23:00:00, 20240628 23:30:00, 20240701 00:00:00, 20240701 00:30:00, 20240701 01:00:00]   (the weekend is skipped)
```

---

## Universe

Sets of securities on a date: index constituents and the risk model's universes.

```python
from mtech import Universe, DateTime, Region
from mtech.enums import UniverseType

U     = Universe(Region("IN"))
sdate = DateTime("20240628")
```

### Constructor

```python
Universe(region: Region = Region("IN"))
```

### Methods

#### `get_universe(univ_type, date)`

The members of a universe on `date`.

| Parameter     | Type             | Description                                                                         |
| ------------- | ---------------- | ----------------------------------------------------------------------------------- |
| `univ_type` | `UniverseType` | Which universe, e.g. `UniverseType.NIFTY` (NIFTY 50), `UniverseType.NIFTY500` - see [UniverseType](#universetype) |
| `date`      | `DateTime`     | Reference date                                                                      |

```python
univ = U.get_universe(univ_type=UniverseType.NIFTY, date=sdate)
# returns pd.DataFrame -> ["datetime", "msymbol_ukey"]   (50 rows)
```

The `datetime` column is the date of the constituent list used - for index universes the previous business day (`20240627` here), so there is no look-ahead.

---

#### `get_ukeys(univ_type, date)`

The same members as a plain list of ukeys - the usual input to other methods.

```python
ukeys = U.get_ukeys(univ_type=UniverseType.NIFTY500, date=sdate)
# returns List -> [47253.0, 78194.0, ...]
```

---

#### `full_universe(date)` / `coverage_universe(date)` / `estimation_universe(date)`

The risk model's universes on `date`:

| Method                      | Contents                                                                    | Size on 20240628 |
| --------------------------- | --------------------------------------------------------------------------- | ---------------- |
| `full_universe(date)`       | Every listed common stock the platform tracks                                | ~6,500           |
| `coverage_universe(date)`   | Stocks the INEC1 risk model covers (has factor loadings and risk for)       | ~4,300           |
| `estimation_universe(date)` | Liquid, investable stocks the risk model is estimated on (ESTU)              | ~1,400           |

```python
df = U.coverage_universe(sdate)
# returns pd.DataFrame -> ["datetime", "msymbol_ukey"]
```

---

#### `get_universe_map()`

A dict from each `UniverseType` value to its display name.

```python
U.get_universe_map()
# {"nifty": "NIFTY", "nifty500": "NIFTY 500", "niftyjr": "NIFTY NEXT 50", "fno": "FNO",
#  "estimation": "Risk Model Estimation Universe", ...}
```

---
## UniverseBucketing

Assign each security to a bucket: market cap, liquidity (ADTV), risk, GICS sector or industry, earnings window, IPO window, or instrument type. Use it to break down returns, exposures or portfolio holdings by group.

```python
from mtech import UniverseBucketing, Universe, DateTime, Region
from mtech import columns as col
from mtech import constants as cns
from mtech.enums import UniverseType

region = Region("IN")
sdate  = DateTime("20240628")
ukeys  = Universe(region).get_ukeys(univ_type=UniverseType.NIFTY, date=sdate)

ub = UniverseBucketing(region)
```

### Constructor

```python
UniverseBucketing(region: Region = Region("IN"))
```

### How bucketing works

- **One row per input ukey.** Every method returns a row for each ukey in `univ`. A security that cannot be bucketed (no data on the date) gets `"Unknown"` (`cns.UNKNOWN`).
- **No look-ahead.** ADTV, market cap and earnings dates are taken from the business day **before** `date`. Risk uses `date`.
- **Quantile buckets run from small to large.** Where `num_buckets` applies, buckets are `1` … `num_buckets`, and `1` holds the **lowest** values (smallest market cap, least liquid, lowest risk).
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

| Parameter                    | Type             | Description                                                |
| ---------------------------- | ---------------- | ---------------------------------------------------------- |
| `date`                     | `DateTime`     | Reference date                                             |
| `univ`                     | `List[int]`    | Security keys to bucket                                    |
| `num_buckets`              | `int`          | Number of quantile buckets (default: `5`)                |
| `ref_univ`                 | `UniverseType` | Universe used to set quantile cut-offs (optional)          |
| `use_standardized_buckets` | `bool`         | Use Large / Mid / Small Cap classes (default: `False`)   |
| `in_crores`                | `bool`         | Use fixed market-cap bands in ₹ crores (default: `False`) |

```python
df = ub.by_market_cap(date=sdate, univ=ukeys, use_standardized_buckets=True)
# returns pd.DataFrame -> ["msymbol_ukey", "market_cap"]   ("market_cap" holds the bucket)
#    msymbol_ukey market_cap
# 0         47253  Large Cap
# 1         78194    Mid Cap
```

---

#### `by_adtv(date, univ, num_buckets=5, ref_univ=None, lookback_period=63)`

Buckets securities into quantiles of Average Daily Trading Volume (by value, across exchanges) over `lookback_period` trading days.

| Parameter           | Type             | Description                                       |
| ------------------- | ---------------- | ------------------------------------------------- |
| `date`            | `DateTime`     | Reference date                                    |
| `univ`            | `List[int]`    | Security keys to bucket                           |
| `num_buckets`     | `int`          | Number of quantile buckets (default: `5`)       |
| `ref_univ`        | `UniverseType` | Universe used to set quantile cut-offs (optional) |
| `lookback_period` | `int`          | ADTV lookback in trading days (default: `63`)   |

```python
df = ub.by_adtv(date=sdate, univ=ukeys, num_buckets=5, ref_univ=UniverseType.NIFTY500)
# returns pd.DataFrame -> ["underlying_msymbol_ukey", "adtv", "msymbol_ukey"]   ("adtv" holds the bucket, 1 = least liquid)
```

---

#### `by_risk(date, univ, risk_model="INEC1", risk_type=col.TRISK, num_buckets=5, ref_univ=None)`

Buckets securities into quantiles of risk-model volatility.

| Parameter       | Type             | Description                                                                         |
| --------------- | ---------------- | ----------------------------------------------------------------------------------- |
| `date`        | `DateTime`     | Reference date                                                                      |
| `univ`        | `List[int]`    | Security keys to bucket                                                             |
| `risk_model`  | `str`          | Risk model name (default: `"INEC1"`)                                              |
| `risk_type`   | `str`          | `col.TRISK` (total risk, default) or `col.SRISK` (specific / idiosyncratic risk). Anything else raises a `ValueError` |
| `num_buckets` | `int`          | Number of quantile buckets (default: `5`)                                         |
| `ref_univ`    | `UniverseType` | Universe used to set quantile cut-offs (optional)                                   |

```python
df = ub.by_risk(date=sdate, univ=ukeys, risk_type=col.SRISK, num_buckets=3)
# returns pd.DataFrame -> ["msymbol_ukey", "srisk"]   ("srisk" holds the bucket, 1 = lowest risk)
```

---

#### `by_industry_level(date, univ, category=col.GICS_SECTOR)`

The GICS classification of each security.

| Parameter    | Type          | Description                                                                                      |
| ------------ | ------------- | ------------------------------------------------------------------------------------------------ |
| `date`     | `DateTime`  | Reference date                                                                                   |
| `univ`     | `List[int]` | Security keys                                                                                    |
| `category` | `str`       | `col.GICS_SECTOR` (default), `col.GICS_GROUP`, `col.GICS_INDUSTRY` or `col.GICS_SUB_INDUSTRY` |

```python
df = ub.by_industry_level(date=sdate, univ=ukeys, category=col.GICS_INDUSTRY)
# returns pd.DataFrame -> ["msymbol_ukey", "gics_industry"]
#    msymbol_ukey                     gics_industry
# 0         47253  Trading Companies & Distributors
# 1         78194  Health Care Providers & Services
```

---

#### `by_earnings_window(date, univ, window_start_days=-5, window_end_days=5)`

Flags securities whose nearest earnings release (previous or upcoming quarter) is within `[window_start_days, window_end_days]` business days of `date`. Negative values are days before the release, positive values days after.

The release date is the first trading day the market can trade on the results: the business day after the company's results filing on NSE or BSE. It is point in time, as known on the business day before `date`: a past quarter uses its actual filing, an upcoming one the board-meeting date the company has notified to the exchanges, otherwise an estimate from its past filing pattern. A stock with no date known that way is not flagged.

| Parameter             | Type          | Description                           |
| --------------------- | ------------- | ------------------------------------- |
| `date`              | `DateTime`  | Reference date                        |
| `univ`              | `List[int]` | Security keys to check                |
| `window_start_days` | `int`       | Start of the window (default: `-5`) |
| `window_end_days`   | `int`       | End of the window (default: `5`)    |

```python
df = ub.by_earnings_window(date=DateTime("20240722"), univ=ukeys, window_start_days=-5, window_end_days=5)
# returns pd.DataFrame -> ["msymbol_ukey", "earnings"]   (bool: True = inside the window)
```

---

#### `by_ipo_window(date, univ, holding_period_days=21)`

Flags securities that listed within the last `holding_period_days` business days, up to and including `date`.

| Parameter               | Type          | Description                                      |
| ----------------------- | ------------- | ------------------------------------------------ |
| `date`                | `DateTime`  | Reference date                                   |
| `univ`                | `List[int]` | Security keys to check                           |
| `holding_period_days` | `int`       | Window length in business days (default: `21`) |

```python
df = ub.by_ipo_window(date=sdate, univ=ukeys, holding_period_days=21)
# returns pd.DataFrame -> ["msymbol_ukey", "ipo_window"]   ("In IPO Window [21D]" or "Not in IPO Window")
```

---

#### `by_financial_type(date, univ)`

The instrument type of each security (e.g. `"Common Stock"`, `"Future"`, `"Option"`, `"Index"`). The cash ukey (`cns.CASH_MSYMBOL_UKEY`, `-1`) is labelled `"Cash"`, so portfolio weights that include cash can be grouped directly.

```python
df = ub.by_financial_type(date=sdate, univ=ukeys + [cns.CASH_MSYMBOL_UKEY])
# returns pd.DataFrame -> ["msymbol_ukey", "financial_type_name"]
```

---

### Standard Categories

Two methods give a fixed set of named groupings with fixed settings, so results line up across portfolios and dates. `category` must be one of:

| `category`             | Bucket values                               | Built from                                                                           |
| ---------------------- | ------------------------------------------- | ------------------------------------------------------------------------------------ |
| `"Market Cap"`         | `"Large Cap"`, `"Mid Cap"`, `"Small Cap"`   | `by_market_cap(use_standardized_buckets=True)`                                     |
| `"Liquidity"`          | `"Low"`, `"Medium"`, `"High"`               | `by_adtv` — 3 buckets, 63-day lookback, `ref_univ=UniverseType.RM_STANDARD`       |
| `"Total Risk"`         | `"Low"`, `"Medium"`, `"High"`               | `by_risk` — `col.TRISK`, `"INEC1"`, 3 buckets, `ref_univ=UniverseType.RM_STANDARD` |
| `"Idiosyncratic Risk"` | `"Low"`, `"Medium"`, `"High"`               | `by_risk` — `col.SRISK`, `"INEC1"`, 3 buckets, `ref_univ=UniverseType.RM_STANDARD` |
| `"Sector"`             | GICS sector names                           | `by_industry_level(category=col.GICS_SECTOR)`                                      |
| `"Industry"`           | GICS industry names                         | `by_industry_level(category=col.GICS_INDUSTRY)`                                    |

Any other `category` raises a `ValueError`.

#### `get_standard_category_data(date, category, univ)`

The bucket of each security for one standard category.

```python
df = ub.get_standard_category_data(date=sdate, category="Liquidity", univ=ukeys)
# returns pd.DataFrame -> ["msymbol_ukey", "bucket"]
```

#### `get_securities_in_standard_category_bucket(date, category, bucket, univ)`

The ukeys in `univ` that fall in one bucket of a standard category.

```python
financials = ub.get_securities_in_standard_category_bucket(
    date=sdate, category="Sector", bucket="Financials", univ=ukeys,
)
# returns List[int] -> [141908, 147955, 576716, ...]
```

---

## MarketData

Prices, volumes, liquidity, market cap and returns of securities, plus futures, options, the F&O ban list, delivery percentage, and block and bulk deals.

```python
from mtech import MarketData, Universe, DateUtils, DateTime, Region
from mtech import columns as col
from mtech.enums import UniverseType, VOLUME_TYPE, FuturesTerm, OptionType

region = Region("IN")
sdate  = DateTime("20240628")
edate  = DateTime("20240731")
ukeys  = Universe(region).get_ukeys(univ_type=UniverseType.NIFTY, date=sdate)
reliance = 1162500    # RELIANCE - see Quick Start for looking up a ukey

md = MarketData()
```

Daily methods return one row per date and security for the dates and ukeys asked for; a security with no data on a date (not trading, not yet listed) has no row.

### Prices and returns

#### `get_unadjusted_price(date_times, ukeys)` / `get_adjusted_price(date_times, ukeys)`

Daily OHLC prices. **Unadjusted** prices are as traded on the day. **Adjusted** prices are restated for every later split, bonus, demerger and rights issue, so the series is continuous across corporate actions (they differ from unadjusted prices only on dates before such an event) - use adjusted prices for returns and charts, unadjusted prices to match exchange prints.

| Parameter      | Type               | Description             |
| -------------- | ------------------ | ----------------------- |
| `date_times` | `List[DateTime]` | Dates to query          |
| `ukeys`      | `List[int]`      | Security keys           |

```python
df = md.get_adjusted_price(date_times=[sdate, DateTime("20240701")], ukeys=ukeys)
# returns pd.DataFrame -> ["datetime", "msymbol_ukey", "high_price", "low_price", "open_price", "close_price"]
#    datetime  msymbol_ukey  high_price  low_price  open_price  close_price
# 0  20240628       47253.0  3113.93754  3060.6643  3092.65734   3080.19946
```

---

#### `get_daily_returns(date_times, ukeys)`

Daily total returns (as fractions: `0.01` = 1%), adjusted for corporate actions.

```python
df = md.get_daily_returns(date_times=[sdate], ukeys=ukeys)
# returns pd.DataFrame -> ["datetime", "msymbol_ukey", "return", "return_cto", "return_otc"]
```

| Column         | Meaning                                         |
| -------------- | ----------------------------------------------- |
| `return`     | Close-to-close: previous close to today's close |
| `return_cto` | Close-to-open: previous close to today's open   |
| `return_otc` | Open-to-close: today's open to today's close    |

---

#### `get_cumulative_daily_returns(start_date, end_date, ukeys, daily_ret_winz_lb=-10.0, daily_ret_winz_ub=10.0)`

Compounded return of each security over a date range: `prod(1 + daily return) - 1`. Daily returns outside `[daily_ret_winz_lb, daily_ret_winz_ub]` are clipped first, to guard against bad prints.

| Parameter             | Type          | Description                                          |
| --------------------- | ------------- | ---------------------------------------------------- |
| `start_date`        | `DateTime`  | First day of the range                               |
| `end_date`          | `DateTime`  | Last day of the range                                |
| `ukeys`             | `List[int]` | Security keys                                        |
| `daily_ret_winz_lb` | `float`     | Lowest daily return used (default: `-10.0`)        |
| `daily_ret_winz_ub` | `float`     | Highest daily return used (default: `10.0`)        |

```python
df = md.get_cumulative_daily_returns(start_date=sdate, end_date=edate, ukeys=ukeys)
# returns pd.DataFrame -> ["msymbol_ukey", "missing_data_percentage", "return"]
#    msymbol_ukey  missing_data_percentage    return
# 0       47253.0                      0.0 -0.001811
```

`missing_data_percentage` is the share of business days in the range with no return for the security.

---

### Volume, liquidity and size

#### `get_unadjusted_volume(date_times, ukeys, volume_type=VOLUME_TYPE.MULTI_EXCHANGE_VOLUME)` / `get_adjusted_volume(...)`

Daily traded volume. Adjusted volume is restated for later splits and bonuses (the events that change the share count).

| Parameter       | Type               | Description                                                                                        |
| --------------- | ------------------ | -------------------------------------------------------------------------------------------------- |
| `date_times`  | `List[DateTime]` | Dates to query                                                                                     |
| `ukeys`       | `List[int]`      | Security keys                                                                                      |
| `volume_type` | `VOLUME_TYPE`    | `MULTI_EXCHANGE_VOLUME` (NSE + BSE, default) or `EXCHANGE_VOLUME` (primary exchange, NSE, only). `MULTI_INSTRUMENT_VOLUME` is not supported yet |

```python
df = md.get_unadjusted_volume(date_times=[sdate], ukeys=ukeys, volume_type=VOLUME_TYPE.EXCHANGE_VOLUME)
# returns pd.DataFrame -> ["datetime", "msymbol_ukey", "volume_shs", "volume_ntl"]
#    datetime  msymbol_ukey  volume_shs   volume_ntl
# 0  20240628       47253.0    960905.0  3060.230006
```

`volume_shs` is the number of shares traded; `volume_ntl` the value traded in ₹ lakhs.

---

#### `get_adtv(date_times, ukeys, volume_type=VOLUME_TYPE.MULTI_EXCHANGE_VOLUME, lookback_days=63)`

Average Daily Traded Value over the `lookback_days` trading days up to each date - the standard liquidity measure.

```python
df = md.get_adtv(date_times=[sdate], ukeys=ukeys, lookback_days=63)
# returns pd.DataFrame -> ["datetime", "msymbol_ukey", "adtv"]   (₹ lakhs per day)
```

---

#### `get_market_cap(date_times, ukeys)`

```python
df = md.get_market_cap(date_times=[sdate], ukeys=ukeys)
# returns pd.DataFrame -> ["datetime", "msymbol_ukey", "shares_outstanding", "market_cap"]
#    datetime  msymbol_ukey  shares_outstanding    market_cap
# 0  20240628       47253.0         1140.001121  3.621955e+06
```

`shares_outstanding` is in millions of shares; `market_cap` in ₹ millions (Adani Enterprises above: ₹3.62 lakh crore).

---

### Futures

#### `get_futures_price(date_times, ukeys, futures_terms=None)`

OHLC prices and open interest of the near-month, next-month and far-month futures of each underlying. The contracts trading on a date are ranked by expiry: the nearest-expiring is near-month, the next is next-month, the one after far-month.

| Parameter         | Type                | Description                                                                                      |
| ----------------- | ------------------- | ------------------------------------------------------------------------------------------------ |
| `date_times`    | `List[DateTime]`  | Dates to query                                                                                   |
| `ukeys`         | `List[int]`       | Ukeys of the underlyings (stocks or indices). A stock's ukey is mapped to its underlying automatically |
| `futures_terms` | `List[FuturesTerm]` | Terms to return (default: all three — `NEAR_MONTH`, `NEXT_MONTH`, `FAR_MONTH`)              |

```python
df = md.get_futures_price(date_times=[sdate], ukeys=[reliance])
# returns pd.DataFrame -> ["datetime", "underlying_msymbol_ukey", "underlying_msymbol", "futures_term", "msymbol_ukey", "msymbol",
#                          "expiration_date", "open_interest", "high_price", "low_price", "open_price", "close_price"]
#    datetime underlying_msymbol futures_term  msymbol_ukey                 msymbol expiration_date  open_interest  close_price
# 0  20240628       RELIANCE-NSE   near_month     1164396.0  RELIANCE25JUL24FUT-NFO        20240725     30536500.0      3151.45
# 1  20240628       RELIANCE-NSE   next_month     1170365.0  RELIANCE29AUG24FUT-NFO        20240829      6102750.0      3167.40
# 2  20240628       RELIANCE-NSE    far_month     1166573.0  RELIANCE26SEP24FUT-NFO        20240926        23500.0      3186.60
```

- One row per date, underlying and term; `msymbol_ukey` / `msymbol` identify the futures contract.
- Prices are unadjusted. `open_interest` is in shares, not lots.
- Underlyings with no futures on a date return no rows; underlyings with fewer than three contracts return fewer rows.

---

#### `get_futures_returns(date_times, ukeys, futures_terms=None)`

Daily returns of the near-, next- and far-month futures. Each return is for the same contract over the day (previous close to close), so there is no jump when the near-month contract rolls over at expiry.

```python
df = md.get_futures_returns(date_times=[sdate], ukeys=[reliance], futures_terms=[FuturesTerm.NEAR_MONTH])
# returns pd.DataFrame -> ["datetime", "underlying_msymbol_ukey", "underlying_msymbol", "futures_term", "msymbol_ukey", "msymbol",
#                          "expiration_date", "open_interest", "return", "return_cto", "return_otc"]
```

- `return`, `return_cto`, `return_otc` are close-to-close, close-to-open and open-to-close, as in `get_daily_returns`.
- On a contract's first trading day there is no previous close, so its return is `0`.

---

### Options

#### `get_options_chain(as_on_date, ukeys, option_type=None, expiration_date=None)`

Every option contract on the given underlyings that traded on `as_on_date`, with its price, open interest and trading activity.

| Parameter           | Type               | Description                                                              |
| ------------------- | ------------------ | ------------------------------------------------------------------------ |
| `as_on_date`      | `DateTime`       | Date of the chain                                                        |
| `ukeys`           | `List[int]`      | Ukeys of the underlyings (stocks or indices)                             |
| `option_type`     | `OptionType`     | `OptionType.CALL` or `OptionType.PUT` (optional; default both)       |
| `expiration_date` | `List[DateTime]` | Only these expiries (optional). Pass a list, even for a single date      |

```python
chain = md.get_options_chain(
    as_on_date=sdate, ukeys=[reliance],
    option_type=OptionType.CALL, expiration_date=[DateTime("20240725")],
)
# returns pd.DataFrame -> ["datetime", "underlying_msymbol_ukey", "underlying_msymbol", "msymbol_ukey", "msymbol", "expiration_date",
#                          "strike_price", "option_type", "lot_size", "open_interest", "open_price", "high_price", "low_price",
#                          "close_price", "volume_shs", "num_contracts", "num_trades", "notional_value_traded", "premium_value_traded"]
#                       msymbol expiration_date  strike_price option_type  lot_size  open_interest  close_price  num_contracts
# 0  RELIANCE25JUL242600CE-NFO        20240725        2600.0          CE     250.0         6500.0       510.00            1.0
# 1  RELIANCE25JUL242700CE-NFO        20240725        2700.0          CE     250.0        41750.0       462.00           36.0
```

`open_interest` and `volume_shs` are in units (shares); `num_contracts` is lots traded; `notional_value_traded` and `premium_value_traded` are in ₹.

---

#### `get_options_returns(date_times, ukeys, option_type=None, expiration_date=None)`

Daily returns of each option contract on each date (same filters as `get_options_chain`).

```python
df = md.get_options_returns(date_times=[sdate], ukeys=[reliance], option_type=OptionType.PUT)
# returns pd.DataFrame -> ["datetime", "underlying_msymbol_ukey", "underlying_msymbol", "msymbol_ukey", "msymbol", "expiration_date",
#                          "strike_price", "option_type", "lot_size", "return", "return_cto", "return_otc"]
```

---

#### `get_fno_ban_list(date_times)`

All securities in the NSE F&O ban period on each date (source: NSE's daily `fo_secban` file). A security enters the ban when its open interest across F&O contracts exceeds 95% of the market-wide position limit; while banned, positions can only be reduced. Takes no `ukeys` - it returns every banned security.

```python
df = md.get_fno_ban_list(date_times=[sdate, edate])
# returns pd.DataFrame -> ["datetime", "underlying_msymbol_ukey", "underlying_msymbol", "underlying_exchange_symbol"]
```

- One row per banned security per date; dates with no securities in ban return no rows.
- To flag futures in ban, merge on `["datetime", "underlying_msymbol_ukey"]` with the output of `get_futures_price` / `get_futures_returns`.

---

### Delivery and large deals

#### `delivery_percentage(date_times, ukeys=None)`

Traded quantity, quantity marked for delivery, and delivery % (0–100) for NSE common stocks. A high delivery % means more of the day's trading was by investors taking delivery rather than intraday traders.

```python
df = md.delivery_percentage(date_times=[sdate], ukeys=ukeys)
# returns pd.DataFrame -> ["datetime", "msymbol_ukey", "volume_shs", "deliverable_volume_shs", "delivery_pct"]
#    datetime  msymbol_ukey  volume_shs  deliverable_volume_shs  delivery_pct
# 0  20240628       47253.0    960905.0                397294.0         41.35
```

Without `ukeys`, every NSE stock on the date is returned (~2,500 rows), including some whose symbol could not be mapped to a ukey (`msymbol_ukey` is NaN).

---

#### `block_deal(date_times, ukeys=None)` / `bulk_deal(date_times, ukeys=None)`

NSE block and bulk deals in common stocks, one row per client trade.

- **Block deals** are single large trades (above SEBI's minimum block size) done in the exchange's separate block deal windows.
- **Bulk deals** are disclosures where a client's total trades in a stock on a day exceed 0.5% of its listed shares.

```python
deals = md.block_deal(date_times=DateUtils().get_busdate_range(DateTime("20240601"), sdate, region))
# returns pd.DataFrame -> ["datetime", "msymbol_ukey", "client_name", "side", "quantity", "price"]
#    datetime  msymbol_ukey            client_name  side   quantity  price
# 0  20240604      633283.0          AASIA EXPORTS  SELL  1160000.0  804.0
# 1  20240604      633283.0  HINDUJA GROUP LIMITED   BUY  1160000.0  804.0

bulk = md.bulk_deal(date_times=[sdate])
# returns pd.DataFrame -> ["datetime", "msymbol_ukey", "client_name", "side", "quantity", "price", "remarks"]
```

`side` is `"BUY"` or `"SELL"`; `quantity` is in shares and `price` in ₹. Without `ukeys`, all deals on the dates are returned.

---

## CorporateActions

Stock splits, bonuses and dividends.

```python
from mtech import CorporateActions, Universe, DateUtils, DateTime, Region
from mtech import columns as col
from mtech.enums import UniverseType

region = Region("IN")
sdate  = DateTime("20240628")
ukeys  = Universe(region).get_ukeys(univ_type=UniverseType.NIFTY500, date=sdate)

ca = CorporateActions()
```

### Methods

#### `get_splits_bonuses_data(date_times, ukeys, filter_for_fin_types=None)`

Splits and bonus issues that took effect (ex-date) on each of the dates. `split_ratio` is the number of new shares per old share: a 1:2 split (₹10 face value to ₹5) is `2.0`; a 1:1 bonus is also `2.0`.

| Parameter                | Type               | Description                                                    |
| ------------------------ | ------------------ | -------------------------------------------------------------- |
| `date_times`           | `List[DateTime]` | Dates to check - usually every business day of a range         |
| `ukeys`                | `List[int]`      | Security keys                                                  |
| `filter_for_fin_types` | `bool`           | Keep only securities with a known instrument type (optional)   |

```python
dates = DateUtils().get_busdate_range(DateTime("20240101"), sdate, region)
df = ca.get_splits_bonuses_data(date_times=dates, ukeys=ukeys)
# returns pd.DataFrame -> ["datetime", "msymbol_ukey", "split_ratio"]
#    datetime  msymbol_ukey  split_ratio
# 0  20240105        963710         10.0
# 1  20240110        373868          2.0
```

Dates without an action return no rows.

---

#### `get_cumulative_splits_bonuses_data(start_date, end_date, ukeys, filter_for_fin_types=None)`

The combined effect of all splits and bonuses in a range: the product of the split ratios per security. Multiply a share count at `start_date` by it to get the equivalent count at `end_date`.

```python
df = ca.get_cumulative_splits_bonuses_data(start_date=DateTime("20240101"), end_date=sdate, ukeys=ukeys)
# returns pd.DataFrame -> ["msymbol_ukey", "split_ratio"]   (only securities with an action in the range)
```

---

#### `get_dividends_data(date_times, date_col=col.EX_DIVIDEND_DATE)`

Dividends whose chosen date falls on one of `date_times`, for all securities.

| Parameter      | Type               | Description                                                                                                     |
| -------------- | ------------------ | --------------------------------------------------------------------------------------------------------------- |
| `date_times` | `List[DateTime]` | Dates to query                                                                                                  |
| `date_col`   | `str`            | Which dividend date to match: `col.EX_DIVIDEND_DATE` (default), `col.DIVIDEND_RECORD_DATE` or `col.DIVIDEND_DECLARATION_DATE` |

```python
dates = DateUtils().get_busdate_range(DateTime("20240601"), sdate, region)
df = ca.get_dividends_data(date_times=dates)                     # by ex-dividend date
# returns pd.DataFrame -> ["msymbol_ukey", "datetime", "dividend_type", "dividend_per_share", "datetime_formatted"]
#    msymbol_ukey  datetime         dividend_type  dividend_per_share
# 0         979.0  20240603   DividendType.ANNUAL                2.50
# 1        1006.0  20240603  DividendType.INTERIM                4.17
```

`datetime` is the date in `date_col`; `dividend_type` is annual, interim or special; `dividend_per_share` is in ₹. Filter on `msymbol_ukey` for particular securities.

---

## CorporateData

Company financial statement metrics and shareholding pattern.

```python
from mtech import CorporateData, Universe, DateTime, Region
from mtech.enums import (UniverseType, FinancialReportType, FinancialReportPeriod,
                         FinancialReportMetric, FinancialReportRawMetric)

sdate = DateTime("20240628")
ukeys = Universe(Region("IN")).get_ukeys(univ_type=UniverseType.NIFTY, date=sdate)

cd = CorporateData()
```

Financial data is point-in-time: `as_on_date` sees only results published by then, so backtests have no look-ahead. A statement becomes available on the first trading day after the company files it with the exchange; a statement with no known filing date becomes available the day after the SEBI filing deadline for its period. Amounts are in ₹ millions (Adani Enterprises' quarterly revenue of ₹29,180 crore shows as `291800.2`); per-share metrics are in ₹.

### Methods

#### `get_financial_statement_metric_as_on_date(as_on_date, report_type, report_period, report_metric, ukeys, lookback_periods=2, fallback_to_annual=False)`

The most recent value of a financial metric known on `as_on_date`, per security.

| Parameter              | Type                      | Description                                                                                 |
| ---------------------- | ------------------------- | ------------------------------------------------------------------------------------------- |
| `as_on_date`         | `DateTime`              | Reference date                                                                              |
| `report_type`        | `FinancialReportType`   | `INCOME_STATEMENT`, `BALANCE_SHEET` or `CASH_FLOW`                                    |
| `report_period`      | `FinancialReportPeriod` | `QUARTERLY` or `ANNUAL` (other periods are not supported here)                          |
| `report_metric`      | `FinancialReportMetric` | The metric, e.g. `TOTAL_REVENUE`, `NET_INCOME`, `TOTAL_ASSETS` - see [Enums](#financialreportmetric--financialreportrawmetric) |
| `ukeys`              | `List[int]`             | Security keys                                                                               |
| `lookback_periods`   | `int`                   | How many recent reporting periods to search for a value (default: `2`)                    |
| `fallback_to_annual` | `bool`                  | For securities with no quarterly value, use the annual one instead (default: `False`)     |

```python
df = cd.get_financial_statement_metric_as_on_date(
    as_on_date=sdate,
    report_type=FinancialReportType.INCOME_STATEMENT,
    report_period=FinancialReportPeriod.QUARTERLY,
    report_metric=FinancialReportMetric.TOTAL_REVENUE,
    ukeys=ukeys,
    fallback_to_annual=True,
)
# returns pd.DataFrame -> ["msymbol_ukey", "period", "metric", "value", "source"]
#    msymbol_ukey    period                               metric     value source
# 0         47253  20240331  FinancialReportMetric.TOTAL_REVENUE  291800.2  cmots
```

`period` is the reporting period end date; `source` the data vendor.

---

#### `get_financial_statement_raw_metric_for_periods(as_on_date, report_type, report_period, report_metric, ukeys, periods)`

The reported value of a line item for specific reporting periods (as known on `as_on_date`). Takes a `FinancialReportRawMetric` - the line item as reported - rather than the cleaned `FinancialReportMetric`.

| Parameter         | Type                         | Description                                          |
| ----------------- | ---------------------------- | ---------------------------------------------------- |
| `as_on_date`    | `DateTime`                 | Reference date                                       |
| `report_type`   | `FinancialReportType`      | Statement                                            |
| `report_period` | `FinancialReportPeriod`    | `QUARTERLY` or `ANNUAL`                          |
| `report_metric` | `FinancialReportRawMetric` | The reported line item, e.g. `TOTAL_REVENUE`       |
| `ukeys`         | `List[int]`                | Security keys                                        |
| `periods`       | `List[DateTime]`           | Reporting period end dates, e.g. quarter ends        |

```python
df = cd.get_financial_statement_raw_metric_for_periods(
    as_on_date=sdate,
    report_type=FinancialReportType.INCOME_STATEMENT,
    report_period=FinancialReportPeriod.QUARTERLY,
    report_metric=FinancialReportRawMetric.TOTAL_REVENUE,
    ukeys=ukeys,
    periods=[DateTime("20240331"), DateTime("20231231")],
)
# returns pd.DataFrame -> ["msymbol_ukey", "period", "metric", "value", "source"]   (one row per security and period)
```

---

#### `get_share_holding_aggregate_data_as_on_date(as_on_date, ukeys, lookback_periods=2)`

The latest shareholding pattern published by `as_on_date`: percentage of shares held by each holder category.

```python
df = cd.get_share_holding_aggregate_data_as_on_date(as_on_date=sdate, ukeys=ukeys)
# returns pd.DataFrame -> ["msymbol_ukey", "datetime", "period", "data_availability_date",
#                          "promoter_shareholding_pct", "retail_shareholding_pct", "fii_shareholding_pct", "mf_shareholding_pct",
#                          "other_domestic_shareholding_pct", "others_shareholding_pct", "dii_shareholding_pct"]
#    msymbol_ukey    period data_availability_date  promoter_shareholding_pct  fii_shareholding_pct  dii_shareholding_pct
# 0       47253.0  20240331               20240502                    72.6097               14.4102                5.7683
```

- `period` is the quarter the pattern is for; `data_availability_date` when it became available (always on or before `as_on_date`).
- Percentages are 0–100. `dii_shareholding_pct` (domestic institutions) includes `mf_shareholding_pct`.

---

#### `get_share_holding_aggregate_data_for_periods(as_on_date, ukeys, periods)`

The shareholding pattern for specific quarters (as known on `as_on_date`). Same columns as above.

```python
df = cd.get_share_holding_aggregate_data_for_periods(
    as_on_date=sdate, ukeys=ukeys, periods=[DateTime("20240331"), DateTime("20231231")],
)
```

---

#### `get_earnings_dates(periods, ukeys=None)`

Earnings (results) dates by quarter: for each company issue, when the results for the quarter came out (or are expected), from the companies' results filings on NSE and BSE, the exchanges' board meeting notices, and the data vendors.

| Parameter   | Type               | Description                                                               |
| ----------- | ------------------ | ------------------------------------------------------------------------- |
| `periods` | `List[DateTime]` | Quarter end dates, up to the current quarter                              |
| `ukeys`   | `List[int]`      | Security keys (`None`: all companies)                                   |

```python
df = cd.get_earnings_dates(periods=[DateTime("20260930"), DateTime("20261231")], ukeys=[47253])
# returns pd.DataFrame -> ["datetime", "msymbol_ukey", "period", "exchange_symbol", "earn_report_date", "first_trading_date",
#                          "earn_report_time", "earn_report_timestamp", "earn_date_source", "earn_data_avail_date",
#                          "earn_proj_date", "earn_proj_source", "earn_proj_known_date", "earn_status"]
#    period exchange_symbol earn_report_date first_trading_date earn_report_time earn_report_timestamp earn_date_source earn_data_avail_date earn_proj_date earn_proj_source earn_proj_known_date earn_status
# 0  20260930        ADANIENT         20261028           20261029              dmh   2026-10-28 13:33:58       bse_filing             20261030       20261028       nse_notice             20261014    reported
# 1  20261231        ADANIENT             None               None             None                  None             None                 None       20270202         estimate             20260204   projected
```

| Column | Description |
| --- | --- |
| `datetime`, `period` | The quarter end |
| `exchange_symbol` | The company's NSE symbol, else its BSE scrip code (both issues of a dual-listed company carry the same symbol and dates) |
| `earn_report_date` | The day the results were made public |
| `earn_report_time` | `EarningsReportTime`: `bmo` before the open (09:15), `dmh` during market hours, `amc` after the close (15:30); empty when not known |
| `earn_report_timestamp` | Date and time of the exchange filing (IST), for results from an exchange filing |
| `earn_date_source` | `EarningsDateSource` of the report date: `nse_filing` / `bse_filing` (the earlier of the two), else a vendor (`fh`, `eodhd`) |
| `first_trading_date` | The first business day the market can trade on the results: the report day for results out before the open, else the next business day |
| `earn_data_avail_date` | The first business day the figures are in the fundamentals data (`first_trading_date` plus one business day) |
| `earn_proj_date`, `earn_proj_source`, `earn_proj_known_date` | The projected date before the report: the meeting date of the last exchange notice (`nse_notice` / `bse_notice`, published on `earn_proj_known_date`), else an estimate (`estimate`: from the same quarter last year, else the last quarter's delay, else the SEBI results deadline - never after the deadline) |
| `earn_status` | `EarningsStatus`: `reported`; not reported yet: `projected_confirmed` (an exchange notice scheduled the results meeting) or `projected` (an estimate) |

- Rows not reported yet have empty report and availability dates. The current quarter is all projected rows.
- The rows are as known today, not as known on past dates (a past quarter shows its actual report date). For point-in-time use - signals, backtests - use `get_earnings_date_distance`.
- Raises `ValueError` for a date that is not a quarter end, or after the current quarter.

---

#### `get_earnings_date_distance(date_times, ukeys=None)`

Per date, each company issue's earnings for the previous quarter and the current one, **as known on that date** (point in time: no later information), with the number of business days to them.

| Parameter      | Type               | Description                            |
| -------------- | ------------------ | -------------------------------------- |
| `date_times` | `List[DateTime]` | Business days                          |
| `ukeys`      | `List[int]`      | Security keys (`None`: all companies) |

```python
df = cd.get_earnings_date_distance(date_times=[DateTime("20261210")], ukeys=[47253])
# returns pd.DataFrame -> ["datetime", "msymbol_ukey", "prev_qtr_first_trading_date", "prev_qtr_days_to_first_trading_date",
#                          "curr_qtr_first_trading_date", "curr_qtr_days_to_first_trading_date",
#                          "prev_qtr_earn_date_source", "curr_qtr_earn_date_source"]
#    datetime  msymbol_ukey prev_qtr_first_trading_date  prev_qtr_days_to_first_trading_date curr_qtr_first_trading_date  curr_qtr_days_to_first_trading_date prev_qtr_earn_date_source curr_qtr_earn_date_source
# 0  20261210       47253.0                    20261029                                 28.0                    20270203                                -37.0                  reported                  estimate
```

- `*_first_trading_date`: as in `get_earnings_dates`. `*_days_to_first_trading_date`: business days from it to the date - positive: past, negative: still to come.
- `*_earn_date_source` (`EarningsDateSource`): `reported` (the results were out by the date), else the meeting date of the last exchange notice published by the date (`nse_notice` / `bse_notice`), else an estimate from the reports known by the date (`estimate`).
- Raises `ValueError` for a date that is not a business day, or not added yet (each business day is added by the nightly job).
- `UniverseBucketing.by_earnings_window` buckets a universe on these rows.

---

#### `get_earnings_dates_for_range(start_date, end_date, ukeys=None, include_projected=True)`

All earnings (results) from `start_date` to `end_date` (both included), with every column of `get_earnings_dates`, in date order: an earnings calendar.

| Parameter             | Type          | Description                                                                                       |
| --------------------- | ------------- | ------------------------------------------------------------------------------------------------- |
| `start_date`        | `DateTime`  | First day                                                                                         |
| `end_date`          | `DateTime`  | Last day                                                                                          |
| `ukeys`             | `List[int]` | Security keys (`None`: all companies)                                                           |
| `include_projected` | `bool`      | Also the results not out yet, by their projected date (`earn_proj_date`); `False`: reported only |

```python
df = cd.get_earnings_dates_for_range(start_date=DateTime("20261201"), end_date=DateTime("20261231"))
# returns pd.DataFrame -> the columns of get_earnings_dates   (70 rows: 65 reported, 5 projected_confirmed)
#    msymbol_ukey    period exchange_symbol earn_report_date first_trading_date earn_report_time earn_report_timestamp earn_date_source earn_status
# 0        1086.0  20260331       INDIANORG         20261201           20261202              amc   2026-12-01 16:24:04       bse_filing    reported
```

- Reported results are matched on `earn_report_date`, results not out yet on `earn_proj_date`. A late filer's report for an older quarter is included when it falls in the range.
- For a range ahead of today, the rows are projections: `projected_confirmed` for the meetings the exchanges' notices have scheduled, `projected` for the estimates.
- As known today, like `get_earnings_dates`.

---

## SecurityInfo

The security master: look up securities, map between symbols, ISINs and ukeys, and find the derivatives of an underlying.

```python
import pandas as pd
from mtech import SecurityInfo, Universe, DateTime, Region
from mtech import columns as col
from mtech import constants as cns
from mtech.enums import UniverseType

sdate = DateTime("20240628")
univ  = Universe(Region("IN")).get_universe(univ_type=UniverseType.NIFTY, date=sdate)
ukeys = univ["msymbol_ukey"].tolist()
reliance = 1162500

si = SecurityInfo()
```

Each security has an `msymbol` (master symbol: `<exchange symbol>-<exchange>`, e.g. `RELIANCE-NSE`, `RELIANCE25JUL24FUT-NFO`) and an `msymbol_ukey`. Derivatives point to their underlying through `underlying_msymbol_ukey`; for a stock or index it is its own ukey.

### Methods

#### `get_sec_data(as_on_date=None, msymbols=None, ukeys=None, exchange_symbols=None)`

Security master records, looked up by any one of master symbols, ukeys or exchange symbols.

```python
df = si.get_sec_data(as_on_date=sdate, exchange_symbols=["RELIANCE"])
# returns pd.DataFrame -> ["exchange_symbol", "exchange_name", "financial_type_name", "msymbol", "msymbol_ukey",
#                          "underlying_exchange_symbol", "underlying_msymbol_ukey", "underlying_msymbol",
#                          "datetime_formatted", "effective_date", "expiration_date"]
#   exchange_symbol exchange_name financial_type_name       msymbol  msymbol_ukey  underlying_msymbol_ukey
# 0        RELIANCE           NSE        Common Stock  RELIANCE-NSE       1162500                  1162500
```

An exchange symbol can match more than one security (e.g. `NIFTY` the index and other instruments); filter on `financial_type_name` (`cns.COMMON_STOCK`, `cns.INDEX`, ...).

---

#### `get_exchange_symbol_to_ukey_map(exchange_symbols)`

Maps `(exchange symbol, instrument type)` pairs to ukeys.

| Parameter            | Type             | Description                                                     |
| -------------------- | ---------------- | --------------------------------------------------------------- |
| `exchange_symbols` | `pd.DataFrame` | Columns `"exchange_symbol"` and `"financial_type_name"`       |

```python
pairs = pd.DataFrame({"exchange_symbol": ["RELIANCE", "INFY"], "financial_type_name": [cns.COMMON_STOCK] * 2})
df = si.get_exchange_symbol_to_ukey_map(exchange_symbols=pairs)
# returns pd.DataFrame -> ["exchange_symbol", "financial_type_name", "msymbol_ukey"]
#   exchange_symbol financial_type_name  msymbol_ukey
# 0        RELIANCE        Common Stock       1162500
# 1            INFY        Common Stock        718603
```

Pairs with no match are left out.

---

#### `get_isin_to_exchange_symbol_map(isins, exchange_names=None)`

```python
df = si.get_isin_to_exchange_symbol_map(isins=["INE002A01018"], exchange_names=["NSE"])
# returns pd.DataFrame -> ["datetime", "exchange_name", "exchange_symbol", "isin", "datetime_formatted"]
#    datetime exchange_name exchange_symbol          isin
# 0  20000101           NSE        RELIANCE  INE002A01018
```

---

#### `get_ukey_to_isin_map(ukeys, exchange_names=None)`

```python
df = si.get_ukey_to_isin_map(ukeys=ukeys)
# returns pd.DataFrame -> ["msymbol_ukey", "exchange_name", "isin"]
```

---

#### `get_all_issues_for_underlying(as_on_date=None, underlying_msymbols=None, underlying_ukeys=None, underlying_exchange_symbols=None, financial_types=None)`

Every security with the given underlying(s): the stock or index itself, its futures and its options - every contract in the security master, whatever its expiry.

| Parameter                       | Type                    | Description                                                               |
| ------------------------------- | ----------------------- | ------------------------------------------------------------------------- |
| `as_on_date`                  | `DateTime`            | Reference date (optional)                                                 |
| `underlying_msymbols`         | `List[str]`           | Underlying master symbols, e.g. `["RELIANCE-NSE"]` (optional)           |
| `underlying_ukeys`            | `List[int]`           | Underlying ukeys (optional)                                               |
| `underlying_exchange_symbols` | `List[str]`           | Underlying exchange symbols, e.g. `["RELIANCE"]` (optional)             |
| `financial_types`             | `List[str]`           | Only these instrument types: `cns.COMMON_STOCK`, `cns.INDEX`, `cns.FUTURE`, `cns.OPTION` (optional) |

```python
df = si.get_all_issues_for_underlying(as_on_date=sdate, underlying_ukeys=[reliance], financial_types=[cns.FUTURE])
# returns pd.DataFrame -> same columns as get_sec_data
```

Without `financial_types` the result can be large (over 13,000 rows for RELIANCE, mostly options).

---

#### `map_ukey_to_underlying_ukeys(data, as_on_date, financial_types=None)`

Expands each row of `data` to every security sharing its underlying - e.g. turns a list of stocks into the stocks plus all their futures and options. `data` must have a `"msymbol_ukey"` column; its other columns are kept, and `"msymbol_ukey"` is replaced by the related securities' ukeys.

```python
df = si.map_ukey_to_underlying_ukeys(data=univ.head(5), as_on_date=sdate, financial_types=[cns.FUTURE])
# returns pd.DataFrame -> data's other columns + ["msymbol_ukey"]   (one row per related security)
```

---

#### `get_ipo_dates(ukeys)`

```python
df = si.get_ipo_dates(ukeys=ukeys)
# returns pd.DataFrame -> ["msymbol_ukey", "ipo_date"]
```

`ipo_date` is the listing date. Older listings come in mixed formats (`"1994-09-12"`, `"20080526"`); parse with `DateTime(x)`.

---

#### `get_company_metadata(ukeys)`

Company name and GICS classification.

```python
df = si.get_company_metadata(ukeys=ukeys)
# returns pd.DataFrame -> ["msymbol_ukey", "company_name", "gics_sector", "gics_group", "gics_industry", "gics_sub_industry", "gics_source"]
#    msymbol_ukey                     company_name             gics_sector                        gics_group
# 0         47253            Adani Enterprises Ltd             Industrials                     Capital Goods
# 1         78194  Apollo Hospitals Enterprise Ltd             Health Care  Health Care Equipment & Services
```

`gics_source` says where the classification came from, in order of priority: `manual` (curated overrides, which also cover REITs and InvITs), `finnhub` (by exchange symbol), `manual_symbol`, `finnhub_isin`, `cmots` (CMOTS industry mapped to GICS), `cmots_sector`, or `none` when no source has one. The risk model's industry factors use this classification.

---

#### `closest_match_to_underlying_ukeys(date, names, derivatives=False)`

Fuzzy-matches company names to the ukey of the closest-named listed company - useful for mapping names from an external file.

```python
df = si.closest_match_to_underlying_ukeys(date=sdate, names=["Reliance Industries", "Infosys"])
# returns pd.DataFrame -> ["company_name", "underlying_msymbol_ukey"]
#           company_name  underlying_msymbol_ukey
# 0  Reliance Industries                1162500.0
# 1              Infosys                 718603.0
```

`derivatives=True` matches only underlyings with futures trading on `date`. A name with no close enough match (similarity below 80) gets a NaN ukey; check the matches, since the closest name is not always the right company.

---

#### `get_active_futures_contracts_for_underlying(as_on_date, underlying_ukeys)`

The futures contracts of each underlying that are trading on `as_on_date`, with their lot size.

```python
df = si.get_active_futures_contracts_for_underlying(as_on_date=sdate, underlying_ukeys=[reliance])
# returns pd.DataFrame -> ["datetime", "exchange_symbol", "exchange_name", "msymbol", "msymbol_ukey", "underlying_exchange_symbol",
#                          "underlying_msymbol", "underlying_msymbol_ukey", "effective_date", "expiration_date", "lot_size", "datetime_formatted"]
#       exchange_symbol  msymbol_ukey effective_date expiration_date  lot_size
# 0  RELIANCE25JUL24FUT     1164396.0       20240426        20240725     250.0
```

---

#### `get_margin_pct(as_on_date, ukeys)`

The cash a position ties up, as a fraction of its value: `1.0` for stocks and everything else held in full; for a futures contract, its exchange margin (SPAN + exposure). Use it to size the cash a portfolio of futures needs. For margins of option or mixed F&O portfolios, see [OptionsMargin](#optionsmargin).

```python
df = si.get_margin_pct(as_on_date=sdate, ukeys=ukeys)
# returns pd.DataFrame -> ["msymbol_ukey", "financial_type_name", "margin_pct"]
```

---
## Returns

Daily, cumulative, forward and category returns - total returns, or residual returns (the part a risk model's factors do not explain).

```python
from mtech import Returns, Universe, DateUtils, DateTime, Region
from mtech import columns as col
from mtech.enums import UniverseType, ReturnType, ForwardReturnHorizon, PortfolioWeights

region = Region("IN")
sdate  = DateTime("20240628")
edate  = DateTime("20240731")
ukeys  = Universe(region).get_ukeys(univ_type=UniverseType.NIFTY, date=sdate)

rt = Returns(region)
```

### Constructor

```python
Returns(region: Region = Region("IN"))
```

### Total and residual returns

`ReturnType.TOTAL` is the security's return (price change plus corporate-action adjustments). `ReturnType.RESIDUAL` is the return left after removing what the risk model's factors (market, styles, industries) explain - its stock-specific part; it needs `risk_model` (currently `"INEC1"`). All returns are fractions (`0.01` = 1%).

### Methods

#### `daily_returns(date_times, return_type=ReturnType.TOTAL, ukeys=None, filter_for_fin_types=None, risk_model=None)`

| Parameter                | Type               | Description                                                         |
| ------------------------ | ------------------ | ------------------------------------------------------------------- |
| `date_times`           | `List[DateTime]` | Dates to query                                                      |
| `return_type`          | `ReturnType`     | `ReturnType.TOTAL` (default) or `ReturnType.RESIDUAL`           |
| `ukeys`                | `List[int]`      | Security keys (optional; all securities if omitted)                 |
| `filter_for_fin_types` | `List[str]`      | Only these instrument types, e.g. `[cns.COMMON_STOCK]` (optional) |
| `risk_model`           | `str`            | Required for `ReturnType.RESIDUAL`, e.g. `"INEC1"`              |

```python
total = rt.daily_returns(date_times=[sdate], return_type=ReturnType.TOTAL, ukeys=ukeys)
resid = rt.daily_returns(date_times=[sdate], return_type=ReturnType.RESIDUAL, ukeys=ukeys, risk_model="INEC1")
# returns pd.DataFrame -> ["datetime", "msymbol_ukey", "return"]   ("return" is the residual return for RESIDUAL)
```

---

#### `cumulative_returns(start_date, end_date, return_type=ReturnType.TOTAL, ukeys=None, filter_for_fin_types=None, risk_model="INEC1")`

Compounds each security's daily returns over the business days of the range: `prod(1 + return) - 1`. Days without a return are skipped.

```python
df = rt.cumulative_returns(start_date=sdate, end_date=edate, return_type=ReturnType.TOTAL, ukeys=ukeys)
# returns pd.DataFrame -> ["msymbol_ukey", "return"]
#    msymbol_ukey    return
# 0       47253.0 -0.001811
# 1       78194.0  0.068276
```

---

#### `forward_total_returns(date_times, horizon, ukeys=None)` / `forward_residual_returns(date_times, horizon, risk_model="INEC1", ukeys=None)`

The return each security goes on to earn over a future window, measured from each date - the usual target when testing a signal. The window is set by `horizon` in business days after the date: `FWD_5D_21D` compounds the returns from 5 to 21 business days later, skipping the first few days so that a signal computed at the close can be traded on.

| `ForwardReturnHorizon` | Window (business days after the date) |
| ------------------------ | --------------------------------------- |
| `FWD_1D`               | next day                                |
| `FWD_1D_2D`, `FWD_2D_3D`, `FWD_3D_5D` | days 1–2, 2–3, 3–5             |
| `FWD_5D_21D`, `FWD_21D_63D`, `FWD_63D_126D`, `FWD_126D_252D` | days 5–21, 21–63, 63–126, 126–252 |
| `FWD_1D_21D`, `FWD_1D_63D`, `FWD_1D_126D`, `FWD_1D_252D` | the next month, quarter, half year, year |

```python
df = rt.forward_total_returns(date_times=[DateTime("20240531")], horizon=ForwardReturnHorizon.FWD_5D_21D, ukeys=ukeys)
# returns pd.DataFrame -> ["datetime", "horizon_start_date", "horizon_end_date", "msymbol_ukey", "return"]
#    datetime horizon_start_date horizon_end_date  msymbol_ukey    return
# 0  20240531           20240607         20240701       47253.0 -0.000581

df = rt.forward_residual_returns(date_times=[DateTime("20240531")], horizon=ForwardReturnHorizon.FWD_5D_21D, risk_model="INEC1", ukeys=ukeys)
# returns pd.DataFrame -> ["datetime", "horizon_start_date", "horizon_end_date", "msymbol_ukey", "residual_return"]
```

A date whose window runs past the latest available data has no row.

---

#### `category_cumulative_returns(start_date, end_date, return_type, category_col, weight_type=PortfolioWeights.EQUAL, ukeys=None, filter_for_fin_types=None, risk_model="INEC1")`

The cumulative return of each category (e.g. each GICS sector) as a portfolio of its securities, mapped back to every security in it - e.g. to compare a stock's return with its sector's. Each day the category's return is the weighted mean of its securities' returns, then the days are compounded.

| Parameter        | Type                 | Description                                                                         |
| ---------------- | -------------------- | ----------------------------------------------------------------------------------- |
| `category_col` | `str`              | A column of `SecurityInfo.get_company_metadata`, e.g. `col.GICS_SECTOR`, `col.GICS_INDUSTRY` |
| `weight_type`  | `PortfolioWeights` | `PortfolioWeights.EQUAL` (default) or `PortfolioWeights.MARKET_CAP`             |

```python
df = rt.category_cumulative_returns(
    start_date=sdate, end_date=edate, return_type=ReturnType.TOTAL,
    category_col=col.GICS_SECTOR, weight_type=PortfolioWeights.MARKET_CAP, ukeys=ukeys,
)
# returns pd.DataFrame -> ["msymbol_ukey", "gics_sector", "return"]   (the same "return" for every stock of a sector)
```

The categories are formed from the `ukeys` given: with NIFTY 50 ukeys, "Financials" is the NIFTY 50 financials only. Securities without a category are grouped as `"Unknown"`.

---

#### `returns_rsquared(date_times, return_type=ReturnType.TOTAL, ukeys=None, filter_for_fin_types=None, risk_model=None)`

How steadily each security's price trended over the dates: the R² of a straight-line fit of its cumulative log return against time. Near `1` = a smooth, steady move (up or down); near `0` = a noisy path. Securities with fewer than 5 returns get `0`.

```python
dates = DateUtils().get_busdate_range(DateTime("20240601"), sdate, region)
df = rt.returns_rsquared(date_times=dates, return_type=ReturnType.TOTAL, ukeys=ukeys)
# returns pd.DataFrame -> ["msymbol_ukey", "rsquared"]
```

---

## RiskDecomposition

Data from the INEC1 equity risk model and the risk of portfolios: factor exposures, volatility, variance attribution and P&L attribution.

INEC1 explains each stock's return as `market + style factors + industry factors + specific (idiosyncratic) return`. It has 38 factors: `MARKET`, 13 style factors (`BETA`, `SIZE`, `VALUE`, `LTMOM`, `STREV`, `LOWVOL`, `LIQUIDITY`, `PROFIT`, `GROWTH`, `LEVERAGE`, `EARNYIELD`, `DIVYIELD`, `EARNVAR`) and 24 GICS-based industry factors (`BANKS`, `SOFTWARE`, `PHARMA`, ...) - `get_factor_map()` lists them. Volatilities are annualized fractions (`0.15` = 15% a year).

```python
from mtech import RiskDecomposition, Universe, DateTime, Region
from mtech import columns as col
from mtech.enums import UniverseType

rd    = RiskDecomposition(model_name="INEC1")
sdate = DateTime("20240628")
ukeys = Universe(Region("IN")).get_ukeys(univ_type=UniverseType.NIFTY, date=sdate)
```

### Constructor

```python
RiskDecomposition(model_name: str = "INEC1")
```

### Model data

All take `date_times: List[DateTime]` (except `get_factor_map`) and return a `pd.DataFrame` covering every security in the model.

| Method                                           | Description                                                                 | Columns                                                                                     |
| ------------------------------------------------ | --------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| `get_universe(date_times)`                     | Securities in the model and whether each is in the estimation universe      | `datetime, msymbol_ukey, in_estu`                                                         |
| `get_factor_map()`                             | Each factor and its type: `Market`, `Style` or `Industry`               | `factor_type, factor_name`                                                                |
| `get_factor_loadings(date_times, wide_format=False)` | Each security's exposure to each factor                              | `datetime, factor_name, in_estu, msymbol_ukey, factor_loading`                            |
| `get_factor_returns(date_times)`               | Each factor's daily return, and the day's cross-sectional fit              | `datetime, factor_name, factor_return, tstat, rsquared, adj_rsquared`                     |
| `get_residual_returns(date_times)`             | Each security's return split into the factor part and the residual          | `datetime, msymbol_ukey, return, factor_return, residual_return`                          |
| `get_factor_vol(date_times)`                   | Annualized factor volatility                                                | `datetime, factor_name, factor_vol`                                                       |
| `get_factor_covariance(date_times, wide_format=False)` | Annualized factor covariance matrix                                  | `datetime, factor_name_1, factor_name_2, factor_covariance`                               |
| `get_srisk(date_times)`                        | Specific (idiosyncratic) risk - annualized volatility of the residual return | `datetime, msymbol_ukey, srisk`                                                          |
| `get_trisk(date_times)`                        | Total risk - annualized volatility predicted by the model                  | `datetime, msymbol_ukey, trisk`                                                           |
| `get_beta(date_times)`                         | Predicted beta to the market                                               | `datetime, msymbol_ukey, beta`                                                            |

`wide_format=True` pivots to one column per factor:

- factor loadings: `datetime, msymbol_ukey, in_estu, AERODEF, AUTOCOMP, ..., VALUE` (one row per security)
- factor covariance: `datetime, factor_name_1, AERODEF, ..., VALUE` (a 38 × 38 matrix per date)

```python
loadings = rd.get_factor_loadings(date_times=[sdate], wide_format=True)
#    datetime  msymbol_ukey  in_estu   AERODEF  AUTOCOMP  ...      SIZE  ...     VALUE
# 0  20240628          75.0    False  0.000000  0.000000  ... -0.643032  ...  0.024366

srisk = rd.get_srisk(date_times=[sdate])
srisk = srisk[srisk["msymbol_ukey"].isin(ukeys)]
```

### Portfolio input

The portfolio methods take `weights`: a DataFrame with `"msymbol_ukey"` and `"weight"` (a list of records - dicts with the same keys - works too).

To analyse several portfolios in one call, add a column that names the portfolio (e.g. `"portfolio_type"`) and pass it in `groupby_cols`; each group is computed separately and the output starts with the `groupby_cols` columns. Without `groupby_cols`, all records form one portfolio.

```python
import pandas as pd

equal = pd.DataFrame({"msymbol_ukey": ukeys, "weight": 1 / len(ukeys)})
top10 = pd.DataFrame({"msymbol_ukey": ukeys[:10], "weight": 0.1})

weights = pd.concat([equal.assign(portfolio_type="equal"),
                     top10.assign(portfolio_type="top10")])
groupby_cols = ["portfolio_type"]
```

Weights are fractions of the portfolio (summing to 1 for a fully invested long-only portfolio; negative for shorts).

### Exposure and volatility

All take `(date, weights, groupby_cols=[])`.

| Method                                                                 | Description                                                                | Columns after `groupby_cols`                                                              |
| ---------------------------------------------------------------------- | -------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| `get_portfolio_beta`                                                 | Portfolio beta: `sum(weight × beta)`                                     | `beta`                                                                                    |
| `get_portfolio_stock_level_beta`                                     | Each holding's contribution to beta (`weight × beta`)                    | `msymbol_ukey, beta_exp`                                                                  |
| `get_portfolio_factor_exposures` (`aggregate=True`)                  | Portfolio exposure to each factor: `sum(weight × loading)`               | `factor_name, factor_exposure`                                                            |
| `get_portfolio_factor_exposures` (`aggregate=False`)                 | The same per holding                                                       | `msymbol_ukey, factor_name, factor_loading, weight, factor_exposure`                      |
| `get_portfolio_factor_vol`                                           | Volatility from all factors together                                       | `factor_vol`                                                                              |
| `get_portfolio_factor_group_vol`                                     | Volatility from the market, style and industry factors separately         | `market_vol, style_vol, industry_vol`                                                     |
| `get_portfolio_idio_vol`                                             | Volatility from the holdings' specific risk                                | `idio_vol`                                                                                |
| `get_portfolio_total_vol`                                            | All of the above and total volatility                                      | `factor_vol, market_vol, style_vol, industry_vol, idio_vol, total_vol`                    |

`total_vol² = factor_vol² + idio_vol²`. The group volatilities do not add up to `factor_vol`, because the factor groups are correlated.

```python
rd.get_portfolio_total_vol(date=sdate, weights=weights, groupby_cols=groupby_cols)
#   portfolio_type  factor_vol  market_vol  style_vol  industry_vol  idio_vol  total_vol
# 0          equal    0.150257     0.16097   0.042208      0.018780  0.025376   0.152384
# 1          top10    0.152080     0.16097   0.056563      0.039427  0.058700   0.163015

rd.get_portfolio_beta(date=sdate, weights=weights, groupby_cols=groupby_cols)
#   portfolio_type   beta
# 0          equal  0.869
# 1          top10  0.792
```

### Variance attribution

Where the portfolio's risk comes from. Each holding's (or factor's) marginal variance is its contribution to the portfolio variance; each `_contrib` column is that contribution as a share of the matching variance (e.g. `marginal_idio_var_contrib` of the portfolio's idiosyncratic variance), so it sums to 1 over a portfolio. All take `(date, weights, groupby_cols=[])`.

| Method                                                         | Breaks down                                        | Columns after `groupby_cols`                                                        |
| -------------------------------------------------------------- | -------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `get_portfolio_marginal_idio_var_contribution`               | Specific variance, by holding                      | `msymbol_ukey, weight, marginal_idio_var, marginal_idio_var_contrib`              |
| `get_portfolio_marginal_factor_var_contribution`             | Factor variance, by factor                         | `factor_name, marginal_factor_var, marginal_factor_var_contrib`                   |
| `get_portfolio_marginal_stock_level_factor_var_contribution` | Factor variance, by holding and factor             | `msymbol_ukey, factor_name, marginal_factor_var`                                  |
| `get_portfolio_marginal_total_var_contribution`              | Total variance by holding, split into factor groups and specific | see below                                                          |

`get_portfolio_marginal_total_var_contribution` returns, after `groupby_cols`:

```text
msymbol_ukey,
marginal_factor_var,   marginal_factor_var_contrib,
marginal_market_var,   marginal_market_var_contrib,
marginal_style_var,    marginal_style_var_contrib,
marginal_industry_var, marginal_industry_var_contrib,
marginal_idio_var,     marginal_idio_var_contrib,
marginal_total_var,    marginal_total_var_contrib
```

```python
contrib = rd.get_portfolio_marginal_total_var_contribution(date=sdate, weights=weights, groupby_cols=groupby_cols)
riskiest = contrib.sort_values("marginal_total_var_contrib", ascending=False).groupby("portfolio_type").head(5)
```

A contribution can be negative: a holding that hedges the rest of the portfolio lowers its variance.

### P&L attribution

#### `get_portfolio_stock_level_risk_model_pnl(date, weights, groupby_cols=[])`

Each holding's return on `date`, times its weight, split into the part the factors explain and the residual; the factor part is split again into market, style and industry.

```python
pnl = rd.get_portfolio_stock_level_risk_model_pnl(date=sdate, weights=weights, groupby_cols=groupby_cols)
# returns pd.DataFrame -> groupby_cols + ["msymbol_ukey", "residual_pnl", "factor_pnl", "market_pnl", "style_pnl", "industry_pnl"]
pnl.groupby("portfolio_type")[["factor_pnl", "residual_pnl"]].sum()    # the portfolio's return on the day, split
```

`factor_pnl = market_pnl + style_pnl + industry_pnl`; the values are fractions of the portfolio.

### Event sensitivity

How the portfolio's **current** factor exposures would have done through past market events (e.g. an election result or a budget): the exposures on `date`, applied to each event window's factor returns. Only factor P&L is counted - stock-specific returns are not.

`event_map` is a DataFrame with one row per event:

| Column         | Value                                              |
| -------------- | -------------------------------------------------- |
| `"event_name"` | A label for the event                              |
| `"start_date"` | First business date of the window (`DateTime` or `"YYYYMMDD"`) |
| `"end_date"`   | Last business date of the window (inclusive)       |

```python
events = pd.DataFrame({
    "event_name": ["Election results", "Budget"],
    "start_date": [DateTime("20240603"), DateTime("20240722")],
    "end_date":   [DateTime("20240605"), DateTime("20240724")],
})
```

#### `get_event_sensitivity_stats_basic(date, weights, event_map, groupby_cols=[])`

The total factor P&L of each portfolio over each event.

```python
df = rd.get_event_sensitivity_stats_basic(date=DateTime("20240731"), weights=weights, event_map=events, groupby_cols=groupby_cols)
# returns pd.DataFrame -> groupby_cols + ["event_name", "start_date", "end_date", "event_pnl", "gmv", "event_return"]
#   portfolio_type        event_name start_date  end_date  event_pnl  gmv  event_return
# 0          equal            Budget   20240722  20240724   0.002375  1.0      0.002375
# 1          equal  Election results   20240603  20240605   0.010392  1.0      0.010392
# 2          top10            Budget   20240722  20240724  -0.000324  1.0     -0.000324
# 3          top10  Election results   20240603  20240605   0.012863  1.0      0.012863
```

`event_pnl` is `sum over factors(exposure × compounded factor return over the window)`, in the same units as the weights; `gmv` is the sum of the weights (or the `"ref_gmv"` column of `weights`, if given); `event_return = event_pnl / gmv`.

#### `get_event_sensitivity_stats(date, weights, event_map, groupby_cols=[])`

The same, with the path through each event and the split by factor. Returns a tuple of three DataFrames:

```python
top, daily, factor = rd.get_event_sensitivity_stats(date=DateTime("20240731"), weights=weights, event_map=events, groupby_cols=groupby_cols)
# top    -> the same as get_event_sensitivity_stats_basic
# daily  -> groupby_cols + ["event_name", "start_date", "end_date", "datetime", "event_pnl", "event_return"]
#           cumulative P&L from the start of the window to each date (the last date equals `top`)
#   portfolio_type event_name start_date  end_date  datetime  event_pnl  event_return
# 0          equal     Budget   20240722  20240724  20240722   0.002447      0.002447
# 1          equal     Budget   20240722  20240724  20240723   0.002694      0.002694
# 2          equal     Budget   20240722  20240724  20240724   0.002375      0.002375
# factor -> groupby_cols + ["event_name", "start_date", "end_date", "factor_type", "factor_name", "factor_return",
#                           "factor_exposure", "marginal_factor_var_contrib", "event_pnl", "event_return"]
#           one row per factor: its compounded return over the window, the portfolio's exposure and the P&L from it
factor.sort_values("event_pnl").head(3)     # the factors that hurt most
```

`factor_type` is Market, Style or Industry; `marginal_factor_var_contrib` is the factor's contribution to the portfolio's factor variance on `date` (a negative value means the factor reduces risk).

### Equal-risk portfolio

#### `build_equal_risk_portfolio(date, ukeys, risk_type="total")`

A long-only, fully invested portfolio of `ukeys` in which every holding contributes about the same amount of total risk - lower-risk stocks get larger weights.

```python
erp = rd.build_equal_risk_portfolio(date=sdate, ukeys=ukeys)
# returns pd.DataFrame -> ["msymbol_ukey", "weight"]   (weights sum to 1)
#    msymbol_ukey    weight
# 0       47253.0  0.014883
# 1       78194.0  0.021107
```

The result can be passed straight back in as `weights`.

---

## StatHelpers

Common statistical tools for analysing scores and signals: median absolute deviation, winsorization by percentile or by MAD, standardization, Spearman and Pearson correlation, and a growth-rate regression.

```python
import pandas as pd
from mtech import StatHelpers, DateTime

stats = StatHelpers()
```

Input DataFrames are sent as records and the results come back as new DataFrames; your DataFrame is not modified.

### Methods

#### `median_absolute_deviation(data, col_to_winsorize, scale=1.4826)`

The scaled median absolute deviation, a robust measure of spread: `scale * median(|x - median(x)|)`. With the default `scale` it estimates the standard deviation of normally distributed data, but is not thrown off by outliers.

| Parameter            | Type             | Description                             |
| -------------------- | ---------------- | --------------------------------------- |
| `data`             | `pd.DataFrame` | Input records                           |
| `col_to_winsorize` | `str`          | Numeric column used for the calculation |
| `scale`            | `float`        | MAD scale factor (default: `1.4826`)  |

```python
data = pd.DataFrame({"score": [0.0, 1.0, 2.0, 3.0, 100.0]})
stats.median_absolute_deviation(data=data, col_to_winsorize="score")
# returns float -> 1.4826
```

Returns `0.0` if the unscaled MAD is zero. Remove or fill missing values first.

---

#### `winsorize_by_mad(data, col_to_winsorize, num_stdev=3.0, remove_zeros=True)`

Clips the column to `median ± num_stdev × scaled MAD`.

| Parameter            | Type             | Description                                                          |
| -------------------- | ---------------- | -------------------------------------------------------------------- |
| `data`             | `pd.DataFrame` | Input records                                                        |
| `col_to_winsorize` | `str`          | Numeric column to clip                                               |
| `num_stdev`        | `float`        | Number of scaled MADs for each bound (default: `3.0`)              |
| `remove_zeros`     | `bool`         | Exclude zeros when estimating the median and MAD (default: `True`) |

```python
winsorized = stats.winsorize_by_mad(data=data, col_to_winsorize="score", num_stdev=3.0)
# returns pd.DataFrame with the same columns as data; 100.0 is clipped to the upper bound
```

`remove_zeros=True` affects only the estimate of the bounds; clipping applies to every row. If the bounds sample is empty or its MAD is zero, the values are returned unchanged.

---

#### `winsorize_by_percentile(data, col_to_winsorize, lower_quantile=0.01, upper_quantile=0.99, remove_zeros=True, bounds_filter_col=None)`

Clips the column to its lower and upper quantiles.

| Parameter             | Type             | Description                                                              |
| --------------------- | ---------------- | ------------------------------------------------------------------------ |
| `data`              | `pd.DataFrame` | Input records                                                            |
| `col_to_winsorize`  | `str`          | Numeric column to clip                                                   |
| `lower_quantile`    | `float`        | Lower bound quantile (default: `0.01`)                                 |
| `upper_quantile`    | `float`        | Upper bound quantile (default: `0.99`)                                 |
| `remove_zeros`      | `bool`         | Exclude zeros when estimating the bounds (default: `True`)             |
| `bounds_filter_col` | `str`          | Optional boolean column; only `True` rows are used to estimate the bounds |

```python
data = pd.DataFrame({
    "score": [0.0, 1.0, 2.0, 3.0, 100.0],
    "in_bounds_sample": [False, True, True, True, True],
})
winsorized = stats.winsorize_by_percentile(
    data=data, col_to_winsorize="score",
    lower_quantile=0.05, upper_quantile=0.95, bounds_filter_col="in_bounds_sample",
)
# returns pd.DataFrame with the same columns as data
```

The filter and `remove_zeros` only restrict the rows used to estimate the bounds; the bounds are applied to the whole column.

---

#### `standardize_scores(data, date, col_to_standardize, remove_zeros=True, market_cap_weighted_mean=False, estu_filter=False)`

Turns a score into a z-score: `(value - mean) / standard deviation`.

| Parameter                    | Type             | Description                                                                                  |
| ---------------------------- | ---------------- | -------------------------------------------------------------------------------------------- |
| `data`                     | `pd.DataFrame` | Input records                                                                                |
| `date`                     | `DateTime`     | Date of the market caps used when `market_cap_weighted_mean=True`                          |
| `col_to_standardize`       | `str`          | Numeric column to standardize                                                                |
| `remove_zeros`             | `bool`         | Leave zeros at zero and exclude them from the mean and deviation (default: `True`)         |
| `market_cap_weighted_mean` | `bool`         | Centre on the market-cap-weighted mean instead of the simple mean (default: `False`)       |
| `estu_filter`              | `bool`         | Estimate the mean and deviation from rows where `"in_estu"` is `True` only (default: `False`) |

```python
scores = pd.DataFrame({
    "msymbol_ukey": ukeys[:6],
    "in_estu": [True, True, True, True, True, False],
    "score": [1.2, 2.4, 0.0, -0.5, 3.1, 0.7],
})
standardized = stats.standardize_scores(
    data=scores, date=DateTime("20240628"), col_to_standardize="score",
    market_cap_weighted_mean=True, estu_filter=True,
)
# returns pd.DataFrame with "score" standardized
```

`estu_filter=True` needs an `"in_estu"` column (see `RiskDecomposition.get_universe`); `market_cap_weighted_mean=True` needs `"msymbol_ukey"` and uses a weighted mean with an unweighted standard deviation.

---

#### `spearman_rank_correlation(data, col_x, col_y)` / `pearson_rank_correlation(data, col_x, col_y)`

Correlation between two columns and its p-value, ignoring rows where either is missing. **Spearman** correlates the ranks (robust to outliers; the usual "rank IC" of a signal against forward returns); **Pearson** correlates the values.

```python
ic_data = pd.DataFrame({
    "signal":         [0.2, 0.8, 0.5, 0.1, 0.9],
    "forward_return": [0.01, 0.04, 0.02, -0.01, 0.03],
})
stats.spearman_rank_correlation(data=ic_data, col_x="signal", col_y="forward_return")
# returns pd.DataFrame -> ["correlation", "p_value"]
#    correlation   p_value
# 0          0.9  0.037386
```

---

#### `growth_rate_regression(data, lhs_col, rhs_col)`

Fits `lhs = intercept + beta × rhs + error` (equal weights) and returns the slope and the mean of `lhs`. It does not transform the inputs - pass the growth rates (or whatever series) you want regressed.

```python
reg_data = pd.DataFrame({
    "earnings_growth": [0.08, 0.12, 0.18, 0.21],
    "revenue_growth":  [0.05, 0.09, 0.13, 0.17],
})
stats.growth_rate_regression(data=reg_data, lhs_col="earnings_growth", rhs_col="revenue_growth")
# returns pd.DataFrame -> ["beta", "lhs_average"]
#     beta  lhs_average
# 0  1.125       0.1475
```

---

## MFData

Indian mutual funds: scheme lists and metadata, NAVs and returns, benchmarks, holdings, AUM, expense ratios and trades.

```python
from mtech import MFData, DateTime
from mtech.enums import MFPlanType, MFOptionType, MFDistributionType

mf    = MFData()
sdate = DateTime("20240628")
edate = DateTime("20240731")
```

### Identifying a scheme

A scheme is named by a `(fund_name, scheme_name)` tuple - the fund house and the scheme, as in `get_all_fund_schemes()`:

```python
schemes = [("360 ONE Asset Management", "ELSS Tax Saver Nifty 50 Index Fund")]
```

Methods that take `fund_scheme_names` take a list of these. Alternatively pass AMFI scheme codes in `override_amfi_codes` (a list of `int`).

Each scheme has several **share classes**: plan (`MFPlanType.DIRECT` / `REGULAR`), option (`MFOptionType.GROWTH` or an IDCW option) and distribution type (`MFDistributionType.PAYOUT` / `REINVEST`, or `NOT_APPLICABLE` for growth). NAV and return methods default to the direct-growth class; pass other values to get other classes.

`curr_scheme_flag=True` (the default where offered) works with the schemes' current names, so a renamed scheme is listed and found under its present name; `False` uses the names at the time.

### Scheme lists

#### `get_all_fund_schemes()`

Every share class of every scheme.

```python
df = mf.get_all_fund_schemes()
# returns pd.DataFrame -> ["amfi_mf_code", "fund_name", "short_fund_name", "scheme_name", "curr_fund_name", "curr_scheme_name",
#                          "mf_plan_type", "mf_option_type", "mf_distribution_type", "mf_category"]   (~10,500 rows)
```

#### `get_scheme_master_data()`

The full scheme master: the columns above plus fund manager, minimum investment, loads, benchmark, riskometer, scheme type, inception / launch dates, ISINs and more (40 columns).

#### `get_all_funds(short_name=False)` / `get_all_categories()`

```python
mf.get_all_funds()                    # ["360 ONE Asset Management", "ASK Asset Management", ...]   (55 fund houses)
mf.get_all_funds(short_name=True)     # ["360 ONE", "ASK", "Abakkus", "Aditya Birla SL", ...]
mf.get_all_categories()               # ["10 year Constant Maturity Gilt Fund", "Aggressive Hybrid Fund", ...]   (140 categories)
```

#### `get_all_schemes_for_fund(fund_name, curr_scheme_flag=True, short_fund_name=False)` / `get_all_fund_schemes_for_scheme_category(scheme_category, curr_scheme_flag=True, short_fund_name=False)`

The schemes of one fund house, or of one category across fund houses.

```python
mf.get_all_schemes_for_fund("360 ONE Asset Management")
mf.get_all_fund_schemes_for_scheme_category("Flexi Cap Fund")
# returns pd.DataFrame -> ["fund_name", "curr_scheme_name"]
```

`short_fund_name=True` matches and returns the short fund name (e.g. `"360 ONE"`).

### Scheme details and benchmarks

#### `get_scheme_meta_data(fund_scheme_names=[], override_amfi_codes=[])`

```python
mf.get_scheme_meta_data(fund_scheme_names=schemes)
# returns pd.DataFrame -> ["fund_name", "short_fund_name", "scheme_name", "curr_fund_name", "curr_scheme_name", "mf_category",
#                          "mf_investment_type", "mf_fund_manager", "mf_benchmark_name", "mf_inception_date", "mf_entry_load",
#                          "mf_exit_load", "data_start_date", "data_end_date"]
```

`data_start_date` / `data_end_date` are the range with data available for the scheme.

#### `get_scheme_start_end_dates(fund_scheme_names=[], override_amfi_codes=[], curr_scheme_flag=True, short_fund_name=False)`

```python
mf.get_scheme_start_end_dates(fund_scheme_names=schemes)
# returns pd.DataFrame -> ["fund_name", "scheme_name", "mf_plan_type", "mf_option_type", "mf_distribution_type", "amfi_mf_code",
#                          "mf_launch_date", "mf_inception_date", "data_start_date", "data_end_date"]
```

#### `get_scheme_benchmark_details(fund_scheme_names, override_amfi_codes=[])`

The benchmark each scheme reports against, and how it is built from indices.

```python
mf.get_scheme_benchmark_details(fund_scheme_names=schemes)
# returns pd.DataFrame -> ["amfi_mf_code", "fund_name", "scheme_name", "mf_benchmark_name", "benchmark_composition"]
#   mf_benchmark_name benchmark_composition
# 0      Nifty 50 TRI        [['NIFTY', 1]]
```

`benchmark_composition` lists `[index, weight]` pairs - a hybrid fund's benchmark is a blend of indices.

#### `get_scheme_benchmark_constituents(date, fund_scheme_names, override_amfi_codes=[])`

The stocks in each scheme's benchmark on `date`, with their weights.

```python
mf.get_scheme_benchmark_constituents(date=sdate, fund_scheme_names=schemes)
# returns pd.DataFrame -> ["datetime", "anchor_date", "next_anchor_date", "amfi_mf_code", "fund_name", "scheme_name",
#                          "benchmark_name", "msymbol_ukey", "company_name", "financial_type_name", "weight"]
```

#### `get_scheme_benchmark_daily_returns(date_times, fund_scheme_names, override_amfi_codes=None)` / `get_cumulative_daily_benchmark_returns(start_date, end_date, fund_scheme_names=[], override_amfi_codes=[])`

The daily return of each scheme's benchmark, or its compounded return over a range.

```python
mf.get_scheme_benchmark_daily_returns(date_times=[sdate], fund_scheme_names=schemes)
# returns pd.DataFrame -> ["datetime", "amfi_mf_code", "fund_name", "scheme_name", "benchmark_name", "return", "total_return"]

mf.get_cumulative_daily_benchmark_returns(start_date=sdate, end_date=edate, fund_scheme_names=schemes)
# returns pd.DataFrame -> ["fund_name", "scheme_name", "benchmark_name", "return"]
```

`return` is the benchmark's price return. `total_return` (daily only) is its total return, dividends included, from NSE Indices' official total return indices; it is filled only on dates when every index in the benchmark has one, and is empty otherwise (BSE indices, for example). The cumulative return is the price return.

### NAV and returns

All four take the share-class filters `plan_types=[MFPlanType.DIRECT]`, `option_types=[MFOptionType.GROWTH]`, `distribution_types=[MFDistributionType.NOT_APPLICABLE]` (the defaults shown), plus `fund_scheme_names` and `override_amfi_codes`.

#### `get_nav(date_times, fund_scheme_names=[], ...)`

```python
nav = mf.get_nav(date_times=[sdate], fund_scheme_names=schemes, plan_types=[MFPlanType.DIRECT, MFPlanType.REGULAR])
# returns pd.DataFrame -> ["fund_name", "scheme_name", "mf_plan_type", "mf_option_type", "mf_distribution_type", "amfi_mf_code",
#                          "datetime", "mf_nav"]
#                      scheme_name        mf_plan_type  amfi_mf_code  datetime   mf_nav
# 0  ELSS Tax Saver Nifty 50 Index Fund  MFPlanType.REGULAR      151164.0  20240628  13.3218
# 1  ELSS Tax Saver Nifty 50 Index Fund   MFPlanType.DIRECT      151165.0  20240628  13.3719
```

#### `get_daily_returns(date_times, fund_scheme_names=[], ...)` / `get_cumulative_daily_returns(start_date, end_date, fund_scheme_names=[], ...)`

Daily NAV returns, or their compounded return over a range.

```python
mf.get_daily_returns(date_times=[sdate], fund_scheme_names=schemes)
# returns pd.DataFrame -> share-class columns + ["datetime", "return"]

mf.get_cumulative_daily_returns(start_date=sdate, end_date=edate, fund_scheme_names=schemes)
# returns pd.DataFrame -> share-class columns + ["return"]
```

Comparing `get_cumulative_daily_returns` with `get_cumulative_daily_benchmark_returns` over the same range gives a scheme's excess return.

### Expenses

#### `get_expense_ratio_data(date_times, fund_scheme_names=[], override_amfi_codes=[])`

The total expense ratio (TER) by component, per plan.

```python
mf.get_expense_ratio_data(date_times=[sdate], fund_scheme_names=schemes)
# returns pd.DataFrame -> ["datetime", "fund_name", "scheme_name", "mf_plan_type", "mf_expense_ratio_type", "mf_expense_ratio_percentage"]
#        mf_plan_type                           mf_expense_ratio_type  mf_expense_ratio_percentage
# 0  MFPlanType.REGULAR                                        Base TER                       0.0052
# 1  MFPlanType.REGULAR  Additional expense as per Regulation 52(6A)(b)                       0.0000
```

`mf_expense_ratio_percentage` is a fraction (`0.0052` = 0.52% a year); sum the components for the total TER.

### Holdings, AUM and trades

Monthly portfolio disclosures. `date_times` are month-end dates; each date returns the portfolio disclosed for that month.

> These methods read a large dataset and can take a while; ask for a few schemes and dates at a time.

| Method                                                                                                                                          | Returns                                                                                  |
| ----------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `get_holdings(date_times, fund_scheme_names=[], override_amfi_codes=[], curr_scheme_flag=True, aggregate=False, use_original_company_names=False, short_fund_name=False)` | Every holding of each scheme: security, instrument type, weight, market value, quantity, and for bonds rating and yields |
| `get_active_holdings(date_times, fund_scheme_names=[], override_amfi_codes=[], curr_scheme_flag=True, aggregate=False)`                       | Each holding's weight in the scheme vs. in its benchmark                                 |
| `get_fund_scheme_aum(date_times, fund_scheme_names=[], override_amfi_codes=[], curr_scheme_flag=True)`                                        | Each scheme's AUM                                                                        |
| `get_trades(date_times, fund_scheme_names=[], override_amfi_codes=[], curr_scheme_flag=True, aggregate=False)`                                | What each scheme bought and sold over the month                                          |

```python
month_end = DateTime("20240630")
holdings = mf.get_holdings(date_times=[month_end], fund_scheme_names=schemes, aggregate=True)
# includes ["datetime", "fund_name", "scheme_name", "msymbol_ukey", "exchange_symbol", "company_name", "isin",
#           "financial_type_name", "mf_reported_sector", "rating", "yield_to_maturity", "yield_to_call",
#           "weight", "semv", "quantity"]

active = mf.get_active_holdings(date_times=[month_end], fund_scheme_names=schemes)
# returns pd.DataFrame -> ["datetime", "fund_name", "scheme_name", "msymbol_ukey", "financial_type_name", "portfolio_semv",
#                          "portfolio_weight", "benchmark_weight", "active_weight", "publish_date"]

aum = mf.get_fund_scheme_aum(date_times=[month_end], fund_scheme_names=schemes)
# returns pd.DataFrame -> ["datetime", "fund_name", "scheme_name", "aum"]   (₹ crores)

trades = mf.get_trades(date_times=[month_end], fund_scheme_names=schemes)
# returns pd.DataFrame -> ["datetime", "fund_name", "scheme_name", "msymbol_ukey", "company_name", "financial_type_name", "trade"]
```

- **`aggregate=True`** merges multiple lines of the same security (e.g. the same stock reported twice) into one, summing weight, value and quantity.
- **`use_original_company_names=True`** keeps the company names as the fund reported them, instead of the standardised names.
- **Active weight** is `portfolio_weight - benchmark_weight`: positive = overweight. A benchmark stock the scheme does not hold appears with `portfolio_weight` 0.
- **Trades** compare each month-end holding with the previous month-end's, after letting the previous weights drift with each security's return - so `trade` is the change in weight that came from buying or selling, not from price moves. Positive = bought.

---

## MFMetricLibrary

Ready-made metrics for every mutual fund scheme: performance, risk, factor and bucket exposures, return and Brinson attribution, AUM and flows, holdings, manager skill and behaviour, positions, age and expense ratios. Use [MFData](#mfdata) for the underlying NAVs, holdings and scheme details.

```python
from mtech import MFMetricLibrary, DateTime
from mtech.enums import MFPortfolioType, MFBucketCategory

mfm   = MFMetricLibrary()
sdate = DateTime("20240628")
edate = DateTime("20250630")
schemes = [("360 ONE Asset Management", "ELSS Tax Saver Nifty 50 Index Fund")]
```

| Method | Returns |
| --- | --- |
| `list_metrics` | Every metric, with its unit, description and window |
| `get_latest_dates` | How up to date each method's data is |
| `get_fund_performance` / `get_rolling_fund_performance` | Return, CAGR, risk-adjusted ratios, drawdown, capture, turnover and return attribution over a window |
| `get_risk` | Predicted risk, concentration and valuation |
| `get_factor_exposures` / `get_factor_return_contribution` | Risk model factor exposures, and the return from each factor |
| `get_bucket_weights` / `get_bucket_return_contribution` | Weights by market cap, sector, ..., and the return from each bucket |
| `get_brinson_attribution` | Allocation, selection and interaction effects |
| `get_aum_flows` | AUM and net flows |
| `get_holdings_snapshot` | Holdings concentration, allocation, liquidity, ownership and trading |
| `get_manager_skill` / `get_manager_behaviour` | How well the manager picks, trades and times, and how they run the portfolio |
| `get_positions` | Holdings as known on a date |
| `get_scheme_age` / `get_expense_ratios` | Scheme and fund house age; Direct and Regular plan TERs |

### Common parameters

- **`fund_scheme_names`** is a list of `(fund_name, scheme_name)` tuples, using the schemes' **current** names. `None` (the default) returns all schemes.
- **`metrics`** / **`stats`** is a list of metric names from the tables below; `None` returns all of them. An unknown name raises an error listing the valid ones.
- **`portfolio_type`** is `MFPortfolioType.MAIN` (the fund, the default), `BENCHMARK` (its benchmark) or `ACTIVE` (fund less benchmark).
- **`category`** is an `MFBucketCategory`: `MARKET_CAP`, `SECTOR`, `FINANCIAL_TYPE`, `IPO` or `EARNINGS_WINDOW`.
- **Dates** must be `DateTime`; anything else raises a `TypeError`.
- **Units.** Values are decimals (`0.05` = 5%) unless the metric's unit says otherwise. Expense ratios are in percent.
- **No data.** A date without data returns no rows rather than an error. The daily methods (risk, factors, buckets, expense ratios) have data on business days only; `get_latest_dates()` shows how far each method goes.

### Which month end a date reads

`get_aum_flows`, `get_holdings_snapshot`, `get_manager_skill`, `get_manager_behaviour` and `get_positions` are built from month-end disclosures. You can pass any date: each returns the latest month end **released by that date**, so there is no look-ahead. A month end counts as released from the 11th of the next month:

| Date passed | Month end read |
| --- | --- |
| `20240710` | 31 May 2024 |
| `20240711` | 30 Jun 2024 |

`datetime` in the result is the date you passed, not the month end. Manager skill metrics scored on the months *after* a month end read an earlier month end, the latest one whose scoring period has finished by the date.

### Catalogue

#### `list_metrics(method=None)`

Every metric of every method, or of one method.

```python
mfm.list_metrics()
mfm.list_metrics("get_risk")
# returns pd.DataFrame -> ["method", "metric", "unit", "description", "window"]
```

#### `get_latest_dates()`

```python
mfm.get_latest_dates()
# returns pd.DataFrame -> ["method", "datetime", "month_end"]
```

`datetime` is the latest date with data. `month_end` is filled for the month-end methods only: the month end a call for today reads. `get_scheme_age` works for any date, so it has no row.

### Performance

#### `get_fund_performance(start_date, end_date, stats=None, portfolio_type=MFPortfolioType.MAIN, fund_scheme_names=None, nav_fallback=True)`

Each scheme's performance from `start_date` to `end_date`.

```python
mfm.get_fund_performance(
    start_date=sdate, end_date=edate,
    stats=["total_return", "cagr", "sharpe_ratio", "max_drawdown"],
    fund_scheme_names=schemes,
)
# returns pd.DataFrame -> ["fund_name", "scheme_name", "source", "total_return", "cagr", "sharpe_ratio", "max_drawdown"]
```

`source` says what the row was computed from:

| `source` | Meaning |
| --- | --- |
| `analytics` | The scheme's portfolio analytics; all stats are available |
| `nav` | The scheme has no analytics in the window, so its NAV and its benchmark's total return index are used |
| `nav_price_benchmark` | As `nav`, but the benchmark has only a price index, so its dividends are missing |

The `nav` sources fill only `total_return`, `cagr`, `volatility`, `sharpe_ratio`, `sortino_ratio`, `tracking_error`, `information_ratio`, `max_drawdown`, `up_capture`, `down_capture`, `downside_active_return`; the other stats are empty. `nav_fallback=False` leaves these schemes out. A scheme whose data starts more than 7 days after `start_date` is also left out.

#### `get_rolling_fund_performance(dates, lookback_days, stats=None, portfolio_type=MFPortfolioType.MAIN, fund_scheme_names=None, nav_fallback=True)`

The same stats over the `lookback_days` calendar days to each date, e.g. the 1-year Sharpe ratio on several dates.

```python
mfm.get_rolling_fund_performance(dates=[sdate, edate], lookback_days=365, stats=["sharpe_ratio"], fund_scheme_names=schemes)
# returns pd.DataFrame -> ["datetime", "fund_name", "scheme_name", "source", "sharpe_ratio"]
```

#### Performance stats

| Metric | Unit | Description |
| --- | --- | --- |
| `total_return` | decimal | The book's PnL over its value at the start of the window (Active: Main less Benchmark). |
| `cagr` | decimal | CAGR over the window, years = calendar days / 365 (Active: Main CAGR less Benchmark CAGR). |
| `volatility` | decimal | Annualised volatility of the daily returns (x sqrt(252)). |
| `sharpe_ratio` | ratio | Mean / sd of the daily returns x sqrt(252), no risk-free rate (period scaled under a year). |
| `sortino_ratio` | ratio | Mean daily return over its downside root mean square x sqrt(252). |
| `treynor_ratio` | ratio | Annualised mean return (%) over beta (NaN when \|beta\| < 0.05). |
| `beta` | ratio | Mean beta exposure over mean margin adjusted GMV (Active: Main less Benchmark). |
| `tracking_error` | decimal | Sd of the daily Active return x sqrt(252). |
| `information_ratio` | ratio | Mean / sd of the daily Active return x sqrt(252). |
| `max_drawdown` | decimal | Worst peak to trough fall of the book's daily return path. |
| `up_capture` | ratio | Mean book return over mean benchmark return in the calendar months the benchmark rose. |
| `down_capture` | ratio | Mean book return over mean benchmark return in the calendar months the benchmark fell. |
| `downside_active_return` | decimal | Mean monthly active return in the calendar months the benchmark fell. |
| `turnover` | ratio | Two-way annualised turnover: executed GMV over mean margin adjusted GMV over years. |
| `residual_return` | decimal | Return from stock specific (residual) PnL. |
| `residual_cagr` | decimal | Residual return as a CAGR (Carino linked, so the parts add up to the CAGR). |
| `residual_information_ratio` | ratio | Mean / sd of the daily residual return x sqrt(252). |
| `market_return_contribution` | decimal | Return from the market factor. |
| `style_return_contribution` | decimal | Return from the style factors. |
| `industry_return_contribution` | decimal | Return from the industry factors. |
| `dividend_contribution` | decimal | Return from dividends. |
| `fees_and_taxes_contribution` | decimal | Return lost to fees and taxes. |
| `holdings_return` | decimal | Return of the disclosed holdings (held through each month). |
| `rolling_outperformance` | decimal | Share of the window's month starts whose trailing 365 days' active return was positive. |
| `residual_breadth_stock` | count | Effective number of stocks the residual return came from: 1 / sum of squared shares of \|stock residual PnL\|. |
| `residual_breadth_stock_adjusted` | decimal | Stock residual breadth over the number of stocks with residual PnL (1 when even). |
| `residual_breadth_stock_gains` | count | Effective number of stocks the residual gains came from (positive stock residual PnL only). |
| `residual_breadth_stock_gains_adjusted` | decimal | Stock residual gains breadth over the number of stocks with gains. |
| `residual_breadth_sector` | count | Effective number of sectors the residual return came from (stock residual PnL summed by sector). |
| `residual_breadth_sector_adjusted` | decimal | Sector residual breadth over the number of sectors with residual PnL. |
| `residual_breadth_sector_gains` | count | Effective number of sectors the residual gains came from. |
| `residual_breadth_sector_gains_adjusted` | decimal | Sector residual gains breadth over the number of sectors with gains. |

### Risk

#### `get_risk(dates, metrics=None, portfolio_type=MFPortfolioType.MAIN, fund_scheme_names=None)`

```python
mfm.get_risk(dates=[edate], metrics=["total_vol", "beta", "pe_ratio"], fund_scheme_names=schemes)
# returns pd.DataFrame -> ["datetime", "fund_name", "scheme_name", "total_vol", "beta", "pe_ratio"]

# predicted tracking error
mfm.get_risk(dates=[edate], metrics=["total_vol"], portfolio_type=MFPortfolioType.ACTIVE, fund_scheme_names=schemes)
```

| Metric | Unit | Description |
| --- | --- | --- |
| `total_vol` | decimal | Risk model predicted volatility (Active: predicted tracking error). |
| `idio_vol` | decimal | Predicted stock specific volatility. |
| `factor_vol` | decimal | Predicted factor volatility. |
| `market_vol` | decimal | Predicted market factor volatility. |
| `style_vol` | decimal | Predicted style factor volatility. |
| `industry_vol` | decimal | Predicted industry factor volatility. |
| `idio_var_contribution` | decimal | Share of the predicted variance from stock specific risk. |
| `factor_var_contribution` | decimal | Share of the predicted variance from the factors. |
| `market_var_contribution` | decimal | Share of the predicted variance from the market factor. |
| `style_var_contribution` | decimal | Share of the predicted variance from the style factors. |
| `industry_var_contribution` | decimal | Share of the predicted variance from the industry factors. |
| `beta` | ratio | Beta exposure over margin adjusted GMV (Active: Main less Benchmark). |
| `num_stocks` | count | Stocks held (Main and Benchmark). |
| `pe_ratio` | ratio | Holdings weighted PE ratio. |
| `pb_ratio` | ratio | Holdings weighted PB ratio. |
| `roe` | decimal | Holdings weighted return on equity. |
| `top_holdings_percent_5` | decimal | Weight of the 5 largest positions. |
| `top_holdings_percent_10` | decimal | Weight of the 10 largest positions. |
| `top_holdings_percent_20` | decimal | Weight of the 20 largest positions. |
| `top_marginal_idio_var_contribution_percent_5` | decimal | Share of the stock specific risk in the 5 largest contributors. |
| `top_marginal_idio_var_contribution_percent_10` | decimal | Share of the stock specific risk in the 10 largest contributors. |
| `top_marginal_idio_var_contribution_percent_20` | decimal | Share of the stock specific risk in the 20 largest contributors. |

### Factors

#### `get_factor_exposures(dates, factor_names=None, portfolio_type=MFPortfolioType.MAIN, fund_scheme_names=None)` / `get_factor_return_contribution(start_date, end_date, factor_names=None, portfolio_type=MFPortfolioType.MAIN, fund_scheme_names=None)`

A scheme's exposure to each risk model factor on the dates, and how much of its return over a window came from each. `factor_names` are the factors of [RiskDecomposition](#riskdecomposition); `None` returns all.

```python
mfm.get_factor_exposures(dates=[edate], fund_scheme_names=schemes)
# returns pd.DataFrame -> ["datetime", "fund_name", "scheme_name", "factor_name", "factor_exposure"]

mfm.get_factor_return_contribution(start_date=sdate, end_date=edate, fund_scheme_names=schemes)
# returns pd.DataFrame -> ["fund_name", "scheme_name", "factor_name", "factor_return_contribution"]
```

The contributions of all the factors plus the residual add up to the total return.

### Buckets and Brinson attribution

#### `get_bucket_weights(dates, category, buckets=None, portfolio_type=MFPortfolioType.MAIN, fund_scheme_names=None)` / `get_bucket_return_contribution(start_date, end_date, category, portfolio_type=MFPortfolioType.MAIN, fund_scheme_names=None)`

The share of a scheme's capital in each bucket of a category, and how much of its return came from each.

```python
mfm.get_bucket_weights(dates=[edate], category=MFBucketCategory.SECTOR, fund_scheme_names=schemes)
# returns pd.DataFrame -> ["datetime", "fund_name", "scheme_name", "bucket", "capital_deployed"]

mfm.get_bucket_return_contribution(start_date=sdate, end_date=edate, category=MFBucketCategory.MARKET_CAP, fund_scheme_names=schemes)
# returns pd.DataFrame -> ["fund_name", "scheme_name", "bucket", "return_contribution", "residual_return_contribution"]
```

| `MFBucketCategory` | Buckets |
| --- | --- |
| `MARKET_CAP` | Large, Mid and Small Cap, and `Non-Equity` |
| `SECTOR` | GICS sectors, and `Non-Equity` |
| `FINANCIAL_TYPE` | Common Stock, Cash, Debt, REITs, ... |
| `IPO` | Whether the stock is within 21 days of listing |
| `EARNINGS_WINDOW` | Whether the stock is within 5 days of its results |

`return_contribution` adds up to the total return across a category's buckets; `residual_return_contribution` is the stock-specific part of it.

#### `get_brinson_attribution(start_date, end_date, category, fund_scheme_names=None)`

Splits each scheme's active return into the effect of over / underweighting buckets (allocation), of the stocks picked within them (selection), and of the two together (interaction). There is one row per scheme, for the whole category rather than per bucket.

```python
mfm.get_brinson_attribution(start_date=sdate, end_date=edate, category=MFBucketCategory.SECTOR, fund_scheme_names=schemes)
# returns pd.DataFrame -> ["fund_name", "scheme_name", "allocation_effect", "selection_effect", "interaction_effect"]
```

The factor contribution, bucket contribution and Brinson methods leave out schemes without analytics on the window's first business day.

### AUM and flows

#### `get_aum_flows(dates, metrics=None, fund_scheme_names=None)`

```python
mfm.get_aum_flows(dates=[edate], metrics=["aum", "net_flow"], fund_scheme_names=schemes)
# returns pd.DataFrame -> ["datetime", "fund_name", "scheme_name", "aum", "net_flow"]
```

| Metric | Unit | Description |
| --- | --- | --- |
| `aum` | INR crores | AUM: the month end holdings' value. |
| `nav_return_month` | decimal | The month's NAV return (the first available Growth plan). |
| `net_flow` | decimal | Net flow of the month over the AUM before. |
| `flow_anomaly` | flag | 1 when the month's flow is not a real flow (merger, data break). |
| `category_aum_share` | decimal | Share of its category's AUM. |
| `amc_aum` | INR crores | The fund house's active schemes' AUM. |
| `amc_mandates` | count | The fund house's active schemes. |
| `amc_aum_hhi` | ratio | Herfindahl of the fund house's AUM across its active schemes. |

`net_flow` is the change in AUM not explained by the NAV return, so IDCW payouts count as outflows. Drop rows with `flow_anomaly` set before analysing flows.

### Holdings snapshot

#### `get_holdings_snapshot(dates, metrics=None, fund_scheme_names=None)`

```python
mfm.get_holdings_snapshot(dates=[edate], metrics=["active_share", "num_stocks_held", "liquidity_days"], fund_scheme_names=schemes)
# returns pd.DataFrame -> ["datetime", "fund_name", "scheme_name", "active_share", "num_stocks_held", "liquidity_days"]
```

| Metric | Unit | Description |
| --- | --- | --- |
| `num_stocks_held` | count | Stocks in the month end holdings. |
| `active_share` | decimal | Half the sum of \|fund - benchmark\| stock weights (the fund's stocks weighted to 1). |
| `active_share_nav` | decimal | Active share on NAV weights, cash and other holdings counted as active. |
| `active_top10_share` | decimal | The 10 largest \|active weights\| over all \|active weights\|. |
| `effective_stocks` | count | Effective number of stocks: 1 / sum of squared weights. |
| `effective_overweights` | ratio | log(1 + effective number of overweight bets). |
| `effective_overweights_srisk` | ratio | log(1 + effective number of overweights weighted by specific risk). |
| `active_weight_hhi` | ratio | Herfindahl of the \|active weights\|. |
| `idio_top5_share` | decimal | Share of the active stock specific variance in its 5 largest contributors. |
| `idio_effective_bets` | count | Effective number of independent stock specific bets. |
| `sector_top3_weight` | decimal | Weight of the 3 largest sectors. |
| `cash_allocation` | decimal | 1 - weight in stocks, foreign equity, REITs and InvITs (cash). |
| `non_equity_bet` | decimal | How much more of the fund is out of the market than its benchmark. |
| `equity_weight` | decimal | Weight in domestic equity. |
| `foreign_equity_weight` | decimal | Weight in foreign equity. |
| `reit_invit_weight` | decimal | Weight in REITs and InvITs. |
| `futures_weight` | decimal | Weight in futures. |
| `mf_units_weight` | decimal | Weight in other funds' units and ETFs. |
| `debt_weight` | decimal | Weight in debt securities. |
| `commodities_weight` | decimal | Weight in commodities (gold, silver). |
| `cash_weight` | decimal | Weight in cash, repo, net current assets and other holdings. |
| `liquidity_days` | days | Weighted mean days to sell the stocks at 10% of 90 day ADTV. |
| `liquidity_days_p90` | days | 90th percentile (by weight) of days to sell. |
| `liquidity_share_over_10d` | decimal | Stock weight needing more than 10 days to sell. |
| `illiquid_stock_share` | decimal | Stock weight in stocks with ADTV under Rs 50 mn. |
| `liquidatable_share_1d` | decimal | Share of the stock book sellable in a day. |
| `liquidatable_share_5d` | decimal | Share of the stock book sellable in 5 days. |
| `liquidatable_share_20d` | decimal | Share of the stock book sellable in 20 days. |
| `liquidity_adjusted_aum` | log | log(AUM / weighted ADTV of the holdings). |
| `portfolio_log_adv` | ratio | Weighted log(1 + ADTV) of the holdings. |
| `ownership_wavg` | decimal | Weighted mean share of its stocks' market cap the scheme owns. |
| `ownership_max` | decimal | Largest share of a stock's market cap the scheme owns. |
| `amc_ownership_max` | decimal | Largest share of a stock's market cap the fund house owns. |
| `mf_ownership` | decimal | Weighted mean share of its stocks owned by all MFs. |
| `crowding_popularity` | decimal | Weighted share of other active equity schemes holding its stocks. |
| `crowding_overweight` | decimal | Overweight weighted share of other schemes also overweight. |
| `peer_overlap_amc` | decimal | Mean holdings overlap with the fund house's other schemes. |
| `peer_overlap_category` | decimal | Mean holdings overlap with other fund houses' schemes in its category. |
| `peer_overlap_max` | decimal | Overlap with its closest peer scheme. |
| `herding_exposure` | decimal | Active weights in the stocks MFs were net buying. |
| `traded_weight` | decimal | One-way traded weight to reach the month end holdings. |
| `new_buys` | count | Stocks newly bought in the month. |
| `exits` | count | Stocks fully sold in the month. |
| `adds` | count | Stocks added to in the month. |
| `trims` | count | Stocks trimmed in the month. |
| `new_buy_weight` | decimal | Weight of the new buys. |
| `exit_weight` | decimal | Weight of the exits before they were sold. |
| `ipo_weight` | decimal | Weight in stocks listed in the month. |
| `flow_pressure_days` | days | \|Net flow\| x liquidity days. |
| `flow_induced_pressure` | decimal | Other schemes' flow driven trading in its stocks, over their market cap. |
| `amc_liquidity_days` | days | Days to sell the fund house's combined stock positions. |

Ownership, liquidity and trading metrics need stock holdings, active share needs a benchmark with constituents, and the peer overlap and crowding metrics cover active equity schemes only.

### Manager skill and behaviour

#### `get_manager_skill(dates, metrics=None, fund_scheme_names=None)`

How well the manager picks stocks, trades and times the market.

```python
mfm.get_manager_skill(dates=[edate], metrics=["trade_skill_1y", "stock_selection_1m"], fund_scheme_names=schemes)
# returns pd.DataFrame -> ["datetime", "fund_name", "scheme_name", "trade_skill_1y", "stock_selection_1m"]
```

Because each metric reads the latest month end already scored, metrics with different scoring periods in one row can refer to different month ends.

| Metric | Unit | Description | Scored over |
| --- | --- | --- | --- |
| `trade_contribution` | decimal | Trades x next month residual returns (sum of c x e). | the month after the month end |
| `trade_traded` | decimal | Weight traded (sum of \|c\|). | the month after the month end |
| `monthly_trade_skill` | decimal | Next month residual return per unit traded. | the month after the month end |
| `trade_net_1m` | decimal | Buys' less sells' residual return the month after. | the month after the month end |
| `trade_net_3m` | decimal | Buys' less sells' residual return the 3 months after. | the 3 months after the month end |
| `buy_skill` | decimal | Buys' weighted residual return the month after. | the month after the month end |
| `sell_skill` | decimal | Sells' weighted residual return the month after (lower is better). | the month after the month end |
| `trade_hit_rate` | decimal | Traded weight that moved the right way. | the month after the month end |
| `stock_selection_1m` | decimal | Active weights x next month residual returns. | the month after the month end |
| `stock_selection_3m` | decimal | Active weights x next 3 months' residual returns. | the 3 months after the month end |
| `stock_selection_6m` | decimal | Active weights x next 6 months' residual returns. | the 6 months after the month end |
| `sizing_skill` | ratio | Rank correlation of active weights with next month returns. | the month after the month end |
| `loser_avoidance` | decimal | Underweight in the benchmark's worst decile next month. | the month after the month end |
| `earnings_window_skill` | decimal | Active weights x residual returns around next month's results (+-7 days). | the month after the month end and 7 days |
| `earnings_window_skill_1d` | decimal | Active weights x residual returns around next month's results (+-1 day). | the month after the month end and 1 day |
| `market_timing_return` | decimal | Change in active market exposure x next month's market return. | the month after the month end |
| `market_timing_hit` | flag | 1 when the active market exposure moved the market's way. | the month after the month end |
| `style_timing` | decimal | Change in active style exposures x next month's style returns. | the month after the month end |
| `trade_skill_1y` | decimal | Trade skill: sum of trade contributions / sum traded over 12 matured months. | the 12 months to the latest month end |
| `trade_skill_3y` | decimal | Trade skill over 36 matured months. | the 36 months to the latest month end |
| `trade_skill_consistency_12m` | ratio | Mean / sd of the monthly trade skill. | the 12 months to the latest month end |
| `trade_skill_downside_12m` | ratio | Mean monthly trade skill over its loss root mean square. | the 12 months to the latest month end |
| `trade_skill_trend_12m` | decimal | Last 6 months' trade skill less the 6 before. | the 12 months to the latest month end |
| `trade_skill_shrunk_1y` | decimal | Trade skill shrunk to its category mean by traded weight. | the 12 months to the latest month end |
| `selection_1m_mean_1y` | decimal | Mean monthly stock selection over 12 months. | the 12 months to the latest month end |
| `down_market_selection_36m` | decimal | Mean stock selection in the down market months of the last 36. | the 36 months to the latest month end |
| `regime_min_selection_36m` | decimal | The lower of the up and down market mean stock selection over 36 months. | the 36 months to the latest month end |
| `category_q1_share_36m` | decimal | Share of the last 36 month ends in the category's top quartile of 1Y return. | the 36 months to the latest month end |
| `amc_consistency_3y` | decimal | Share of the last 3 years the fund house's other schemes beat their benchmarks. | the 36 months to the latest month end |

#### `get_manager_behaviour(dates, metrics=None, fund_scheme_names=None)`

How the manager runs the portfolio: window dressing, imitation of peers, persistence of bets, turnover and style drift.

```python
mfm.get_manager_behaviour(dates=[edate], metrics=["holding_period", "style_drift_12m"], fund_scheme_names=schemes)
# returns pd.DataFrame -> ["datetime", "fund_name", "scheme_name", "holding_period", "style_drift_12m"]
```

| Metric | Unit | Description |
| --- | --- | --- |
| `window_dressing` | ratio | Category rank of the month end holdings' month return less that of the NAV's. |
| `return_gap` | decimal | NAV return less the holdings' return in the month. |
| `peer_imitation` | ratio | Correlation of its trades with other fund houses' trades a month before. |
| `active_weight_correlation_12m` | ratio | Correlation of active weights with a year before. |
| `top_overweight_persistence_12m` | decimal | Share of the top 10 overweights that were top 10 a year before. |
| `holding_period` | months | Weighted months the current stocks have been held. |
| `active_idio_vol_monthly` | decimal | Active stock specific volatility (monthly). |
| `turnover_stability_12m` | ratio | Turnover stability: sd / mean of the monthly traded weight over 12 months. |
| `window_dressing_12m` | ratio | Mean window dressing of months m-13..m-2. |
| `ipo_intensity_12m` | decimal | Mean weight in newly listed stocks over months m-13..m-2. |
| `style_drift_6m` | decimal | Root mean square change of the active style exposures over 6 months. |
| `style_drift_12m` | decimal | Root mean square change of the active style exposures over 12 months. |
| `skill_weighted_consensus` | decimal | Agreement of its active weights with skilled peers' (other fund houses). |

### Positions

#### `get_positions(dates, fund_scheme_names=None)`

Each scheme's holdings as known on each date, one row per security. `MFData.get_holdings` instead takes month-end dates and returns that month's disclosure, whether or not it was out yet.

```python
mfm.get_positions(dates=[edate], fund_scheme_names=schemes)
# returns pd.DataFrame -> ["datetime", "fund_name", "scheme_name", "msymbol_ukey", "financial_type_name", "portfolio_weight",
#                          "benchmark_weight", "active_weight", "trade_weight", "sector", "market_cap_bucket"]
```

`trade_weight` is the change in weight from buying (positive) or selling (negative) since the previous month end, after allowing for price moves.

### Age and expense ratios

#### `get_scheme_age(dates, fund_scheme_names=None)`

The age in years of each scheme (`scheme_tenure`) and of its fund house (`fund_tenure`, from its first scheme), on any date.

```python
mfm.get_scheme_age(dates=[edate], fund_scheme_names=schemes)
# returns pd.DataFrame -> ["datetime", "fund_name", "scheme_name", "scheme_tenure", "fund_tenure"]
```

#### `get_expense_ratios(dates, metrics=None, fund_scheme_names=None)`

```python
mfm.get_expense_ratios(dates=[edate], fund_scheme_names=schemes)
# returns pd.DataFrame -> ["datetime", "fund_name", "scheme_name", "mf_expense_ratio_direct", "mf_expense_ratio_regular",
#                          "mf_base_expense_ratio_direct", "mf_base_expense_ratio_regular"]
```

| Metric | Unit | Description |
| --- | --- | --- |
| `mf_expense_ratio_direct` | percent | AMFI Total TER of the Direct plan (from 2020). |
| `mf_expense_ratio_regular` | percent | AMFI Total TER of the Regular plan (from 2020). |
| `mf_base_expense_ratio_direct` | percent | AMFI base expense ratio of the Direct plan (from 2020). |
| `mf_base_expense_ratio_regular` | percent | AMFI base expense ratio of the Regular plan (from 2020). |

These are in **percent** (`0.52` = 0.52% a year), whereas `MFData.get_expense_ratio_data` returns fractions.

---

## OptionsData

End-of-day analytics for every NSE equity option (index and stock options) from 1 Jan 2012: implied volatility, greeks, forwards, option chains, volatility smiles, per-expiry and per-underlying volatility metrics (ATM and delta volatilities, skew, a VIX-style model-free volatility, term structure, realized volatility, open interest, put-call ratios, max pain), the volatility rank, and the greeks of a portfolio of options positions.

Use it to screen underlyings on implied volatility, skew or IV rank, to build volatility time series, to read an expiry's chain or smile on any past date, and to value and risk-manage options positions in a backtest, including positions in contracts that did not trade on a date.

Everything is precomputed for every trading day, so calls are fast and return the same numbers every time.

```python
import pandas as pd
from mtech import OptionsData, DateTime
from mtech import columns as col
from mtech.enums import OptionType

od   = OptionsData()
date = DateTime("20261127")
```

### Methods at a glance

| Method | One row per | Use it for |
| ------ | ----------- | ---------- |
| [`get_interest_rate(date_times)`](#get_interest_ratedate_times) | date | The rate NSE Clearing prices options with |
| [`get_forwards(date_times, underlyings=None)`](#get_forwardsdate_times-underlyingsnone) | date × underlying × expiry | Each expiry's forward price, time to expiry, discount factor, implied dividend yield |
| [`get_contracts(date_times, underlyings=None, expiries=None, option_types=None)`](#get_contractsdate_times-underlyingsnone-expiriesnone-option_typesnone) | date × contract that traded | Implied volatility, greeks, probabilities, cash greeks per lot |
| [`get_contract_analytics(date_times, ukeys)`](#get_contract_analyticsdate_times-ukeys) | date × contract (traded or not) | The same for given contracts, untraded ones priced on the smile |
| [`get_option_chain(date, underlying, expiry)`](#get_option_chaindate-underlying-expiry) | strike | An expiry's calls and puts side by side |
| [`get_smile(date, underlying, expiry)`](#get_smiledate-underlying-expiry) | strike on the smile | An expiry's volatility smile |
| [`get_expiry_metrics(date_times, underlyings=None)`](#get_expiry_metricsdate_times-underlyingsnone) | date × underlying × expiry | ATM / delta volatilities, skew, model-free volatility, expected move, open interest, max pain |
| [`get_underlying_metrics(date_times, underlyings=None)`](#get_underlying_metricsdate_times-underlyingsnone) | date × underlying | 30 / 60 / 90-day volatilities, VIX-style volatility, term structure, realized volatility |
| [`get_volatility_rank(date_times, underlyings=None)`](#get_volatility_rankdate_times-underlyingsnone) | date × underlying | 30-day volatility's 1-year rank and percentile |
| [`get_position_greeks(date, positions)`](#get_position_greeksdate-positions) | position | A portfolio's options positions' value and greeks |
| [`get_portfolio_greeks(date, positions)`](#get_portfolio_greeksdate-positions) | underlying, plus a total | The same summed per underlying and for the portfolio |

`MarketData.get_options_chain` gives the raw bhavcopy prices of options; `OptionsData` adds the analytics on top. `OptionsMargin` gives the exchange margin of the same positions.

### Inputs

- **Dates.** `date` is a `DateTime`, `date_times` a `List[DateTime]`. Data starts on **1 Jan 2012**. These raise a `ValueError` naming the bad dates:
  - a date before 1 Jan 2012
  - a date after today
  - a weekend or exchange holiday, including inside a list (pass trading days, e.g. from `DateUtils`)
  - today, before the day's data is in (it is added each evening, once NSE publishes its end-of-day files)
- **Underlyings** are NSE symbols as of the date, e.g. `"NIFTY"`, `"BANKNIFTY"`, `"FINNIFTY"`, `"RELIANCE"`, `"M&M"`. A symbol NSE has since renamed is written as it was on the date. `None` means every underlying.
- **Expiries** are a `DateTime`, a `"YYYYMMDD"` string or a `YYYYMMDD` integer. Get an underlying's expiries on a date from `get_forwards` (one row per expiry).
- **Option types** are `"CE"` / `"PE"`, or `OptionType.CALL` / `OptionType.PUT`.
- **Positions** (`get_position_greeks`, `get_portfolio_greeks`) are a DataFrame with `"msymbol_ukey"` and `"quantity"`. Quantity is in signed units of the underlying (lots × lot size; negative = short). Find a contract's ukey with `get_contracts`, which gives `exchange_symbol` (e.g. `"NIFTY29DEC2627000CE"`), `msymbol_ukey` and `lot_size`.

### How it is computed

All prices are end of day:

- **Option and futures closes:** NSE's F&O bhavcopy.
- **Underlying price:** NSE Clearing's end-of-day SPAN risk-parameter file (the same file `OptionsMargin` uses). For an index this is the index close; for a stock, its closing price.

Time to expiry is calendar days to the expiry divided by 365 (as in NSE's SPAN file): from one day's close to the expiry day's close.

#### 1. Interest rate

NSE Clearing prices options at a rate it does not publish exactly. The SPAN file's rate field is rounded to the percent (e.g. 7%), while its option deltas are priced at the actual rate (e.g. 5.5%). The rate is recovered from those deltas:

- NSE's delta is the Black-Scholes N(d1), so each call's delta, volatility, strike and time give a rate.
- The rate used is the median over all calls with a delta between 0.2 and 0.8 and at least 7 days to expiry (about 25,000–29,000 contracts a day, recently), rounded to 0.01%.
- If fewer than 20 calls give a rate, or their rates spread by more than 0.2% (10th to 90th percentile), the file's rate field is used (`interest_rate_source = "span_file"`).

#### 2. Forward price

Each expiry has one forward price: the market's price for the underlying at expiry. It carries dividends and the futures basis, so the options are priced consistently with futures. It is taken from the first of these that is available and plausible:

| `forward_source` | Forward | Used when |
| ---------------- | ------- | --------- |
| `futures` | The close of the future of the same expiry | The future traded (monthly expiries of every underlying) |
| `parity`  | Put-call parity: median of `K + (C − P) / DF` over the 3 strikes nearest the money with both options traded | No traded future (e.g. NIFTY weekly expiries, long-dated index options) |
| `carry`   | `S × e^(rT)`, the underlying carried at the interest rate with no dividends | Neither of the above |

A futures or parity forward is used only if it is within `max(3%, 10% × T)` of the carry forward (in log terms). Outside that, the price is likely stale or a bad print, and the next source is used.

From the forward, `implied_carry = ln(F/S) / T` and `implied_dividend_yield = interest_rate − implied_carry`. Both are null for `carry` forwards.

#### 3. Pricing model

Generalised Black-Scholes (Black-Scholes-Merton with a cost of carry `b`) on the expiry's forward, with `b = ln(F/S) / T`:

```
d1 = (ln(S/K) + (b + σ²/2) T) / (σ √T),   d2 = d1 − σ √T
call = S e^((b−r)T) N(d1) − K e^(−rT) N(d2)
put  = K e^(−rT) N(−d2) − S e^((b−r)T) N(−d1)
```

This makes the model forward equal the market forward. The greeks are with respect to the underlying's price `S`: delta is the number of units of the stock or index that hedge one unit of the option. NSE's options are European, so this model is exact apart from the volatility.

#### 4. Implied volatility

Each traded option's `implied_volatility` is solved from its close. The solver works between 0.1% and 500% volatility, to a price error below 1e-10. A close that cannot give a volatility leaves `implied_volatility` null, with the reason in `iv_status`:

| `iv_status` | Meaning |
| ----------- | ------- |
| `valid` | Solved |
| `expiry_day` | The option expires on the date: no time left, its close is its settlement value |
| `invalid_input` | A missing or zero price, strike, underlying price or forward |
| `below_intrinsic` | The close is below the option's no-arbitrage minimum (its discounted intrinsic value against the forward). This is common for deep in-the-money options that last traded earlier in the day |
| `above_upper_bound` | The close is above the no-arbitrage maximum (the discounted forward for a call, the discounted strike for a put) |
| `below_min_volatility` / `above_max_volatility` | The close needs a volatility outside the solver's range |

#### 5. Model volatility and the smile

The greeks and theoretical price need a volatility for every contract, including those whose close is stale or did not solve. `model_volatility` is:

| `volatility_source` | `model_volatility` |
| ------------------- | ------------------ |
| `implied` | The option's own implied volatility: it traded and its close solved |
| `smile`   | The expiry's **smile** at the option's strike: the option did not trade on the date, or its close did not solve |
| `none`    | The expiry has no smile; the option's greeks and theoretical price are null |

An expiry's smile is made of its out-of-the-money options that meet all of these:

- they traded on the date
- they have a valid implied volatility
- calls at or above the forward, puts below it
- a close of at least ₹0.10 (two ticks; a close at the minimum tick says little about volatility)

The smile is interpolated linearly in log-moneyness `ln(K/F)`, and held flat beyond its first and last strikes. A deep in-the-money call whose close is stale therefore gets the volatility of the out-of-the-money put at the same strike. That is the same volatility by put-call parity, and much better measured.

#### 6. Greeks and their units

| Greek | Meaning | Unit |
| ----- | ------- | ---- |
| `delta` | Change in price per ₹1 move in the underlying | per ₹1 of `S` |
| `gamma` | Change in delta per ₹1 move | per ₹1 of `S` |
| `vega` | Change in price for a 1 volatility point rise (0.01) | ₹ per vol point |
| `theta` | Change in price as one calendar day passes | ₹ per day (negative = decay) |
| `rho` | Change in price for a 1 percentage point rise in the rate, with the dividend yield fixed | ₹ per 1% |
| `vanna` | Change in delta per vol point | per vol point |
| `volga` | Change in vega per vol point | ₹ per vol point² |
| `charm` | Change in delta per day | per day |
| `veta` | Change in vega per day | ₹ per vol point per day |
| `speed` | Change in gamma per ₹1 move | per ₹1² |
| `zomma` | Change in gamma per vol point | per vol point |
| `color` | Change in gamma per day | per day |
| `dual_delta` | Change in price per ₹1 change in the strike | per ₹1 of `K` |
| `dual_gamma` | Change in dual delta per ₹1 change in the strike (the discounted risk-neutral density at `K`) | per ₹1 of `K` |

All are per **one unit** of the underlying, at `model_volatility`. Also given per contract:

| Column | Meaning |
| ------ | ------- |
| `theoretical_price` | The model price at `model_volatility`; equals the close for a contract with `volatility_source = "implied"` |
| `elasticity` | % change in the option price per 1% move in the underlying (`delta × S / price`) |
| `probability_itm` | Risk-neutral probability of expiring in the money (`N(d2)` for a call, `N(−d2)` for a put) |
| `probability_touch` | Risk-neutral probability of the underlying touching the strike before expiry |
| `breakeven_price` | Strike + close (call), strike − close (put) |
| `intrinsic_value`, `time_value` | Intrinsic value against the underlying's price, and close − intrinsic value |
| `moneyness`, `log_moneyness` | `K / F` and `ln(K / F)` |
| `standardized_moneyness` | `ln(K/F) / (σ √T)`: distance from the forward in standard deviations to expiry |

**Cash greeks**, in ₹ for **one lot** in `get_contracts` and `get_contract_analytics`, and for the position in `get_position_greeks`:

| Column | Formula | Meaning |
| ------ | ------- | ------- |
| `cash_delta` | `delta × S × quantity` | The value of the underlying the position moves like |
| `cash_gamma` | `gamma × S² × 0.01 × quantity` | Change in `cash_delta` for a 1% move in the underlying |
| `cash_vega` | `vega × quantity` | P&L for a 1 volatility point rise |
| `cash_theta` | `theta × quantity` | P&L from one calendar day passing |

#### 7. Expiry metrics

Per underlying and expiry, from the smile in step 5:

- **ATM volatility** (`atm_iv`): the smile at the forward (log-moneyness 0). If the smile does not span the forward, the nearest strike's volatility is used when it is within 2% of the forward.
- **Delta volatilities** (`iv_25d_call`, `iv_25d_put`, `iv_10d_call`, `iv_10d_put`): the smile at a forward delta of ±0.25 and ±0.10 (call `N(d1)`, put `N(d1) − 1`). They are interpolated on the smile's own deltas and never extrapolated: null when the smile does not reach that delta.
- **Risk reversal** = call − put volatility at the same delta (negative when puts are dearer, the usual equity skew). **Butterfly** = (call + put) / 2 − ATM: the smile's curvature.
- **Model-free volatility** (`model_free_volatility`): the expiry's variance-swap volatility, using the CBOE VIX white paper's method, which NSE also uses for India VIX. It is computed on the out-of-the-money closes:
  `σ² = (2/T) e^(rT) Σ (ΔK / K²) Q(K) − (1/T) (F/K₀ − 1)²`
  `K₀` is the highest strike at or below the forward, and `Q` is the put close below it, the call close above it and their average at `K₀`.
  - Bad prints are left out. These are closes that break no-arbitrage ordering: a call's price must fall as the strike rises, and a put's must rise. Each side keeps the run of correctly ordered prices with the most trades.
  - It needs at least 6 strikes, with 2 on each side of the forward; otherwise it is null.
- **Expected move** = `F × atm_iv × √T` (one standard deviation to expiry); `expected_move_pct` is the same as a fraction of the forward.
- **ATM straddle** (`atm_straddle_price`) = call close + put close at the strike nearest the forward with both traded.
- **Open interest and volume** by side, in units (`call_open_interest`, `put_open_interest`, `call_volume`, `put_volume`). Their ratios are `put_call_oi_ratio` and `put_call_volume_ratio`.
- **Max pain** (`max_pain_strike`): the settlement strike at which option holders' total payout on the open interest would be smallest.
- The smile metrics need at least 3 options on the smile (`num_smile_points`); otherwise they are null. On an expiry's last day only open interest, volume and max pain are given.

#### 8. Underlying metrics

Per underlying, over its expiries with at least 3 days left:

- **Constant-maturity volatilities** (`atm_iv_30d`, `atm_iv_60d`, `atm_iv_90d`):
  - ATM volatilities interpolated linearly in total variance (`σ² × days`) between the expiries either side of 30, 60 and 90 calendar days.
  - Below the first expiry, that expiry's ATM volatility is used. Beyond the last expiry, the value is null: it is never extrapolated.
- **30-day skew** (`risk_reversal_25d_30d`, `butterfly_25d_30d`): the expiries' 25-delta risk reversal and butterfly, interpolated linearly to 30 days.
- **VIX-style volatility** (`model_free_volatility_30d`): India VIX's method applied to closing prices.
  - It interpolates the model-free variance of the first two **monthly** expiries (those with a future) with at least 3 days left, linearly in total variance, to 30 days.
  - **Accuracy:** NIFTY's value has been checked against NSE's India VIX on 3,678 trading days from 2012 to 2026 (NSE computes India VIX from bid/ask quotes, not closes). Correlation 0.9987; median difference 0.1 volatility points; 90% of days within 0.4 points and 99% within 1.5.
- **Term structure slope** = `atm_iv_90d − atm_iv_30d` (positive = upward sloping, the usual shape; negative in stress).
- **Realized volatility** (`realized_volatility_20d`, `realized_volatility_60d`):
  - The standard deviation of the underlying's daily close-to-close returns over the last 20 / 60 trading days, annualised by √252.
  - Returns are adjusted for splits, bonuses and other corporate actions. Null with fewer than 80% of the window's returns.
- **IV − RV spread** (`iv_rv_spread`) = `atm_iv_30d − realized_volatility_20d`: the volatility risk premium.
- Open interest and volume summed over all expiries, with their put-call ratios.

#### 9. Volatility rank

For each underlying and date, over the 252 trading days up to and including the date, using `atm_iv_30d`:

- `iv_rank_1y = (today − min) / (max − min)`
- `iv_percentile_1y` = the fraction of those days with a volatility at or below today's

Only past values are used, so a backtest sees no future information. Both are null with fewer than 126 days of history (`num_observations`); dates in 2012 have shorter windows, since the data starts in 2012.

#### 10. Data quality

A value that cannot be computed is null, with the reason in a status column (`iv_status`, `volatility_source`, `forward_source`, `interest_rate_source`). It is never a number computed from a stale or arbitrage-violating price.

Every day's data is checked when it is built:

- implied volatilities lie in the solver's range, and only `valid` ones are set
- re-pricing at the implied volatility returns the close
- every modelled contract has a price and greeks, with the right signs (call delta ≥ 0, put delta ≤ 0, gamma and vega ≥ 0)
- probabilities lie between 0 and 1, and there are no infinities
- the day's SPAN file is that day's and not the previous day's

The full history from 2012 has also been checked:

- every contract in NSE's bhavcopy is present
- the greeks match an independent implementation
- NIFTY's VIX-style volatility tracks India VIX (see [step 8](#8-underlying-metrics))

### Methods

#### `get_interest_rate(date_times)`

The interest rate NSE Clearing prices options with on each date. The same rate is used in all the analytics.

```python
df = od.get_interest_rate(date_times=[DateTime("20200312"), date])
# returns pd.DataFrame -> ["datetime", "interest_rate", "interest_rate_source", "span_interest_rate", "num_observations"]
#    datetime  interest_rate interest_rate_source  span_interest_rate  num_observations
# 0  20200312         0.0573           span_delta                0.06           25292.0
# 1  20261127         0.0550           span_delta                0.07           28964.0
```

| Column | Meaning |
| ------ | ------- |
| `interest_rate` | The rate, a decimal per annum, continuously compounded (0.055 = 5.5%) |
| `interest_rate_source` | `"span_delta"` (recovered from the SPAN file's deltas) or `"span_file"` (the file's rate field); see `InterestRateSource` |
| `span_interest_rate` | The SPAN file's rate field, rounded to the percent |
| `num_observations` | Number of call options the rate was recovered from |

---

#### `get_forwards(date_times, underlyings=None)`

Each expiry's forward price, time to expiry and discount factor on each date, for the given underlyings (all if `None`). It is also the way to list an underlying's expiries on a date.

```python
df = od.get_forwards(date_times=[date], underlyings=["NIFTY", "RELIANCE"])
# returns pd.DataFrame -> ["datetime", "underlying_exchange_symbol", "expiration_date", "underlying_msymbol_ukey",
#                          "days_to_expiry", "time_to_expiry", "interest_rate", "discount_factor", "underlying_price",
#                          "has_futures", "futures_price", "parity_forward_price", "forward_price", "forward_source",
#                          "implied_carry", "implied_dividend_yield"]
#    datetime underlying_exchange_symbol expiration_date  days_to_expiry  underlying_price  has_futures  futures_price  parity_forward_price  forward_price forward_source  implied_dividend_yield
# 0  20261127                      NIFTY        20261201             4.0          25607.20        False            NaN          25588.763101   25588.763101         parity                0.120723
# 4  20261127                      NIFTY        20261229            32.0          25607.20         True        25699.3          25693.820274   25699.300000        futures                0.014049
# 15 20261127                   RELIANCE        20261229            32.0           1382.59         True         1386.6           1386.684049    1386.600000        futures                0.021966
```

| Column | Meaning |
| ------ | ------- |
| `days_to_expiry`, `time_to_expiry` | Calendar days to expiry, and the same in years (days / 365) |
| `discount_factor` | `e^(−r T)` |
| `underlying_price` | The underlying's close (from the SPAN file) |
| `has_futures` | Whether a future of this expiry is listed (monthly expiries); `futures_price` is its close, null if it did not trade |
| `parity_forward_price` | The put-call parity forward, null if no strike had both options traded |
| `forward_price`, `forward_source` | The forward used everywhere, and where it came from (`"futures"`, `"parity"` or `"carry"`; see `ForwardSource`) |
| `implied_carry`, `implied_dividend_yield` | `ln(F/S) / T` and `interest_rate − implied_carry`. They are annualised, and null for `"carry"` forwards. On a short expiry they also carry the futures basis, so they can be noisy |

---

#### `get_contracts(date_times, underlyings=None, expiries=None, option_types=None)`

Every option contract that traded on each date, with its full analytics. Filter by underlyings, expiries and option types (each `None` = all). Rows are ordered by date, underlying, expiry, option type and strike.

```python
calls = od.get_contracts(date_times=[date], underlyings=["NIFTY"], expiries=["20261229"], option_types=[OptionType.CALL])
# returns pd.DataFrame -> 51 columns:
#   identity:  "datetime", "msymbol_ukey", "exchange_symbol", "underlying_exchange_symbol", "underlying_msymbol_ukey",
#              "expiration_date", "option_type", "strike_price", "lot_size"
#   market:    "close_price", "open_interest", "volume_shs", "num_trades", "is_traded"
#   inputs:    "underlying_price", "forward_price", "days_to_expiry", "time_to_expiry", "interest_rate"
#   moneyness: "moneyness", "log_moneyness", "standardized_moneyness", "intrinsic_value", "time_value"
#   volatility:"implied_volatility", "iv_status", "model_volatility", "volatility_source", "theoretical_price"
#   greeks:    "delta", "gamma", "vega", "theta", "rho", "vanna", "volga", "charm", "veta", "speed", "zomma", "color",
#              "dual_delta", "dual_gamma"
#   other:     "elasticity", "probability_itm", "probability_touch", "breakeven_price"
#   per lot:   "cash_delta", "cash_gamma", "cash_vega", "cash_theta"

calls[calls[col.STRIKE_PRICE].isin([25000, 25700, 27000])][
    ["exchange_symbol", "close_price", "implied_volatility", "iv_status", "delta", "gamma", "vega", "theta", "cash_delta"]]
#         exchange_symbol  close_price  implied_volatility iv_status     delta     gamma       vega     theta    cash_delta
# 57  NIFTY29DEC2625000CE       864.30            0.144187     valid  0.746867  0.000292  24.176972 -7.462360  1.243136e+06
# 71  NIFTY29DEC2625700CE       422.35            0.139923     valid  0.507376  0.000375  30.204971 -7.997744  8.445111e+05
# 97  NIFTY29DEC2627000CE        64.30            0.141445     valid  0.123290  0.000190  15.452638 -3.759669  2.052116e+05
```

`open_interest` and `volume_shs` are in units (shares or index units), not lots. `num_trades` is the number of trades on the day. NSE lists only the contracts that traded, so every row has `is_traded = True`. Use `get_contract_analytics` for contracts that did not trade.

---

#### `get_contract_analytics(date_times, ukeys)`

The analytics of the given contracts on each date, **whether they traded or not**: what a backtest holding a contract needs every day until expiry.

- A contract that traded gets the same row as in `get_contracts`.
- A contract that did not trade is priced on its expiry's smile and forward that day: `is_traded = False`, `close_price` null, `volatility_source = "smile"`. Its `theoretical_price` is the price to mark it at.
- A date after the contract's expiry, or before it was listed, has no row.
- A ukey that is not an NSE option raises a `ValueError`.

```python
# NIFTY 29-Dec-2026 26650 PE: traded on 20 Nov, not on 27 Nov
df = od.get_contract_analytics(date_times=[DateTime("20261120"), date], ukeys=[1893105])
# returns pd.DataFrame -> the same 51 columns as get_contracts
df[["datetime", "exchange_symbol", "is_traded", "close_price", "implied_volatility", "model_volatility",
    "volatility_source", "theoretical_price", "delta"]]
#    datetime      exchange_symbol  is_traded  close_price  implied_volatility  model_volatility volatility_source  theoretical_price     delta
# 0  20261120  NIFTY29DEC2626650PE       True        905.9            0.136222          0.136222           implied         905.900000 -0.722220
# 1  20261127  NIFTY29DEC2626650PE      False          NaN                 NaN          0.139257             smile        1057.776837 -0.804214
```

---

#### `get_option_chain(date, underlying, expiry)`

An expiry's traded calls and puts side by side: one row per strike, in ascending order. A side that did not trade at a strike is null. The result is empty if the expiry had no trades on the date.

```python
chain = od.get_option_chain(date=date, underlying="NIFTY", expiry="20261229")
# returns pd.DataFrame -> ["days_to_expiry", "underlying_price", "forward_price", "strike_price",
#     "ce_msymbol_ukey", "ce_close_price", "ce_implied_volatility", "ce_model_volatility", "ce_delta", "ce_gamma",
#     "ce_vega", "ce_theta", "ce_open_interest", "ce_volume_shs",
#     "pe_msymbol_ukey", "pe_close_price", "pe_implied_volatility", "pe_model_volatility", "pe_delta", "pe_gamma",
#     "pe_vega", "pe_theta", "pe_open_interest", "pe_volume_shs"]
chain[chain["strike_price"].isin([25500, 25700, 26000])][
    ["strike_price", "ce_close_price", "ce_implied_volatility", "ce_delta", "pe_close_price", "pe_implied_volatility", "pe_delta"]]
#      strike_price  ce_close_price  ce_implied_volatility  ce_delta  pe_close_price  pe_implied_volatility  pe_delta
# 101       25500.0          531.25               0.141146  0.581349          341.80               0.144152 -0.418761
# 105       25700.0          422.35               0.139923  0.507376          428.50               0.141729 -0.491283
# 111       26000.0          287.75               0.138404  0.395644          594.05               0.140817 -0.601114
```

The `ce_` / `pe_` columns are those of `get_contracts` for the call and the put at the strike.

---

#### `get_smile(date, underlying, expiry)`

An expiry's volatility smile: the options it is built from (see [How it is computed, step 5](#5-model-volatility-and-the-smile)), ordered by strike. Puts are below the forward and calls at or above it.

```python
smile = od.get_smile(date=date, underlying="NIFTY", expiry="20261229")
# returns pd.DataFrame -> ["strike_price", "option_type", "moneyness", "log_moneyness", "standardized_moneyness",
#                          "implied_volatility", "delta", "close_price"]
#    strike_price option_type  moneyness  log_moneyness  standardized_moneyness  implied_volatility     delta  close_price
# 0       12000.0          PE   0.466939      -0.761557               -2.968593            0.866410 -0.000977         1.90
# 1       13000.0          PE   0.505850      -0.681514               -2.936992            0.783689 -0.001131         2.00
# ...
```

Plot `implied_volatility` against `log_moneyness` or `delta` to see the skew.

---

#### `get_expiry_metrics(date_times, underlyings=None)`

One row per date, underlying and expiry, with the smile summary, model-free volatility, expected move, open interest and max pain. Definitions are in [step 7](#7-expiry-metrics).

```python
em = od.get_expiry_metrics(date_times=[date], underlyings=["NIFTY"])
# returns pd.DataFrame -> ["datetime", "underlying_exchange_symbol", "expiration_date", "underlying_msymbol_ukey",
#     "days_to_expiry", "time_to_expiry", "underlying_price", "forward_price", "has_futures", "num_smile_points",
#     "atm_iv", "iv_25d_call", "iv_25d_put", "iv_10d_call", "iv_10d_put", "risk_reversal_25d", "butterfly_25d",
#     "risk_reversal_10d", "butterfly_10d", "model_free_volatility", "expected_move", "expected_move_pct",
#     "atm_straddle_price", "call_open_interest", "put_open_interest", "call_volume", "put_volume",
#     "put_call_oi_ratio", "put_call_volume_ratio", "max_pain_strike"]
em[["expiration_date", "days_to_expiry", "atm_iv", "risk_reversal_25d", "butterfly_25d", "model_free_volatility",
    "expected_move", "atm_straddle_price", "put_call_oi_ratio", "max_pain_strike"]].head(5)
#   expiration_date  days_to_expiry    atm_iv  risk_reversal_25d  butterfly_25d  model_free_volatility  expected_move  atm_straddle_price  put_call_oi_ratio  max_pain_strike
# 0        20261201             4.0  0.136572           0.012471       0.002590               0.149549     365.841890              292.10           0.589784          25700.0
# 1        20261208            11.0  0.150044           0.001133       0.002263               0.159800     667.100941              531.50           0.882524          25700.0
# 2        20261215            18.0  0.151211          -0.006522       0.000793               0.157060     860.839071              685.40           0.589699          25800.0
# 3        20261222            25.0  0.146544          -0.006365       0.002303               0.153502     984.388912              782.65           0.921043          25700.0
# 4        20261229            32.0  0.139958          -0.010956       0.003403               0.162346    1064.998373              850.85           1.148692          25500.0
```

Far expiries with only a few trades have no smile (`num_smile_points` below 3), so their smile metrics are null.

---

#### `get_underlying_metrics(date_times, underlyings=None)`

One row per date and underlying: constant-maturity volatilities, 30-day skew, the VIX-style volatility, term structure, realized volatility and open interest. Definitions are in [step 8](#8-underlying-metrics). This is the method for volatility time series and cross-sectional screens.

```python
um = od.get_underlying_metrics(date_times=[date], underlyings=["NIFTY", "BANKNIFTY", "RELIANCE"])
# returns pd.DataFrame -> ["datetime", "underlying_exchange_symbol", "underlying_msymbol_ukey", "underlying_price",
#     "num_expiries", "atm_iv_30d", "atm_iv_60d", "atm_iv_90d", "risk_reversal_25d_30d", "butterfly_25d_30d",
#     "model_free_volatility_30d", "term_structure_slope", "realized_volatility_20d", "realized_volatility_60d",
#     "iv_rv_spread", "call_open_interest", "put_open_interest", "call_volume", "put_volume", "put_call_oi_ratio",
#     "put_call_volume_ratio"]
um[["underlying_exchange_symbol", "atm_iv_30d", "atm_iv_90d", "risk_reversal_25d_30d", "model_free_volatility_30d",
    "term_structure_slope", "realized_volatility_20d", "iv_rv_spread"]]
#   underlying_exchange_symbol  atm_iv_30d  atm_iv_90d  risk_reversal_25d_30d  model_free_volatility_30d  term_structure_slope  realized_volatility_20d  iv_rv_spread
# 0                  BANKNIFTY    0.168129    0.166356              -0.014422                   0.180989             -0.001773                 0.228513     -0.060384
# 1                      NIFTY    0.141554    0.145885              -0.009645                   0.164105              0.004330                 0.169645     -0.028091
# 2                   RELIANCE    0.238572         NaN              -0.025340                   0.253764                   NaN                 0.421296     -0.182724
```

A time series, e.g. NIFTY through the March 2020 crash:

```python
dates = [DateTime(d) for d in ["20200302", "20200309", "20200316", "20200323"]]
od.get_underlying_metrics(date_times=dates, underlyings=["NIFTY"])[
    ["datetime", "atm_iv_30d", "model_free_volatility_30d", "realized_volatility_20d"]]
#    datetime  atm_iv_30d  model_free_volatility_30d  realized_volatility_20d
# 0  20200302    0.237610                   0.259377                 0.205217
# 1  20200309    0.302753                   0.311635                 0.245978
# 2  20200316    0.695526                   0.603825                 0.459811
# 3  20200323    0.893755                   0.722475                 0.674476
```

`atm_iv_90d` is null when the underlying's last expiry is less than 90 days away. Most stocks list only three monthly expiries.

---

#### `get_volatility_rank(date_times, underlyings=None)`

The 30-day ATM volatility's rank and percentile over the past year, for each date and underlying. Definitions are in [step 9](#9-volatility-rank).

```python
vr = od.get_volatility_rank(date_times=[date], underlyings=["NIFTY", "BANKNIFTY", "RELIANCE"])
# returns pd.DataFrame -> ["datetime", "underlying_exchange_symbol", "underlying_msymbol_ukey", "atm_iv_30d",
#                          "iv_rank_1y", "iv_percentile_1y", "num_observations"]
#    datetime underlying_exchange_symbol  underlying_msymbol_ukey  atm_iv_30d  iv_rank_1y  iv_percentile_1y  num_observations
# 0  20261127                  BANKNIFTY                   178505    0.168129    0.305786          0.734127             252.0
# 1  20261127                      NIFTY                   969823    0.141554    0.318070          0.686508             252.0
# 2  20261127                   RELIANCE                  1162500    0.238572    0.501852          0.718254             252.0
```

`iv_rank_1y` is 0 at the year's low and 1 at its high. `iv_percentile_1y` is the share of the past year's days with a lower or equal volatility. A spike inflates the range, so rank sits below percentile for a long time after one; percentile is the more robust of the two.

---

#### `get_position_greeks(date, positions)`

The value and greeks of each options position on a date. `positions` has `"msymbol_ukey"` and `"quantity"` (signed units).

```python
# a NIFTY short strangle: short 1 lot (65) each of the 29-Dec-2026 27000 CE and 24000 PE
positions = pd.DataFrame({
    "msymbol_ukey": [1436795, 1436790],
    "quantity":     [-65, -65],
})
pg = od.get_position_greeks(date=date, positions=positions)
# returns pd.DataFrame -> ["msymbol_ukey", "exchange_symbol", "underlying_exchange_symbol", "expiration_date",
#     "option_type", "strike_price", "quantity", "underlying_price", "theoretical_price", "model_volatility",
#     "volatility_source", "value", "delta", "cash_delta", "cash_gamma", "cash_vega", "cash_theta"]
#    msymbol_ukey      exchange_symbol  quantity  theoretical_price  model_volatility volatility_source        value     delta     cash_delta    cash_gamma    cash_vega  cash_theta
# 0       1436795  NIFTY29DEC2627000CE       -65               64.3          0.141445           implied -4179.500004 -8.013824 -205211.588891 -80997.497397 -1004.421498  244.378457
# 1       1436790  NIFTY29DEC2624000PE       -65               44.4          0.165144           implied -2886.000000  5.018185  128501.667831 -49243.993056  -712.971949  169.121260
```

| Column | Meaning (per position, ₹ unless noted) |
| ------ | ------------------------------------- |
| `theoretical_price` | Price per unit: the close for a contract that traded, the smile's price otherwise |
| `value` | `theoretical_price × quantity` (negative for a short) |
| `delta` | Units of the underlying the position moves like (`delta × quantity`) |
| `cash_delta`, `cash_gamma`, `cash_vega`, `cash_theta` | As defined in [step 6](#6-greeks-and-their-units), for the position's quantity |

The position's contract terms (underlying, expiry, type, strike) always come back. A position with no analytics on the date has null value and greeks: either the contract has expired, or its expiry has no smile.

---

#### `get_portfolio_greeks(date, positions)`

`get_position_greeks` summed per underlying, plus a `TOTAL` row for the portfolio.

```python
pf = od.get_portfolio_greeks(date=date, positions=positions)
# returns pd.DataFrame -> ["underlying_exchange_symbol", "underlying_price", "value", "delta", "cash_delta",
#                          "cash_gamma", "cash_vega", "cash_theta"]
#   underlying_exchange_symbol  underlying_price        value     delta   cash_delta     cash_gamma    cash_vega  cash_theta
# 0                      NIFTY           25607.2 -7065.500004 -2.995639 -76709.92106 -130241.490454 -1717.393447  413.499717
# 1                      TOTAL               NaN -7065.500004       NaN -76709.92106 -130241.490454 -1717.393447  413.499717
```

The strangle above is worth −₹7,066 (the premium received). It is short ₹76,710 of NIFTY. Each 1% move changes that by −₹1,30,241. It loses ₹1,717 per volatility point and earns ₹413 a day from time decay.

- `delta` (in units) is summed per underlying but not in the `TOTAL` row, since units of different underlyings cannot be added. Use `cash_delta` for the portfolio.
- If any position of an underlying has no analytics, that underlying's sums and the total are null, so a partial sum is never shown as complete.

### Examples

**Screen F&O stocks on volatility.** Rich implied volatility relative to the past year and to realized volatility:

```python
um = od.get_underlying_metrics(date_times=[date])
vr = od.get_volatility_rank(date_times=[date])
screen = um.merge(vr[["underlying_exchange_symbol", "iv_rank_1y", "iv_percentile_1y"]], on="underlying_exchange_symbol")
screen[(screen["iv_percentile_1y"] > 0.8) & (screen["iv_rv_spread"] > 0)].sort_values("iv_rv_spread", ascending=False)[
    ["underlying_exchange_symbol", "atm_iv_30d", "realized_volatility_20d", "iv_rv_spread", "iv_percentile_1y"]].head(10)
#     underlying_exchange_symbol  atm_iv_30d  realized_volatility_20d  iv_rv_spread  iv_percentile_1y
# 215                        UPL    0.352114                 0.301948      0.050166          0.935780
# 29                   BANKINDIA    0.374532                 0.337718      0.036814          0.834101
# 222                    YESBANK    0.364194                 0.331784      0.032410          0.835341
```

**Mark a position through a backtest**, including the days its contract did not trade:

```python
from mtech import DateUtils, Region
days = DateUtils().get_busdate_range(DateTime("20261117"), date, Region("IN"))
marks = od.get_contract_analytics(date_times=days, ukeys=[1893105])     # NIFTY 29-Dec-2026 26650 PE
marks[["datetime", "is_traded", "close_price", "theoretical_price", "model_volatility", "volatility_source", "delta"]]
#    datetime  is_traded  close_price  theoretical_price  model_volatility volatility_source     delta
# 0  20261117       True      1127.55        1127.550000          0.107759           implied -0.866435
# ...
# 6  20261126       True       797.00         797.000000          0.132846           implied -0.716065
# 7  20261127      False          NaN        1057.776837          0.139257             smile -0.804214
```

On 27 Nov the put did not trade, so it is marked at the smile's volatility for its strike (13.9%) and that day's forward.

**Find a contract's ukey** from its exchange symbol:

```python
c = od.get_contracts(date_times=[date], underlyings=["NIFTY"], expiries=["20261229"])
c.loc[c["exchange_symbol"] == "NIFTY29DEC2627000CE", ["msymbol_ukey", "lot_size"]]
#      msymbol_ukey  lot_size
# 97       1436795        65
```

### Notes

- **End of day only.** Everything is computed from the day's closing prices; there is no intraday data.
- **Only traded contracts are in `get_contracts`**, because NSE's bhavcopy lists only those. Use `get_contract_analytics` for any contract on any date until its expiry.
- **Identifiers are integers.** `msymbol_ukey`, `underlying_msymbol_ukey`, `lot_size` and the option chain's `ce_msymbol_ukey` / `pe_msymbol_ukey` are pandas nullable integers (`Int64`): a missing value (e.g. a strike with no put) is `<NA>`, not NaN.
- **Corporate actions.** When NSE adjusts the strikes of a stock's options for a corporate action (a split, bonus or special dividend), the adjusted contracts are new contracts with new exchange symbols and ukeys. A position held across such an event must be moved to the new contract.
- **Expiry day.** On a contract's last day its close is its settlement value: `iv_status = "expiry_day"`, with no volatility or greeks. The expiry's smile metrics are null that day, but its open interest, volume and max pain are given.
- **Underlyings without a SPAN price.** A few underlyings of 2012 (NSE's options on foreign indices) have no realized volatility.

---

## OptionsMargin

NSE F&O exchange margins - SPAN plus exposure (extreme loss) margin - for portfolios of futures and options, computed from NSE Clearing's daily SPAN risk-parameter files (from 2008). Use it to see the margin a position needs, how much a trade adds or saves, how much hedging reduces margin, and how the portfolio fares under SPAN's stress scenarios.

```python
import pandas as pd
from mtech import OptionsMargin, DateTime
from mtech.enums import MarginBasis

om   = OptionsMargin()
date = DateTime("20261127")
```

### How the margin is computed

`OptionsMargin` reproduces NSE Clearing's margin on a portfolio of equity derivatives: **SPAN margin + exposure (extreme loss) margin**. The SPAN part uses NSE Clearing's own end-of-day SPAN risk-parameter file for the date (`nsccl.YYYYMMDD.s.spn`, archived from 1 Jan 2008); the exposure part applies the exchange's exposure margin rules of the time, with NSE Clearing's daily exposure margin file (`ael_DDMMYYYY.csv`, archived from 14 Jun 2019) for the stock rates.

#### 1. Netting

All positions on one underlying are netted together, futures and options and every expiry (SPAN's *combined commodity*; NIFTY and MINIFTY formed one until 2014). There are **no offsets between different underlyings** (NSE's files define none), so a portfolio's margin is the sum of its underlyings' margins. Positions in the same contract are netted first, and contracts that have expired by the margin's point in time are left out (see [Basis](#basis)). The whole portfolio is margined as one client.

#### 2. Scan risk

NSE publishes, for every contract, a **risk array**: the loss of a long position in one unit under 16 scenarios of the underlying's price and volatility. Price moves are fractions of the series' *price scan range*, volatility moves are up or down by its *volatility scan range*:

| Scenario | Price move (× price scan range) | Volatility | Loss counted |
| -------- | ------------------------------- | ---------- | ------------ |
| 1, 2     | 0                               | up, down   | 100%         |
| 3, 4     | +1/3                            | up, down   | 100%         |
| 5, 6     | −1/3                            | up, down   | 100%         |
| 7, 8     | +2/3                            | up, down   | 100%         |
| 9, 10    | −2/3                            | up, down   | 100%         |
| 11, 12   | +1                              | up, down   | 100%         |
| 13, 14   | −1                              | up, down   | 100%         |
| 15       | +2 (extreme)                    | unchanged  | 35%          |
| 16       | −2 (extreme)                    | unchanged  | 35%          |

A position's loss in a scenario is `quantity × risk array value`; the underlying's **scan risk** is its largest total scenario loss (0 if no scenario loses). `scenario_pnl` returns these 16 P&Ls.

The scan ranges are set by NSE Clearing (they are in the file). For reference, from 1 Jun 2020: price scan range 6σ scaled by √2, at least 9.3% of the underlying for index derivatives (17.7% for index options with more than 9 months to expiry) and 14.2% for stocks (further × √3 if the stock's impact cost is above 1%); volatility scan range 25% of the annualised volatility, at least 4% (index) / 10% (stocks). Before that: 3σ (index, at least 5%; long dated options 12.5%) and 3.5σ (stocks, at least 7.5%), scaled by √2 from 21 Jan 2019.

#### 3. Calendar spread charge

Scan risk moves every expiry of an underlying together, so a long in one expiry and a short in another largely offset. The calendar (intra-commodity) spread charge adds back the risk of the expiries moving apart:

- Each expiry's **net delta** = Σ quantity × composite delta (SPAN's delta averaged over its scenarios; 1 for futures) over the underlying's futures and options in that expiry.
- NSE's file lists the spreads that may form, in priority order, each with a leg ratio per expiry and a charge per spread (from 1 Jun 2020: 1.75% of the far month contract for index derivatives, 2.2% for stocks). Going down that list, a spread forms between two expiries whose net deltas have opposite signs: `number of spreads = min(|delta A| / ratio A, |delta B| / ratio B)`, charged at the spread's rate, and the deltas used are taken off both expiries before the next spread.
- The files before 2011 define spreads between *tiers* (ranges of expiries) instead of single expiries; a tier spread with itself pairs the tier's long deltas against its short deltas.

#### 4. Short option minimum

A floor of `rate × number of short option units` (gross) per underlying, at the file's rate - positive for many underlyings before 2016, 0 from mid 2016, abolished by the 2020 framework.

#### 5. SPAN margin

`span_margin = max(scan risk + calendar spread charge, short option minimum)`

#### 6. Exposure (extreme loss) margin

A percentage of the notional value, on top of SPAN, on **futures (long and short) and short options**; long options pay none. Notional value: futures at their price × |quantity|; options at the underlying's price × |quantity| (the price in the day's SPAN file - the previous close the rules refer to).

| Period                  | Index futures | Short index options | Stock futures and short stock options |
| ----------------------- | ------------- | ------------------- | ------------------------------------- |
| Until 20 Jan 2019       | 3%            | 3%; 5% if more than 9 months to expiry | higher of 5% and 1.5σ |
| 21 Jan 2019 – 31 May 2020 | 3% × √2 = 4.24% | 3% × √2; 5% if more than 9 months to expiry | (higher of 5% and 1.5σ) × √2 - from 14 Jun 2019 NSE's daily file (7.07% for most stocks) |
| From 1 Jun 2020         | 2%            | 2%; 3% if deep out of the money; 5% if more than 9 months to expiry (the largest that applies) | NSE's daily file: 3.5% for most stocks; short options deep out of the money: the file's OTM rate (5.25%) |

- **σ** is the standard deviation of the stock's daily log returns over the 6 months to the previous month end (computed monthly, as NSE did).
- **√2**: SEBI raised the margin period of risk to 2 days (circular SEBI/HO/MRD/DRMNP/CIR/P/2018/155); NSE scaled the initial and exposure margins up by √2 from 21 Jan 2019. The 2020 framework's rates have it built in.
- **Deep out of the money**: strike more than 10% (index) / 30% (stocks) out of the money from the underlying's previous close - calls above, puts below.
- **NSE's daily file** gives each stock's total rate: the normal rate plus any *additional* exposure margin NSE imposes on the stock (e.g. 7% for a stock under a 3.5% addition). Index derivatives are not in it.
- **Futures calendar spreads**: a long and a short futures position in different expiries of an underlying pay exposure margin on **one third of the far month leg's value** only (none on the near leg); positions are paired in expiry order, nearest first.

#### 7. Expiry day rules

These apply under `MarginBasis.START_OF_DAY` to contracts expiring on the date (under `END_OF_DAY` they are already settled):

- **Additional 2% exposure margin** on short index options expiring on the day, on the notional (from 20 Nov 2024; SEBI/HO/MRD/TPD-1/P/CIR/2024/132).
- **No calendar spread benefit** for derivatives expiring on the day - index from 1 Feb 2025, single stocks from 5 May 2026: the expiring contracts get their own scan risk (added to that of the rest) and form no calendar spreads.

#### 8. Total margin and collateral

- `total_margin = span_margin + exposure_margin` - the exchange's initial margin.
- Option premiums: a buyer pays the premium in full; NSE counts the **net option value** (long option value − short option value, at the file's prices) towards the collateral. So the collateral needed beyond the option positions is `collateral_required = total_margin − net_option_value` (negative when the long options are worth more than the margin).

#### Not covered

The physical delivery margins on stock derivatives near expiry; intraday SPAN files (margins use the end-of-day files); additional surveillance margins (e.g. the minimum margins on highly volatile stocks); concentration margins on long dated index options; client/member level netting (the whole portfolio is one client); the margin on consolidated crystallised obligations other than the long option premium.

#### Sources

[NSE Clearing circular 072/2020 - margin framework from 1 Jun 2020](https://archives.nseindia.com/content/circulars/CMPT44391.pdf) · [NSE Clearing consolidated circular 001/2020 (item 10 - margins before Jun 2020)](https://archives.nseindia.com/content/circulars/CMPT43079.zip) · [SEBI circular SEBI/HO/MRD/DRMNP/CIR/P/2018/155 - margin period of risk](https://www.sebi.gov.in/legal/circulars/dec-2018/review-of-risk-management-framework-for-equity-derivatives-segment_41441.html) · [NSE - equity derivatives margins](https://www.nseindia.com/static/products-services/equity-derivatives-margins)

#### Accuracy

Checked against independent references (Dec 2026): the parameters the engine loads match NSE's raw SPAN files exactly (2010, 2015, 2020, 2026); NSE's risk arrays reprice with Black-Scholes under the scenario table above; and an independent implementation of these rules, written from the circulars, gives the same margin to 1e-7 on 600 random portfolios (2020, 2024, 2026).

### Positions

`positions` is a DataFrame in one of two forms; quantities are **signed units** (lots × lot size; negative = short).

**By ukey** - `"msymbol_ukey"` and `"quantity"`; get the ukeys from `MarketData.get_options_chain` or `SecurityInfo.get_active_futures_contracts_for_underlying`:

```python
positions = pd.DataFrame({
    "msymbol_ukey": [1436792, 1893095],    # NIFTY 29-Dec-2026 25000 PE and 26200 CE
    "quantity":     [-65, -65],            # short 1 lot each (lot size 65) - a short strangle
})
```

**By contract** - no ukeys needed:

| Column                         | Value                                                 |
| ------------------------------ | ----------------------------------------------------- |
| `"underlying_exchange_symbol"` | NSE symbol of the underlying, e.g. `"NIFTY"`, `"RELIANCE"` (the symbol on the date) |
| `"instrument_type"`            | `"FUT"` or `"OPT"`                                   |
| `"expiration_date"`            | Expiry as `"YYYYMMDD"` (or a `DateTime`)              |
| `"option_type"`                | `"CE"` / `"PE"`; `None` for futures                   |
| `"strike_price"`               | Strike; `NaN` for futures                             |
| `"quantity"`                   | Signed units                                          |

```python
positions_by_contract = pd.DataFrame({
    "underlying_exchange_symbol": ["NIFTY", "NIFTY"],
    "instrument_type":            ["OPT", "OPT"],
    "expiration_date":            ["20261229", "20261229"],
    "option_type":                ["PE", "CE"],
    "strike_price":               [25000.0, 26200.0],
    "quantity":                   [-65, -65],
})
```

Both forms give the same results. Use one form per call: in `incremental_margin`, `positions` and `trades` must be in the same form (mixing them raises a `ValueError`). Positions in contracts that have expired by the date are left out - in either form; a ukey or contract that is not listed on the date for any other reason raises a `ValueError`. Positions in the same contract are netted. Empty positions are a portfolio with no margin (a `TOTAL` row of zeros). The examples below use the ukey form.

### Basis

Every method takes `basis`:

| `MarginBasis`                    | Meaning                                                                                              |
| -------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `MarginBasis.END_OF_DAY` (default) | Positions carried overnight from the date's close: that day's end-of-day SPAN file. Contracts expiring on the date are settled, so not margined |
| `MarginBasis.START_OF_DAY`       | Positions held during the date's session: the previous day's end-of-day file, with the expiry-day rules for contracts expiring on the date |

The plain strings `"end_of_day"` / `"start_of_day"` work too.

A date that is not a trading day (a weekend or exchange holiday), or a date after today, raises a `ValueError` at once; `margin_history` leaves such dates out instead. Under `START_OF_DAY`, today works (it uses the previous trading day's files).

### Methods

#### `portfolio_margin(date, positions, basis=MarginBasis.END_OF_DAY)`

The margin of a portfolio on a date, per underlying and in total.

```python
df = om.portfolio_margin(date=date, positions=positions)
# returns pd.DataFrame -> ["datetime", "underlying_exchange_symbol", "worst_scenario", "notional_value", "scan_risk",
#                          "calendar_spread_charge", "short_option_minimum_charge", "span_margin", "exposure_margin",
#                          "expiry_day_exposure_margin", "total_margin", "long_option_value", "short_option_value",
#                          "net_option_value", "collateral_required"]
#    datetime underlying_exchange_symbol  worst_scenario  notional_value  scan_risk  span_margin  exposure_margin  total_margin  net_option_value  collateral_required
# 0  20261127                      NIFTY            11.0       3328936.0   99407.75     99407.75         66578.72     165986.47          -25454.0            191440.47
# 1  20261127                      TOTAL             NaN       3328936.0   99407.75     99407.75         66578.72     165986.47          -25454.0            191440.47
```

One row per underlying and a `TOTAL` row. All amounts are in ₹.

| Column                                    | Meaning                                                                                       |
| ----------------------------------------- | --------------------------------------------------------------------------------------------- |
| `notional_value`                        | Futures at their price, options at the underlying's price, × \|quantity\|                     |
| `scan_risk`, `worst_scenario`           | Largest loss over the 16 scenarios, and which scenario (1–16; see `scenario_pnl`)          |
| `calendar_spread_charge`                | SPAN's charge for positions across expiries                                                   |
| `short_option_minimum_charge`           | Short option minimum                                                                          |
| `span_margin`                           | `max(scan_risk + calendar_spread_charge, short_option_minimum_charge)`                      |
| `exposure_margin`                       | Exposure margin, including `expiry_day_exposure_margin`                                     |
| `total_margin`                          | `span_margin + exposure_margin` - the exchange's initial margin                            |
| `long_option_value`, `short_option_value`, `net_option_value` | Option premiums at the day's settlement prices; net = long − short    |
| `collateral_required`                   | `total_margin - net_option_value` - the cash or collateral to post (negative when long options are worth more than the margin) |

---

#### `margin_history(date_times, positions, basis=MarginBasis.END_OF_DAY)`

`portfolio_margin` on each of several dates - e.g. the margin a strategy ties up through a backtest.

- **Fixed positions** (no `"datetime"` column) are held on every date; contracts that have expired by a date are left out on it.
- **Positions per date**: add a `"datetime"` column (`"YYYYMMDD"` or `DateTime`); each date uses its own rows, and a date without positions gets a zero `TOTAL` row.

```python
dates = [DateTime("20261125"), DateTime("20261126"), DateTime("20261127")]
hist = om.margin_history(date_times=dates, positions=positions)
# returns pd.DataFrame -> same columns as portfolio_margin, for every date
totals = hist[hist["underlying_exchange_symbol"] == "TOTAL"][["datetime", "total_margin", "collateral_required"]]
```

Dates with no SPAN file (exchange holidays) are left out.

---

#### `incremental_margin(date, positions, trades, basis=MarginBasis.END_OF_DAY)`

How the margin changes if `trades` are added to `positions`: `portfolio_margin(positions + trades) - portfolio_margin(positions)`. A hedging trade gives a negative `incremental_margin`; to model closing a position, trade the opposite quantity. `trades` takes the same two forms as `positions`.

```python
trades = pd.DataFrame({"msymbol_ukey": [1866135], "quantity": [65]})   # buy 1 lot of NIFTY Dec-2026 futures
df = om.incremental_margin(date=date, positions=positions, trades=trades)
# returns pd.DataFrame -> ["datetime", "underlying_exchange_symbol", "incremental_margin",
#                          <each margin column>_after, <each margin column>_before]   (every portfolio_margin column except worst_scenario)
#    datetime underlying_exchange_symbol  incremental_margin  total_margin_after  total_margin_before
# 0  20261127                      NIFTY       174582.591587       340569.062975        165986.471389
```

`incremental_margin` is the change in `total_margin`. `worst_scenario` is left out (a scenario number has no meaningful change); call `portfolio_margin` for it.

---

#### `hedge_benefit(date, positions, basis=MarginBasis.END_OF_DAY)`

The margin saved by holding the positions together: the sum of each position's margin on its own, minus the portfolio's margin. E.g. a short call hedged by a long future needs far less margin than the two separately.

```python
df = om.hedge_benefit(date=date, positions=positions)
# returns pd.DataFrame -> ["datetime", "underlying_exchange_symbol", "standalone_margin", "total_margin", "hedge_benefit", "hedge_benefit_pct"]
```

`hedge_benefit_pct` is `hedge_benefit / standalone_margin` (a fraction).

---

#### `scenario_pnl(date, positions, basis=MarginBasis.END_OF_DAY)`

The profit or loss of the positions under each of SPAN's 16 scenarios, per underlying and in total - a stress test at the exchange's own scenarios, taken from the SPAN risk arrays (no pricing model needed).

```python
df = om.scenario_pnl(date=date, positions=positions)
# returns pd.DataFrame -> ["datetime", "underlying_exchange_symbol", "scenario", "scenario_price_move", "scenario_volatility_move",
#                          "scenario_weight", "price_scan", "pnl"]   (16 rows per underlying, and 16 TOTAL rows)
#    scenario  scenario_price_move  scenario_volatility_move  scenario_weight  price_scan           pnl
# 0         1             0.000000                         1              1.0     2381.47 -11805.949821
# 1         2             0.000000                        -1              1.0     2381.47  14807.000198
# 2         3             0.333333                         1              1.0     2381.47 -26441.350060
```

| Column                          | Meaning                                                                                        |
| ------------------------------- | ---------------------------------------------------------------------------------------------- |
| `scenario`                    | 1–16                                                                                           |
| `scenario_price_move`         | Price move as a fraction of the price scan range (`±1/3`, `±2/3`, `±1`, and `±2` for 15–16) |
| `scenario_volatility_move`    | `1` volatility up, `-1` down, `0` unchanged                                                |
| `scenario_weight`             | `1`, or `0.35` for the extreme scenarios 15–16                                           |
| `price_scan`                  | The underlying's price scan range in index points / ₹ (NaN on `TOTAL` rows)                |
| `pnl`                         | Profit (positive) or loss (negative) in ₹, already weighted                                |

The `TOTAL` rows add up the underlyings' P&L in the same scenario, i.e. as if every underlying made its own scenario move at once (a perfectly correlated stress).

---

#### `contract_margin(date, underlyings=None, basis=MarginBasis.END_OF_DAY)`

A margin sheet: the margin of one unit of every listed futures and options contract on its own, long and short - for the whole F&O market, or for the given underlyings.

```python
sheet = om.contract_margin(date=date, underlyings=["NIFTY"])
# returns pd.DataFrame -> ["datetime", "underlying_exchange_symbol", "instrument_type", "expiration_date", "option_type", "strike_price",
#                          "close_price", "underlying_price", "delta", "volatility", "is_index", "is_deep_otm", "notional_value",
#                          "in_bhavcopy", "long_margin", "short_margin", "long_margin_pct", "short_margin_pct"]
#   instrument_type expiration_date option_type  strike_price  close_price  long_margin  short_margin  short_margin_pct
# 0             FUT        20261229        None           NaN      25699.3  2919.756020   2899.425941          0.112821
```

- Margins are for **one unit**: multiply by the lot size for one lot.
- A long option's `long_margin` is its SPAN risk, which is covered by paying the premium (`close_price`) in full; the collateral a long option needs beyond its premium is `max(long_margin - close_price, 0)`, usually 0.
- `long_margin_pct` / `short_margin_pct` are the margins as a fraction of `notional_value`.
- `underlyings` are NSE symbols as of the date; one not in the date's SPAN file raises a `ValueError`. Contracts expiring on the date appear only under `START_OF_DAY`.
- The sheet has every contract in NSE Clearing's SPAN file. That file also carries risk parameters for expiries that do not trade on NSE: for most stocks a second set of futures and options (weekly expiries until Aug 2025; a Thursday monthly set alongside the Tuesday ones from Sep 2025), and far long dated index options. `in_bhavcopy` tells them apart: `True` if NSE's F&O bhavcopy of the date has a contract of the underlying with that expiry (some contract of it traded or has open interest). Filter on `sheet[sheet["in_bhavcopy"]]` for the expiries traded on NSE; ukey positions always map to those.

---

#### `positions_from_ukeys(date, positions, basis=MarginBasis.END_OF_DAY)`

The contract form of ukey positions - what the other methods resolve ukeys to. Useful for checking positions before computing margins. Positions in contracts that expired before the date are left out; any other ukey that is not a futures or options contract listed on the date raises a `ValueError`.

```python
om.positions_from_ukeys(date=date, positions=positions)
# returns pd.DataFrame -> ["msymbol_ukey", "underlying_exchange_symbol", "underlying_msymbol_ukey", "instrument_type",
#                          "expiration_date", "option_type", "strike_price", "lot_size", "quantity"]
#    msymbol_ukey underlying_exchange_symbol instrument_type expiration_date option_type  strike_price  lot_size  quantity
# 0     1436792.0                      NIFTY             OPT        20261229          PE       25000.0      65.0       -65
# 1     1893095.0                      NIFTY             OPT        20261229          CE       26200.0      65.0       -65
```

---

## UserData

Read datasets uploaded through the Alpha Machine (**Upload Dataset**). Datasets belong to an organisation - the domain of the username (`name@company.com` → `company.com`) - so you can read any dataset uploaded by anyone in your organisation, and only those.

```python
from mtech import UserData, DateTime

ud = UserData()               # defaults to Region("IN")
```

### Methods

#### `get_user_uploaded_data(dataset_name, date)`

The rows of the uploaded dataset dated `date`.

```python
df = ud.get_user_uploaded_data("my_signals", DateTime("20240628"))
# returns pd.DataFrame with the dataset's columns; the date column is a YYYYMMDD string
```

- Returns only the rows for that one day; the result is empty if the dataset has no rows on `date`.
- While a new upload is In Progress, the dataset returns its data as of the last completed upload.
- Works only inside the code editor, which identifies the user.

---

## AbstractFactor

Base class for your own factor. You write `compute` for one date; `backfill` runs it over many dates and saves each date to S3, `fetch` returns one saved date, and `upload_alpha` publishes the saved dates as your alpha. A saved date is not computed again unless you pass `force_query=True` to `backfill` or `fetch`. `fetch`, `backfill` and `upload_alpha` work only inside the code editor, which sets the S3 folders and identifies the user.

```python
from mtech import DateTime, MarketData, Region, Universe
from mtech import columns as col
from mtech.abstract_factor import AbstractFactor
from mtech.enums import UniverseType


class OneDayReversal(AbstractFactor):
    """The day's losers score high: minus the day's return, for the NIFTY 500 stocks."""

    def compute(self, date):
        ukeys = Universe(self._region).get_ukeys(univ_type=UniverseType.NIFTY500, date=date)
        df = MarketData().get_daily_returns(date_times=[date], ukeys=ukeys)
        df[col.SCORE] = -df[col.RETURN]
        return df[[col.DATETIME, col.MSYMBOL_UKEY, col.SCORE]]


factor = OneDayReversal(Region("IN"))

# 1. Check one date (always computed, not saved)
factor.compute(DateTime("20240102"))

# 2. Compute the dates that are not saved yet and save them to S3
factor.backfill(sdate=DateTime("20240101"), edate=DateTime("20240628"))

# 3. Publish all the saved dates
factor.upload_alpha()
```

The class name is the alpha's name, here `OneDayReversal`. The region passed to the constructor is available in `compute` as `self._region`.

### Methods

#### `compute(date)`

The only method you write. It returns the factor for one date, as a DataFrame with these columns:

| Column           | Meaning                              |
| ---------------- | ------------------------------------ |
| `datetime`     | The date, as `YYYYMMDD`            |
| `msymbol_ukey` | Security key                         |
| `score`        | Factor value, published as the alpha |

Return `None` or an empty DataFrame to skip a date.

Calling `compute` yourself always runs your code: it neither reads nor saves anything in S3. To get the saved values, use `fetch`.

---

#### `fetch(date, organization=False, force_query=False)`

Returns the factor for one date as saved in its CSV on S3, with the columns `Date`, `ExchangeSymbol` and `Alpha`. A date that has no CSV yet is computed and saved first, as `backfill` would.

| Parameter        | Type         | Description                                                                       |
| ---------------- | ------------ | --------------------------------------------------------------------------------- |
| `date`         | `DateTime` | The date                                                                          |
| `organization` | `bool`     | `True` reads from the organisation's common folder, `False` from your own folder |
| `force_query`  | `bool`     | `True` computes the date again and replaces its CSV, even if it is saved          |

```python
df = factor.fetch(DateTime("20240102"))

# after changing compute: compute the date again and replace its CSV
df = factor.fetch(DateTime("20240102"), force_query=True)
```

- Returns `None` if `compute` returns nothing for the date. No CSV is saved, and with `force_query=True` an old CSV is removed.

---

#### `backfill(sdate=None, edate=None, dates=None, max_tries=3, organization=False, force_query=False)`

Computes the factor for the dates in parallel and saves one CSV per date to S3. Nothing is saved locally, and nothing is published until you call `upload_alpha`.

**Saved dates are not computed again.** If a date already has a CSV, `backfill` skips it and keeps the saved values, even if you have changed `compute` since. Pass `force_query=True` to compute the dates again and replace their CSVs.

| Parameter            | Type               | Description                                                                     |
| -------------------- | ------------------ | ------------------------------------------------------------------------------- |
| `sdate`, `edate` | `DateTime`       | Start and end date; every business day in the range is included                 |
| `dates`            | `List[DateTime]` | An explicit list of dates, instead of `sdate` and `edate`                   |
| `max_tries`        | `int`            | Attempts per date, 30 seconds apart; a `ValueError` is not retried            |
| `organization`     | `bool`           | `True` saves to the organisation's common folder, `False` to your own folder |
| `force_query`      | `bool`           | `True` computes every date again and replaces its CSV; `False` skips the dates already saved |

```python
factor.backfill(sdate=DateTime("20240101"), edate=DateTime("20240628"))
factor.backfill(dates=[DateTime("20240131"), DateTime("20240229")])

# after changing compute: compute the saved dates again
factor.backfill(sdate=DateTime("20240101"), edate=DateTime("20240628"), force_query=True)
```

Each daily CSV has the columns `Date`, `ExchangeSymbol` and `Alpha`. To look at a saved date, use [`fetch`](#fetchdate-organizationfalse-force_queryfalse):

```python
df = factor.fetch(DateTime("20240102"))
```

- Pass either `sdate` and `edate`, or `dates`, not both.
- After changing `compute`, use `force_query=True` on all the dates you have saved. Any date you leave out keeps its old values, and `upload_alpha` publishes it with the new ones.
- With `force_query=True`, a date for which `compute` now returns nothing loses its saved CSV.
- If any date still fails after `max_tries`, the backfill fails, but the dates already computed stay saved: run it again to compute the rest. Check `compute` on one date first.
- Dates run in separate processes: values that `compute` stores on `self` are not shared between dates.

---

#### `upload_alpha(organization=False)`

Zips all the saved CSVs of the factor, from every backfill, and publishes them as your alpha, under the class name. Run `backfill` first. The saved CSVs are kept.

| Parameter        | Type     | Description                                                                                                                      |
| ---------------- | -------- | -------------------------------------------------------------------------------------------------------------------------------- |
| `organization` | `bool` | Where the backfill was saved: `True` for the organisation's common folder, `False` for your own. Use the same value as in `backfill` |

```python
factor.upload_alpha()

# a backfill in the organisation's common folder
factor.backfill(sdate=DateTime("20240101"), edate=DateTime("20240628"), organization=True)
factor.upload_alpha(organization=True)
```

- Raises a `FileNotFoundError` if the factor has no backfill in that folder.
- Publishing again replaces the dates that have a saved CSV and keeps the other dates already published.
- With `organization=True` the alpha is still published under your own username; only the folder it is read from changes.

---

## s3_helper

List, read, save and delete files in the code editor's S3 folders. Paths are relative to your own folder; add `organization=True` to any function to use the organisation's common folder instead. Works only inside the code editor.

```python
from mtech import s3_helper as s3

s3.ls()                                        # what is in your own folder
s3.save(df, "my_folder/prices.csv")            # save a DataFrame
df = s3.read("my_folder/prices.csv")           # read it back
s3.read("shared.parquet", organization=True)   # from the organisation's common folder
s3.delete("my_folder/prices.csv")              # delete a file
```

### Functions

| Function                                                            | Returns          | Description                                                     |
| ------------------------------------------------------------------- | ---------------- | --------------------------------------------------------------- |
| `ls(folder="", organization=False)`                               | -                | Prints the folders and files directly inside the folder         |
| `tree(folder="", organization=False)`                             | -                | Prints every file in the folder and in all folders below it     |
| `exists(path, organization=False)`                                | `bool`         | Whether the file exists                                         |
| `files(folder="", organization=False)`                            | `List[str]`    | Paths of all files in the folder and below it, ready for `read` |
| `read(path, organization=False, **kwargs)`                        | `pd.DataFrame` | Reads a file                                                    |
| `save(df, path, organization=False, overwrite=False, **kwargs)`   | -                | Saves a DataFrame                                               |
| `delete(path, organization=False)`                                | -                | Deletes a file, or a folder and everything in it                |

The file extension picks the format: `.csv`, `.parquet`, `.xlsx`, `.pkl` / `.pickle`, or `.zip` (read only: a zip of CSVs, joined into one DataFrame). Extra arguments go to the pandas reader or writer.

```python
import pandas as pd

# only some columns
df = s3.read("my_folder/prices.csv", usecols=["Date"])

# every file in a folder
df = pd.concat([s3.read(path) for path in s3.files("my_folder/")])

# replace an existing file
s3.save(df, "my_folder/prices.csv", overwrite=True)

# delete a folder and every file in it
s3.delete("my_folder/")
```

- `save` raises a `FileExistsError` if the file already exists, unless `overwrite=True`.
- `save` leaves out the DataFrame's index, except in pickles. Pass `index=True` to keep it.
- `read` raises a `FileNotFoundError` if the file does not exist.
- `delete` cannot be undone. A path that is not a file is deleted as a folder, with everything in it. It raises a `FileNotFoundError` if there is nothing to delete, and a `ValueError` for an empty path rather than delete your whole folder.
- End the folder with `/` in `files`: `s3.files("my")` also returns the files of `my_folder/`.
- Only read pickles from people you trust: opening one can run code hidden in it.

---

## Constants &amp; Columns

Two pre-loaded objects expose named constants and standard column names as attributes.

```python
from mtech import constants as cns
from mtech import columns as col

cns.COMMON_STOCK              # "Common Stock"   - financial_type_name of stocks
cns.INDEX                     # "Index"
cns.CASH_MSYMBOL_UKEY         # -1               - the ukey used for cash in portfolios
cns.GLOBAL_DATA_START_DATE    # "20100104"       - first date with data
cns.UNKNOWN                   # "Unknown"

col.MSYMBOL_UKEY              # "msymbol_ukey"
col.DATETIME                  # "datetime"
col.CLOSE_PRICE               # "close_price"
col.WEIGHT                    # "weight"
col.TOTAL_MARGIN              # "total_margin" (the OptionsMargin outputs have constants too)
col.IMPLIED_VOLATILITY        # "implied_volatility" (and every other OptionsData output column)
```

Use the constants instead of typing column names, e.g. `df[col.CLOSE_PRICE]`. `dir(col)` lists them all.

---

## Enums

Enums are the typed values for parameters. Import them from `mtech.enums`:

```python
from mtech.enums import UniverseType, VOLUME_TYPE, FuturesTerm, OptionType, MarginBasis
```

### `UniverseType`

Used by `Universe.get_universe` / `get_ukeys` and as `ref_univ` in `UniverseBucketing`.

| Value | Universe |
| --- | --- |
| `NIFTY`, `NIFTYJR`, `NIFTY100`, `NIFTY200`, `NIFTY500`, `NIFTY750`, `NIFTY1000` | NIFTY 50, NIFTY Next 50, NIFTY 100 / 200 / 500 / 750 / 1000 |
| `NIFTYMIDCAP150`, `NIFTYSMALLCAP250`, `NIFTYLARGEMIDCAP250`, `NIFTYMICROCAP250` | NIFTY size indices |
| `NIFTY250_750`, `NIFTY750_EXTOP100` | NIFTY 750 ranks 251–750; NIFTY 750 without the top 100 |
| `SENSEX`, `BSE500`, `BSE500_EXTOP100` | BSE indices |
| `FNO` | Stocks with listed futures and options |
| `FULL`, `COVERAGE`, `COVERAGE_W_INDICES`, `ESTIMATION`, `RM_STANDARD` | Risk-model universes - see [Universe](#universe); `RM_STANDARD` is the comparison universe of the `UniverseBucketing` standard categories |

`Universe(region).get_universe_map()` gives the display name of each.

### `EarningsStatus`, `EarningsDateSource`, `EarningsReportTime`

The values in the earnings columns of `CorporateData.get_earnings_dates` / `get_earnings_date_distance` / `get_earnings_dates_for_range`. The columns hold the values as strings; the enums are string enums, so `df["earn_status"] == EarningsStatus.REPORTED` works.

| Enum | Values |
| --- | --- |
| `EarningsStatus` | `REPORTED` (`reported`), `PROJECTED_CONFIRMED` (`projected_confirmed`: an exchange notice scheduled the results meeting), `PROJECTED` (`projected`: an estimate) |
| `EarningsDateSource` | `NSE_FILING`, `BSE_FILING` (the results filing), `FH`, `EODHD` (a vendor's report date), `NSE_NOTICE`, `BSE_NOTICE` (an exchange's board meeting notice), `ESTIMATE`, `REPORTED` (distance: the report was out by the date) |
| `EarningsReportTime` | `BEFORE_MARKET_OPEN` (`bmo`), `DURING_MARKET_HOURS` (`dmh`), `AFTER_MARKET_CLOSE` (`amc`) |

### `VOLUME_TYPE`

| Value                                 | Description                                    |
| ------------------------------------- | ---------------------------------------------- |
| `VOLUME_TYPE.MULTI_EXCHANGE_VOLUME` | NSE + BSE (default)                            |
| `VOLUME_TYPE.EXCHANGE_VOLUME`       | Primary exchange (NSE) only                    |
| `VOLUME_TYPE.MULTI_INSTRUMENT_VOLUME` | Not supported yet                             |

### `FuturesTerm`

`NEAR_MONTH`, `NEXT_MONTH`, `FAR_MONTH` - futures contracts ranked by expiry (`MarketData.get_futures_price` / `get_futures_returns`).

### `OptionType`

`CALL` (`"CE"`), `PUT` (`"PE"`) - `MarketData` options methods and `OptionsData.get_contracts`.

### `MarginBasis`

`END_OF_DAY`, `START_OF_DAY` - see [OptionsMargin](#basis).

### Options analytics statuses

The values of `OptionsData`'s status columns. Results carry them as plain strings (e.g. `"valid"`), so compare with the string or with the enum's `.value`. See [How it is computed](#how-it-is-computed).

| Enum | Column | Values |
| --- | --- | --- |
| `IVStatus` | `iv_status` | `VALID`, `EXPIRY_DAY`, `INVALID_INPUT`, `BELOW_INTRINSIC`, `ABOVE_UPPER_BOUND`, `BELOW_MIN_VOLATILITY`, `ABOVE_MAX_VOLATILITY` |
| `VolatilitySource` | `volatility_source` | `IMPLIED`, `SMILE`, `NONE` |
| `ForwardSource` | `forward_source` | `FUTURES`, `PARITY`, `CARRY` |
| `InterestRateSource` | `interest_rate_source` | `SPAN_DELTA`, `SPAN_FILE` |

### `FinancialReportType` / `FinancialReportPeriod`

| Enum | Values |
| --- | --- |
| `FinancialReportType` | `INCOME_STATEMENT`, `BALANCE_SHEET`, `CASH_FLOW` |
| `FinancialReportPeriod` | `QUARTERLY`, `ANNUAL` (also `TTM`, `QUARTERLY_ANNUALIZED`; the `CorporateData` methods answer these with a 400 "not supported" error - for TTM, sum the last four quarters from `get_financial_statement_raw_metric_for_periods`) |

### `FinancialReportMetric` / `FinancialReportRawMetric`

`FinancialReportMetric` (for `get_financial_statement_metric_as_on_date`) is the cleaned metric, derived from reported items where needed; `FinancialReportRawMetric` (for `get_financial_statement_raw_metric_for_periods`) is the item as reported.

| Group | `FinancialReportMetric` values |
| --- | --- |
| Income statement | `TOTAL_REVENUE`, `COST_OF_GOODS_SOLD`, `GROSS_PROFIT`, `OPERATING_INCOME`, `PROFIT_FROM_OPERATIONS`, `EBIT`, `INTEREST`, `DEPRECIATION_AMORTIZATION`, `PROFIT_BEFORE_TAX`, `PROFIT_AFTER_TAX`, `NET_INCOME`, `NET_INCOME_ATTRIBUTABLE_TO_COMMON_SHARES`, `EXCEPTIONAL_ITEMS`, `EXTRAORDINARY_ITEMS`, `ASSOCIATE_PROFIT_AFTER_TAX`, `INCOME_FROM_DISCONTINUED_OPERATIONS`, `MINORITY_INTEREST`, `FOREIGN_EXCHANGE_EFFECTS` |
| Per share | `EPS_BASIC`, `EPS_DILUTED`, `DIVIDEND_PER_SHARE`, `SHS_OUTSTANDING` |
| Balance sheet | `TOTAL_ASSETS`, `CURRENT_ASSETS`, `CASH_AND_CASH_EQUIVALENTS`, `BANK_BALANCES_OTHER_THAN_CASH`, `CURRENT_INVESTMENTS`, `NON_CURRENT_INVESTMENTS`, `INVESTMENTS_LONG_TERM`, `TOTAL_LIABILITIES`, `CURRENT_LIABILITIES`, `TRADE_PAYABLES`, `OTHER_CURRENT_LIABILITIES`, `CURRENT_TAX_LIABILITIES_SHORT_TERM`, `PROVISIONS`, `LEASE_LIABILITIES_CURRENT`, `LEASE_LIABILITIES_NONCURRENT`, `SHORT_TERM_DEBT`, `LONG_TERM_DEBT`, `TOTAL_DEBT`, `TOTAL_EQUITY`, `STOCKHOLDER_EQUITY`, `STOCKHOLDER_EQUITY_ATTRIBUTABLE_TO_COMMON_SHARES`, `PREFERRED_EQUITY`, `EQUITY_CAPITAL`, `RESERVES`, `DEBT_TO_EQUITY`, `ENTERPRISE_VALUE` |
| Cash flow | `CASH_FROM_OPERATIONS`, `CASH_FROM_INVESTING`, `CASH_FROM_FINANCING`, `NET_CASH_FLOW`, `CAPITAL_EXPENDITURE`, `FREE_CASH_FLOW`, `DIVIDENDS_PAID`, `PREFERRED_DIVIDEND`, `SHARE_ISSUANCES`, `SHARE_REPURCHASES`, `NET_BUYBACKS_ISSUANCES` |

`FinancialReportRawMetric` has mostly the same names, plus `ISSUED_SHARE_CAPITAL`, `RETAINED_EARNINGS`, `TREASURY_STOCK`, `EPS` and `NET_INCOME_ATTRIBUTATABLE_TO_COMMON_SHARES`.

### `ReturnType` / `ForwardReturnHorizon` / `PortfolioWeights`

| Enum | Values |
| --- | --- |
| `ReturnType` | `TOTAL`, `RESIDUAL` |
| `ForwardReturnHorizon` | `FWD_1D`, `FWD_1D_2D`, `FWD_2D_3D`, `FWD_3D_5D`, `FWD_5D_21D`, `FWD_21D_63D`, `FWD_63D_126D`, `FWD_126D_252D`, `FWD_1D_21D`, `FWD_1D_63D`, `FWD_1D_126D`, `FWD_1D_252D` - see [Returns](#returns) |
| `PortfolioWeights` | `EQUAL`, `MARKET_CAP` (for `category_cumulative_returns`) |

### Mutual fund enums

| Enum | Values |
| --- | --- |
| `MFPlanType` | `DIRECT`, `REGULAR`, `INSTITUTIONAL`, `UNKNOWN` |
| `MFOptionType` | `GROWTH`, and the IDCW (dividend) options `IDCW_D` daily, `IDCW_W` weekly, `IDCW_FN` fortnightly, `IDCW_M` monthly, `IDCW_Q` quarterly, `IDCW_HY` half-yearly, `IDCW_A` annual, `IDCW_F` flexible, `IDCW_U` miscellaneous; `UNKNOWN` |
| `MFDistributionType` | `PAYOUT`, `REINVEST`, `NOT_APPLICABLE` (growth options), `UNKNOWN` |
| `MFPortfolioType` | `MAIN` (the fund), `BENCHMARK`, `ACTIVE` (fund less benchmark) - see [MFMetricLibrary](#common-parameters) |
| `MFBucketCategory` | `MARKET_CAP`, `SECTOR`, `FINANCIAL_TYPE`, `IPO`, `EARNINGS_WINDOW` - see [MFMetricLibrary](#buckets-and-brinson-attribution) |
