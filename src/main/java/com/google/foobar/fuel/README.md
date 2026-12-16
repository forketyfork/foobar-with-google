# Doomsday Fuel (Level 3)

## Task

Raw ore randomly changes between forms until it reaches a stable (terminal) form. The transition probabilities are fixed. They are given as a matrix `m` of non-negative integers, at most 10×10, where `m[i][j]` counts how often state `i` was seen going to state `j`. A row of all zeros is a terminal state. The ore starts in state 0. Every state is guaranteed to have a path to a terminal state.

Write `solution(m)` that returns the exact probability of ending in each terminal state, in state order. The result is an int array: one numerator per terminal state, followed by the common denominator, with the fraction in simplest form.

## Example

```
[0,1,0,0,0,1]   s0 goes to s1 or s5 with equal probability
[4,0,0,3,2,0]   s1 goes to s0, s3 or s4
[0,0,0,0,0,0]   s2 is terminal (never reached)
[0,0,0,0,0,0]   s3 is terminal
[0,0,0,0,0,0]   s4 is terminal
[0,0,0,0,0,0]   s5 is terminal
```

The probabilities are s2 = 0, s3 = 3/14, s4 = 1/7, s5 = 9/14. With a common denominator the answer is `[0, 3, 2, 9, 14]`.

A second example: `[[0,2,1,0,0],[0,0,0,3,4],[0,0,0,0,0],[0,0,0,0,0],[0,0,0,0,0]]` gives `[7, 6, 8, 21]`.

## Solution

An absorbing Markov chain. With `Q` the transient-to-transient matrix and `R` the transient-to-absorbing matrix, the absorption probabilities are the first row of `(I - Q)^-1 * R`. The code does this with exact rational arithmetic (a `Rational` helper backed by `BigInteger`), then scales to a common denominator. Extra tests cover the degenerate cases: an empty matrix, a single state, and a start state that is already terminal.

## Sources

Paraphrased from the published statement in
[DainisGorbunovs/foobar](https://github.com/DainisGorbunovs/foobar/tree/master/tasks/doomsday_fuel).
Background: [Absorbing Markov chain](https://en.wikipedia.org/wiki/Absorbing_Markov_chain).
