# Practices the skill enforces

- **Upsert, don't rewrite.** Load changed rows by key; rerunning the same load changes nothing.
- **Minimum samples.** Every statistic and every group needs a minimum count before it counts.
- **Real outcomes for models.** A regression fit to another model's estimates (assessed values, scores) relearns that model. Use sales, rents or conversions, or fall back to a ratio to the group median and say what it measures.
- **Light tools first.** DuckDB, polars, delta-rs, sqlite and CSV handle most one-machine work; Spark is for when they cannot.
