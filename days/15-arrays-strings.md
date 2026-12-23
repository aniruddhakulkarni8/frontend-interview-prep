# Day 15 — Arrays and strings

**Category:** DSA

**Goal:** Two pointers, sliding window, frequency maps. Practice 5 easy/medium problems.

**Study:** [LeetCode JavaScript tag](https://leetcode.com/tag/javascript)

## Question

How do you find the length of the longest substring without repeating characters?

## Answer

Use a sliding window with two indices and a map (or set) of characters in the current window. Move the right pointer forward. When you see a duplicate, advance the left pointer past the previous occurrence. Track the max window size. Time O(n), space O(min(n, alphabet)).

## Code

```ts
function lengthOfLongestSubstring(s: string): number {
  const last = new Map<string, number>();
  let left = 0;
  let best = 0;

  for (let right = 0; right < s.length; right++) {
    const ch = s[right];
    if (last.has(ch) && last.get(ch)! >= left) {
      left = last.get(ch)! + 1;
    }
    last.set(ch, right);
    best = Math.max(best, right - left + 1);
  }
  return best;
}
```

## More questions
