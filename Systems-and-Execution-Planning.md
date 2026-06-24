# Systems & Execution Planning

This page covers how GOKe runs your logic each tick: systems, the command buffer, and the execution plan that ties them together — including the details that matter once you start running systems in parallel.

## Systems

A system is anything that implements:

```go
type System interface {
    Update(*CmdBuf, time.Duration)
    Init(*ECS)
}
```

`Init` runs once, immediately, when you call `ecs.RegSys(mySystem)` — use it to build the queries and component handles the system needs and stash them on the struct. `Update` runs every tick the plan schedules it.

For logic that doesn't need to hold state between ticks, skip the interface and register a plain function:

```go
mySys := ecs.RegSysFn(func(cb *goke.CmdBuf, d time.Duration) {
    // ...
})
```

`RegSysFn` wraps the function in a `System` whose `Init` is a no-op, registers it, and returns the resulting `System` value — keep that return value, you'll pass it to `ctx.Run`/`ctx.RunParallel` in your plan.

Both registration paths add the system to the scheduler immediately. There is currently no "unregister" — a system runs for the lifetime of the `ECS` (or until `ecs.Reset()`, which clears all registered systems and their buffers, returning to a blank scheduler).

## Each System Gets Its Own CmdBuf

When you register a system, the scheduler allocates it a dedicated `*CmdBuf`. That's the buffer passed into `Update` every tick — it is never shared with any other system. This is what makes `RunParallel` safe for structural changes: two systems running concurrently are appending to two completely separate buffers, so there's no race on the buffer itself.

What `RunParallel` does **not** protect you from is two systems reading/writing the *same component data* concurrently — see [Parallelism Rules](#parallelism-rules) below.

## The Command Buffer

Inside a system, you never mutate archetypes directly — not because GOKe stops you, but because a structural change (move an entity to a new archetype, free a slot via swap-and-pop) would invalidate any `Query.All`/`Pick` iteration in flight, including iterations happening in other systems within the same parallel stage. Instead you queue the change on the `*goke.CmdBuf` you were handed:

| Call | Effect once applied |
|:---|:---|
| `goke.CmdBufAddComp(cb, id, compID, value)` | Adds (or overwrites) component `value` on entity `id` |
| `cb.RemoveComp(id, compID)` | Removes that component type from entity `id` |
| `cb.RemoveEntity(id)` | Destroys the entity entirely, recycling its ID |

`CmdBufAddComp` is a free function (not a `CmdBuf` method) because it's generic over the component type `T`; `RemoveComp`/`RemoveEntity` don't need that, so they're plain methods on `*goke.CmdBuf` (a type alias for `orch.CmdBuf`).

Queuing a command does not touch storage. It appends a tiny record to a linear allocator inside the buffer — no migration, no archetype lookup happens until `Sync()`.

## Sync: When Buffered Changes Actually Apply

`ctx.Sync()` drains **every** registered system's `CmdBuf` — not just the ones that ran since the last `Sync()` — and applies the queued commands against live storage. After `Sync()` returns:

* Every `Query` your subsequent systems use reflects the new state.
* All drained buffers are reset to empty, ready to accumulate the next stage's commands.

Because `Sync()` is global across all systems rather than scoped to "whatever ran in this stage," queuing a command and *not* calling `Sync()` before the tick ends just means it stays buffered into the next tick — it isn't lost, but it also isn't applied until some `Sync()` call drains it. In practice, always call `Sync()` after any stage that may have queued structural changes you want visible to the next stage.

## The Execution Plan

`SetPlan` takes a function describing, in order, what happens each tick:

```go
ecs.SetPlan(func(ctx goke.RunCtx, d time.Duration) {
    ctx.Run(systemA, d)
    ctx.RunParallel(d, systemB, systemC)
    ctx.Sync()
    ctx.Run(systemD, d)
    ctx.Sync()
})
```

`RunCtx` exposes exactly three operations:

* **`Run(system, d)`** — runs one system synchronously, blocking until it returns.
* **`RunParallel(d, systems...)`** — launches each given system's `Update` on its own goroutine and waits for all of them to finish before returning. There is no implicit `Sync()` afterward — call it explicitly if the parallel stage queued anything the next stage needs to see.
* **`Sync()`** — see above. Returns an `error` (from a malformed `CmdBufAddComp`/internal `Mutator` failure); in most code paths you can call it without checking, but check it if you suspect a mismatched component size/type bug.

`Tick(duration)` calls your plan function once, passing it the elapsed `time.Duration` you give it. There's no implicit fixed timestep — you control the cadence by how often and with what `duration` you call `Tick` in your own loop.

```go
for !done {
    ecs.Tick(time.Second / 120) // your own loop decides timing
}
```

If you call `Tick` before `SetPlan`, GOKe panics with `"ECS Error: Plan is not defined!..."` — set the plan once during setup, before entering the loop.

## Parallelism Rules

`RunParallel` gives you concurrency, not automatic safety. GOKe's stance (from the project's design goals) is **"Power to the Programmer"**: the engine provides the primitives, you guarantee correctness. Concretely:

* **Safe:** two systems in the same `RunParallel` call that read/write entirely disjoint sets of components (e.g. `rollSys` only touches `Dice`, `betSys` only touches `Player` — see the dice game example in [Getting Started](Getting-Started-with-GOKe)).
* **Safe:** any number of systems that only *read* the same component, as long as none of them writes it.
* **Unsafe, and not detected for you:** two systems in the same `RunParallel` call writing the same component column — that's a plain Go data race on the underlying slice, exactly as if you'd shared a `[]T` across goroutines without synchronization.
* **Always safe regardless of overlap:** queuing changes via `CmdBuf` — each system has its own buffer, and nothing is applied until the (single-threaded) `Sync()` call.

If two systems need to touch the same data, either run them with `ctx.Run` sequentially, or restructure so the conflicting work happens through `CmdBuf` instead of a direct write.

## Related Pages

* [Getting Started with GOKe](Getting-Started-with-GOKe) — the same concepts in a hands-on, runnable form
* [Core Concepts: Archetypes & Queries](Core-Concepts-Archetypes-and-Queries) — what actually happens to storage when a `CmdBuf` command is applied at `Sync()`
* [Benchmark Results](Benchmark-Results) — measured cost of the structural operations `CmdBuf`/`Editor` trigger
