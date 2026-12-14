# Handmade community

## What it is (current as of late 2026)

The Handmade movement grew out of Casey Muratori's *Handmade Hero* stream, which started in 2014. On it he built a complete game and engine from scratch in C-style C++ with almost no libraries. There are now three separately run hubs:

- **Handmade Hero** (Molly Rocket). It is retired: "Handmade Hero has been retired" (mollyrocket.com/handmade; handmadehero.org redirects there). Casey now teaches performance at computerenhance.com.
- **Handmade Network**, a non-profit with a manifesto, project hosting and jams: the Wheel Reinvention Jam (yearly, 2021 to 2025), the Visibility Jam (2024), the Learning Jam, and the Handmade Essentials Jam (April 2026).
- **Handmade Cities** (Abner Coimbre), which ran the Handmade Seattle conference. It announced "Splitting from Handmade Network" in February 2025, says it is "NOT affiliated with Handmade Hero nor the Handmade Network", and later wound down its conferences in favor of meetups. Don't describe Handmade Seattle as part of Handmade Network.

## Thesis

Software is slow, bloated and fragile because programmers stack abstractions and dependencies they don't understand. The fix is to understand the machine, measure, own the critical parts of your stack, and keep tooling and code direct.

It is a craft ethos, not a ban on libraries. The jams say to "freely use other people's code and other people's tools" because you "only want to reinvent one wheel, not all of them at once!"

*Skill default differs:* the skill's dependency rule is narrower than the jams' advice. New libraries are justified only for crypto, password hashing, authentication protocols (OAuth/OIDC), TLS, complex security-sensitive formats, media codecs, compression, font rasterization and database drivers, when the user asks, or when the project already uses them (see `../SKILL.md`, Section 5). The snippets in this file are in Handmade Hero's own style (C-style C++, short names such as `f32` and `perm_size`, `Shape_Square` enum values, `Assert`, and its `b32` boolean type); the skill's own C uses Dependable C and Steenberg's naming instead (`module_noun_verb`, enum values prefixed with the type's initials, no abbreviations) and no boolean typedef: `int` for boolean results and `U8` for stored flags, after dependablec.org (patterns §1).

## Principles

### Understand what you build
Before adding a layer, library or framework, be able to explain what it does underneath: the syscalls, allocations and data it touches. Prefer code whose machine cost you can predict. The manifesto opens with Feynman: "What I cannot create, I do not understand."
- Do: read the library source, or write the 50-line version, before pulling in a 50k-line dependency.
- Don't: wrap an ORM in a repository layer in a service layer, then wonder why one request makes 400 queries.

### Dependencies are liabilities
Add one only when it saves substantial, hard work (font rasterization, a codec, a platform layer). Prefer small, vendored, single-file libraries. Don't add a package for something you could write in under an hour.

*Skill default differs:* the skill goes further than the hour rule. It writes code itself by default and takes a new library only for the short list above (crypto, password hashing, authentication protocols (OAuth/OIDC), TLS, complex security-sensitive formats, media codecs, compression, font rasterization and database drivers) or at the user's request. A codec qualifies; a third-party platform layer does not, unless the user asks or the project already uses one. Simpler formats, including untrusted input, are parsed by hand with bounds checks and fuzzing (see `../SKILL.md`, Section 5).
- Do: commit `third_party/stb_image.h`, pinned and readable.
- Don't: `npm install is-odd`.

### Reinvent one wheel at a time
Rebuild from scratch only the part that is core to your product or that is holding you back. Use good libraries for the rest. The jam pages also say: "don't be afraid to do your own thing if they're holding you back."

*Skill default differs:* this is the jams' guidance, and it is not one of the skill's rules. The skill uses it only as advice for scoping a learning project, such as a jam entry: pick the one part you want to learn by building it. For real work the skill writes new code itself by default, takes libraries only for its short list, and still never rewrites working code without the user's agreement (see `../SKILL.md`, Section 5).

### Platform layers over frameworks
Depend on thin libraries you call (SDL, raylib, Clay, the OS API). Avoid frameworks that call you and own your control flow (React, Qt, big engines) unless the task really needs one. The Essentials Jam encourages "platform layers" over "frameworks like React or Qt".

*Skill default differs:* the skill agrees on platform layers over frameworks, but by default the platform layer is your own thin wrapper over the OS API. SDL, raylib or Clay come in only when the user asks for them or the project already uses them.
```c
while (running) { poll_input(&input); update(&state, &input); render(&state); }   /* you own the loop */
```

### Usage code first, then semantic compression
Write the specific code for the case at hand. Pull a pattern into a function or struct after it appears at least twice. "make your code usable before you try to make it reusable" (Muratori). See `casey-muratori.md` and the worked example in `patterns.md`.

### Plain data, organized by operation
Plain structs, an enum tag with a switch or lookup table, and free functions. Avoid virtual dispatch and inheritance when a switch or table says the same thing. In Casey's "Clean" Code, Horrible Performance benchmark the virtual version took about 35 cycles per shape, a switch about 24, and a table about 3 to 3.5.
```c
typedef enum { Shape_Square, Shape_Rect, Shape_Triangle, Shape_Circle, Shape_Count } ShapeKind;
typedef struct { ShapeKind kind; f32 w, h; } Shape;
static const f32 area_coef[Shape_Count] = {1.f, 1.f, 0.5f, PI32};
f32 area(Shape s) { return area_coef[s.kind] * s.w * s.h; }
```

### One build script, full rebuilds
One short script that calls the compiler directly. Handmade Hero day 1: "there're no build tools. There's only a batch file, that's all there is." It compiles all the code every time, and that takes seconds.
```sh
#!/bin/sh
set -e
cd "$(dirname "$0")"    # works from any directory
mkdir -p build && cd build
cc -g -O0 -Wall -DAPP_INTERNAL=1 -DAPP_SLOW=1 ../src/main.c -o app -lm
```

### Unity builds
In C/C++, one main translation unit `#include`s the other implementation files. This is a community convention from Handmade Hero practice, not a manifesto rule. Trade-offs: large translation units, and file-local `static` names can collide. Critics exist ("The Poison of Unity Builds", 2025).

### The app as a service to the platform
Keep OS code in a thin platform file (`win32_app.c`, `linux_app.c`). It calls one platform-independent entry point with explicit input and output buffers and a small table of platform function pointers. The app core makes no direct OS calls. Handmade Hero's episode guide calls this "Game as a service to the OS (architecture style 2)".
```c
typedef struct { Bitmap *screen; SoundBuffer *sound; } AppOutput;
void app_update_and_render(AppMemory *mem, AppInput *in, AppOutput *out);
```
Don't spread `#ifdef _WIN32` through application code, and don't build a deep `IWindow`/`IFileSystem` hierarchy over every OS.

### Allocate up front, group lifetimes
Reserve a few large blocks at startup (permanent and transient storage) and sub-allocate with arenas. Day 14 notes: "Every time you do memory allocation, you introduce a failure point into your program." After startup succeeds, nothing later can fail to allocate. Don't free at process exit.
```c
typedef struct { u64 perm_size; void *perm; u64 temp_size; void *temp; b32 initialized; } AppMemory;
```

### Asserts that halt in the debugger; build flags
Assert generously. In internal builds a failed assert stops at the failing line. Gate developer-only code with an INTERNAL flag and expensive checks with a SLOW flag. Handmade Hero used `#define Assert(Expression) if(!(Expression)) {*(int *)0 = 0;}` under `HANDMADE_SLOW` (from community notes that transcribe the source).
```c
#if APP_SLOW
#define Assert(c) do { if(!(c)) __builtin_trap(); } while(0)
#else
#define Assert(c) ((void)0)
#endif
```
Don't swallow errors with an empty `catch {}` or log and carry on in a corrupted state.

### Inspectable, reproducible state
Keep state in a few known places (one memory block, one state struct) so it can be inspected, snapshotted and replayed. In debug builds use a fixed base address or deterministic seeds so runs reproduce. Handmade Hero put storage at a fixed 2 TB address in internal builds, and later episodes used that for input recording and playback (the playback detail is from memory).

### Hot-reload the logic, keep state outside it
Put iteration-heavy logic in a reloadable module. The host owns all persistent state and passes it in each frame. Day 21: "What really enables us to do it this way is passing memory to the game in a single chunk." A `local_persist` variable reset on every reload until it was moved into `game_state`.

### Measure, don't guess
Have a rough idea of what the hardware can do. Time real workloads before and after a change. Don't rewrite or switch languages without numbers. Manifesto: "We rewrite our apps in new languages without measuring a thing." "We buy faster computers instead of making faster software."

### Immediate-mode APIs for UI and tools
Each frame, the code declares what exists: `if (ui_button(ui, "Delete")) delete_item(item);`. Casey (2005) found retained-mode GUIs repeat the problems that drove graphics programmers away from retained-mode graphics APIs.

### No integration discontinuity
Offer granular entry points under the convenient ones, so callers can move from the easy path to the detailed one without rewriting. Don't take over the caller's flow control, memory or data formats. The term comes from Casey's 2004 talk ("the primary pitfall that APIs must strive to avoid"); the specific granular/convenient pairing is from memory of that talk.
- Do: `load_image_from_file(path)` built on `load_image_from_memory(buf, len, allocator)`.
- Don't: only `Engine.run(config)`, which owns the loop, the I/O and the allocation.

### stb-style single-file libraries
One header with an `XXX_IMPLEMENTATION` guard. Depend only on libc, behind overridable macros, and take allocators from the caller. Prefix public symbols `foo_` and private ones `foo__`. Keep it callable from C. Sean Barrett's stb_howto: "Don't rely on anything other than the C standard libraries."

### Question foundations
When a tool is slow or bad, work out what the data and operations really are and build exactly that. Don't port the old architecture line for line. "Most of the world's software is still on its first draft." "Don't just rebuild. Reinvent."

### Code one person can understand
Shallow call stacks, explicit data flow, few files to jump between. No generated boilerplate, adapters or DI scaffolding.

## About AI-generated code

The Handmade Essentials Jam (2026) bans AI code generation and "vibe coding", because "the point of the jam is to build simple software you can understand." An agent using this skill must not claim the Handmade community endorses AI-generated code. The honest translation is: produce small, readable code that a person can fully read, step through and own.

## Quotes

- "What I cannot create, I do not understand." (Feynman, manifesto epigraph)
- "We ship thousands of dependencies to our users to save a few minutes of effort." (manifesto)
- "We build towers of abstractions, forget how they work, and then build new ones on top." (manifesto)
- "We're building Rube Goldberg machines, and everyone else is paying the cost." (manifesto)
- "But none of that matters when the end result is garbage." (manifesto, on clean code and type systems)
- "Software is bad and getting worse." (about page)
- "only want to reinvent one wheel, not all of them at once!" (Jam 2021)
- "Software is slow, unreliable, and bloated with thoughtless features." (Jam 2022)
- "the point of the jam is to build simple software you can understand." (Essentials Jam)

## Tensions

- Clean Code and OOP: Casey says four of Clean Code's five rules "should generally be avoided".
- Package ecosystems treat adding a dependency as the default; Handmade treats each one as a liability.
- CMake/Bazel and incremental builds versus one script and full rebuilds. One script breaks down in huge multi-team C++ codebases.
- RAII and per-object ownership versus arenas and not freeing at exit. In memory-safe languages, translate to deliberate lifetime design: pooling, batch lifetimes.
- Grug and Carson Gross agree on hating complexity but happily use mainstream boring tools, care less about performance, and warn against rewrites that "reinvent the wheel" encourages.

## Sources

- Manifesto: https://handmade.network/manifesto
- About: https://handmade.network/about
- Wheel Reinvention Jam 2021 / 2022 / 2024: https://handmade.network/jam/2021 , https://handmade.network/jam/2022 , https://handmade.network/jam/wheel-reinvention-2024/guidelines
- Handmade Essentials Jam guidelines: https://handmade.network/jam/essentials/guidelines
- Casey Muratori, Semantic Compression: https://caseymuratori.com/blog_0015
- Casey Muratori, Immediate-Mode GUIs: https://caseymuratori.com/blog_0001
- Casey Muratori, Designing and Evaluating Reusable Components: https://caseymuratori.com/blog_0024
- "Clean" Code, Horrible Performance: https://www.computerenhance.com/p/clean-code-horrible-performance
- Handmade Hero notes (community transcripts): https://yakvi.github.io/handmade-hero-notes/html/day1.html , day14.html , day21.html
- Episode guide day 11: https://guide.handmadehero.org/code/day011
- stb_howto: https://github.com/nothings/stb/blob/master/docs/stb_howto.txt

Gaps: the handmade.network "Our Values" page and the Handmade Cities "What does Handmade mean?" page could not be retrieved. The Assert macro and build flags come from community notes, not Casey's own published text.
