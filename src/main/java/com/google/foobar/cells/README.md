# Free the Bunny Prisoners (Level 4)

## Task

Each prison cell has several locks, and each lock has one key (key `k` opens lock `k`). The locks are opened at consoles at the same time, one minion per console. Keys are handed out to bunnies so that:

- any `num_required` bunnies together hold every key, and
- no group of `num_required - 1` bunnies holds every key.

No more keys are issued than this scheme needs. Write `solution(num_buns, num_required)` that returns the distribution: a list with one entry per bunny, each entry the sorted list of that bunny's key numbers. Among all valid distributions, return the lexicographically smallest one, so bunny 0 gets keys `0, 1, 2, ...`.

`num_buns` is between 1 and 9; `num_required` is between 0 and 9.

## Examples

| `num_buns` | `num_required` | Output |
| --- | --- | --- |
| 2 | 1 | `[[0], [0]]` |
| 4 | 4 | `[[0], [1], [2], [3]]` |
| 3 | 2 | `[[0, 1], [0, 2], [1, 2]]` |
| 5 | 3 | `[[0,1,2,3,4,5], [0,1,2,6,7,8], [0,3,4,6,7,9], [1,3,5,6,8,9], [2,4,5,7,8,9]]` |

## Solution

There is one key for every group of `num_required - 1` bunnies: that key is given to everyone outside the group. So each key is held by exactly `num_buns - num_required + 1` bunnies, and the groups of holders are all the combinations of that size. The code enumerates these combinations in lexicographic order with an emulated set of nested loops, assigning key `0, 1, 2, ...` to each combination in turn.

The test for this task only prints the result for `(5, 3)`; it does not assert the expected output.

## Sources

Paraphrased from the published statement in
[leander-dsouza/Google_Foobar_2020](https://github.com/leander-dsouza/Google_Foobar_2020/tree/master/Level%204/free-the-bunny-prisoners).
