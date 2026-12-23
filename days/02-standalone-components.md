# Day 2 — Standalone components

**Category:** Angular / RxJS

**Goal:** Build without NgModules. Use `bootstrapApplication()` and lazy-load standalone routes.

**Study:** [Standalone components](https://angular.dev/guide/standalone-components)

## Question

How do you bootstrap a standalone Angular app and lazy-load a route without NgModules?

## Answer

Mark components, pipes, and directives with `standalone: true` (default in recent Angular). Import their dependencies in the `imports` array. Bootstrap with `bootstrapApplication(AppComponent, { providers: [...] })` instead of `platformBrowserDynamic().bootstrapModule()`.

Lazy routes use `loadComponent` (or `loadChildren` for a route config factory) so the feature chunk loads on navigation. No feature NgModule is required.

## Code

```ts
import { bootstrapApplication } from '@angular/platform-browser';
import { provideRouter, Routes } from '@angular/router';
import { AppComponent } from './app.component';

const routes: Routes = [
  {
    path: 'dashboard',
    loadComponent: () =>
      import('./dashboard/dashboard.component').then((m) => m.DashboardComponent),
  },
];

bootstrapApplication(AppComponent, {
  providers: [provideRouter(routes)],
});
```

## More questions
