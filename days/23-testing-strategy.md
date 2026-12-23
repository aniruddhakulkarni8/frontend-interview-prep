# Day 23 — Testing strategy

**Category:** System design

**Goal:** Unit vs integration vs e2e. Angular Testing Library, Cypress/Playwright. Coverage philosophy.

## Question

How do you decide what to unit-test, what to cover with component tests, and what to leave to e2e?

## Answer

**Unit:** pure logic — pipes, mappers, debounce, reducers, validators. Fast, stable, many of them.

**Component / integration:** render with Testing Library, interact like a user, mock HTTP at the boundary. Assert text and roles, not private fields. Catch wiring bugs without a full browser stack.

**E2E (Playwright/Cypress):** few critical journeys — login, transfer money, pay bill. They are slow and flaky if overused; reserve them for confidence in real integration.

Coverage is a signal, not a goal: high coverage of trivial getters is waste; zero coverage of payment math is risk. Prefer testing observable behavior over implementation details.

## Code

```ts
import { render, screen } from '@testing-library/angular';
import userEvent from '@testing-library/user-event';
import { BalanceCardComponent } from './balance-card.component';

it('formats balance and emits refresh', async () => {
  const onRefresh = jasmine.createSpy('onRefresh');
  await render(BalanceCardComponent, {
    componentInputs: { amount: 1200, currency: 'USD' },
    componentOutputs: { refresh: { emit: onRefresh } as any },
  });

  expect(screen.getByText(/1,200/)).toBeTruthy();
  await userEvent.click(screen.getByRole('button', { name: /refresh/i }));
  expect(onRefresh).toHaveBeenCalled();
});
```

## More questions
