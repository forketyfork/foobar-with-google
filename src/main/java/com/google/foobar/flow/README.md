# Escape Pods (Level 4)

## Task

Groups of bunnies stand in several rooms (the entrances) and must reach escape pods in other rooms (the exits) through corridors. Each corridor is one-way and has a capacity: how many bunnies can pass per time step.

Write `solution(entrances, exits, path)`:

- `entrances`: room numbers where bunnies start.
- `exits`: room numbers of the escape pods. Entrances and exits never overlap.
- `path[A][B] = C`: the corridor from room A to room B carries at most C bunnies per time step.

Return the largest total number of bunnies that can reach the pods per time step. There are at most 50 rooms, and at most 2,000,000 bunnies fit through at a time.

## Examples

| Entrances | Exits | Corridors | Output |
| --- | --- | --- | --- |
| `[0, 1]` | `[4, 5]` | `[[0,0,4,6,0,0],[0,0,5,2,0,0],[0,0,0,0,4,4],[0,0,0,0,6,6],[0,0,0,0,0,0],[0,0,0,0,0,0]]` | `16` |
| `[0]` | `[3]` | `[[0,7,0,0],[0,0,6,0],[0,0,0,8],[9,0,0,0]]` | `6` |

In the first example rooms 0 and 1 are entrances, rooms 2 and 3 are intermediate, and rooms 4 and 5 are pods.

## Solution

A maximum-flow problem with several sources and sinks. The code adds a super-source connected to every entrance and a super-sink fed by every exit, then runs Ford-Fulkerson with breadth-first path search (Edmonds-Karp) on an adjacency matrix.

## Sources

Paraphrased from the published statement in
[DainisGorbunovs/foobar](https://github.com/DainisGorbunovs/foobar/tree/master/tasks/escape_pods).
