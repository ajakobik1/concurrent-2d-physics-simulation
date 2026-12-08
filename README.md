# Concurrent 2D Physics Simulation

A multi-threaded, real-time 2D physics simulation built in **C# (.NET / WPF)** using a strictly decoupled layered **MVVM** architecture. Developed as part of a Concurrent Programming course, the project focuses on safe shared-state synchronization, concurrent entity updates, real-time diagnostic monitoring, and unit-testable separation of concerns.

> **Note:** The main interactive application resides in `ReactiveInteractiveUserInterface/`. The remaining projects in `ConcurrentProgramming.sln` (`Fundamentals`, `CommonDataConsistency`, `Communication`, `Synchronization`, `RealTimeProgramming`) are supporting course modules demonstrating core concurrency primitives and patterns.

---

## Key Features

* **Multi-Threaded Entity Simulation:** Independent concurrent updates of simulated balls with thread-safe access to shared simulation state (`DataImplementation`, `Ball`).
* **2D Vector Physics & Collisions:** Vector-based movement and collision handling (`Vector`, `Position`, `BusinessBall`) decoupled from the UI rendering layer.
* **Real-Time Diagnostics:** Dedicated diagnostic data collection (`DiagnosticDataCollector`) paired with a live WPF monitoring window (`DiagnosticDataWindow`, `DiagnosticDataViewModel`).
* **Layered Architecture with Abstract APIs:** Strict dependency boundaries between `Data`, `BusinessLogic`, `PresentationModel`, `PresentationViewModel`, and `GraphicalUserInterface` via abstract API contracts (`DataAbstractAPI`, `BusinessLogicAbstractAPI`, `ModelAbstractApi`).
* **Unit Test Coverage:** Automated **MSTest** unit test suites covering every architectural layer (`DataTest`, `BusinessLogicTest`, `PresentationModelTest`, `PresentationViewModelTest`) as well as concurrency primitives.

---

## Architecture Overview

The interactive application (`ReactiveInteractiveUserInterface`) follows a unidirectional layered architecture:

```text
GraphicalUserInterface (WPF Views: MainWindow, DiagnosticDataWindow)
        │  Data Binding & Commands
        ▼
PresentationViewModel (MainWindowViewModel, DiagnosticDataViewModel, RelayCommand)
        │  ModelAbstractApi
        ▼
PresentationModel (PresentationModel, ModelBall)
        │  BusinessLogicAbstractAPI
        ▼
BusinessLogic (BusinessLogicImplementation, BusinessBall, Position)
        │  DataAbstractAPI
        ▼
Data (DataImplementation, Ball, Vector, DiagnosticDataCollector)
```

### Solution Structure

* **`ReactiveInteractiveUserInterface/`** — Main multi-threaded WPF application and layer-by-layer unit tests:
  * `Data/` & `DataTest/` — Simulation state, concurrent ball movement, `Vector` math, and `DiagnosticDataCollector`.
  * `BusinessLogic/` & `BusinessLogicTest/` — Domain logic, collision handling, and boundary management.
  * `PresentationModel/` & `PresentationModelTest/` — Reactive bridge adapting business entities for the presentation layer.
  * `PresentationViewModel/` & `PresentationViewModelTest/` — MVVM view models (`MainWindowViewModel`, `DiagnosticDataViewModel`) and command bindings.
  * `GraphicalUserInterface/` — WPF desktop UI (`MainWindow.xaml`, `DiagnosticDataWindow.xaml`).
* **Supporting Concurrency Modules:**
  * `Fundamentals/` & `FundamentalsTest/` — Thread creation, asynchronous execution, Hoare monitor (`HoareMonitor`), and object pooling (`EnvelopePool`).
  * `CommonDataConsistency/` & `CommonDataConsistencyUnitTest/` — Critical section and locking abstractions.
  * `Communication/` & `CommunicationTest/` — Event exchange, ports, and queue-based communication.
  * `Synchronization/` & `SynchronizationTest/` — Condition variables, wait handles, and synchronization managers.

---

## Tech Stack

* **Language:** C#
* **Framework & UI:** .NET (Windows), WPF, MVVM
* **Testing:** MSTest
* **IDE & Build:** Visual Studio 2022 / `dotnet` CLI

---

## Getting Started

### Prerequisites

* Windows OS (required for WPF)
* [.NET SDK](https://dotnet.microsoft.com/download) (compatible with the target framework in the `.csproj` files) or **Visual Studio 2022** with the *.NET desktop development* workload

### Build & Run

1. Clone the repository:
   ```bash
   git clone https://github.com/ajakobik1/concurrent-2d-physics-simulation.git
   cd concurrent-2d-physics-simulation
   ```

2. Build the solution:
   ```bash
   dotnet build ConcurrentProgramming.sln
   ```

3. Run all unit tests:
   ```bash
   dotnet test ConcurrentProgramming.sln
   ```

4. Launch the WPF application:
   ```bash
   dotnet run --project ReactiveInteractiveUserInterface/GraphicalUserInterface/PresentationView.csproj
   ```
   *(Alternatively, open `ConcurrentProgramming.sln` in Visual Studio 2022, set `PresentationView` as the startup project, and press `F5`.)*

---

## Authors & Context

Co-developed at **Lodz University of Technology** (Applied Computer Science — Game & Computer Simulation Technologies) for the **Concurrent Programming** course.
