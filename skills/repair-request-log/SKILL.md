---
name: repair-request-log
description: "Checks a repair request against the tenant's own note. Use when asking for a repair, a leak fix, or a maintenance visit."
license: MIT
---

# Repair request

The issue and the date are copied from the note. No statute and no new amount.

This is for Tenants writing down a repair the landlord can schedule. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the records first. The draft may use only names, dates, and amounts copied from those records.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "records": "Kitchen leak started on 2026-02-02 under the sink.",
  "anchor": "kitchen leak",
  "fact": "started on 2026-02-02",
  "draft": "The kitchen leak started on 2026-02-02 under the sink. Can you send someone this week?"
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the draft and the record each number came from. Do not send it.

Ask: Ship it, or change it?
