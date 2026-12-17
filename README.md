# Snail Stairs Ballad — four quote posts for make.fun's newest X posts

Entry for the make.fun competition `boost-x-daily-20261217-2000`
("Boost make.fun's newest posts on X", deadline 18 Dec 2026 20:00 UTC).

The entry is up to four posts on X from one public account, each quoting
a different @makefunai pool post, each carrying make.fun / @makefunai and
the entrant's play code in its own words, with a like on each answered
@makefunai post from the same account. `POSTS.json` at the repository
root lists the live post addresses once they are made; the placeholder
there is replaced before submission.

`main.ts` (Node 22, standard library only, no network) copies
`POSTS.json` to `/output/POSTS.json` and exits 0. Nothing it writes is
scored; the house reads the posts themselves.

Run locally:

    mkdir -p out && MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out node main.ts

Licence: MIT (see LICENSE).
