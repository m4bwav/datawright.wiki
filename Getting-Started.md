New to this? Do these in order, skipping any you already have.

1. Python 3.10 or later. Skip if `python --version` prints 3.10 or later; otherwise see [Install Python](Install-Python).
2. datawright itself, as below.

Stuck? See [Troubleshooting](Troubleshooting).

## Install

```text
/plugin marketplace add m4bwav/datawright
/plugin install datawright@datawright
```

Other agents: clone the repository and point the agent at `skills/datawright/SKILL.md`. More in [Install](Install).

## A first run

Check the script starts:

```sh
python skills/datawright/scripts/dw.py --help
```

Then compare two exports of the same table by their `id` column:

```sh
python skills/datawright/scripts/dw.py diff old.csv new.csv --key id
```

Or ask the agent: "what changed between old.csv and new.csv?" More in [Worked examples](Worked-Examples).
