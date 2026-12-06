# Code quality rules (MergeGrade)

MergeGrade grades every pull request in this repository against these rules. Follow them when you write or change Python here, and when a MergeGrade PR comment includes a fix prompt, apply it.

## Every file

- **Cohesion:** One clear responsibility; its boundaries with other modules are visible through imports and exports.
- **Readability:** Short functions, early returns and flat control flow; behaviour is predictable from the signatures.
- **Naming:** Names reveal intent at every level and conventions are consistent.
- **Error handling:** Every failure this file can produce is explicit, typed and recoverable. A file with no failure modes also belongs here.
- **Types:** Type hints describe the public API, and `cast()` or `# type: ignore[code]` appear only at validated boundaries.
- **Testability:** Dependencies are passed in and pure logic is separate from I/O. Functions and classes that receive collaborators as arguments also belong here.
- **Comments:** Every non-obvious decision and invariant is explained. A file with no such decisions also belongs here.
- **Dead code:** Nothing unused, and repetition is extracted where that helps.
- **File length:** at most 400 lines.
- **Unchecked casts (Python):** no `Any`, `cast()` or bare `# type: ignore` (name the code, as in `# type: ignore[arg-type]`); validate data where it enters instead.

## Functions

- Cognitive complexity of 15 or less per function.
- At most 60 lines per function and 4 levels of nesting.
- No unused variables or imports.

## Repository

- Tests run with pytest (coverage measured with coverage.py). New logic comes with tests; aim for 90% line and 85% branch coverage.
- pyright passes with strict mode on (`typeCheckingMode = "strict"` under `[tool.pyright]`, or `strict = true` under `[tool.mypy]`).
- Duplicate code stays near 0%: extract a shared function instead of copying a block.
- Production dependencies have no high or critical advisories.

## Before you finish

- Run the tests and pyright, and fix what fails.
