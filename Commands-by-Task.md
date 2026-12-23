Which command does what, for `dw.py` 0.27.0. The last column leads to the command's notes: how to read its output, what it cannot see and what it was measured on. `dw.py about NAME` prints the same notes, `dw.py NAME --help` the options.

## Look at a file

| To | Command | Notes |
|---|---|---|
| see rows, blanks, spread and warnings per column | `dw.py profile FILE` | [profile](https://github.com/m4bwav/datawright/blob/v0.27.0/skills/datawright/references/files.md#profile) |
| hold the next pull to saved expectations | `dw.py check NEW --schema S.json` | [check](https://github.com/m4bwav/datawright/blob/v0.27.0/skills/datawright/references/files.md#check) |
| label a change of that schema major, minor or patch | `dw.py schema-diff OLD.json NEW.json` | [schema-diff](https://github.com/m4bwav/datawright/blob/v0.27.0/skills/datawright/references/files.md#schema-diff) |
| find gaps, duplicates and stuck values in a time column | `dw.py series FILE --time COL` | [series](https://github.com/m4bwav/datawright/blob/v0.27.0/skills/datawright/references/files.md#series) |
| tell a real drop in the newest month from rows still on their way | `dw.py late FILE --event COL --arrived COL` | [late](https://github.com/m4bwav/datawright/blob/v0.27.0/skills/datawright/references/files.md#late) |
| keep one row per key | `dw.py dedupe FILE --key a,b` | [dedupe](https://github.com/m4bwav/datawright/blob/v0.27.0/skills/datawright/references/files.md#dedupe) |
| fold spellings that differ by case or spaces | `dw.py normalize FILE --cols a,b` | [normalize](https://github.com/m4bwav/datawright/blob/v0.27.0/skills/datawright/references/files.md#normalize) |
| find facts that contradict each other (one customer, two cities) | `dw.py fd FILE --given a --determines c` | [fd](https://github.com/m4bwav/datawright/blob/v0.27.0/skills/datawright/references/files.md#fd) |

## Compare, join and store pulls

| To | Command | Notes |
|---|---|---|
| see what changed since the last pull | `dw.py diff OLD NEW --key COL` | [diff](https://github.com/m4bwav/datawright/blob/v0.27.0/skills/datawright/references/snapshots.md#diff) |
| know what a join does to the row count | `dw.py join LEFT RIGHT --key COL` | [join](https://github.com/m4bwav/datawright/blob/v0.27.0/skills/datawright/references/snapshots.md#join) |
| insert or update rows in sqlite | `dw.py upsert FILE DB --table T --key COL` | [upsert](https://github.com/m4bwav/datawright/blob/v0.27.0/skills/datawright/references/snapshots.md#upsert) |
| ask questions across many dated runs | `dw.py index build DB --root RUNS --key COL` | [index](https://github.com/m4bwav/datawright/blob/v0.27.0/skills/datawright/references/snapshots.md#index) |
| find the rows about a topic | `dw.py find FILE --text title,body "a sentence the row might hold"` | [find](https://github.com/m4bwav/datawright/blob/v0.27.0/skills/datawright/references/snapshots.md#find) |

## Fit and judge a model

| To | Command | Notes |
|---|---|---|
| set test rows aside for good | `dw.py split FILE --key id` | [split](https://github.com/m4bwav/datawright/blob/v0.27.0/skills/datawright/references/models.md#split) |
| see the shape of Y over X before a straight line | `dw.py bins FILE --x COL --y COL` | [bins](https://github.com/m4bwav/datawright/blob/v0.27.0/skills/datawright/references/models.md#bins) |
| drop predictors that say the same | `dw.py corr FILE` | [corr](https://github.com/m4bwav/datawright/blob/v0.27.0/skills/datawright/references/models.md#corr) |
| flag inputs the model never saw | `dw.py range TRAIN NEW` | [range](https://github.com/m4bwav/datawright/blob/v0.27.0/skills/datawright/references/models.md#range) |
| see whether the inputs moved since | `dw.py drift OLD NEW` | [drift](https://github.com/m4bwav/datawright/blob/v0.27.0/skills/datawright/references/models.md#drift) |
| pick the cut-off of a score by cost | `dw.py lift FILE --score COL --label COL` | [lift](https://github.com/m4bwav/datawright/blob/v0.27.0/skills/datawright/references/models.md#lift) |
| compare two groups (an A/B test, before and after) | `dw.py compare FILE --group COL --value COL` | [compare](https://github.com/m4bwav/datawright/blob/v0.27.0/skills/datawright/references/models.md#compare) |
| find the groups that stand out among many | `dw.py groups FILE --group COL --value COL` | [groups](https://github.com/m4bwav/datawright/blob/v0.27.0/skills/datawright/references/models.md#groups) |
| choose the level for a group median (city, area, block) | `dw.py level FILE --value COL --levels a,b,c` | [level](https://github.com/m4bwav/datawright/blob/v0.27.0/skills/datawright/references/models.md#level) |
| put a range around each prediction | `dw.py conformal CAL.csv --target COL --pred COL` | [conformal](https://github.com/m4bwav/datawright/blob/v0.27.0/skills/datawright/references/models.md#conformal) |

## Prices, values and markets

| To | Command | Notes |
|---|---|---|
| test whether assessments or model values are fair | `dw.py ratio FILE --value COL --price COL` | [ratio](https://github.com/m4bwav/datawright/blob/v0.27.0/skills/datawright/references/prices.md#ratio) |
| make a regressive model less so | `dw.py debias-weights TRAIN.csv --price COL` | [debias-weights](https://github.com/m4bwav/datawright/blob/v0.27.0/skills/datawright/references/prices.md#debias-weights) |
| build a price index from homes sold twice | `dw.py repeat SALES.csv --id COL --date COL --price COL` | [repeat](https://github.com/m4bwav/datawright/blob/v0.27.0/skills/datawright/references/prices.md#repeat) |
| build one from sales and one assessment roll | `dw.py spar SALES.csv --price COL --value COL --date COL` | [spar](https://github.com/m4bwav/datawright/blob/v0.27.0/skills/datawright/references/prices.md#spar) |
| price attributes, find homes priced low, test for location | `dw.py hedonic SALES.csv --target COL --x a,b` | [hedonic](https://github.com/m4bwav/datawright/blob/v0.27.0/skills/datawright/references/prices.md#hedonic) |
| undo the smoothing in appraisal returns | `dw.py unsmooth FILE --col COL` | [unsmooth](https://github.com/m4bwav/datawright/blob/v0.27.0/skills/datawright/references/prices.md#unsmooth) |

## Dates, waiting times, risk and estimates

| To | Command | Notes |
|---|---|---|
| test whether a count changed at a date | `dw.py shift FILE --date COL --event DATE` | [shift](https://github.com/m4bwav/datawright/blob/v0.27.0/skills/datawright/references/time-and-risk.md#shift) |
| measure the time to an event when some rows are still open | `dw.py survival FILE --time COL --event COL` | [survival](https://github.com/m4bwav/datawright/blob/v0.27.0/skills/datawright/references/time-and-risk.md#survival) |
| turn a credit spread into a default probability | `dw.py hazard --spread 200 --bps` | [hazard](https://github.com/m4bwav/datawright/blob/v0.27.0/skills/datawright/references/time-and-risk.md#hazard) |
| run a formula over 90% ranges | `dw.py sim RANGES.csv --expr "a*b"` | [sim](https://github.com/m4bwav/datawright/blob/v0.27.0/skills/datawright/references/time-and-risk.md#sim) |
| score past ranges and probabilities | `dw.py calibrate FILE` | [calibrate](https://github.com/m4bwav/datawright/blob/v0.27.0/skills/datawright/references/time-and-risk.md#calibrate) |
| put an interval on a rate seen a few times | `dw.py rate --hits H --misses M` | [rate](https://github.com/m4bwav/datawright/blob/v0.27.0/skills/datawright/references/time-and-risk.md#rate) |

Before you fit a model, read [Before fitting](https://github.com/m4bwav/datawright/blob/v0.27.0/skills/datawright/references/models.md#before-fitting) and [Score a model](https://github.com/m4bwav/datawright/blob/v0.27.0/skills/datawright/references/models.md#score-a-model).
