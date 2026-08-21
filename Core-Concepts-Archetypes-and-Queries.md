# Core Concepts: Archetypes & Queries

This page explains *why* GOKe is organized the way it is — the archetype model underneath `Factory`, `Query`, and `Editor` — so the API in [Getting Started](Getting-Started-with-GOKe) makes sense rather than feeling like arbitrary rules.

## Entities Are Just IDs

An entity is a `uid.UID64` — a 64-bit value packing an **index** and a **generation**. The index points at a storage slot; the generation is bumped every time that slot is recycled. This means a stale `UID64` held by old code can never silently alias a *different* entity that now lives at the same index — generation mismatch is detected and the reference is treated as invalid. Entities carry no data themselves; all data lives in components.

## Components Are Columns, Not Fields on an Object

A component is a plain Go struct (`Position{X, Y float32}`). When you call `ecs.RegComp[T]()`, GOKe assigns that type a `CompID` (an integer, capped at 128 distinct types by default — see [Limitations](https://github.com/kjkrol/goke#limitations)) and records its size/alignment. That's it for "registration" — the type itself doesn't move anywhere yet. Most code never calls `RegComp` directly — `Factory`/`QueryBuilder` resolve a component type automatically the first time you pass a `Comp[T]` handle to them.

Components only get a physical home once an entity *has* them. Storage is column-oriented (Structure of Arrays): all `Position` values for entities sharing the same composition live packed together in one array, all `Velocity` values in another. There is no per-entity struct holding `{pos, vel, ...}` — that's the OOP layout GOKe deliberately avoids, because it scatters reads across cache lines when you only need one field across many entities.

## Archetypes: Entities Grouped by Composition

An **archetype** is the set of entities that currently have *exactly* the same set of component types. Internally, an archetype is identified by a `Mask` (a fixed-size bitset of `CompID`s) and owns a table of column chunks — one column per component type in that composition.

* An entity with `{Position, Velocity}` lives in a different archetype than one with `{Position, Velocity, Health}` — even though the second is a superset.
* `Factory`, `Query`, and `Editor` all operate in terms of archetypes, not individual entities:
  * `si.NewFactory(&pos, &vel)` resolves (or creates) the `{Position, Velocity}` archetype and writes new entities straight into its columns.
  * `si.NewQueryBuilder(&pos, &vel).Build()` finds every archetype whose mask is a superset of `{Position, Velocity}` (and not excluded), and remembers that list.
  * `Editor`/`ValueEditor`/`Remover`, applied via `Query.BeginMigrate`, move a batch of entities from their current archetype to a different one in one pass — this is called a **migration**.

### Why Adding/Removing a Component Is a Migration, Not a Field Write

Because columns are grouped per-archetype, adding `Health` to an entity means its `Position`/`Velocity` values must move from the `{Position, Velocity}` table into the `{Position, Velocity, Health}` table — a different physical location. That move is what `Editor`/`CmdBuf.AddOne` actually do under the hood, whichever one you reach for — see [Bulk Operations and When to Use Them](Bulk-Operations-and-When-to-Use-Them) for which is which. It is not free, but it is **O(width of source/destination archetype)**, not O(population) — see [Benchmark Results](Benchmark-Results) for the actual cost curve, and note that it's driven by how *wide* the archetypes involved are, not by how many fields a single edit touches.

The **archetype graph** caches these transitions: the first time an entity moves from archetype A to archetype B by adding component X, that edge (`A --add X--> B`) is recorded. Every subsequent entity making the same A→B transition follows the cached edge — a single array lookup instead of resolving the target archetype from scratch.

### Dense Storage via Swap-and-Pop

When an entity leaves an archetype (removed, or migrated elsewhere), its old slot doesn't become a hole. The last entity in that chunk is moved into the freed slot instead. This keeps every chunk fully packed — no fragmentation, no background compaction pass, and `Query.All` never iterates over "dead" slots.

## Queries: Matching Archetypes, Not Scanning Entities

A `Query` (internally `Matcher`) doesn't search entity-by-entity. At build time it scans the set of known archetypes once and keeps a list of the ones matching its include/exclude mask. As new archetypes are created later (e.g. the first time some entity gets a novel component combination), the query catalog notifies every live `Query` so its match list stays current — you never need to rebuild a `Query`.

For each matching archetype, the query precomputes the byte offset of every tracked column ahead of time (a `BakedTable`). This is why iteration is pure pointer arithmetic with no per-entity column lookup or hashing.

### The Access Patterns

| Pattern | Use when | Cost shape |
|:---|:---|:---|
| `All()` + `Next()` | Processing every entity matching the query | Linear in matched population; chunk-at-a-time, cache-friendly |
| `Pick(ids)` + `Next()` | You already have a specific subset of entity IDs to process | Per-entity index resolution; no benefit from contiguous storage |
| `Seek(id)` | You need exactly one entity's data, right now | O(1) index lookup; checked against the mask, so it correctly reports `false` for an entity that doesn't match |
| `SeekH(id)` | Repeated single-entity lookups already known to share one archetype (e.g. a batch just resolved by a prior `Seek`) | O(1), skips the mask/liveness check `Seek` does — assumes the caller already knows it's valid |

`Include[T]()` / `Exclude[T]()` only affect *which* archetypes match — they never give you a data column. Use them for "must have / must not have" filters where you don't need to read the component's value (e.g. excluding entities tagged `Processed`).

## Tags: Components With No Data

A struct with no fields (`type Winner struct{}`) is a perfectly normal component — it still gets a `CompID`, still has a bit in the archetype mask, and migrations involving it still move an entity between archetypes. It just doesn't occupy any column storage, since there's nothing to store. This is the idiomatic way to mark entities ("this one's a winner", "this one's been processed") without inventing a separate tagging mechanism — see the `Winner`/`Processed` examples in [Getting Started](Getting-Started-with-GOKe).

## Related Pages

* [Getting Started with GOKe](Getting-Started-with-GOKe) — hands-on walkthrough of the API surface described conceptually above
* [Bulk Operations and When to Use Them](Bulk-Operations-and-When-to-Use-Them) — `Editor`/`ValueEditor`/`Remover` (batch migration) vs `CmdBuf.AddOne`/`RemoveOne` (single entity)
* [Systems & Execution Planning](Systems-and-Execution-Planning) — how `CmdBuf`-buffered migrations interact with parallel systems and `Sync()`
* [Benchmark Results](Benchmark-Results) — measured cost of archetype migrations, `Query.All`/`Pick`/`Seek`/`SeekH`, and `Factory.Create` across population sizes
