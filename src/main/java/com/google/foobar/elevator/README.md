# Elevator Maintenance (Level 2)

## Task

Elevator versions are strings of up to three dot-separated integers: `major`, optional `minor`, optional `revision` (for example `1`, `1.0`, `1.0.12`). A revision always comes with a minor number. Major `0` marks a pre-release.

Write a function that takes a list of version strings and returns it sorted ascending by major, then minor, then revision. The list has 1 to 100 elements.

If two versions are numerically equal but one has more parts, the one with fewer parts comes first: `["1", "1.0", "1.0.0"]`. Numbers compare as integers, so `1.2` comes before `1.11`.

The original statement asks for `answer(l)`; the newer stubs use `solution(l)`. The entry point here is `Elevator.solution`.

## Examples

| Input | Output |
| --- | --- |
| `["1.1.2", "1.0", "1.3.3", "1.0.12", "1.0.2"]` | `["1.0", "1.0.2", "1.0.12", "1.1.2", "1.3.3"]` |
| `["1.11", "2.0.0", "1.2", "2", "0.1", "1.2.1", "1.1.1", "2.0"]` | `["0.1", "1.1.1", "1.2", "1.2.1", "1.11", "2", "2.0", "2.0.0"]` |

## Solution

Parses each version into three optional integers and sorts with a comparator. A missing part sorts before a present one, which gives the "fewer parts first" rule.

## Sources

Paraphrased from the published statement in
[DainisGorbunovs/foobar](https://github.com/DainisGorbunovs/foobar/tree/master/tasks/elevator_maintenance).
