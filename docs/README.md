# CodeGame Documentation

**CodeGame** is a Unity-based educational game that teaches Java-like programming through interactive levels. Players write code in a Java subset, which is parsed by ANTLR and executed to control robots, care for a dog, or grow a recursive tree.

---

## Documentation Index

| Section | Description |
|---------|-------------|
| [Architecture](architecture/README.md) | System design, data flow, and component relationships |
| [Scripts](scripts/README.md) | C# script reference for Mono and NonMono components |
| [Levels](levels/README.md) | Level design, stages, validation, and solutions |
| [Config](config/README.md) | Level config ScriptableObjects and field reference |
| [Setup](setup/README.md) | Project setup, configuration, and Unity Inspector setup |
| [Assets & Prefabs](setup/assets-and-prefabs.md) | CreateAssetMenu config creation, prefabs for MainController |
| [Grammar](grammar/README.md) | ANTLR grammar, supported Java subset, and extension guide |
| [UI](ui/README.md) | UI Toolkit structure, UXML/USS, and scene layouts |

---

## Quick Start

1. **Open** the project in Unity (2021.3 LTS or compatible).
2. **Start** from the `StartMenu` scene.
3. **Play** through Robot → Dog → Recursion levels.
4. **Configure** levels via ScriptableObjects: `RobotLevelConfig`, `DogLevelConfig`, `RecursionLevelConfig`.

---

## Project Structure

```
CodeGame/
├── Assets/
│   ├── Config/           # Level config docs, solutions
│   ├── Grammar/           # JavaSubset.g4
│   ├── Scenes/            # StartMenu, LevelSelect, MainGame
│   ├── Scripts/
│   │   ├── Config/        # LevelConfig, DogLevelConfig, RecursionLevelConfig
│   │   ├── Editor/        # Config creators
│   │   ├── Mono/          # MonoBehaviour scripts
│   │   ├── NonMono/       # RPAction, visitor, expressions
│   │   └── Parser/        # ANTLR-generated parser
│   └── UI/                # UXML, USS
├── docs/                  # This documentation
│   ├── architecture/      # System design, data flow
│   ├── config/           # Config ScriptableObject reference
│   ├── grammar/          # ANTLR grammar docs
│   ├── levels/           # Robot, Dog, Recursion level docs
│   ├── scripts/          # Script reference
│   ├── setup/            # Setup guide
│   └── ui/               # UI structure
└── ANALYSIS_AND_IMPLEMENTATION_PLAN.md
```

---

## Key Concepts

- **Score**: Total stages completed across all levels. Persists across scenes via `GameManager`.
- **Stage**: Per-level progress (`CollectedItems`). Resets when entering a level.
- **Level Types**: Robot, Dog, Recursion — each with progressive stages and validation.

---

*Last updated: February 2025*
