<p align="center"><img src=".github/icon.svg" width="96" height="96" alt="Parallel-A-Star-Search icon"></p>

<div align="center">

# Parallel A* Search

**A* pathfinding on a grid, run from both ends with two threads.**

</div>

Coursework: a parallel programming project.

## Branches

- [`bidirectional`](https://github.com/GambetaClub/Parallel-A-Star-Search/tree/bidirectional) has the latest code: one thread searches from the start, another from the goal, and they stop when they meet. A sequential version and a timing comparison are included.
- `main` has the initial approach (`source.py`), from before the bidirectional search: a single A* that starts a placeholder thread on cost ties.

Python threads share one interpreter lock, so do not expect a speedup on CPU-bound work like this. The heuristic is the squared distance, so the path is not guaranteed to be the shortest.

## How to run

```sh
git checkout bidirectional
python3 test.py
```

`test.py` runs both versions and prints the times, speedup and efficiency.

## Credits

Written for the class.
