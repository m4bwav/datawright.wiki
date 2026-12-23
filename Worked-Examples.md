Eleven commands on made-up files, each with the output `dw.py` 0.27.0 printed. `dw.py` stands for the script in the plugin, `skills/datawright/scripts/dw.py`. The other commands are in [Commands by task](Commands-by-Task).

## What changed since last week

```sh
python dw.py diff items-06.csv items-13.csv --key id
```

```text
old 40 rows, new 40 rows, key id
new 1  dropped 1  changed 2  unchanged 37
  price: appeared 0  gone 0  changed 1
  store: appeared 0  gone 0  changed 1
  ~ ['A004']: price '255' -> '285'
  ~ ['A009']: store 'Bergen' -> 'Oslo'
```

Exit code 1. Work only on the rows it calls new or changed.

The same file twice must give no change. That is the proof that the key and the columns are right:

```sh
python dw.py diff items-13.csv items-13.csv --key id
```

```text
old 40 rows, new 40 rows, key id
new 0  dropped 0  changed 0  unchanged 40
```

Exit code 0.

## Can I trust this file

```sh
python dw.py profile items-20.csv
```

```text
40 rows (thin below 30 non-null values)
  id: text nulls 0 distinct 40 min A001 max A041 [ok]
  kind: text nulls 0 distinct 5 min chair max stool [ok]
  price: number nulls 0 distinct 38 min -20.0 max 371.0 median 208 [ok]
  store: text nulls 0 distinct 3 min - max Oslo [ok]
    warn placeholder:1 values like '-', '..', 'unknown' or -99 may mean missing
```

Exit code 0. Every `warn` line is a prompt to look, not a failure.

## Hold the next pull to saved rules

Write the rules once from a file you trust, and edit them by hand:

```sh
python dw.py profile items-13.csv --schema-out rules.json
```

```text
40 rows (thin below 30 non-null values)
  id: text nulls 0 distinct 40 min A001 max A041 [ok]
  kind: text nulls 0 distinct 4 min chair max stool [ok]
... 3 more lines
```

Exit code 0.

```sh
python dw.py check items-20.csv --schema rules.json --key id
```

```text
40 rows: 1 columns pass, 3 rule failures, 0 thin (below 30 non-null)
  FAIL kind.allowed: 1 rows, e.g. A007
  FAIL price.min: 1 rows, e.g. A006
  FAIL store.allowed: 1 rows, e.g. A008
```

Exit code 1. `profile` warned about the store. The price of -20 and the misspelled kind it only describes, so they pass unnoticed there.

## Load by key, twice

```sh
python dw.py upsert items-13.csv shop.db --table items --key id
```

```text
items: 40 rows -> inserted 40  updated 0  unchanged 0
```

Exit code 0.

Run it again and nothing moves:

```sh
python dw.py upsert items-13.csv shop.db --table items --key id
```

```text
items: 40 rows -> inserted 0  updated 0  unchanged 40
```

Exit code 0.

## One row per key

```sh
python dw.py dedupe orders.csv --key order --keep merge --out orders-clean.csv
```

```text
6 rows -> 4 (keep merge); exact repeats 1  conflicting keys 1
  conflict 3 (2 rows, lines [5, 6]): city (blank on one side only: city)
```

Exit code 1. Order 2 was there twice. The two rows of order 3 differ, so it is named; `merge` filled the empty city.

## Is December low, or not all in yet

```sh
python dw.py late deeds.csv --event signed --arrived recorded
```

```text
697 rows since 2025-01-04, as of 2025-12-31; in = arrived within 120 days of the event
  half arrived within 8 days, 90% within 27, 95% within 37
  month    seen  at 0 days  share in  expected  range
  2025-07    64         46    100.0%        64  64 to 64
  2025-08    65         35    100.0%        65  65 to 65
  2025-09    61         48    100.0%        61  61 to 61
  2025-10    63         44    100.0%        63  63 to 64
  2025-11    66         41     96.8%        68  66 to 70
  2025-12    39         39     63.5%        61  50 to 72
  2025-12 is 40.9% below 2025-11 as the file stands, 4.9% below it at the same age
  a month is 95% in about 20 days after it ends
  tried on 3 earlier months at this age: expected missed by 11.1% (median) and 18.0% (worst); the bare count was 44.6% short
```

Exit code 1. As the file stands, December is 41% below November. Read at the same age it is 5% below, and about 61 rows are to be expected.

## Whom to mail

A mailing costs 2, a sale brings 9 before that cost, and 300 people can be reached:

```sh
python dw.py lift mailing.csv --score score --label bought --benefit 7,-2,0,0 --budget 300
```

```text
1200 rows (0 skipped), 274 positive, base rate 0.228
baseline: always predicting the majority class is 77.2% accurate; AUC 0.715 (0.5 = chance)
top 5% (60 rows): 36 hits, hit rate 0.600, lift 2.63
top 10% (120 rows): 64 hits, hit rate 0.533, lift 2.34
top 20% (240 rows): 111.5 hits, hit rate 0.465, lift 2.03
best cut-off: score >= 0.305 targets 506 rows, expected profit 0.5442 per row (targeting nobody: 0)
under budget 300: score >= 0.393 targets 299 rows, 131 hits, profit 0.4842 per row
```

Exit code 0.

## Did the new page help

```sh
python dw.py compare test.csv --group page --value minutes --key user
```

```text
new: 400 rows, mean 6.069; old: 400 rows, mean 5.2575
planned split new:old = 1:1 (groups in name order)
sample ratio test p 1
keys in both groups: 0
difference -0.8115 (-13.4%), 95% bootstrap CI [-1.28, -0.3505], permutation p 0.001, Cohen's d -0.24
difference unlikely by chance
```

Exit code 0. The groups go by name, and the difference is the second less the first: people stay 0.8 minutes less on the old page.

## A number from ranges

A campaign costs 2,000. What does one sale cost? `costs.csv` holds one line per input with its 90% range:

```text
name,dist,lo,hi
visits,lognormal,800,2500
rate,beta,0.01,0.05
```

```sh
python dw.py sim costs.csv --expr "2000/(visits*rate)" --over 60
```

```text
10000 trials (seed 0) of 2000/(visits*rate)
  P5 21.86  P10 25.97  P50 50.57  P90 105.3  P95 132.2  mean 60.22
  formula at input means 44.4, at input medians 49.81; simulated mean 60.22 (+35.6%) (flaw of averages)
  P(result > 60) = 37.4%
  seed 1: tails moved P5 0.4%, P95 0.3%; stable
```

Exit code 0. Put the average inputs into the formula and a sale looks cheaper than it is on average: the flaw of averages.

## A rate seen a few times

```sh
python dw.py rate --hits 0 --misses 20
```

```text
0 hits / 20 tries; prior Beta(1, 1) -> posterior Beta(1, 21)
  rate mean 4.55%, 90% interval 0.24% to 13.29% (median 3.25%)
  no hits yet: rule of succession gives 4.55%, not zero
```

Exit code 0. No hit in twenty tries does not mean zero.
