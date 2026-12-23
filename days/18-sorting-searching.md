# Day 18 — Sorting and searching

**Category:** DSA

**Goal:** `Array.prototype.sort` internals awareness, binary search, merge sort ideas, complexity trade-offs.

## Question

Implement binary search on a sorted number array. When is it the wrong tool?

## Answer

Binary search repeatedly halves the search space by comparing the midpoint. It needs random access and a sorted (or monotonic) sequence. Time O(log n).

It is the wrong tool for unsorted data (sort first only if you search often enough to amortize), for linked lists (no O(1) index), and when you need all matches under complex predicates better served by scans, maps, or trees.

Note: JS `sort()` is implementation-defined (often TimSort); always pass a comparator for numbers (`(a, b) => a - b`) so you do not get lexicographic order.

## Code

```ts
function binarySearch(nums: number[], target: number): number {
  let lo = 0;
  let hi = nums.length - 1;

  while (lo <= hi) {
    const mid = (lo + hi) >>> 1;
    if (nums[mid] === target) return mid;
    if (nums[mid] < target) lo = mid + 1;
    else hi = mid - 1;
  }
  return -1;
}
```

## More questions
