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

- **Create Entity:** `engine.CreateEntity()`
- **Attach Data:** Use `ecs.SetComponent` to attach data to an entity.
```go
// Define components
type Position struct{ X, Y float32 }
type Velocity struct{ X, Y float32 }

// Create entity and add components
player := engine.CreateEntity()
ecs.SetComponent(engine, player, Position{X: 0, Y: 0})
ecs.SetComponent(engine, player, Velocity{X: 1, Y: 1})
```
### Step 3: Views & System Registration
**Views** allow systems to filter and iterate only over entities that have a specific set of components.

- **Views** are type-safe (e.g., `NewView2[Pos, Vel]`).
- **Systems** are registered as functions or structs.
```go
// Define a view for entities with both Position and Velocity
view := ecs.NewView2[Position, Velocity](engine)

// Register a system
moveSys := engine.RegisterSystemFunc(func(cb *ecs.Commands, d time.Duration) {
    for res := range view.Values() {
        pos, vel := res.V1, res.V2
        pos.X += vel.X
        pos.Y += vel.Y
    }
})
```
### Step 4: Define the Execution Plan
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
### Step 5: The Game Loop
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
    "github.com/kjkrol/goke/ecs"
)

type Dice struct{ Value int }
type Player struct{ Bet int }
type GameState struct {
    Turn     int
    Finished bool
}

func main() {
    engine := ecs.NewEngine()

    // Setup entities
    diceEnt := engine.CreateEntity()
    ecs.SetComponent(engine, diceEnt, Dice{Value: 0})

    p1 := engine.CreateEntity()
    ecs.SetComponent(engine, p1, Player{Bet: 0})

    stateEnt := engine.CreateEntity()
    ecs.SetComponent(engine, stateEnt, GameState{Turn: 0, Finished: false})

    // Views
    vDice := ecs.NewView1[Dice](engine)
    vPlayers := ecs.NewView1[Player](engine)

    // System: Roll
    rollSys := engine.RegisterSystemFunc(func(cb *ecs.Commands, d time.Duration) {
        for res := range vDice.Values() {
            res.V1.Value = rand.Intn(6) + 1
        }
    })

    // Execution Plan
    engine.SetExecutionPlan(func(ctx ecs.ExecutionContext, d time.Duration) {
        ctx.RunParallel(d, rollSys) // Parallel-ready
        ctx.Sync()
    })

    // Game Loop
    for i := 0; i < 5; i++ {
        engine.Tick(16 * time.Millisecond)
        d, _ := ecs.GetComponent[Dice](engine, diceEnt)
        fmt.Printf("Roll %d: %d\n", i+1, d.Value)
    }
}
```