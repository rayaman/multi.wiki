# Actors

An **actor** is any object with an `Act()` method that is scheduled in a processor's Mainloop. Actors are the unit of scheduled work in multi: loops, timers, counters, pollers.

All constructors exist on `multi` **and** on any processor (`proc:newLoop(...)` etc.). They return `(actor, err)` — `err` is non-nil only when the processor refuses creation (for example when `MaxObjects` is reached).

---

## Table of Contents

1. [Universal Actor Methods](#universal-actor-methods)
2. [Actor summary](#actor-summary)
3. [newLoop](#newloop)
4. [newTLoop](#newtloop)
5. [newAlarm](#newalarm)
6. [newStep](#newstep)
7. [newTStep](#newtstep)
8. [newEvent](#newevent)
9. [newUpdater](#newupdater)
10. [Timers & timeouts](#timers--timeouts)

---

## Universal Actor Methods

Every actor supports:

| Method | Returns | Description |
|---|---|---|
| `:Pause()` | self | Stops scheduling. The actor's `Act` is swapped for a no-op; the original is kept in `_Act`. |
| `:Resume()` | self | Restores the original `Act`. For processes, also resumes all children. |
| `:Destroy()` | self | Removes the actor from its parent's Mainloop permanently; fires `OnObjectDestroyed`. |
| `:Break()` | — | Pauses, sets `Active = nil`, fires `OnBreak`. |
| `:isPaused()` | boolean | `not Active` |
| `:isActive()` | boolean | `Active` |
| `:isDone()` | boolean | `Active ~= true` |
| `:Reset(n?)` | self | Generally an alias for `Resume()`; actor-specific where noted |
| `:setName(name)` | self | Human-readable name (`obj.Name`) |
| `:getName()` / `:getFullName()` | string | Name / full dotted path |
| `:setPriority(s)` | self | See [Priority System](Priority-System) |
| `:ResetPriority()` | self | Restore the priority captured at first `setPriority` |
| `:reallocate(processor, index?)` | self | Move the actor to another processor's Mainloop at `index` |
| `:IsAnActor()` | boolean | True when the object has an `Act` method |
| `:GetCreationTimestamp()` | string | ISO-8601 creation time (from the object's UUID v7 `UID`) |
| `OnBreak` | connection | Fires on `:Break()` |
| `OnPriorityChanged` | connection | Fires `(self, newPriority)` when `setPriority` changes a string-set priority |

Actors created via `newBase` also receive a UUID `UID` and `UPTIME` on registration.

---

## Actor summary

What fires when, during one pass of the Mainloop:

```
loop / updater ....... fire every pass (updater can skip passes)
tloop / alarm / tstep  fire when the clock has elapsed >= their interval
step ................... counter walk, one step per pass
event .................. polls task(); one-shot until Reset()
```

| Constructor | Fires | Callback signature |
|---|---|---|
| [`newLoop`](#newloop) | every pass | `function(self, elapsed, dt)` |
| [`newTLoop`](#newtloop) | every `interval` seconds | `function(self, life, dt)` |
| [`newAlarm`](#newalarm) | once, after `seconds` | `function(self, dt)` |
| [`newStep`](#newstep) | once per pass (or every `skip+1`) | `OnStep(self, pos, dt)` |
| [`newTStep`](#newtstep) | once per `interval` seconds | `OnStep(self, pos, dt)` |
| [`newEvent`](#newevent) | when the poller returns truthy | `function(self, dt)` — read `self.returns` |
| [`newUpdater`](#newupdater) | every `skip` passes | `function(self, dt)` |

---

## newLoop

Fires `OnLoop` **every scheduler pass**.

```lua
local loop = multi:newLoop(func?, notime?)
```

| Parameter | Type | Default | Description |
|---|---|---|---|
| `func` | function | nil | connected to `OnLoop` |
| `notime` | boolean | false | when true, the `elapsed` argument is always `nil` (skips clock math) |

**Callback:** `function(self, elapsed, dt)` — `elapsed` = seconds since creation.

```lua
local loop = multi:newLoop(function(self, elapsed)
    if elapsed > 5 then
        print("5 seconds!")
        self:Destroy()
    end
end)
```

> `notime = true` is a real optimization on hot loops — it skips the clock arithmetic entirely.

---

## newTLoop

A loop that fires at a fixed interval. Internally holds a `newTimer`; priority defaults to **Low**.

```lua
local tloop = multi:newTLoop(func?, interval?)   -- interval in seconds, default 0
```

**Callback:** `function(self, life, dt)` — `life` is the tick counter (1-based).

| Method | Description |
|---|---|
| `:Set(n)` | change the interval |
| `:Pause()` / `:Resume()` | also pause/resume the internal timer (paused time is not counted) |

```lua
multi:newTLoop(function(self, ticks)
    print("Tick #" .. ticks)
    if ticks >= 10 then self:Destroy() end
end, 2)
```

---

## newAlarm

A one-shot countdown. On expiry it pauses itself (`Active = false`) and fires `OnRing`; **reset it manually** to reuse. Priority defaults to **Low**.

```lua
local alarm = multi:newAlarm(seconds?, func?)   -- default 0
```

**Callback:** `function(self, dt)`.

| Method | Description |
|---|---|
| `:Reset(n?)` | optionally set a new duration, resume, restart the clock |
| `:Pause()` | freeze remaining time |
| `:Resume()` | continue from the frozen point |

```lua
local alarm = multi:newAlarm(3, function(self)
    print("3 seconds passed")
    self:Reset()      -- fire again in 3s; Reset(5) → 5s
end)
```

---

## newStep

A parallel-safe counter: think `for i = start, endAt, count do` — but stepping once per scheduler pass (or every `skip+1` passes).

```lua
local step = multi:newStep(start?, endAt?, count?, skip?)
-- defaults: start=1, endAt=math.huge, count=1, skip=0
```

- Counts *down* automatically when `start > endAt`.
- `skip` inserts dead passes between steps (`skip=1` → runs every other pass).

**Connections:**

| Connection | Fires | Arguments |
|---|---|---|
| `OnStart` | when position equals `start` | `(self)` |
| `OnStep` | every executed step | `(self, pos, dt)` |
| `OnEnd` | when the previous position hit `endAt` (then position is restored to `start` and the step pauses) | `(self)` |

**Methods:** `:Update(start?, endAt?, count?, skip?)` (re-parameterizes and resumes), `:Count(n)`, `:Break()` (hard stop, `Active = nil`).

```lua
multi:newStep(1, 5):OnStep(function(self, pos) print("Step", pos) end)
             :OnEnd(function(self) self:Destroy() end)
```

---

## newTStep

`newStep` advanced by **time** instead of passes. Wraps `newStep`, changes the type to `tstep`, priority **Low**.

```lua
local tstep = multi:newTStep(start?, endAt?, count?, interval?)  -- interval default 1s
```

Adds `:Set(n)` (interval) and `:Reset(n?)` (restart clock, optionally new interval). `:Update(start, endAt, count, set)` resets position and clock.

```lua
-- 1 … 10, one value per second
multi:newTStep(1, 10, 1, 1):OnStep(function(self, pos) print(pos) end)
```

---

## newEvent

Polls a `task` function every pass; when it returns a truthy value the event pauses itself, stores the value in `self.returns`, fires `OnEvent`, and **stays done** until `:Reset()`/`:Resume()`.

```lua
local ev = multi:newEvent(task?, handler?)
```

**Callback:** `function(self, dt)`; read the trigger value from `self.returns`. `:SetTask(func)` replaces the poller.

> Known quirk: `newEvent` calls `setPriority("core")` on the *creating object* rather than on the event itself — and since `setPriority` is a no-op on processors, the call currently does nothing. Set the event's priority explicitly if you need it.

```lua
local flag = false
multi:newEvent(function() return flag end, function(self)
    print("flag became", self.returns)
end)
-- later, somewhere else: flag = "ready"
```

---

## newUpdater

Frame-skip loop: fires `OnUpdate` once every `skip` passes. (Historically a poor-man's priority; prefer the real [priority system](Priority-System) unless you want zero scheduler overhead.)

```lua
local up = multi:newUpdater(skip?, handler?)   -- skip default 1 (every pass)
```

`:SetSkip(n)` changes the cadence.

---

## Timers & timeouts

### newTimer

A plain stopwatch object (not an actor; created via `:create` bookkeeping only).

```lua
local t = multi:newTimer()
t:Start()            -- (re)start; alias :Reset()
print(t:Get())       -- elapsed seconds (respects pause)
t:Pause(); t:Resume()
print(t:isPaused())
```

Paused intervals are excluded from `Get()` — a timer paused after 1 s and resumed 1 s later reports 2 s, not 3 s.

### SetTime / ResolveTimer (actor timeouts)

Any actor can be given a deadline. `SetTime` spawns a hidden `timemaster` actor that watches a timer; if the deadline passes without resolution, the *actor* is paused and `OnTimedOut` fires. Resolving fires `OnTimerResolved` and also pauses the actor (the timemaster destroys itself).

```lua
local loop = multi:newLoop(function(self)
    if done() then self:ResolveTimer("success") end
end)

loop:SetTime(3)                       -- default 3 if n omitted
loop.OnTimedOut(function(self, dt) print("too slow") end)
loop.OnTimerResolved(function(self, ...) print("resolved", ...) end)
```

| Connection | Fires |
|---|---|
| `OnTimedOut` | `(actor, dt)` when the deadline expires |
| `OnTimerResolved` | `(actor, ...)` with the varargs of `ResolveTimer` |

### setTimeout

Fire-and-forget delay implemented as a thread:

```lua
multi.setTimeout(function() print("later") end, 2)   -- 2 seconds
```

### newTimeout

A connection factory built on an alarm: the returned connection fires once `timeout` seconds later with a `multi.TIMEOUT`-typed payload, and the underlying alarm destroys itself on ringing.

```lua
local conn = multi:newTimeout(5)
conn(function(payload)
    -- payload.Type == multi.TIMEOUT
end)
```

Prefer `thread.hold(cond, {sleep=n})` / `multi.isTimeout` for new code; `newTimeout` is retained for compatibility.

### multi.timer (stopwatch a call)

```lua
local elapsed, ret1, ret2 = multi.timer(someFunc, arg1, arg2)
```

---

## See also

- [Connections](Connections) — how actor callbacks are wired
- [Priority System](Priority-System) — controlling how often an actor runs
- [Threading](Threading) — when an actor isn't enough
- [Quick Reference](Quick-Reference)
