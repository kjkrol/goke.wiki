# Getting Started with GOKe
GOKe is a high-performance Entity Component System for Go. This guide will walk you through the core concepts, from installation to running your first simulation.

## 1. Installation
To start using GOKe in your project, initialize your Go module and add the library as a dependency:
```bash
go mod init your-project-name
go get github.com/kjkrol/goke
```
> Note: GOKe requires Go 1.23+ to take advantage of native range iterators.

### Step 2: Entities & Components

An **Entity** is just a unique ID. **Components** are plain Go structs that hold data. To achieve maximum performance, the ECS stores these components in contiguous memory.

* **Register Components:** Use `goke.RegisterComponent[T](ecs)`. This returns a `ComponentDesc` — a descriptor and unique type ID — which **must be cached and reused** to bypass reflection and unlock the fast-path for direct memory access.
* **Create Entity:** `goke.CreateEntity(ecs)` allocates a new ID within the `Space2D[uint32]` plane.
* **Attach Data:** Use `goke.EnsureComponent[T](ecs, entity, typeID)`. This returns a pointer to the component in memory, allowing for **zero-copy in-place updates**.

```go
// 1. Define components
type Position struct{ X, Y float32 }
type Velocity struct{ X, Y float32 }

// 2. Register types and CACHE the ComponentDesc handles
posDesc := goke.RegisterComponent[Position](ecs)
velDesc := goke.RegisterComponent[Velocity](ecs)

// 3. Create entity
entity := goke.CreateEntity(ecs)

// 4. Attach data using the reused descriptors
// Dereference the returned pointer for direct memory assignment
*goke.EnsureComponent[Position](ecs, entity, posDesc) = Position{X: 100, Y: 100}
*goke.EnsureComponent[Velocity](ecs, entity, velDesc) = Velocity{X: 5, Y: 0}
```
### Step 3: Views & System Registration
**Views** allow systems to filter and iterate only over entities that have a specific set of components.

- **Views** are type-safe (e.g., `NewView2[Pos, Vel]`).
- **Systems** are registered as functions or structs.
```go
// Define a view for entities with both Position and Velocity
view := goke.NewView2[Position, Velocity](engine)

// Register a system
moveSys := goke.RegisterSystemFunc(ecs, func(schedule *goke.Schedule, d time.Duration) {
    for res := range view.Values() {
        pos, vel := res.V1, res.V2
        pos.X += vel.X
        pos.Y += vel.Y
    }
})
```
### Step 6: Structural Changes with Command Buffers
Inside systems, you must not modify the world state (adding/removing components or entities) directly through the engine. Instead, use the cb `*goke.Commands` object. All operations on `cb` are buffered and applied only when `ctx.Sync()` is called in the Execution Plan.
Function | Description
-- | --
`goke.ScheduleCreateEntity(schedule, e)` | Creates a new entity. The ID is reserved immediately, but it is fully indexed only after Sync().
`goke.ScheduleRemoveEntity(schedule, e)` | Schedules the total removal of an entity and all its attached components.
`goke.ScheduleAddComponent(schedule, e, compDesc, val)` | Schedules adding a new component to an existing entity.
`goke.ScheduleRemoveComponent(schedule, e, compDesc)` | Schedules the removal of a specific component type from an entity.

### Step 5: Define the Execution Plan
The **Execution Plan** tells GOKe in what order to run systems and when to synchronize changes.

- `ctx.Run()`: Runs systems sequentially.
- `ctx.RunParallel()`: Groups systems that don't share component access for multi-core execution.
- `ctx.Sync()`: Applies all structural changes (creation/deletion/component changes) buffered in the Command Queue.
```go
goke.Plan(ecs, func(ctx ecs.ExecutionContext, d time.Duration) {
    ctx.RunParallel(d, rollSys, betSys) // Runs independently
    ctx.Sync()                          // Wait and apply changes
    ctx.Run(judgeSys, d)               // Run logic after sync
})
```
### Step 6: The Game Loop
Advance the engine state by calling `Tick()` in your main loop.
```go
for {
    goke.Tick(ecs, time.Second/120)
}
```

## 3. Full Example: Dice Game Simulation
This complete example demonstrates a parallel-ready dice game where players place bets and a judge system determines the winner.
```go
package main

import (
	"fmt"
	"math/rand"
	"time"

	"github.com/kjkrol/goke"
)

// --- Components ---

type Dice struct{ Value int }
type Player struct{ Bet int }

// Winner is a tag component (empty struct) used to mark winning entities.
type Winner struct{}

// Global application state
var gameFinished = false
var turnCounter = 0

var winnerDesc, diceDesc, playerDesc goke.ComponentDesc

func main() {
	// 1. Initialize the ecs
	ecs := goke.New()

	// Register component types
	winnerDesc = goke.RegisterComponent[Winner](ecs)
	diceDesc = goke.RegisterComponent[Dice](ecs)
	playerDesc = goke.RegisterComponent[Player](ecs)

	// 2. Setup Entities & Components
	diceEnt := goke.CreateEntity(ecs)
	*goke.EnsureComponent[Dice](ecs, diceEnt, diceDesc) = Dice{Value: 0}

	// Setup player entities
	p1 := goke.CreateEntity(ecs)
	*goke.EnsureComponent[Player](ecs, p1, playerDesc) = Player{Bet: 0}

	p2 := goke.CreateEntity(ecs)
	*goke.EnsureComponent[Player](ecs, p2, playerDesc) = Player{Bet: 0}

	// 3. Define Views (for system filtering)
	vDice := goke.NewView1[Dice](ecs)
	vPlayers := goke.NewView1[Player](ecs)
	vWinners := goke.NewView1[Winner](ecs)

	// 4. Register Systems

	// System A: Roll the dice
	rollSys := goke.RegisterSystemFunc(ecs, func(cb *goke.Schedule, d time.Duration) {
		for res := range vDice.Values() {
			res.V1.Value = rand.Intn(6) + 1
		}
	})

	// System B: Players place their bets
	betSys := goke.RegisterSystemFunc(ecs, func(cb *goke.Schedule, d time.Duration) {
		for res := range vPlayers.Values() {
			res.V1.Bet = rand.Intn(6) + 1
		}
	})

	// System C: Judge the results
	judgeSys := goke.RegisterSystemFunc(ecs, func(schedule *goke.Schedule, d time.Duration) {
		if gameFinished {
			return
		}
		turnCounter++

		dice, _ := goke.GetComponent[Dice](ecs, diceEnt, diceDesc)
		fmt.Printf("🎲 Turn %d | Dice Result: %d\n", turnCounter, dice.Value)

		for res := range vPlayers.All() {
			fmt.Printf("   Player %d bet: %d\n", res.Entity, res.V1.Bet)
			if res.V1.Bet == dice.Value {
				gameFinished = true
				// Defer the assignment of the Winner tag to the next Sync point
				goke.ScheduleAddComponent(schedule, res.Entity, winnerDesc, Winner{})
			}
		}
	})

	// System D: Display winners (Reactive System)
	displayWinnerSys := goke.RegisterSystemFunc(ecs, func(cb *goke.Schedule, d time.Duration) {
		for res := range vWinners.All() {
			fmt.Printf("🏆 VICTORY! Entity %d is marked as a Winner!\n", res.Entity)
		}
	})

	// 5. Define Execution Plan
	goke.Plan(ecs, func(ctx goke.ExecutionContext, d time.Duration) {
		// Run data updates in parallel
		ctx.RunParallel(d, rollSys, betSys)
		ctx.Sync()
		// Run judgment logic
		ctx.Run(judgeSys, d)
		// Crucial: Sync applies the Winner tag from judgeSys
		ctx.Sync()
		// Now the display system will see the entities in vWinners
		ctx.Run(displayWinnerSys, d)
	})

	// 6. Simulation Loop
	fmt.Println("Starting GOKe Dice Game Simulation...")
	for !gameFinished {
		goke.Tick(ecs, 16*time.Millisecond)
		time.Sleep(200 * time.Millisecond)
	}

	fmt.Println("Simulation ended.")
}
```