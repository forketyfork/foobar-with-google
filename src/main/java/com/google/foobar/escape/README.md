# Prepare the Bunnies' Escape (Level 3)

## Task

The bunnies must run from the prison door to an escape pod through a maze. The map is a grid of `0` (passable) and `1` (wall). The start is the top-left cell and the exit is the bottom-right cell; both are always `0`.

You may remove at most one wall. Write `solution(map)` that returns the length of the shortest path from start to exit, counting both end cells (so the path length is the number of cells visited). Moves go up, down, left or right only. The map is always solvable, with or without removing a wall. Height and width are each between 2 and 20.

## Examples

| Map | Output |
| --- | --- |
| `[[0,1,1,0],[0,0,0,1],[1,1,0,0],[1,1,1,0]]` | `7` |
| `[[0,0,0,0,0,0],[1,1,1,1,1,0],[0,0,0,0,0,0],[0,1,1,1,1,1],[0,1,1,1,1,1],[0,0,0,0,0,0]]` | `11` |

The second map needs a wall removed to reach 11. The tests also include a 2×2 grid, which gives 3, and an all-open 4×4 grid, which gives 7.

## Solution

Breadth-first search over states `(row, column, wallBroken)`. Entering a wall cell is allowed only if no wall has been broken yet, and it flips the flag. The first time the exit is reached, the number of BFS levels gives the answer.

## Sources

Paraphrased from the published statement in
[leander-dsouza/Google_Foobar_2020](https://github.com/leander-dsouza/Google_Foobar_2020/tree/master/Level%203/prepare-the-bunnies-escape).
