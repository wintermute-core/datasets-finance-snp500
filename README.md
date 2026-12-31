# S&P 500 members and changes dataset

The current members of the S&P 500 index and every change since 1996-01-02, as JSON.
You can find who was in the index on any day since then, also companies that no longer exist.

The dataset contains no prices and no index weights.

## Files

| File | Content |
|---|---|
| [`data/current.json`](data/current.json) | Current members, with sector, headquarters and SEC company number |
| [`data/changes.json`](data/changes.json) | Change log: every add, remove and ticker change, with reason and source |
| [`data/members.json`](data/members.json) | Every ticker with its first and last day in the index |
| [`last_update.json`](last_update.json) | Time of the last change, record counts and file checksums |
| [`schema/`](schema/) | JSON Schema of each file |

The source is checked each week. The files change only when the data changes. The git history contains the earlier releases.

## Use the data

A ticker is a member on day `D` if `from <= D` and (`to` is null or `to > D`).

```bash
BASE=https://raw.githubusercontent.com/wintermute-core/datasets-finance-snp500/master
curl -s $BASE/last_update.json | jq -r .last_change

# Current members as CSV
curl -s $BASE/data/current.json | jq -r '.records[] | [.ticker, .company, .sector] | @csv'

# Members on 2008-06-30
curl -s $BASE/data/members.json | jq -r --arg d 2008-06-30 '
  .records[] | select(.from <= $d and (.to == null or .to > $d)) | [.ticker, .company] | @tsv'

# Changes of 2026
curl -s $BASE/data/changes.json | jq -r '
  .records[] | select(.date >= "2026") | [.date, .action, .ticker, .new_ticker, .company, .reason] | @tsv'
```

```python
import json
from urllib.request import urlopen

BASE = "https://raw.githubusercontent.com/wintermute-core/datasets-finance-snp500/master"
periods = json.load(urlopen(f"{BASE}/data/members.json"))["records"]


def members(day):
    return sorted(p["ticker"] for p in periods if p["from"] <= day and (p["to"] is None or p["to"] > day))


print(len(members("2008-06-30")), "LEH" in members("2008-06-30"))  # 500 True
```

To replay the log yourself, read `data/changes.json` in the order of `number`. `add` puts the ticker in the set,
`remove` takes it out, `rename` replaces `ticker` with `new_ticker`. Apply all renames of one day at the same time.
The first 500 records have the reason `initial`: they are the members on 1996-01-02.

## Schema

All dates have the format `YYYY-MM-DD`. Each data file has these fields:

| Field | Type | Meaning |
|---|---|---|
| `schema_version` | integer | Version of this schema. It changes when a field is removed, renamed or gets a different meaning. |
| `last_update` | string | UTC time of the collection that last changed the data, ISO 8601. |
| `last_change` | string | Date of the newest change of the index. |
| `count` | integer | Number of records. |
| `records` | object[] | The records. |

### Record of data/current.json

| Field | Type | Meaning |
|---|---|---|
| `ticker` | string | Ticker. Share classes use a dot, for example BRK.B. |
| `company` | string | Company name. |
| `member_since` | string or null | First day of the current stay in the index. null: a member on 1996-01-02, earlier date not known. |
| `sector` | string | GICS sector. |
| `sub_industry` | string | GICS sub-industry. |
| `headquarters` | string | Headquarters location. |
| `founded` | string or null | Year of foundation, as text. It can contain a remark. |
| `cik` | string | SEC company number (CIK), 10 digits. |
| `membership_id` | string | Identifier of one continuous stay in the index: first ticker and entry date. A ticker change keeps it. |

### Record of data/changes.json

| Field | Type | Meaning |
|---|---|---|
| `number` | integer | Position in the log. Apply the changes in this order. |
| `date` | string | Effective date: the first trading day on which the change applies. |
| `action` | string | add: joins the index. remove: leaves it. rename: gets a new ticker and stays. |
| `ticker` | string | Ticker on that day. For a rename, the old ticker. |
| `new_ticker` | string or null | New ticker of a rename, otherwise null. |
| `company` | string or null | Company name at that time. |
| `reason` | string | Why the change occurred. |
| `related_ticker` | string or null | The other ticker of the change: replaced or replacing company, parent of a spin-off, or other side of a rename. |
| `note` | string or null | Details, also about uncertain dates. |
| `source_url` | string or null | Page that confirms the change. |
| `origin` | string | change_log: checked source log. wikipedia: newer change, found by this dataset. |
| `membership_id` | string | Identifier of one continuous stay in the index: first ticker and entry date. A ticker change keeps it. |

### Record of data/members.json

| Field | Type | Meaning |
|---|---|---|
| `ticker` | string | Ticker in this period. |
| `company` | string or null | Company name in this period. |
| `from` | string | First day with this ticker in the index. 1996-01-02: a member when the data starts. |
| `to` | string or null | First day without this ticker in the index. null: still a member. |
| `membership_id` | string | Identifier of one continuous stay in the index: first ticker and entry date. A ticker change keeps it. |

### last_update.json

| Field | Type | Meaning |
|---|---|---|
| `schema_version`, `last_update`, `last_change` | | As in the data files. |
| `first_day` | string | First day of the data. |
| `files` | object | For each data file: `records`, `bytes` and `sha256`. |

## What to know before you use it

- **More than 500 tickers:** some companies have two share classes in the index, for example `GOOGL` and `GOOG`.
- **Tickers are historical:** each ticker is the one that traded on that day. A ticker can later belong to a different
  company. Use `membership_id` to follow one company through a ticker change.
- **Uncertain dates:** 689 changes before 2013 have no confirmed announcement. Their date can be wrong by a day or
  more. The `note` says so.
- **New changes:** records with the origin `wikipedia` can have an announcement date instead of the effective date.
- **Before 1996:** there is no complete log, so the data does not go further back.

## Sources

The company details and the newest changes come from Wikipedia:
[List of S&P 500 companies](https://en.wikipedia.org/wiki/List_of_S%26P_500_companies) and
[Historical components of the S&P 500](https://en.wikipedia.org/wiki/Historical_components_of_the_S%26P_500).
We changed the format.

This dataset is not a product of S&P Dow Jones Indices, and they did not approve it. "S&P 500" is a trademark of its
owner. The data can have errors. It is not investment advice.

This dataset is for information only. We do not guarantee anything: the data can be wrong, incomplete or out of date.
You use it at your own risk.

## Contact

For questions, write to [datasets@wintermutecore.com](mailto:datasets@wintermutecore.com).
