# Processors and Services

A **processor** is a sandboxed scheduler: its own Mainloop, thread pool, task queue, connection counters, and optional caps. Killing the processor kills everything inside — ideal for feature toggles and teardown.

A **service** is a long-running background worker: a self-managing thread with priority-derived pacing.

---

## Table of Contents

1. [Processors](#processors)
   - [Creating](#creating) · [Options](#options) · [Driving](#driving) · [Members](#processor-members) · [Reallocating actors](#reallocating-actors) · [thread:newProcessor](#threadnewprocessor-experimental) · [The thread manager](#the-thread-manager)
2. [Services](#services)
3. [Tasks (deferred work)](#tasks-deferred-work)
4. [Scheduled jobs (cron)](#scheduled-jobs-cron)

---

## Processors

### Creating

```lua
local proc = multi:newProcessor(name?, opts?, priority?)
```

Legacy form: `multi:newProcessor(name, nothread)` — passing `false` for `nothread` attaches the processor to the parent loop.

### Options

| Option | Type | Default | Description |
|---|---|---|---|
| `Start` | boolean | false | run immediately |
| `Priority` | any | nil | use the priority-aware thread handler for this processor |
| `MaxThreads` | number | -1 | cap (`-1` = unlimited); exceeding returns `nil, statusString` |
| `MaxObjects` | number | -1 | cap on Mainloop actors |
| `TaskDelay` | number \| function | 0 | delay between queued task executions |
| `Attach` | boolean | false | drive the processor with a hidden `loop` actor on the **parent** (auto-run) |
| `TaskHandler` | boolean | true | spawn the built-in task-handler thread |

```lua
local worker = multi:newProcessor("Worker", { Start = true, MaxThreads = 8, Attach = true })
```

### Driving

- **`Attach = true`** — an attached loop actor (marked `__ignore`) calls `proc:uManager(true)` plus the thread handler on every parent pass. Nothing else needed.
- **Detached** — call `proc.run(dt?)` yourself, from the host loop or a driver thread:

```lua
multi:newThread("Driver", function()
    while proc.isActive() do
        proc.run()
        thread.yield()
    end
end)
```

`proc:boost(n)` makes each `run()` perform `n` handler passes (throughput tuning).

> A detached processor that nobody drives simply never runs. Use `Attach = true` unless you have a reason not to.

### Processor members

| Member | Description |
|---|---|
| `proc.Start()` / `proc.Stop()` | activate / deactivate (all children idle while stopped) |
| `proc:isActive()` / `proc:isPaused()` | state |
| `proc:Destroy()` | stop + destroy attached loop |
| `proc:newThread(name, func, ...)` | thread owned by this processor (respects `MaxThreads`) |
| `proc:newFunction(func, holdme?)` | TFunc whose threads live in this processor |
| `proc:newLoop` / `newTLoop` / `newAlarm` / … | all actor constructors, scoped here |
| `proc:newTask(func)` | queue on this processor's task queue |
| `proc:getThreads()` / `proc:getHandler()` | introspection |
| `proc:getMaxThreads()` / `proc:setMaxThreads(n)` | caps |
| `proc:getMaxObjects()` / `proc:setMaxObjects(n)` | caps |
| `proc:setTaskDelay(d)` | number or function |
| `proc:getFullName()` | `"parent.child"` dotted path |
| `proc.OnError` | processor-level error sink (pre-wired to `multi.error`) |
| `proc.OnObjectCreated` | fires for objects created on this processor |
| `proc.Status` | recent status strings (cap violations etc.) |

### One processor per subsystem

```lua
local audio  = multi:newProcessor("Audio", { Start = true, Attach = true, MaxObjects = 50 })
local net    = multi:newProcessor("Net",   { Start = true, Attach = true, MaxThreads = 4 })
local gameUI = multi:newProcessor("UI",    { Start = true, Attach = true })

audio:newTLoop(updateMixer, 0.02)
net:newThread("RecvLoop", receiveLoop)

-- feature flag off:
net.Stop()          -- everything inside idles instantly
-- teardown:
net:Destroy()
```

### Reallocating actors

Actors created on a processor can be moved with `actor:reallocate(otherProc, index?)` — useful when a task outgrows its budget.

### thread:newProcessor (experimental)

Creates a *proxy* processor: actors added to it are converted into long-running threads on a real inner processor (each object's `Act` looped by a thread). Useful for moving actor-style code onto a thread-driven cadence. Expect log noise ("Converting … to thread!") and rough edges.

### The thread manager

Threads created on `multi` actually live in a dedicated processor named `Global_Thread_Manager` (created at load, started, attached). Access it with `multi:getThreadManagerProcess()`; `multi:setTaskDelay` forwards to it.

---

## Services

A service is a long-running background worker implemented as a self-managing thread with priority-derived pacing. The body is called repeatedly while the service is active; it gets a private `data` table.

```lua
local svc = multi:newService(function(self, data)
    -- one unit of work per call
end)
svc.SetPriority(multi.Priority_Normal)
svc.Start()
```

| Member | Description |
|---|---|
| `svc.Start()` / `svc.Stop()` | start/stop; Stop clears `data` and resets the uptime timer |
| `svc.Pause()` / `svc.Resume()` | freeze/run without clearing data |
| `svc.Destroy()` | kill thread, stop, mark object `DestroyedObj` |
| `svc.GetUpTime()` | running seconds |
| `svc:SetPriority(p)` | priority constant/number — feeds the pacing scheme |
| `svc:SetScheme(n)` | pacing scheme (below) |
| `svc.OnStarted` / `svc.OnStopped` | lifecycle connections |
| `svc.OnError` | shares the worker thread's error connection |

**Pacing schemes:**

| Scheme | Pacing |
|---|---|
| 1 (default) | `thread.sleep(p^(1/3)/10)` — time-based; at Normal this is ~0.1 s |
| 2 | `thread.skip(|p-1|*32+1)` — cycle-based |
| 3 | reserved (time-per-workload scheme, unfinished) |

### Canonical example: a named job queue with cancellation

```lua
multi.Jobs = multi:newService(function(self, jobs)
    local job = table.remove(jobs, 1)
    if job and job.removed == nil then job.func() end
end)

multi.Jobs.OnStarted(function(self, jobs)
    function self:newJob(func, name)
        table.insert(jobs, { func = func, name = name,
            removeJob = function(j) j.removed = true end })
    end
    function self:getJobs(name)
        if not name then return jobs end
        local out = {}
        for i = 1, #jobs do
            if jobs[i].name == name then out[#out+1] = jobs[i] end
        end
        return out
    end
    function self:removeJobs(name)
        for i = 1, #jobs do
            if not name or jobs[i].name == name then jobs[i]:removeJob() end
        end
    end
end)

multi.Jobs.SetPriority(multi.Priority_Normal)
multi.Jobs.Start()

multi.Jobs:newJob(importLevel, "loading")
multi.Jobs:getJobs("loading")[1]:removeJob()
```

Tune throughput with `SetScheme(1)` (time-paced) vs `SetScheme(2)` (cycle-paced) and the priority constant.

---

## Tasks (deferred work)

`newTask` queues a one-shot function executed by the processor's task-handler thread (FIFO):

```lua
proc:newTask(function() cleanup() end)
proc:setTaskDelay(0.05)          -- pause between tasks
```

Internally, `connection:Fire` with `kill`/`protect` schedules table cleanup through tasks, so tasks are the library's own deferral mechanism too. Set `TaskHandler = false` on a processor to suppress the thread — you then drain `proc.tasks` yourself.

---

## Scheduled jobs (cron)

```lua
multi:scheduleJob(timeTable, func)
```

A lazily-started `JobScheduler` thread compares `os.date("*t")` against the table **every second**; the job runs once when *all* provided fields match, and re-arms when the fields stop matching.

| Field | Range | Repeats |
|---|---|---|
| `sec` | 0–59 | every minute |
| `min` | 0–59 | every hour |
| `hour` | 0–23 | every day |
| `day` | 1–31 | every month |
| `wday` | 0–6 | every week |
| `month` | 1–12 | every year |
| `year` | — | once |

```lua
multi:scheduleJob({ min = 30 }, function() print("every :30") end)
multi:scheduleJob({ min = 0, hour = 9, wday = 2 }, function() print("Mon 9:00") end)
```

> Jobs live in a module-global list; there is currently **no cancel API**. Guard the callback with your own flag.

---

## See also

- [Actors](Actors) — what you schedule inside a processor
- [Priority System](Priority-System) — the `Priority` option and `SetPriority`
- [System Threading](System-Threading#proxies--system-threaded-processors) — a processor-shaped facade over OS threads
