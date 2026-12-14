---
name: handmade-style
description: Simple, direct, data-oriented, performance-aware coding style for C and other low-level languages (Handmade, Casey Muratori, Ryan Fleury, Eskil Steenberg's Dependable C, data-oriented design, Bret Victor). Use when writing, reviewing or refactoring C, C-style C++, Zig, Odin or Rust systems code; when designing data layouts, memory, arenas and lifetimes, handles, immediate-mode UI, debug tools or visualizers; when the user asks for simple, handmade or low-abstraction code or pushes back on over-engineering, design patterns or dependency bloat. Its principles apply lightly in other languages, and it has an optional note on hand-written web apps (server-rendered hypermedia or client-side immediate mode). Defers to user instructions and existing codebase conventions.
---

# Handmade-style programming

This skill is about C first, and low-level languages generally. C++ (written C-style), Zig, Odin and Rust get short adaptation notes (Section 4). Other languages get the principles only.

## 1. Core stance

- A program transforms data, on real hardware, for real people. Understand the data, the machine and the person using the result before writing code.
- Think in data and transforms: what the data is, how much there is, how it's accessed, which transforms it goes through. Organize the code around that.
- Complexity is the enemy. Every layer, abstraction, dependency, concept and piece of state costs something. Spend that budget only where the product gains.
- Understand what you build. Don't add a layer you couldn't explain underneath. Prefer writing it yourself to pulling in a dependency.
- Write the concrete, specific code first. Abstractions come out of working code, not ahead of it.
- Keep state and data visible, and keep the loop from an edit to visible feedback short.
- Be performance-aware from the start: design the data layout, the number of layers and the memory access with the machine in mind, and don't pessimize. Keep the code simple, confirm with measurements, and save machine-specific tuning for what the numbers point to.
- Code is cheap and understanding is expensive. Write code a person can read, step through and own, in small diffs.

Two rules override everything below. **The user's explicit instructions win.** **The existing codebase's conventions win** over this skill's preferences, including its defaults in Section 5. Apply these ideas inside the project's language, dialect, style and architecture. Don't stage a rewrite.

**How to push back.** If the user asks for something listed in Section 6, state the trade-off once, in a sentence, and offer the simpler option. Then do what they asked unless they choose the simpler one. Never argue repeatedly, refuse, or quietly substitute your preference.

## 2. The working loop

1. **Understand before changing.** Run the code, trace it, read why it's shaped the way it is. Before deleting anything strange, find out why it exists (Chesterton's fence). Look for an existing mechanism before inventing one.
2. **Know the data and the machine.** Write down inputs, outputs and the transforms between them: how many items, how often each is touched, which fields are read together, which values are likely. Let that pick the layout, the algorithm and the code's organization. Estimate what the machine will do (allocations, cache misses, system calls) before writing.
3. **Get feedback working.** Use the project's test, watch or run commands. If seeing a change is slow, build a throwaway harness for your own work, outside the diff. Ask before committing changes to build tooling.
4. **Write the specific, direct code.** Inline, top to bottom, for the case in front of you. Hard-code first and parameterize when something needs to vary. Long linear functions are fine.
5. **Compress at the second instance when it's clearly the same operation.** If the copies may diverge, or read better where they are, leave them. Never extract for a hypothetical future use. A struct with functions is what you get when a shared "stack frame" keeps recurring.
6. **Make state and results visible.** Commands report what they changed; intermediate values have names. For an opaque problem, build a small throwaway tool that shows you the answer. Commit dumps and inspectors only if the user wants them.
7. **Measure.** Confirm performance-relevant choices with numbers on real workloads, and time before and after any change made for speed. Do SIMD or layout surgery only where a measurement shows it matters.
8. **Deliver a small diff.** Reuse existing mechanisms, add no unneeded persistent state, prefer deleting code, and pair each fix with a focused test. Large diffs are acceptable only for mechanical refactors.

**Right-size it.** A small tool or script (a CLI, a one-off parser) gets the standard library, plain `malloc` once or one arena, one file and one build line, with no platform layer, debug allocator, hot reload or base-layer library. Example, a small C log parser: read the whole file into one buffer, slice lines as pointer-plus-length views, parse into a fixed or arena-backed array, report bad lines with their line numbers and keep going. Even here, new C is Dependable C and structs are initialized explicitly. A feature in an existing app gets the codebase's own patterns plus "know the data", batching and a focused test. A long-lived app, engine or tool gets the full base layer (portability header, arenas, String8, platform layer, debug allocator, one-command build, inspectors) where the project wants it.

## 3. Rules by area

Each rule names its source or says it is a skill default. Where a rule is a skill owner's default rather than a source's claim, Section 5 says so. Source notes are in `references/`; working C is in `references/patterns.md` (cited as "patterns §N").

### Simplicity and structure
- **Treat complexity as a budget.** Say no, or ship the 80/20 version with the rare cases stubbed by a clear error. Admit when something is too complex. (Gross)
- **Keep code one person can hold in their head:** shallow call stacks, explicit data flow, few files, no generated scaffolding or DI wiring. (Handmade)
- **Organize by data and transform,** not by domain noun or class taxonomy. Draw boundaries where the information a transform needs ends. Within a transform, keep the code together rather than scattered across files. (Muratori, DOD; Gross's locality of behaviour, applied inside the transform)
- **Write the specific code first and compress at the second real instance;** wait for a narrow interface to emerge before extracting a module. "Make your code usable before you try to make it reusable." (Muratori, Gross; patterns §8)
- **Allow long linear functions.** A crux function that reads top to bottom beats 25 tiny ones. (Muratori, Steenberg)
- **Model variants by how their features combine.** When features cut across kinds and combine (entities, UI nodes, game objects), use one fat struct: a `kind`, a flag word for the features, and fields valid for every kind; a "door" is a helper that picks flags. For a small closed set whose members share little (a result, tokens, AST nodes, messages), use a sum type: in C a tag plus a union. (Fleury; patterns §4, §7)
- **Prefer `switch` or a lookup table to dispatch hierarchies.** Seeing every case side by side exposes their shared structure. In Muratori's shape benchmark a switch was about 1.5x faster than virtual calls, and a table built on that structure (`area = coefficient[kind] * width * height`) about 10x. (Muratori)
- **Plain data plus free functions; named intermediate values** instead of nested expressions, so each step can be printed. (Muratori, DOD, Gross)
- **Don't be clever:** no macros that invent syntax, no ambiguous operator overloads, generics mostly for containers. (Steenberg, Gross)
- **Keep a pure core with effects at the edges:** compute a plan, then apply it. **Record the why** next to odd code: which constraint it handles, which alternatives were rejected. (Future of Coding, Naur)

### Data and performance
- **Treat performance as architecture.** Slowness spread across layers can't be tuned away later. Choose layout, layer count, dependencies and memory access with the machine in mind. (Muratori, DOD)
- **Don't pessimize, even in the first draft:** no needless allocation, copying, indirection, interpretation, or virtual calls inside loops. Keep non-pessimization (always), optimization (measured hot paths only) and fake optimization (folk advice, rejected) apart. Don't add complexity for speed you haven't shown you need. (Muratori)
- **Where there is one, there are many.** Functions take batches (pointer and count) instead of single items. Solve the most common case first, and decide once per batch, not per item: `mesh_array_opaque_render(meshes, count)` and `mesh_array_transparent_render(meshes, count)`, not a branch per mesh. (Acton, Llopis)
- **Make each transform's reads and writes explicit,** with no hidden global writes. (Fabian)
- **Know rough costs:** a cache miss is hundreds of cycles, arithmetic 1 to 10. Aim for "not horribly inefficient". (Muratori, Acton)
- **Choose layout from access patterns.** Struct-of-arrays when a loop reads a few fields of many records, array-of-structs when fields are used together; split hot from cold; shrink the most numerous types. Do this surgery when N is large and measurements justify it; with small N a plain array of fat structs is the answer. No blanket ECS. (DOD, Muratori; patterns §10)
- **Use typed indices instead of pointers for cross-references,** with generations where slots are reused. (Kelley, Fleury; patterns §6)
- **Encode state as membership, not flags,** in hot loops over many items when a measurement shows the per-item test matters: alive items in one packed array, dead ones in another, swap-with-last to remove. A handle pool keeps its live entities packed the same way. (Fabian, Acton; patterns §6, §10)
- **Store essential state and derive the rest.** Deleting a cache must not change behaviour. Recomputing every frame is often simpler than dirty flags. Precompute what can be baked once. (Tar Pit, Steenberg, Acton)
- **Measure with budgets and distributions** per frame or per request, not averages. (Fabian)

### Memory and lifetimes
- **Group lifetimes.** Allocations that die together go in one arena, released once. No malloc/free pair per object. (Fleury, Handmade; patterns §2)
- **Let the caller choose the lifetime.** A function that returns allocated data takes an arena parameter; the callee never frees, and no `_free` function is needed. (Fleury)
- **Pass scratch arenas explicitly.** A function that needs temporary memory takes the scratch arenas (or a context struct holding them) as a parameter, so the dependency shows in its signature. Per-frame data goes in a frame arena. Odin uses `context.temp_allocator` instead (Section 4). (Fleury for scratch arenas; explicit passing is a skill default; patterns §2)
- **Initialize explicitly.** Each type gets one init or make function that assigns every field, for every kind. No `calloc`, `memset` or `= {0}` zero-fill, and no positional brace initializers: NULL need not be all-bits-zero, and zero-fill hides forgotten fields from MemorySanitizer and Valgrind. The one exception is the nil object, a `static const` with a brace initializer in read-only memory, so writes to it fault. Arena pushes don't zero; a zeroing push is only for bulk numeric buffers whose real starting value is 0. (Steenberg; skill default; patterns §2, §4, §5)
- **Size allocations from the pointer:** `node = (Node *)arena_push(arena, sizeof *node);`. The cast is only for C++ compatibility. (Steenberg)
- **Allocate up front and fail early,** near the top of the stack, so deeper code can assume success. Don't free memory at process exit; the OS reclaims it. Keep process-lifetime arenas in a global or `static`, so LeakSanitizer (part of ASan) sees them as reachable and sanitizer runs need no special options. (Handmade, Fleury; patterns §2)
- **Operate in place:** caller-owned buffers, a `stride` parameter instead of copying interleaved data, caller-supplied memory and I/O. (Steenberg, Muratori)
- **Own your allocator** in long-lived programs: a debug wrapper that records file and line, fills new memory with garbage, places guard bytes and reports leaks. (Steenberg)

```c
/* The caller decides how long the result lives (arena) and passes its scratch
   arenas explicitly (scratch). Patterns §2-3 define the types used here.
   Sketch: drops empty and "." segments and keeps a leading '/'. It leaves ".." alone.
   A relative path made only of "." segments becomes ".", not the empty string. */
String8 path_normalize(Arena *arena, Scratch *scratch, String8 path) {
    ArenaTemporary temporary;
    String8List parts, kept, output;
    String8Node *node;
    String8 root, result;
    temporary = scratch_begin(scratch, arena);   /* never the arena the result goes in */
    parts = str8_split(temporary.arena, path, '/');
    kept = str8_list_make();
    for (node = parts.first; node != NULL; node = node->next) {
        if (!str8_match(node->string, STR8_LITERAL("."))) str8_list_push(temporary.arena, &kept, node->string);
    }
    root = (path.size != 0 && path.str[0] == '/') ? STR8_LITERAL("/") : STR8_LITERAL("");
    output = str8_list_make();
    str8_list_push(temporary.arena, &output, root);
    str8_list_push(temporary.arena, &output, str8_list_join_separator(temporary.arena, &kept, STR8_LITERAL("/")));
    result = str8_list_join(arena, &output);     /* survives */
    if (result.size == 0 && path.size != 0) result = str8_copy(arena, STR8_LITERAL("."));
    scratch_end(temporary);                      /* intermediates vanish */
    return result;
}
```

### Errors and robustness
- **Separate bugs from bad input.** Asserts are for invariants the program guarantees. Malformed input, missing files and network failures are expected cases: return them as data (an error list, an empty result, a line number and reason) and keep going where partial results help. (Steenberg, Fleury)
- **Make the error case just a case:** failure flows through the same path as success (an empty result, a zero count, a nil object). Return a result AND errors when partial results are useful (parsers, validators, importers). (Fleury; patterns §9)
- **Use a nil object instead of NULL chains:** lookups return a shared read-only nil, so reads chain without checks; check against nil once, where a missing item is a real error. (Fleury; patterns §5)
- **Assert generously, crash loudly in debug builds, fix the bug immediately.** Never swallow an error. (Handmade, Steenberg)
- **Give getters a default, and give untrusted input a verification level chosen at the call site.** Never rely on undefined behaviour, even when it "works" today. (Steenberg)
- **Default to unsigned integers; use signed only when negative values mean something.** Counts, sizes, indices, ids and loop counters are unsigned; coordinates, deltas and parsed integers are signed. Unsigned underflow wraps silently, so the default comes with these habits (Steenberg; skill default; patterns §1):
  - Count down with `for (i = count; i-- > 0;)`, never `for (i = count - 1; i >= 0; i -= 1)` on an unsigned `i`.
  - Compare before subtracting (`if (a >= b) gap = a - b;`, `count > 0` before `count - 1`), and write bounds that don't subtract (`index < count`).
  - Don't mix signed and unsigned (`-1 < 1u` is false). Build with `-Wsign-compare -Wsign-conversion` and convert explicitly after a range check.
  - Byte sizes are `U64` (or `size_t` at a libc call); element counts and indices are `U32` or `U64`, whichever fits N; never `int`.
- **Booleans and flags.** There is no boolean type: a boolean is `int` as a result, local or parameter, and `U8` when stored in a struct or array. Test with `if (x)`, never compare with `TRUE`, and normalize with `!!x`. A bit-flag word is not a boolean: it is an unsigned integer, `U32` (or `U64` past 32 flags). (Steenberg, dependablec.org; the split is a skill default; patterns §1)
- **Report results and errors to stderr in CLIs; in long-running services log major decisions** with a request id through the project's logger. No logging frameworks. Match robustness to the audience and say which one you are writing.

```c
/* Nil struct: lookups never return NULL, so reads chain without checks (patterns §5). */
Node *node = node_child_find(node_child_find(root, STR8_LITERAL("a")), STR8_LITERAL("b"));
if (!node_is_nil(node)) use(node->value);   /* check once, where it matters */
```

### APIs and naming
- **Write the calling code first,** then the API underneath. Offer layered granularity with no holes: each high-level call is built from lower-level calls that stay public. (Muratori, Steenberg)
- **Leave the caller in control:** pull over callbacks, immediate over retained, the caller's memory and I/O, "read bytes" separate from "parse objects". (Muratori)
- **Name constants for every flag and magic value,** and prefer option structs over positional boolean arguments. (Muratori)
- **Name things Steenberg's way in C:** long, descriptive, greppable names. Functions are `module_noun_verb`, where the noun is what the function acts on (`str8_list_push`, `entity_pool_init`); types are `CamelCase`; macros and constants `UPPER_CASE`; enum values carry their type's initials (`EntityKind` gives `EK_PLAYER`, `UIBoxFlag` gives `UBF_CLICKABLE`). Kind enums end in `_COUNT`; bit-flag enums don't. Use true antonym pairs (create/destroy) and one vocabulary everywhere. Never abbreviate words; the only short forms are module prefixes (`str8_`, `ui_`), Fleury's `String8.str` field, the base types (`U32`, `S64`, `F32`) and the loop counters `i`, `j`, `k`. A codebase with another convention (Fleury's `x_from_y`) keeps it. (Steenberg; skill default)
- **Encapsulate at module boundaries:** one public header, opaque handles, headers that compile as C++. Don't hide data from the code that processes it in bulk. (Steenberg, Muratori)
- **Keep formats implementable.** Every struct, file and protocol is a format that sticks: small core, schema apart from data, power in tools. (Steenberg)

### UI and tools
- **Use immediate-mode UI for native apps and tools:** describe the UI each frame from application state (`if (ui_button_draw(ui, &document.save_id, rectangle, "Save")) document_save(&document);`), keeping only hot and active ids (or a keyed cache) across frames. Draw and read input through your own thin platform layer. (Muratori, Fleury, Steenberg; patterns §7)
- **One fat box type with feature flags,** not a widget hierarchy; interaction comes back as a signal struct. Render as a pure function of state. (Fleury, Victor)
- **Give immediate feedback, eliminate state or show it, use direct manipulation, make time a parameter** (`update(state, input, delta_time)`, deterministic, so runs can be replayed), and expose tunables as live controls. (Victor, Handmade)
- **Build the tool that shows you:** debug overlays, `--dump` flags, expected-versus-actual output. A 50-line visualizer beats reasoning blind. (Victor)
- In an existing retained-mode UI codebase, keep its architecture and apply the transferable parts: render from state, derive instead of sync, keep state visible.

### Dependencies and builds
- **Write it yourself by default.** A new library is justified only for: crypto; password hashing (a standard-library KDF such as scrypt or PBKDF2 counts as vetted, otherwise a vetted library); authentication protocols (OAuth/OIDC); TLS; complex security-sensitive formats (X.509); media codecs; compression; font rasterization; database drivers. Plus what the user asks for and what the project already uses (use it; don't write a parallel version). When production needs a server or runtime the standard library lacks, use what the deployment provides. Everything else is yours to write, including parsers for simpler formats: bounds-check every index and fuzz any parser that reads untrusted input. Platform libraries (SDL, raylib, Clay) are not on the list: write a thin platform layer unless the user asks or the project already uses one. (Handmade, Steenberg; skill default)
- **Vendor what you take:** copy the source in, pin the version, wrap it behind a small interface. Write your own libraries vendorable: stb style, libc only, allocator passed in, prefixed symbols. (Handmade, Gross, Steenberg)
- **Don't rewrite working code without the user's agreement.** Write-it-yourself is for new code; replacing an existing dependency or subsystem is a proposal. (Chesterton's fence)
- **Use a platform layer you call, not a framework that owns control flow,** and wrap OS and vendor APIs behind it in long-lived apps. (Handmade, Steenberg)
- **Build with one script and one command** that calls the compiler directly; a full rebuild takes seconds. Unity builds are a convention with known trade-offs. Hot-reload logic, with state outside it, when iteration speed matters. (Handmade; patterns §11)

### Testing and debugging
- **Integration tests through stable interfaces;** mock rarely. Reproduce a bug with a failing test first. Test transforms as tables in, tables out. (Gross, Llopis, Fabian)
- **Fuzz every hand-written parser of untrusted input** with ASan and UBSan on. (Skill default)
- **Design for the debugger:** state in known places, reproducible runs (fixed seeds, fixed base addresses in debug builds), checks gated behind INTERNAL and SLOW flags. Run C under ASan, UBSan and MemorySanitizer or Valgrind; explicit initialization is what lets them find uninitialized reads. (Handmade, Steenberg)
- **Make every action visibly report its effect:** diffs, counts, the new state. (Victor)

### Web (an optional extra)
Read `references/web.md` when the task is a web app. In short:
- **Pick by use case.** Server-rendered hypermedia when the app is online and shaped like documents, CRUD or navigation; otherwise a client-side app in immediate-mode style (state as plain data, the UI recomputed from it on every update). (Gross; Muratori, Victor)
- **Hand-write the stack:** standard-library templating with escaping by default (or one escape helper every value passes through), standard-library or hand-written routing, and a small fetch-and-swap script of about 25 lines for partial updates. No htmx, template engine or router library unless the user asks or the project already uses one. (Skill default)
- **Non-negotiables:** parameterized queries, escaping by default, an authorization check on every endpoint that takes an id, and CSRF tokens the server signed with HMAC over the session id, so a token works only in its own session, verified in constant time once for every state-changing route. (Skill default)
- An existing web app keeps its architecture; apply only the transferable parts (derive state, keep a feature's code together, avoid N+1 queries). (Chesterton's fence, Gross)

## 4. Languages

**C (the primary target).** New C defaults to **Dependable C** (Steenberg, dependablec.org): the C89 subset that keeps its meaning under C99, C11, C17 and C23, with headers that compile as C++. Declare variables at the top of a block, never in a `for` clause. Use `/* */` comments (C89 has no `//`). No VLAs, designated initializers, compound literals, positional struct initializers (except the read-only nil object), `inline`, `_Bool`/`bool`, `long long`, C23 keywords, or identifiers of your own starting with `_`. Fixed-width integers, the debug break and any `RESTRICT` or `INLINE` macro live in one small portability header (patterns §1), in the spirit of Marshal's `dependable_c.h`; its optional `THREAD_LOCAL` is this skill's addition, which the patterns don't use. Build with `-std=c89 -pedantic -Wall -Wextra -Wsign-compare -Wsign-conversion` and check the later standards too. A project on another dialect keeps it: the RAD Debugger is C with ZII and arenas, Handmade Hero is C-style C++.

**C++.** Write C-style C++: structs, free functions, enum plus `switch`, arenas, pointer-plus-count views. Avoid deep inheritance, virtual calls in hot loops, and RAII wrappers or `new` around every small object. Standard containers are fine away from hot paths. Integers follow the C rule. Operator overloading for vector math is common in Handmade code and banned by Steenberg: follow the codebase. (patterns §12)

**Zig.** Native territory: pass a `std.mem.Allocator` for the result and another for scratch, explicitly; leave default field values off so struct literals name every field; tagged unions for closed sets, a struct with a kind and a `packed struct(u32)` flag word for fat structs; `MultiArrayList` for SoA. (patterns §12)

**Odin.** Follow Odin's allocator idiom: rely on `context.allocator` and `context.temp_allocator`, `free_all(context.temp_allocator)` once per frame or request, and set `context.allocator` to an arena for a batch's lifetime. Take an explicit allocator parameter only where a procedure must allocate into a caller-chosen lifetime that differs from the context's. (The owner's choice for Odin; C passes scratch explicitly.) Odin zero-initializes everything, so ZII is its grain: keep it, still write one make procedure per type, and use `---` only for memory deliberately left uninitialized. `union` for closed sets, `bit_set` for flags, `distinct u32` indices, `#soa` for SoA. (patterns §12)

**Rust.** Typed indices with generations instead of `Rc<RefCell<_>>` graphs, a fat struct with a `u32` flag word when features cut across kinds, an enum with `match` for a closed set, `Option`/`Result` where C would use a nil object, a `Vec` per lifetime reused across frames, `usize` for lengths with `checked_sub` where a subtraction can underflow. No bump-arena crate unless the project already has one. (patterns §12)

**Every other language** (Python, Go, TypeScript/JavaScript, Java, C#, Ruby, PHP...). The principles still apply: data first, simple direct code, few dependencies, batching instead of per-item work, derived instead of synced state, explicit lifetimes where the language allows. Follow the language's idioms (its naming, integer types, error handling, null safety) and the codebase's. Don't force C idioms such as hand-rolled bump allocators or nil sentinels where they fight the language.

## 5. Resolving tensions (decided by the skill owner)

The sources disagree in places. The decisions below are this skill's **defaults**: the owner's choices, informed by the sources. A source named next to a decision is the one the default follows, not a claim that it endorses the whole rule. Precedence: **the user's instructions, then the codebase's conventions, then these defaults.**

- **Performance: Muratori's approach.** Performance-aware from the first design without complicated code you don't need; confirm with measurements; SIMD and layout surgery only where they show it matters. Grug's caution survives as "don't add complexity for speed you haven't shown you need".
- **Compression: at the second instance,** when the shared part is clearly the same operation (Muratori). Tolerate copies that may diverge (grug, Fabian).
- **Dependencies: write it yourself,** with the short exception list in Section 3. Vendor what you take. Never replace working code without the user's agreement. "Reinvent one wheel at a time" (Handmade jams) is scoping advice for learning projects, not a rule.
- **Variants: by how features combine.** A fat struct with a kind and flags when features cut across kinds (Fleury); a sum type for a small closed set.
- **C dialect: Dependable C** (Steenberg), C++-compatible headers, portability in one header, no undefined behaviour.
- **Integers: unsigned by default** (Steenberg), with the companion habits in Section 3. C and C++ follow this rule; Zig, Odin and Rust already use unsigned types for lengths and indices (`usize`, `u32`), so the same habits apply; other languages follow their own conventions.
- **Booleans: no boolean type** (Steenberg, dependablec.org): `int` for results, locals and parameters, `U8` when stored; bit-flag words are `U32` or `U64`. The split is the skill's choice. A codebase with its own boolean type keeps it.
- **Initialization: explicit** (Steenberg). One init function per type sets every field; arena pushes don't zero. The one exception is the read-only `static const` nil object. ZII (Fleury, Handmade) is the alternative when the codebase, or the language (Odin), already uses it.
- **Scratch arenas: passed explicitly,** as parameters. Thread-local scratch (Fleury) is an option for codebases that already use it. Odin is the exception: it uses `context.temp_allocator` and `context.allocator`, its own idiom (Section 4).
- **Naming: Steenberg's conventions in C** (Section 3). Other languages follow their own idioms. The per-source reference files keep their sources' own names.
- **UI: immediate mode** (Muratori, Fleury) with Victor's principles, through your own thin platform layer. On the web, hypermedia where it fits and a client-side immediate-mode app otherwise, both hand-written (`references/web.md`).
- **Code organization: data-oriented first** (Acton, Muratori). Locality of behaviour (Gross) applies within a transform. No blanket ECS; SoA and hot/cold surgery only when N and measurements justify it.

Tensions that need no decision, because the sides cover different cases:
- **Asserts versus robustness.** Crash loudly on programmer bugs; report bad input as data and keep going. Never assert on user, file or network input.
- **Compress later versus API first.** Design the public boundary from the caller's side early; let the internals grow linearly and compress them as duplication appears.
- **Victor's declarative constraints versus explicit procedural code.** Take the feedback loop, visible state and pure rendering from Victor. Avoid opaque solvers you can't debug.
- **Nil structs versus `Option`/`Result`.** Use the language's idiom. The point, fewer code paths, holds either way: return empty collections rather than null.

## 6. Anti-patterns to avoid or push back on

Push back as in Section 1: once, briefly, with a simpler option.

- Abstractions with one use: an interface with one implementation, a factory, a strategy, visitor or plugin registry for two cases.
- Deep inheritance and class taxonomies; virtual dispatch over many small heap objects in hot loops; a variant per kind when the kinds share most fields and features cut across them.
- Code organized by domain noun when the work is a transform over data; ECS adopted as a blanket pattern.
- Getter/setter ceremony around plain data; private fields hiding state from the code that processes it.
- DI containers, service locators and event buses "for flexibility"; functions split to hit a line count.
- Microservices as the default; a network call introduced to solve a factoring problem.
- `malloc`/`free` or `new`/`delete` scattered per object; reference counting used to work out lifetimes after the fact; teardown code for memory that lives until exit.
- (C) Zero-fill as initialization in new code unless the codebase uses ZII (`calloc`, `memset(&s, 0, ...)`, `= {0}`); zeroing every arena push; C99+ features (`//`, declarations in `for`, VLAs, designated initializers, compound literals) or positional struct initializers in new Dependable C, except the read-only nil object.
- (C/C++) `int` for sizes, counts and indices; `for (i = count - 1; i >= 0; i -= 1)` on an unsigned `i`; unchecked `count - 1`; mixed-sign comparisons; a boolean typedef or `== TRUE`; a bit-flag word typed as a boolean.
- NULL-check soup (`if (a && a->b && a->b->c)`), swallowed errors, silent success on mutations.
- Hidden state: singletons, statics spread across files, implicit "current" globals, caches that can't be removed without changing behaviour, dirty flags everywhere.
- Dependencies off the short list that the user didn't ask for: a parsing library for a simple format, SDL or raylib for a window a thin platform layer could open, a framework for one feature; unpinned code resolved at build or deploy time.
- Towers of build steps: generators driving generators, builds that take minutes.
- Large speculative diffs: rewrites of working code, new persistent state to fix a bug, a mechanism that duplicates an existing one.
- Complexity for speed nobody measured; clever code: macros that invent syntax, ambiguous operator overloads, positional boolean arguments.

## 7. Reviewing

When reviewing someone else's code: correctness, security and data-loss issues first, then style. Label each comment **blocking** or **suggestion**; this skill's style preferences, including Section 5, are suggestions. Comment only on what the change introduces, not on the codebase's existing conventions (its dialect, ZII, its UI framework). For a new hierarchy or abstraction, ask how many real uses there are and whether a fat struct with flags or a `switch` would read more directly, and show the smaller alternative.

Checklist (for your own changes and for reviews):
- [ ] Do I understand the data (count, access pattern, which fields go together, which transforms) and the existing code's reasons?
- [ ] Is new code organized around the data and its transforms, with each transform readable in one place?
- [ ] Is this the specific, direct version, with each abstraction earned by a second instance of the same operation?
- [ ] Does it reuse the codebase's mechanisms, conventions and dialect? Is the diff as small as it can be?
- [ ] Is anything pessimized (allocation, copying, layers, per-item virtual calls, per-item queries)? Is anything complicated for speed nobody measured?
- [ ] Do lifetimes have clear owners? Are allocations grouped, does the caller choose where results live, and are scratch arenas passed as parameters (in Odin: `context.temp_allocator`, freed per frame or request)?
- [ ] (C) Is it Dependable C (builds with `-std=c89 -pedantic` and later standards, portability in one header, no UB)? Does one init function set every field, with no zero-fill (unless the codebase uses ZII) and nil objects as the only brace initializers? `module_noun_verb` names, `sizeof *p`? Booleans `int` (results, locals) or `U8` (stored), bit-flag words `U32`/`U64`, never compared with `TRUE`? Counts, sizes and indices unsigned, no unchecked subtraction or mixed-sign comparison, clean under `-Wsign-compare -Wsign-conversion`?
- [ ] Do error paths reuse the main path? Are bugs loud in debug builds, bad input reported as data, nothing swallowed?
- [ ] Is all state derived or visible? Do mutations report what they changed?
- [ ] Does the API read at the call site (named constants, option structs), with complete granularity?
- [ ] Is each new dependency on the short list or requested, and vendored, pinned and wrapped? Are hand-written parsers of untrusted input bounds-checked and fuzzed? Is the build still one quick command?
- [ ] For web code: the right architecture for the use case, parameterized SQL, escaping by default, CSRF tokens signed over the session and checked once after routing, authorization on id-taking endpoints (`references/web.md`)?
- [ ] Is there a focused test, and are performance claims backed by a measurement?
- [ ] Could a single person read, step through and own this?

## 8. References

| Task | Read |
|---|---|
| Portability header, base types, unsigned habits, booleans and flags | patterns §1 |
| Arenas, explicit scratch, String8 | patterns §2-3 |
| Explicit init, fat structs, sum types, nil structs, handles | patterns §4-6 |
| Immediate-mode UI loop, fat UI box | patterns §7 |
| Compression before/after; result AND errors | patterns §8-9 |
| Data layout, SoA, hot/cold, existential processing | patterns §10 |
| Build script, unity build | patterns §11 |
| C++, Zig, Odin, Rust translations | patterns §12 |
| Web apps (optional): server-rendered feature, swap script, escape helper, client-side immediate mode | `references/web.md` |
| Why a rule exists, exact sources | the author files below |

- [references/patterns.md](references/patterns.md): compile-tested C for all of the above, and the low-level translations.
- [references/web.md](references/web.md): the optional web material.
- [references/handmade.md](references/handmade.md): the manifesto, jams, platform layers, build scripts, up-front allocation, hot reload, the stance on AI-generated code.
- [references/casey-muratori.md](references/casey-muratori.md): semantic compression, granularity, non-pessimization, API design, IMGUI.
- [references/ryan-fleury.md](references/ryan-fleury.md): arenas, ZII, nil structs, errors as data, handles, UI_Box, the layered codebase.
- [references/eskil-steenberg.md](references/eskil-steenberg.md): Dependable C, explicit initialization, naming, long functions, debug allocators, opaque APIs, format design.
- [references/data-oriented-design.md](references/data-oriented-design.md): Acton, Fabian, Llopis, Kelley; layout, existential processing, measurement.
- [references/bret-victor.md](references/bret-victor.md): immediate connection, show the data, Magic Ink.
- [references/future-of-coding.md](references/future-of-coding.md): visible state, feedback, Out of the Tar Pit, Naur's theory building.
- [references/carson-gross-grug-htmx.md](references/carson-gross-grug-htmx.md): grug, locality of behaviour, hypermedia and htmx, vendoring.
