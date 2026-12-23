# Day 9 — Module Federation

**Category:** Micro FE

**Goal:** Webpack 5 Module Federation: shell + remote, dynamic remotes, shared dependencies.

**Study:** [module-federation.io](https://module-federation.io)

## Question

How does a host (shell) load a remote module with Module Federation, and what belongs in `shared`?

## Answer

The host declares remotes (name → entry URL). At runtime it loads the remote entry, then imports an exposed module (e.g. `./Dashboard`). The remote’s `exposes` map lists what other apps may import.

`shared` lists libraries that should be singletons across host and remotes — typically `react` / `@angular/core` / `rxjs` — so you do not ship multiple copies and so DI or context keeps working. Misconfigured shared deps cause duplicate Angular instances, broken injectors, or inflated bundles. Dynamic remotes resolve the remote URL at runtime (feature flags, environment) instead of hard-coding it at build time.

## Code

```js
// Host — webpack.config.js (illustrative)
new ModuleFederationPlugin({
  name: 'shell',
  remotes: {
    dashboard: 'dashboard@http://localhost:4201/remoteEntry.js',
  },
  shared: {
    '@angular/core': { singleton: true, strictVersion: true, requiredVersion: 'auto' },
    '@angular/common': { singleton: true, strictVersion: true, requiredVersion: 'auto' },
    rxjs: { singleton: true, requiredVersion: 'auto' },
  },
});

// Remote
new ModuleFederationPlugin({
  name: 'dashboard',
  filename: 'remoteEntry.js',
  exposes: {
    './Module': './src/app/dashboard/dashboard.routes.ts',
  },
  shared: {
    /* same singletons as host */
  },
});
```

## More questions
