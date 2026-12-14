# Ryan Fleury

Writes the blog Digital Grove (rfleury.com now redirects to dgtlgrove.com; the older UI series lived at ryanfleury.substack.com). Works at Epic Games Tools (formerly RAD Game Tools) on the RAD Debugger. Previously Metadesk at Dion Systems. Speaker at Handmade Boston, Handmade Seattle and the Better Software Conference.

## Thesis

Most complexity comes from codepaths and lifetimes that multiply. So design data and interfaces that remove cases instead of handling them: lifetimes in arenas, zero as a valid state, nil structs instead of NULL, errors as ordinary data, handles and keys instead of pointers, immediate-mode UI built from flag-composed boxes, and a flat layered codebase.

*Skill default differs (code style):* the C snippets in this file show Fleury's own style: C99+, `//` comments, ZII, `push_array(arena, T, n)` with the type named, his names (`x_from_y` conversions such as `entity_from_handle`, enum values like `UI_BoxFlag_Clickable`), and his base layer's `B32` boolean type. The skill's own C (patterns.md) uses Dependable C, explicit initialization, `sizeof *p` allocation (`mesh = (Mesh *)arena_push(arena, sizeof *mesh);`), Steenberg's naming (`module_noun_verb`, `entity_get`, enum values like `UBF_CLICKABLE`), and no boolean typedef: `int` for boolean results and `U8` for stored flags, after dependablec.org (patterns §1). See `../SKILL.md`, Section 5.

## Memory and lifetimes

### Arenas instead of per-object malloc/free
Allocations that die together go in one arena, released once. The arena is "a handle to which allocations are bound", and "the requirement to deallocate any allocation disappears." A narrower interface than malloc/free removes leaks, double frees, use-after-free and teardown-order bugs.
```c
Arena *arena = arena_alloc();
Mesh  *m     = push_array(arena, Mesh, 1);
m->verts     = push_array(arena, Vec3, n);
...
arena_release(arena);           // one release, any number of allocations
```

### The caller chooses the lifetime
A function that returns allocated data takes `Arena *`: `String8 str8_from_u64(Arena *arena, U64 v, ...)`. The callee never frees, and there's no matching `_free` function.

### Scratch arenas with conflicts; temp scopes
Sketch in RAD Debugger style; `str8_split_path` and the three-argument join are assumed here. patterns.md §3 has a runnable `str8_split` and `str8_list_join_separator`.
```c
String8 path_normalize(Arena *arena, String8 path) {
  Temp scratch = scratch_begin(&arena, 1);   // guaranteed not to be `arena`
  String8List parts = str8_split_path(scratch.arena, path);
  ...
  String8 result = str8_list_join(arena, &parts, &join_params);   // persists (Fleury's join takes separator params)
  scratch_end(scratch);                      // intermediates vanish
  return result;
}
```
Two thread-local scratch arenas are enough for any call depth. Use `temp_begin`/`temp_end` for nested temporary scopes on one arena.

*Skill default differs:* the skill passes scratch arenas explicitly. A function that needs temporary memory takes the scratch arenas (or a context struct holding them) as a parameter: `path_normalize(Arena *arena, Scratch *scratch, String8 path)` (patterns §2). Thread-local scratch stays available as an option through the portability header's `THREAD_LOCAL`, which is the skill's addition. The skill's `scratch_begin` takes the `Scratch` and one output arena (or NULL), not Fleury's conflicts array and count; a function with two output arenas that might both be scratch needs a third scratch arena, which is rare (patterns §2).

### Frame arenas
Clear an arena every frame for per-frame data. Keep two and swap if you need last frame's data.

### Reserve big, commit lazily
Reserve a large virtual range and commit pages on demand, or chain blocks. Nothing relocates, so pointers stay stable.

### Don't free program-lifetime memory
The OS reclaiming memory at exit is "the ultimate garbage collector". Skip teardown code for it.

## Removing codepaths

### Zero Is Initialization (ZII)
Design every type so all-zero bytes is a valid empty state. Then `{0}`, `memset`, zeroing arena pushes and fresh OS pages all give usable values. (The term is generally credited to Casey Muratori/Handmade; Fleury uses and explains it.)

*Skill default differs:* this skill defaults to Steenberg's explicit initialization instead (see `../SKILL.md`, Section 5, and patterns §4). Use ZII when the codebase already does.
```c
String8List list = {0};                       // valid empty list
for (String8Node *n = list.first; n != 0; n = n->next) { ... }   // runs zero times
```

### Nil structs instead of NULL
A read-only global nil instance whose pointers point to itself. Failed lookups return `&nil`, never 0, so callers chain reads and check at most once. Writes to nil crash because it lives in read-only memory.
```c
// Fleury's five-link tree node (parent, first, last, next, prev); `read_only` is his
// section-attribute macro. patterns.md §5 uses a smaller Node, so this initializer doesn't fit there.
read_only global Node nil_node = {&nil_node, &nil_node, &nil_node, &nil_node, &nil_node};
Node *n = child_from_name(child_from_name(child_from_name(root, a), b), c);   // no ifs
if (n != &nil_node) { ... }
```
RAD Debugger has `ui_nil_box`, `ui_box_is_nil`, and `CheckNil`/`SetNil` variants of its list macros. Critics say this can silently hide failed lookups.

*Skill default:* the skill follows Fleury here. Its nil object is the one exception to explicit initialization: a brace-initialized `static const` (patterns §5), which gets the same read-only memory without a section-attribute macro. Stale handles resolve to a separate `static const` nil entity rather than a writable pool slot (patterns §6).

### An error case is just a case
"An error case is simply a case." Each branch multiplies paths to test. Let failure flow through the same codepath as success: empty results, nil, zero counts. "Fewer codepaths means those codepaths receive more programming time."

### Result AND errors, not result OR error
"error information ought to be available in addition to, rather than instead of, 'valid data'."
```c
typedef struct ParseResult { Node *root; MsgList msgs; } ParseResult;   // root may be &nil_node
ParseResult r = parse(arena, text);
for (Msg *m = r.msgs.first; m; m = m->next) report(m);
walk(r.root);   // works even on failure
```
This is Metadesk's `MD_TokenizeFromText` pattern. Fleury argues against sum-type error returns and against tagged unions keyed on kind.

*Skill default differs:* the skill keeps result AND errors for parsers, validators and importers whose partial results are useful, but uses the language's sum type (a Rust enum, a C tag plus union) for small closed sets such as a plain Result, tokens, AST nodes and messages (see `../SKILL.md`, Section 5).

### Fail early, in shallow frames
Do the things that can fail (big reservations, opening files) once, near the top of the stack, before real work. Deeper code then assumes success.

### Per-thread error log
Each thread keeps a log (arena plus message list) that can carry strings, call stacks and locations, and execution continues. No errno, no exceptions. (RAD has `base_log.h`; its exact API was not inspected.)

## References between things

### Generational handles, not pointers
"never (or only in very rare scenarios) store pointers to entities."
```c
typedef struct Handle { Entity *slot; U64 gen; } Handle;
Entity *entity_from_handle(Handle h) { return (h.slot && h.slot->gen == h.gen) ? h.slot : &nil_entity; }
```

### Keyed caches behind lookups
Replace `LoadTexture`/`Unload`/`NeedsReload` bookkeeping in callers with `texture_from_key(key)`. The lower layer owns loading, hot reload, eviction and async filling. Callers hold keys, not resource pointers.

## UI

### Immediate mode with a keyed cache
Build the hierarchy "every frame ... from scratch, through a unified codepath". Showing or hiding is an `if`. Cross-frame state (hot_t, active_t, scroll) lives in a hash table keyed by hashing the label: `"label##id"` hashes the whole string but shows "label"; `"###id"` hashes only the id. Boxes not touched in a frame are pruned. "immediate mode APIs offer a remarkably useful tool in eliminating effective codepaths."
```c
if (ui_clicked(ui_button(str8_lit("Save##file_menu")))) save();
```

### One-frame input lag
Hit-test against last frame's layout; render with the new one. "An interface that a user is actively interacting with should be static across time."

### Fat struct plus feature flags
One `UI_Box` type (called `UI_Widget` in Part 3) with flags: Clickable, DrawText, DrawBorder, DrawBackground, Clip, AnimateX... "we can prepare up-front for 2^N possible feature combinations by implementing codepaths for only N features." A button "becomes only a helper function that implements a very common case." Interaction returns a struct (`UI_Signal`, called `UI_Comm` in Part 3), not a bool.
```c
UI_Box *b = ui_build_box_from_string(UI_BoxFlag_Clickable|UI_BoxFlag_DrawText|UI_BoxFlag_DrawBorder, str);
UI_Signal s = ui_signal_from_box(b);
```
The idea applies beyond UI: when features cross-cut, prefer a fat struct whose fields are always valid, plus flags, over tagged unions or inheritance.

*Skill default:* the skill uses the fat struct exactly when features cut across kinds and combine, and the language's sum type for small closed sets whose members share little (see `../SKILL.md`, Section 5).

### Semantic sizes and a layout pass
Boxes declare per-axis sizes (`ui_px`, `ui_text_dim`, `ui_pct`, `ui_children_sum`) with a strictness; a separate pass solves rectangles. Builder code never computes pixel rects. (Size kinds verified from `ui_core.h`; the algorithm details are in paywalled parts.)

### Animation by approaching floats
Per-box floats move a fraction toward their target each frame: `t += (target - t) * rate`. No tween or timeline objects. (Formula from memory and RAD code.)

### UI as communication
Aim for the smallest ratio of bits sent to useful bits received. Use standard widgets, signifiers and animated feedback. Keep per-screen builder code small by putting machinery in a core with escape hatches.

## Data structures and code organization

### Intrusive linked lists in arenas
"linked lists are one of the most powerful data structures in simplifying and upgrading code". In arenas they don't relocate, so pointers stay stable. Chunk several elements per node. One node can carry several link sets (sibling list, child list, hash chain). Small macros (`SLLQueuePush`, `DLLPushBack`, `DLLRemove`) instead of a generic container library.

### String8
`{U8 *str; U64 size;}`. Slicing (`str8_substr`, `str8_prefix`, `str8_skip`, `str8_chop`) allocates nothing. Allocating operations take an arena (`push_str8f`, `push_str8_copy`). Build output in a `String8List`, join once. See `patterns.md`.

### Flat layered codebase
- `base/`: no prefix, no dependencies. Types, arenas, strings, math, list macros, thread context, logging.
- `os/core`, `os/gfx`: abstract platform APIs, one implementation per OS.
- Feature layers with short prefixes (`ui_`, `rd_`, `di_`).
- Types Capitalized, functions lower_snake, conversions named `x_from_y` (`str8_from_u64`, `entity_from_handle`). (*Skill default differs:* the skill names functions `module_noun_verb` after Steenberg; a codebase that uses `x_from_y` keeps it.)
- `internal` / `global` / `local_persist` macros make `static` intent clear. Keep it "fairly flat".

### Multi-core by default
"a lane is simply one thread within a potentially-temporary group of threads, all executing the same code." Each lane takes `LaneRange(count)`, synchronizes with `LaneSync()`, and serial steps are gated on `LaneIdx()==0`. Single-core is LaneCount()==1. Split work evenly (up front, atomic counter, or radix sort).

## Quotes

- "almost all memory management problems are simpler than they first appear" (arena article)
- "an interface itself is defined by exposed guarantees or constraints" (arena article)
- "the arena solution is simpler and faster by every important metric" (arena article)
- "An error case is simply a case." (errors article)

## Tensions

- RAII, smart pointers, GC, Rust ownership: he says RAII "generates code, not simplicity". Arenas plus handles cut against ownership types.
- Option/Result and "make illegal states unrepresentable": he prefers result AND errors and nil objects.
- "Linked lists are slow" folklore and strict SoA purists: he defends arena-allocated chunked lists. The fat `UI_Box` is AoS and pointer-heavy, optimized for fewer codepaths, not cache layout.
- Casey's semantic compression says write then compress; Fleury designs core APIs (box flags, arenas) more up front.
- Eskil Steenberg: long explicit names and few macros, and he discourages zero-initialization. Fleury: short prefixes, `x_from_y`, heavy macros, ZII.
- Grug might call clever list macros a "complexity demon".

## Sources

- Untangling Lifetimes: The Arena Allocator: https://www.dgtlgrove.com/p/untangling-lifetimes-the-arena-allocator
- The Easiest Way To Handle Errors Is To Not Have Them: https://www.dgtlgrove.com/p/the-easiest-way-to-handle-errors
- The Codepath Combinatoric Explosion: https://www.dgtlgrove.com/p/the-codepath-combinatoric-explosion
- UI Part 1/2/3: https://www.dgtlgrove.com/p/ui-part-1-the-interaction-medium , https://www.dgtlgrove.com/p/ui-part-2-build-it-every-frame-immediate , https://www.dgtlgrove.com/p/ui-part-3-the-widget-building-language
- In Defense Of Linked Lists: https://www.dgtlgrove.com/p/in-defense-of-linked-lists
- Multi-Core By Default: https://www.dgtlgrove.com/p/multi-core-by-default
- RAD Debugger: https://github.com/EpicGamesExt/raddebugger (see `src/base/base_arena.h`, `base_strings.h`, `base_core.h`, `base_thread_context.h`, `src/ui/ui_core.h`)
- Enter The Arena (Handmade Boston 2023): https://handmadecities.com/media/boston-2023/enter-the-arena/ (no transcript found)

Gaps: UI Part 4 onward and "Asynchronously Filling & Evicting Caches" are paywalled. There is no standalone "base layer" essay; that guidance comes from the RAD Debugger README and source.
