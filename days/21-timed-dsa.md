# Day 21 — Timed DSA practice (day 2 of 2)

**Category:** Review / Hands-on

**Goal:** Second timed set. Focus on explaining complexity before writing code.

## Mock prompt set

1. Product of array except self.
2. Longest consecutive sequence (set).
3. Clone graph.
4. Lowest common ancestor in a BST.
5. Search in rotated sorted array.
6. Top K frequent elements.
7. Implement throttle.
8. EventEmitter (`on` / `emit` / `off`).
9. Flatten nested object keys (`a.b.c`).
10. Retry a promise N times with backoff.

## Worked sample

**Prompt:** EventEmitter (`on` / `emit` / `off`).

**Spoken approach:** Map event name → list of handlers. `on` pushes, `off` filters, `emit` calls a copy of the list so handlers can unsubscribe safely during emit.

## Code

```ts
type Handler = (...args: unknown[]) => void;

class EventEmitter {
  private events = new Map<string, Handler[]>();

  on(event: string, handler: Handler) {
    const list = this.events.get(event) ?? [];
    list.push(handler);
    this.events.set(event, list);
  }

  off(event: string, handler: Handler) {
    const list = this.events.get(event);
    if (!list) return;
    this.events.set(
      event,
      list.filter((h) => h !== handler),
    );
  }

  emit(event: string, ...args: unknown[]) {
    const list = this.events.get(event) ?? [];
    for (const handler of [...list]) handler(...args);
  }
}
```

## More questions
