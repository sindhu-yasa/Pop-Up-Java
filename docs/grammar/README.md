# Grammar Documentation

CodeGame uses an ANTLR4 grammar for a Java subset. This document describes the supported syntax and extension process.

---

## Grammar File

**Path:** `Assets/Grammar/JavaSubset.g4`

**Generated files** (in `Assets/Scripts/Parser/`):

- `JavaSubsetLexer.cs`
- `JavaSubsetParser.cs`
- `JavaSubsetBaseVisitor.cs`, `JavaSubsetVisitor.cs`
- `JavaSubsetBaseListener.cs`, `JavaSubsetListener.cs`

---

## Supported Java Subset

### Types

- `Robot`, `Corgo`, `Branch`, `Food`, `Water`, `Shelter`, `String`
- `Integer`, `int`

### Class Structure

```java
public class MyClass {
  // Fields
  Robot r;
  int numBranches;

  // Methods
  public static void main(String[] args) { ... }
  public void grow(Branch b) { ... }
}
```

### Statements

- Variable declaration: `Robot r = new Robot();`
- Assignment: `r = new Robot();`
- Method call: `r.walk();` or `m.grow(b);`
- If/else: `if (x > 5) { ... } else { ... }`
- Return: `return;`
- Inc/dec: `numBranches++;`

### Expressions

- Literals: integers, `null`
- Binary ops: `+`, `-`, `*`, `/`
- Comparisons: `<`, `>`, `==`
- Logical: `&&`, `||`
- Method calls: `id(args)` or `obj.method(args)`
- Object creation: `new Robot()`, `new Branch()`, etc.

---

## Method Name Compatibility

| Legacy (PopUpJava) | CodeGame | Notes |
|-------------------|----------|-------|
| `turnLeft()` | `turnLeft()` or `left()` | Both supported in CallMethodAction |
| `turnRight()` | `turnRight()` or `right()` | Both supported |
| `walk()` | `walk()` | OK |
| `branch()` | `branch()` | OK |
| `growLeaves()` | `growLeaves()` | OK |

---

## Extending the Grammar

### Adding a New Method

1. **Grammar**: Method names are not hardcoded in the grammar; `methodCall` accepts any `ID`.
2. **CallMethodAction**: Add a case for the new method in the level-specific switch (Robot, Corgo, Branch).
3. **Runtime**: Implement the behavior in the corresponding script (e.g., RobotScript).

### Adding a New Type

1. **Grammar**: Add token and include in `type` rule.
2. **JavaActionVisitor**: Handle in `VisitFieldDeclaration` and expression creation.
3. **CallMethodAction / CreateVariableAction**: Handle instantiation and method dispatch.

### Adding `while` Loop

1. **Grammar**: Add `WHILE` token, `whileStatement` rule.
2. **Visitor**: Visit while, produce `WhileAction` or equivalent RPAction.
3. **Execution**: Implement loop in MainController or new action type.

---

## Error Handling

- **DescriptiveErrorListener**: ANTLR uses a custom error listener for clearer parse errors.
- **Validation**: Post-parse checks (e.g., method count) are in MainController, not grammar.

---

## Formal Parameter Parsing

Parameter binding uses `type().GetText() + " " + ID().GetText()` to produce `"Branch b"` (not `"Branchb"`). This is critical for `Split(' ').Last()` in scope resolution when calling `doStuff(b)`.
