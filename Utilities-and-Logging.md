# Utilities and Logging

Small helpers, loggers, UUID utilities and the root-level lifecycle connections.

---

## Table of Contents

1. [Logging](#logging)
2. [Utility functions](#utility-functions)
3. [UUID v7 utilities](#uuid-v7-utilities)
4. [Special system connections](#special-system-connections)

---

## Logging

All log helpers respect the [init settings](Getting-Started#initialization) and use ANSI colors.

| Function | Gate | Format |
|---|---|---|
| `multi.print(...)` | `print=true` | `INFO:` blue |
| `multi.warn(...)` | `warn=true` | `WARNING:` yellow |
| `multi.debug(...)` | `debugging=true` | `DEBUG:` + process/task + traceback |
| `multi.error(self?, err)` | always prints; `error=true` escalates | `ERROR:` red, then `error()` + `os.exit(1)` |
| `multi.success(...)` | always | `SUCCESS:` green |

`multi.error` tolerates being called as `multi.error(msg)` or `multi.error(obj, msg)` — matching how `OnError` connections fire.

---

## Utility functions

| Function | Description |
|---|---|
| `multi.Round(n, places?)` | decimal rounding with epsilon correction |
| `multi.AlignTable(t)` | pad a 2-D table into aligned columns, return a string |
| `multi.ForEach(t, f)` | fast array iteration `f(t[i])` |
| `multi.randomString(n)` | random `[a-zA-Z0-9]` string |
| `multi.isTimeout(v)` | true when `v` is the TIMEOUT sentinel (`v.Type == multi.TIMEOUT` or the table itself) |
| `multi.setClock(f)` | swap the internal clock (e.g. `chronos.nanotime`) |
| `multi.getStats()` | per-processor snapshot: threads, tasks, connections, subscriptions |
| `multi:getChildren()` | the Mainloop array |
| `multi:getRunners()` | Mainloop minus internal (`__ignore`) actors |
| `multi:getThreads()` / `multi:getProcessors()` | thread list / all processors |
| `multi:getVersion()` | `multi.Version` |
| `multi:getPlatform()` | `"love2d"` / `"lanes"` (integration-dependent) |
| `multi:canSystemThread()` | false until an integration enables it |
| `multi:benchMark(seconds, priority?, label?)` | returns an actor with `OnBench(time, steps)` counting scheduler passes |
| `multi:enableLoadDetection()` / `multi:getLoad(loops?)` | benchmark max speed, then estimate 0–100 process load |
| `multi:endTask(TID)` | destroy a scheduled task by thread id (legacy) |
| `multi.unpack` / `multi.pack` | version-safe `table.unpack`/`table.pack` |
| `multi.setEnv(func, env)` | re-load a dumped function with a new environment |
| `multi.isolateFunction(func, env)` | `setfenv` (5.1) or dump+load (5.2+) isolation |
| `table.merge(t1, t2)` | deep merge — **adds to the `table` global!** |
| `os.getOS()` | `"windows"` / `"unix"` — **adds to `os`** |
| `os.sleep(n)` | blocking shell sleep — **avoid in library code** |

### Swapping the clock

`os.clock` does not behave identically everywhere — on Linux it does not report elapsed wall time since program start the way it does on Windows. `multi.setClock` lets you substitute a better source:

```lua
local ok, chronos = pcall(require, "chronos")
if ok then multi.setClock(chronos.nanotime) end
```

This affects every timer, alarm, `tloop` and `thread.sleep` in the library.

---

## UUID v7 utilities

Every registered object gets a UUID v7 `UID` (48-bit Unix-ms timestamp prefix, version nibble `7`).

```lua
local id = multi.generate_uuid7()       -- "01937f3e-2c10-7a4b-9c2d-1f2e3d4c5b6a"

local info = multi.extract_uuid7_timestamp(id)
-- info.milliseconds, info.seconds, info.date ("YYYY-MM-DD HH:MM:SS"), info.iso8601

local created = someActor:GetCreationTimestamp()   -- iso8601
```

Timestamps are second-resolution × 1000 (the sub-second component is zero) — fine for ordering and provenance, not for precise timing.

---

## Special system connections

Root-level lifecycle connections:

| Connection | Fires |
|---|---|
| `multi.OnObjectCreated` | `(obj, parent)` from `multi:create` (and per-processor for children) |
| `multi.OnObjectDestroyed` | `(obj, parent)` when an actor/process is destroyed |
| `multi.OnLoad` | once before the first scheduler pass (also on first thread creation) |
| `multi.OnPreLoad` | at runner start and on the first `uManager` |
| `multi.OnError` | global error sink |
| `multi.OnExit` | when `os.exit()` is called (multi wraps `os.exit`) |
| `multi.settingsHook` | on every `init(settings)` |
| `multi.enableOptimization` | when `findopt` is active, at init |
| `multi.optConn` | optimization hints feed here; `multi:getOptimizationStats()` returns the collected list |

```lua
multi.OnExit(function(code) print("bye", code) end)
multi.OnObjectCreated(function(obj) print("created", obj.Type) end)
```

---

## See also

- [Core Concepts](Core-Concepts#the-type-system) — `registerType`, `isMulitObj`, destroyed objects
- [Advanced Patterns](Advanced-Patterns#performance--tuning) — using the benchmark and load helpers
