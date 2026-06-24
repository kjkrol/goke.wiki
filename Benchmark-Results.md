# Benchmark Results

> Full tables, raw numbers, and reproduction steps live in [BENCHMARKS.md](https://github.com/kjkrol/goke/blob/main/BENCHMARKS.md) in the repository — this page is the conceptual summary; treat the README/BENCHMARKS.md file as the source of truth for exact figures, since this page won't be updated as often as benchmark numbers change between releases.

## Environment

Measured on an **Apple M1 Max (10-core)**, 64 GB RAM, Go 1.26.4. As with any benchmark, treat absolute numbers as relative comparisons within this hardware/Go-version combination, not universal constants.

## What's Measured

`Factory.Create`, `Query.All`, and `Editor` operations (`Add`/`AddTags`/`Del`/`Mix`) are swept across **2¹⁰ (1,024)** and **2²⁰ (1,048,576)** entities. `Query.Pick`/`Query.Seek` are measured at a fixed population of 1,024 with a 100-entity subset (both sorted and randomly-sampled order); entity `Remove` is measured at a fixed population of 100,000.

## Headline Numbers

| Category | Operation | Cost (2¹⁰–2²⁰ entities) | Allocs | Why |
| :--- | :--- | :--- | :--- | :--- |
| Iteration | `Query.All` | 0.32 – 3.41 ns/entity | 0 | Linear SoA, 0–10 tracked components |
| Subset query | `Query.Pick` (1,024 pop.) | 3.6 – 11.2 ns/entity | 0 | Per-entity index lookup + pointer math |
| Direct access | `Query.Seek` (1,024 pop.) | 2.9 – 10.7 ns/entity | 0 | O(1) index lookup, ignores include/exclude mask |
| Structural | `Factory.Create` | 3.9 – 9.0 ns/entity | 0–1 | Chunk-shaped batch writes |
| Structural | `Editor` Add component | 32 – 90 ns/op | 0 at 2¹⁰; grows with N at 2²⁰ | Archetype migration, 1 → 1+N components |
| Structural | `Editor` Add tag | 30 – 71 ns/op | 0 at 2¹⁰; grows with N at 2²⁰ | Archetype migration, zero-size component |
| Structural | `Editor` Remove component | 83 – 110 ns/op | 0 at 2¹⁰; grows with N at 2²⁰ | Archetype migration, 10 → 10−N components |
| Lifecycle | Remove entity (pop. 100,000) | 3.2 ns/op | 0 | Swap-and-pop + index recycling |

## What These Numbers Mean in Practice

**Migration cost tracks archetype width, not edit size.** `Editor.Add` starting from a slim 1-component archetype stays under 100 ns even adding 10 more components; `Editor.Del` starting from a wide 10-component archetype costs over 80 ns to remove just *one*. The cost comes from touching every column the source/destination archetype tracks — not from how many fields the specific edit changes. This matters when designing component layouts: if you'll be migrating an entity frequently (adding/removing a "state" tag every tick, say), keep the rest of that entity's component set as narrow as the design allows.

**Per-entity structural cost is scale-independent — but allocations aren't.** `Add`/`AddTags`/`Del`/`Mix` cost roughly the same per entity whether the world has 1,024 or 1,048,576 entities. At 1,024 entities the benchmark cycles between two already-allocated archetype shapes, so steady state reports 0 allocs/op (chunk slabs get reused via a kept "spare" slot rather than freed and reallocated). At 1,048,576 entities, each repetition actually grows or shrinks an archetype spanning the whole population, so real allocation work happens — that's expected, not a regression.

**`Query.All` slows down once the working set outgrows cache.** At higher component counts, per-entity cost at 2²⁰ entities runs roughly 1.4–1.8× the 2¹⁰ cost — once ~10 components × ~1M rows no longer fits in cache, chunk-to-chunk pointer hops stop being free. Both scales stay branch-free and zero-allocation; this is a cache-locality effect, not an algorithmic regression. It's the reason GOKe's docs describe iteration cost as "predictable", not "constant" — predictable in the sense that it scales with known, documented mechanics (component count × cache pressure), not in the sense of being flat.

**Access pattern barely matters for `Pick`/`Seek`.** Randomly-sampled entity order costs almost the same as creation order for both — the hot path is dominated by direct record lookup and pointer arithmetic, not by whether nearby entities happen to be nearby in memory. This is a direct consequence of O(1) array-indexed entity lookup rather than a hash map.

**Zero allocations on every query path, at every scale tested.** `Query.All`, `Pick`, and `Seek` all report 0 B/op / 0 allocs/op regardless of component count or population size.

## Comparing Against Other Go ECS Libraries

Cross-framework numbers (Arche, Donburi, Ento, and others) are maintained separately in [go-ecs-benchmarks](https://github.com/mlange-42/go-ecs-benchmarks) by [@mlange-42](https://github.com/mlange-42), to avoid bias from differently-shaped local benchmarks. Before drawing conclusions from that project, check which GOKe version (git tag) it's comparing against — published results can lag behind GOKe's `main` branch.

## Reproducing Locally

```bash
make bench
```

or directly:

```bash
go test -bench=. ./... -benchmem
```

`Factory.Create` specifically never frees what it allocates within a single benchmark run, so its measured per-op cost depends on how many iterations the default time-based calibration (`-benchtime=1s`) happens to pick. For numbers comparable across machines or commits, pin the iteration count and discard the first (cold-start) repeat:

```bash
go test -bench='^Benchmark_Factory_Create$' -benchmem -benchtime=50000x -count=5 ./bench/...
```

## Related Pages

* [Core Concepts: Archetypes & Queries](Core-Concepts-Archetypes-and-Queries) — why migration cost depends on archetype width
* [Systems & Execution Planning](Systems-and-Execution-Planning) — how `CmdBuf`/`Editor` trigger the migrations measured above
* [BENCHMARKS.md](https://github.com/kjkrol/goke/blob/main/BENCHMARKS.md) — full per-component-count tables and methodology
