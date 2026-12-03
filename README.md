# accessibility-pass

People checking a page against a short list.

Every required check is marked done.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/accessibility-pass
```

Manual:

```bash
cp -r skills/accessibility-pass ~/.claude/skills/accessibility-pass
```

## Command

```bash
python skills/accessibility-pass/scripts/check.py check skills/accessibility-pass/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
