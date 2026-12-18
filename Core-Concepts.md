# Core Concepts

This page explains how multi is put together: what the objects are, how the scheduler drives them, and how the type system identifies everything.

---

## Table of Contents

1. [Cooperative, not preemptive](#cooperative-not-preemptive)
2. [The vocabulary](#the-vocabulary)
3. [Architecture](#architecture)
4. [One scheduler pass](#one-scheduler-pass)
5. [Thread lifecycle](#thread-lifecycle)
6. [The type system](#the-type-system)
7. [Object lifecycle and destroyed objects](#object-lifecycle-and-destroyed-objects)
8. [Naming and identity](#naming-and-identity)

---

## Cooperative, not preemptive

Lua is single-threaded. Multi does not change that; it gives you **cooperative concurrency**: many tasks share one Lua state, and each task *voluntarily* yields control so others can run. On top of that, optional integrations add **true OS threads** with message-passing semantics — see [System Threading](System-Threading).

The practical consequence: a thread that never yields freezes everything else in its scheduler. Sprinkle `thread.yield()` / `thread.sleep()` into long loops, and use system threads when you need real CPU parallelism.

---

## The vocabulary

| Concept | Description |
|---|---|
| **Actor** | Any object scheduled in a processor's `Mainloop`. Every actor has an `Act()` method called by the scheduler (`loop`, `tloop`, `alarm`, `step`, `tstep`, `event`, `updater`, `timemaster`). |
| **Connection** | A multi-cast event channel. Producers call `:Fire(...)`, subscribers call `:Connect(func)` or the shorthand `conn(func)`. Supports operator overloads for composing pipelines. |
| **Thread** | A Lua coroutine managed by a scheduler handler. Inside a thread you call `thread.sleep`, `thread.hold`, `thread.yield` to yield. Threads have `OnError`/`OnDeath` connections. |
| **Processor** | An isolated sub-scheduler with its own actor list, thread pool, task queue and limits (`MaxThreads`, `MaxObjects`). Stop a processor and everything inside it stops. |
| **Thread Manager** | A special, always-running processor (`Global_Thread_Manager`) that hosts every thread created directly on `multi`. |
| **Priority** | A numeric weight (powers of 4) controlling how often an actor's `Act()` runs when the priority-aware runner is enabled. |
| **TFunc** | A *threaded function*: a callable object that runs its body in a thread and hands you a handle with `wait()`, `connect()`, `OnReturn`, `OnError`, `OnStatus`. |
| **System thread** | A real OS thread (LÖVE, Lanes, lovr…) created through the integration layer, communicating via `GLOBAL`, channels/Linda objects and shared threaded objects. |

---

## Architecture

```
        Host program (mainloop / uManager / love.update)
                        │
        ┌───────────────┴────────────────┐
        ▼                                ▼
┌───────────────────────────┐   ┌─────────────────────────┐
│ Root process (multi)      │   │ Global_Thread_Manager   │
│                           │   │ (always-on processor)   │
│  Mainloop — ordered list  │   │                         │
│  ┌─────────────────────┐  │   │  thread handler tick:   │
│  │ loop      tloop     │  │   │   resume due coroutines │
│  │ alarm     step      │  │   │   start queued threads  │
│  │ tstep     event     │  │   │  thread #1   thread #2  │
│  │ updater   timemaster│  │   └─────────────────────────┘
│  └─────────────────────┘  │
│  connections              │
└───────────┬───────────────┘
            │ newProcessor()
   ┌────────┴─────────┐
   ▼                  ▼
┌──────────────┐  ┌──────────────┐
│ processor A  │  │ processor B  │   own Mainloop + threads + tasks
└──────────────┘  └──────────────┘
```

Key points:

- The **root process** *is* the `multi` table (type `rootprocess`). Everything created on `multi` lives either in its `Mainloop` (actors) or in the `Global_Thread_Manager` processor (threads).
- **Processors** are mini-multi objects. They can be *attached* (a hidden `loop` actor in the parent drives them automatically) or *detached* (you call `proc.run()` yourself, often from a thread).
- The scheduler always iterates the actor list **in reverse insertion order**.

---

## One scheduler pass

```
uManager(dt) / mainloop iteration
        │
        ▼
__CurrentProcess = processor
        │
        ▼
walk Mainloop backwards (newest → oldest)
        │
        ├── actor active?  ── no ──► skipped (paused)
        │        │ yes
        │        ▼
        │   actor:Act(dt)
        ▼
thread handler tick:
   resume due coroutines,
   start queued threads
        │
        ▼
   pass complete
```

Every actor constructor exists on `multi` **and** on any processor (`proc:newLoop(...)` etc.). They return `(actor, err)` — `err` is non-nil only when the processor refuses creation (e.g. `MaxObjects` exceeded).

---

## Thread lifecycle

```
  newThread(name, func)
        │
        ▼
    [Queued]  pushed onto the processor's start queue
        │
        ▼
    [Running] handler resumes with the start args
        │   │
        │   └── yield via sleep / hold / skip / yield ──► [Waiting]
        │                                                     │
        │                            condition met / time up ─┘
        │
        ├── function returns ─────────────► [Dead]  OnDeath(returns…)
        └── runtime error ──► [Errored] ──► [Dead]  OnError(self, err)
```

Threads never block the interpreter — `thread.sleep(5)` simply parks the coroutine until 5 seconds of *wall-clock* time (`os.clock` by default, swappable via `multi.setClock`) have passed, while every other task keeps running.

---

## The type system

Multi identifies every object with a registered string type. `multi.registerType(typ, plural)` registers a type, creates the constant `multi.$<UPPER>` (underscores stripped), and records the type for tooling.

```lua
local myType = multi.registerType("myObject", "myObjects")
-- multi.$MYOBJECT == "myObject"
```

| Function | Returns | Description |
|---|---|---|
| `multi.registerType(typ, plural?)` | `typ` | Registers a type (idempotent) |
| `multi.hasType(typ)` | `typ` or `nil` | True-ish check for a registered type |
| `multi.getTypes()` | table of `{typ, plural}` | All registered types |
| `multi.isMulitObj(obj)` | boolean | True if `obj.Type` is a registered multi type |
| `obj:isType(type)` / `obj:getType()` | boolean / string | Instance type checks |

### Built-in types

| Type | Constant | Created by |
|---|---|---|
| `rootprocess` | `multi.$ROOTPROCESS` | the `multi` table itself |
| `process` | `multi.$PROCESS` | `newProcessor` |
| `loop` / `tloop` | `multi.$LOOP` / `multi.$TLOOP` | `newLoop` / `newTLoop` |
| `alarm` | `multi.$ALARM` | `newAlarm` |
| `step` / `tstep` | `multi.$STEP` / `multi.$TSTEP` | `newStep` / `newTStep` |
| `event` / `updater` | `multi.$EVENT` / `multi.$UPDATER` | `newEvent` / `newUpdater` |
| `timer` / `timemaster` | `multi.$TIMER` / `multi.$TIMEMASTER` | `newTimer` / `SetTime` |
| `thread` | `multi.$THREAD` | `newThread` |
| `connector` | `multi.$CONNECTOR` | `newConnection` |
| `function` | `multi.$FUNCTION` | `thread:newFunction` (TFunc) |
| `service` | `multi.$SERVICE` | `newService` |
| `TIMEOUT` | `multi.TIMEOUT` | timeout sentinel value |
| `NIL` | `multi.NIL` | non-nil stand-in for a `nil` first return of a hold |

---

## Object lifecycle and destroyed objects

Every object created through `multi:create` (the internal registration hook) receives:

- a UUID v7 `UID`
- an `UPTIME` value
- a `GetCreationTimestamp()` method returning an ISO-8601 string

`multi.setType(obj, multi.DestroyedObj)` converts an object into a **black hole**: its table is emptied and every metamethod (`__index`, `__call`, arithmetic, concatenation…) returns another inert stub. `tostring` yields `"destroyed"`. `multi.DestroyedObj` (alias `multi.DESTROYED`) is the sentinel. Services use this after `Destroy()`.

This design means holding a stale reference to a destroyed object is safe — you get silence instead of a crash.

---

## Naming and identity

| Method | Description |
|---|---|
| `:setName(name)` | Human-readable name (`obj.Name`) |
| `:getName()` | the name |
| `:getFullName()` | dotted path, e.g. `"parent.child"` |
| `:getType()` / `:isType(t)` | type identity |
| `:GetCreationTimestamp()` | ISO-8601 creation time from the object's UUID v7 |

Unnamed threads get an auto name of the form `UnnamedThread_xxxx` (4 random characters as of 16.3.0).

---

## Next

- [Actors](Actors) — the scheduled tasks
- [Connections](Connections) — the event system
- [Threading](Threading) — coroutines and threaded functions
- [Processors and Services](Processors-and-Services) — scoping and teardown
