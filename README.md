# Command-Line Math Quiz

A small Python coursework project that generates five arithmetic questions, accepts terminal input and reports a final score. It demonstrates package structure, random problem generation, input validation and a console entry-point configuration.

## How it works

```mermaid
flowchart LR
    A[Generate two integers] --> B[Choose +, - or *]
    B --> C[Build question and expected answer]
    C --> D[Read integer input]
    D --> E[Update score]
    E --> F{Five questions complete?}
    F -->|No| A
    F -->|Yes| G[Print final score]
```

The current implementation intentionally uses non-standard answer rules for addition and subtraction: `+` expects subtraction and `-` expects addition. This matches the source comments but makes the quiz different from a conventional arithmetic exercise.

## Project structure

```text
src/math_quiz/
├── __init__.py
├── math_quiz.py          # Quiz generation and terminal interaction
└── tests_math_quiz.py    # Incomplete legacy test scaffold
setup.py                  # Package and console-script metadata
requirements.txt          # Legacy, currently unused dependencies
```

## Run the quiz

The most reliable command for the current source layout is:

```bash
python src/math_quiz/math_quiz.py
```

Enter an integer for each question. Non-numeric input is handled without crashing and counts as an unanswered question.

## Example

```text
Welcome to the Math Quiz Game!
Question 1: 8 + 3
Your answer: 5
Correct! You earned a point.
```

## Known issues

- `setup.py` declares a `main` console function, but the module currently exposes `math_quiz_game` instead.
- The test file imports placeholder functions that are not implemented, so the legacy tests do not run.
- `numpy` and `flask` are listed as dependencies but are not used by the quiz.
- Package metadata still contains placeholder author and repository values.

These issues should be corrected before publishing the project as an installable Python package.
