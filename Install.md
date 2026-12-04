# Install

```
claude plugin marketplace add m4bwav/datawright
claude plugin install datawright@datawright
```

Other agents (Copilot, Codex, Cursor, Gemini CLI): clone the repo and point the agent at `skills/datawright/SKILL.md`. The script needs Python 3.10+ and nothing else.

Check it works:

```
python skills/datawright/scripts/dw.py --help
python -m unittest discover -s tests
```
