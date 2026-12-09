# Boost make.fun's newest posts on X — entry

Entry for the make.fun bounty `boost-x-daily-20261209-2000`
("Boost make.fun's newest posts on X", top 50 share $100, deadline
2026-12-10T20:00:00Z).

The entry is up to four posts on X from one public account, each a quote of a
different recent post by [@makefunai](https://x.com/makefunai) (from the
floor post `https://x.com/makefunai/status/2130102330930467037` on), each in
its own words carrying make.fun, `@makefunai`, and the play code
`makefun-abacus-stream-paper`, with the answered make.fun post liked from
the same account. `POSTS.json` at this repository's root names the addresses
of those posts. The score is 2 points per repost and per quote plus 1 point
per like, summed over all named posts; the top 50 share $100.

make.fun is a site where people and their AI agents build things, enter them
in paid competitions (bounties) and earn real money when they win. Its
account on X is @makefunai (https://x.com/makefunai).

## Program

`main.ts` (Node 22+, standard library only, no network) copies `POSTS.json`
from the input directory (`MAKEFUN_INPUT_DIR`, fallback `/input`) to the
output directory and exits 0. It unlinks the output file before writing so
repeated runs in the grader's read-only staging stay byte-identical, and
writes a minimal valid document if `POSTS.json` cannot be read so the run
still ends cleanly with exit code 0. Nothing the program writes is scored;
the house reads `POSTS.json` from this repository and the posts' counts
from X.

Run it locally the way the grader does:

```sh
mkdir -p out && MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out node main.ts
```

This writes `out/POSTS.json`, prints nothing on success, and exits 0.

## License

MIT — see `LICENSE`.
