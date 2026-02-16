# Dog Level

**Level Type:** Dog  
**Stages:** 6  
**Config:** `DogLevelConfig` (DogLevelConfig.asset)

---

## Stage Summary

| Stage | Goal | Validation |
|-------|------|-------------|
| 0 | Create Corgo | Corgo created |
| 1 | Create Food | Corgo + Food |
| 2 | Call feed() | Corgo, Food, feed(f) called |
| 3 | Full care | Corgo, Food, Water, Shelter, feed, giveWater, provideShelter |
| 4 | Custom method | Stage 3 + ≥1 user-defined method |
| 5 | Instance field | Stage 3 + field + ≥2 user-defined methods |

---

## Objects

- **Corgo** — Dog (class name configurable via `MainController.DogName`)
- **Food**, **Water**, **Shelter** — Care objects

---

## Methods (Corgo)

- `feed(Food f)` — Feeds the dog
- `giveWater(Water w)` — Gives water
- `provideShelter(Shelter s)` — Provides shelter

---

## Validation Logic

Stage passed when:

- **0**: `dogLevelCorgoCreated`
- **1**: Corgo + Food created
- **2**: + `dogLevelFeedCalled`
- **3**: + Water, Shelter, giveWater, provideShelter called
- **4**: + `numMethods >= 1`
- **5**: + class field (e.g., `Corgo c;`) + `numMethods >= 2`

---

## Solutions

See `Assets/Config/DOG_LEVEL_SOLUTIONS.md` for full solutions.

**Stage 0:** `Corgo c = new Corgo();`  
**Stage 1:** + `Food f = new Food();`  
**Stage 2:** + `c.feed(f);`  
**Stage 3:** + Water, Shelter, `giveWater`, `provideShelter`  
**Stage 4:** Wrap in `careForDog()` method  
**Stage 5:** Field `Corgo c;` + `create()` and `careForDog()` methods
