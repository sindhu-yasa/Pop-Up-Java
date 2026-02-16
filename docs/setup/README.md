# Setup Guide

This document covers project setup, Unity configuration, and Inspector setup for CodeGame.

**See also:** [Assets and Prefabs](assets-and-prefabs.md) — CreateAssetMenu config creation and prefab reference for MainController.

---

## Requirements

- **Unity**: 2021.3 LTS or compatible (UI Toolkit, URP)
- **ANTLR**: Grammar is pre-generated; no ANTLR runtime install required for normal use

---

## Project Setup

1. **Open** the CodeGame project in Unity.
2. **Scenes**: Ensure `StartMenu`, `LevelSelect`, and `MainGame` exist in `Assets/Scenes/`.
3. **Build Settings**: Add all three scenes to Build Settings in order: StartMenu → LevelSelect → MainGame.

---

## GameManager

GameManager must exist before LevelSelect or MainGame. Options:

- **Option A**: Create empty GameObject in StartMenu, add GameManager script. It will persist via DontDestroyOnLoad.
- **Option B**: Use a bootstrap scene that loads StartMenu and creates GameManager.

---

## MainController (MainGame Scene)

Assign the following in the MainController Inspector:

| Field | Description |
|-------|-------------|
| **uiDocumentRef** | UIDocument component (same GameObject or child) |
| **robotPrefab** | Robot prefab |
| **corgiPrefab** | Corgo (dog) prefab |
| **foodPrefab**, **waterPrefab**, **shelterPrefab** | Dog level objects |
| **branchPrefab**, **greenleavesPrefab** | Recursion level |
| **sceneHolderPrefab** | Dog level scene holder |
| **planePrefab** | Floor planes (tag: `floor`) |
| **goalPrefab** | Goal (tag: `goal`) |
| **robotLevelConfig** | RobotLevelConfig asset (optional) |
| **dogLevelConfig** | DogLevelConfig asset (optional) |
| **recursionLevelConfig** | RecursionLevelConfig asset (optional) |

---

## Level Configs

Create config assets via Unity menu:

- **Assets > Create > Robot Level Config**
- **Assets > Create > Dog Level Config**
- **Assets > Create > Recursion Level Config**

Edit instructions, hints, and positions in the Inspector. Assign to MainController.

---

## Tags

- **floor**: Planes the robot can walk on. Robot off floor = fail.
- **goal**: Goal object. Robot on goal = getItem.

---

## UIDocument

Each scene with UI needs a UIDocument component:

- **StartMenu**: StartMenu.uxml
- **LevelSelect**: LevelSelect.uxml
- **MainGame**: MainHUD.uxml (or MainHUD_Mobile.uxml for mobile)

---

## Regenerating Parser (Grammar Changes)

If you modify `JavaSubset.g4`:

1. Install ANTLR4 (e.g., `dotnet tool install -g Antlr4BuildTasks` or Java ANTLR4).
2. Run ANTLR4 on the grammar to regenerate Lexer, Parser, BaseVisitor, etc.
3. Output to `Assets/Scripts/Parser/`.
4. Update `JavaActionVisitor` if new rules are added.

---

## Troubleshooting

| Issue | Check |
|------|-------|
| GameManager null in LevelSelect | Start from StartMenu first, or add GameManager to bootstrap |
| Score always 0 | Score increments on stage pass; ensure CheckWinCondition / GetItem run |
| Robot falls through floor | Plane has Collider; tag `floor` |
| Goal not detected | Goal has tag `goal`; CheckForCollisions runs |
| Parse errors | Check Java syntax; see Grammar docs for supported subset |
