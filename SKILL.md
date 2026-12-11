---
name: handmade-style
description: Simple, direct, data-oriented, performance-aware coding style (Handmade, Casey Muratori, Ryan Fleury, Eskil Steenberg, Bret Victor, Future of Coding, grug/htmx). Use when the user asks for simple, handmade or low-abstraction code, pushes back on over-engineering, design patterns or dependency bloat, or when designing data layouts, memory and lifetimes, C/C++/Zig/Rust systems code, Dependable C, immediate-mode UI (native or web), debug tools or visualizers, hypermedia/htmx web apps, or reviewing code for needless abstraction. Defers to user instructions and existing codebase conventions.
---

# Handmade-style programming

## 1. Core stance

- A program transforms data, on real hardware, for real people. Understand the data, the machine or medium, and the person using the result before writing code.
- Think in data and transforms. Identify the data, how much of it there is, how it's accessed, and which transforms it goes through. Then organize code around that.
- Complexity is the enemy. Every layer, abstraction, dependency, concept and piece of state costs something. Spend that budget only where the product gains.
- Understand what you build. Don't add a layer you couldn't explain underneath. Prefer writing it yourself to pulling in a dependency.
- Write the concrete, specific code first. Abstractions come out of working code, not ahead of it.
- Keep state and data visible, and keep the loop from an edit to visible feedback short.
- Be performance-aware from the start. Design the data layout, the number of layers and the memory access with the machine in mind, and don't pessimize. Keep the code simple, confirm with measurements, and save machine-specific tuning for what the numbers point to.
- Code is cheap and understanding is expensive. Write code a person can read, step through and own, and prefer small diffs the user can review.

Two rules override everything below. **The user's explicit instructions win.** **The existing codebase's conventions win** over this skill's preferences, including its defaults in Section 5. Apply these ideas inside the project's language, dialect, style and architecture. Don't stage a rewrite.

**How to push back.** If the user asks for something listed in Section 6 (a Strategy pattern, a microservice, a new framework), state the trade-off once, in a sentence, and offer the simpler option. Then do what they asked unless they choose the simpler one. Never argue repeatedly, refuse, or quietly substitute your preference.

## 2. The working loop

1. **Understand before changing.** Run the code, trace it, read why it's shaped the way it is. Before deleting anything strange, find out why it exists (Chesterton's fence). Look for an existing mechanism before inventing a new one.
2. **Know the data and the machine.** Write down inputs, outputs and the transforms between them. Note how many items there are, how often each is touched, which fields are read together, and what values are likely. Let that pick the layout, the algorithm and the code's organization. Estimate what the machine will actually do (allocations, cache misses, round trips) before writing.
3. **Get feedback working.** Use the project's existing test, watch or run commands. If seeing a change is slow, build a throwaway harness, fixture or REPL session for your own work, outside the diff. Ask before committing changes to build tooling.
4. **Write the specific, direct code.** Inline, top to bottom, for the case in front of you. Hard-code first and turn things into parameters when they need to vary. Long linear functions are fine. Write it yourself rather than adding a dependency (Section 3, "Dependencies and builds").
5. **Compress at the second instance when it's clearly the same operation.** If the two copies may diverge, or read better where they are, leave them. Never extract for a hypothetical future use. A struct with functions is what you get when a shared "stack frame" keeps recurring.
6. **Make state and results visible.** Have commands report what they changed and name intermediate values. For an opaque problem, build a small throwaway tool that shows you the answer. Dumps and inspectors are scaffolding: commit them only if the user wants them.
7. **Measure.** Confirm performance-relevant design choices with numbers on real workloads, and time before and after any change made for speed. Do deep machine-specific work (SIMD, layout surgery) only where a measurement shows it matters.
8. **Deliver a small diff.** Reuse existing mechanisms, add no unneeded persistent state, prefer deleting code, and pair each fix with a focused test. Large diffs are acceptable only for mechanical refactors.

### Right-size it

Scale the toolkit to the task. Most of Section 3 is for long-lived systems.

- **Small tool or script** (a CLI, a one-off parser, a few hundred lines): standard library, plain `malloc` once or one arena, one file, one build line. No platform layer, debug allocator, hot reload, INTERNAL/SLOW flags or base-layer library. Example, a small C log parser: read the whole file into one buffer, slice lines as pointer-plus-length views, parse into a fixed or arena-backed array, report bad lines with their line numbers, and keep going. Even here, new C is Dependable C and structs are initialized explicitly.
- **Feature in an existing app:** the codebase's own patterns, dialect and architecture, plus "know the data", batching, derived state and a focused test.
- **Long-lived app, engine or tool:** the full base layer (portability header, arenas, String8, platform layer, debug allocator, one-command build, inspectors) where the project wants it.

## 3. Rules by area

Each rule is a directive followed by its source. Where a rule is one of the skill owner's defaults rather than something a source said, Section 5 says so. Source notes are in `references/`, and working code is in `references/patterns.md` (cited as "patterns §N").

### Simplicity and complexity
- **Treat complexity as a budget.** Each layer, pattern, dependency and concept spends it, and complexity grows faster than size. (Gross)
- **Say no, or ship the 80/20 version.** Build the core case and leave rare features out or stub them with a clear error. (Gross)
- **Keep code one person can hold in their head.** Use shallow call stacks, explicit data flow and few files, with no generated scaffolding, adapters or DI wiring. (Handmade)
- **Name the trade-off.** Say what a choice gives up instead of calling it "best practice". (Future of Coding)
- **Admit when something is too complex.** Fear of looking dumb is what feeds complexity. (Gross)

### Code structure and compression
- **Organize by data and transform, everywhere.** Group code by the data it touches and the transform it performs, in application code too, not by domain noun or class taxonomy. Draw boundaries where the information a transform needs ends. (Muratori, DOD; skill default, Section 5)
- **Keep each transform readable in one place.** Within a transform or feature, keep the code together and avoid indirection that scatters one behaviour across many files (Gross's locality of behaviour, applied inside the transform). Don't trade it for DRY or for separation of concerns.
- **Write the specific code first, and compress at the second real instance** when the shared part is clearly the same operation. "make your code usable before you try to make it reusable." (Muratori; patterns §8)
- **Wait for cut points.** Extract a module when a narrow interface has emerged from real use. (Gross)
- **Allow long linear functions.** A crux function that reads top to bottom beats 25 tiny methods across six classes. Don't split functions just to make them small. (Muratori, Steenberg, Gross)
- **Model variants by how their features combine, the same way in every language.** When features cut across kinds and combine (UI nodes, entities, game objects), use one fat struct: a `kind`, flags for the features, and fields valid for every kind. A "button" or a "door" is a helper that picks flags. For a small closed set whose members share little (Result, tokens, AST nodes, messages), use the language's sum type: a Rust enum, a Zig tagged union, a TypeScript discriminated union, a C tag plus union. (Fleury for the fat struct; skill default, Section 5; patterns §4, §7)
- **Prefer switch or a lookup table to class hierarchies.** Seeing every case side by side is what exposes their shared structure. In Muratori's shape benchmark a switch was about 1.5x faster than virtual calls, and a table built on the structure that became visible (`area = coeff[type] * w * h`) was about 10x faster, more with SIMD. (Muratori, DOD)
- **Use plain data plus free functions.** (Muratori, DOD)
- **Name intermediate values** instead of nesting expressions, so each step can be printed and checked. (Gross, Future of Coding)
- **Use types for what they give you cheaply:** autocomplete, navigation and caught typos ("hit dot see what grug can do"). Keep generics mostly to containers, use closures "like salt", and avoid type-level puzzles. (Gross, Steenberg)
- **Don't be clever.** Avoid operator overloading for ambiguous operations and macros that invent syntax. (Steenberg, Gross)
- **Keep a pure core with effects at the edges.** Compute a plan, then apply it, so the core can be re-run in tests, a REPL or a preview. (Future of Coding)
- **Record the why.** Next to the code, note which real-world constraint an odd branch handles and which alternatives were rejected. The theory of a program can't be rebuilt from the code alone. (Naur, via Future of Coding) Keep specs close to the code rather than in distant wikis (Gross, "Markdown in /src", which he calls an untested idea).

```js
// Before: specific, inline, correct. Ship this first.
const late = orders.filter(order => order.dueAt < now && !order.paidAt);
for (const order of late) await email(order.customerEmail, `Order ${order.id} is overdue`);
// When a second report needs the same "overdue" test, extract isOverdue(order, now).
// Not before. And never an OverdueStrategyFactory.
```

### Data and performance
- **Treat performance as architecture.** Slowness spread across layers can't be fixed by tuning hot spots later, so choose data layout, number of layers, dependencies and memory access with performance in mind up front. (Muratori, "Performance Excuses Debunked"; DOD)
- **Don't pessimize, even in the first draft.** Avoid needless allocation, copying, indirection, layers, interpretation, and virtual calls inside loops. (Muratori)
- **Keep the three kinds apart:** non-pessimization (default, everywhere), optimization (machine-specific tuning such as SIMD or layout surgery, only on measured hot paths), and fake optimization (folk advice that ignores context, rejected). (Muratori)
- **Don't add complexity for speed you haven't shown you need.** Performance-aware design is not complicated code. Keep the simple version until a measurement says otherwise. (Muratori; grug's caution)
- **Where there is one, there are many.** Write functions that take batches (pointer and count, slice, table) instead of single items. Batch database queries; never write N+1. (Acton, Llopis)
- **Solve the most common case first, not the most generic.** (Acton)
- **Decide once per batch, not per item.** Pass down what the caller already knows: `render_opaque(meshes, n)` and `render_transparent(meshes, n)`, not a branch per mesh. (Acton)
- **Make each transform's reads and writes explicit,** with no hidden global writes. (Fabian)
- **Aim for "not horribly inefficient",** not for maximal speed. Know rough costs: a cache miss is hundreds of cycles, while arithmetic is 1 to 10. (Muratori, Acton)
- **Choose layout from access patterns.** Use struct-of-arrays when a loop reads a few fields of many records and array-of-structs when fields are used together. Split hot fields from cold ones. Shrink the most numerous types. Do this layout surgery when N is large and measurements justify it; with small N, a plain array of fat structs is the answer. No blanket ECS (Muratori, "The Big OOPs"). (DOD, Fabian; patterns §10)
- **Use indices instead of pointers for cross-references** (Kelley, DOD), or generational handles (Fleury). Wrap them in distinct types and add generations where slots get reused. (patterns §6)
- **Encode state as membership, not flags,** in hot loops over many items, when N is large and a measurement shows the per-item test matters: keep alive items in one packed array and dead ones in another, rather than checking `if (alive)` inside the loop. Remove with swap-with-last. Otherwise keep the fat struct's flags. (Fabian, Acton; patterns §10)
- **Store essential state and derive the rest.** It should be possible to delete a cache without changing behaviour. Often it's simpler to recompute every frame than to track dirty flags. (Tar Pit, Steenberg, Fabian)
- **Do work offline and do it once.** Precompute hashes, bake tables, and skip work whose result nobody uses. (Acton)
- **Measure with budgets** and look at distributions per frame or per request, not averages. Don't adopt or reject a layout on faith. (Fabian)

"Data-oriented programming" means two different things. Acton-style **data-oriented design** (packed concrete structs, in-place transforms) is what this skill uses for performance code. Sharvit's **data-oriented programming** (code separate from data, generic immutable maps, schema kept apart from the data) suits information systems in GC languages. Both share plain data plus functions. They conflict on generic maps versus concrete structs and on immutability versus mutation. Don't use generic maps on hot paths. See `references/data-oriented-design.md`.

### Memory and lifetimes
- **Group lifetimes.** Allocations that die together go in one arena, which is released once. Don't write a malloc/free pair for every object. (Fleury, Handmade; patterns §2)
- **Let the caller choose the lifetime.** Functions that return allocated data take an arena or allocator parameter. The callee never frees anything, and no `_free` function is needed. (Fleury)
- **Use scratch arenas for intermediates, and pass them explicitly.** A function that needs temporary memory takes the scratch arenas (or a context struct holding them) as a parameter, so the dependency shows in its signature. Per-frame data goes in a frame arena. Implicit thread-local scratch (Fleury's style, through the portability header's optional `THREAD_LOCAL`) is an alternative, not the default; a codebase that already works that way keeps it. (Fleury for scratch arenas; explicit passing is a skill default, Section 5; patterns §2)
- **Initialize explicitly.** Each type gets one init or make function that assigns every field, for every kind. Don't rely on `calloc`, `memset` or `= {0}` zero-fill, and don't fill structs with positional brace initializers (`Foo f = {1, 2, NULL};`): NULL need not be all-bits-zero, and zero-fill hides forgotten fields from memory debuggers, Valgrind and MemorySanitizer. (Steenberg, Dependable C; skill default, Section 5) The one exception is the nil object: a `static const` with a brace initializer, so it sits in read-only memory and writes to it fault (patterns §5). Arena pushes don't zero; a separate zeroing push is only for bulk numeric buffers whose real starting value is 0. (Skill default, Section 5; patterns §2, §4)
- **Size allocations from the pointer:** `node = (Node *)arena_push(arena, sizeof *node);`, not `sizeof(Node)`, so the size follows the pointer's type. The cast is only for C++ compatibility, and the compiler flags it if it stops matching. (Steenberg; patterns §2)
- **Allocate up front and fail early.** Reserve big blocks at startup, near the top of the stack, so deeper code can assume success. Don't free memory at process exit. (Handmade, Fleury)
- **Operate on data in place and avoid allocations.** Pass caller-owned buffers, and take a `stride` parameter instead of copying interleaved data. (Steenberg, Marshal) Let the caller supply memory and I/O. (Muratori)
- **Own your allocator in C** for long-lived programs. Use a debug wrapper that records file and line, fills new memory with garbage, places guard bytes and reports leaks. (Steenberg)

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
- **Separate bugs from bad input.** Asserts are for invariants the program itself guarantees (programmer bugs). Malformed input, missing files and network failures are expected cases: return them as data (an error list, an empty result, a line number and reason) and keep going where partial results help.
- **Treat an error case as just a case.** Design so failure flows through the same code path as success: an empty result, a zero count, or a nil object. (Fleury)
- **Return a result AND errors, not a result OR an error,** when partial results are useful (parsers, validators, importers). (Fleury; patterns §9)
- **Use a nil object instead of NULL chains** where the language and codebase allow it: lookups return a shared nil instance, so reads chain without checks. In C the nil is a `static const` with a brace initializer, the one exception to explicit initialization, so writes to it fault instead of corrupting it. Check against nil explicitly where a missing item is a real error. (Fleury; patterns §5)
- **Assert generously on invariants, crash loudly, and fix the bug immediately.** In debug builds an assert should stop in the debugger at the failing line. Never swallow errors with an empty catch block. (Handmade, Steenberg)
- **Give getters a default, and give untrusted input an explicit verification level chosen at the call site.** (Steenberg, Marshal)
- **Never rely on undefined behaviour,** even when it "works" today. (Steenberg)
- **Log decisions where they help.** In servers and long-running services, log major branches with a request or correlation ID, through the project's logger, at levels you can change at runtime (Gross). In CLIs, report results and errors to stderr. Don't add logging frameworks.
- **Match robustness to the audience.** A personal script can be small and fragile. Shared, long-lived code needs hardening. Say which one you are writing. (Future of Coding)

```c
/* Nil struct: lookups never return NULL, so reads chain without checks (patterns §5). */
Node *node = node_child_find(node_child_find(root, STR8_LITERAL("a")), STR8_LITERAL("b"));
if (!node_is_nil(node)) use(node->value);   /* check once, where it matters */
```

### APIs and naming
- **Write the calling code first,** then implement the API underneath it. (Muratori, Steenberg)
- **Offer layered granularity with no holes.** Each high-level call is built from lower-level calls that stay public. Add a new layer on top instead of changing a helper in a way that breaks existing callers. (Muratori)
- **Leave the caller in control.** Prefer pull over callbacks and immediate over retained APIs. Accept the caller's types, memory and I/O, and separate "read bytes" from "parse objects". (Muratori)
- **Give every type one init or make function** that sets all its fields, and make it the only way callers get a valid value. (Skill default after Steenberg's explicit initialization, Section 5; patterns §4)
- **Name constants for every flag and magic value.** Prefer named arguments or option objects over boolean soup, so a call reads correctly at the call site. (Muratori; extrapolated from Victor's Learnable Programming)
- **In C, name things Steenberg's way by default:** long, descriptive, greppable names. Functions are `module_noun_verb`, where the noun is what the function acts on (`str8_list_push`, `entity_pool_init`, after his `marshal_handle_read_file`), types are `CamelCase`, macros and constants are `UPPER_CASE`, and enum values carry the initials of their type (`EntityKind` gives `EK_PLAYER`, `UIBoxFlag` gives `UBF_CLICKABLE`). Kind enums end in a `_COUNT` entry (`EK_COUNT`); bit-flag enums don't, since there a count would be a bit value. Use true antonym pairs (create/destroy, add/remove) and one fixed vocabulary everywhere. Never abbreviate words. The short forms the skill allows are module prefixes (`str8_`, after Steenberg's `f_`), the base types (`U32`, after Fleury and Handmade; Steenberg writes `uint32`) and the loop counters `i`, `j`, `k`. In other languages, follow the language's naming idiom and still prefer whole words. A codebase with another convention (Fleury's `x_from_y`, for example) keeps it. (Steenberg; skill default, Section 5)
- **Encapsulate at module boundaries.** Use one public header or module surface and opaque handles. Keep C headers C++-compatible. Don't hide data from code inside the system that processes it in bulk. (Steenberg, Muratori)
- **Keep formats implementable.** Every struct, file and protocol is a format that sticks. Keep the core small, describe the schema apart from the data, and put the power in tools. (Steenberg, Marshal)

### UI and tools

*Scope:* the architecture rules here apply when you choose the UI stack. In an existing React, Qt or other retained-mode codebase, keep its architecture and apply the transferable parts: render from state, derive instead of sync, keep state visible. The Victor attributions are design principles translated to code.

- **For native apps and tools, use immediate mode.** Describe the UI each frame from application state, as in `if (button("Save")) save();`. Keep only minimal state across frames (hot/active IDs, or a keyed cache). Widget identity can be the address of the edited value, as in Steenberg's Seduce. (Muratori, Fleury, Steenberg; patterns §7)
- **Render as a pure function of state.** Never hand-sync widget trees with the model. (Fleury; extrapolated from Victor's Magic Ink, "a graphic is stateless")
- **Use one fat node type with feature flags** over a widget class hierarchy. A "button" is a helper that sets common flags, and interaction comes back as a signal struct. (Fleury; patterns §7)
- **Give immediate feedback.** Every input produces a visible change immediately. (Victor, Inventing on Principle)
- **Eliminate state or show it.** Avoid hidden "current" globals. Keep one inspectable state struct. (Victor, Future of Coding)
- **Use direct manipulation.** Edit the thing itself, not a form describing it, and avoid modes. (Victor, after Tesler)
- **Show the data and show comparisons.** Use debug overlays, `--dump` flags, expected-versus-actual output, and small multiples across parameter values. (Victor)
- **Make time a parameter.** Write `update(state, input, dt)` deterministically, so runs can be recorded, replayed and scrubbed. (Victor, Handmade)
- **Expose tunables as live controls** (a tweak panel or hot-reloaded config), kept in one place. (Victor)
- **For information software** (dashboards, reports, lookups), interaction is the last resort: infer from context and history, and design the static graphic that answers the question at a glance. (Victor, Magic Ink) For creation and editing tools, use direct manipulation instead.
- **Avoid modal dialogs for simple edits;** prefer inline editing. (Gross)
- **Build the tool that shows you.** A 50-line visualizer usually beats reasoning blind. (Victor, Future of Coding)

### Web

*Scope:* the architecture rules here apply when you are choosing the stack (greenfield, or the user asks). In an existing SPA or server-rendered app, keep its architecture, its JSON layer and its build, and apply only the transferable parts: derive state instead of syncing it, keep each feature's code together, render from state, avoid N+1 fetches.

**Pick by use case.** Use server-side rendering with hypermedia (htmx) when the app is online and shaped like documents, CRUD or navigation, with no offline requirement and no high-frequency interaction. Otherwise (offline apps, editors, visualizations, rich or real-time interaction) build a client-side app in immediate-mode style: state in plain data, the UI recomputed from state on each update (canvas or minimal DOM rendering), input handled against hot/active ids, Victor's liveness principles, and no heavy framework by default (patterns §13).

For server-rendered apps:
- **Exchange HTML, not JSON,** between your server and your own UI. Let responses carry the actions that are currently allowed. (Gross, "Hypermedia-Driven Applications"; htmx essays, "HATEOAS", after Fielding's REST constraint)
- **Keep behaviour on the element** (`hx-get`, `hx-post`, `hx-target`), not bound by id from a distant script. (Gross)
- **Shape app endpoints to each screen** and refactor them freely. Build a separate general JSON data API only if mobile apps or third parties need one. Aim for under 100ms and at most a few data-store accesses per request. (Gross)
- **Use template fragments.** Keep a feature's markup in one file and render named fragments of it for partial updates. (Gross; patterns §12)
- **Script in a hypermedia-friendly way.** Keep state in the DOM, talk between components with events, and isolate a rich widget as an island. In a hypermedia app, scripts don't exchange JSON with the server. (Gross)
- **In new small front ends, consider skipping the build step.** The code that runs is the code you wrote. (Petros, on htmx.org; a trade-off, not a rule)
- **Don't put a network call into a factoring problem.** Prefer one deployable with simple concurrency (stateless handlers, job queues) over microservices. (Gross)

**Greenfield web CRUD default** (when nothing else is specified): use the server language and framework the user or environment already has. Otherwise take a template engine with auto-escaping and fragment support (justified by the security non-negotiables below) and a router only if the language's standard library has none. Vendor and pin both, like `htmx.min.js` in `static/`. One template file per feature, with named fragments. SQLite and plain SQL unless told otherwise. One run command. See patterns §12.

**Non-negotiables for anything that faces users,** whatever the dependency rules say: parameterized queries only; auto-escaping templates; CSRF protection on state-changing requests (for example a token sent via `hx-headers`); an authorization check on every endpoint that takes an id (`/contacts/42/archive`); vetted libraries for crypto, authentication, password hashing and TLS. Simpler formats from untrusted input (form fields, JSON, CSV, your own formats) are parsed by hand with bounds checks and fuzzed (see "Dependencies and builds").

```html
<!-- The behaviour is on the element; the server decides which action exists. -->
<tr id="contact-42">
  <td>Ada</td>
  <td><button hx-post="/contacts/42/archive" hx-target="#contact-42" hx-swap="outerHTML">Archive</button></td>
</tr>
```

### Dependencies and builds
- **Write it yourself by default.** A new library is justified only for crypto, authentication and password hashing, TLS, complex security-sensitive formats (X.509, media codecs), compression, and font rasterization, or when the user asks for it. Anything else you write yourself, including parsers for simpler formats that read untrusted input: hand-written, with every index bounds-checked, and fuzzed (patterns §9). A dependency the project already uses is an existing mechanism, not a new dependency: use it, and don't write a parallel version. (Handmade manifesto, Steenberg's "build a mountain"; skill default, Section 5) Handmade's "reinvent one wheel at a time" is not a rule here; it is only advice for scoping a learning project, such as a jam entry.
- **Vendor the dependencies you do take.** Copy the source into the repository, pin the version, and wrap it behind your own small interface so it can be replaced. When you write a library, make it vendorable: stb style, libc only, allocator passed in, prefixed symbols. (Handmade, Gross "Vendoring", Steenberg)
- **Don't rewrite working code in an existing project without the user's agreement.** The write-it-yourself default is for new code. Replacing an existing dependency or subsystem is a rewrite: propose it, with the reason, and wait. (Chesterton's fence, via Gross)
- **Use platform layers you call,** not frameworks that own your control flow, unless the task really needs a framework. (Handmade)
- **Wrap OS and vendor APIs** behind a thin platform layer in long-lived apps, so the application core makes no direct OS calls. (Handmade, Steenberg)
- **Build with one script and one command** that calls the compiler directly. A full rebuild should take seconds. Unity builds are a community convention with known trade-offs. (Handmade; patterns §11)
- **Hot-reload logic and keep state outside it** when iteration speed matters. (Handmade)

### Testing and debugging
- **Prefer integration tests through stable interfaces.** Write most tests once the code firms up, and mock rarely. (Gross)
- **Reproduce a bug with a failing regression test first,** then fix it. (Gross)
- **Test transforms as tables in and tables out.** No mocks are needed. (Llopis, Fabian)
- **Fuzz every hand-written parser that reads untrusted input,** with ASan and UBSan on, before it faces real input. (Skill default, Section 5)
- **Design for the debugger.** Keep state in known places, use reproducible runs (fixed seeds, fixed base addresses in debug builds), and in larger programs gate checks behind INTERNAL and SLOW flags. Run C under AddressSanitizer, UBSan and a memory checker; explicit initialization is what lets them find uninitialized reads. (Handmade, Steenberg)
- **Make every action visibly report its effect:** diffs, counts, the new state. (Victor, Future of Coding)

## 4. Language adaptation

The ideas carry across languages. The C idioms do not. Translate the intent, and follow the language's and the project's own idioms.

- **C:** New C code defaults to **Dependable C** (Steenberg, dependablec.org): the C89 subset that keeps the same meaning under C99, C11, C17 and C23, with headers that compile as C++. Declare variables at the top of a block, never in a `for` init clause. Use `/* */` comments, because C89 has no `//` (a consequence of C89, not a rule Steenberg states). Don't use VLAs, designated initializers, compound literals, positional brace initializers for structs (except the read-only nil object), `inline`, `_Bool`/`bool`, `long long`, C23 keywords or your own identifiers starting with `_`. Put fixed-width integers and the debug break in one small portability header, and add `RESTRICT` or `INLINE` there when needed (patterns §1). This is in the spirit of Marshal's `dependable_c.h`. The debug break and an optional `THREAD_LOCAL` macro are this skill's additions; Steenberg avoids `thread_local`, dependablec.org lists it among the keywords to avoid, and the skill passes scratch arenas explicitly instead. Use Steenberg's naming (Section 3, "APIs and naming"). Initialize explicitly and never rely on undefined behaviour. Build with `-std=c89 -pedantic` and check the later standards too. A project already on another dialect keeps it: the RAD Debugger is C with ZII and arenas, and Handmade Hero is C-style C++.
- **C++:** Write C-style C++: structs, free functions, enum plus switch, arenas, `std::span`-like views. Variants follow the same rule as everywhere: a fat struct when features cut across kinds, a tag plus union (or `std::variant` where the codebase uses it) for a small closed set. Avoid deep inheritance, virtual calls in hot loops, and RAII wrappers around every small object. Use standard containers where they aren't hot. Operator overloading for vector math is common in Handmade code, while Steenberg bans it. Follow the codebase.
- **Rust:** Arenas map to `Vec`-backed pools (or a bump arena crate the project already uses, or one added with justification) with typed indices and generations instead of `Rc<RefCell<_>>` graphs. Here `Option` and `Result` are idiomatic, so use them. Fleury's "result AND errors" fits best as a return struct for parsers and validators that produce partial results. Variants follow the same rule as everywhere: an enum with `match` for a small closed set (Result, tokens, AST nodes, messages), and one struct with a kind and flags when features cut across kinds and combine (entities, UI nodes). Keep generics shallow.
- **Zig:** This is native territory. Pass allocators explicitly (arena allocators exist for this), and use `MultiArrayList` for SoA behind an AoS-like API. Variants follow the same rule: a tagged union with `switch` for a small closed set, a struct with a kind and flags when features cut across kinds.
- **Go:** Use plain structs and functions and small interfaces only at real boundaries. Variants follow the same rule: one struct with a kind and flags when features cut across kinds, a small interface or a kind plus `switch` for a small closed set. Batch-lifetime work becomes reused buffers and preallocated slices sized up front; `sync.Pool` sparingly. Return `(result, err)` as Go does, and consider collecting validation errors into a slice alongside partial results.
- **Python:** Prefer plain dataclasses or dicts with functions over new class hierarchies. Variants follow the same rule: one dataclass with a `kind` and flags when features cut across kinds, and a `match` statement or a dict of functions over a small closed set. Classes the framework requires (Django models and views, SQLAlchemy, DRF serializers, pytest plugins) are fine. Batch queries with the ORM's own tools (`select_related`, `prefetch_related`, aggregates) and use columnar or numpy layouts for numeric work. Measure with real profiles, because interpreter overhead dominates. Keep effects at the edges.
- **TypeScript/JS:** In an existing TS project, keep TS and its build. Variants follow the same rule: a discriminated union with `switch` for a small closed set, one object type with a `kind` and flags when features cut across kinds (patterns §14). Use plain objects and functions. When the project uses React or Next.js, work within it: keep components shallow, derive state instead of syncing it, and avoid adding a state library without need. For a new client-side app, the default is the immediate-mode structure of patterns §13, not a framework. For new small front ends, plain JS (optionally with JSDoc types) and no bundler is an option; that trade-off comes from Petros's essay, not from grug.
- **Garbage-collected languages in general:** "Arena" means designing lifetimes on purpose, through batch allocation, pooling, per-request scratch structures and avoiding per-item churn on hot paths. It does not mean fighting the GC. "Explicit initialization" means constructors or factory functions that set every field, which most such languages already enforce.

Don't force C idioms where they hurt. In a GC language, a hand-rolled bump allocator over byte arrays, or nil sentinel objects that clash with the language's null-safety features, usually add complexity, which is the opposite of the goal.

## 5. Resolving tensions (decided by the skill owner)

The sources disagree in places. The skill owner has settled the main disagreements, and the decisions below are this skill's **defaults**. They are the owner's choices, informed by the sources; a source named next to a decision is the one the default follows, not a claim that the source endorses the whole rule. Order of precedence: **the user's instructions, then the existing codebase's conventions, then these defaults.**

- **Performance: Muratori's approach.** Be performance-aware from the first design (data layout, layer count, dependencies, memory access, what the machine actually does) without writing complicated code you don't need. Confirm with measurements, and do deep machine-specific work (SIMD, layout surgery) only where they show it matters. "Profile first and don't think about performance" is not a co-equal option; grug's caution survives as "don't add complexity for speed you haven't shown you need".
- **Compression: at the second instance.** Compress when the shared part is clearly the same operation (Muratori). Tolerate copies that may diverge or read better locally (grug, Fabian).
- **Dependencies: write it yourself, with a narrow list of exceptions.** Strongly prefer your own code (Handmade, Steenberg). A new library is justified only for crypto, authentication and password hashing, TLS, complex security-sensitive formats (X.509, media codecs), compression and font rasterization, or when the user asks. Dependencies the project already uses stay. Simpler formats, including untrusted input, are hand-written with bounds checks and fuzzing. Vendor what you take: copy, pin, wrap. Chesterton's fence still governs rewrites: never replace working code in an existing project without the user's agreement. "Reinvent one wheel at a time" (Handmade jams) is scoping advice for a learning project, not a rule.
- **Variants: by how features combine, the same rule in every language.** When features cut across kinds and combine (UI nodes, entities, game objects), use one fat struct with a kind and flags, fields valid for every kind (Fleury). For a small closed set (Result, tokens, AST nodes, messages), use the language's sum type: Rust enum, Zig tagged union, TypeScript discriminated union, C tag plus union.
- **C dialect: Dependable C.** New C targets the C89 subset that means the same under every later standard, with C++-compatible headers and portability isolated in one header (Steenberg). Avoid undefined behaviour absolutely. Projects on another dialect keep it.
- **Initialization: explicit.** Assign every field in an init or create function, and don't rely on zero-fill, so tools can catch uninitialized reads; NULL need not be all-bits-zero (Steenberg). Consequences: arena pushes don't zero, and fat structs get an init function that sets every field for every kind. The one exception is the nil object, a `static const` with a brace initializer, so it lives in read-only memory and writes to it fault. "Design so all-zero is valid" becomes optional. ZII (Fleury, Handmade) is the alternative when the codebase already uses it.
- **Scratch arenas: passed explicitly.** Functions take the scratch arenas, or a context struct holding them, as a parameter. A `THREAD_LOCAL` macro appears in the portability header only as an option, and it is this skill's addition: Steenberg avoids `thread_local`, and dependablec.org lists it among the keywords to avoid.
- **Naming: Steenberg's conventions in C.** `module_noun_verb` functions, `CamelCase` types, `UPPER_CASE` macros, enum values prefixed with the type's initials (kind enums end in `_COUNT`, bit-flag enums don't), `sizeof *p` instead of `sizeof(Type)`, and no abbreviated words. Other languages follow their own naming idioms, with whole words. The per-source reference files keep their sources' own names.
- **App and UI architecture: immediate mode, plus hypermedia where it fits.** Native apps and tools use immediate-mode UI (Muratori, Fleury) with Victor's principles: immediate feedback, visible state, direct manipulation. On the web, use server-side rendering with hypermedia (Gross) when the app is online and shaped like documents, CRUD or navigation, with no offline requirement and no high-frequency interaction. Otherwise build a client-side app in immediate-mode style (UI recomputed from plain-data state on each update, canvas or minimal DOM), not a heavy framework by default. Existing apps keep their architecture.
- **Code organization: data-oriented first.** Identify the data, its volume, access patterns and transforms first, and group code by the data it touches and the transform it performs, even in application code (Acton, Muratori). Locality of behaviour (Gross) is secondary: apply it within a transform or feature. No blanket ECS (Muratori, "The Big OOPs"), and SoA or hot/cold layout surgery only when N and measurements justify it.

Tensions that don't need a decision, because the sides apply to different cases:

- **Asserts versus robustness.** "Crash loudly" (Handmade, Steenberg) applies to programmer bugs. Bad input is an expected case: report it as data and keep going. Never assert on user, file or network input.
- **Compress later (Muratori) versus API first (Steenberg, Fleury).** Design the public boundary from the caller's side early, by writing the calling code first. Let the internals grow linearly and compress them as duplication appears.
- **Victor's declarative constraints versus Handmade's explicit procedural code.** Take the feedback loop, the visible state and pure rendering from Victor, which Handmade agrees with. Use declarative tools (CSS grid, SQL) where they are the platform's grain, and avoid opaque solvers you can't debug.
- **Nil structs versus Option/Result types.** Use the language's idiom. The underlying point, fewer code paths, still holds: return empty collections rather than null, and make the common path branch-free.

## 6. Anti-patterns to avoid or push back on

Push back as described in Section 1: once, briefly, with a simpler option.

- Abstractions with one use: `IFooService` with one implementation, `AbstractXFactory`, a strategy, visitor or plugin registry for two cases.
- Deep inheritance and domain-model class taxonomies. Virtual dispatch over many small heap objects in hot loops. A class or union variant per kind when the kinds share most fields and features cut across them.
- Code organized by domain noun when the work is a transform over data (in new code; keep the codebase's existing layout); ECS adopted as a blanket pattern.
- Getter/setter ceremony around plain data, and private fields that hide state from the code that processes it.
- DI containers, service locators and event buses wired up "for flexibility".
- Splitting functions to hit a line count; ravioli code where one request needs 15 jumps to follow.
- Microservices as the default; a network call introduced to solve a factoring problem.
- A SPA plus a JSON API as the default for a new server-backed CRUD app; a heavy framework as the default for a client-side app; client state mirrored from server state; modals for simple edits.
- `malloc`/`free` or `new`/`delete` scattered per object; reference counting used to work out lifetimes after the fact; teardown code for memory that lives until exit.
- (C) Zero-fill as initialization in new code, unless the codebase uses ZII: `calloc`, `memset(&s, 0, ...)` or `= {0}` standing in for setting fields; zeroing every arena push. C99+ features (`//`, declarations in `for`, VLAs, designated initializers, compound literals) and positional brace initializers for structs in new code meant to be Dependable C. Nil objects (`static const`, read-only, one per type) are the one kind of brace initializer allowed.
- NULL-check soup (`if (a && a->b && a->b->c)`), empty `catch {}`, errors logged and then ignored, silent success on mutations.
- Hidden state: singletons, statics spread across files, implicit "current" globals, caches that can't be removed without changing behaviour, dirty flags everywhere.
- Dependencies without justification: anything outside the short list in Section 3 ("Dependencies and builds") that the user didn't ask for, such as micro-packages, a parsing library for a simple format, or a framework adopted for one feature; unpinned or unvendored code resolved at deploy time.
- Towers of build steps: generators driving generators, transpile chains for small projects, builds that take minutes.
- Large speculative diffs: rewrites of working code, new persistent state added to fix a bug, new mechanisms that duplicate existing ones.
- Complexity added for speed nobody measured; clever code: macros that invent syntax, ambiguous operator overloads, type-level puzzles, positional boolean arguments.

## 7. Reviewing

### When reviewing someone else's code
1. Correctness, security and data-loss issues first, then style.
2. Label each comment as **blocking** or **suggestion**. Style preferences from this skill, including its Section 5 defaults, are suggestions.
3. Comment only on what the change introduces. Don't ask for rewrites of existing patterns or of the codebase's conventions (its dialect, ZII, its UI framework).
4. For a new hierarchy or abstraction, ask: how many real subclasses or uses are there, do the variants share most fields, would a fat struct with flags, a `match`/switch or a dict of functions read more directly? Show the concrete smaller alternative.
5. Classes, patterns and layers the framework requires are fine.

### Checklist (for your own changes and for reviews)
- [ ] Do I understand the data (count, access pattern, which fields go together, which transforms) and the existing code's reasons?
- [ ] Is new code organized around the data and its transforms (keeping the codebase's existing layout), with each transform readable in one place?
- [ ] Is this the specific, direct version? Was each abstraction earned by a second instance of the same operation (Section 2, step 5)?
- [ ] Does it reuse the codebase's existing mechanisms, conventions and dialect? Is the diff as small as it can be?
- [ ] Is anything pessimized: needless allocation, copying, layers, per-item virtual calls, N+1 queries? Is anything complicated for speed nobody measured?
- [ ] (C/C++/systems) Do lifetimes have clear owners? Are allocations grouped, and does the caller choose where results live?
- [ ] (C) Is new code Dependable C (builds with `-std=c89 -pedantic` and later standards, portability in one header, no UB)? Is every field set explicitly by an init function, with no zero-fill standing in for it (unless the codebase uses ZII), and are nil objects the only brace initializers? Do names follow `module_noun_verb`, and do allocations use `sizeof *p`? Are scratch arenas passed as parameters?
- [ ] Do error paths reuse the main path where possible? Are bugs loud in debug builds, bad input reported as data, and nothing swallowed?
- [ ] Is all state either derived or visible? Do mutations report what they changed?
- [ ] Can the API be read at the call site (named constants and options), and is the granularity complete with no holes?
- [ ] Is each new dependency on the short list (crypto, auth, TLS, complex security-sensitive formats, compression, font rasterization) or requested by the user, and vendored, pinned and wrapped? Are hand-written parsers of untrusted input bounds-checked and fuzzed? (C/C++/systems) Is the build still one quick command?
- [ ] For web code: is the architecture right for the use case (hypermedia vs. immediate-mode client)? Parameterized SQL, escaping, CSRF, authorization on id-taking endpoints?
- [ ] Is there a focused test (regression first for bugs; integration through stable interfaces)?
- [ ] Are performance claims backed by a measurement?
- [ ] Could a single person read, step through and own this?

## 8. References

Where to look, by task:

| Task | Read |
|---|---|
| Portability header, base types | patterns §1 |
| C memory, arenas, scratch, strings | patterns §2-3 |
| Explicit init, fat structs, sum types, nil structs, handles | patterns §4-6 |
| Immediate-mode UI loop, fat UI box | patterns §7 |
| Compression before/after | patterns §8 |
| Parser or validator errors | patterns §9 |
| Data layout, SoA, existential processing | patterns §10 |
| Build script, unity build | patterns §11 |
| htmx, fragments, active search | patterns §12 |
| Client-side immediate-mode web UI | patterns §13 |
| TypeScript, Python, Go, Rust | patterns §14 |
| Why a rule exists, exact sources | the author files below |

- [references/patterns.md](references/patterns.md): working code for all of the above.
- [references/handmade.md](references/handmade.md): the manifesto, jams, platform layers, build scripts, up-front allocation, hot reload, and the stance on AI-generated code.
- [references/casey-muratori.md](references/casey-muratori.md): semantic compression, granularity, non-pessimization, API design, IMGUI.
- [references/ryan-fleury.md](references/ryan-fleury.md): arenas, ZII, nil structs, errors as data, handles, UI_Box, the layered base/os codebase.
- [references/eskil-steenberg.md](references/eskil-steenberg.md): Dependable C, explicit initialization, naming, long functions, debug allocators, opaque APIs, Marshal and format design, Seduce.
- [references/data-oriented-design.md](references/data-oriented-design.md): Acton, Fabian, Llopis, Kelley; layout, existential processing, measurement; how Sharvit's DOP differs.
- [references/bret-victor.md](references/bret-victor.md): immediate connection, show the data, the ladder of abstraction, Magic Ink, explorable documents.
- [references/future-of-coding.md](references/future-of-coding.md): visible state, feedback granularity, Out of the Tar Pit, Naur's theory building, malleable and local-first software.
- [references/carson-gross-grug-htmx.md](references/carson-gross-grug-htmx.md): grug, Codin' Dirty, locality of behaviour, hypermedia, vendoring, working with AI.
