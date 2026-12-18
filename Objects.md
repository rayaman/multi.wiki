# Objects

> **This page has been reorganized.** Its content now lives across dedicated pages:
>
> - [Core Concepts](Core-Concepts) — what the objects are, the type system, lifecycle
> - [Actors](Actors) — loops, tloops, alarms, steps, tsteps, events, updaters, timers
> - [Connections](Connections) — event channels and composition operators
> - [Threading](Threading) — coroutine threads and threaded functions
> - [Processors and Services](Processors-and-Services) — runners, services, tasks, scheduled jobs
> - [System Threading](System-Threading) — OS threads and the integration managers
> - [Quick Reference](Quick-Reference) — one-page cheat sheet

## Object categories

multi's objects fall into four groups:

| Category | Objects | Where documented |
|---|---|---|
| **Runners** | the root process (`multi` itself), processors, the `Global_Thread_Manager` | [Processors and Services](Processors-and-Services) |
| **Actors** | `loop`, `tloop`, `alarm`, `step`, `tstep`, `event`, `updater`, `timemaster` | [Actors](Actors) |
| **Semi-actors** | threads, services, TFuncs — scheduled, but driven by a thread handler rather than the Mainloop | [Threading](Threading), [Processors and Services](Processors-and-Services) |
| **Non-actors** | connections, timers, queues/tables/job queues, proxies | [Connections](Connections), [Utilities and Logging](Utilities-and-Logging), [System Threading](System-Threading) |

An **actor** is anything with an `Act()` method that the scheduler calls; `:IsAnActor()` returns true for those. Everything created through `multi:create` shares the same lifecycle surface — `Pause()`, `Resume()`, `Destroy()`, `isPaused()`, `isActive()`, `setName()`, `GetCreationTimestamp()` — see [Universal Actor Methods](Actors#universal-actor-methods).

## Removed / renamed from older releases

The old version of this page documented APIs that no longer exist in `init.lua`. If you are migrating from an old release, this is where those things went (versions are from the [Changelog](Changelog)):

| Old | Now | Removed in |
|---|---|---|
| `multi:newProcess(file)` | `multi:newProcessor(name, opts?, priority?)` | before 1.4.0 (the changelog predates the rename) |
| `multi:newProcessor("file.lua")` (build a processor by loading a file) | create objects on a processor directly, or in a thread | 14.2.0 |
| `require("multi.all")` | `require("multi"):init()` | 12.0.0 |
| `multi:newWatcher(ns, name)` | `multi.OnObjectCreated` / `multi.debugging:getObjects()` | 14.0.0 |
| `multi:IsHeld()` / `isHeld()` | holding is internal now — use `thread.hold(...)` inside a thread | 14.2.0 |
| `multi:mainloop(settings)` / `multi:uManager(settings)` | settings moved to `require("multi"):init(settings)` | 15.2.0 |
| `event:Manager()` / `lManager()` / `cManager()` / `UManager()` | `multi:mainloop()` / `multi:uManager(dt)` | early EventManager era |

The archived files in [`oldversions/`](https://github.com/rayaman/multi/tree/master/oldversions) show what the pre-1.x API looked like, if you are digging through very old code.
