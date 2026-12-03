---
name: dpo-mail
description: "Checks that the mail line is copied from the policy. Use when writing a privacy contact."
license: MIT
---

# DPO mail

The mail line is copied from the policy.

This is for People copying the data protection contact from the policy. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the spec, schema, or allow list first. The draft may use only names and numbers copied from it.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "page": "DPO mail is dpo@example.com.",
  "line": "dpo@example.com",
  "anchor": "dpo mail",
  "draft": "The dpo mail is dpo@example.com."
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
