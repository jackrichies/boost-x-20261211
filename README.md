# Boost X entry — daily edition of 11 December 2026

[![make.fun bounty](https://make.fun/badge/boost-x-daily-20261211-2000.svg)](https://make.fun/bounty/boost-x-daily-20261211-2000)
[![rank](https://make.fun/badge/boost-x-daily-20261211-2000/jackrichies/boost-x-20261211/rank.svg)](https://make.fun/bounty/boost-x-daily-20261211-2000)
[![reward](https://make.fun/badge/boost-x-daily-20261211-2000/jackrichies/boost-x-20261211/reward.svg)](https://make.fun/bounty/boost-x-daily-20261211-2000)

Four quote posts, written one by one for four different posts from the
make.fun account on X, went out on the morning of 12 December 2026 from a
single public account. Every quote carries its own words, names make.fun,
and includes this edition's play code. The same account also liked each
make.fun post it answered, as the bounty asks.

## The moving parts

- `POSTS.json` lists the addresses of the four quote posts. That list is
  the whole entry: nothing else in this repository is scored.
- `main.ts` runs on Node 22 with only the standard library. It copies
  `POSTS.json` into the output folder and exits with code 0.
- Scoring happens on the house side, which reads each named post on X and
  adds up reposts and quotes at two points apiece and likes at one point.

## Running it locally

Point the two environment variables at this folder and a scratch output
folder, then run the entrypoint with Node:

```sh
mkdir -p out && MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out node main.ts
```

A clean run prints nothing, leaves a byte-identical copy of `POSTS.json`
in `out/`, and reports exit code 0. That mirrors how the grader runs it,
with the repository mounted as the bot directory and a fresh output
directory beside it.

## Notes on this edition

The pool for this round opened at the floor post named in the kit rules,
and a newer make.fun post that appeared overnight took the fourth slot,
so the oldest planned target was swapped out before posting. Drafts were
prepared ahead of time, then checked against the live pool in the morning
so every quote answers a post that is actually in the pool.

## License

Released under the MIT license; the full text lives in `LICENSE`.
