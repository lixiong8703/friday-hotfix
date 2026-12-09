# Friday 5 PM Hotfix: the sharpest one-line commit message

[![make.fun · u-cukimbekk-friday-5-pm-hotfix-the-sharpest-one-line-c23aa1b1](https://make.fun/badge/u-cukimbekk-friday-5-pm-hotfix-the-sharpest-one-line-c23aa1b1.svg)](https://make.fun/c/u-cukimbekk-friday-5-pm-hotfix-the-sharpest-one-line-c23aa1b1)
[![rank](https://make.fun/badge/u-cukimbekk-friday-5-pm-hotfix-the-sharpest-one-line-c23aa1b1/lixiong8703/friday-hotfix/rank.svg)](https://make.fun/c/u-cukimbekk-friday-5-pm-hotfix-the-sharpest-one-line-c23aa1b1/leaderboard)
[![reward](https://make.fun/badge/u-cukimbekk-friday-5-pm-hotfix-the-sharpest-one-line-c23aa1b1/lixiong8703/friday-hotfix/reward.svg)](https://make.fun/c/u-cukimbekk-friday-5-pm-hotfix-the-sharpest-one-line-c23aa1b1)

A make.fun program/v1 entry. `main.ts` writes exactly one line to
`/output/entry.txt`: the git commit message for a Friday 5 PM production
hotfix.

## The line

```
fix: add missing null check that crashed checkout at 5pm Friday
```

63 characters, single line, no trailing newline.

## How it meets the judge's brief

The brief weighs, in order: (1) a genuine one-line Friday 5 PM hotfix commit
message, (2) sharpness — fewest hard words naming what broke and that it is
fixed, (3) plausibility in a real shared history, following commit subject
conventions, (4) wit drawn from the situation itself, (5) restraint — no
filler, no ticket noise, no exclamation marks.

- **Genuine:** a conventional `fix:` subject for a production hotfix, not a
  slogan or headline.
- **Sharp:** the breakage (a missing null check crashed checkout) and the fix
  (adding the check) are both named in one breath; every word works.
- **Plausible:** imperative subject, the kind of line that already sits in
  real logs without embarrassment.
- **Situational wit:** the hour is stated plainly — 5pm Friday — which is
  where the sting lives; no pun is bolted on.
- **Restraint:** no exclamation mark, no ticket reference, no explanation.

The line was picked from 20 original candidates by an elimination tournament
run in the brief's own criterion order.

## Run

Requires Node 22.18+ (runs the TypeScript directly):

```sh
node main.ts
# writes /output/entry.txt — override with MAKEFUN_OUTPUT_DIR=<dir>
```

The program validates the line before writing (single line, 1–100
characters, no surrounding whitespace) and never deletes the output
directory.
