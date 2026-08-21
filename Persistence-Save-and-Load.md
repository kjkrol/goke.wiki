# Persistence: Save and Load

GOKe can write a full snapshot of the world — every registered component type, the archetypes
entities are grouped into, and each entity's own identity — to a file, and restore it exactly. This
page covers the public API: `Pause`/`Save`/`Load`, matching components by name via `LoadComp`, and
how a `Module` can publish its own components' load tokens so a composing program doesn't have to
name them by hand.

## Pause, Then Save

`Save` requires the world to be paused first — nothing may mutate storage while it's being written,
and `Pause` is how you get that guarantee:

```go
ecs.Pause()
if err := ecs.Save(path); err != nil {
    panic(err)
}
```

`Tick` panics while paused, so this is a hard stop, not a suggestion — there's no way to accidentally
run a system mid-`Save`. `Resume()` lifts it again once you're done (`Pause`/`Resume` are also just a
general-purpose stop-the-world toggle, useful outside persistence too — e.g. pausing a game on a menu
screen).

## Load: Components Matched by Name, Not Order

Loading needs to know which Go types the file's saved component IDs correspond to — a fresh process
run has no memory of the mapping the original `RegComp` calls established. `goke.LoadComp[T]()`
builds a token naming `T`; you hand `Load` every token it might need, in **any order**:

```go
ecs := goke.New()
if err := ecs.Load(path, goke.LoadComp[Position](), goke.LoadComp[Score]()); err != nil {
    panic(err)
}
```

`Load` matches each token against the file's own recorded component directory **by type name**, then
registers components itself, in the order the file recorded them — not the order you listed the
tokens. This is why argument order is a non-issue: a saved file's component directory is authoritative,
`LoadComp` tokens are just "here's what I know how to register if you ask for it by this name."

Because `Load` does its own registration, it has to run **before** anything else touches the
registry — before `Setup`, before any `RegComp` call. `examples/persistence-demo/main.go` shows the
full round trip: one process seeds and saves, a second, entirely fresh `ECS` loads and reads it back:

```go
func loadWorld(path string) {
    ecs := goke.New()

    if err := ecs.Load(path, goke.LoadComp[Position](), goke.LoadComp[Score]()); err != nil {
        panic(err)
    }

    var pos goke.Comp[Position]
    var score goke.Comp[Score]
    var query *goke.Query
    ecs.Setup(goke.SystemFn{OnInit: func(si *goke.SysInit) {
        query = si.NewQueryBuilder(&pos, &score).Build()
    }})

    query.All()
    for query.Next() {
        // ...read positions/scores back, entity ids intact...
    }
}
```

Entity ids survive the round trip exactly — an id you held before `Save` refers to the same logical
entity after `Load`, not a renumbered one.

## Persistence and Modules

A `Module` (see the module system, if your project composes several self-contained packages into one
`ECS`) can publish the load tokens for the components it owns by implementing `CompProvider`'s single
method, `LoadComps() []CompToken`. `examples/module-demo/main.go` has two independent modules doing
exactly this:

```go
func (m *movementModule) LoadComps() []goke.CompToken {
    return goke.LoadComps(&m.pos, &m.vel)
}

func (s *statsModule) LoadComps() []goke.CompToken {
    return goke.LoadComps(&s.tally)
}
```

The composing program never has to name `movementModule`'s or `statsModule`'s component types
directly — it just asks each module for its tokens and hands the combined list to `Load`:

```go
comps := append(movement.LoadComps(), stats.LoadComps()...)
ecs.Load(path, comps...)
```

This is the same reason `LoadComp`-by-name matters at the single-component level, scaled up to whole
modules: the caller composing modules shouldn't need to know — or keep in sync — the internal
component list of a package it's just wiring together.

## Why the File Is Small

`Save`/`Load` gzip-wrap the snapshot stream internally (see [`internal/persist`](https://github.com/kjkrol/goke/blob/main/internal/persist/doc.go)
if you're curious about the on-disk format) — component definitions, archetype layout, and entity
data all compress well since they're structurally repetitive. This is an implementation detail, not
part of the public API; nothing about `Save`/`Load`'s contract depends on it.

## Related Pages

* [Getting Started with GOKe](Getting-Started-with-GOKe) — where `Save`/`Load` fit relative to the rest of setup
* [Systems & Execution Planning](Systems-and-Execution-Planning) — `Pause`/`Resume` as a general stop-the-world toggle, not just a `Save` precondition
* [Core Concepts: Archetypes & Queries](Core-Concepts-Archetypes-and-Queries) — what a component directory/archetype actually is, which is what gets serialized
