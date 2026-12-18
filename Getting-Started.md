# Getting Started

## Installing

Multi is **pure Lua** (only the optional integrations need C libraries). Two ways to install:

**From luarocks:**

```
luarocks install multi
```

**From source:** copy the `multi` folder into your project (or anywhere on your Lua path).

Then make sure the package is findable. Because multi is a folder module with an `init.lua`, you may need:

```lua
package.path = "?/init.lua;?.lua;" .. package.path
local multi, thread = require("multi"):init()
```

> Requiring multi does not force globals on you — `init()` returns the `multi` and `thread` namespaces, which you can keep local.

### Optional dependencies

| Dependency | Install | Enables |
|---|---|---|
| [LÖVE 2D](https://love2d.org/) | game engine | OS system threads via `love.thread`, threaded queues/tables/job queues |
| [Lanes](https://github.com/LuaLanes/lanes) | `luarocks install lanes` | OS system threads via Linda objects (console Lua) |
| [chronos](https://github.com/ldrumm/chronos) | `luarocks install chronos` | high-precision clock + time-based priority management |
| [lovr](https://lovr.org/) | game framework | experimental system threading |

Without any dependency the core library — actors, connections, coroutine threads, processors — works everywhere.

---

## Initialization

```lua
local multi, thread = require("multi"):init({
    print     = false,   -- enables multi.print()   (INFO, blue)
    warn      = false,   -- enables multi.warn()    (WARNING, yellow)
    debugging = false,   -- enables multi.debug() + loads the debug manager
    error     = false,   -- if true, runtime errors hard-crash (error() + exit)
    priority  = false,   -- makes mainloop()/uManager priority-aware
    findopt   = false,   -- enables optimization-hint detection
})
```

- `init()` is **idempotent** — later calls just return the cached `multi` and `thread`. Settings apply on the first call.
- The table you pass is stored as `multi.defaultSettings` and is propagated verbatim into system threads by the integrations.
- `multi.settingsHook` fires with the settings table on every `init(settings)` call — useful for integration modules.

### Enabling system threads

```lua
local multi, thread = require("multi"):init()

-- auto-pick the best backend: love → lanes → pseudo
local GLOBAL, THREAD = require("multi.integration.threading"):init()
```

Or require a specific manager directly:

```lua
GLOBAL, THREAD = require("multi.integration.loveManager"):init()   -- inside LÖVE
GLOBAL, THREAD = require("multi.integration.lanesManager"):init()  -- console Lua + lanes
require("multi.integration.luvitManager")                          -- luvit
```

After that, `multi:newSystemThread(...)` and the rest of the system-threading API exist everywhere — including inside other threads. See [System Threading](System-Threading).

---

## Runners: how multi gets CPU time

Multi needs someone to call it. There are three entry points:

| Runner | Description |
|---|---|
| `multi:mainloop()` | Blocking round-robin runner. Loops internally until `multi.Stop()`. With `init{priority=true}` this is automatically the priority-aware variant. |
| `multi:uManager(dt?)` | Runs **one pass** over the Mainloop and thread handler. Use it inside an existing loop (game engines, web frameworks). |
| `multi.Stop()` | Ends `mainloop()`. |

Notes:

- Calling `mainloop()` while already running returns `nil, "Already Running!"` — don't nest it.
- `multi.OnPreLoad` fires once at runner start; `multi.OnLoad` fires once just before the first iteration.
- The first `uManager()` call performs the same one-time setup, then swaps itself for a leaner fast path.

### Embedding in an existing loop

If your host already has a loop (e.g. LÖVE's `love.update`), drive multi manually:

```lua
function love.update(dt)
    multi:uManager(dt)
end
```

---

## Your first program

```lua
package.path = "?/init.lua;?.lua;" .. package.path
local multi, thread = require("multi"):init()

-- An actor that fires every scheduler pass
multi:newLoop(function(self, elapsed, dt)
    -- runs as fast as the loop allows
end)

-- An actor that fires every 0.3 seconds
multi:newTLoop(function(self, ticks, dt)
    print("Tick", ticks)
    if ticks >= 3 then
        self:Destroy()
        multi.Stop()          -- exits the mainloop
    end
end, 0.3)

-- A coroutine thread
multi:newThread("Greeter", function()
    while true do
        print("Hello")
        thread.sleep(0.1)     -- yields; other tasks run
    end
end)

multi:mainloop()              -- blocks until multi.Stop()
```

The same idea expressed with a **threaded function** and a **connection**:

```lua
local multi, thread = require("multi"):init()

local add = thread:newFunction(function(a, b)
    thread.sleep(0.1)          -- pretend this is slow work
    return a + b
end)

add(2, 3):connect(function(result)
    print(result)              -- 5, printed when the thread finishes
    multi.Stop()
end)

multi:mainloop()
```

And with a **real OS thread** (requires an integration):

```lua
local multi, thread = require("multi"):init()
local GLOBAL, THREAD = require("multi.integration.threading"):init()

multi:newSystemThread("Compute", function(payload)
    local result = heavy(payload)      -- true CPU parallelism
    THREAD.sleep(0.1)
    return result
end, data):OnDeath(function(result)
    print("got", result)
end)

multi:mainloop()
```

---

## Running the tests

```
lua tests/multi_test.lua      # core library tests (no dependencies)
lua tests/threadtests.lua     # coroutine threading tests
lua tests/lanes_test.lua      # system threading tests (requires lanes)
```

The suite is dependency-free for the core tests and uses a tiny built-in runner with colored ✓/✗ output. See [Contributing](Contributing) for details.

---

## Where to go next

- New to the library → [Core Concepts](Core-Concepts), then [Actors](Actors) and [Connections](Connections)
- Need concurrency → [Threading](Threading), then [System Threading](System-Threading)
- Structuring a bigger app → [Processors and Services](Processors-and-Services), [Advanced Patterns](Advanced-Patterns)
- Just need the spelling of a method → [Quick Reference](Quick-Reference)
