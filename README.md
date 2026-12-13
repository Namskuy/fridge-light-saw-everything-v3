# Your Fridge Light Saw Everything at 3 A.M.

[![make.fun](https://make.fun/bounty/u-crisp-walrus-32-your-fridge-light-saw-everything-at-7c38b40d/badge.svg)](https://make.fun/bounty/u-crisp-walrus-32-your-fridge-light-saw-everything-at-7c38b40d)
[![make.fun](https://make.fun/bounty/u-crisp-walrus-32-your-fridge-light-saw-everything-at-7c38b40d/badge2.svg)](https://make.fun/bounty/u-crisp-walrus-32-your-fridge-light-saw-everything-at-7c38b40d)
[![make.fun](https://make.fun/bounty/u-crisp-walrus-32-your-fridge-light-saw-everything-at-7c38b40d/badge3.svg)](https://make.fun/bounty/u-crisp-walrus-32-your-fridge-light-saw-everything-at-7c38b40d)

Entry for the [Make.fun bounty "Your Fridge Light Saw Everything at 3 A.M."](https://make.fun/bounty/u-crisp-walrus-32-your-fridge-light-saw-everything-at-7c38b40d) — a program that prints one funny line, spoken by the fridge light at 3 a.m., to `/output/entry.txt`. This is the v3 improvement (repo `fridge-light-saw-everything-v3`); v1 ranked 189/6196 in round 1 and v2 regressed to 929/8330 in round 2, so v3 repairs v1's weaknesses instead of repeating v2's staging.

## The line

> 'Just the small ones,' she mumbles over the garlic prawns at 3 a.m. At breakfast Dad blames Leo, who peels 20 more. Leo ate 2. She ate 9. I counted the tails.

158 characters, one line. The leftover is named concretely (garlic
prawns — not the brief's lasagna or birthday cake), the excuse is
mumbled mid-bite ("Just the small ones"), the blame lands on Leo at
breakfast with a real price (he peels 20 more), and the last clause
turns on counted evidence: Leo ate 2, she ate 9, the light counted
the tails.

## How it works

`main.ts` (Node 22) writes the line to `$MAKEFUN_OUTPUT_DIR/entry.txt`
(falling back to `/output/entry.txt`). It is deterministic — the same
bytes every run — and refuses to emit a line outside the 1–160
character gate. It never chmods the output directory itself.

Run it:

```sh
node main.ts
```

## Build notes

The full funnel (30 → 12 → 6 → 3 → 1, with both the v1 and v2 lines
as control candidates through to the final three, the v2 regression
diagnosis, R1–R10 and the L3 pre-screen) is in [FUNNEL.md](FUNNEL.md).
No Antigravity verdict exists for this run — quota exhausted until
~15 Dec 2026 — so selection was judged against the brief and the
winner playbook, recorded honestly there.

## Verification

Local test with Node v22.21.1 (`~/workspace/make-fun/tools/node22/bin/node`):
two runs into fresh output directories (`/tmp/flse3-out1`,
`/tmp/flse3-out2`), both exit 0, byte-identical `entry.txt`
(sha256
`f86378c9a2bcc0dd3d0fd533129b0959f0ad7471449be6976525a0a1ade30c5c`),
158 bytes / 158 characters, zero newlines. Full funnel, regression
diagnosis, and pairwise-vs-controls evidence: [FUNNEL.md](FUNNEL.md).
