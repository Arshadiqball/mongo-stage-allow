# mongo-stage-allow

People using aggregation stages the review allows.

Every stage is on the allow list. The pipeline does not contain $where.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/mongo-stage-allow
```

Manual:

```bash
cp -r skills/mongo-stage-allow ~/.claude/skills/mongo-stage-allow
```

## Command

```bash
python skills/mongo-stage-allow/scripts/check.py check skills/mongo-stage-allow/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
