# Getting Started with GOKe

GOKe is a high-performance, archetype-based Entity Component System for Go. This guide walks through the core API — entities, components, queries, systems, and the command buffer — building up to a complete, runnable example.

All code below matches `github.com/kjkrol/goke/v3` as it exists today; you can copy any snippet straight into a `main.go`.

## 1. Installation

```bash
go mod init your-project-name
go get github.com/kjkrol/goke/v3
```

> GOKe requires **Go 1.27+**. Note the `/v3` in the import path — `goke` is currently at major version 3.

## 2. Initialize the World

```go
import "github.com/kjkrol/goke/v3"

ecs := goke.New()
```

`goke.New` accepts optional `ECSOption`s to pre-size internal storage, e.g. `goke.New(goke.WithEntityCap(10_000))`.

## 3. Components

A component is a plain Go struct holding data. Register each type once at startup with `RegComp[T]`, a generic method on `*ECS`:

```go
type Position struct{ X, Y float32 }
type Velocity struct{ X, Y float32 }

posID := ecs.RegComp[Position]()
velID := ecs.RegComp[Velocity]()
```

`RegComp` returns a `goke.CompID` — cache it if you need to add that component dynamically through a `CmdBuf` (see below). For most code you won't touch `CompID` directly; instead you declare a typed handle:

```go
var pos goke.Comp[Position]
var vel goke.Comp[Velocity]
```

`Comp[T]` is the handle you pass (by address, `&pos`) to a `Factory`, `QueryBuilder`, or `EditorBuilder` to bind that column. The same variable can be reused across all three — it doesn't belong to any one of them.

## 4. `SysInit`: Where Construction Happens

`Factory` and `Query` can't be built directly on `*ECS` — they're built from a `*goke.SysInit`, which you only get inside a system's `Init` (or the one-time `ecs.Setup` call described next). This isn't extra ceremony for its own sake: it's what ties a system's setup to registry state it actually understands, instead of letting construction happen at arbitrary points before anything is registered.

```go
type System interface {
    Init(*SysInit)
    Update(*CmdBuf, time.Duration)
}
```

The rest of this guide builds factories and queries inside `Init` callbacks — via `ecs.Setup` for one-time world seeding, or `ecs.RegSys` for a system that needs its own on every tick.

## 5. Seeding the World with `ecs.Setup`

Before any ticking starts, you usually need to spawn some initial entities. `ecs.Setup` runs a list of systems exactly once each — `Init`, then `Update`, then `Sync` — fully applying one system's effects before the next one's `Init` runs, so a later system in the list can see what an earlier one spawned:

```go
ecs.Setup(goke.SystemFn{OnInit: func(si *goke.SysInit) {
    factory := si.NewFactory(&pos, &vel)
    factory.Create(1)      // request 1 entity
    factory.Next()         // advance to the (only) batch
    entityID := factory.IDs[0]

    cursor := factory.Cursor
    pos.Slice(&cursor)[0] = Position{X: 0, Y: 0}
    vel.Slice(&cursor)[0] = Velocity{X: 1, Y: 1}
}})
```

`ecs.Setup` is callable once per `ECS` lifetime (`ecs.Reset()` starts a new one, allowing another `Setup` call). `SystemFn{OnInit: ...}` is the lightest way to run one-off setup logic without declaring a named type — see [Systems & Execution Planning](Systems-and-Execution-Planning) for the full `SystemFn`/`System` picture.

`factory.Create(n)` followed by a `for factory.Next() { ... }` loop is the pattern for larger batches — each `Next()` call may yield a different chunk-sized slice, so index into `factory.IDs` and `comp.Slice(cur)` together:

```go
factory.Create(1000)
cursor := &factory.Cursor
for factory.Next() {
    velocities := vel.Slice(cursor)
    for i := range cursor.IDs {
        velocities[i] = Velocity{X: 1, Y: 0}
    }
}
```

## 6. Querying Entities

A `Query` declares which components a system needs, both for filtering (which entities match) and data access (which columns it can read/write). Build it from `SysInit`, same as a `Factory`:

```go
var query *goke.Query
// ...inside a System.Init(si *goke.SysInit)...
query = si.NewQueryBuilder(&pos, &vel).Build()
```

`Include[T]()` and `Exclude[T]()` add filter-only constraints that don't occupy a tracked column:

```go
query = si.NewQueryBuilder(&pos, &vel).Exclude(goke.Exclude[Processed]()).Build()
```

A `Query` supports several access patterns, all driven by `query.Cursor()`:

* **`All()` + `Next()`** — bulk, chunk-at-a-time iteration. Fastest path; use it for "process every matching entity".
* **`Pick(ids)` + `Next()`** — iterate a known subset of entities.
* **`Seek(id)`** — direct, single-entity lookup; returns `false` if the entity doesn't match.
* **`SeekH(id)`** — a faster `Seek` for a batch of entities already known to share one archetype (established by a prior `Seek` on the same `Query`); returns `false` if the archetype turns out to differ.

```go
query.All()
for query.Next() {
    cursor := query.Cursor()
    positions := pos.Slice(cursor)
    velocities := vel.Slice(cursor)
    for i := range cursor.IDs {
        positions[i].X += velocities[i].X
        positions[i].Y += velocities[i].Y
    }
}
```

```go
if query.Seek(entityID) {
    p := pos.At(query.Cursor()) // *Position, not a slice
    fmt.Println(p.X, p.Y)
}
```

Use `Slice(cursor)` in `All`/`Factory` mode (you get a `[]T` aligned with `cursor.IDs`) and `At(cursor)` in `Pick`/`Seek` mode (you get a `*T` for the current entity).

## 7. Systems

A system is a unit of per-tick logic. For logic with no state to hold between ticks, `SystemFn` covers it without a named type:

```go
var query *goke.Query
var movementSystem goke.Runnable

movementSystem = ecs.RegSys(goke.SystemFn{
    OnInit: func(si *goke.SysInit) {
        query = si.NewQueryBuilder(&pos, &vel).Build()
    },
    OnUpdate: func(_ *goke.CmdBuf, d time.Duration) {
        query.All()
        for query.Next() {
            cursor := query.Cursor()
            positions := pos.Slice(cursor)
            velocities := vel.Slice(cursor)
            for i := range cursor.IDs {
                positions[i].X += velocities[i].X
                positions[i].Y += velocities[i].Y
            }
        }
    },
})
```

`SystemFn{OnInit: ..., OnUpdate: ...}` implements `System` directly — set either field (or both) as needed. For logic that needs to hold state across ticks (its own struct fields, not just captured closures), implement the `System` interface on a named type instead and register it the same way: `ecs.RegSys(mySystem)`.

`ecs.RegSys` calls `Init` immediately and adds the system to the scheduler right away — keep the returned `goke.Runnable`, you'll pass it to `ctx.Run`/`ctx.RunParallel` in your plan.

## 8. Structural Changes

A system must never add/remove components or destroy entities directly while a query might be iterating — that would invalidate in-flight iterators. GOKe gives you two ways to queue a structural change instead, and which one to reach for depends on how you're touching the entity:

* Already inside a `Query.All`/`Pick` loop, want to change some or all of what matched? Use `Editor`/`ValueEditor`/`Remover`, staged via `Query.BeginMigrate`.
* Have one specific entity id from outside any query — an event, a stored reference? Use `CmdBuf.AddOne`/`RemoveOne`/`RemoveCompOne` directly.

```go
processedID := ecs.RegComp[Processed]()

billing := ecs.RegSys(goke.SystemFn{OnUpdate: func(cb *goke.CmdBuf, d time.Duration) {
    for _, id := range pendingEvents {
        cb.AddOne(id, processedID, Processed{})
    }
}})
```

Either way, nothing is actually applied until the next `ctx.Sync()` — see [Bulk Operations and When to Use Them](Bulk-Operations-and-When-to-Use-Them) for the full comparison with real example code for both directions, and [Systems & Execution Planning](Systems-and-Execution-Planning) for how `Sync()` fits into a tick.

## 9. The Execution Plan

`SetPlan` declares how systems run each tick — sequentially, in parallel, and where to flush the command buffer:

```go
ecs.SetPlan(func(ctx goke.RunCtx, d time.Duration) {
    ctx.Run(movementSystem, d)
    ctx.Sync()
})
```

* `ctx.Run(sys, d)` — runs one system synchronously.
* `ctx.RunParallel(d, sysA, sysB, ...)` — runs systems concurrently. It is **your responsibility** to ensure parallel systems touch disjoint component sets — GOKe does not detect data races for you.
* `ctx.Sync()` — applies every change buffered via `CmdBuf` since the last `Sync()`, then leaves storage in a consistent state for the next stage.

## 10. The Game Loop

```go
for !done {
    ecs.Tick(time.Second / 120)
}
```

`Tick` runs the plan once with the given delta time.

## 11. Putting It Together: Dice Game Simulation

A complete, runnable example: two players bet on a die roll; rolling and betting happen in parallel, then a judge system marks the winner via the command buffer, then a reactive system reports it.

```go
package main

import (
	"fmt"
	"math/rand"
	"time"

	"github.com/kjkrol/goke/v3"
	"github.com/kjkrol/uid"
)

type Dice struct{ Value int }
type Player struct{ Bet int }

// Winner is a tag component (empty struct) used to mark winning entities.
type Winner struct{}

var gameFinished = false
var turnCounter = 0
var winnerID, diceID, playerID goke.CompID

func main() {
	ecs := goke.New()

	winnerID = ecs.RegComp[Winner]()
	diceID = ecs.RegComp[Dice]()
	playerID = ecs.RegComp[Player]()

	var dice goke.Comp[Dice]
	var player goke.Comp[Player]
	var diceEnt uid.UID64
	ecs.Setup(goke.SystemFn{OnInit: func(si *goke.SysInit) {
		diceFactory := si.NewFactory(&dice)
		diceFactory.Create(1)
		diceFactory.Next()
		diceEnt = diceFactory.IDs[0]
		dice.Slice(&diceFactory.Cursor)[0] = Dice{Value: 0}

		playerFactory := si.NewFactory(&player)
		playerFactory.Create(2)
		fc := &playerFactory.Cursor
		for playerFactory.Next() {
			players := player.Slice(fc)
			for i := range playerFactory.IDs {
				players[i] = Player{Bet: 0}
			}
		}
	}})

	// System A: roll the dice
	var vDice *goke.Query
	rollSys := ecs.RegSys(goke.SystemFn{
		OnInit: func(si *goke.SysInit) {
			vDice = si.NewQueryBuilder(&dice).Build()
		},
		OnUpdate: func(cb *goke.CmdBuf, d time.Duration) {
			diceCursor := vDice.Cursor()
			vDice.All()
			for vDice.Next() {
				diceSlice := dice.Slice(diceCursor)
				for i := range diceCursor.IDs {
					diceSlice[i].Value = rand.Intn(6) + 1
				}
			}
		},
	})

	// System B: players place bets
	var vPlayers *goke.Query
	betSys := ecs.RegSys(goke.SystemFn{
		OnInit: func(si *goke.SysInit) {
			vPlayers = si.NewQueryBuilder(&player).Build()
		},
		OnUpdate: func(cb *goke.CmdBuf, d time.Duration) {
			playerCursor := vPlayers.Cursor()
			vPlayers.All()
			for vPlayers.Next() {
				players := player.Slice(playerCursor)
				for i := range playerCursor.IDs {
					players[i].Bet = rand.Intn(6) + 1
				}
			}
		},
	})

	// System C: judge the results, tag the winner via the command buffer
	var diceQuery *goke.Query
	judgeSys := ecs.RegSys(goke.SystemFn{
		OnInit: func(si *goke.SysInit) {
			diceQuery = si.NewQueryBuilder(&dice).Build()
		},
		OnUpdate: func(cb *goke.CmdBuf, d time.Duration) {
			if gameFinished {
				return
			}
			turnCounter++

			diceQuery.Seek(diceEnt)
			diceComp := dice.At(diceQuery.Cursor())
			fmt.Printf("Turn %d | Dice Result: %d\n", turnCounter, diceComp.Value)

			playerCursor := vPlayers.Cursor()
			vPlayers.All()
			for vPlayers.Next() {
				players := player.Slice(playerCursor)
				for i, entityID := range playerCursor.IDs {
					bet := players[i].Bet
					fmt.Printf("   Player %d bet: %d\n", entityID, bet)
					if bet == diceComp.Value {
						gameFinished = true
						cb.AddOne(entityID, winnerID, Winner{})
					}
				}
			}
		},
	})

	// System D: reactive — runs only after Winner has been applied
	var vWinners *goke.Query
	displayWinnerSys := ecs.RegSys(goke.SystemFn{
		OnInit: func(si *goke.SysInit) {
			vWinners = si.NewQueryBuilder().Include(goke.Include[Winner]()).Build()
		},
		OnUpdate: func(cb *goke.CmdBuf, d time.Duration) {
			winnerCursor := vWinners.Cursor()
			vWinners.All()
			for vWinners.Next() {
				for _, e := range winnerCursor.IDs {
					fmt.Printf("VICTORY! Entity %d is marked as a Winner!\n", e)
				}
			}
		},
	})

	ecs.SetPlan(func(ctx goke.RunCtx, d time.Duration) {
		ctx.RunParallel(d, rollSys, betSys) // disjoint components: safe in parallel
		ctx.Sync()
		ctx.Run(judgeSys, d)
		ctx.Sync() // applies the Winner tag from judgeSys
		ctx.Run(displayWinnerSys, d)
	})

	fmt.Println("Starting GOKe Dice Game Simulation...")
	for !gameFinished {
		ecs.Tick(16 * time.Millisecond)
		time.Sleep(200 * time.Millisecond)
	}
	fmt.Println("Simulation ended.")
}
```

> The full source lives at [examples/parallel-demo/main.go](https://github.com/kjkrol/goke/blob/main/examples/parallel-demo/main.go) in the repository — clone it and `go run ./examples/parallel-demo` to see it live.

## Next Steps

* Browse [examples/](https://github.com/kjkrol/goke/tree/main/examples): `simple-demo` (minimal movement system), `mini-demo`, `bulk-edit-demo` and `single-entity-demo` (structural edits, batch vs. single), `persistence-demo` (`Save`/`Load`), and `module-demo` (composing independent `Module`s).
* Read [Bulk Operations and When to Use Them](Bulk-Operations-and-When-to-Use-Them) and [Persistence: Save and Load](Persistence-Save-and-Load) for the two topics this guide only introduces.
* Read the package-level docs (`go doc github.com/kjkrol/goke/v3` or [pkg.go.dev](https://pkg.go.dev/github.com/kjkrol/goke/v3)) for the full API surface, including `WithEntityCap`/`WithEntityFreeCap` tuning options and `ecs.Reset()`.
* See the [README](https://github.com/kjkrol/goke#readme) for benchmark numbers, the internal package architecture, and current limitations (e.g. the 128-component-type default cap).
