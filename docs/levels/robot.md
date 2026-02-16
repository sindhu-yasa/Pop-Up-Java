# Robot Level

**Level Type:** Robot  
**Stages:** 3  
**Config:** `LevelConfig` (RobotLevelConfig.asset)

---

## Stage Summary

| Stage | Goal | Validation |
|-------|------|------------|
| 0 | Create Robot | Robot created, on goal tile |
| 1 | Navigate to goal | Robot reaches goal (walk, turnLeft, turnRight) |
| 2 | Field + methods | Robot r field, create() and move() methods, numMethods ≥ 2 |

---

## Environment

- **Floor**: Grid of planes (tag `floor`). Robot must stay on floor or `Fail()`.
- **Goal**: Spawned at `itemPositions[stage]`. Tag `goal`.
- **Collision**: Per-frame `CheckForCollisions()` — floor = fail, goal = getItem.

---

## Validation

- **Stage 0–1**: No method count requirement.
- **Stage 2**: `minUserDefinedMethodsPerStage[2] = 2` — requires create() and move() (or equivalent).

---

## Solutions

See `Assets/Config/ROBOT_LEVEL_SOLUTIONS.md` for full solutions.

**Stage 0:**
```java
Robot r = new Robot();
```

**Stage 1:**
```java
Robot r = new Robot();
r.turnLeft();
r.walk(); r.walk();
r.turnRight();
r.walk(); r.walk();
```

**Stage 2:**
```java
Robot r;
public void create() { r = new Robot(); }
public void move() { r.turnRight(); r.walk(); r.walk(); r.turnLeft(); r.walk(); r.walk(); }
public static void main(String[] args) {
  MyClass m = new MyClass();
  m.create();
  m.move();
}
```

---

## Config Fields

- `instructions[]`, `hints[]` — Per-stage text
- `itemPositions[]` — Goal positions (Y = floorHeight)
- `itemsToWin` — 3
- `minUserDefinedMethodsPerStage` — [-1, -1, 2]
- `gridHalfExtent`, `tileSpacing`, `floorHeight` — Environment
- `robotSpawnPosition`, `robotSpawnRotation` — Robot spawn
