# Benchmark Results

> Full tables, raw numbers, and reproduction steps live in [BENCHMARKS.md](https://github.com/kjkrol/goke/blob/main/BENCHMARKS.md) in the repository — this page is the conceptual summary; treat the README/BENCHMARKS.md file as the source of truth for exact figures, since this page won't be updated as often as benchmark numbers change between releases.

## Environment

Measured on an **Intel Core i5-8265U**, Go 1.27.0, Linux. Earlier published numbers on this page were from an Apple M1 Max — those are gone, not kept alongside these: different hardware, not a fair comparison, so replacing them outright avoids implying otherwise. A wider-population (2²⁰) sweep isn't currently run on this machine — the table below is a fixed-population snapshot, not a scaling curve.

## What's Measured

All operations below are benchmarked at a population of **1,024** entities, except `Remove Entity` (100,000) and `Factory.Create` (which accumulates to 1,024 across the run).

## Headline Numbers

| Category | Operation | Observed Cost | Allocs | Why |
| :--- | :--- | :--- | :--- | :--- |
| Iteration | `Query.All` | 0.39 – 4.18 ns/entity | 0 | Linear SoA, 0–10 tracked components |
| Subset query | `Query.Pick` | 5.8 – 19.0 ns/entity | 0 | Per-entity index lookup + pointer math |
| Direct access | `Query.Seek` | 4.4 – 18.7 ns/entity | 0 | O(1) index lookup, checked against the mask |
| Direct access | `Query.SeekH` | 2.2 – 16.2 ns/entity | 0 | Skips the mask/liveness check `Seek` does, for a batch already known to share one archetype |
| Structural | `Factory.Create` | 8.0 – 18.8 ns/entity | 0–1 | Chunk-shaped batch writes |
| Structural | `Editor` Add component | 5.9 – 18.7 ns/entity | 0 (grows past N=8) | Archetype migration, 1 → 1+N components |
| Structural | `Editor` Add tag | 5.6 – 12.9 ns/entity | 0 | Archetype migration, zero-size component |
| Structural | `Editor` Remove component | 14.1 – 19.4 ns/entity | 0 (grows at N=1) | Archetype migration, 10 → 10−N components |
| Structural | `ValueEditor` Add component + value | 6.2 – 43.7 ns/entity | 0 | Archetype migration, plus a per-entity value write in the same pass |
| Structural | `Remover` bulk remove | 14.4 – 86.2 ns/entity | 0 | `CmdBuf`-batched migration, one `Sync` per matched chunk |
| Lifecycle | Remove entity (pop. 100,000) | 101.7 ns/op | 0 | Swap-and-pop + index recycling |

## What These Numbers Mean in Practice

**Migration cost tracks archetype width, not edit size.** `Editor` adding to a slim 1-component archetype stays cheap even growing toward 8+ components; removing from a wide 10-component archetype starts allocating after just one field is dropped. The cost comes from touching every column the source/destination archetype tracks — not from how many fields the specific edit changes. This matters when designing component layouts: if you'll be migrating an entity frequently (adding/removing a "state" tag every tick, say), keep the rest of that entity's component set as narrow as the design allows.

**`ValueEditor`'s extra cost over a plain `Editor` add is the per-entity value write, not the migration.** It's doing the same archetype move `Editor` does, plus writing a caller-computed value into the newly-added column during the same pass — the wider range (6.2–43.7 ns/entity) reflects how expensive that computed value is to produce, not the migration mechanics.

**`Remover`'s bulk remove amortizes `Sync` cost across a whole matched chunk.** One `Commit` per chunk, not one `CmdBuf.RemoveOne` per entity — see [Bulk Operations and When to Use Them](Bulk-Operations-and-When-to-Use-Them) for when that batching is (and isn't) the right tool.

**`SeekH` trades a safety check for speed.** It skips the archetype-match and liveness verification `Seek` does on every call, on the assumption the caller already established both via a prior `Seek` — that's why it's consistently the cheapest direct-access path in the table, and why it's documented as returning `false` (not silently misbehaving) if that assumption turns out to be wrong.

**Zero allocations on every query path.** `Query.All`, `Pick`, `Seek`, and `SeekH` all report 0 B/op / 0 allocs/op at the tested population.

## Comparing Against Other Go ECS Libraries

Cross-framework numbers (Arche, Donburi, Ento, and others) are maintained separately in [go-ecs-benchmarks](https://github.com/mlange-42/go-ecs-benchmarks) by [@mlange-42](https://github.com/mlange-42), to avoid bias from differently-shaped local benchmarks. Before drawing conclusions from that project, check which GOKe version (git tag) it's comparing against — published results can lag behind GOKe's `main` branch, and (as above) the machine they were run on matters as much as the version.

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
* [Bulk Operations and When to Use Them](Bulk-Operations-and-When-to-Use-Them) — `Editor`/`ValueEditor`/`Remover` vs `CmdBuf.AddOne`/`RemoveOne`, the choice these numbers inform
* [Systems & Execution Planning](Systems-and-Execution-Planning) — how `CmdBuf`/`Editor` trigger the migrations measured above
* [BENCHMARKS.md](https://github.com/kjkrol/goke/blob/main/BENCHMARKS.md) — full per-component-count tables and methodology
