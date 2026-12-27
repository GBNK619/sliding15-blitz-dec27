# Sliding 15-Puzzle Blitz — strategy

Exact optimal solver for the 15-puzzle: reads every board in
`$MAKEFUN_INPUT_DIR/<id>.in` (fallback `/input`), writes one integer per
board (minimum single-tile slides) to `$MAKEFUN_OUTPUT_DIR/<id>.out`
(fallback `/output`). Python 3 standard library only, single file `main.py`.

## Method

IDA* (iterative-deepening A*) guided by the **max of two additive
(disjoint) pattern-database heuristics**:

- Partition A (5+5+5 tiles): `{1,5,9,13,14}`, `{2,6,10,3,7}`,
  `{4,8,11,12,15}`
- Partition B (4+4+4+3 tiles): `{1,2,5,6}`, `{3,4,7,8}`, `{9,10,13,14}`,
  `{11,12,15}`

Each group table tracks the group's tile positions **plus the blank**.
In a group's abstract space, sliding a group tile costs 1 and sliding any
other tile costs 0, so the sum of group values over a partition is an
admissible lower bound (every real move is charged to exactly one group).
The heuristic is `max(sum A, sum B)`; on the 60 practice boards it averages
about 7.6 moves below the true depth (Manhattan alone: about 12.6).

Tables were precomputed offline by 0-1 BFS from each group's goal abstract
state (tiles home, blank at cell 15) and are embedded in `main.py` as
base85(lzma(...)) text, as the rules allow for precomputed tables. Each
stored byte is the table value minus the group's Manhattan distance, which
is maintained incrementally and added back at lookup — this residual
encoding compresses far better than the raw values. Partition A tables
(5,765,760 entries each) are indexed by the combinatorial rank of the
5 tile positions plus blank, computed with a 65,536-entry partial-rank
table built at startup plus two popcounts. Partition B tables are indexed
by nibble-packed position tuples. Total embedded data: 737,920 base85
characters; `main.py` is 752,625 bytes, inside the 1 MiB repository limit.

Search details: children are generated with incremental updates of both
partitions' group indices/Manhattan sums (only the moved tile's groups
change), sorted by increasing heuristic, and explored depth-first with the
standard IDA* bound update (next bound = minimum exceeded f). The previous
blank cell is never revisited immediately.

## Verification (local, Python 3.12.3; grader uses 3.13)

All 7 kit examples byte-equal to the reference outputs. Wall time per file
for the whole run (`python3 -P -s main.py`, startup and table unpack
included), best of two runs; cap is 1.92 s per file:

| file | boards | time |
|---|---|---|
| ex1-brief | 1 | 0.388 s |
| ex2-near | 1 | 0.334 s |
| p1-practice | 10 | 0.740 s |
| p2-practice | 12 | 0.728 s |
| p3-practice | 12 | 0.908 s |
| p4-practice | 12 | 0.850 s |
| p5-longest | 13 | 1.501 s |

Most of the fixed ~0.35 s is unpacking the embedded tables
(base85 decode + lzma decompress of 20.5 MB) and building the rank table;
search itself ranges from ~0 s (ex1) to ~1.15 s (p5, 371,920 IDA* nodes).

Validated locally before submission.
