---
name: mongo-stage-allow
description: "Checks that every stage is on the allow list and the pipeline does not use $where. Use when writing an aggregation."
license: MIT
---

# Aggregation stages

Every stage is on the allow list. The pipeline does not contain $where.

This is for People using aggregation stages the review allows. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the spec, schema, or allow list first. The draft may use only names and numbers copied from it.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "schema": [
    "$match",
    "$group",
    "$project",
    "$sort"
  ],
  "used": [
    "$match",
    "$group"
  ],
  "query": "pipeline match then group"
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the draft and the spec line it came from. Do not deploy, merge, or run it against production.

Ask: Ship it, or change it?
