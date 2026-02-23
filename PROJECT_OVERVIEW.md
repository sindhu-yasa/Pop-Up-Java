# CodeGame — Project Overview for New Team Members

Welcome to **CodeGame**! This document gives you a detailed overview of the project so you can get oriented quickly.

---

## What Is CodeGame?

CodeGame is an **educational game** built in Unity that teaches introductory programming using a **Java-like language subset**. Players write code in a text editor, click "Run Code," and watch their program execute in a 3D environment. The game guides users through three levels:

1. **Robot Level** — Create a robot and navigate it to goals using `walk()`, `turnLeft()`, `turnRight()`
2. **Dog Level** — Create objects (Corgo, Food, Water, Shelter) and call methods like `feed()`, `giveWater()`, `provideShelter()`
3. **Recursion Level** — Use recursion to grow a tree with `branch()` and `growLeaves()`

Each level has **progressive stages** that introduce concepts like variables, methods, fields, and recursion.

---

## Tech Stack

| Component | Technology |
|-----------|------------|
| **Engine** | Unity (2021.3 LTS or compatible) |
| **Language** | C# |
| **Parser** | ANTLR 4 (JavaSubset.g4) |
| **UI** | Unity UI Toolkit (UXML, USS) |
| **Rendering** | URP (Universal Render Pipeline) |
| **AR** | Not included by default; AR Foundation can be added (see [Marker Anchoring](setup/marker-anchoring-ar.md)) |

---

## How It Works (High Level)

```
┌─────────────────────────────────────────────────────────────────┐
│  User types Java-like code  →  Clicks "Run Code"                │
└─────────────────────────────┬───────────────────────────────────┘
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│  ANTLR parses code  →  JavaActionVisitor produces Queue<RPAction>│
└─────────────────────────────┬───────────────────────────────────┘
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│  MainController executes actions one by one (coroutine)          │
│  Each action: create object, call method, assign variable, etc. │
└─────────────────────────────┬───────────────────────────────────┘
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│  Win/loss checked: Robot (collision), Dog/Recursion (validation)│
│  On win: next stage or level complete → LevelSelect              │
└─────────────────────────────────────────────────────────────────┘
```

---

## Project Structure

```
CodeGame/
├── Assets/
│   ├── Config/              # Markdown docs: solutions, stage plans
│   ├── Grammar/             # JavaSubset.g4 — source of truth for parser
│   ├── Scenes/              # StartMenu, LevelSelect, MainGame
│   ├── Scripts/
│   │   ├── Config/          # LevelConfig, DogLevelConfig, RecursionLevelConfig
│   │   ├── Editor/          # Menu items for creating config assets
│   │   ├── Mono/            # MonoBehaviour scripts (MainController, GameManager, etc.)
│   │   ├── NonMono/         # RPAction classes, JavaActionVisitor, RP types
│   │   ├── Parser/          # ANTLR-generated (Lexer, Parser, BaseVisitor)
│   │   └── .../Expressions/ # RPExpression, RPBinaryOp, etc.
│   ├── Art/                 # Prefabs, models, materials
│   └── UI/                  # UXML, USS for all scenes
├── docs/                    # All documentation (you are here)
└── ANALYSIS_AND_IMPLEMENTATION_PLAN.md  # Legacy comparison, Phase 4/5 todos
```

---

## Key Components

### Core Scripts (MonoBehaviour)

| Script | Where | Purpose |
|--------|-------|---------|
| **GameManager** | StartMenu (persists) | Singleton: Score, CollectedItems, CurrentLevelType |
| **MainController** | MainGame | Level setup, code execution, win/loss, UI |
| **StartMenuManager** | StartMenu | Start Game, Exit |
| **LevelSelectManager** | LevelSelect | Level buttons, Back |
| **RobotScript** | Robot prefab | walk(), turnLeft(), turnRight() |
| **CorgoScript** | Corgo prefab | feed(), giveWater(), provideShelter() |
| **Branch** | Branch prefab | CreateChildBranches(), InitializeAsLeaf() |
| **CameraController** | MainGame camera | On-screen camera movement buttons |

### Core Scripts (NonMono)

| Script | Purpose |
|--------|---------|
| **JavaActionVisitor** | ANTLR visitor; turns parse tree into Queue<RPAction> |
| **CallMethodAction** | Executes method calls (Robot, Corgo, Branch, etc.) |
| **DefineMethodAction** | Stores user-defined methods; invoked on call |
| **AssignVariableAction** | Variable/field assignment |
| **CreateVariableAction** | Variable declaration |
| **IfAction** | if/else branching |
| **RPBranch, RPRobot, RPClassInstance** | Runtime representations of "Java" objects |

### Config (ScriptableObjects)

| Config | Purpose |
|--------|---------|
| **LevelConfig** | Robot: instructions, hints, goal positions, grid |
| **DogLevelConfig** | Dog: 6 stages, spawn positions, instructions |
| **RecursionLevelConfig** | Recursion: 3 stages, instructions, hints |

---

## Key Concepts

| Term | Meaning |
|------|---------|
| **Score** | Total stages completed across all levels. Persists across scenes. |
| **CollectedItems** | Stages passed in the *current* level. Resets when entering a level. |
| **Stage** | One step within a level (e.g. Robot has 3 stages, Dog has 6). |
| **RPAction** | An executable unit (create variable, call method, etc.). |
| **Scope** | Where variables are looked up: parameters → locals → class fields. |

---

## Scene Flow

```
StartMenu  →  LevelSelect  →  MainGame (Robot / Dog / Recursion)
                  ↑________________________|
```

- **StartMenu**: First scene. Creates GameManager. Must run first.
- **LevelSelect**: Choose Robot, Dog, or Recursion. Sets `GameManager.CurrentLevelType`.
- **MainGame**: Single scene; behavior depends on CurrentLevelType. On win, returns to LevelSelect.

---

## First-Day Checklist

1. **Open project** in Unity (2021.3 LTS or compatible).
2. **Play** from StartMenu → LevelSelect → pick a level → write code → Run Code.
3. **Complete** at least one stage in each level (Robot, Dog, Recursion).
4. **Read** [Setup Guide](setup/README.md) — assign prefabs and configs if missing.
5. **Skim** [Architecture](architecture/README.md) and [Scripts Reference](scripts/README.md).
6. **Bookmark** [docs/README.md](README.md) — full documentation index.

---

## Common Tasks

| Task | Where to Look |
|------|---------------|
| Change instructions or hints | LevelConfig assets, or MainController.GetSolutionForCurrentStage |
| Add a new stage | LevelConfig (instructions/hints arrays), MainController CheckWinCondition |
| Add a new level type | [Advanced: Adding a New Level](advanced/README.md) |
| Change grammar (add `while`, etc.) | [Grammar](grammar/README.md), regenerate with JAR |
| Fix parse errors | [Development: Debugging](development/README.md), [Grammar](grammar/README.md) |
| Build .exe | [Building](setup/building.md) |
| Add AR (marker anchoring) | [Marker Anchoring](setup/marker-anchoring-ar.md) |

---

## Where to Find Things

| Need | Location |
|------|----------|
| Level solutions | [Content: Level Solutions](content/README.md), `Assets/Config/ROBOT_LEVEL_SOLUTIONS.md` |
| Prefabs for MainController | [Assets and Prefabs](setup/assets-and-prefabs.md) |
| Java subset limitations | [Content: Known Limitations](content/README.md#known-limitations-java-subset) |
| Camera controls | [Content: Camera Controls](content/README.md#camera-controls) |
| Testing & debugging | [Development](development/README.md) |
| Dependencies (ANTLR, Unity packages) | [Dependencies](dependencies/README.md) |
| PopUpJava comparison | [Migration](migration/README.md) |

---

## Troubleshooting Quick Reference

| Problem | Check |
|---------|-------|
| GameManager null | Start from StartMenu first |
| Parse error on valid-looking code | [Known Limitations](content/README.md#known-limitations-java-subset); missing `;` |
| Robot doesn't reach goal | Goal position in LevelConfig; tags `floor`, `goal` |
| Win not triggering | CheckWinCondition logic; stage index; CollectedItems |
| UI not showing | UIDocument, UXML assignment; scene has UIDocument |
| Build fails | Console errors; scenes in Build Settings |

---

## Documentation Map

```
docs/
├── PROJECT_OVERVIEW.md     ← You are here (start here)
├── README.md              ← Documentation index
├── architecture/          ← System design, data flow
├── scripts/               ← Script reference
├── levels/                ← Robot, Dog, Recursion details
├── config/                ← Config ScriptableObject reference
├── content/               ← Solutions, camera, limitations
├── setup/                 ← Setup, prefabs, building, AR
├── development/           ← Testing, debugging, version control
├── dependencies/          ← ANTLR, Unity packages
├── grammar/               ← Grammar, parser generation
├── ui/                    ← UI structure
├── migration/             ← PopUpJava comparison
└── advanced/              ← Adding levels, extending grammar
```

---

## Next Steps

1. **Play the game** — Get a feel for each level.
2. **Read** [Architecture](architecture/README.md) and [Data Flow](architecture/data-flow.md).
3. **Trace a run** — Set a breakpoint in `MainController.OnCompileButtonClicked`, run code, step through.
4. **Make a small change** — e.g. edit a hint in a LevelConfig asset.
5. **Explore** — Use the [Documentation Index](README.md) to dive deeper.

---

*Welcome aboard! For questions, refer to the docs or the codebase — both are well-structured.*
