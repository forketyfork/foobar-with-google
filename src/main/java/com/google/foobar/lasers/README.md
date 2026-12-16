# Dodge the Lasers! (Level 5)

## Task

The targeting software of the pursuing starfighters has a bug: it reports your position as the sum of `floor(i * sqrt(2))` for `i` from 1 to `n`.

Write `solution(str_n)` that takes `n` as a decimal string and returns that sum as a string. `n` is between 1 and 10^100, so a loop over `i` and floating-point `sqrt(2)` cannot work.

## Examples

| Input | Output | Why |
| --- | --- | --- |
| `"5"` | `"19"` | 1 + 2 + 4 + 5 + 7 |
| `"77"` | `"4208"` | |

## Solution

The sum over a Beatty sequence `floor(i * r)` with irrational `r` satisfies a recurrence. With `n' = floor(n * (sqrt(2) - 1))`:

```
S(n) = n*n' + n(n+1)/2 - n'(n'+1)/2 - S(n')
```

Since `n'` is about 0.41 times `n`, the recursion is about 260 levels deep for the maximum input. The code uses `BigDecimal` and a 100-digit constant for `sqrt(2) - 1`. The recurrence is from this [Math StackExchange answer](https://math.stackexchange.com/questions/2052179/).

## Sources

Paraphrased from the published statement in
[DainisGorbunovs/foobar](https://github.com/DainisGorbunovs/foobar/tree/master/tasks/dodge-the-lasers).
