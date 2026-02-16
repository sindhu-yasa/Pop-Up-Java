# GameManager

**Path:** `Assets/Scripts/Mono/GameManager.cs`  
**Type:** Singleton MonoBehaviour (DontDestroyOnLoad)

---

## Overview

GameManager holds global game state that persists across scenes. It must exist before LevelSelect or MainGame (StartMenu typically initializes it).

---

## Properties

| Property | Type | Purpose |
|----------|------|---------|
| `Instance` | static GameManager | Singleton access |
| `CurrentLevelType` | string | "Robot", "Dog", or "Recursion" |
| `Score` | int | Total stages completed (never reset during session) |
| `CollectedItems` | int | Current level progress (stages passed in this level) |
| `CurrentStage` | int | Same as CollectedItems (convenience) |

---

## Methods

| Method | Purpose |
|--------|---------|
| `ResetLevelState()` | Sets `CollectedItems = 0`. Called when entering a level. |

---

## Lifecycle

- **Awake**: Singleton setup; `DontDestroyOnLoad(gameObject)` if first instance.
- **Persistence**: Survives scene loads. Score and CurrentLevelType persist; CollectedItems resets per level.
