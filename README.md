# plugin-sys-lab

A small, typed plugin runtime. You define an environment (`TEnv`). `PluginDriver` registers plugins, orders them, and runs lifecycle hooks. A throw inside one plugin is logged and does not stop the others.

The package is private (`plugin-sys-lab`). The public entry is `src/index.ts`.

## Layout

```text
src/
  core/PluginBase.ts      # plugin instance + definePlugin()
  core/PluginDriver.ts    # register, order, dispatch
  types/index.ts          # public types
  utils/logger.ts         # internal logger, prefix [PluginCore]
  index.ts                # public exports
example/                  # browser demo (Vite root)
docs/                     # longer notes; some still describe an older API
```

`pnpm dev` starts the example. `pnpm test` runs Vitest against `src/**/*.test.ts`.

## Exports

```ts
import { definePlugin, PluginBase, PluginDriver } from "./src";
import type {
  PluginOption,
  PluginBaseInterface,
  PluginDriverOptions,
  LifecycleHookName,
  RenderHookName,
} from "./src";
```

## Define a plugin

`definePlugin` takes the plugin name and a factory. The factory can close over private state. The name is the first argument, not a field on the returned object.

```ts
import { definePlugin } from "./src";

type AppEnv = { count: number };

const counter = definePlugin<AppEnv>("counter", () => {
  let ticks = 0;
  return {
    priority: 10,          // higher runs earlier; default 0
    dependencies: ["log"], // these plugins run first
    initialize(env) {
      env.count = 0;
    },
    initializeEventListener() {
      const id = setInterval(() => ticks++, 1000);
      return () => clearInterval(id); // stored and called on destroy
    },
    render(env) {
      env.count += 1;
    },
    destroy() {
      ticks = 0;
    },
  };
});
```

`initialize` on the instance also runs `initializeEventListener`. If that hook returns a function, it is added to an internal `destroyList` and invoked before `destroy` on unregister, re-register, or `hookDestroy`. A cleanup that throws is logged and the rest still run.

## Drive it

```ts
const env: AppEnv = { count: 0 };
const driver = new PluginDriver(env, {
  debugMode: false,  // when true, registration and bail-out are logged
  sequential: false, // when true, hookRender awaits plugins one by one
});

driver.batchRegister([counter]);
// or: driver.register(counter.name, counter);

driver.hookInitialize();
await driver.hookRender("renderBefore");
await driver.hookRender("render");
await driver.hookRender("renderAfter");
driver.hookDestroy();

driver.unregister("counter"); // destroys that plugin, then removes it
```

Pass `env` to the constructor, or assign `driver.env` later. Reading `driver.env` before it is set throws.

Registering the same name again destroys the previous instance first, then replaces it.

## Order

On every register and unregister the driver rebuilds its run list:

1. Higher `priority` comes first.
2. A topological walk then pulls each plugin's `dependencies` ahead of it.

A missing dependency is logged only when `debugMode` is on. A cycle is logged, the back edge is skipped, and both plugins still run.

## Hooks

| Hook | How it runs | Notes |
| :--- | :--- | :--- |
| `initialize` | sync, via `hookInitialize()` | Also runs `initializeEventListener` and stores its cleanup. |
| `renderBefore`, `render`, `renderAfter` | `hookRender(name)` | Parallel (`Promise.all`) by default. Sequential when `sequential: true`. |
| `destroy` | sync, via `hookDestroy()` | Runs cleanups, then the `destroy` hook. |

`return false` stops later plugins in that pass. This applies to `hookInitialize`, `hookDestroy`, sequential `hookRender`, and `hookWaterfall`. The default parallel `hookRender` ignores the return value, so bail-out does not apply there.

`hookWaterfall` walks plugins in order and threads a value through them:

```ts
const next = await driver.hookWaterfall<number>("render", 10);
// each hook is called as hook(env, data)
// undefined keeps the previous value; false stops the walk
```

Errors are caught per plugin and sent to `logger.error`. They do not reject the driver call, and the remaining plugins still run.

## Browser example

`example/src/core/Executor.ts` is a `requestAnimationFrame` loop around the same driver. `pnpm dev` loads `resize`, `click`, and `lifecycle-test` plugins. The page button calls `env.destroy()`, which stops the loop and runs `hookDestroy()`.

## Scripts

| Script | What it does |
| :--- | :--- |
| `pnpm dev` | Vite dev server, root is `example/` |
| `pnpm build` | App build (`tsc -b` and Vite) |
| `pnpm build:lib` | Emit `dist/` from `tsconfig.lib.json` |
| `pnpm test` | Vitest, single run |
| `pnpm test:coverage` | Vitest with V8 coverage |
| `pnpm lint` | ESLint |

## Docs

`docs/Overview.md`, `docs/API-Reference.md`, `docs/NodeJS-Guide.md`, and `docs/Optimization.md` go further, but parts of them still show `definePlugin(() => ({ name }))` and list priority and bail-out as future work. Those two behaviors are already in `PluginDriver`. Trust this file and `src/` when they disagree.
