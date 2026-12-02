# pg-sslmode-enum

People setting the SSL mode the platform requires.

The mode is verify-full or verify-ca.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/pg-sslmode-enum
```

Manual:

```bash
cp -r skills/pg-sslmode-enum ~/.claude/skills/pg-sslmode-enum
```

## Command

```bash
python skills/pg-sslmode-enum/scripts/check.py check skills/pg-sslmode-enum/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
