# Recursion Level

**Level Type:** Recursion  
**Stages:** 3  
**Config:** `RecursionLevelConfig` (RecursionLevelConfig.asset)

---

## Stage Summary

| Stage | Goal | Validation |
|-------|------|-------------|
| 0 | Create Branch, call branch() | Branch created, branch() called |
| 1 | Custom method | Stage 0 + ≥1 user-defined method (e.g., grow) |
| 2 | Recursion with base case | numBranches ≥ 5, growLeaves() called |

---

## Key Concepts

- **Branch**: Tree node. `branch()` creates two children. `growLeaves()` adds leaves.
- **Breadth-first**: `branch()` and `growLeaves()` affect all leaf nodes in the scene (legacy behavior).
- **numBranches**: Instance field. Increment in recursive method. Base case: `if (numBranches > 4) { b.growLeaves(); return; }`.

---

## Validation Logic

- **Stage 0**: `recursionBranchCreated` && `recursionBranchCalled`
- **Stage 1**: Stage 0 + `numMethods >= 1`
- **Stage 2**: `numBranches >= 5` (from `lastRecursionInstance.InstanceFields`) + `growLeaves()` called

---

## Stage 3 Solution (Breadth-First)

```java
public int numBranches;

public void doStuff(Branch b) {
  if (numBranches > 4) {
    b.growLeaves();
    return;
  } else {
    b.branch();
    numBranches++;
    doStuff(b);
  }
}

public static void main(String[] args) {
  MyClass m = new MyClass();
  Branch b = new Branch();
  m.doStuff(b);
}
```

**Note:** `doStuff(b)` is called with the same root `b` each time. `b.branch()` affects all leaves (BFS), so each call doubles the leaf count. Threshold 5 stops before runaway growth.

---

## Config Fields

- `instruction1`, `instruction2`, `instruction3` — Per-stage instructions
- `hint1`, `hint2`, `hint3` — Per-stage hints
- `cameraOffsetFromCenter`, `cameraFarClipPlane`, `cameraFieldOfView` — Camera

---

## See Also

- `Assets/Config/RECURSION_LEVEL_STAGES_PLAN.md` — Detailed stage design
- `RPBranch.cs` — BranchOut, GrowLeaves (all leaves)
- `Branch.cs` — Unity visual, CreateChildBranches, InitializeAsLeaf
