# Scripts Reference

Reference for C# scripts in the CodeGame project, organized by folder.

---

## Mono (MonoBehaviour)

Scripts attached to GameObjects in Unity scenes.

| Script | Scene | Purpose |
|--------|-------|---------|
| **GameManager** | Persists (DontDestroyOnLoad) | Singleton: Score, CollectedItems, CurrentLevelType, ResetLevelState |
| **MainController** | MainGame | Level setup, code execution, win/loss, UI, camera |
| **StartMenuManager** | StartMenu | Start Game, Exit, score display |
| **LevelSelectManager** | LevelSelect | Level buttons, Back, score display |
| **RobotScript** | MainGame (spawned) | Robot movement: walk(), turnLeft(), turnRight() |
| **CorgoScript** | MainGame (spawned) | Dog care: feed(), giveWater(), provideShelter() |
| **Branch** | MainGame (spawned) | Tree growth: CreateChildBranches(), InitializeAsLeaf() |
| **GoalScript** | MainGame (spawned) | Goal marker for Robot level |
| **CameraController** | MainGame | Free-roam camera controls (UI bound) |

---

## NonMono (RPAction & Runtime)

| Script | Purpose |
|--------|---------|
| **RPAction** | Base class for all actions; `Execute()` returns `IEnumerator` |
| **JavaActionVisitor** | ANTLR visitor; produces `Queue<RPAction>` and `DefineMethodAction` map |
| **CallMethodAction** | Invokes Robot/Corgo/Branch/Food/Water/Shelter methods |
| **DefineMethodAction** | Stores method body; invoked when `methodCall` targets it |
| **AssignVariableAction** | Assigns to variable/field |
| **CreateVariableAction** | Declares and optionally initializes variable |
| **IfAction** | Conditional branching |
| **ReturnAction** | Method return |
| **IncDecAction** | `++` / `--` |
| **RPBranch** | Runtime representation of Branch; `BranchOut()`, `GrowLeaves()` |
| **RPRobot** | Runtime representation of Robot |
| **RPClassInstance** | Instance with InstanceFields (e.g., `numBranches`) |
| **RPObject** | Base for RPInteger, RPVariable, etc. |
| **Expressions/** | RPExpression, RPBinaryOp, RPVariable, RPMethodCallExpression, etc. |

---

## Config (ScriptableObjects)

| Script | Purpose |
|--------|---------|
| **LevelConfig** | Robot level: instructions, hints, itemPositions, grid, camera |
| **DogLevelConfig** | Dog level: 6 stages, spawn positions, instructions, hints |
| **RecursionLevelConfig** | Recursion level: 3 stages, instructions, hints, camera |

---

## Parser (ANTLR-generated)

| File | Purpose |
|------|---------|
| **JavaSubsetLexer.cs** | Tokenizes input |
| **JavaSubsetParser.cs** | Parses tokens into parse tree |
| **JavaSubsetBaseVisitor.cs** | Base visitor; extended by JavaActionVisitor |

**Source:** `Assets/Grammar/JavaSubset.g4` — Regenerate with ANTLR4 if grammar changes.

---

## Editor

| Script | Purpose |
|--------|---------|
| **RobotLevelConfigCreator** | Menu: Create > Robot Level Config |
| **DogLevelConfigCreator** | Menu: Create > Dog Level Config |
| **RecursionLevelConfigCreator** | Menu: Create > Recursion Level Config |

---

## See Also

- [Architecture](../architecture/README.md) — Component relationships
- [Levels](../levels/README.md) — Level-specific logic and validation
