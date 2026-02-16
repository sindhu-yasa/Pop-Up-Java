# Levels Documentation

CodeGame has three level types, each with progressive stages. This section documents stage design, validation, and solutions.

---

## Level Overview

| Level | Stages | Goal |
|-------|--------|------|
| **Robot** | 3 | Create robot, navigate to goals, use fields and methods |
| **Dog** | 6 | Create objects, call methods, use fields and multiple methods |
| **Recursion** | 3 | Create Branch, call branch(), use recursion with base case |

---

## Common Concepts

- **Stage index**: 0-based (`CollectedItems` before passing a stage).
- **Validation**: Per-stage requirements (objects created, methods called, method count).
- **Config**: Each level has a ScriptableObject config for instructions, hints, and spawn positions.

---

## Level Documents

| Document | Content |
|----------|---------|
| [Robot Level](robot.md) | Stages, validation, solutions |
| [Dog Level](dog.md) | Stages, validation, solutions |
| [Recursion Level](recursion.md) | Stages, validation, solutions |

---

## Config Assets

- **RobotLevelConfig** (`RobotLevelConfig.asset`) — Instructions, hints, itemPositions, grid
- **DogLevelConfig** (`DogLevelConfig.asset`) — 6 stages, spawn positions
- **RecursionLevelConfig** (`RecursionLevelConfig.asset`) — 3 stages, camera

Assign in MainController Inspector for each level type.
