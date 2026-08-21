# Bulk Operations and When to Use Them

GOKe gives you two different tools for the same underlying job — adding/removing components or
entities — and picking the wrong one doesn't break anything, it just pays for batching you're not
using. This page is about telling them apart.

## The Two Patterns

| Pattern | Reach entities via | Applies through | Use when |
|:---|:---|:---|:---|
| **Bulk** | An active `Query` you're already iterating | `Editor` / `ValueEditor` / `Remover`, staged via `Query.BeginMigrate` → `MigrateBuf.Add` → `MigrateBuf.Commit` | You're inside a `Query.All`/`Pick` loop and want to add/remove a component (or remove the entity) for some or all of what matched |
| **Single-entity** | An id from outside any `Query` — an event, a saved reference, a network message | `CmdBuf.AddOne` / `RemoveOne` / `RemoveCompOne` | You have one specific entity id and no query loop to piggyback on |

Both end up doing an archetype migration — see [Core Concepts: Archetypes & Queries](Core-Concepts-Archetypes-and-Queries)
for why adding/removing a component always is one. The difference is *how many entities move per
migration call*.

## Bulk: Batch a Whole Matched Chunk

When you're already walking a `Query`'s matches, every entity in the current chunk that needs the
same structural change can be staged together and applied as **one block-copy migration**, instead
of moving them one at a time. `examples/bulk-edit-demo/main.go` shows both directions — tagging
entities and later sweeping them:

```go
liveQuery := si.NewQueryBuilder(&pos).Exclude(goke.Exclude[Stale]()).Build()
tagStale := liveQuery.NewEditorBuilder(&stale).Build()

// ...inside Update...
liveQuery.All()
for liveQuery.Next() {
    cursor := liveQuery.Cursor()
    if len(cursor.IDs) == 0 {
        continue
    }
    mb := liveQuery.BeginMigrate(cb)
    for _, id := range cursor.IDs {
        mb.Add(id)
    }
    mb.Commit(tagStale)
}
```

Every id from the current chunk goes into the same `MigrateBuf` before `Commit` — the whole chunk
migrates to the `{..., Stale}` archetype in one pass, not `len(cursor.IDs)` separate moves. The
companion pass, removing every `Stale` entity, is the same shape with a `*goke.Remover` (from
`si.Remover()`) instead of an `*Editor`:

```go
staleQuery.All()
for staleQuery.Next() {
    cursor := staleQuery.Cursor()
    if len(cursor.IDs) == 0 {
        continue
    }
    mb := staleQuery.BeginMigrate(cb)
    for _, id := range cursor.IDs {
        mb.Add(id)
    }
    mb.Commit(remover)
}
```

`ValueEditor` (built via `query.NewValueEditorBuilder(&comp).Build()`) is the value-carrying sibling
of `Editor`: it adds exactly one component, but instead of every migrated entity getting the same
zero value, you write a per-entity value for it during the same pass — computed while you already
have the matched cursor in hand, so it can depend on data the query is exposing (e.g. deriving a new
component from one you're already reading):

```go
query.All()
for query.Next() {
    cursor := query.Cursor()
    if len(cursor.IDs) == 0 {
        continue
    }
    vals := cb.AddCompValue(valueEditor, &newComp, query.ChunkSnapshot(), cursor.IDs)
    for i, id := range cursor.IDs {
        vals[i] = computeValueFor(id) // written in place, applied at the next Sync
    }
}
```

## Single-Entity: No Query to Batch Through

Sometimes the entity you need to touch didn't come from a `Query` loop at all — a pickup event, a
message naming an entity by id, a reference you stashed earlier. Forcing that through `Query.Pick`
just to get a `BeginMigrate` handle pays `Pick`'s per-id lookup cost without any batching benefit,
since there's nothing else in the "batch." `examples/single-entity-demo/main.go`:

```go
applyPickups := ecs.RegSys(goke.SystemFn{
    OnUpdate: func(cb *goke.CmdBuf, d time.Duration) {
        for _, ev := range pendingPickups {
            cb.AddOne(ev.target, buffID, Buff{Multiplier: ev.multiplier})
        }
        pendingPickups = pendingPickups[:0]
    },
})
```

`cb.AddOne(id, compID, value)` and its siblings — `cb.RemoveCompOne(id, compID)` (drop one
component) and `cb.RemoveOne(id)` (destroy the entity) — queue a single-entity structural change
directly on the `CmdBuf`, applied at the next `Sync()`, same deferred-until-`Sync` contract as every
`CmdBuf` command, just without the `Query`/`Editor` machinery in between.

## How to Choose

Ask one question: **are you already inside a `Query.Next()` loop for these entities?**

* **Yes** — use `Editor`/`ValueEditor`/`Remover` via `BeginMigrate`. You get the batching for free;
  reaching for `CmdBuf.AddOne` per entity here would migrate each one separately even though they're
  all landing in the same destination archetype.
* **No** — the ids arrived from outside (an event, a stored reference, scattered across possibly
  different archetypes) — use `CmdBuf.AddOne`/`RemoveOne`/`RemoveCompOne` directly. Building a
  `Query`/`Editor` here buys you nothing: there's no batch to amortize the setup against.

The two example programs above are a deliberate pair — each one's comments point at the other,
explaining why *that* file's approach is the right one for *that* file's situation. Reading them
side by side is the fastest way to internalize the split.

## Related Pages

* [Core Concepts: Archetypes & Queries](Core-Concepts-Archetypes-and-Queries) — why any add/remove is an archetype migration in the first place
* [Systems & Execution Planning](Systems-and-Execution-Planning) — `CmdBuf`, `Sync()`, and where these calls fit in a tick
* [Benchmark Results](Benchmark-Results) — measured per-entity cost of `Editor`/`ValueEditor`/`Remover` migrations
