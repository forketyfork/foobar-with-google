# Find the Access Codes (Level 3)

## Task

The door to the doomsday device uses "lucky triples" as access codes. A lucky triple is a tuple `(x, y, z)` where `x` divides `y` and `y` divides `z`, such as `(1, 2, 4)`.

Write `solution(l)` that takes a list of positive integers and counts the lucky triples `(l[i], l[j], l[k])` with `i < j < k`. Positions matter, not values, so equal numbers at different positions count separately.

- The list has 2 to 2000 elements.
- Each element is between 1 and 999,999.
- The answer fits in a signed 32-bit integer.
- If there are no triples, return 0.

## Examples

| Input | Output | Why |
| --- | --- | --- |
| `[1, 1, 1]` | `1` | `(1, 1, 1)` |
| `[1, 2, 3, 4, 5, 6]` | `3` | `[1, 2, 4]`, `[1, 2, 6]`, `[1, 3, 6]` |

## Solution

Three nested loops over `i < j < k`. The innermost loop runs only when `l[j]` is divisible by `l[i]`. This is O(n³) in the worst case; counting, for each middle element, the divisors before it and the multiples after it would give O(n²).

## Sources

Paraphrased from the published statement in
[DainisGorbunovs/foobar](https://github.com/DainisGorbunovs/foobar/tree/master/tasks/find_the_access_codes).
