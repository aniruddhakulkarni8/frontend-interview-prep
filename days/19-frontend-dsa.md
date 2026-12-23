# Day 19 — Frontend-specific DSA

**Category:** DSA

**Goal:** Debounce/throttle from scratch. Event emitter. LRU cache. `Promise.all` clone.

## Question

Implement `debounce` and a simple LRU cache. When would you use each in a UI?

## Answer

**Debounce** delays invoking a function until calls have stopped for `wait` ms — search boxes, resize handlers. **Throttle** caps how often a function runs during continuous events — scroll analytics.

**LRU cache** evicts the least recently used entry when capacity is full. Use it for in-memory API response caches or computed layout results with a fixed budget.

## Code

```ts
function debounce<T extends (...args: unknown[]) => void>(fn: T, wait: number) {
  let timer: ReturnType<typeof setTimeout> | undefined;
  return (...args: Parameters<T>) => {
    clearTimeout(timer);
    timer = setTimeout(() => fn(...args), wait);
  };
}

class LRUCache<K, V> {
  private map = new Map<K, V>();
  constructor(private capacity: number) {}

  get(key: K): V | undefined {
    if (!this.map.has(key)) return undefined;
    const value = this.map.get(key)!;
    this.map.delete(key);
    this.map.set(key, value);
    return value;
  }

  set(key: K, value: V): void {
    if (this.map.has(key)) this.map.delete(key);
    this.map.set(key, value);
    if (this.map.size > this.capacity) {
      const oldest = this.map.keys().next().value as K;
      this.map.delete(oldest);
    }
  }
}
```

## More questions
