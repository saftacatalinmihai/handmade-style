# Eskil Steenberg (Hald)

Independent C programmer and game developer (Quel Solaar). Represents Sweden on ISO WG14, the C standards committee. Work includes the LOVE game, the Ministry of Flat UV unwrapper (licensed to Maxon), the Verse protocol, and the Unravel/Marshal project. FreeBSD-licensed C libraries: Forge, Imagine, Betray, Relinquish, Seduce, Testify.

## Thesis

Write code that will compile, run and stay understandable for decades: a dependable C89-compatible subset, explicit wide `module_noun_verb` names, long sequential functions, opaque handles behind one API header, full ownership of memory with a debug allocator, wrapped dependencies, loud crashes, and simple implementable formats with tooling on top.

"In the beginning all you want is results, in the end all you want is control."

## Library glossary (verified on quelsolaar.com and in talks)

| Name | What it is |
|---|---|
| Forge | Base types and constants, memory debugging, vector and matrix math. Prefix `f_`. |
| Imagine | Platform layer: threads, dynamic libraries, directories, settings. |
| Betray | Windows, input, audio. "Like SDL but my own." |
| Relinquish | Thin OpenGL / GL ES wrapper. Prefix `r_`. |
| Seduce | "Fully Scalable 3D GUI toolkit". Immediate-mode style, pointer-as-ID widgets. |
| Testify | Binary file and network pack/unpack with a self-describing debug mode. |
| Verse | Real-time network protocol for graphics data; "will eventually be superseded by Unravel". |
| Unravel | "Reengineer the internet (DNS and up)". |
| Marshal | Serialization and generic data-storage library (2025-2026), the core of Unravel; presented at Better Software Conference 2026 ("Re-Formatting My Internet"). Not a language or game. |
| Dependable C | Documentation site (dependablec.org) describing a dependable C subset: "not a dialect and not a style guide". A `dependable_c.h` header ships with Marshal. |

## Language and portability

### Dependable C subset
Code that a C89 compiler accepts and that keeps its meaning under C99, C11, C17 and C23. No VLAs, no `auto`, no C23 keywords (`bool`, `true`, `false`, `nullptr`, `typeof`, `constexpr`), no identifiers starting with `_`, no C++ keywords in headers. Declare variables at the top of a scope, not in the `for` init clause. "The most important feature of any code is that you can make it compile and run as intended." dependablec.org also calls designated initializers and compound literals "only syntactic sugar" (assign fields to a variable instead), lists `inline` and `thread_local` among the keywords of later C versions to avoid, and suggests a macro when you need `restrict`. It doesn't discuss `//` comments, but C89 has none, so `/* */` is the dependable choice.

*Skill default:* this subset, plus explicit initialization, is the skill's default for new C code (see `../SKILL.md`, Section 5, and patterns §1-2 for a portability header and an arena written this way). *Skill default differs* in one detail: the skill's portability header offers an optional `THREAD_LOCAL` macro, which is the skill's addition, not his. Its own patterns don't use it; they pass scratch arenas explicitly, which keeps clear of `thread_local`.
```c
/* DO */
void buffer_clear(uint8 *buffer, uint count)
{
    uint i;
    for(i = 0; i < count; i++)
        buffer[i] = 0;
}
/* DON'T: for(int i = 0; ...) and char tmp[count]; (a VLA, which "should never have been added to C") */
```

### One portability header
All feature detection (`restrict`, `inline`, `unreachable`, `offsetof`, `fallthrough`, fixed-width ints) lives in one header that exposes macros; use only those macros elsewhere.
```c
#if __STDC_VERSION__ >= 199901L
#define RESTRICT restrict
#elif defined(_MSC_VER) || defined(__clang__) || defined(__GNUC__)
#define RESTRICT __restrict
#else
#define RESTRICT
#endif
```

### Zero tolerance for undefined behavior
Never rely on UB, even where today's compilers behave predictably: signed overflow, shifts by the type's width or more, negative shifts, out-of-bounds access, using a freed pointer (even to compare), uninitialized reads. Trust only the standard and explicitly documented implementation behavior. "Do not EVER think you know when its ok to break the rules." (This is the accurate version of "never trust compilers": he wants compilers and tools to be stricter, not avoided.)

### Explicit initialization
Assign struct fields one by one; set strings with `s[0] = '\0'`. Avoid brace initializers, `memset`/`calloc` zeroing (NULL need not be all-bits-zero, and blanket zeroing hides uninitialized-read bugs from tools) and C23 `= {}`. "Yes it's more verbose but it's fail safe."
```c
MyStruct s;
s.member = 1;
s.other = 5;
s.pointer = NULL;
```
*Skill default differs:* the skill makes one exception, the nil object (Fleury's idea), which is a `static const` with a brace initializer so it sits in read-only memory and writes to it fault (patterns §5). Everything else is initialized as above.

### Bool, float and int hygiene
Never compare to `TRUE` (use `if(x)` or `!!x`). Treat `bool`/`true`/`false` as reserved, and use `int` or a `uint8` for a boolean instead. (The skill uses `int` for boolean results and locals and `U8` for stored flags, with no boolean typedef; patterns §1.) Compare floats with `==` only against assigned values, never computed ones. Default to unsigned integers. Design little-endian first. Prefer mutexes over C11 atomics for portability.

*Adopted as skill default:* unsigned by default, signed only when negative values are meaningful (see `../SKILL.md`, Sections 3 and 5). The skill adds companion habits so the default doesn't produce underflow bugs: count-down loops written `for (i = count; i-- > 0;)`, comparing before subtracting, no mixed signed/unsigned comparisons (build with `-Wsign-compare -Wsign-conversion`), and size types for sizes. Those habits are the skill's, not quotes from him (`patterns.md`, section 1).

## Naming and layout

### Wide code: long, descriptive, greppable names
Never abbreviate to save typing; reading is the hard part. `UPPER_CASE` for defines, `CamelCase` for types, `lowercase_with_underscores` for functions. Spaces around operators so `a = ` can be grepped; one consistent call-spacing style so callers stay searchable. ("really wide code is good code", a friend's joke he repeats.) Note: a widely shared secondary summary claims he uses PascalCase functions. That is wrong.

### module_noun_verb
Name functions like a directory path: `imagine_library_interface_create`, `marshal_handle_read_file`, `f_debug_mem_check_bounds`. Name files with the same prefix. Use true antonym pairs: create/destroy, add/remove, get/set.
```c
ObjectHandle *game_object_create(void);
void          game_object_destroy(ObjectHandle *o);
void          game_object_move(ObjectHandle *o, float x, float y);
```

### Fixed vocabulary
`i`, `j`, `k` are always unsigned loop counters; `f`, `f2` are temporary floats; `count`, `length`, `next`, `previous`, `array`, `node`, `entity`, `handle` keep one meaning; `_func` marks callbacks; `internal` marks private code; every enum ends with a `_COUNT` entry and its values carry the type's initials (`MST_INT`, `MST_FLOAT`, `MST_COUNT`).

*Skill default:* the skill adopts these naming conventions (`module_noun_verb`, `CamelCase` types, `UPPER_CASE` macros, enum values prefixed with the type's initials, `sizeof *p`, no abbreviations) for its own C examples (see `../SKILL.md`, Sections 3 and 5). *Skill default differs* in three details: bit-flag enums get no `_COUNT` (it would be a bit value, not a count); the base types are `U32`, `S64` and so on (Fleury and Handmade) rather than his `uint32`; and the skill allows no fixed short names beyond module prefixes, Fleury's `String8.str` field, base types and `i`, `j`, `k` (no `f`, `f2`, no `mem`).

### Long sequential functions
Code should read top to bottom like a book. A 1000-line render loop (LOVE has one) where every state change is visible beats state hidden behind dozens of helpers. He cites the Gripen fly-by-wire code as one main loop calling a flat list of functions. Treat Manager/Controller/Handler code that only coordinates other code as a smell.

### Explicit over clever
No operator overloading, no function overloading. `vec3_dot(a, b)` and `vec3_mul(a, b)`, never `a * b` (is it dot or pairwise?). Macros only for `__FILE__`/`__LINE__` debug injection or rare type-combinatorial generation, never to invent syntax. "cleverness is like the root of all evil." "ambiguity is the enemy."
```c
/* DON'T */
#define LOOP(n) for(i = 0; i < n; i++)
```

## Robustness and debugging

### Crash early and loudly
Turn selected warnings into errors. Prefer a hard crash in the debugger over silent defaults or log-only warnings. Fix bugs the moment they appear. "C fails fast and hard ... much fewer bugs survive debugging."

### Debug memory wrapper
Caveat: defining macros named `malloc`/`realloc`/`free` uses reserved identifiers (C11 7.1.3). Put these definitions after all standard `#include`s, and treat them as a debug-only trick.
```c
#ifdef F_MEMORY_DEBUG
#define malloc(n)     f_debug_mem_malloc(n, __FILE__, __LINE__)
#define realloc(n, m) f_debug_mem_realloc(n, m, __FILE__, __LINE__)
#define free(n)       f_debug_mem_free(n, __FILE__, __LINE__)
#endif
```
Record each allocation site, fill new memory with 0xCD and guard bytes with 0xCF, provide bounds checks, leak reports and double-free detection; compile it all out in release. "I spent about 20 minutes a year looking for memory leaks."

*Skill default differs:* the skill groups lifetimes in arenas (Fleury, Handmade) rather than growing individual allocations with `malloc`/`realloc`. A debug wrapper like this still fits underneath, for the arenas' own blocks, and the skill's arena fills pushes with 0xCD in slow builds (patterns §2).

### Self-describing binary in debug mode
When packing binary data, a debug switch tags each value with its type and a name, and pack/unpack calls are wrapped in `__FILE__`/`__LINE__` macros, so a mismatch reports where and what instead of producing silent garbage (Testify).

### Debugger-centric workflow
"IMO having a good debugger is by far the most important tool for a programmer." Greppable no-op breakpoint anchors (`x += 0;`). Periodic runs with page-guard allocation (Windows GFlags or equivalent) so overruns crash. UBSan and Valgrind. Document each public function on its header line, and generate docs with your own small tools.

## APIs, memory and formats

### API first, one header, opaque handles
Write the header users will call first. Expose exactly one `module.h`; internals go in `module_internal.h`. Public handles are `void *` or incomplete types, passed to free functions. "objects are fundamentally wrong" (code and data are separate), but encapsulation through opaque handles is good.
```c
/* testify.h (public) */
typedef void THandle;
extern THandle *testify_network_stream_address_create(char *address, uint16 port);
extern void     testify_network_stream_send_force(THandle *handle);
```

### Don't store derived data
Compute `area` from `width` and `length`; memory is slow, math is nearly free. If a cache is truly needed, hide the struct and update the cache inside the setter.

*Skill default differs:* the skill derives state rather than caching it, keeps any cache removable without changing behaviour, and keeps data visible to the code that processes it. A setter that updates a hidden cache fits only behind an opaque module API, not as getter/setter ceremony around plain data (see `../SKILL.md`, Sections 3 and 6).

### Memory-aware layout
Contiguous arrays grown with `realloc` in chunks; swap-with-last removal; members ordered to minimize padding; header plus payload in one allocation; `stride` parameters for interleaved data; `sizeof *p`, not `sizeof(Type)`. A main-memory read costs about as much as 200 SIMD multiplies: "Memory is ridiculously slow whereas math is ridiculously fast."
```c
if(array_used == array_allocated)
{
    void *grown = realloc(array, (sizeof *array) * (array_allocated + 16));
    if (!grown) abort();   /* never assign realloc's result straight back: on failure it leaks and NULLs */
    array = grown;
    array_allocated += 16;
}
array[array_used++] = item;
```

### Struct-header polymorphism
Related structs share a first member (a header with a type enum). Generic code takes the header pointer; specific code checks the type and casts. Relies on the guarantee that a pointer to a struct equals a pointer to its first member.

*Skill default differs:* for variants the skill uses a fat struct with a kind and flags when features cut across kinds and combine, and a tag plus union for a small closed set (see `../SKILL.md`, Section 5, and patterns §4). A codebase already built on struct headers keeps them.

### Avoid allocations; operate in place
Marshal keeps data always serialized and reads or changes it in place. A handle is one allocation with an internal pool, or wraps a caller buffer with zero allocations; the parser pre-counts tokens and makes one maximum-size allocation; strings point into the source. "Marshal also avoids allocations at all cost."

### Defaults and verification levels
Getters take a default value (returned, or created, when the value is missing). Untrusted input takes an explicit verification level (`NONE` / `VERIFY` / `VERIFY_SILENT`) chosen at the call site.

### Implementable formats, schema separate from data, tooling on top
Every struct, API, file and protocol is a "really sticky" format. Keep the core simple enough for others to implement. Describe structure (types, names, units, defaults, comments) separately from the data so a reader can query the shape first and, for example, auto-generate a UI. Allow type conversion on read so formats can evolve. "Tooling is the answer. Make a really simple format and then make really really awesome tooling instead." He contrasts this with JSON, which "just mixes everything together".

### Wrap all dependencies; build a mountain
Use a small core of the standard library. Wrap the OS, windowing, graphics and networking behind your own platform layer so no external API is called from application code. Invest in reusable technology (UI, platform, sound, debug tools) and keep applications "a small house on a big mountain".

### Smallest primitive set
Choose a minimal core representation (the renderer only does triangles) and convert everything into it.

### Immediate-mode UI with pointer IDs
Seduce widgets are function calls made every frame that return results directly. Any unique pointer (the address of the value a slider edits, a string literal) is the widget ID; the toolkit keeps per-ID state and occlusion internally.

### Fix it now; show only finished work
Rewrite code you dislike now instead of accruing debt. Show stakeholders only debugged, finished work, not hacked prototypes.

*Skill default differs:* this applies to code you are writing in the current change, not to existing working code. In an existing project, propose such rewrites and wait for the user's agreement (see `../SKILL.md`, Section 3 "Dependencies and builds" and Section 5).

## Quotes

- "In the beginning all you want is results, in the end all you want is control." (How I program C; safest-language PDF)
- "The C programming language is, unfortunately unfixable. Fortunately C is good enough to not need to be fixed." (dependablec.org)
- "C is a verbose, explicit language and while this creates a less convenient programming experience, it creates trustworthy software." (safest-language PDF)
- "Computer science needs to stop equating new with better." (safest-language PDF)
- "the best way we have of evaluating if something is good, is its longevity." (safest-language PDF)

Talk quotes come from YouTube auto-captions, so wording may differ slightly from the audio. dependablec.org, the PDF and source-code quotes are exact.

## Tensions

- Clean Code: he calls the 5-line-function rule "moronic". Agrees only on descriptive names.
- Memory-safety consensus: his 2025 essay argues C is the "safest" language in practice.
- Zero-initialization: conflicts directly with Fleury's ZII and with CERT-style "always initialize".
- Allocation: malloc/realloc plus a debug wrapper, versus Handmade/Fleury arenas (Marshal's pooled handle is arena-like, so the gap is partly stylistic).
- C89 versus the C99/C11 and C-style C++ that Casey, Fleury and much of Handmade use. Handmade Hero-style C++ uses operator overloading for vector math; he bans it.
- Grug's "use the boring library" and tolerance for prototypes, versus "build a mountain" and "show only finished work".
- htmx champions text hypermedia; he prefers binary schema-plus-data formats.

## Sources

- How I program C (2016): https://www.youtube.com/watch?v=443UNeGrFoM
- Dependable C: https://dependablec.org
- Why is C the safest language? (2025): https://quelsolaar.com/Why_is_C_the_safest_language.pdf
- Re-Formatting My Internet (BSC 2026): https://www.youtube.com/watch?v=0QuPFj2njXo
- Advanced C: The UB and optimizations that trick good programmers: https://www.youtube.com/watch?v=w3_e9vZj7D8
- Libraries: https://www.quelsolaar.com ; Unravel and Marshal source: http://unravel.org

Gap: no endorsement of a specific static-analysis product was found; his emphasis is debuggers, warnings-as-errors, memory debuggers, page guards and sanitizers.
