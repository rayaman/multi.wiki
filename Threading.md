# Threading

This page covers **coroutine threads** — the cooperative threads that run inside one Lua state, interleaved with all the actors in the same scheduler. For real OS-level threads see [System Threading](System-Threading).

```
        thread handler (one per processor)
   ┌──────────────────────────────────────────────────┐
   │  start queue ──resume(func, ...args)──► running  │
   │                                            │     │
   │        for each thread: dispatch on coroutine status
   │                            │                    │
   │        t_hold : poll fn (interval)              │
   │        t_sleep: clock >= sec                    │
   │        t_holdF: fn or deadline                  │
   │        t_skip : cycles == n                     │
   │        t_holdW: fn or cycles                    │
   │        t_yield: always                          │
   │                            │                    │
   │                 resume(co, returns…) ───────────┘
   └──────────────────────────────────────────────────┘
```

---

## Table of Contents

1. [Coroutine threads](#coroutine-threads)
   - [newThread](#newthread) · [Pause / Resume / Kill](#thread-control-pause--resume--kill) · [newISOThread](#newisothread)
2. [Yield primitives](#yield-primitives)
   - [sleep](#threadsleepn) · [hold](#threadholdn-opt) · [yield / skip](#threadyield--threadskip) · [holdFor / holdWithin](#threadholdfor--threadholdwithin) · [chain](#threadchain) · [Holding on a connection](#holding-on-a-connection)
3. [Thread utilities](#thread-utilities)
4. [Threaded functions (TFunc)](#threaded-functions-tfunc)

---

## Coroutine threads

Threads are coroutines driven by the thread handler of a processor — or of the global `Global_Thread_Manager` when created on `multi`. They interleave with all actors in the same scheduler.

### newThread

```lua
local th = multi:newThread(name?, func, ...)
-- name may be omitted (auto "UnnamedThread_xxxx"); func may take the name slot
```

Arguments after `func` are passed to the function on its first resume.

**Thread object members:**

| Member | Description |
|---|---|
| `th.Name`, `th.Type` (`"thread"`), `th.TID` | identity |
| `th.OnError` | fires `(self, err)` on runtime error (protected, one-shot connection) |
| `th.OnDeath` | fires with the function's return values when it ends normally (also on kill) |
| `th:getName()` / `th:isPaused()` | accessors |
| `th:GetCreationTimestamp()` | ISO time from the thread's UID |

### Thread control: Pause / Resume / Kill

`th:Pause()`, `th:Resume()`, `th:Kill()`, `th:Sleep(n)`, `th:Hold(n, opt)` are **requests** — they are queued and executed *at the thread's next yield point* (`thread.request`). A well-behaved thread cooperates; a thread that never yields never notices.

```lua
local th = multi:newThread("Worker", function()
    while true do
        work()
        thread.yield()          -- control point: Pause/Kill take effect here
    end
end)

th:Pause()     -- parks at next yield until Resume
th:Resume()
th:Kill()      -- == Destroy: raises inside the thread → OnDeath("Thread Killed!")
```

As of 16.3.0, `thread.kill(msg)` accepts an optional message; if omitted the default is `thread killed!`.

### newISOThread

A thread whose function is re-loaded into an isolated environment — no access to the defining chunk's upvalues or globals. `thread` and `multi` are auto-injected into `env` if absent.

```lua
local a = "outer"
multi:newISOThread("ISO", function()
    print(a)                 -- nil! upvalues stripped
    thread.sleep(1)
end, { print = print })       -- explicitly expose what you need
```

> On Lua 5.2+/LuaJIT isolation works via `string.dump` + `load`; closures with upvalues cannot cross that boundary.

---

## Yield primitives

These are called **inside** thread bodies. Every one of them first flushes pending cross-thread requests (`thread._Requests`).

### `thread.sleep(n)`

Park for `n` seconds (default 1). Returns after the wall clock passes; nothing else about the program is delayed.

### `thread.hold(n, opt?)`

The universal wait. `n` may be:

| `n` is… | Behavior |
|---|---|
| function | poll it (each pass, or every `opt.interval` seconds); resume when it returns truthy, **forwarding its return values** as the result of `hold` |
| connection | wait for one `Fire`; result = the fired args |
| object with `:Hold()` | delegate (threaded queues/tables/job queues implement this) |
| number | same as `thread.sleep(n)` (options ignored) |

`opt` table (only meaningful with a function/connection):

| Key | Meaning |
|---|---|
| `interval` | min seconds between polls |
| `sleep` | deadline in seconds → on expiry resume with `(nil, multi.TIMEOUT)` |
| `cycles` | deadline in passes → TIMEOUT like above |
| `skip` | wait `n` passes then resume (no timeout value) |

On a *successful* hold the condition function's return values become `hold`'s return values, which is how results flow back:

```lua
local value = thread.hold(function()
    if dataReady() then return payload end     -- payload returned by hold
end)
```

**`multi.NIL`:** a hold that returns literally `nil` as its first value would be indistinguishable from "not ready". Return `multi.NIL` instead to force a null through; consumers detect it and the hold yields `nil` to you. Never use `multi.NIL` outside hold-style methods.

**Timeout detection:**

```lua
local ok, why = thread.hold(cond, { sleep = 5 })
if multi.isTimeout(why) then print("timed out") end
```

### `thread.yield()` / `thread.skip(n)`

- `thread.yield()` — hand control back for exactly one handler pass.
- `thread.skip(n)` — resume after `n` passes (default 1).

### `thread.holdFor(sec, cond?)` / `thread.holdWithin(cycles, cond?)`

Legacy spellings of `hold(cond, {sleep=sec})` and `hold(cond, {cycles=cycles})`. With no condition they behave as sleep / skip.

### `thread.chain(...)`

Sequentially `hold` on each argument in order — a tiny sequencer:

```lua
thread.chain(
    function() return phase1Done() end,
    startSignalConn,
    function() return phase3Done() end
)
print("all phases complete, in order")
```

### Holding on a connection

```lua
local conn = multi:newConnection()
multi:newThread("Waiter", function()
    local a, b = thread.hold(conn)      -- resumes with Fire args
    print(a, b)
end)
conn:Fire("hello", 42)
```

Equivalent sugar from the connection side: `conn:Hold()` (used inside threads).

---

## Thread utilities

| Function | Description |
|---|---|
| `thread.isThread()` | true when running inside a coroutine thread |
| `thread.getRunningThread()` | the thread object owning the current coroutine (`nil` outside) |
| `thread.set(k, v)` / `thread.get(k)` | shared `multi.GlobalVariables` blackboard (coroutine threads only) |
| `thread.waitFor(k)` | hold until `thread.get(k) ~= nil`, then return it |
| `thread.pushStatus(...)` | fire the current thread's `OnStatus` (see TFunc) |
| `thread.defer(fn)` | run `fn(th)` when the current thread dies **or** errors (cleanup hook) |
| `thread.request(th, cmd, ...)` | queue a command (`exec`, `kill`, …) on another thread |
| `thread.exec(fn)` | run `fn()` at the next control point of the current thread |
| `thread.getCores()` | physical core count (detected at load) |
| `thread.kill(msg)` | raise inside the current thread (kills it) |
| `multi.hold(cond, opt?)` | **outside** any thread: spins `uManager` internally until the condition resolves, then returns its values. Pauses/resumes the current task around the spin. |

---

## Threaded functions (TFunc)

A TFunc is a reusable callable that runs its body on a fresh thread per call. It is the bridge between "async" and "looks like a function".

```lua
local tfunc = thread:newFunction(func, holdme?)   -- or proc:newFunction(...)
```

### Calling

```lua
local handle = tfunc(arg1, arg2)     -- spawns a thread, returns a handle
```

While the TFunc is **paused** (`tfunc:Pause()`), calls short-circuit: `holdme` calls return `nil, "Function is paused"`; otherwise the handle's `wait()` yields that error and `connect(f)` immediately calls `f(nil, "Function is paused")`.

### The handle

| Member | Description |
|---|---|
| `handle.isTFunc` | true marker |
| `handle:wait()` | block until done; returns the function's return values. Inside a thread it uses `thread.hold`; outside it spins `uManager`. On error returns `nil, err`. |
| `handle:connect(f)` | `f(returns…)` on success / `f(nil, err)` on error; returns a protected connection if `f` is omitted |
| `handle.OnReturn` | connection: fires with return values |
| `handle.OnError` | connection: fires `(err)` |
| `handle.OnStatus` | connection: fires values pushed by `thread.pushStatus(...)` inside the body |
| `handle.getReturns()` | raw returns after completion |

TFunc object methods: `:Pause()`, `:Resume()`, `:holdMe(bool)` (toggle blocking mode), `GetCreationTimestamp()`.

### Progress reporting

```lua
local countUp = thread:newFunction(function(n)
    for i = 1, n do
        thread.sleep(0.1)
        thread.pushStatus(i, n)          -- → OnStatus(i, n)
    end
    return "done"
end)

multi:newThread("Caller", function()
    local a, b, c = countUp(5), countUp(7), countUp(9)   -- three parallel runs
    a.OnStatus(function(part, whole) print(part .. "/" .. whole) end)
    thread.hold(a.OnReturn + b.OnReturn + c.OnReturn)     -- merge of returns
    print("all done")
end)
```

### Blocking mode (`holdme`)

`holdme = true` makes the call itself block until completion — usable only where spinning is acceptable (inside threads, or top-level before a mainloop):

```lua
local fetch = thread:newFunction(function(url)
    thread.sleep(1)
    return "data:" .. url
end, true)

local data = fetch("x")      -- blocks (internally) until ready
```

### Parallel fan-out

Fire several TFuncs, then wait for all with a merged connection:

```lua
local work = thread:newFunction(function(n)
    thread.sleep(math.random())
    return n * n
end)

multi:newThread("Fan", function()
    local a, b, c = work(2), work(3), work(5)
    thread.hold(a.OnReturn + b.OnReturn + c.OnReturn)
    print(a.getReturns(), b.getReturns(), c.getReturns())   -- 4 9 25
end)
```

---

## See also

- [Processors and Services](Processors-and-Services) — where threads actually live
- [System Threading](System-Threading) — real OS threads with the same shape
- [Advanced Patterns](Advanced-Patterns#async-sequences--coordination)
