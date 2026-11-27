# QSpillRoute

An educational, deterministic grid simulator for spill containment planning, written in Quantum. Version 1.0.0.

## Run

```bash
quantum main.sa
```

The demo runs 20 regression assertions before printing its report. Expected: 9 reachable cells, one drain at row 0, column 3, first arrival step 5.

## Grid model

0 = open cell, 1 = wall, 2 = drain. Coordinates are zero-based. Each step moves to orthogonally adjacent cells. Drains are terminal cells. The breadth-first traversal records each reachable cell once as [row, column, arrival step]. Steps are not physical time units.

## Functions

- valid_grid(grid): validates nonempty rectangular numeric grid.
- spread(grid, r, c, steps): returns reachable cells up to a step limit; invalid inputs return an empty list.
- drain_hits(grid, cells): extracts reached drains from the result of spread.
- first_drain_step(grid, cells): returns earliest reached drain step or -1; use the ordered result of spread with the same grid.

## Limitations

This is a classroom grid model, not a physical fluid model or a substitute for professional spill response planning. It does not account for slope, volume, chemistry, drainage capacity or real-world travel time.

All application code is in main.sa. No external dependencies. The repository deliberately has no package manifest; follow the official QPM publishing requirements if one is needed.
