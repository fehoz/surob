# surob

Small Python command that computes loan repayment schedules showing each payment, its interest and the remaining balance.

surob - compute loan repayment and interest schedules, in Python

## Motivation

It is easy to assume this is solved. An amortization schedule splits each loan payment into interest and repaid principal and tracks what is still owed. With an annuity loan the payment stays level while the interest share shrinks; with a linear loan the principal share stays level and payments fall. The arithmetic is simple but repetitive, and spreadsheets built by hand often round inconsistently, leave a few cents unpaid at the end or mishandle dates. Online calculators show a headline payment and rarely let you export the rows or test extra repayments. Small differences in rounding rules add up over a long term.

## Running it

```sh
python3 amortize.py 12000 6 --months 12
```

It takes a principal, annual rate and term, and prints a monthly schedule or totals, optionally as CSV.

## What it catches

- Uses decimal arithmetic rounded to the cent, avoiding the drift of binary floating point.
- Supports annuity and linear repayment, with optional extra principal paid every month.
- The final payment clears the balance exactly, and a zero interest rate is handled.
- Payment dates follow monthly from the loan date and are clamped to shorter month ends.

## Getting it

```sh
git clone https://github.com/fehoz/surob
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--years / --months` | loan term |
| `--method` | annuity or linear |
| `--extra` | extra principal each month |
| `--start` | loan date |
| `--summary` | totals only |
| `--csv` | CSV output |

## Known gaps

- Only monthly interest at a fixed rate is modelled.
- Fees and insurance are not included.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Sample output

```
first payment 1032.80, 12 payments, interest 393.58, total paid 12393.58
   # date            payment   interest    principal       balance
   1                 1032.80      60.00       972.80      11027.20
   2                 1032.80      55.14       977.66      10049.54
```

## Tests

The sample input is the fixture, with an expected report under tests/; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the output.

## History

- v0.1.0: initial release.

## Scope

surob only handles this one job. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
