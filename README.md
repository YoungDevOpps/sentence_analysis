# SentenceAnalysis (pseudocode)

Pseudocode for the checkpoint exercise: read a sentence, character by character,
and determine its length, number of words, and number of vowels — including a
breakdown of how many times each vowel appears.

File: [sentence_analysis.algo](sentence_analysis.algo)

## Instructions covered

- The length of the sentence (the number of characters).
- The number of words in the sentence (words are separated by a single space).
- The number of vowels in the sentence.
- Each character is treated separately (single pass, one `FOR` loop over the string).
- The last character is the point (validated on input, and counted in the length).
- Three counters are used: `length`, `wordCount`, `vowelCount`.

## Variables

| Variable | Type | Role |
|---|---|---|
| `sentence` | STRING | the sentence entered by the user |
| `ch` | CHARACTER | current character being processed |
| `i` | INTEGER | index over `sentence` |
| `j` | INTEGER | index over `vowels` |
| `k` | INTEGER | index over `distinctVowels` / `distinctCounts` |
| `n` | INTEGER | length of `sentence` (loop bound) |
| `isValid` | BOOLEAN | becomes `TRUE` once the sentence ends with a point |
| `isVowel` | BOOLEAN | `TRUE` when `ch` is a vowel |
| `alreadySeen` | BOOLEAN | `TRUE` when `ch` has already been counted in the breakdown |
| `vowels` | ARRAY[1..6] OF CHARACTER | the reference vowel alphabet: a, e, i, o, u, y |
| `length` | INTEGER | counter — number of characters |
| `wordCount` | INTEGER | counter — number of words |
| `vowelCount` | INTEGER | counter — number of vowels |
| `distinctVowels` | ARRAY[1..6] OF CHARACTER | vowels found, in order of first appearance |
| `distinctCounts` | ARRAY[1..6] OF INTEGER | occurrence count for each entry in `distinctVowels` |
| `distinctCount` | INTEGER | number of distinct vowels found so far |

## Logic

1. **Input validation** — loop asking for a sentence until it is non-empty and its
   last character is a point.
2. **Single pass** over the sentence (`FOR i ← 1 TO n`):
   - `length` is incremented for every character (including the final point).
   - if the character is a space, `wordCount` is incremented.
   - otherwise, it's checked against the `vowels` array; if it matches, `vowelCount`
     is incremented and the per-vowel breakdown (`distinctVowels` / `distinctCounts`)
     is updated in the same pass.
3. **Display** — the three counters, followed by the per-vowel breakdown in the
   order the vowels first appeared.

## Complexity

- **Time: O(n)**, n = number of characters. The inner loops only scan the fixed-size
  `vowels` / `distinctVowels` arrays (at most 6 entries), so they run in O(1) and
  don't affect the overall linear complexity.
- **Space: O(n)** to store the sentence, plus O(1) for the counters and breakdown
  arrays (bounded by 6).

## Example

Input: `Je mange.`

```
Length of the sentence : 9
Number of words : 2
Number of vowels : 3
e : 2
a : 1
```
