<!-- wikiwright commands: written from the tool's own help. Run the command again instead of editing. -->

Every command of `dw.py` 0.27.0, printed from the tool's own help.

| command | what it does |
|---|---|
| [`diff`](#diff) | change data capture between two snapshots |
| [`profile`](#profile) | per-column profile with thin-data flags |
| [`check`](#check) | validate a file against a saved schema |
| [`schema-diff`](#schema-diff) | label schema changes major/minor/patch and suggest a bump |
| [`upsert`](#upsert) | insert or update rows into sqlite by key |
| [`groups`](#groups) | scan groups for medians that differ, with FDR correction |
| [`level`](#level) | which level of a hierarchy (city, area, block) to take a group median at, or a blend |
| [`compare`](#compare) | two groups: sample ratio check, permutation p, bootstrap CI |
| [`join`](#join) | report key cardinality and row counts before a join |
| [`series`](#series) | time column health: duplicates, order, gaps, offsets, stuck values |
| [`late`](#late) | how much of each recent day, week or month is in while rows still arrive |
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
| [`spar`](#spar) | price index from sales and one assessment roll, for a market or per area: no repeat sales needed |
| [`debias-weights`](#debias-weights) | sample weights that cut AVM regressivity (Fair Property Tax surrogate) |
| [`hazard`](#hazard) | hazard rate and event probability implied by a credit spread |
| [`survival`](#survival) | Kaplan-Meier time-to-event with censoring (days on market, time to sale) |
| [`shift`](#shift) | did the number of rows change at a date, beyond season and the usual swings |
| [`index`](#index) | rebuildable sqlite index over many run folders: new --since, history, seen |
| [`find`](#find) | rows by meaning: a word index picks candidates, a local embedding model may rank them |
| [`about`](#about) | print the notes of a command: how to read it and what it cannot see |

## Options for every command

```text
usage: dw.py [-h] [--encoding ENCODING] COMMAND ...

dw.py - datawright helpers, standard library only.

positional arguments:
  COMMAND
    diff               change data capture between two snapshots
    profile            per-column profile with thin-data flags
    check              validate a file against a saved schema
    schema-diff        label schema changes major/minor/patch and suggest a bump
    upsert             insert or update rows into sqlite by key
    groups             scan groups for medians that differ, with FDR correction
    level              which level of a hierarchy (city, area, block) to take a group median at,
                       or a blend
    compare            two groups: sample ratio check, permutation p, bootstrap CI
    join               report key cardinality and row counts before a join
    series             time column health: duplicates, order, gaps, offsets, stuck values
    late               how much of each recent day, week or month is in while rows still arrive
    corr               Pearson and Spearman pairs, for pruning predictors (not cause)
    bins               mean or rate of Y per quantile bin of X: shape a straight line hides
    range              NEW rows outside TRAIN's numeric range or categories
    lift               AUC, lift by depth and best cut-off of a scored file
    drift              PSI, empty share and new categories between two snapshots
    split              stable hash train/test split by key
    sim                Monte Carlo from 90% ranges with the flaw-of-averages gap
    calibrate          hit rate of 90% ranges and Brier score of probabilities
    rate               beta posterior interval for a rate from few hits
    dedupe             one row per key: exact repeats vs conflicting rows
    fd                 does one column set determine another: duplicated facts that drift
    normalize          fold case and whitespace spellings with a saved, reapplied map
    ratio              IAAO ratio study: level, COD, PRD, PRB, VEI of assessed value vs sale price
    conformal          split conformal prediction intervals with a coverage check
    repeat             repeat-sales price index (BMN / Case-Shiller) from sales of the same homes
    hedonic            log-price regression: implicit attribute prices, pricing error, Moran's I
    unsmooth           Geltner reverse filter for appraisal-smoothed returns
    spar               price index from sales and one assessment roll, for a market or per area:
                       no repeat sales needed
    debias-weights     sample weights that cut AVM regressivity (Fair Property Tax surrogate)
    hazard             hazard rate and event probability implied by a credit spread
    survival           Kaplan-Meier time-to-event with censoring (days on market, time to sale)
    shift              did the number of rows change at a date, beyond season and the usual swings
    index              rebuildable sqlite index over many run folders: new --since, history, seen
    find               rows by meaning: a word index picks candidates, a local embedding model may
                       rank them
    about              print the notes of a command: how to read it and what it cannot see

options:
  -h, --help           show this help message and exit
  --encoding ENCODING  text encoding of input files
```

## diff

Change data capture between two snapshots

<details><summary>Usage and options</summary>

```text
usage: dw.py diff [-h] --key KEY [--fields FIELDS] [--move MOVE] [--min-rows MIN_ROWS]
                  [--show SHOW] [--json]
                  old new

positional arguments:
  old                  the earlier snapshot, CSV or JSON
  new                  the later snapshot

options:
  -h, --help           show this help message and exit
  --key KEY            key column(s), comma separated
  --fields FIELDS      fields that matter (default: all non-key columns)
  --move MOVE          numeric change threshold as a fraction, e.g. 0.10
  --min-rows MIN_ROWS  fewer rows than this are called thin (default 30)
  --show SHOW          changed rows to print
  --json               print the result as JSON
```

</details>

## profile

Per-column profile with thin-data flags

<details><summary>Usage and options</summary>

```text
usage: dw.py profile [-h] [--min-rows MIN_ROWS] [--json] [--schema-out SCHEMA_OUT] file

positional arguments:
  file                  CSV file, or JSON holding a list of objects

options:
  -h, --help            show this help message and exit
  --min-rows MIN_ROWS   a column with fewer filled values is marked thin (default 30)
  --json                print the result as JSON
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
  file                 CSV file, or JSON holding a list of objects

options:
  -h, --help           show this help message and exit
  --schema SCHEMA      rules to test, written by profile --schema-out and edited by hand
  --min-rows MIN_ROWS  a column with fewer filled values is reported thin (default 30)
  --key KEY            key column(s) for sample labels (default: row number)
  --show SHOW          sample keys to print per failed rule (default 5)
  --json               print the result as JSON
```

</details>

## schema-diff

Label schema changes major/minor/patch and suggest a bump

<details><summary>Usage and options</summary>

```text
usage: dw.py schema-diff [-h] [--json] old new

positional arguments:
  old         the earlier schema file
  new         the later schema file

options:
  -h, --help  show this help message and exit
  --json      print the result as JSON
```

</details>

## upsert

Insert or update rows into sqlite by key

<details><summary>Usage and options</summary>

```text
usage: dw.py upsert [-h] --table TABLE --key KEY [--json] file db

positional arguments:
  file           CSV file, or JSON holding a list of objects
  db             sqlite file, made when it is missing

options:
  -h, --help     show this help message and exit
  --table TABLE  table to write to, made when it is missing
  --key KEY      key column(s), comma separated
  --json         print the result as JSON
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
  file                 CSV file, or JSON holding a list of objects

options:
  -h, --help           show this help message and exit
  --group GROUP        column that names the group
  --value VALUE        number whose median is compared
  --min-rows MIN_ROWS  a smaller group is reported thin and not tested (default 30)
  --fdr FDR            share of flagged groups that may be chance (false discovery rate, default
                       0.10)
  --boot BOOT          bootstrap draws for the error of each median (default 1000)
  --seed SEED          seed of the draws (default 0)
  --json               print the result as JSON
```

</details>

## level

Which level of a hierarchy (city, area, block) to take a group median at, or a blend

<details><summary>Usage and options</summary>

```text
usage: dw.py level [-h] --value VALUE --levels LEVELS [--key KEY] [--relative]
                   [--min-rows MIN_ROWS] [--seed SEED] [--out OUT] [--json]
                   file

positional arguments:
  file                 CSV file, or JSON holding a list of objects

options:
  -h, --help           show this help message and exit
  --value VALUE        number to compare, e.g. price per square foot
  --levels LEVELS      group columns, broad to fine, comma separated, e.g. city,area,block
  --key KEY            unit column(s): rows of one unit (a home sold twice) are held out together
  --relative           misses in percent: exp of the mean absolute log error, minus 1 (prices,
                       rents)
  --min-rows MIN_ROWS  the usual rule to compare with: finest group this large
  --seed SEED          seed that decides which rows are held out (default 0)
  --out OUT            all rows plus what the advice in use expects for each, from other rows only
  --json               print the result as JSON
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
  file                  CSV file, or JSON holding a list of objects

options:
  -h, --help            show this help message and exit
  --group GROUP         column that holds the two group names
  --value VALUE         number to compare
  --ratio RATIO         planned split, e.g. 50:50, in alphabetical order of group names (default
                        equal)
  --key KEY             unit key column(s); flags keys found in both groups
  --stat {mean,median}  what to compare (default mean)
  --perm PERM           shuffles for the p-value (default 2000, 0 = none)
  --boot BOOT           bootstrap draws for the interval (default 2000)
  --min-rows MIN_ROWS   a smaller group is called thin (default 30)
  --seed SEED           seed of the shuffles and draws (default 0)
  --json                print the result as JSON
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
  left                  the left table, CSV or JSON
  right                 the right table

options:
  -h, --help            show this help message and exit
  --key KEY             key column(s) of the left table, comma separated
  --right-key RIGHT_KEY
                        key column(s) of the right table, when they have other names
  --expect {one-to-one,many-to-one,one-to-many}
                        exit 1 when the keys do not fit this kind of join
  --json                print the result as JSON
```

</details>

## series

Time column health: duplicates, order, gaps, offsets, stuck values

<details><summary>Usage and options</summary>

```text
usage: dw.py series [-h] --time TIME [--key KEY] [--json] file

positional arguments:
  file         CSV file, or JSON holding a list of objects

options:
  -h, --help   show this help message and exit
  --time TIME  column with the time stamp
  --key KEY    series key column(s); checks each series apart
  --json       print the result as JSON
```

</details>

## late

How much of each recent day, week or month is in while rows still arrive

<details><summary>Usage and options</summary>

```text
usage: dw.py late [-h] --event EVENT [--arrived ARRIVED] [--by {day,week,month,quarter,year}]
                  [--count COUNT] [--as-of AS_OF] [--since SINCE] [--horizon HORIZON]
                  [--enough ENOUGH] [--show SHOW] [--json]
                  file

positional arguments:
  file                  CSV file, or JSON holding a list of objects

options:
  -h, --help            show this help message and exit
  --event EVENT         column with the day it happened
  --arrived ARRIVED     column with the day the row came in (created, recorded, first seen); leave
                        it out when FILE comes from `index build`: the first run that holds a key
                        counts
  --by {day,week,month,quarter,year}
                        length of a period (default month)
  --count COUNT         column with the number of rows per line, or an amount to add up
  --as-of AS_OF         look at the file as it stood on this day (default: the last arrival)
  --since SINCE         learn only from what happened from this day on
  --horizon HORIZON     days after the event when a row counts as final (default: a third of the
                        history, at most 365)
  --enough ENOUGH       share of a period that is enough (default 0.95)
  --show SHOW           finished periods to list
  --json                print the result as JSON
```

</details>

## corr

Pearson and Spearman pairs, for pruning predictors (not cause)

<details><summary>Usage and options</summary>

```text
usage: dw.py corr [-h] [--cols COLS] [--min MIN] [--perm PERM] [--seed SEED] [--json] file

positional arguments:
  file         CSV file, or JSON holding a list of objects

options:
  -h, --help   show this help message and exit
  --cols COLS  columns to test (default: all numeric)
  --min MIN    list pairs with |r| at or above this
  --perm PERM  permutations for a p-value per pair
  --seed SEED  seed of the shuffles (default 0)
  --json       print the result as JSON
```

</details>

## bins

Mean or rate of Y per quantile bin of X: shape a straight line hides

<details><summary>Usage and options</summary>

```text
usage: dw.py bins [-h] --x X --y Y [--bins BINS] [--min-rows MIN_ROWS] [--by BY] [--json] file

positional arguments:
  file                 CSV file, or JSON holding a list of objects

options:
  -h, --help           show this help message and exit
  --x X                number to cut into bins
  --y Y                number or 0/1 outcome to average in each bin
  --bins BINS          bins with about the same number of rows (default 10)
  --min-rows MIN_ROWS  fewest rows a bin
  --by BY              one table per value of this column (loan type, county)
  --json               print the result as JSON
```

</details>

## range

NEW rows outside TRAIN's numeric range or categories

<details><summary>Usage and options</summary>

```text
usage: dw.py range [-h] [--cols COLS] [--key KEY] [--json] train new

positional arguments:
  train        the rows the model was fitted on, CSV or JSON
  new          the rows to predict

options:
  -h, --help   show this help message and exit
  --cols COLS  columns to check, comma separated (default: all shared ones)
  --key KEY    key column(s) for sample labels (default: row number)
  --json       print the result as JSON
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
  file                  CSV file, or JSON holding a list of objects

options:
  -h, --help            show this help message and exit
  --score SCORE         column with the model's score, higher = more likely
  --label LABEL         0/1, yes/no or true/false outcome column
  --depths DEPTHS       fractions of rows, e.g. 0.05,0.1,0.2
  --benefit BENEFIT     value per row of TP,FP,FN,TN against doing nothing, e.g. 10,-2,0,0
  --budget BUDGET       most rows you can target
  --deploy-rate DEPLOY_RATE
                        positive rate expected in use
  --json                print the result as JSON
```

</details>

## drift

PSI, empty share and new categories between two snapshots

<details><summary>Usage and options</summary>

```text
usage: dw.py drift [-h] [--cols COLS] [--psi PSI] [--json] old new

positional arguments:
  old          the rows the model was fitted on, or the last pull
  new          the new pull

options:
  -h, --help   show this help message and exit
  --cols COLS  columns to compare, comma separated (default: all shared ones)
  --psi PSI    warn above this PSI (convention, default 0.2)
  --json       print the result as JSON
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
  file                  CSV file, or JSON holding a list of objects

options:
  -h, --help            show this help message and exit
  --key KEY             column(s) that decide the side: rows with the same key stay together
  --test TEST           share of rows for the test file (default 0.2)
  --seed SEED           another value gives another split (default 0)
  --out-train OUT_TRAIN
                        file for the training rows
  --out-test OUT_TEST   file for the test rows
```

</details>

## sim

Monte Carlo from 90% ranges with the flaw-of-averages gap

<details><summary>Usage and options</summary>

```text
usage: dw.py sim [-h] --expr EXPR [--n N] [--seed SEED] [--over OVER] [--tol TOL] [--json] file

positional arguments:
  file         CSV with name,dist,lo,hi: one line per input

options:
  -h, --help   show this help message and exit
  --expr EXPR  arithmetic over input names, e.g. rent*12/cap
  --n N        trials (default 10000)
  --seed SEED  seed of the trials (default 0)
  --over OVER  report P(result > X); repeatable
  --tol TOL    largest P5/P95 move between seeds
  --json       print the result as JSON
```

</details>

## calibrate

Hit rate of 90% ranges and Brier score of probabilities

<details><summary>Usage and options</summary>

```text
usage: dw.py calibrate [-h] [--nominal NOMINAL] [--json] file

positional arguments:
  file               CSV with lo,hi,actual or p,outcome: one line per estimate

options:
  -h, --help         show this help message and exit
  --nominal NOMINAL  share the ranges were meant to hold (default 0.9)
  --json             print the result as JSON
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
  --hits HITS          tries where it happened
  --misses MISSES      tries where it did not
  --prior-lo PRIOR_LO  low end of a 90% range you believed before the data; goes with --prior-hi
  --prior-hi PRIOR_HI  high end of that range
  --json               print the result as JSON
```

</details>

## dedupe

One row per key: exact repeats vs conflicting rows

<details><summary>Usage and options</summary>

```text
usage: dw.py dedupe [-h] --key KEY [--keep {first,last,merge}] --out OUT [--show SHOW] [--json]
                    file

positional arguments:
  file                  CSV file, or JSON holding a list of objects

options:
  -h, --help            show this help message and exit
  --key KEY             column(s) that should be unique, comma separated
  --keep {first,last,merge}
                        row to keep per key; merge also fills its blanks from the others (default
                        first)
  --out OUT             file for the kept rows
  --show SHOW           conflicting keys to print (default 5)
  --json                print the result as JSON
```

</details>

## fd

Does one column set determine another: duplicated facts that drift

<details><summary>Usage and options</summary>

```text
usage: dw.py fd [-h] [--given GIVEN] [--determines DETERMINES] [--scan] [--show SHOW] [--json]
                file

positional arguments:
  file                  CSV file, or JSON holding a list of objects

options:
  -h, --help            show this help message and exit
  --given GIVEN         column(s) that should decide the others, comma separated
  --determines DETERMINES
                        column(s) that should have one value per --given
  --scan                list single-column dependencies that hold
  --show SHOW           keys with more than one value to print (default 5)
  --json                print the result as JSON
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
  file               CSV file, or JSON holding a list of objects

options:
  -h, --help         show this help message and exit
  --cols COLS        text columns to fold, comma separated
  --map MAP          a map saved earlier (columns column,from,to) to apply again
  --out OUT          file for the folded rows
  --map-out MAP_OUT  save the map used, for the next pull
  --show SHOW        folded spellings to print per column (default 10)
  --json             print the result as JSON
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
  file               CSV file, or JSON holding a list of objects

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
  --cod-max COD_MAX  largest COD that passes (default 15, homes)
  --cod-min COD_MIN  a COD below this hints at values copied from sales (default 5)
  --json             print the result as JSON
```

</details>

## conformal

Split conformal prediction intervals with a coverage check

<details><summary>Usage and options</summary>

```text
usage: dw.py conformal [-h] [--new NEW] --target TARGET [--pred PRED] [--lo LO] [--hi HI]
                       [--alpha ALPHA] [--relative] [--by BY] [--per-group]
                       [--min-group MIN_GROUP] [--date DATE] [--lag LAG] [--window WINDOW]
                       [--feedback FEEDBACK] [--lat LAT] [--lon LON] [--bandwidth BANDWIDTH]
                       [--out OUT] [--json]
                       calib

positional arguments:
  calib                 held-out rows with target and prediction, never used in fitting

options:
  -h, --help            show this help message and exit
  --new NEW             rows to give intervals; with the target present, coverage is checked
  --target TARGET       column with the real value
  --pred PRED           point prediction column (or use --lo/--hi)
  --lo LO               lower quantile prediction column: conformalized quantile regression
  --hi HI               upper quantile prediction column
  --alpha ALPHA         share of rows the range may miss (default 0.1)
  --relative            multiplicative band from log residuals (prices)
  --by BY               report coverage per group
  --per-group           give each --by group its own width, not only a check
  --min-group MIN_GROUP
                        a group with fewer rows uses the overall width
  --date DATE           date column (YYYY-MM-DD): recalibrate every month on the latest known
                        rows, those of --new included once their target is known
  --lag LAG             with --date: days before a target becomes known
  --window WINDOW       with --date: latest rows used (per group); rows dated the same as the
                        oldest of them all count, so month-dated files use whole months
  --feedback FEEDBACK   with --date: tighten or loosen a group's level by this times its latest
                        coverage error (adaptive conformal inference; 0.1 is a fair start)
  --lat LAT             with --lon: weight calibration rows by distance (spatial conformal)
  --lon LON             longitude column, goes with --lat
  --bandwidth BANDWIDTH
                        kernel bandwidth in km for --lat/--lon
  --out OUT             file for the --new rows with their ranges
  --json                print the result as JSON
```

</details>

## repeat

Repeat-sales price index (BMN / Case-Shiller) from sales of the same homes

<details><summary>Usage and options</summary>

```text
usage: dw.py repeat [-h] --id ID --date DATE --price PRICE [--by-period {month,quarter,year}]
                    [--weighted] [--min-pairs MIN_PAIRS] [--by BY] [--lat LAT] [--lon LON]
                    [--weights WEIGHTS] [--weight-col WEIGHT_COL] [--min-half MIN_HALF]
                    [--out OUT] [--json]
                    file

positional arguments:
  file                  CSV file, or JSON holding a list of objects

options:
  -h, --help            show this help message and exit
  --id ID               home / parcel id column
  --date DATE           sale date column, ISO (YYYY-MM-DD or YYYY-MM)
  --price PRICE         sale price column
  --by-period {month,quarter,year}
                        length of an index period (default quarter)
  --weighted            Case-Shiller interval weights (long gaps count less)
  --min-pairs MIN_PAIRS
                        flag periods touched by fewer pairs
  --by BY               area column: one index per area, thin areas joined to the nearest
  --lat LAT             with --by and --lon: coordinates, to find the nearest area
  --lon LON             longitude column, goes with --lat
  --weights WEIGHTS     with --by: CSV of area and size (homes, value) for a total that weighs
                        areas by size, not by sales
  --weight-col WEIGHT_COL
                        size column in --weights (default: weight)
  --min-half MIN_HALF   with --by: pairs that must touch both periods of a step (default 40)
  --out OUT             with --by: write area, period, index as CSV
  --json                print the result as JSON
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
  file             CSV file, or JSON holding a list of objects

options:
  -h, --help       show this help message and exit
  --target TARGET  sale price column
  --x X            numeric attribute columns, comma separated (log them first if skewed)
  --cat CAT        category columns, comma separated; the most common level is the base
  --key KEY        id column for the underpriced list; with --area use the home's id, so its other
                   sales are not its neighbours
  --lat LAT        latitude column; with --lon the errors are tested for location
  --lon LON        longitude column, goes with --lat
  --k K            nearest neighbours for Moran's I
  --area [K]       take the area out of the pricing errors, using the K nearest rows (16 if no
                   number is given)
  --perms PERMS    shuffles for the Moran's I test (default 499)
  --seed SEED      seed of the shuffles (default 0)
  --show SHOW      homes priced low to print (default 10)
  --out OUT        rows with fitted value and pricing error
  --json           print the result as JSON
```

</details>

## unsmooth

Geltner reverse filter for appraisal-smoothed returns

<details><summary>Usage and options</summary>

```text
usage: dw.py unsmooth [-h] --col COL [--a A] [--out OUT] [--json] file

positional arguments:
  file        CSV file, or JSON holding a list of objects

options:
  -h, --help  show this help message and exit
  --col COL   period return column, oldest first
  --a A       smoothing weight; default: lag-1 autocorrelation
  --out OUT   file for the rows with the unsmoothed return
  --json      print the result as JSON
```

</details>

## spar

Price index from sales and one assessment roll, for a market or per area: no repeat sales needed

<details><summary>Usage and options</summary>

```text
usage: dw.py spar [-h] --price PRICE --value VALUE --date DATE [--id ID] [--by BY]
                  [--by-period {month,quarter,year}] [--shrink SHRINK] [--min-sales MIN_SALES]
                  [--out OUT] [--json]
                  file

positional arguments:
  file                  CSV file, or JSON holding a list of objects

options:
  -h, --help            show this help message and exit
  --price PRICE         sale price column
  --value VALUE         assessed value column; every row from the same roll
  --date DATE           sale date column (YYYY-MM-DD)
  --id ID               home column: finds repeated rows and values taken from more than one roll
  --by BY               area column: one index per area as well
  --by-period {month,quarter,year}
                        length of an index period (default year)
  --shrink SHRINK       sales in a period at which an area counts half and the market half
                        (default 10; 0 = area alone)
  --min-sales MIN_SALES
                        flag periods with fewer sales
  --out OUT             write period, index and sales as CSV, per area with --by
  --json                print the result as JSON
```

</details>

## debias-weights

Sample weights that cut AVM regressivity (Fair Property Tax surrogate)

<details><summary>Usage and options</summary>

```text
usage: dw.py debias-weights [-h] --price PRICE [--rho RHO] [--col COL] [--out OUT] [--json] file

positional arguments:
  file           CSV file, or JSON holding a list of objects

options:
  -h, --help     show this help message and exit
  --price PRICE  sale price column of the training sales
  --rho RHO      strength; 0 = plain least squares
  --col COL      name of the weight column written with --out
  --out OUT      file for the rows with their weight
  --json         print the result as JSON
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
  --json               print the result as JSON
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
  file           CSV file, or JSON holding a list of objects

options:
  -h, --help     show this help message and exit
  --time TIME    duration column (days listed, months to default)
  --event EVENT  1/true/yes/sold = happened; anything else = censored (still waiting)
  --group GROUP  column to split by; two groups also get a log-rank test
  --conf CONF    confidence of the bands (default 0.95)
  --curve        print the step curve with bands
  --json         print the result as JSON
```

</details>

## shift

Did the number of rows change at a date, beyond season and the usual swings

<details><summary>Usage and options</summary>

```text
usage: dw.py shift [-h] --date DATE --event EVENT [--announced ANNOUNCED] [--count COUNT]
                   [--every {month,week}] [--window WINDOW] [--from START] [--until UNTIL]
                   [--as-is] [--json]
                   file

positional arguments:
  file                  CSV file, or JSON holding a list of objects

options:
  -h, --help            show this help message and exit
  --date DATE           date column, ISO (YYYY-MM-DD, or YYYY-MM with --every month)
  --event EVENT         the day it took effect, YYYY-MM-DD
  --announced ANNOUNCED
                        the day it became known, when earlier
  --count COUNT         column of totals to add up; default: each row counts one
  --every {month,week}  period to count by (default month)
  --window WINDOW       months or weeks after the event to judge (default: all, up to a year)
  --from START          ignore rows before this day (bad or sparse early dates)
  --until UNTIL         last day the file is complete for; default: the period of the newest row
                        is left out
  --as-is               the file is right: no row means 0, repeated rows count, unreadable totals
                        are skipped
  --json                print the result as JSON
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
                        build the index, list the runs, list new keys, or look up keys
  db                    sqlite file (a cache: rebuilt, never migrated; keep it out of git)
  keys                  keys for history or seen (joined with | when the key has several columns)

options:
  -h, --help            show this help message and exit
  --root ROOT           build: folder whose subfolders (or files) are the runs
  --key KEY             build: key column(s), comma separated
  --glob GLOB           build: file pattern inside each run (default *.csv)
  --since SINCE         new: run name; list keys never seen up to and including it
  --show SHOW           rows to print (default 50)
  --json                print the result as JSON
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
  file                  CSV file, or JSON holding a list of objects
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
                        address of the Ollama server that runs --embed (default this computer)
  --pool POOL           candidates per query the word index hands over (default 200)
  --top TOP             rows to print per query (default 10)
  --show SHOW           characters of the other text columns to print; 0 for none
  --seen SEEN           file of row ids to leave out; the rows shown are added to it
  --json                print the result as JSON
```

</details>

## about

Print the notes of a command: how to read it and what it cannot see

<details><summary>Usage and options</summary>

```text
usage: dw.py about [-h] [name ...]

positional arguments:
  name        one or more commands, or a section of the reference pages; none lists them all

options:
  -h, --help  show this help message and exit
```

</details>
