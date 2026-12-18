# Contributing

## Repository layout

```
multi/
├── init.lua                    # the core library (multi + thread namespaces)
├── README.md                   # quick pointer to the wiki + install
├── NetworkManager.md           # planning notes for the network rework (WIP)
├── docs/                       # markdown docs (mirrored into this wiki)
│   ├── Documentation.md        # overview / entry point
│   ├── core-api.md
│   ├── threading-api.md
│   ├── integrations.md
│   ├── advanced-patterns.md
│   ├── quick-reference.md
│   └── changes.md              # changelog (now also on the wiki as Changelog)
├── integration/                # optional system-threading + helper managers
│   ├── threading.lua           # auto-detecting entry point (love → lanes → pseudo)
│   ├── loveManager/            # LÖVE 2D backend
│   ├── lanesManager/           # Lanes backend
│   ├── lovrManager/            # lovr backend (experimental)
│   ├── luvitManager.lua        # luvit backend (basic)
│   ├── effilManager/           # disabled (upvalue limitations)
│   ├── pseudoManager/          # coroutine-emulated system threads
│   ├── networkManager/         # WIP — do not depend on it
│   ├── priorityManager/        # pluggable scheduling schemes
│   ├── debugManager/           # object introspection hooks
│   ├── stateManager/           # stub — "Allows the creation of states" (unimplemented)
│   └── sharedExtensions/       # proxies, system-threaded processors
├── tests/                      # dependency-free test runner + suites
├── rockspecs/                  # historical .rockspec files, one per release
├── lovethreads/                # LÖVE example project
└── oldversions/                # archived pre-1.x EventManager / MultiManager files
```

### Where things live in the code

| Area | File(s) |
|---|---|
| Type system, connections, actors, timers | `init.lua` |
| Processors, thread handlers, services, tasks | `init.lua` (`newProcessor`, `createHandler`, `createPriorityHandler`, `newService`) |
| Coroutine threads + yield primitives | `init.lua` (`thread.*`) |
| UUID v7 | `init.lua` (`generate_uuid7`, `extract_uuid7_timestamp`) |
| Backend-specific system threading | `integration/<name>Manager/` |
| Cross-thread data structures | `integration/<name>Manager/extensions.lua` |
| Proxies / system-threaded processors | `integration/sharedExtensions/init.lua` |

## Making changes

1. Branch from `master`. Release branches are named `v<major>.<minor>.<patch>` (e.g. `v16.3.0`); the current development line is reflected in `multi.Version` in `init.lua`.
2. Keep the library **pure Lua** and compatible with Lua 5.1, 5.2, 5.3, 5.4 and LuaJIT. Avoid bitwise operators (`&`, `|`, `<<`) and `#`-on-nil assumptions — 5.1/LuaJIT compatibility has regressed this way before (see issue #73 in the [Changelog](Changelog)).
3. Put backend-specific code in the relevant `integration/` manager, never in `init.lua`.
4. Add or update a test in `tests/` for any behaviour change.
5. Add an entry to the changelog (`docs/changes.md` in the repo, [Changelog](Changelog) on the wiki).

## Running the tests

```
lua tests/multi_test.lua      # core library tests (no dependencies)
lua tests/threadtests.lua     # coroutine threading tests
lua tests/lanes_test.lua      # system threading tests (requires lanes)
```

The suite is dependency-free for the core tests and uses a small built-in runner with colored ✓/✗ output.

## Releases

Each release gets:

- a `rockspecs/multi-<version>-<revision>.rockspec` file (kept in the repo for history)
- a version branch and tag
- an updated `multi.Version` in `init.lua`
- a changelog section

Publish with:

```
luarocks upload rockspecs/multi-<version>-<rev>.rockspec --api-key=<key>
```

## Reporting issues

Use the [issue tracker](https://github.com/rayaman/multi/issues). Include:

- Lua version (5.1 / 5.2 / 5.3 / 5.4 / LuaJIT) and OS
- multi version (`print(multi:getVersion())`)
- which integration, if any (`multi:getPlatform()`, `multi:canSystemThread()`)
- a minimal reproduction
- `multi.getStats()` output if the problem involves runaway objects/threads

Real-time discussion happens on [Discord](https://discord.gg/U8UspuA).

## Documentation

The wiki (these pages) is the canonical documentation. `docs/*.md` in the repository is the source of truth that gets mirrored here — update both when you change documented behaviour. To edit the wiki locally:

```
git clone https://github.com/rayaman/multi.wiki.git
cd multi.wiki
$EDITOR Home.md
git commit -am "docs: ..." && git push
```

Page file names use hyphens (`Core-Concepts.md`), and links between pages are relative to the page name without an extension (`[Core Concepts](Core-Concepts)`).
