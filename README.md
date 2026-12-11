# Maze Solver

An experiment comparing search algorithms for solving randomly generated mazes in Python.

![Example Maze](./docs/maze.png)

*Created for an Algorithms class as part of my Computer Engineering degree.*

## Implemented search algorithms

The implementations are in the [MazeSolver/Solver](./MazeSolver/Solver) folder:

- [A*](./MazeSolver/Solver/AStar.py)
- [Breadth-first search](./MazeSolver/Solver/BreadthFirst.py)
- [Depth-first search](./MazeSolver/Solver/DepthFirst.py)

## Maze representation

- `I` marks the start, and `F` marks the finish.
- `.` marks a walkable cell, and `#` marks a wall.

The maze supports two start/end modes:

- **Fixed positions:** the finish is on the first row and the start is on the last row.
- **Random positions:** the start and finish are selected from walkable cells.

## How to use

Run `python main.py` and choose either **Example** or **Benchmark**.

### Example run

Choose the maze dimension and a search algorithm. The program displays the solution,
the number of moves in the solution path, and the number of expanded nodes.

![Example run](./docs/example-run.png)

### Benchmark

The benchmark generates 200 mazes for each dimension in
`[7, 10, 15, 25, 50, 75, 100, 150, 200, 250]` (2,000 mazes total).
It runs Depth-First Search, Breadth-First Search, and A* on each maze,
then exports `results.json` and `stats.txt`.
If either filename already exists, the exporter adds a numeric suffix, such as `stats(1).txt`.

`results.json` contains each maze, its stored solution,
and each algorithm's runtime and expanded-node count.
For example, this is the first case in the checked-in benchmark data:

```json
[
  {
    "dimension": 7,
    "cases": [
      {
        "maze": "# F # # # # #\n# . # . # . #\n# . # . # . #\n# . . . . . #\n# . # . # . #\n# . # . # . #\n# # # # # I #",
        "id": 1,
        "solution": "(6, 5)-(5, 5)-(4, 5)-(3, 5)-(3, 4)-(3, 3)-(3, 2)-(3, 1)-(2, 1)-(1, 1)-(0, 1)",
        "results": {
          "DepthFirst": {
            "time": 0.056743621826171875,
            "expanded_nodes": 14
          },
          "BreadthFirst": {
            "time": 0.0553131103515625,
            "expanded_nodes": 18
          },
          "AStar": {
            "time": 0.048160552978515625,
            "expanded_nodes": 12
          }
        }
      }
    ]
  }
]
```

Runtime values are in milliseconds.
The `steps` column in `stats.txt` is the number of moves in the stored solution path:
each move between adjacent walkable cells counts as one step, and the start cell does not count.
The benchmark stores one solution per maze and uses its step count for all three algorithm rows.
With the current default solver order, the stored solution is from A*, which runs last.
`nodes` is the separate count of expanded nodes for each algorithm.

For example, the first case above has 10 moves and produces these rows in `stats.txt`:

```csv
"id";"dimension";"steps";"algo";"time";"nodes"
"1";"7";"10";"DepthFirst";"0.056743621826171875";"14"
"1";"7";"10";"BreadthFirst";"0.0553131103515625";"18"
"1";"7";"10";"AStar";"0.048160552978515625";"12"
```

![Benchmark example run](./docs/benchmark-run.png)

### Plotting

From the project root, run `python analysis.py` after placing the data in `stats.txt`.
The script reads `./stats.txt`;
the checked-in sample is at [docs/stats.txt](./docs/stats.txt),
so copy it to the project root as `stats.txt` to reproduce the plots using that sample.
The corresponding results data is available at [docs/results.json](./docs/results.json).

The first plot shows average runtime by solution-length range for each algorithm.
The second shows average runtime for each exact solution length.
Both plots use the shared per-maze `steps` value described above.

#### Average runtime by solution-length range

![Plot 1](./docs/analysis-avg-time-per-steps-range.png)

#### Average runtime by exact solution length

![Plot 2](./docs/analysis-time-per-steps.png)

## Dependencies

Tested with Python 3.13.13 and the packages listed in [requirements.313.txt](./requirements.313.txt).
