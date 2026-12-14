# M<c3><ad>misbrunnur

Parquet snapshots of ICES DATRAS, the Database of Trawl Surveys, built by the R
packages [opus](https://github.com/einarhjorleifsson/opus) and
[obus](https://github.com/einarhjorleifsson/obus) in work package 2 of the EU
project IMBUS.

*M<c3><ad>misbrunnur* is M<c3><ad>mir's well in Norse myth: the spring beneath Yggdrasil
whose water holds wisdom.

This repository holds no code. The data are in its
[releases](https://github.com/einarhjorleifsson/mimisbrunnur/releases), two
per build:

| Release | Built by | Contents |
|---|---|---|
| `raw-vYYYY.MM` | opus | `HH`, `HL`, `CA` and `LT` as the DATRAS web service serves them, with current ICES field names. Each file carries the data dictionary, provenance, sentinel policy, coverage and known-issues registry in its parquet footer. `datras-data-dict.html` is the dictionary rendered. |
| `tables-vYYYY.MM` | obus | `HH`, `HL` and `CA` with a haul identifier `.id`; the catch tables `HL_length` and `HL_summary`; per-record issue codes `hl_flag` and `hl_flag_code`; the lookups `species`, `length_weight` and `length_type_conversion`; and ICES's own products `CPUEL` (CPUE per length per haul) and `FL` (the FlexFile), as ICES serves them, plus `.id`. |

A raw and a tables release with the same version come from the same build.
Releases are snapshots: a new build is a new pair, and earlier pairs stay
readable at their own addresses.

## Reading the data

From R, through obus, which opens each table as a lazy DuckDB view:

```r
library(obus)
dr_con("HL_length")
```

Or with DuckDB directly, which fetches only the parts of a file a query needs:

```sql
SELECT Survey, count(*) AS hauls
FROM read_parquet('https://github.com/einarhjorleifsson/mimisbrunnur/releases/download/tables-v2026.12/HH.parquet')
GROUP BY Survey;
```

## Licence and citation

The data are ICES's, published under
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) by the
[ICES data policy](https://www.ices.dk/data/guidelines-and-policy/Pages/ICES-data-policy.aspx).
Cite them as [ICES asks](https://www.ices.dk/data/data-portals/Pages/DATRAS.aspx):

> ICES Database on Trawl Surveys (DATRAS), [Date Accessed], ICES, Copenhagen,
> Denmark. https://datras.ices.dk/

Each release states when its data were downloaded.

This is not an ICES product, and ICES has not reviewed it. The derived tables,
and any errors in them, are obus's: report them at
[obus's issues](https://github.com/einarhjorleifsson/obus/issues).

