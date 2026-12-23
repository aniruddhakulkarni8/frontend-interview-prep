# Day 17 — Recursion and trees

**Category:** DSA

**Goal:** DOM-like tree traversal, BFS/DFS, flatten nested arrays. Virtual DOM diffing at a conceptual level.

## Question

How do you flatten a nested number array of arbitrary depth, and how does that relate to DFS on a tree?

## Answer

Treat each nested array as a node with children. Recursively (or with an explicit stack) visit every element; when you see a number, emit it; when you see an array, dive deeper. That is depth-first traversal. BFS would use a queue and process level by level — useful for shortest path in unweighted trees and for “walk the DOM by depth.”

Virtual DOM diffing walks two trees and compares node type/keys; recursion or an explicit stack visits children the same way.

## Code

```ts
function flatten(values: unknown[]): number[] {
  const out: number[] = [];

  const walk = (node: unknown) => {
    if (Array.isArray(node)) {
      for (const child of node) walk(child);
    } else if (typeof node === 'number') {
      out.push(node);
    }
  };

  walk(values);
  return out;
}

// flatten([1, [2, [3, 4], 5]]) => [1, 2, 3, 4, 5]
```

## More questions
