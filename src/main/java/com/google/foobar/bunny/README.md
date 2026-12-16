# Bunny Prisoner Locating (Level 2)

## Task

Prison cells are stacked in a triangle. Prisoner IDs start in the bottom-left corner and run along diagonals:

```
7
4 8
2 5 9
1 3 6 10
```

A cell is a point `(x, y)`: `x` is the distance from the vertical wall and `y` the height from the ground, both starting at 1. So `(1, 1)` has ID 1, `(3, 2)` has ID 9, and `(2, 3)` has ID 8. The pattern continues indefinitely.

Write `solution(x, y)` that returns the ID of the prisoner at `(x, y)`. Both `x` and `y` are between 1 and 100,000. The ID can be large, so return it as a string.

## Examples

| `x` | `y` | Output |
| --- | --- | --- |
| 3 | 2 | `9` |
| 5 | 10 | `96` |

## Solution

Closed formula. The cell `(x, 1)` on the bottom row has ID `1 + x(x-1)/2`. Moving up from there adds one more per step along the diagonal, which gives a sum of the form `x(x-1)/2 + xy + y(y-1)/2 - y + 1`. The code uses `long` arithmetic, which is enough for the input range.

## Sources

Paraphrased from the published statement in
[leander-dsouza/Google_Foobar_2020](https://github.com/leander-dsouza/Google_Foobar_2020/tree/master/Level%202/bunny-prisoner-locating).
