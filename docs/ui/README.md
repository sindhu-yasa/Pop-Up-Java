# UI Documentation

CodeGame uses Unity UI Toolkit (UIDocument, UXML, USS) for all menus and in-game UI.

---

## Scenes and UXML

| Scene | UXML | USS |
|-------|------|-----|
| StartMenu | StartMenu.uxml | StartMenu.uss |
| LevelSelect | LevelSelect.uxml | LevelSelect.uss |
| MainGame | MainHUD.uxml | MainHUD.uss |
| MainGame (mobile) | MainHUD_Mobile.uxml | MainHUD_Mobile.uss |

---

## StartMenu

**Elements:**

- `ScoreText` — Score display (top-right)
- `game-title` — "Pop-up Java"
- `StartGameButton` — Load LevelSelect
- `ExitGameButton` — Quit

**Manager:** StartMenuManager

---

## LevelSelect

**Elements:**

- `ScoreText` — Score display (top-right)
- `level-select-title` — "Select a Level"
- `RobotLevelButton`, `DogLevelButton`, `RecursionLevelButton` — Level selection
- `BackToMainMenuButton` — Load StartMenu

**Manager:** LevelSelectManager

---

## MainGame (MainHUD)

**Layout:** Two-column (code left, info right), collapsible panels.

**Key elements:**

- `ScoreText` — Score (top-left)
- `StageText` — Stage number (top-right)
- `CodeInput` — Code editor (multiline TextField)
- `CompileButton` — Run Code
- `InstructionsText`, `CurrentActionText`, `HintText` — Info panel
- `InstructionsMinimizeButton` — Collapse/expand info
- `ShowSolutionButton` — Fill code with solution
- `ToggleUI`, `BackToLevelsButton`, `ExitButton` — Bottom buttons
- Camera: `CamUp`, `CamDown`, `CamForward`, `CamBack`, `CamLeft`, `CamRight`, `CamRotateLeft`, `CamRotateRight`, `CamRotateUp`, `CamRotateDown`

**Manager:** MainController (binds all elements)

---

## Styling (USS)

- **score-display**: Gold color, absolute position top-right (StartMenu, LevelSelect)
- **score-container**, **stage-container**: MainHUD score/stage placement
- **instructions-panel-collapsible**: Info panel with minimize
- **camera-controls-panel**: Camera buttons, minimizable

---

## Name Corgi Panel

Dog level can show a panel to name the dog (`NameCorgiPanel`, `CorgiNameInput`, `ConfirmNameButton`). Controlled by MainController; may be hidden if not used.
