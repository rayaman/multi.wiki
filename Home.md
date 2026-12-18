# multi

**Version:** 16.3.0 · **License:** MIT (Ryan Ward) · **Lua:** 5.1, 5.2, 5.3, 5.4, LuaJIT

`multi` is a cooperative multitasking library for Lua. It gives you a structured event loop, coroutine-based threads, composable event connections, timers and schedulers, isolated sub-processors — and, with optional integrations, real OS-level system threading for LÖVE 2D, Lanes, lovr and others, all behind one consistent API.

The goal is simple: provide an easy way to run many tasks side by side in Lua.

> Found an issue? Please [submit it](https://github.com/rayaman/multi/issues) — or join the [Discord](https://discord.gg/U8UspuA) for real-time help.

---

## Wiki map

### Start here

| Page | Contents |
|---|---|
| [Getting Started](Getting-Started) | Installing, requiring, init settings, runners, first program, running the tests |
| [Core Concepts](Core-Concepts) | Architecture, the scheduler, runners, the type system, object lifecycle |

### API reference

| Page | Contents |
|---|---|
| [Actors](Actors) | `newLoop`, `newTLoop`, `newAlarm`, `newStep`, `newTStep`, `newEvent`, `newUpdater`, timers and actor timeouts |
| [Connections](Connections) | Event channels, `Fire`/`Connect`, named connections, locking, composition operators (`+ * % / ..`) |
| [Threading](Threading) | Coroutine threads, yield primitives (`sleep`/`hold`/`yield`/`chain`), threaded functions (TFunc) |
| [Processors and Services](Processors-and-Services) | Sandboxed sub-schedulers, services, deferred tasks, cron-style scheduled jobs |
| [System Threading](System-Threading) | OS threads, `GLOBAL`/`THREAD`, shared queues/tables/job queues, proxies, environment managers |
| [Priority System](Priority-System) | Priority weights, the priority-aware runner, pluggable scheduling schemes |
| [Utilities and Logging](Utilities-and-Logging) | Log helpers, misc utilities, UUID v7, system-level connections |
| [Quick Reference](Quick-Reference) | One-page cheat sheet of the whole API |

### Going further

| Page | Contents |
|---|---|
| [Advanced Patterns](Advanced-Patterns) | Recipes, event pipelines, performance tuning, gotchas and pitfalls |
| [Changelog](Changelog) | Every release from `EventManager 0.0.1` up to `16.3.0` |
| [Contributing](Contributing) | Repository layout, test suite, releases and rockspecs |

---

## At a glance

```lua
local multi, thread = require("multi"):init()

-- fires every 0.3 seconds
multi:newTLoop(function(self, ticks)
    print("Tick", ticks)
    if ticks >= 3 then self:Destroy() multi.Stop() end
end, 0.3)

-- a coroutine thread
multi:newThread("Greeter", function()
    while true do
        print("Hello")
        thread.sleep(0.1)   -- yields; everything else keeps running
    end
end)

multi:mainloop()            -- blocks until multi.Stop()
```

### The vocabulary

| Concept | Description |
|---|---|
| **Actor** | Any object scheduled in a processor's Mainloop. Every actor has an `Act()` method the scheduler calls. |
| **Connection** | A multi-cast event channel. Producers `:Fire(...)`, subscribers `:Connect(func)`. Operators (`+`, `*`, `%`, `/`, `..`) compose pipelines. |
| **Thread** | A Lua coroutine managed by a thread handler. Inside it you call `thread.sleep`, `thread.hold`, `thread.yield` to yield. |
| **Processor** | An isolated sub-scheduler with its own actor list, thread pool, task queue and limits. Stop it and everything inside stops. |
| **Priority** | A numeric weight (powers of 4) controlling how often an actor runs when the priority-aware runner is enabled. |
| **TFunc** | A threaded function — a callable that runs its body in a thread and hands you `wait()`, `connect()`, `OnReturn`, `OnError`, `OnStatus`. |
| **System thread** | A real OS thread (LÖVE, Lanes, lovr…) created through an integration, communicating via `GLOBAL`, channels and Linda objects. |

Every multi object shares a common lifecycle interface: `Pause()`, `Resume()`, `Destroy()`, `isPaused()`, `isActive()`, `setPriority()`, `setName()` — see [Actors → Universal Actor Methods](Actors#universal-actor-methods).
