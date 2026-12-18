# Connections

Connections are multi's event channels: one producer broadcasts, many subscribers listen. They are the glue between every part of the library — actor callbacks, thread signalling, TFunc results and cross-thread events are all connections.

```
   Producer                conn (connector)             Subscribers
      │                          │                          │
      ├─ conn:Fire("x", 1) ─────►│                          │
      │                          ├─────────────────────────►│ A("x", 1)
      │                          ├─────────────────────────►│ B("x", 1)
      │                          │                          │
      │                     locked? → Fire returns at once
      │                     conditional guard fails? → abort
```

---

## Table of Contents

1. [newConnection](#newconnection)
2. [Fire / Connect / Unconnect](#fire--connect--unconnect)
3. [Named connections](#named-connections)
4. [Locking](#locking)
5. [Composition operators](#composition-operators)
6. [Destroy](#destroy)
7. [Pitfalls](#pitfalls)

---

## newConnection

```lua
local conn = proc:newConnection(protect?, conditional?, kill?)
```

| Parameter | Type | Default | Description |
|---|---|---|---|
| `protect` | boolean | false | wrap each callback in `pcall`; errors route to `multi.error` instead of propagating |
| `conditional` | function | nil | **guard**: stored as `conn.conditional`, called with the `Fire` args before dispatch; if it returns falsy the whole `Fire` is skipped. It is *not* a subscriber — connect separately with `:Connect` |
| `kill` | boolean | false | one-shot: every subscriber is removed after being called (queue semantics) |

---

## Fire / Connect / Unconnect

| Member | Description |
|---|---|
| `:Fire(...)` | call every subscriber with `...`. No-op while locked or when the `conditional` guard rejects. |
| `:Connect(func, name?)` → `handle` | subscribe. Returns a handle table. Shorthand: calling the connection itself, `conn(func)`, is identical. |
| `handle:Unconnect()` | remove this subscription |
| `:Unconnect(handle)` | same, from the connection side |
| `:hasConnections()` | any subscribers? |
| `:getConnection(name)` | a callable stub for a named subscription (`stub:Fire(...)` runs just that one) |
| `:Get()` / `:getConnections()` | the internal ordered callback table |
| `:Bind(t)` | atomically swap the callback table; returns the old one. `conn:Remove()` empties it (returns old). |
| `:Hold(opt?)` | inside a thread, yield until the connection fires; returns the `Fire` args (see [Threading → Holding on a connection](Threading#holding-on-a-connection)) |
| `:Destroy()` / `:destroy()` | full teardown (see [Destroy](#destroy)) |

```lua
local onClick = multi:newConnection()
local handle = onClick:Connect(function(btn) print("clicked", btn) end)
onClick:Fire("start")          -- "clicked start"
handle:Unconnect()
onClick:Fire("start")          -- nothing
```

Subscription handles are *proxy tables*: reading unknown fields forwards to `handle.root_link` if set, so operator pipelines can stash back-references.

---

## Named connections

```lua
local h = conn:Connect(myFunc, "bob")
conn:getConnection("bob"):Fire(1, 2)   -- fire only bob
```

Unnamed subscriptions get auto names `Conn_<12-char-ref>`; a 24-char random `ref` is always available on the handle.

---

## Locking

```lua
conn:Lock()          -- Fire becomes a no-op
conn:Unlock()

conn:Lock(handle)    -- temporarily silence ONE subscriber
conn:Unlock(handle)  -- (used internally by AND gates)
```

> `:Fire` on a locked connection **silently** does nothing. Pair `Lock`/`Unlock` inside `pcall` when in doubt.

---

## Composition operators

Connections overload Lua operators to build event pipelines. Every operator creates a **child connection** owned by the parent, so `Destroy()` cascades.

| Expression | Name | Behavior |
|---|---|---|
| `a + b` | **OR** | new conn fires whenever *either* fires (args forwarded) |
| `a * b` | **AND** | fires only after **all** chained sources have fired once (then resets). Chaining `a * b * c` counts up to 3. |
| `f % conn` | **MAP** | new conn fires with `f(...)` results. `conn % f` maps *in place* across all existing subs and re-wires new ones. |
| `f / conn` | **FILTER** | `f` must return a truthy guard as its first value; remaining return values are forwarded |
| `f .. conn` | **GATE** | new conn fires (and forwards to `conn`) only when `f(...)` returns `true` |
| `conn .. f` | **SPLIT/COND** | calls `f` alongside forwarding to `conn`; once `f` returns truthy, subsequent emissions are gated by `f` |
| `-conn` | **RAW MOUNT** | re-binds existing callbacks raw (advanced; used by internal tooling) |
| `multi.forwardConnection(src, dst)` | forward | `src(...)` → `dst:Fire(...)`; returns the subscription handle (as of 16.3.0, the link to the source connection, for cleanup) |

### Examples

```lua
-- AND: wait until both players are ready
local both = playerA.OnReady * playerB.OnReady
both(function() startMatch() end)

-- OR: either button fired
local anyKey = keyA.OnPress + keyB.OnPress
anyKey(function() playSound() end)

-- MAP: double every value
local doubled = function(x) return x * 2 end % source
doubled(print)                       -- source:Fire(4) → 8

-- FILTER: keep only even numbers
local evens = function(x) return x % 2 == 0, x end / source
evens(print)

-- GATE: forward to save only when cheat is disabled
local saver = function(state) return not state.cheat end .. saveConn
```

### Validate → transform → branch

```lua
local valid  = function(p) return p.x >= 0 and p.y >= 0, p end / inputConn
local scaled = function(p) p.x = p.x * scale; p.y = p.y * scale; return p end % valid
local saved  = function(p) return p.save end .. storageConn   -- gate
scaled(function(p) if p.save then storageConn:Fire(p) end end)
```

```
inputConn ──/ guard──► valid ──% map──► scaled ──.. gate──► storageConn
```

> **AND note:** `OnReturn + OnReturn` style merges are how `thread.hold` waits on several TFuncs at once; merged connections avoid the old "first arrival locks the hold forever" bug.
>
> **AND args:** the AND gate counts chained operands and the arguments come from the *last* firing. Combine with `+` if you need all the arguments.

---

## Destroy

```lua
conn:Destroy()
```

Unlocks, recursively destroys operator children, clears all callbacks, decrements the parent's `connection_subscriptions`, removes itself from the parent's `connection_count`, and replaces `Connect`/`Fire`/`Bind`/`Unconnect`/`Lock`/`Unlock` with safe no-op stubs (`Connect` warns). Idempotent.

**Ownership rule:** the connection that created an operator-child destroys it. `conn:Destroy()` cascades through everything built with `+ * % / ..`.

---

## Pitfalls

| Trap | Guidance |
|---|---|
| `conditional` (2nd ctor arg) both guards `Fire`s and is the immediate-callback slot in sugar paths | prefer explicit `:Connect` when using guards |
| `:Fire` on a locked connection silently no-ops | pair `Lock`/`Unlock` in `pcall` when in doubt |
| destroying a connection you don't own | operator results are owned by the creator; `Destroy` cascades |
| `a * b` args come from the *last* firing | combine with `+` if you need all args |

---

## See also

- [Actors](Actors) — actors expose their callbacks as connections
- [Threading](Threading) — `thread.hold(conn)` waits on a connection
- [System Threading](System-Threading#systemthreadedconnection) — connections that cross thread boundaries
- [Advanced Patterns](Advanced-Patterns#event-pipelines)
