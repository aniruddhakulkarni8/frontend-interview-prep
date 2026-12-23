# Day 16 — Objects, maps, and sets

**Category:** DSA

**Goal:** Hash maps for O(1) lookup. Grouping, deduplication, anagram detection. 5 problems.

## Question

How do you group anagrams from a list of strings?

## Answer

Anagrams share the same character multiset. Normalize each string to a key — sorted characters, or a fixed-size frequency signature — and group strings in a `Map` keyed by that signature. Sorting each string is O(k log k); a count signature is O(k) per string.

## Code

```ts
function groupAnagrams(strs: string[]): string[][] {
  const groups = new Map<string, string[]>();

  for (const s of strs) {
    const key = s.split('').sort().join('');
    const bucket = groups.get(key);
    if (bucket) bucket.push(s);
    else groups.set(key, [s]);
  }

  return [...groups.values()];
}
```

## More questions
