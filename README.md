# evds-mcp

[![test](https://github.com/parttimegod/evds-mcp/actions/workflows/test.yml/badge.svg)](https://github.com/parttimegod/evds-mcp/actions/workflows/test.yml)
[![python](https://img.shields.io/badge/python-3.11%2B-blue)](https://www.python.org/)
[![license](https://img.shields.io/badge/license-MIT-green)](LICENSE)

Ask a model how the dollar and consumer prices move together in Türkiye and it
will report a correlation of about 0.98. Both series trend upward, so that
number says almost nothing. evds-mcp gives a model access to the Central Bank
of Türkiye's statistical database (EVDS) and runs a stationarity test before it
reports a correlation. On differenced data the same pair comes out at about
0.15, and about 0.32 at a lag of one month. The exact values are in the example
below.

My training is in econometrics, where a correlation between two trending
series is one of the first things you learn to distrust. So the ADF test is
part of the analysis tool, and its result travels with the number.

## A real example

I ran this on 2026-12-11 against the live API. The series are the average
monthly US dollar buying rate (`TP.DK.USD.A.YTL`, source TCMB) and the general
consumer price index (`TP.TUKFIY2025.GENEL`, source TÜİK), from January 2015
to October 2026.

```
analyze_relationship(
    codes=["TP.DK.USD.A.YTL", "TP.TUKFIY2025.GENEL"],
    start="2015-01-01", end="2026-10-01",
    frequency="aylık", max_lag=3,
)
```

Output, abridged (the `yorum` and `uyarilar` fields are cut here, values are
untouched):

```json
{
  "donusum": "d2",
  "korelasyon": 0.1533,
  "gozlem": 140,
  "duraganlik": {
    "TP.DK.USD.A.YTL": {"derece": 1, "p": {"seviye": 1, "logd1": 0, "d1": 0.0097}},
    "TP.TUKFIY2025.GENEL": {"derece": 2, "p": {"seviye": 0.9844, "logd1": 0.0591, "d1": 0.9581, "d2": 0}}
  },
  "ham_seviye_korelasyonu": {
    "deger": 0.9846,
    "uyari": "Bu rakamı tek başına ilişki kanıtı olarak kullanma. En az bir seride ADF birim kök hipotezi reddedilmedi; seviye korelasyonu yanıltıcı olabilir."
  },
  "gecikme": {
    "profil": {"0": 0.1533, "1": 0.318, "2": -0.0517, "3": -0.066},
    "tepe_gecikme": 1,
    "tepe_korelasyon": 0.318
  },
  "kodlar": ["TP.DK.USD.A.YTL", "TP.TUKFIY2025.GENEL"],
  "frekans": "aylık"
}
```

The field names are Turkish:

- `donusum`: the transformation applied before correlating. `d2` is the second
  difference.
- `korelasyon` and `gozlem`: the correlation on the transformed data and the
  number of observations behind it.
- `duraganlik`: ADF results per series. `derece` is the integration order
  I(d) the test rule chose, `p` holds the p-values at level (`seviye`), log
  difference (`logd1`) and successive differences (`d1`, `d2`).
- `ham_seviye_korelasyonu`: the correlation in levels, 0.9846, with a warning
  that at least one series failed to reject a unit root.
- `gecikme`: the correlation at each lag (`profil`) and the strongest one
  (`tepe_gecikme`, `tepe_korelasyon`).

In levels the two series correlate at 0.9846 over 142 months. The ADF test
does not reject a unit root in either level series (p = 1.0 for the dollar,
p = 0.9844 for prices). The tool classifies the dollar as I(1) and the price
index as I(2) in this sample, so it differences both twice. That gives 0.1533
at lag 0 and 0.318 at lag 1.

The tool also warns that the dollar series may be over-differenced by this
rule, and that the lag 1 peak was picked in the same sample and needs separate
checking. `logd1` is the difference of the logarithms of successive values, so
if a log change is what you care about, pass `transform="logd1"`. Forcing
levels with `transform="level"` returns the 0.9846 again, together with
warnings that the ADF test did not reject a unit root.

## Installation

Add the server to your MCP client's config. `uvx` downloads the package from
GitHub and runs it the first time the client starts it:

```json
{
  "mcpServers": {
    "evds": {
      "command": "uvx",
      "args": ["--from", "git+https://github.com/parttimegod/evds-mcp", "evds-mcp"],
      "env": { "EVDS_API_KEY": "your-api-key" }
    }
  }
}
```

Claude Desktop uses `claude_desktop_config.json`; Claude Code uses
`~/.claude.json`. You need Python 3.11+ and [uv](https://docs.astral.sh/uv/),
which provides `uvx`. There is no clone or virtualenv to manage.

Get a free API key at [evds3.tcmb.gov.tr](https://evds3.tcmb.gov.tr):
register, then use "Copy API Key" at the bottom of your profile page.

<details>
<summary>Working on the code instead?</summary>

```bash
git clone https://github.com/parttimegod/evds-mcp
cd evds-mcp
uv sync
uv run pytest
```

Then point the config at your checkout. The command is `uv`:

```json
{
  "mcpServers": {
    "evds": {
      "command": "uv",
      "args": ["--directory", "/path/to/evds-mcp", "run", "evds-mcp"],
      "env": { "EVDS_API_KEY": "your-api-key" }
    }
  }
}
```

</details>

## What it does

The server searches the EVDS catalogue by concept in Turkish or English, so
nobody has to remember a code like `TP.FG.J0`. It fetches one or several
series on a common date grid, and it can summarise a series without returning
its observations.

For analysis it runs ADF tests at level, on the log difference and on
successive differences. Relationship analysis picks a transformation from
those tests, scans lags if you ask for it, and runs an Engle-Granger
cointegration test when both series are classified as I(1). Search text is
normalised for Turkish letters, so `I` and `ı` match.

## Usage

Once configured, ask in plain language:

```
Get CPI and the policy rate since 2020
How far back does the house price index go?
Is there a relationship between the dollar rate and inflation?
```

Relationship analysis returns the transformation, ADF p-values, the
correlation and any requested lag profile. It also returns the level
correlation with a warning, and it returns an `esbutunlesme` block when both
series are classified as I(1). Tool output messages are in Turkish.

## Tools

### `search_series(query, limit=10)`

Finds series codes from a concept. Every session starts here. Queries work in
Turkish and English.

Returns code, name, English name, data group, frequency, source, coverage
dates and default aggregation for each match. It searches the three best
matching data groups, giving each an equal share of `limit` (at least 2). If the groups match but
no series inside them does, it returns an empty list plus the candidate groups
(`aday_gruplar`). If no group matches at all, it raises an error.

### `summarize_series(code, start, end, frequency="aylık")`

Summarises a series without returning raw observations: count, missing
values, first and last value, min, max and mean. It adds
`toplam_degisim_yuzde` (change from first to last value in percent) unless the
first value is zero. If every observation is missing, it returns only the
counts and a note.

### `get_series(codes, start, end, frequency="aylık", full=False)`

Fetches series data. Accepts several codes and returns them aligned on the
same date grid.

By default it returns a summary of the whole range plus the last 24
observations of each series. A monthly series starting in 2003 has around 280
observations, so the default keeps the response short. Pass `full=True` for
every observation. A code with no data in the range comes back with an empty
`veri` list and a note.

### `test_stationarity(code, start, end, frequency="aylık")`

Runs ADF at level. If that does not reject a unit root, it also tests the log
difference (when all values are positive) and successive differences up to the
third. Returns an I(d) classification and a transformation based on that test
rule. The classification depends on the sample and the test settings. It needs
at least 20 observations.

### `analyze_relationship(codes, start, end, frequency="aylık", transform=None, max_lag=0)`

Analyses the relationship between exactly two series, using only the dates
where both have a value. Both are tested for stationarity first, the
transformation is applied, and the output states which one was used. If both
series are classified as I(1), an Engle-Granger cointegration test is added.

- `transform`: set the transformation by hand. `logd1` is the log difference,
  `d1`, `d2` and so on are plain differences (any `dN`), and `level` (or
  `seviye`) leaves the data as it is. If you leave it out, the tool picks one
  from the ADF results: `logd1` when both series are I(1) and the log
  difference is stationary for both, otherwise `d` followed by the higher of
  the two orders. It refuses a series that is still non-stationary after three
  differences.
- `max_lag`: scan lagged relationships up to this many observations and report
  the strongest lag. 0 means contemporaneous only.

`frequency` takes English or Turkish names. English: `daily`, `business`,
`weekly`, `semimonthly`, `monthly`, `quarterly`, `semiannual`, `annual`.
Turkish: `günlük`, `işgünü`, `haftalık`, `ayda2`, `aylık`, `çeyreklik`,
`6aylık`, `yıllık`.

Dates (`start` and `end`) can be written `YYYY-MM-DD`, `DD-MM-YYYY`,
`YYYY-MM` or `YYYY`. A year or a year and month means the first day of that
period, so `2020` is read as 2020-01-01.

## Interpreting relationship output

The server has relationship analysis with ADF checks and no standalone
correlation command, so the tests and the transformation travel with the
number.

ADF uses a constant term, AIC lag selection and a 5% threshold. Failing to
reject a unit root is not proof that a series is non-stationary, and the
returned integration degree is a working classification under those settings.
Use `transform` to compare a specification you chose against the automatic
one. The output warns when its ADF result for a forced transformation does not
reject a unit root.

The analysis drops missing values and keeps only complete date pairs.
Differences and lags count the remaining observations, so a lag can span a
gap. The PostgreSQL calendar-lag method below is separate from this path.

## Optional PostgreSQL storage

`evds_mcp.depo` is an optional storage layer for series metadata and
observations. It exists for three reasons. It avoids re-fetching a series that
is already stored. It lets you query history with SQL, which the EVDS client
does not offer because it only returns one request's response. And it keeps
provenance: which fetch wrote which value, and when.

It is not installed by default. Install the extra:

```bash
uv sync --extra depo
```

`import evds_mcp` works with no database and no `psycopg` installed.
`depo.py` imports `psycopg` only when a `Depo` method actually runs, and
raises an error naming the extra if it is missing.

```python
from datetime import date
from evds_mcp.depo import Depo

depo = Depo("host=127.0.0.1 port=5432 dbname=evds user=postgres")
depo.kur()  # applies the schema, safe to call again later

depo.seri_yaz(kunye)                              # upsert one series' metadata
depo.gozlem_yaz(kod, date(2020, 1, 1), date(2020, 12, 31), gozlemler)
                                                   # bulk upsert observations,
                                                   # records a cekim audit row
depo.son_gozlemler(kod, 12)                       # last 12 observations, newest first
depo.cekimler_oku(kod)                            # fetch history for this series
depo.gecikmeli_oku(kod, 1)                        # row-wise lag (fast, gap-blind)
depo.takvim_gecikmeli_oku(kod, 1)                 # calendar-aware lag (correct on gaps)
depo.salt_okunur_sorgu("SELECT ...")              # guarded read-only SQL, see below
```

### Storage schema

| Table | Key | Stores |
|---|---|---|
| `seri` | `kod` | Series metadata and frequency |
| `cekim` | Generated ID | Requested range, fetch time and observation/NULL counts |
| `gozlem` | `(kod, tarih)` | Latest value, original period label and fetch reference |

The DDL is in [sema.sql](src/evds_mcp/sema.sql). A fetch record and its
observation upserts are committed together. If one observation fails, both
roll back. Re-fetching updates existing values instead of adding duplicates.
The fetch records remain, but previous versions of an observation value are
not retained.

A missing value is stored as `NULL`, not zero. `ham_donem` keeps the original
period label next to its parsed date. Values use `NUMERIC` for decimal
arithmetic in PostgreSQL. The EVDS client parses numbers as Python floats
before storage, so this does not preserve every digit of the original API
string. Direct `Decimal` inputs avoid that conversion.

The `(kod, tarih)` primary-key index can scan backwards for
`WHERE kod = ... ORDER BY tarih DESC LIMIT ...`. The
[240,000-row plan example](examples/sql/indeks_plani.sql) prints an
`EXPLAIN (ANALYZE, BUFFERS)` plan for that query on a temporary table, so you
can check whether a `Sort` node appears. The CI job runs the file against a
disposable PostgreSQL and fails only if the SQL errors. New installations no
longer create the duplicate DESC index; existing installations may still have
it.

### Row lag and calendar lag

`gecikmeli_oku(kod, n)` uses `LAG` over stored rows. That is suitable when all
periods are present. If January and March exist but February has no row,
March's `LAG(1)` returns January, which is two months earlier.

`takvim_gecikmeli_oku` builds a calendar with `generate_series`, joins
observations onto it and then applies `LAG`. February becomes an explicit NULL
row, so March's one-month lag is NULL. The calendar covers the locally stored
minimum and maximum dates.

Calendar lag supports daily, monthly, quarterly, semiannual and annual series.
For business-day, weekly and semimonthly series it raises `DepoHatasi`; use
`gecikmeli_oku` there.

The [SQL quality example](examples/sql/veri_kalitesi.sql) shows the same gap
case and guards percentage changes against division by zero.
[Comparing two series](examples/sql/iki_seri_karsilastirma.sql) keeps only
dates where both have values.

### Read-only SQL

`salt_okunur_sorgu(sql, limit=200, zaman_asimi_ms=5000)` runs one `SELECT`,
`WITH`, `SHOW` or `EXPLAIN` statement and returns rows as dicts. It rejects
semicolon-separated statements, runs under `transaction_read_only`, applies a
statement timeout, and uses prepared execution. Together with the
single-statement check, that blocks a `COMMIT`/`SET`-style escape chain. Only
pass it SQL you trust, because read-only execution does not make it a sandbox.

## Python API

The library can be used directly. Internal method names are in Turkish; the
MCP tool names are English.

```python
from datetime import date
from evds_mcp.client import EVDS
from evds_mcp.catalog import Katalog

with EVDS() as evds:
    k = Katalog(evds)

    k.grup_ara("inflation")                # bie_tukfiy2025
    k.seri_ara("genel", "bie_tukfiy2025")  # TP.TUKFIY2025.GENEL

    series = evds.veri(
        ["TP.TUKFIY2025.GENEL"],
        date(2025, 1, 1),
        date(2025, 5, 1),
    )
```

## Notes on the EVDS API

The service endpoint is:

```
https://evds3.tcmb.gov.tr/igmevdsms-dis/
```

Most examples online still point at `evds2.tcmb.gov.tr/service/evds/`, which
now redirects to the web interface and returns HTML.

| Topic | Behaviour |
|---|---|
| Authentication | HTTP header (`key`). It was a URL parameter before 2024 |
| Parameter format | Appended to the path: `.../igmevdsms-dis/series=TP.FG.J0&startDate=...` |
| Using `params=` | Adds a leading `?`, which the service rejects |
| Date format | `DD-MM-YYYY`. A wrong format returns a different range instead of an error |
| Bulk series endpoint | None. Series are fetched per data group |
| Column names | Request `TP.FG.J0`, response contains `TP_FG_J0` |
| International groups | Sorted alphabetically; Türkiye can be at position 470 |

In Python, `"I".lower()` returns `"i"` rather than `"ı"`, which silently
breaks search on Turkish text. Normalisation lives in `text.py`.

Responses are UTF-8. If Turkish characters look broken, the terminal code page
is the cause.

## Limits

- Only monthly frequency has been checked against the live API. The other
  frequency codes come from the EVDS documentation.
- Business-day, weekly and semimonthly series have no calendar lag in the
  PostgreSQL layer: business-day needs a holiday-aware calendar, weekly dates
  can move on holidays, and the semimonthly anchor days are not verified.
- The ADF test uses a constant term only. There is no trend variant, no KPSS
  and no structural break check.
- Automatic transformation applies the higher difference order to both series,
  which can over-difference the other one.
- Lag scanning picks the largest absolute correlation in the same sample,
  without correction for multiple comparisons or validation on new data.
- A lag peak or a cointegration result does not establish a cause. The server
  finds correlations.
- The PostgreSQL layer keeps the latest value only, not revision history, and
  numbers pass through a Python float before storage.
- Search ranking on ties prefers the shorter name, which is a weak rule, and
  archived series are detected from a label in the name.

## Roadmap

- Cache the catalogue on disk so each start does not fetch the same data.
- Test frequency codes more widely against the live API, and add a holiday
  calendar for business-day and weekly series.
- Detect archived series from coverage dates as well as the name label, and
  add ranking examples with national and regional series.
- Prepare data so that differences and lags cannot span several calendar
  periods when observations are missing.
- Add a trend ADF variant, KPSS and break checks to compare against the
  current result.
- Validate the lag peak on new data.
- Compare explicitly chosen models per series instead of one shared
  difference order.
- Keep revision history in a separate table, and handle float conversion in
  the client.

## Tests

```bash
uv run pytest          # offline, against recorded fixtures
uv run pytest -m live  # hits the real API, needs EVDS_API_KEY
uv run --extra depo pytest -m depo  # hits a real PostgreSQL
```

GitHub Actions runs the offline tests and the PostgreSQL tests in separate
jobs. The PostgreSQL job starts a disposable service and uses only test data.
Fixtures under `tests/fixtures/` are real EVDS responses.

## How this was built

AI coding agents wrote most of the code. I decided what the tool should do,
set the rules the agents worked under, and reviewed and accepted or rejected
what they returned.

## License

MIT
