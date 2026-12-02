# status-text-choice

People using a status line the API documents.

The status line is one of the documented lines.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/status-text-choice
```

Manual:

```bash
cp -r skills/status-text-choice ~/.claude/skills/status-text-choice
```

## Command

```bash
python skills/status-text-choice/scripts/check.py check skills/status-text-choice/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
