# CodeGame Architecture

This section describes the system architecture, component relationships, and data flow of the CodeGame project.

---

## Overview

CodeGame follows a **parse → execute → validate** pipeline:

```
User Code (Java subset)
        │
        ▼
┌───────────────────┐
│  ANTLR Parser     │  JavaSubset.g4, JavaSubsetLexer, JavaSubsetParser
│  + Visitor        │  JavaActionVisitor → Queue<RPAction>
└─────────┬─────────┘
          │
          ▼
┌───────────────────┐
│  MainController   │  Coroutine-based execution
│  ExecuteActions   │  Queue<RPAction> → RPAction.Execute()
└─────────┬─────────┘
          │
          ▼
┌───────────────────┐
│  RPAction types   │  CallMethodAction, AssignVariableAction, IfAction, etc.
│  (NonMono)        │  Interact with Unity GameObjects via Mono scripts
└─────────┬─────────┘
          │
          ▼
┌───────────────────┐
│  CheckWinCondition│  Per-frame or post-execution
│  WinStage / Fail  │  Scene transition, score update
└───────────────────┘
```

---

## Core Components

| Component | Type | Responsibility |
|-----------|------|----------------|
| **GameManager** | Singleton MonoBehaviour | Global state: Score, CollectedItems, CurrentLevelType, ResetLevelState |
| **MainController** | Singleton MonoBehaviour | Level setup, code execution, win/loss, UI binding |
| **JavaActionVisitor** | ANTLR Visitor | Parse Java → `Queue<RPAction>` |
| **RPAction** (hierarchy) | NonMono | Execute parsed actions (create objects, call methods, assign variables) |
| **LevelConfig** (ScriptableObjects) | Config | Instructions, hints, spawn positions per level/stage |

---

## Scoping System

Variable and object resolution uses layered scopes:

1. **currentMethodScope** — Formal parameters (e.g., `Branch b` in `doStuff(Branch b)`)
2. **variableScopeStack** — Local variables in nested blocks
3. **classMemberScope** — Class fields (e.g., `Robot r;`)

`ScopesForVariableLookup` in MainController yields these in order. This ensures `b.branch()` in `doStuff(b)` resolves the correct `b` (parameter, not a field).

---

## Scene Flow

```
StartMenu → LevelSelect → MainGame (Robot/Dog/Recursion)
                ↑_______________|
```

- **StartMenu**: Title, Start Game, Exit. Displays Score.
- **LevelSelect**: Robot/Dog/Recursion buttons, Back. Displays Score.
- **MainGame**: Single scene; level type from `GameManager.CurrentLevelType`. Setup varies by type.

---

## Related Documents

- [Data Flow](data-flow.md) — Detailed execution and scope flow
- [Scripts Reference](../scripts/README.md) — Per-script documentation
