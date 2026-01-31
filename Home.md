Welcome to the goke wiki!
# Welcome to the GOKe Wiki

**GOKe** (Golang kjkrol ECS) is a professional-grade, ultra-lightweight **Entity Component System** designed for high-performance simulations, games, and real-time data pipelines in Go.

## Why GOKe?
Unlike traditional ECS frameworks, GOKe is built with **Mechanical Sympathy** in mind, leveraging modern Go 1.23+ features to achieve near-metal performance.

### Key Technical Pillars for Developers:
* **Archetype-Based Storage (SoA):** Entities are grouped by component composition, ensuring L1/L2 cache-friendly memory layouts.
* **Zero-Overhead Iteration:** Uses Go 1.23+ `iter.Seq` for native `for range` loops, allowing the compiler to perform aggressive inlining.
* **Type-Safe Generics:** Full support for `NewView1` through `NewView8`, eliminating reflection and type assertions in your hot loops.
* **Deterministic Parallelism:** Built-in support for `RunParallel` with explicit `Sync()` points to maintain state consistency without race conditions.

## 🚀 Strategic Use Cases

GOKe is not just a library; it's a high-performance data orchestrator. It excels in:

### 🎮 Game Development (Ebitengine Integration)
GOKe is the perfect companion for **[Ebitengine](https://ebitengine.org/)** (Ebiten). While Ebitengine handles professional 2D rendering and input, GOKe manages your game's world state, logic, and massive amounts of entities (bullets, particles, enemies) without breaking a sweat. 
* **Seamless Loop:** Integrate `engine.Tick()` directly into your Ebitengine `Update()` function for a clean, decoupled architecture.

### 🧬 High-Mass Simulations
Managing millions of "agents" (crowd simulations, particle physics, or epidemiological models). GOKe’s **Linear SoA (Structure of Arrays)** layout ensures data is packed tightly in memory, minimizing cache misses.

### ⚡ Latency-Critical Systems
In fields like **FinTech** or **Real-time Telemetry**, unpredictable GC pauses are unacceptable. GOKe achieves **zero allocations in the hot path**, providing deterministic performance for processing data streams without latency spikes.

### 🤖 Digital Twins & IoT
High-speed filtering and updating of complex state objects (e.g., thousands of sensors in a power grid) using constant-time archetype masks.

## Documentation Index
* [Getting Started](https://github.com/kjkrol/goke/wiki/Getting-Started-with-GOKe)
* [Core Concepts: Archetypes & Views](Link-do-strony)
* [Systems & Execution Planning](Link-do-strony)
* [Benchmark Results](Link-do-strony)

---
*Keywords: Go ECS, Golang Entity Component System, Go 1.23 Iterators, Data Oriented Design Go, GOKe Engine, High Performance Game Dev Go.*