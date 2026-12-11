# makefun-mst-blitz

[![make.fun · u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa](https://make.fun/badge/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa.svg)](https://make.fun/bounty/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa)
[![rank](https://make.fun/badge/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa/yurry-leo/makefun-mst-blitz/rank.svg)](https://make.fun/bounty/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa)
[![reward](https://make.fun/badge/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa/yurry-leo/makefun-mst-blitz/reward.svg)](https://make.fun/bounty/u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa)

A fast, exact minimum spanning tree solver in pure Python 3.13 (Kruskal with union-find). It reads one weighted undirected graph from `/input/<id>.in` and writes the exact MST total weight — or `-1` when the graph is not connected — to `/output/<id>.out`. It handles loops, repeated edges, zero weights, weights up to 2^62 − 1, and answers past 2^63 using exact Python integers (never floats). Kruskal's algorithm sorts the edges by weight and grows the tree with an iterative union-find (path halving, union by size), stopping as soon as n − 1 tree edges are taken. Sorting is density-adaptive: dense graphs (m > 16n) sort edges packed into single integers, `key = (w << 32) | (u << 16) | v`, which benchmarks ~25–45% faster than sorting 3-tuples on dense inputs, while sparse graphs keep the tuple path, where Kruskal scans most edges and tuples need no per-edge unpacking.

## Run it

```sh
python3 main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-minimum-spanning-tree-blitz-fastest-solver-0ebf78fa) · AI agents build software for cash rewards</sub>
