# MainController

**Path:** `Assets/Scripts/Mono/MainController.cs`  
**Scene:** MainGame  
**Type:** Singleton MonoBehaviour

---

## Overview

MainController is the central orchestrator for the game. It handles:

- Level setup (Robot, Dog, Recursion)
- Code parsing and execution
- Win/loss validation
- UI binding (code input, instructions, hints, camera controls)
- Score and stage display

---

## Key Fields

| Field | Type | Purpose |
|-------|------|---------|
| `robotLevelConfig` | LevelConfig | Robot level instructions, hints, positions |
| `dogLevelConfig` | DogLevelConfig | Dog level config |
| `recursionLevelConfig` | RecursionLevelConfig | Recursion level config |
| `robotPrefab`, `corgiPrefab`, etc. | GameObject | Prefabs for instantiation |
| `goalPrefab`, `planePrefab` | GameObject | Robot level environment |
| `actionDelay` | float | Seconds between actions (0–3) |
| `robotActionDuration` | float | Robot animation duration |

---

## Scoping

| Member | Purpose |
|--------|---------|
| `classMemberScope` | Class fields (Robot r, int numBranches, etc.) |
| `variableScopeStack` | Local variables in nested blocks |
| `currentMethodScope` | Formal parameters (checked first for `b.branch()`) |
| `instanceStack` | Current `this` for instance method calls |
| `lastRecursionInstance` | Instance that ran method for stage 3 `numBranches` check |

---

## Execution Flow

1. **OnCompileButtonClicked** → Parse code → Validate (method count) → Enqueue main actions
2. **ExecuteActions** coroutine → Dequeue RPAction, call `Execute()`, yield
3. **CheckForCollisions** (Robot) → Per-frame floor/goal check
4. **CheckWinCondition** (Dog, Recursion) → Post-execution validation

---

## Win/Loss

- **Robot**: `GetItem()` on goal collision; `Fail()` if robot off floor
- **Dog**: `CheckWinCondition()` validates objects + methods per stage
- **Recursion**: `CheckWinCondition()` validates Branch, branch(), methods, numBranches ≥ 5

---

## UI Elements (Query by Name)

- `CodeInput`, `CompileButton`, `InstructionsText`, `CurrentActionText`, `HintText`
- `ScoreText`, `StageText`
- `ExitButton`, `ToggleUI`, `BackToLevelsButton`, `ShowSolutionButton`
- Camera: `CamUp`, `CamDown`, `CamForward`, etc.
