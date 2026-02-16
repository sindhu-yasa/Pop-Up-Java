# Data Flow

This document describes how data flows through the CodeGame system from user input to game state updates.

---

## 1. Code Input → Parse

1. User types Java code in `CodeInput` (TextField).
2. On **Run Code** click, `MainController.OnCompileButtonClicked()` is invoked.
3. `JavaSubsetLexer` + `JavaSubsetParser` parse the input.
4. `JavaActionVisitor` visits the parse tree and produces:
   - `Queue<RPAction>` (main action queue)
   - `Dictionary<string, DefineMethodAction>` (user-defined methods)
   - `ClassMemberScope` (field declarations)

---

## 2. Validation (Pre-Execution)

Before execution, MainController validates:

- **Robot level**: `minUserDefinedMethodsPerStage[stage]` — e.g., stage 3 requires ≥ 2 methods.
- **Dog level**: Stage 5 requires ≥ 1 method; stage 6 requires ≥ 2 methods.
- **Recursion level**: Stage 2 requires ≥ 1 method.

If validation fails, an error message is shown and execution does not start.

---

## 3. Execution

1. `main()` actions are enqueued from `JavaActionVisitor.GetActions()`.
2. `ExecuteActions()` coroutine dequeues and runs each `RPAction.Execute()`.
3. **CallMethodAction**: Resolves target (variable/field), invokes game logic:
   - Robot: `walk()`, `turnLeft()`, `turnRight()` → `RobotScript`
   - Corgo: `feed()`, `giveWater()`, `provideShelter()` → `CorgoScript`
   - Branch: `branch()`, `growLeaves()` → `Branch.cs` / `RPBranch`
4. **DefineMethodAction**: Stored; invoked when `methodCall` targets it (e.g., `m.grow(b)`).
5. **AssignVariableAction**, **CreateVariableAction**: Update scopes.
6. **IfAction**: Evaluates condition, enqueues then-branch or else-branch actions.

---

## 4. Win/Loss Checks

### Robot Level

- **Per-frame**: `CheckForCollisions()` — Robot vs floor (fail if off), vs goal (getItem).
- **getItem()**: `CollectedItems++`, `Score++`, move goal to next position. If `items >= itemsToWin` → `WinStage()`.

### Dog Level

- **Post-execution**: `CheckWinCondition()` — Validates objects created and methods called per stage.
- Stage 0: Corgo created. Stage 1: + Food. Stage 2: + feed called. Stage 3: + Water, Shelter, all care methods. Stage 4: + ≥1 method. Stage 5: + field + ≥2 methods.
- On final stage pass → `CollectedItems++`, `Score++`, `WinStage()`.

### Recursion Level

- **Post-execution**: `CheckWinCondition()` — Stage 0: Branch + branch(). Stage 1: + ≥1 method. Stage 2: `numBranches >= 5` (instance field) + `growLeaves()` called.
- On final stage pass → `CollectedItems++`, `Score++`, `WinStage()`.

---

## 5. State Updates

| Event | GameManager | MainController |
|-------|-------------|-----------------|
| Enter level | `ResetLevelState()` → CollectedItems = 0 | Setup environment, load config |
| Pass stage | `CollectedItems++`, `Score++` | Update instructions, hints, goal position |
| Win level | — | `WinStage()` → Load LevelSelect |
| Fail (Robot) | — | `Fail()` → Reset, show message |

---

## 6. Score Persistence

- `GameManager` uses `DontDestroyOnLoad` — persists across scenes.
- `Score` = total stages completed (never reset during session).
- `CollectedItems` = current level progress (reset on `ResetLevelState()` when entering a level).
