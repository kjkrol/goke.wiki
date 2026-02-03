# Getting Started with GOKe
GOKe is a high-performance Entity Component System for Go. This guide will walk you through the core concepts, from installation to running your first simulation.

## 1. Installation
To start using GOKe in your project, initialize your Go module and add the library as a dependency:
```bash
go mod init your-project-name
go get github.com/kjkrol/goke
```
> Note: GOKe requires Go 1.23+ to take advantage of native range iterators.

## 2. Core Workflow
The typical GOKe workflow follows these steps:
### Step 1: Initialize the Engine
The engine is the heart of GOKe. It manages entities, components, and the execution of systems.
```go
engine := ecs.NewEngine()
```
### Step 2: Entities & Components
An Entity is just a unique ID. Components are plain Go structs that hold data.

- **Create Entity:** `goke.EntityCreate(engine)`
- **Attach Data:** Use `goke.EntityUpsertComponent[T](engine, data)` to attach data to an entity.
```go
// Define components
type Position struct{ X, Y float32 }
type Velocity struct{ X, Y float32 }

// Create entity and add components
player := engine.CreateEntity()
goke.EntityUpsertComponent(engine, entity, Pos{X: 0, Y: 0})
goke.EntityUpsertComponent(engine, entity, Vel{X: 1, Y: 1})
```
### Step 3: Views & System Registration
**Views** allow systems to filter and iterate only over entities that have a specific set of components.

- **Views** are type-safe (e.g., `NewView2[Pos, Vel]`).
- **Systems** are registered as functions or structs.
```go
// Define a view for entities with both Position and Velocity
view := goke.NewView2[Position, Velocity](engine)

// Register a system
moveSys := goke.SystemFuncRegister(engine, func(cb *goke.Commands, d time.Duration) {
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
`goke.CommandsCreateEntit(cb, e)` | Creates a new entity. The ID is reserved immediately, but it is fully indexed only after Sync().
`goke.CommandsRemoveEntity(cb, e)` | Schedules the total removal of an entity and all its attached components.
`goke.CommandsAddComponent(cb, e, info, val)` | Schedules adding a new component to an existing entity.
`goke.CommandsRemoveComponent(cb, e, info)` | Schedules the removal of a specific component type from an entity.

### Step 5: Define the Execution Plan
The **Execution Plan** tells GOKe in what order to run systems and when to synchronize changes.

- `ctx.Run()`: Runs systems sequentially.
- `ctx.RunParallel()`: Groups systems that don't share component access for multi-core execution.
- `ctx.Sync()`: Applies all structural changes (creation/deletion/component changes) buffered in the Command Queue.
```go
engine.SetExecutionPlan(func(ctx ecs.ExecutionContext, d time.Duration) {
    ctx.RunParallel(d, rollSys, betSys) // Runs independently
    ctx.Sync()                          // Wait and apply changes
    ctx.Run(judgeSys, d)               // Run logic after sync
})
```
### Step 6: The Game Loop
Advance the engine state by calling `Tick()` in your main loop.
```go
for {
    engine.Tick(16 * time.Millisecond)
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

func main() {
	// 1. Initialize the engine
	engine := goke.NewEngine()

	// Register component types (optimal for performance)
	winnerType := goke.ComponentRegister[Winner](engine)

	// 2. Setup Entities & Components
	diceEnt := goke.EntityCreate(engine)
	goke.EntityUpsertComponent(engine, diceEnt, Dice{Value: 0})

	// Setup player entities
	p1 := goke.EntityCreate(engine)
	goke.EntityUpsertComponent(engine, p1, Player{Bet: 0})

	p2 := goke.EntityCreate(engine)
	goke.EntityUpsertComponent(engine, p2, Player{Bet: 0})

	// 3. Define Views (for system filtering)
	vDice := goke.NewView1[Dice](engine)
	vPlayers := goke.NewView1[Player](engine)
	vWinners := goke.NewView1[Winner](engine)

	// 4. Register Systems

	// System A: Roll the dice
	rollSys := goke.SystemFuncRegister(engine, func(cb *goke.Commands, d time.Duration) {
		for res := range vDice.Values() {
			res.V1.Value = rand.Intn(6) + 1
		}
	})

	// System B: Players place their bets
	betSys := goke.SystemFuncRegister(engine, func(cb *goke.Commands, d time.Duration) {
		for res := range vPlayers.Values() {
			res.V1.Bet = rand.Intn(6) + 1
		}
	})

	// System C: Judge the results
	judgeSys := goke.SystemFuncRegister(engine, func(cb *goke.Commands, d time.Duration) {
		if gameFinished {
			return
		}
		turnCounter++

		dice, _ := goke.EntityGetComponent[Dice](engine, diceEnt)
		fmt.Printf("🎲 Turn %d | Dice Result: %d\n", turnCounter, dice.Value)

		for res := range vPlayers.All() {
			fmt.Printf("   Player %d bet: %d\n", res.Entity, res.V1.Bet)
			if res.V1.Bet == dice.Value {
				gameFinished = true
				// Defer the assignment of the Winner tag to the next Sync point
				goke.CommandsAddComponent(cb, res.Entity, winnerType, Winner{})
			}
		}
	})

	// System D: Display winners (Reactive System)
	displayWinnerSys := goke.SystemFuncRegister(engine, func(cb *goke.Commands, d time.Duration) {
		for res := range vWinners.All() {
			fmt.Printf("🏆 VICTORY! Entity %d is marked as a Winner!\n", res.Entity)
		}
	})

	// 5. Define Execution Plan
	engine.SetExecutionPlan(func(ctx goke.ExecutionContext, d time.Duration) {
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
		engine.Tick(16 * time.Millisecond)
		time.Sleep(200 * time.Millisecond)
	}

	fmt.Println("Simulation ended.")
}

```