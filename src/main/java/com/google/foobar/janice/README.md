# I Love Lance & Janice (Level 1)

Two minions pass coded notes about a space soap opera. Decode them.

## Task

Write `solution(s)` that takes a string and returns the decoded string.

The cipher (Atbash) replaces every lowercase letter `a..z` with its mirror in `z..a`: `a` becomes `z`, `b` becomes `y`, and so on. Every other character (uppercase letters, digits, punctuation, spaces) stays unchanged. Decoding and encoding are the same operation.

## Examples

| Input | Output |
| --- | --- |
| `wrw blf hvv ozhg mrtsg'h vkrhlwv?` | `did you see last night's episode?` |
| `Yvzs! I xzm'g yvorvev Lzmxv olhg srh qly zg gsv xlolmb!!` | `Yeah! I can't believe Lance lost his job at the colony!!` |
| `vmxibkgrlm` | `encryption` |

## Solution

Maps each lowercase character `c` to `'z' - (c - 'a')` in one pass. The solution also returns `null` for `null` input (covered by its tests).

## Sources

The task text is paraphrased from the published statement:
[leander-dsouza/Google_Foobar_2020](https://github.com/leander-dsouza/Google_Foobar_2020/tree/master/Level%201/i-love-lance-janice),
also summarised in [this Towards Data Science walkthrough](https://towardsdatascience.com/google-foobar-challenge-level-1-3487bb252780/).
