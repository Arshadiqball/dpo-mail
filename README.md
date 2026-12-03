# dpo-mail

People copying the data protection contact from the policy.

The mail line is copied from the policy.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/dpo-mail
```

Manual:

```bash
cp -r skills/dpo-mail ~/.claude/skills/dpo-mail
```

## Command

```bash
python skills/dpo-mail/scripts/check.py check skills/dpo-mail/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
