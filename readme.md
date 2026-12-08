# mtech Library

Python client for Method Tech's data and analytics: market data (prices, volumes, returns, futures, options, deals), corporate actions, company financials and shareholding, security reference data, universes and bucketing, return analytics, the INEC1 risk model, statistical helpers, mutual fund data, F&O exchange margins, and your organisation's uploaded datasets.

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
- [OptionsMargin](#optionsmargin)
- [UserData](#userdata)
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
    MFData, OptionsMargin, UserData,
)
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
| `CorporateData`     | Financial statement metrics and shareholding pattern                                                 |
| `SecurityInfo`      | Security master lookups: symbols, ISINs, ukeys, derivatives of an underlying, company metadata       |
| `Returns`           | Daily, cumulative, forward, category and residual returns                                            |
| `RiskDecomposition` | INEC1 risk model data and portfolio risk: exposures, volatility, variance attribution, P&L, event sensitivity |
| `StatHelpers`       | Winsorization, standardization, correlation and regression helpers                                  |
| `MFData`            | Mutual fund schemes, NAVs, returns, benchmarks, holdings, AUM, expense ratios and trades              |
| `OptionsMargin`     | NSE F&O exchange margins (SPAN + exposure) for portfolios of futures and options                     |
| `UserData`          | Datasets uploaded by your organisation in the Alpha Machine                                          |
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

- **Dates in.** Every date argument is a `DateTime` (e.g. `DateTime("20240628")`); lists of dates are `List[DateTime]`. Data starts on `cns.GLOBAL_DATA_START_DATE` (`"20100104"`); an earlier date raises a `ValueError`. The exception is `OptionsMargin`, which works from 1 Jan 2008 (NSE's SPAN file archive).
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

Flags securities whose nearest earnings release (previous or upcoming quarter) is within `[window_start_days, window_end_days]` days of `date`. Negative values are days before the release, positive values days after.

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

Financial data is point-in-time: `as_on_date` sees only results published by then, so backtests have no look-ahead. Amounts are in ₹ millions (Adani Enterprises' quarterly revenue of ₹29,180 crore shows as `291800.2`); per-share metrics are in ₹.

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
# returns pd.DataFrame -> ["msymbol_ukey", "company_name", "gics_sector", "gics_group", "gics_industry", "gics_sub_industry"]
#    msymbol_ukey                     company_name             gics_sector                        gics_group
# 0         47253            Adani Enterprises Ltd             Industrials                     Capital Goods
# 1         78194  Apollo Hospitals Enterprise Ltd             Health Care  Health Care Equipment & Services
```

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

INEC1 explains each stock's return as `market + style factors + industry factors + specific (idiosyncratic) return`. It has 40 factors: `MARKET`, style factors (`BETA`, `SIZE`, `VALUE`, `LTMOM`, `STREV`, `LOWVOL`, `LIQUIDITY`, `PROFIT`, `GROWTH`, `LEVERAGE`, `EARNYIELD`, `DIVYIELD`, `EARNVAR`) and industry factors (`BANKS`, `SOFTWARE`, `PHARMA`, ...) - `get_factor_map()` lists them. Volatilities are annualized fractions (`0.15` = 15% a year).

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
- factor covariance: `datetime, factor_name_1, AERODEF, ..., VALUE` (a 40 × 40 matrix per date)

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
# returns pd.DataFrame -> ["datetime", "amfi_mf_code", "fund_name", "scheme_name", "benchmark_name", "return"]

mf.get_cumulative_daily_benchmark_returns(start_date=sdate, end_date=edate, fund_scheme_names=schemes)
# returns pd.DataFrame -> ["fund_name", "scheme_name", "benchmark_name", "return"]
```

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

### `VOLUME_TYPE`

| Value                                 | Description                                    |
| ------------------------------------- | ---------------------------------------------- |
| `VOLUME_TYPE.MULTI_EXCHANGE_VOLUME` | NSE + BSE (default)                            |
| `VOLUME_TYPE.EXCHANGE_VOLUME`       | Primary exchange (NSE) only                    |
| `VOLUME_TYPE.MULTI_INSTRUMENT_VOLUME` | Not supported yet                             |

### `FuturesTerm`

`NEAR_MONTH`, `NEXT_MONTH`, `FAR_MONTH` - futures contracts ranked by expiry (`MarketData.get_futures_price` / `get_futures_returns`).

### `OptionType`

`CALL` (`"CE"`), `PUT` (`"PE"`) - `MarketData` options methods.

### `MarginBasis`

`END_OF_DAY`, `START_OF_DAY` - see [OptionsMargin](#basis).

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
