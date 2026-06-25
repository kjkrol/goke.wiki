# Getting Started with GOKe

GOKe is a high-performance, archetype-based Entity Component System for Go. This guide walks through the core API — entities, components, queries, systems, and the command buffer — building up to a complete, runnable example.

All code below matches `github.com/kjkrol/goke/v2` as it exists today; you can copy any snippet straight into a `main.go`.

## 1. Installation

```bash
go mod init your-project-name
go get github.com/kjkrol/goke/v2
```

> GOKe requires **Go 1.26+**. Note the `/v2` in the import path — `goke` is currently at major version 2.

## 2. Initialize the World

```go
import "github.com/kjkrol/goke/v2"

ecs := goke.New()
```

`goke.New` accepts optional `ECSOption`s to pre-size internal storage, e.g. `goke.New(goke.WithEntityCap(10_000))`.

## 3. Components

A component is a plain Go struct holding data. Register each type once at startup with `RegComp[T]`:

```go
type Position struct{ X, Y float32 }
type Velocity struct{ X, Y float32 }

posID := goke.RegComp[Position](ecs)
velID := goke.RegComp[Velocity](ecs)
```

`RegComp` returns a `goke.CompID` — cache it if you need to add/remove that component dynamically through a `CmdBuf` (see below). For most code you won't touch `CompID` directly; instead you declare a typed handle:

```go
var pos goke.Comp[Position]
var vel goke.Comp[Velocity]
```

`Comp[T]` is the handle you pass (by address, `&pos`) to a `Factory`, `QueryBuilder`, or `EditorBuilder` to bind that column. The same variable can be reused across all three — it doesn't belong to any one of them.

## 4. Creating Entities with a Factory

`Factory` bulk-spawns entities that all start with the same set of components, writing directly into chunk-shaped storage:

```go
factory := ecs.NewFactory(&pos, &vel)

factory.Create(1)      // request 1 entity
factory.Next()         // advance to the (only) batch
entityID := factory.IDs[0]

cursor := factory.Cursor
pos.Slice(cursor)[0] = Position{X: 0, Y: 0}
vel.Slice(cursor)[0] = Velocity{X: 1, Y: 1}
```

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

## 5. Querying Entities

A `Query` declares which components a system needs, both for filtering (which entities match) and data access (which columns it can read/write):

```go
query := ecs.NewQueryBuilder(&pos, &vel).Build()
```

`Include[T]()` and `Exclude[T]()` add filter-only constraints that don't occupy a tracked column:

```go
query := ecs.NewQueryBuilder(&pos, &vel).Exclude(goke.Exclude[Processed]()).Build()
```

A `Query` supports three access patterns, all driven by `query.Cursor`:

* **`All()` + `Next()`** — bulk, chunk-at-a-time iteration. Fastest path; use it for "process every matching entity".
* **`Pick(ids)` + `Next()`** — iterate a known subset of entities.
* **`Seek(id)`** — direct, single-entity lookup; returns `false` if the entity doesn't match.
* **`SeekH(id)`** — direct, single-entity lookup from homogeneous Archetype; returns `false` if the entity doesn't match.

```go
query.All()
cursor = query.Cursor()
for query.Next() {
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

## 6. Systems

A system is a unit of per-tick logic. The functional form is usually enough:

```go
movementSystem := ecs.RegSysFn(func(_ *goke.CmdBuf, d time.Duration) {
    query.All()
    cursor := query.Cursor()
    for query.Next() {
        positions := pos.Slice(cursor)
        velocities := vel.Slice(cursor)
        for i := range cursor.IDs {
            positions[i].X += velocities[i].X
            positions[i].Y += velocities[i].Y
        }
    }
})
```

For stateful logic, implement the `System` interface instead (`Init(*ECS)` runs once at registration, `Update(*CmdBuf, time.Duration)` runs every tick) and register it with `ecs.RegSys(mySystem)`.

## 7. Structural Changes via the Command Buffer

A system must never add/remove components or destroy entities directly while a query might be iterating — that would invalidate in-flight iterators. Instead, queue the change on the `*goke.CmdBuf` the system receives; it is applied at the next `ctx.Sync()`:

```go
processedID := goke.RegComp[Processed](ecs)

billing := ecs.RegSysFn(func(cb *goke.CmdBuf, d time.Duration) {
    query.All()
    cursor := query.Cursor()
    for query.Next() {
        for _, id := range cursor.IDs {
            // ... compute ...
            goke.CmdBufAddComp(cb, id, processedID, Processed{})
        }
    }
})
```

For ad-hoc, non-buffered structural edits outside the tick/Sync cycle — e.g. setup code before the first `Tick` — use an `Editor` instead. `Editor.Update` migrates an entity to a new archetype immediately:

```go
editor := ecs.NewEditorBuilder(&pos).Delete(goke.Del[Velocity]()).Build()
if editor.Update(entityID) {
    pos.At(&editor.Cursor).Y = 7 // write the newly-added component
}
```

`NewEditorBuilder(comps...)` adds components (like `Add[T]`, mirroring a `Factory`'s components); chain `.Delete(goke.Del[T]())` to remove others. Both can be combined in one migration.

## 8. The Execution Plan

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

## 9. The Game Loop

```go
for !done {
    ecs.Tick(time.Second / 120)
}
```

`Tick` runs the plan once with the given delta time.

## 10. Putting It Together: Dice Game Simulation

A complete, runnable example: two players bet on a die roll; rolling and betting happen in parallel, then a judge system marks the winner via the command buffer, then a reactive system reports it.

```go
package main

import (
	"fmt"
	"math/rand"
	"time"

	"github.com/kjkrol/goke/v2"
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

	winnerID = goke.RegComp[Winner](ecs)
	diceID = goke.RegComp[Dice](ecs)
	playerID = goke.RegComp[Player](ecs)

	// Setup the dice entity
	var dice goke.Comp[Dice]
	diceFactory := ecs.NewFactory(&dice)
	diceFactory.Create(1)
	diceFactory.Next()
	diceEnt := diceFactory.IDs[0]
	dice.Slice(&diceFactory.Cursor)[0] = Dice{Value: 0}

	// Setup two player entities
	var player goke.Comp[Player]
	playerFactory := ecs.NewFactory(&player)
	playerFactory.Create(2)
	fc := &playerFactory.Cursor
	for playerFactory.Next() {
		players := player.Slice(fc)
		for i := range playerFactory.IDs {
			players[i] = Player{Bet: 0}
		}
	}

	// Queries used by the systems below
	vDice := ecs.NewQueryBuilder(&dice).Build()
	vPlayers := ecs.NewQueryBuilder(&player).Build()
	vWinners := ecs.NewQueryBuilder().Include(goke.Include[Winner]()).Build()
	diceQuery := ecs.NewQueryBuilder(&dice).Build()

	diceCursor := vDice.Cursor()
	playerCursor := vPlayers.Cursor()

	// System A: roll the dice
	rollSys := ecs.RegSysFn(func(cb *goke.CmdBuf, d time.Duration) {
		vDice.All()
		for vDice.Next() {
			diceSlice := dice.Slice(diceCursor)
			for i := range diceCursor.IDs {
				diceSlice[i].Value = rand.Intn(6) + 1
			}
		}
	})

	// System B: players place bets
	betSys := ecs.RegSysFn(func(cb *goke.CmdBuf, d time.Duration) {
		vPlayers.All()
		for vPlayers.Next() {
			players := player.Slice(playerCursor)
			for i := range playerCursor.IDs {
				players[i].Bet = rand.Intn(6) + 1
			}
		}
	})

	// System C: judge the results, tag the winner via the command buffer
	judgeSys := ecs.RegSysFn(func(cb *goke.CmdBuf, d time.Duration) {
		if gameFinished {
			return
		}
		turnCounter++

		diceQuery.Seek(diceEnt)
		diceComp := dice.At(diceQuery.Cursor())
		fmt.Printf("Turn %d | Dice Result: %d\n", turnCounter, diceComp.Value)

		vPlayers.All()
		for vPlayers.Next() {
			players := player.Slice(playerCursor)
			for i, entityID := range playerCursor.IDs {
				bet := players[i].Bet
				fmt.Printf("   Player %d bet: %d\n", entityID, bet)
				if bet == diceComp.Value {
					gameFinished = true
					goke.CmdBufAddComp(cb, entityID, winnerID, Winner{})
				}
			}
		}
	})

	// System D: reactive — runs only after Winner has been applied
	displayWinnerSys := ecs.RegSysFn(func(cb *goke.CmdBuf, d time.Duration) {
		vWinners.All()
		for vWinners.Next() {
			for _, e := range vWinners.Cursor().IDs {
				fmt.Printf("VICTORY! Entity %d is marked as a Winner!\n", e)
			}
		}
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

* Browse [examples/](https://github.com/kjkrol/goke/tree/main/examples) for `simple-demo` (minimal movement system), `mini-demo`, and `ebiten-demo` (a real-time collision simulation rendered with Ebitengine).
* Read the package-level docs (`go doc github.com/kjkrol/goke/v2` or [pkg.go.dev](https://pkg.go.dev/github.com/kjkrol/goke/v2)) for the full API surface, including `WithEntityCap`/`WithEntityFreeCap` tuning options and `ecs.Reset()`.
* See the [README](https://github.com/kjkrol/goke#readme) for benchmark numbers, the internal package architecture, and current limitations (e.g. the 128-component-type default cap).
