# Priority System

Priorities are weights chosen from powers of 4. They control **how often** an actor's `Act()` runs.

> Priorities matter **only** when the priority-aware runner is active: `init{priority=true}`, or a processor built with the `Priority` option. Otherwise `setPriority` is stored but has no scheduling effect.

---

## Table of Contents

1. [The weights](#the-weights)
2. [How the priority runner works](#how-the-priority-runner-works)
3. [Setting a priority](#setting-a-priority)
4. [Enabling the priority runner](#enabling-the-priority-runner)
5. [Pluggable schemes (priorityManager)](#pluggable-schemes-prioritymanager)

---

## The weights

| Constant | Value | Effective rate (priority runner) |
|---|---|---|
| `multi.Priority_Core` | 1 | every pass |
| `multi.Priority_Very_High` | 4 | 1 in 4 passes |
| `multi.Priority_High` | 16 | 1 in 16 |
| `multi.Priority_Above_Normal` | 64 | 1 in 64 |
| `multi.Priority_Normal` | 256 | default |
| `multi.Priority_Below_Normal` | 1024 | 1 in 1024 |
| `multi.Priority_Low` | 4096 | |
| `multi.Priority_Very_Low` | 16384 | |
| `multi.Priority_Idle` | 65536 | rarest |

**Higher number = runs less often.** This trips people up: "High priority" (`16`) actually runs *less* often than `Core` (`1`).

---

## How the priority runner works

On each pass `i` of a 9-step cycle, an actor runs when:

```
PList[i] % actor.Priority == 0
```

so an actor with a large weight is skipped on most passes. `multi.PriorityResolve[value]` maps a weight back to a display name.

---

## Setting a priority

```lua
actor:setPriority("high")            -- string
actor:setPriority(m.Priority_High)   -- or numeric
actor:ResetPriority()                -- restore the priority captured at first setPriority
actor.OnPriorityChanged(function(self, p) print(p) end)
```

Accepted strings (case-insensitive):

| Name | Shorthand |
|---|---|
| `core` | `c` |
| `very high` | `vh` |
| `high` | `h` |
| `above` | `a` |
| `normal` | `n` |
| `below` | `b` |
| `low` | `l` |
| `very low` | `vl` |
| `idle` | `i` |

Notes:

- `setPriority` is a **no-op on processors and non-actors**.
- The first call captures `defPriority` for `ResetPriority`.
- `newEvent` calls `setPriority("core")` on the *creating object* rather than on the event itself — which currently does nothing. Set an event's priority explicitly if you need it.

---

## Enabling the priority runner

```lua
-- globally
local multi = require("multi"):init({ priority = true })
-- now multi:mainloop() is the priority-aware variant, and uManager uses the priority fast path
```

```lua
-- or per processor
local p = multi:newProcessor("Worker", { Start = true, Attach = true, Priority = true })
```

### Cheaper alternatives when you don't want the priority runner

| Technique | Effect |
|---|---|
| `multi:newUpdater(skip)` | fire once every `skip` passes, zero scheduler overhead |
| `multi:newLoop(f, true)` | skip elapsed-time math on hot loops |
| `thread.hold(cond, {interval=0.05})` | don't poll a condition every pass |
| `proc:boost(n)` | amortize per-pass overhead for a detached processor with many cheap threads |

---

## Pluggable schemes (priorityManager)

Optional advanced scheduler:

```lua
require("multi.integration.priorityManager")
```

Requires **chronos** for the useful mode; without it, scheme registration still loads but time-based management warns.

Schemes (`multi.priorityScheme`):

| Scheme | Runner | Behavior |
|---|---|---|
| `RoundRobin` | `mainloopRef` / `uManagerRef` | default pass-per-actor |
| `PriorityBased` | `p_mainloop` / `uManagerRefP1` | static weights |
| `TimeBased` | priority runner + profiling processor | actors are *temporarily reallocated* to a profiling processor; each `Act()` is timed with `chronos.nanotime`; after `PROFILE_COUNT` samples the actor's average runtime maps to a priority bucket (0.2 ms → Core … >10 ms → Idle) and it is reallocated back |

```lua
multi:setPriorityScheme(multi.priorityScheme.TimeBased)
multi:setProfilerCount(8)      -- samples per calibration
multi:recalibrate()            -- re-profile everything currently scheduled
```

Extend with:

```lua
multi:registerScheme(name, { mainloop = …, umanager = …, condition = …, static = … })
```

The manager runs on its own `Priority Manager` processor (thread spawning and nested scheme changes are blocked there).

---

## Measuring instead of guessing

```lua
local b = multi:benchMark(3, multi.Priority_Normal, "baseline")
b.OnBench(function(time, steps) print(steps / time, "passes/sec") end)

multi:enableLoadDetection()
-- later:
local percent, steps = multi:getLoad()   -- estimated 0–100 process load
```

`multi.getStats()` returns a per-processor snapshot of threads, tasks, connections and subscriptions.

---

## See also

- [Actors](Actors) — which actors default to which priority
- [Processors and Services](Processors-and-Services) — the `Priority` option, service pacing schemes
- [Advanced Patterns](Advanced-Patterns#performance--tuning)
