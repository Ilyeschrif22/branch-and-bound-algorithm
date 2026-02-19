# Branch and Bound – Assignment Problem

A simple implementation of the **Branch and Bound** algorithm for solving the assignment problem using a non-binary tree structure.

## What It Does

Given a cost matrix where `cost_matrix[i][j]` is the cost of assigning worker `i` to job `j`, the algorithm explores all possible assignments by building a tree and can be extended to prune non-optimal paths.

## How It Works

1. **Tree Construction** – A `NonBinTree` is built where each level represents a worker and each node represents the cost of assigning that worker to a specific job.
2. **Branch** – At each level, the tree branches into all remaining (unassigned) job options.
3. **Bound** – *(extension point)* Prune branches whose partial cost already exceeds the current best solution.

## Example Cost Matrix

```
          Job 0  Job 1  Job 2
Worker 0:  9      2      7
Worker 1:  1      5      2
Worker 2:  6      4      3

```

## Tree Output

```
Level 0:  0          ← root
Level 1:  9  2  7    ← Worker 0's options
Level 2:  ...        ← Worker 1's options (excluding used job)
Level 3:  ...        ← Worker 2's options (excluding used jobs)
```

Each root-to-leaf path represents a complete assignment. Sum the values along a path to get the total cost.


## Requirements

- Python 3.x
- No external libraries needed
