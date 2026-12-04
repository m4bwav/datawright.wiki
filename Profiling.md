# Profiling

Profile every input you did not make before trusting it.

```
python skills/datawright/scripts/dw.py profile data.csv --min-rows 30
```

For each column: rows, nulls, distinct, min, max, median. A column with fewer than `--min-rows` non-null values is marked `thin`. A thin column is reported as thin, never as a pass or a fail: a median of six values is not a finding.
