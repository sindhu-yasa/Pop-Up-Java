# Config Reference

Reference for level configuration ScriptableObjects and related config files.

---

## ScriptableObject Configs

### LevelConfig (Robot Level)

**Create:** Assets > Create > Robot Level Config  
**File:** `RobotLevelConfig.asset`

| Section | Fields |
|---------|--------|
| Environment | robotSpawnPosition, robotSpawnRotation, gridHalfExtent, tileSpacing, floorHeight |
| Camera | cameraOffsetFromCenter |
| Instructions | instructions[], hints[] |
| Goals | itemPositions[], itemsToWin |
| Validation | minUserDefinedMethodsPerStage[] |

**Methods:** `GetInstruction(i)`, `GetHint(i)`, `GetItemPosition(i)`, `GetMinUserDefinedMethods(i)`, `GetRobotSpawnPosition()`, `ClampToGridBounds()`

---

### DogLevelConfig (Dog Level)

**Create:** Assets > Create > Dog Level Config  
**File:** `DogLevelConfig.asset`

| Section | Fields |
|---------|--------|
| Environment | sceneHolderScale, floorHeight, corgiScale, foodScale, waterScale, shelterScale |
| Spawn | corgoSpawnPosition, foodSpawnPosition, waterSpawnPosition, shelterSpawnPosition |
| Camera | cameraOffsetFromCenter, cameraFieldOfView, cameraFarClipPlane |
| Stages | instruction1–6, hint1–6 |
| Win | itemsToWin = 6 |

**Methods:** `GetInstruction(i)`, `GetHint(i)`, `GetCorgoSpawnPosition()`, etc., `GetCorgoSpawnPositionScaled()`, etc.

---

### RecursionLevelConfig (Recursion Level)

**Create:** Assets > Create > Recursion Level Config  
**File:** `RecursionLevelConfig.asset`

| Section | Fields |
|---------|--------|
| Camera | cameraOffsetFromCenter, cameraFarClipPlane, cameraFieldOfView |
| Stages | instruction1–3, hint1–3 |
| Win | itemsToWin = 3 |

**Methods:** `GetInstruction(i)`, `GetHint(i)`

---

## Config Documentation (Markdown)

| File | Content |
|------|---------|
| `Assets/Config/ROBOT_LEVEL_SOLUTIONS.md` | Robot level solutions |
| `Assets/Config/ROBOT_LEVEL_CONFIG_MAPPING.md` | Config field mapping |
| `Assets/Config/DOG_LEVEL_SOLUTIONS.md` | Dog level solutions |
| `Assets/Config/RECURSION_LEVEL_STAGES_PLAN.md` | Recursion stage design |
