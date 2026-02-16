# Assets and Prefabs Setup

This document covers how to create config assets via the Unity Create menu and which prefabs are required for controllers.

---

## Creating Config Assets (CreateAssetMenu)

The **Assets > Create > …** menu items for level configs are created using the `[CreateAssetMenu]` attribute on ScriptableObject classes.

### How It Works

Each config class inherits from `ScriptableObject` and has the attribute above the class:

```csharp
[CreateAssetMenu(fileName = "RobotLevelConfig", menuName = "Create/Robot Level Config", order = 201)]
public class LevelConfig : ScriptableObject
```

### Attribute Parameters

| Parameter | Purpose |
|-----------|---------|
| **fileName** | Default name when creating a new asset |
| **menuName** | Path in **Assets > Create** menu. Use `/` for submenus |
| **order** | Sort order in the menu (lower = higher in list) |

### Config Assets in CodeGame

| Class | Menu Path | Default File Name |
|-------|-----------|-------------------|
| LevelConfig | Assets > Create > Robot Level Config | RobotLevelConfig |
| DogLevelConfig | Assets > Create > Dog Level Config | DogLevelConfig |
| RecursionLevelConfig | Assets > Create > Recursion Level Config | RecursionLevelConfig |

### Adding Your Own Config

1. Create a class that inherits from `ScriptableObject`.
2. Add the `[CreateAssetMenu]` attribute above the class.
3. Save the script — Unity adds the menu item automatically.

**Example:**
```csharp
using UnityEngine;

[CreateAssetMenu(fileName = "MyConfig", menuName = "Create/My Custom Config", order = 300)]
public class MyConfig : ScriptableObject
{
    public string someSetting;
}
```

This adds **Assets > Create > My Custom Config** and creates assets named `MyConfig`.

### Menu Path Examples

- `menuName = "Create/Robot Level Config"` → **Assets > Create > Robot Level Config**
- `menuName = "CodeGame/Config/Robot"` → **Assets > CodeGame > Config > Robot**

---

## Prefabs Required for MainController

The MainController (MainGame scene) requires these prefabs to be assigned in the Inspector. Without them, levels will not function correctly.

### Prefab Reference

| MainController Field | Prefab | Used In | Path (typical) |
|---------------------|--------|---------|----------------|
| **robotPrefab** | Robot | Robot level | `Assets/Art/Prefabs/robotPlayerPrefab.prefab` (or equivalent) |
| **corgiPrefab** | Corgo (dog) | Dog level | `Assets/Art/Prefabs/Corgi.prefab` |
| **foodPrefab** | Food | Dog level | `Assets/Art/Prefabs/food.prefab` |
| **waterPrefab** | Water | Dog level | `Assets/Art/Prefabs/water.prefab` |
| **shelterPrefab** | Shelter | Dog level | `Assets/Art/Prefabs/shelter.prefab` |
| **branchPrefab** | Branch | Recursion level | `Assets/Art/Prefabs/Branch.prefab` |
| **greenleavesPrefab** | Leaves | Recursion level | `Assets/Art/Prefabs/greenleaves 1.prefab` |
| **sceneHolderPrefab** | Dog level environment | Dog level | `Assets/Art/Prefabs/sceneHolder.prefab` |
| **planePrefab** | Floor tile | Robot level | `Assets/Art/Prefabs/Plane.prefab` |
| **goalPrefab** | Goal marker | Robot level | `Assets/Art/Prefabs/Goal.prefab` |

### Prefab Requirements

| Prefab | Script Required | Tag Required |
|--------|-----------------|--------------|
| **robotPrefab** | RobotScript | — |
| **corgiPrefab** | CorgoScript | — |
| **goalPrefab** | GoalScript (optional) | **goal** |
| **planePrefab** | — | **floor** |

### Level Usage Summary

| Level | Prefabs Used |
|-------|--------------|
| **Robot** | robotPrefab, planePrefab, goalPrefab |
| **Dog** | corgiPrefab, foodPrefab, waterPrefab, shelterPrefab, sceneHolderPrefab |
| **Recursion** | branchPrefab, greenleavesPrefab |

---

## Config Assets for MainController

In addition to prefabs, assign these ScriptableObject configs (optional but recommended):

| MainController Field | Config Asset | Create Via |
|---------------------|--------------|------------|
| **robotLevelConfig** | RobotLevelConfig.asset | Assets > Create > Robot Level Config |
| **dogLevelConfig** | DogLevelConfig.asset | Assets > Create > Dog Level Config |
| **recursionLevelConfig** | RecursionLevelConfig.asset | Assets > Create > Recursion Level Config |

---

## Quick Setup Checklist

- [ ] Create config assets (Robot, Dog, Recursion) via Assets > Create menu
- [ ] Assign all 10 prefabs to MainController
- [ ] Assign config assets to MainController (optional)
- [ ] Ensure planePrefab has tag **floor**
- [ ] Ensure goalPrefab has tag **goal**
- [ ] Ensure robotPrefab has RobotScript
- [ ] Ensure corgiPrefab has CorgoScript
