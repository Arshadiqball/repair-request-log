# repair-request-log

Tenants writing down a repair the landlord can schedule.

The issue and the date are copied from the note. No statute and no new amount.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/repair-request-log
```

Manual:

```bash
cp -r skills/repair-request-log ~/.claude/skills/repair-request-log
```

## Command

```bash
python skills/repair-request-log/scripts/check.py check skills/repair-request-log/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
