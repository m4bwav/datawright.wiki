<!-- wikiwright commands: written from the tool's own help. Run the command again instead of editing. -->

Every command of `dw.py` 0.24.2, printed from the tool's own help.

| command | what it does |
|---|---|
| [`diff`](#diff) | change data capture between two snapshots |
| [`profile`](#profile) | per-column profile with thin-data flags |
| [`check`](#check) | validate a file against a saved schema |
| [`schema-diff`](#schema-diff) | label schema changes major/minor/patch and suggest a bump |
| [`upsert`](#upsert) | insert or update rows into sqlite by key |
| [`groups`](#groups) | scan groups for medians that differ, with FDR correction |
| [`compare`](#compare) | two groups: sample ratio check, permutation p, bootstrap CI |
| [`join`](#join) | report key cardinality and row counts before a join |
| [`series`](#series) | time column health: duplicates, order, gaps, offsets, stuck values |
| [`corr`](#corr) | Pearson and Spearman pairs, for pruning predictors (not cause) |
| [`bins`](#bins) | mean or rate of Y per quantile bin of X: shape a straight line hides |
| [`range`](#range) | NEW rows outside TRAIN's numeric range or categories |
| [`lift`](#lift) | AUC, lift by depth and best cut-off of a scored file |
| [`drift`](#drift) | PSI, empty share and new categories between two snapshots |
| [`split`](#split) | stable hash train/test split by key |
| [`sim`](#sim) | Monte Carlo from 90% ranges with the flaw-of-averages gap |
| [`calibrate`](#calibrate) | hit rate of 90% ranges and Brier score of probabilities |
| [`rate`](#rate) | beta posterior interval for a rate from few hits |
| [`dedupe`](#dedupe) | one row per key: exact repeats vs conflicting rows |
| [`fd`](#fd) | does one column set determine another: duplicated facts that drift |
| [`normalize`](#normalize) | fold case and whitespace spellings with a saved, reapplied map |
| [`ratio`](#ratio) | IAAO ratio study: level, COD, PRD, PRB, VEI of assessed value vs sale price |
| [`conformal`](#conformal) | split conformal prediction intervals with a coverage check |
| [`repeat`](#repeat) | repeat-sales price index (BMN / Case-Shiller) from sales of the same homes |
| [`hedonic`](#hedonic) | log-price regression: implicit attribute prices, pricing error, Moran's I |
| [`unsmooth`](#unsmooth) | Geltner reverse filter for appraisal-smoothed returns |
| [`debias-weights`](#debias-weights) | sample weights that cut AVM regressivity (Fair Property Tax surrogate) |
| [`hazard`](#hazard) | hazard rate and event probability implied by a credit spread |
| [`survival`](#survival) | Kaplan-Meier time-to-event with censoring (days on market, time to sale) |
| [`index`](#index) | rebuildable sqlite index over many run folders: new --since, history, seen |
| [`find`](#find) | rows by meaning: a word index picks candidates, a local embedding model may rank them |

## Options for every command

```text
usage: dw.py [-h] [--encoding ENCODING]
             {diff,profile,check,schema-diff,upsert,groups,compare,join,series,corr,bins,range,lift,drift,split,sim,calibrate,rate,dedupe,fd,normalize,ratio,conformal,repeat,hedonic,unsmooth,debias-weights,hazard,survival,index,find} ...

dw.py - datawright helpers, standard library only.

positional arguments:
  {diff,profile,check,schema-diff,upsert,groups,compare,join,series,corr,bins,range,lift,drift,split,sim,calibrate,rate,dedupe,fd,normalize,ratio,conformal,repeat,hedonic,unsmooth,debias-weights,hazard,survival,index,find}
    diff                change data capture between two snapshots
    profile             per-column profile with thin-data flags
    check               validate a file against a saved schema
    schema-diff         label schema changes major/minor/patch and suggest a bump
    upsert              insert or update rows into sqlite by key
    groups              scan groups for medians that differ, with FDR correction
    compare             two groups: sample ratio check, permutation p, bootstrap CI
    join                report key cardinality and row counts before a join
    series              time column health: duplicates, order, gaps, offsets, stuck values
    corr                Pearson and Spearman pairs, for pruning predictors (not cause)
    bins                mean or rate of Y per quantile bin of X: shape a straight line hides
    range               NEW rows outside TRAIN's numeric range or categories
    lift                AUC, lift by depth and best cut-off of a scored file
    drift               PSI, empty share and new categories between two snapshots
    split               stable hash train/test split by key
    sim                 Monte Carlo from 90% ranges with the flaw-of-averages gap
    calibrate           hit rate of 90% ranges and Brier score of probabilities
    rate                beta posterior interval for a rate from few hits
    dedupe              one row per key: exact repeats vs conflicting rows
    fd                  does one column set determine another: duplicated facts that drift
    normalize           fold case and whitespace spellings with a saved, reapplied map
    ratio               IAAO ratio study: level, COD, PRD, PRB, VEI of assessed value vs sale
                        price
    conformal           split conformal prediction intervals with a coverage check
    repeat              repeat-sales price index (BMN / Case-Shiller) from sales of the same homes
    hedonic             log-price regression: implicit attribute prices, pricing error, Moran's I
    unsmooth            Geltner reverse filter for appraisal-smoothed returns
    debias-weights      sample weights that cut AVM regressivity (Fair Property Tax surrogate)
    hazard              hazard rate and event probability implied by a credit spread
    survival            Kaplan-Meier time-to-event with censoring (days on market, time to sale)
    index               rebuildable sqlite index over many run folders: new --since, history, seen
    find                rows by meaning: a word index picks candidates, a local embedding model
                        may rank them

options:
  -h, --help            show this help message and exit
  --encoding ENCODING   text encoding of input files
```

## diff

Change data capture between two snapshots

<details><summary>Usage and options</summary>

```text
usage: dw.py diff [-h] --key KEY [--fields FIELDS] [--move MOVE] [--min-rows MIN_ROWS]
                  [--show SHOW] [--json]
                  old new

positional arguments:
  old
  new

options:
  -h, --help           show this help message and exit
  --key KEY            key column(s), comma separated
  --fields FIELDS      fields that matter (default: all non-key columns)
  --move MOVE          numeric change threshold as a fraction, e.g. 0.10
  --min-rows MIN_ROWS
  --show SHOW          changed rows to print
  --json
```

</details>

## profile

Per-column profile with thin-data flags

<details><summary>Usage and options</summary>

```text
usage: dw.py profile [-h] [--min-rows MIN_ROWS] [--json] [--schema-out SCHEMA_OUT] file

positional arguments:
  file

options:
  -h, --help            show this help message and exit
  --min-rows MIN_ROWS
  --json
  --schema-out SCHEMA_OUT
                        write a draft schema JSON to this path
```

</details>

## check

Validate a file against a saved schema

<details><summary>Usage and options</summary>

```text
usage: dw.py check [-h] --schema SCHEMA [--min-rows MIN_ROWS] [--key KEY] [--show SHOW] [--json]
                   file

positional arguments:
  file

options:
  -h, --help           show this help message and exit
  --schema SCHEMA
  --min-rows MIN_ROWS
  --key KEY            key column(s) for sample labels (default: row number)
  --show SHOW
  --json
```

</details>

## schema-diff

Label schema changes major/minor/patch and suggest a bump

<details><summary>Usage and options</summary>

```text
usage: dw.py schema-diff [-h] [--json] old new

positional arguments:
  old
  new

options:
  -h, --help  show this help message and exit
  --json
```

</details>

## upsert

Insert or update rows into sqlite by key

<details><summary>Usage and options</summary>

```text
usage: dw.py upsert [-h] --table TABLE --key KEY [--json] file db

positional arguments:
  file
  db

options:
  -h, --help     show this help message and exit
  --table TABLE
  --key KEY      key column(s), comma separated
  --json
```

</details>

## groups

Scan groups for medians that differ, with FDR correction

<details><summary>Usage and options</summary>

```text
usage: dw.py groups [-h] --group GROUP --value VALUE [--min-rows MIN_ROWS] [--fdr FDR]
                    [--boot BOOT] [--seed SEED] [--json]
                    file

positional arguments:
  file

options:
  -h, --help           show this help message and exit
  --group GROUP
  --value VALUE
  --min-rows MIN_ROWS
  --fdr FDR
  --boot BOOT
  --seed SEED
  --json
```

</details>

## compare

Two groups: sample ratio check, permutation p, bootstrap CI

<details><summary>Usage and options</summary>

```text
usage: dw.py compare [-h] --group GROUP --value VALUE [--ratio RATIO] [--key KEY]
                     [--stat {mean,median}] [--perm PERM] [--boot BOOT] [--min-rows MIN_ROWS]
                     [--seed SEED] [--json]
                     file

positional arguments:
  file

options:
  -h, --help            show this help message and exit
  --group GROUP
  --value VALUE
  --ratio RATIO         planned split, e.g. 50:50, in alphabetical order of group names (default
                        equal)
  --key KEY             unit key column(s); flags keys found in both groups
  --stat {mean,median}
  --perm PERM
  --boot BOOT
  --min-rows MIN_ROWS
  --seed SEED
  --json
```

</details>

## join

Report key cardinality and row counts before a join

<details><summary>Usage and options</summary>

```text
usage: dw.py join [-h] --key KEY [--right-key RIGHT_KEY]
                  [--expect {one-to-one,many-to-one,one-to-many}] [--json]
                  left right

positional arguments:
  left
  right

options:
  -h, --help            show this help message and exit
  --key KEY
  --right-key RIGHT_KEY
  --expect {one-to-one,many-to-one,one-to-many}
  --json
```

</details>

## series

Time column health: duplicates, order, gaps, offsets, stuck values

<details><summary>Usage and options</summary>

```text
usage: dw.py series [-h] --time TIME [--key KEY] [--json] file

positional arguments:
  file

options:
  -h, --help   show this help message and exit
  --time TIME
  --key KEY    series key column(s); checks each series apart
  --json
```

</details>

## corr

Pearson and Spearman pairs, for pruning predictors (not cause)

<details><summary>Usage and options</summary>

```text
usage: dw.py corr [-h] [--cols COLS] [--min MIN] [--perm PERM] [--seed SEED] [--json] file

positional arguments:
  file

options:
  -h, --help   show this help message and exit
  --cols COLS  columns to test (default: all numeric)
  --min MIN    list pairs with |r| at or above this
  --perm PERM  permutations for a p-value per pair
  --seed SEED
  --json
```

</details>

## bins

Mean or rate of Y per quantile bin of X: shape a straight line hides

<details><summary>Usage and options</summary>

```text
usage: dw.py bins [-h] --x X --y Y [--bins BINS] [--min-rows MIN_ROWS] [--by BY] [--json] file

positional arguments:
  file

options:
  -h, --help           show this help message and exit
  --x X
  --y Y
  --bins BINS
  --min-rows MIN_ROWS  fewest rows a bin
  --by BY              one table per value of this column (loan type, county)
  --json
```

</details>

## range

NEW rows outside TRAIN's numeric range or categories

<details><summary>Usage and options</summary>

```text
usage: dw.py range [-h] [--cols COLS] [--key KEY] [--json] train new

positional arguments:
  train
  new

options:
  -h, --help   show this help message and exit
  --cols COLS
  --key KEY    key column(s) for sample labels (default: row number)
  --json
```

</details>

## lift

AUC, lift by depth and best cut-off of a scored file

<details><summary>Usage and options</summary>

```text
usage: dw.py lift [-h] --score SCORE --label LABEL [--depths DEPTHS] [--benefit BENEFIT]
                  [--budget BUDGET] [--deploy-rate DEPLOY_RATE] [--json]
                  file

positional arguments:
  file

options:
  -h, --help            show this help message and exit
  --score SCORE
  --label LABEL         0/1, yes/no or true/false outcome column
  --depths DEPTHS       fractions of rows, e.g. 0.05,0.1,0.2
  --benefit BENEFIT     value per row of TP,FP,FN,TN against doing nothing, e.g. 10,-2,0,0
  --budget BUDGET       most rows you can target
  --deploy-rate DEPLOY_RATE
                        positive rate expected in use
  --json
```

</details>

## drift

PSI, empty share and new categories between two snapshots

<details><summary>Usage and options</summary>

```text
usage: dw.py drift [-h] [--cols COLS] [--psi PSI] [--json] old new

positional arguments:
  old
  new

options:
  -h, --help   show this help message and exit
  --cols COLS
  --psi PSI    warn above this PSI (convention, default 0.2)
  --json
```

</details>

## split

Stable hash train/test split by key

<details><summary>Usage and options</summary>

```text
usage: dw.py split [-h] --key KEY [--test TEST] [--seed SEED] --out-train OUT_TRAIN
                   --out-test OUT_TEST
                   file

positional arguments:
  file

options:
  -h, --help            show this help message and exit
  --key KEY
  --test TEST
  --seed SEED
  --out-train OUT_TRAIN
  --out-test OUT_TEST
```

</details>

## sim

Monte Carlo from 90% ranges with the flaw-of-averages gap

<details><summary>Usage and options</summary>

```text
usage: dw.py sim [-h] --expr EXPR [--n N] [--seed SEED] [--over OVER] [--tol TOL] [--json] file

positional arguments:
  file

options:
  -h, --help   show this help message and exit
  --expr EXPR  arithmetic over input names, e.g. rent*12/cap
  --n N
  --seed SEED
  --over OVER  report P(result > X); repeatable
  --tol TOL    largest P5/P95 move between seeds
  --json
```

</details>

## calibrate

Hit rate of 90% ranges and Brier score of probabilities

<details><summary>Usage and options</summary>

```text
usage: dw.py calibrate [-h] [--nominal NOMINAL] [--json] file

positional arguments:
  file

options:
  -h, --help         show this help message and exit
  --nominal NOMINAL
  --json
```

</details>

## rate

Beta posterior interval for a rate from few hits

<details><summary>Usage and options</summary>

```text
usage: dw.py rate [-h] --hits HITS --misses MISSES [--prior-lo PRIOR_LO] [--prior-hi PRIOR_HI]
                  [--json]

options:
  -h, --help           show this help message and exit
  --hits HITS
  --misses MISSES
  --prior-lo PRIOR_LO
  --prior-hi PRIOR_HI
  --json
```

</details>

## dedupe

One row per key: exact repeats vs conflicting rows

<details><summary>Usage and options</summary>

```text
usage: dw.py dedupe [-h] --key KEY [--keep {first,last,merge}] --out OUT [--show SHOW] [--json]
                    file

positional arguments:
  file

options:
  -h, --help            show this help message and exit
  --key KEY
  --keep {first,last,merge}
  --out OUT
  --show SHOW
  --json
```

</details>

## fd

Does one column set determine another: duplicated facts that drift

<details><summary>Usage and options</summary>

```text
usage: dw.py fd [-h] [--given GIVEN] [--determines DETERMINES] [--scan] [--show SHOW] [--json]
                file

positional arguments:
  file

options:
  -h, --help            show this help message and exit
  --given GIVEN
  --determines DETERMINES
  --scan                list single-column dependencies that hold
  --show SHOW
  --json
```

</details>

## normalize

Fold case and whitespace spellings with a saved, reapplied map

<details><summary>Usage and options</summary>

```text
usage: dw.py normalize [-h] --cols COLS [--map MAP] --out OUT [--map-out MAP_OUT] [--show SHOW]
                       [--json]
                       file

positional arguments:
  file

options:
  -h, --help         show this help message and exit
  --cols COLS
  --map MAP
  --out OUT
  --map-out MAP_OUT
  --show SHOW
  --json
```

</details>

## ratio

IAAO ratio study: level, COD, PRD, PRB, VEI of assessed value vs sale price

<details><summary>Usage and options</summary>

```text
usage: dw.py ratio [-h] --value VALUE --price PRICE [--by BY] [--trim TRIM] [--log-trim]
                   [--conf CONF] [--tiers TIERS] [--quantile] [--cod-max COD_MAX]
                   [--cod-min COD_MIN] [--json]
                   file

positional arguments:
  file

options:
  -h, --help         show this help message and exit
  --value VALUE      assessed or estimated value column
  --price PRICE      sale price column (time-adjusted if you have it)
  --by BY            group column (class, neighbourhood)
  --trim TRIM        IQR fence multiplier, 0 = no trim
  --log-trim         trim on log ratios (right-skewed data)
  --conf CONF        VEI confidence level (IAAO uses 0.90)
  --tiers TIERS      with --by: compare each group to all sales in the same price tier (N
                     quantiles, e.g. 10), so a group of dear homes is not flagged just for the
                     overall regressivity
  --quantile         quantile regression of ratio on log price at q10/q50/q90
  --cod-max COD_MAX
  --cod-min COD_MIN
  --json
```

</details>

## conformal

Split conformal prediction intervals with a coverage check

<details><summary>Usage and options</summary>

```text
usage: dw.py conformal [-h] [--new NEW] --target TARGET [--pred PRED] [--lo LO] [--hi HI]
                       [--alpha ALPHA] [--relative] [--by BY] [--lat LAT] [--lon LON]
                       [--bandwidth BANDWIDTH] [--out OUT] [--json]
                       calib

positional arguments:
  calib                 held-out rows with target and prediction, never used in fitting

options:
  -h, --help            show this help message and exit
  --new NEW             rows to give intervals; with the target present, coverage is checked
  --target TARGET
  --pred PRED           point prediction column (or use --lo/--hi)
  --lo LO               lower quantile prediction column: conformalized quantile regression
  --hi HI               upper quantile prediction column
  --alpha ALPHA
  --relative            multiplicative band from log residuals (prices)
  --by BY               report coverage per group
  --lat LAT             with --lon: weight calibration rows by distance (spatial conformal)
  --lon LON
  --bandwidth BANDWIDTH
                        kernel bandwidth in km for --lat/--lon
  --out OUT
  --json
```

</details>

## repeat

Repeat-sales price index (BMN / Case-Shiller) from sales of the same homes

<details><summary>Usage and options</summary>

```text
usage: dw.py repeat [-h] --id ID --date DATE --price PRICE [--by-period {month,quarter,year}]
                    [--weighted] [--min-pairs MIN_PAIRS] [--json]
                    file

positional arguments:
  file

options:
  -h, --help            show this help message and exit
  --id ID               home / parcel id column
  --date DATE           sale date column, ISO (YYYY-MM-DD or YYYY-MM)
  --price PRICE
  --by-period {month,quarter,year}
  --weighted            Case-Shiller interval weights (long gaps count less)
  --min-pairs MIN_PAIRS
                        flag periods touched by fewer pairs
  --json
```

</details>

## hedonic

Log-price regression: implicit attribute prices, pricing error, Moran's I

<details><summary>Usage and options</summary>

```text
usage: dw.py hedonic [-h] --target TARGET [--x X] [--cat CAT] [--key KEY] [--lat LAT] [--lon LON]
                     [--k K] [--area [K]] [--perms PERMS] [--seed SEED] [--show SHOW] [--out OUT]
                     [--json]
                     file

positional arguments:
  file

options:
  -h, --help       show this help message and exit
  --target TARGET  sale price column
  --x X            numeric attribute columns, comma separated (log them first if skewed)
  --cat CAT        category columns, comma separated; the most common level is the base
  --key KEY        id column for the underpriced list; with --area use the home's id, so its other
                   sales are not its neighbours
  --lat LAT
  --lon LON
  --k K            nearest neighbours for Moran's I
  --area [K]       take the area out of the pricing errors, using the K nearest rows (16 if no
                   number is given)
  --perms PERMS
  --seed SEED
  --show SHOW
  --out OUT        rows with fitted value and pricing error
  --json
```

</details>

## unsmooth

Geltner reverse filter for appraisal-smoothed returns

<details><summary>Usage and options</summary>

```text
usage: dw.py unsmooth [-h] --col COL [--a A] [--out OUT] [--json] file

positional arguments:
  file

options:
  -h, --help  show this help message and exit
  --col COL   period return column, oldest first
  --a A       smoothing weight; default: lag-1 autocorrelation
  --out OUT
  --json
```

</details>

## debias-weights

Sample weights that cut AVM regressivity (Fair Property Tax surrogate)

<details><summary>Usage and options</summary>

```text
usage: dw.py debias-weights [-h] --price PRICE [--rho RHO] [--col COL] [--out OUT] [--json] file

positional arguments:
  file

options:
  -h, --help     show this help message and exit
  --price PRICE  sale price column of the training sales
  --rho RHO      strength; 0 = plain least squares
  --col COL      name of the weight column written with --out
  --out OUT
  --json
```

</details>

## hazard

Hazard rate and event probability implied by a credit spread

<details><summary>Usage and options</summary>

```text
usage: dw.py hazard [-h] --spread SPREAD [--bps] [--recovery RECOVERY] [--years YEARS] [--json]

options:
  -h, --help           show this help message and exit
  --spread SPREAD      annual spread as a decimal (0.02), or bp with --bps
  --bps                --spread is in basis points
  --recovery RECOVERY  recovery rate R (default 0.40)
  --years YEARS        horizons, comma separated
  --json
```

</details>

## survival

Kaplan-Meier time-to-event with censoring (days on market, time to sale)

<details><summary>Usage and options</summary>

```text
usage: dw.py survival [-h] --time TIME --event EVENT [--group GROUP] [--conf CONF] [--curve]
                      [--json]
                      file

positional arguments:
  file

options:
  -h, --help     show this help message and exit
  --time TIME    duration column (days listed, months to default)
  --event EVENT  1/true/yes/sold = happened; anything else = censored (still waiting)
  --group GROUP  column to split by; two groups also get a log-rank test
  --conf CONF
  --curve        print the step curve with bands
  --json
```

</details>

## index

Rebuildable sqlite index over many run folders: new --since, history, seen

<details><summary>Usage and options</summary>

```text
usage: dw.py index [-h] [--root ROOT] [--key KEY] [--glob GLOB] [--since SINCE] [--show SHOW]
                   [--json]
                   {build,runs,new,history,seen} db [keys ...]

positional arguments:
  {build,runs,new,history,seen}
  db                    sqlite file (a cache: rebuilt, never migrated; keep it out of git)
  keys                  keys for history or seen (joined with | when the key has several columns)

options:
  -h, --help            show this help message and exit
  --root ROOT           build: folder whose subfolders (or files) are the runs
  --key KEY             build: key column(s), comma separated
  --glob GLOB           build: file pattern inside each run (default *.csv)
  --since SINCE         new: run name; list keys never seen up to and including it
  --show SHOW
  --json
```

</details>

## find

Rows by meaning: a word index picks candidates, a local embedding model may rank them

<details><summary>Usage and options</summary>

```text
usage: dw.py find [-h] [--queries QUERIES] --text TEXT [--id ID] [--db DB] [--embed MODEL]
                  [--embed-url EMBED_URL] [--pool POOL] [--top TOP] [--show SHOW] [--seen SEEN]
                  [--json]
                  file [query ...]

positional arguments:
  file
  query                 a full sentence, worded as the row itself might be; several are cheap

options:
  -h, --help            show this help message and exit
  --queries QUERIES     file with one query per line (# comments)
  --text TEXT           text columns, comma separated; the first (a title) counts twice
  --id ID               column that names a row (default: its number)
  --db DB               keep the index and the vectors in this sqlite file; rebuilt when FILE
                        changes
  --embed MODEL         rank the candidates by meaning with this Ollama model, e.g. embeddinggemma
  --embed-url EMBED_URL
  --pool POOL           candidates per query the word index hands over (default 200)
  --top TOP
  --show SHOW           characters of the other text columns to print; 0 for none
  --seen SEEN           file of row ids to leave out; the rows shown are added to it
  --json
```

</details>
