# Day 5 — DI advanced

**Category:** Angular / RxJS

**Goal:** Use `InjectionToken`, `providedIn` scopes, `viewProviders`, hierarchical injectors, and lazy boundaries.

**Study:** [Angular dependency injection](https://angular.dev/guide/di)

## Question

What is an `InjectionToken`, and how do hierarchical injectors plus lazy-loaded boundaries affect which instance you get?

## Answer

`InjectionToken` creates a typed DI key when the dependency is not a class (config objects, interfaces, multi-providers). `providedIn: 'root'` registers a singleton on the root injector. Providing on a component or route creates a new instance for that injector subtree.

Lazy-loaded routes get their own injector child. A service provided in a lazy feature is not created until that feature loads, and it is not shared with other lazy features unless it is provided in root or an explicitly shared parent. `viewProviders` are visible to the component and its view children, not to projected content — useful for encapsulating state in reusable widgets.

## Code

```ts
import { InjectionToken, inject } from '@angular/core';

export interface AppConfig {
  apiBase: string;
}

export const APP_CONFIG = new InjectionToken<AppConfig>('APP_CONFIG');

export const configProvider = {
  provide: APP_CONFIG,
  useValue: { apiBase: '/api' } satisfies AppConfig,
};

export class ApiClient {
  private config = inject(APP_CONFIG);

  url(path: string) {
    return `${this.config.apiBase}${path}`;
  }
}
```

## More questions
