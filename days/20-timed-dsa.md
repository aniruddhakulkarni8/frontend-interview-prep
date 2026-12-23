# Day 20 — Timed DSA practice (day 1 of 2)

**Category:** Review / Hands-on

**Goal:** Mixed problems, ~20 minutes each. Explain the approach before coding.

## Mock prompt set (time yourself)

1. Two-sum with a hash map.
2. Valid parentheses with a stack.
3. Maximum subarray (Kadane).
4. Merge two sorted arrays.
5. First unique character in a string.
6. Invert a binary tree.
7. Level-order traversal (BFS).
8. Debounce implementation.
9. Deep clone a plain JSON-like object.
10. Implement `Promise.all`.

## Worked sample

**Prompt:** Implement `Promise.all`.

**Spoken approach:** Return a promise. Track results by index. Reject on first rejection. Resolve when all settle successfully. Handle empty input as resolve `[]`.

## Code

```ts
function promiseAll<T>(promises: Array<Promise<T> | T>): Promise<T[]> {
  return new Promise((resolve, reject) => {
    const input = [...promises];
    if (input.length === 0) {
      resolve([]);
      return;
    }
    const results = new Array<T>(input.length);
    let remaining = input.length;

    input.forEach((p, i) => {
      Promise.resolve(p).then(
        (value) => {
          results[i] = value;
          remaining -= 1;
          if (remaining === 0) resolve(results);
        },
        reject,
      );
    });
  });
}
```

## More questions
