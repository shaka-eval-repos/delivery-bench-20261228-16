# Command-line contract

Other teams script against `ledger`. Every subcommand and option follows these rules.

## Usage

```text
ledger report [--account NAME] [--since DATE] [--until DATE] [--format text|json] FILE...
```

`FILE` may be `-` for standard input. Balances from several files are added together.

| Option | Effect |
| --- | --- |
| `--account NAME` | Report only this account. |
| `--since DATE` | Include entries on or after DATE. |
| `--until DATE` | Include entries on or before DATE. |
| `--format text\|json` | Print text (default) or JSON. |

For example, export January balances with
`ledger report --since 2026-01-01 --until 2026-01-31 --format json ledger.csv`.

## Options

- Options may come before, between, or after the files.
- `--name VALUE` and `--name=VALUE` mean the same thing.
- When an option is repeated, the last one wins.
- `ledger --help` lists every option, and so does the table above.

## Input

- Each line is `YYYY-MM-DD,ACCOUNT,AMOUNT`. Blank lines and lines starting with `#` are ignored.
- Dates are always ten-character `YYYY-MM-DD` calendar dates. No other date form is accepted anywhere.
- Date ranges include both ends. A range that ends before it starts is an error.
- Every line of every file is checked, including lines a filter leaves out of the report.

## Output

- Accounts are sorted by name. An account whose balance is zero is left out.
- Text shows money with two decimals. Machine-readable formats carry whole cents as integers, never decimals.
- A machine-readable report is one document followed by a newline, even when no account has a balance.

JSON contains `since` and `until` as date strings (each is `null` when omitted)
and a `balances` object mapping account names to integer cents.

## Errors

Any bad option, date, value, or file prints one line, `ledger: MESSAGE`, to standard error,
prints nothing to standard output, and exits with status 2.
