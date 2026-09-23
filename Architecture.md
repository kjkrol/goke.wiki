# Architecture

GOKe's internals are layered into small, single-responsibility packages, each only allowed to import
the layer(s) below it — enforced by a dependency-rule test in the repository (`dep_rules_test.go`),
not just convention. This page shows that layering as two diagrams instead of one dense graph: the
top-level wiring is a small tree and reads cleanly on its own; the shared foundation those packages
all sit on is denser, so it's a table where a graph would just be a thicket of crossing arrows.

For what each package actually *does* — a sentence of responsibility per package — see the
[Architecture table in the README](https://github.com/kjkrol/goke#architecture); this page is about
the *shape* of the dependencies, not a replacement for those descriptions.

## Package Reference

| Package | What it owns |
|:---|:---|
| [`goke`](https://github.com/kjkrol/goke/blob/main/doc.go) | Public API |
| [`iter`](https://github.com/kjkrol/goke/blob/main/iter/doc.go) | Cursor, column access |
| [`internal/reg`](https://github.com/kjkrol/goke/blob/main/internal/reg/doc.go) | Top-level world registry |
| [`internal/orch`](https://github.com/kjkrol/goke/blob/main/internal/orch/doc.go) | Scheduler, `CmdBuf` |
| [`internal/ent`](https://github.com/kjkrol/goke/blob/main/internal/ent/doc.go) | Entity lifecycle, `Factory`/`Editor` |
| [`internal/query`](https://github.com/kjkrol/goke/blob/main/internal/query/doc.go) | Query matching |
| [`internal/persist`](https://github.com/kjkrol/goke/blob/main/internal/persist/doc.go) | Save/Load encoding |
| [`internal/addr`](https://github.com/kjkrol/goke/blob/main/internal/addr/doc.go) | Entity address book |
| [`internal/bulk`](https://github.com/kjkrol/goke/blob/main/internal/bulk/doc.go) | Bulk-op contract |
| [`internal/arch`](https://github.com/kjkrol/goke/blob/main/internal/arch/doc.go) | Archetypes, archetype graph |
| [`internal/colstore`](https://github.com/kjkrol/goke/blob/main/internal/colstore/doc.go) | Per-archetype column storage |
| [`internal/chunk`](https://github.com/kjkrol/goke/blob/main/internal/chunk/doc.go) | Cache-aligned chunk memory |
| [`internal/comp`](https://github.com/kjkrol/goke/blob/main/internal/comp/doc.go) | Component registration |

## Top-Level Wiring

The public `goke` package only wires together two things directly: `reg.Registry` (entities,
components, archetypes, queries) and `orch.Scheduler` (systems, `CmdBuf`, the execution plan).
`reg.Registry` in turn is built from three packages that each own one concern — entity/archetype
lifecycle, querying, and persistence:

```mermaid
graph TD
    goke["goke (public API)"] --> reg["internal/reg"]
    goke --> orch["internal/orch"]

    reg --> ent["internal/ent"]
    reg --> query["internal/query"]
    reg --> persist["internal/persist"]
```

Everything below this — `ent`, `query`, `persist`, and `orch` — is built on the same shared
foundation, described next.

## The Foundation

Six packages (`comp`, `chunk`, `colstore`, `arch`, `addr`, `bulk`) form a small, mostly-linear stack
under everything else. A few packages reach past the layer directly below them (`colstore` also uses
`iter` directly, not just through `chunk`; `arch`/`addr`/`bulk` all use `comp` directly too, not just
through `colstore`) — those are real, deliberate direct dependencies (avoiding an unnecessary
indirection for something used everywhere), not omissions:

```mermaid
graph TD
    comp["internal/comp"] --> iter["iter"]
    chunk["internal/chunk"] --> comp

    colstore["internal/colstore"] --> comp
    colstore --> chunk
    colstore --> iter

    arch["internal/arch"] --> comp
    arch --> colstore

    addr["internal/addr"] --> arch
    addr --> colstore

    bulk["internal/bulk"] --> arch
    bulk --> colstore

    iter --> uid["uid (external module)"]
```

## Who Uses the Foundation

`ent`, `query`, `persist`, `orch`, and `reg` each sit on top of this foundation — and largely overlap
in which parts of it they use, which is exactly what made drawing this as one graph unreadable. As a
table instead:

| Package | Depends on |
|:---|:---|
| `internal/ent` | `addr`, `arch`, `bulk`, `colstore`, `comp`, `iter` |
| `internal/query` | `addr`, `arch`, `bulk`, `colstore`, `comp`, `iter` |
| `internal/persist` | `addr`, `arch`, `colstore`, `comp`, `iter` (no `bulk` — it doesn't do batch migrations, only serialize/deserialize) |
| `internal/orch` | `bulk`, `chunk`, `comp` (`chunk` directly, for `CmdBuf`'s own deferred-command page pool — not routed through `colstore`) |
| `internal/reg` | `arch`, `bulk`, `comp`, plus `ent`/`query`/`persist` themselves (see [Top-Level Wiring](#top-level-wiring)) |

`ent` and `query` have identical foundation dependencies — sensible, since both walk archetype tables
by component id, just for different purposes (mutating vs. reading).

## The Base of Everything: `uid.UID64`

Every diagram above bottoms out at [`github.com/kjkrol/uid`](https://github.com/kjkrol/uid) — the
one external dependency GOKe's engine has. It defines `uid.UID64`, the generational entity ID type,
and it's worth knowing two things about it beyond "detects stale references":

* **The whole ID pool is save/restorable, not just individual IDs.** `uid.UID64Pool.State()` snapshots
  the pool's bookkeeping (next index, per-index generations, free list) as plain data;
  `UID64Pool.Restore(...)` replaces it. This is exactly what lets GOKe's own [Save and Load](Persistence-Save-and-Load)
  hand back the *same* `uid.UID64` values after a round trip, instead of renumbering entities on load.
* **8 of the 64 bits are reserved for user-defined metadata**, carved up via `uid.NewMetaSegment(length, offset)` — untouched by the pool, free for a host library to stash its own small per-entity tag on an id it's already passing around. Example: an earlier version of [`aabbworld`](https://github.com/kjkrol/aabbworld) (the spatial-index library [gram](https://github.com/kjkrol/gram) uses) spent 2 of those bits tagging which AABB fragment a grid entry belonged to; its current grid keeps the fragments beside the id instead, leaving all 8 bits to the game.

## Related Pages

* [Core Concepts: Archetypes & Queries](Core-Concepts-Archetypes-and-Queries) — what an archetype, a `Mask`, and the archetype graph actually are, conceptually
* [Systems & Execution Planning](Systems-and-Execution-Planning) — what `internal/orch` (the scheduler, `CmdBuf`, `Sync`) does with its foundation
* [Persistence: Save and Load](Persistence-Save-and-Load) — what `internal/persist` does with its foundation
