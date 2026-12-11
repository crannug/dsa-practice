# DSA Course

Implementations of core data structures and algorithms in Python and Kotlin to build strong working fluency. All code in this repo is written by me with no AI-generated code. Upon completion I will have written a complete implementation of each item listed in the table under the `Progress` header, with time and space complexity analyses, and applied them to example problems.

## Layout

| Folder              | Contents                                                         |
| ------------------- | ---------------------------------------------------------------- |
| `python/`           | Data structures implemented from scratch, each with pytest tests |
| `kotlin/`           | Kotlin rebuilds of the core structures (Gradle + kotlin.test)    |
| `problems/<topic>/` | Practice problem solutions, grouped by pattern                   |

## Running the tests

```bash
# Python (from the repo root)
python -m venv .venv && source .venv/bin/activate
pip install pytest
pytest

# Kotlin
cd kotlin
./gradlew test
```

## Progress

| Structure                    | Python | Kotlin |
| ---------------------------- | ------ | ------ |
| Dynamic array                | ☐      | ☐      |
| Hash map (separate chaining) | ☐      | ☐      |
| Stack / Queue                | ☐      | —      |
| Linked list                  | ☐      | ☐      |
| Binary search tree           | ☐      | —      |
| Min heap                     | ☐      | ☐      |
| Graph (BFS / DFS / Dijkstra) | ☐      | ☐      |
