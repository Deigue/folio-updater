# Adjusted Cost Base

`folio acb` replays your whole transaction ledger into an adjustedcostbase-style
buildup: units held, adjusted cost base, average cost, realized gain and what each row
gained, one row per transaction.

```bash
folio acb NVDA
```

## Three pools from one replay

Every invocation computes three grains at once and caches the result, so switching
between them costs nothing beyond re-rendering:

| Grain            | Flag                          | What it pools                          |
| ---------------- | ----------------------------- | -------------------------------------- |
| **Account type** | `-t/--type` *(default: nreg)* | All accounts of one account type       |
| **Account**      | `-a/--account`                | A single broker account                |
| **Portfolio**    | `-t all`                      | Everything you own                     |

A bare `folio acb MSFT` reports the **non-registered** pool, which is where the
CRA-relevant figures live. `--type tfsa`, `--type rrsp` and so on switch account type;
`nreg`, `personal`, `cash` and `taxable` are all accepted for non-registered.

```bash
folio acb NVDA                        # non-registered pool
folio acb NVDA --type tfsa            # every TFSA pooled together
folio acb NVDA --account IBKR-TFSA    # one broker account
folio acb NVDA --type all             # the folio pool
```

## Options

| Option            | Effect                                                         |
| ----------------- | -------------------------------------------------------------- |
| `-c/--currency`   | `CAD`, `USD`, or `both` (default: both, for USD holdings)      |
| `--from` / `--to` | Restrict to a date range, `YYYY-MM-DD`                         |
| `-y/--year YYYY`  | Shorthand for a whole calendar year                            |
| `--all`           | Include `DIVIDEND` and `FCH` rows, which never touch cost base |
| `-s/--summary`    | One row per symbol instead of a per-transaction buildup        |
| `-e/--export PATH`| Write the report to a `.xlsx`, `.csv` or `.parquet` file       |
| `-r/--refresh`    | Refetch quotes and replay the folio, ignoring the saved ledger |
| `--offline`       | Use cached quotes only; never touch the network                |

`SYMBOL` may be omitted only with `--summary` or `--export`.

## Reading the table

Rows are dated and ordered by **settlement date**, i.e. the date the cash moved and the date
whose FX rate converted it, showing the **newest first**.
The cost base itself is still replayed in trade-date order; the ordering
here is presentation only.

`Held`, `ACB` and `Avg` are running figures: the state of the pool *after* that row. A
`▲` or `▼` beside the average marks which way it moved against the chronologically
preceding row, so it still reads correctly with the newest row on top.

## Gain and Gain%

`Realized` is the running total of realized gain. `Gain` is the row's own: what a sale
earned (or a return of capital beyond the cost left), and on a buy, what those units are
worth today less what they cost, counting any split since. `Gain%` is that gain against
the buy's cost, or the cost the sale removed.

A buy's gain needs today's quote, fetched the way `folio dash` does; with no quote it
stays blank. A USD holding shows these in USD and a CAD holding in CAD; `--currency`
overrides.

> [!NOTE]
> `--from`, `--to` and `--year` filter on the **trade** date, not the settlement date shown
> in the table. A trade made late in December and settling in January therefore appears
> under the earlier year.

## Summary

`--summary` collapses the buildup to one row per symbol, carrying each pool's final
units, cost base, average cost and realized gain:

```bash
folio acb --summary                   # every symbol in the non-registered pool
folio acb --summary --type tfsa       # ... pooled across every TFSA
folio acb --summary --account WS-TFSA # ... in one account
```

**Open holdings sort first**, alphabetical within each group, with closed ones
underneath.

The `USD` columns will only appear if the pool contains USD-denominated holdings.

`--currency USD` additionally **drops the CAD-denominated holdings**, and is refused where the pool holds nothing in USD, on screen and in a `.xlsx` or `.csv` export, since every figure would be blank.

`--currency CAD` keeps both denominated holdings, but only shows the CAD columns. Since
CAD is the tax currency, the converted figures for a USD holding belong in it.

## Export

`--export PATH` writes what the command reports to a file instead of printing it,
choosing the format from the suffix (a path with none becomes a workbook):

- `.xlsx` or `.csv`: the table the command would print. `--summary` writes the summary, a
  `SYMBOL` writes its buildup, and neither writes the whole ledger for the pool.
  `--currency` and the row filters (`--type`, `--account`, `--from`, `--to`,
  `--year`, `--all`) apply as they do on screen. Cells keep full precision; only
  their display is rounded.
- `.parquet`: the report's data in full, for another program to read: the summary's
  holdings for `--summary`, the rows otherwise, with every column the engine computed
  at all three grains (CAD and USD) and each buy's Gain since buy and every row's
  Gain% where quotes priced them. The row filters (`--type`, `--account`, `--from`,
  `--to`, `--year`, `--all`) apply; `--currency` does not, so it never refuses.

```bash
folio acb NVDA --export nvda.xlsx             # one symbol's buildup
folio acb --summary --export summary.csv      # one row per symbol
folio acb --type all --year 2025 --all --export 2025.xlsx
```

`SYMBOL` may be omitted with `--export`, which is how you dump the whole ledger:

```bash
folio acb --type all --all --export full.parquet
```

## Currency

**CAD is the tax currency and is always populated.** Columns with a `USD` header are
the original-currency variant and appear only for USD-denominated holdings; for a CAD
holding they would be blank by design, so they are suppressed along with the FX rate
column.

**The CAD cost base is converted at each transaction's settlement date, not at today's
rate.**

| Event         | USDCAD | ACB (USD) | ACB (CAD) | Avg (USD) |  Avg (CAD) |
| ------------- | ------ | --------: | --------: | --------: | ---------: |
| Buy 10 @ $100 | 1.30   |     1,000 |     1,300 |    100.00 |     130.00 |
| Buy 10 @ $100 | 1.40   |     2,000 |     2,700 |    100.00 | **135.00** |

On a sale the CAD cost base comes off **proportionally**, while proceeds are converted
at that day's rate. The gap between them is the FX component of the realized gain,
which is what CRA taxes.

## What the engine knows

None of this needs configuration.

- **Account types** come from the `<BROKER>-<TYPE>` naming convention: `IBKR-TFSA` is a
  TFSA, `WS-PERSONAL` is non-registered. See [Configuration](../configuration.md) for
  the override when a name does not follow it.
- **Fee conventions** are detected per account. QuestTrade reports `Amount` net of the
  commission; Interactive Brokers and Wealthsimple report it gross with the fee charged
  separately. Each account's trades are reconciled against `Price * Units` to decide
  which, and the majority wins.
- **The sign of a fee is read, not assumed.** Brokers disagree on which sign means
  "charged", so the prevailing sign is taken per account the same way. A row carrying
  the minority sign is a rebate: Interactive Brokers splits an order across fills and
  refunds part of the commission, and those refunds are credited rather than charged.
- **Splits** only apply to the account that reported them. One corporate action reported
  by three brokers applies once to the pooled type, and three times across the three
  different account pools, since each account really did split.
- **Return of capital** reduces the cost base and moves no cash: it reclassifies a
  distribution that was already paid as a dividend.
- **Transfers** (`TFR_IN` / `TFR_OUT`) carry the cost base across without realizing a
  gain, and consume no contribution room.
- **Ticker renames** resolve through `folio symbol`, and are time-bounded: a symbol used
  *after* its rename date is treated as a different security, because symbols get reused.

## Diagnostics

Rows carrying a problem are tagged in the `Flags` column and rolled up in the footer.
The engine never silently corrects data - an oversell drives units negative rather than
clamping, so the deficit stays visible and the arithmetic recovers once the missing row
is recorded.

| Code                       | Meaning                                                      |
| -------------------------- | ------------------------------------------------------------ |
| `OVERSELL`                 | A sale of more units than the pool held                      |
| `TRANSFER_EXCEEDS_HOLDING` | A transfer out of more units than the pool held              |
| `NEGATIVE_FINAL_UNITS`     | A pool ends below zero                                       |
| `CASH_NEGATIVE`            | Cash went negative in a non-margin account                   |
| `DUPLICATE_SPLIT`          | Two split rows for the same ticker in the same account       |
| `SPLIT_WITHOUT_HOLDING`    | A split against a pool holding nothing                       |
| `ROC_EXCEEDS_ACB`          | Return of capital drove the cost base below zero             |
| `INCOME_WITHOUT_HOLDING`   | A dividend or return of capital with no holding              |
| `SETTLEMENT_BEFORE_TRADE`  | A trade that settles before it was made                      |
| `AMBIGUOUS_FEE_CONVENTION` | A trade matching neither fee convention                      |
| `FEE_CONVENTION_MISMATCH`  | A trade against its account's fee convention                 |
| `FXT_AMOUNT_INCONSISTENT`  | A conversion whose `Amount` and `Units * Price` disagree     |
| `UNKNOWN_ACCOUNT_TYPE`     | An account name the convention could not resolve             |
| `TRANSFER_UNPAIRED`        | A transfer leg with no counterpart                           |
| `TRANSFER_IN_BEFORE_OUT`   | An in-kind in leg dated before its out leg                   |
| `TRANSFER_ACROSS_YEAR_END` | An in-kind transfer whose legs fall in different years       |
| `TRANSFER_ACROSS_TYPES`    | A transfer whose legs are in different account types         |
| `SUPERFICIAL_LOSS_SUSPECT` | A realized loss with a buy of the same symbol within 30 days |

`folio acb` reports these; it does not fail on them. It always exits zero once it has
printed a table.

> [!IMPORTANT]
> **`SUPERFICIAL_LOSS_SUSPECT` marks the sale's `Gain` with ⚠.** `folio acb`
> reports the cost base and realized gain or loss before any superficial-loss adjustment.
>
> To review the flag, check whether you or an affiliated person bought or had a right
> to buy the same or identical property from 30 calendar days before the sale through
> 30 calendar days after it. Then check whether you or an affiliated person still owned
> or had a right to buy the replacement property 30 calendar days after the sale.
> Keep a record of the trades, quantities, and any resulting tax adjustment. See the
> [CRA guidance on superficial losses](https://www.canada.ca/en/revenue-agency/services/forms-publications/publications/t4037/capital-gains.html).

Two of these are deliberately narrower than they first appear:

- **`SETTLEMENT_BEFORE_TRADE` judges trades only.** This diagnostic code is only applicable
  to trade type transactions like `BUY` and `SELL`
- **`INCOME_WITHOUT_HOLDING` allows a 60-day tail.** A dividend is earned
  on its ex-date and paid weeks later, during which the holding could be sold out. The
  diagnostic is income against a pool that never held the symbol, or has not held it in months.

## Caching

The ledger is saved in `data/`: `acb.meta.json` and the two Parquet files it names. It is
reused only while nothing the replay reads has changed: the transactions, the ticker
aliases, the FX rates up to the latest settlement date, and the `accounts` config. Any
change to those, whichever command or tool makes it, and the next run replays
automatically. Every table says which it was:

```text
● acb computed just now · updated Nov 14 (2d ago)
⏱ acb cached 15m ago · quotes cached 3m ago · updated Nov 14 (2d ago)
```

The line ends with the last update's date and age, yellow once it is older than
`update.stale_days` (see [Freshness](dashboard.md#freshness)). `--refresh` forces a
replay. `--offline` uses only the quotes already cached.

## FX coverage

Cost-base conversion needs a Bank of Canada rate for every settlement date. Weekend and
holiday settlements have no rate of their own: those carry back to the previous
business day. `folio acb` tops up missing rates itself unless
`cost_basis.auto_getfx` is turned off, and only when the folio's own dates are not
already covered.
