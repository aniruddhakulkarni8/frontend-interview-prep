# Day 25 — TypeScript advanced

**Category:** Angular / RxJS

**Goal:** Generics, utility types (`Partial`, `Pick`, `Omit`), type guards, discriminated unions, decorators awareness.

**Study:** [TypeScript Deep Dive](https://basarat.gitbook.io/typescript)

## Question

How do discriminated unions and type guards make API response handling safer than a loose `any`?

## Answer

A discriminated union shares a literal `type` (or `status`) field. TypeScript narrows the remaining fields when you switch on that discriminant — no unsafe casts. Type guards (`value is Foo`) teach the compiler about runtime checks. Utility types build variants: `Partial` for patches, `Pick`/`Omit` for DTOs, without duplicating shapes.

## Code

```ts
type ApiResult<T> =
  | { status: 'ok'; data: T }
  | { status: 'error'; message: string; code: number };

function isOk<T>(r: ApiResult<T>): r is { status: 'ok'; data: T } {
  return r.status === 'ok';
}

function handle(result: ApiResult<{ balance: number }>) {
  if (isOk(result)) {
    console.log(result.data.balance);
  } else {
    console.error(result.code, result.message);
  }
}

type BalancePatch = Partial<Pick<{ balance: number; currency: string }, 'balance'>>;
```

## More questions
