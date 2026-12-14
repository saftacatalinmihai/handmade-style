# Concrete patterns

Working sketches of the techniques the skill refers to. The C follows the skill's default dialect, Dependable C (see `eskil-steenberg.md`): C89 that keeps the same meaning under every later standard. Declarations go at the top of a block, and the code uses no VLAs, designated initializers, compound literals, `inline`, `bool`, or `long long` outside the portability header. Comments are `/* */` because C89 has no `//` (that follows from C89 itself, not from anything Steenberg wrote). Fixed-width integers and the debug break come from the small portability header in section 1. Every struct is filled in field by field, with no `= {0}`, `memset` or `calloc` zero-fill. The one exception is the read-only nil object (sections 5 and 6), which is a `static const` with a brace initializer. Integers are unsigned unless negative values mean something (section 1).

Names in the C follow Steenberg's conventions, the skill's default: functions are `module_noun_verb` (`str8_list_push`, `entity_pool_init`), where the noun is what the function acts on, types are `CamelCase`, macros and constants are `UPPER_CASE`, enum values carry the initials of their type, kind enums end in a `_COUNT` entry and bit-flag enums don't (`EntityKind` gives `EK_PLAYER` ... `EK_COUNT`, `EntityFlag` gives `EF_MOVES`), allocations use `sizeof *p` rather than `sizeof(Type)`, and words are not abbreviated. The short forms the skill allows are module prefixes (`str8_`, `ui_`), Fleury's `String8.str` field, the base types (`U32`, `F32`, after Fleury and Handmade; Steenberg writes `uint32`) and the loop counters `i`, `j`, `k` (unsigned, as Steenberg uses them). Scratch arenas are passed explicitly, as a parameter. The Rust in section 12 follows Rust's naming idiom.

Concatenated in order, with the `path_normalize` block from `../SKILL.md` and a test `main` that stubs `platform_rectangle_draw`, `platform_rectangle_outline_draw` and `platform_text_draw`, the C blocks in sections 1-10 build and run cleanly with GCC and Clang under `-std=c89 -pedantic`, `-std=c99`, `-std=c11`, `-std=c17` and `-std=c2x`, all with `-Wall -Wextra -Wno-unused-function -Wdeclaration-after-statement -Wvla -Wsign-compare -Wsign-conversion -fsanitize=address,undefined`, and under Clang's MemorySanitizer. They also compile as C++98, C++11 and C++17 (`g++ -x c++ -fsyntax-only`). You need `-Wno-unused-function` because nothing in the patterns calls every `static` function. Section 11's first block is an include list for a real project, not code to concatenate. The test `main` follows the rule after section 2: its process-lifetime arena lives in a `static` and is never freed, and the arenas a single test creates and drops are destroyed by that test. It runs clean under LeakSanitizer with default options. Section 12's Rust builds with `rustc --edition 2021 -D warnings`. This is teaching code. Adapt it to the project's existing base layer, naming, dialect and allocator, and don't paste it in next to a base layer that already exists.

Contents:
1. Base types and the portability header (Steenberg, Handmade)
2. Arena allocator, temporary scopes and explicit scratch arenas (Fleury, Handmade)
3. String8 slices and string lists (Fleury)
4. Explicit initialization, fat structs and small sum types (Steenberg, Fleury)
5. Nil structs instead of NULL (Fleury)
6. Generational handles in a packed pool (Fleury, DOD)
7. Immediate-mode UI loop with one fat box type (Muratori, Fleury, Steenberg)
8. Semantic compression, before and after (Muratori)
9. Result AND errors (Fleury)
10. AoS vs SoA, hot/cold splitting, existential processing (DOD)
11. Unity build and one build script (Handmade)
12. Low-level translations: C++, Zig, Odin, Rust

Web code (a server-rendered feature, the swap script, an escape helper, a client-side immediate-mode sketch) is in `web.md`.

---

## 1. Base types and the portability header

A tiny base layer. Keep it in one file (`base.h` / `base.c`) at the bottom of the dependency graph, with no dependencies of its own. Every compiler and standard check lives here, as in the `dependable_c.h` that ships with Steenberg's Marshal, and the rest of the code uses only the names defined here.

```c
/* base.h: the only file that knows which compiler and which C standard it is on. */
#include <stddef.h>
#include <stdlib.h>
#include <string.h>
#include <stdio.h>

#if (defined(__STDC_VERSION__) && __STDC_VERSION__ >= 199901L) || \
    (defined(__cplusplus) && __cplusplus >= 201103L)
#include <stdint.h>
typedef uint8_t   U8;
typedef uint16_t  U16;
typedef uint32_t  U32;
typedef uint64_t  U64;
typedef int32_t   S32;
typedef int64_t   S64;
typedef uintptr_t UPTR;
#else
typedef unsigned char  U8;
typedef unsigned short U16;
typedef unsigned int   U32;   /* assumes a 32-bit int, as on every common platform */
typedef int            S32;
typedef size_t         UPTR;  /* assumes a pointer fits in size_t (checked below) */
#if defined(_MSC_VER)
typedef unsigned __int64 U64;
typedef __int64          S64;
#elif defined(__GNUC__)
__extension__ typedef unsigned long long U64;   /* __extension__: no C89 -pedantic warning */
__extension__ typedef long long          S64;
#else
#error "base.h: add this compiler's 64-bit integer types here"
#endif
#endif

typedef float F32;
/* No boolean type: bool, true and false are treated as reserved words. A boolean
   result, local or parameter is an int; a boolean stored in a struct or array is a U8. */

/* Compile-time checks: a negative array size stops the build if an assumption is wrong. */
typedef char base_check_u32[sizeof(U32) == 4 ? 1 : -1];
typedef char base_check_u64[sizeof(U64) == 8 ? 1 : -1];
typedef char base_check_uptr[sizeof(UPTR) >= sizeof(void *) ? 1 : -1];

#define U64_MAX ((U64)~(U64)0)
#define S32_MAX ((S32)0x7fffffff)
#define S32_MIN (-S32_MAX - 1)

/* Optional, and this skill's addition, not Steenberg's: thread-local storage, for a
   codebase that chooses implicit per-thread scratch arenas. Steenberg avoids
   thread_local, and dependablec.org lists it among the newer keywords to avoid.
   The patterns below don't use it; they pass scratch arenas explicitly (section 2). */
#if defined(__cplusplus) && __cplusplus >= 201103L
#define THREAD_LOCAL thread_local
#elif defined(__STDC_VERSION__) && __STDC_VERSION__ >= 201112L
#define THREAD_LOCAL _Thread_local
#elif defined(_MSC_VER)
#define THREAD_LOCAL __declspec(thread)
#elif defined(__GNUC__)
#define THREAD_LOCAL __thread
#else
#define THREAD_LOCAL   /* no TLS: fine for single-threaded programs only */
#endif

#if defined(_MSC_VER)
#define DEBUG_BREAK() __debugbreak()
#elif defined(__GNUC__)
#define DEBUG_BREAK() __builtin_trap()
#else
#define DEBUG_BREAK() abort()
#endif

#define internal static
#define global   static

#if defined(APP_SLOW) && APP_SLOW
#define ASSERT(condition) do { if (!(condition)) DEBUG_BREAK(); } while (0)
#else
#define ASSERT(condition) ((void)0)
#endif

#define ARRAY_COUNT(array) (sizeof (array) / sizeof *(array))
```

`ASSERT` halts in the debugger at the failing line in slow/internal builds and costs nothing in release builds (the idea behind Handmade Hero's `HANDMADE_SLOW`; the debug-break macro stands in for Casey's original null write). Add `RESTRICT`, `INLINE`, `UNREACHABLE` or `OFFSETOF` to this header the same way when you need them, and use only the macros elsewhere.

**Unsigned by default** (Steenberg; a skill default). Counts, sizes, indices, ids, flags and loop counters are unsigned (`U32`, `U64`), and a signed type (`S32`, `S64`) marks a value where negative numbers mean something: a coordinate, a delta, a parsed integer, health that can drop below zero. Unsigned arithmetic wraps instead of being undefined, so an underflow doesn't crash: it quietly becomes a huge number. These habits keep it from happening:

```c
/* Count down with i-- > 0: the test happens before the step, so the body sees
   count-1 ... 0, and count == 0 runs zero times. for (i = count - 1; i >= 0; i -= 1)
   never ends, because an unsigned i is always >= 0. */
internal U64 u32_array_last_index_find(const U32 *values, U64 count, U32 wanted) {
    U64 i;
    for (i = count; i-- > 0;) {
        if (values[i] == wanted) return i;
    }
    return count;   /* not found: one past the end */
}

/* Compare before subtracting: a - b wraps when b > a. */
internal U64 u64_difference_compute(U64 a, U64 b) {
    return a >= b ? a - b : b - a;
}
```

- Check before you subtract: `if (count > 0) last = count - 1;`, and write bounds so nothing is subtracted (`index < count`, not `index <= count - 1`; `size > capacity - used` after checking `used <= capacity`, not `used + size > capacity`, as `arena_push` does in section 2).
- Don't mix signed and unsigned in a comparison or an expression: `-1 < 1u` is false, because the `-1` converts to a huge unsigned value. Build with `-Wsign-compare -Wsign-conversion` (GCC and Clang) and convert explicitly, after a range check, where a signed value enters unsigned code.
- Byte sizes are `U64` (or `size_t` at a standard library call such as `memcpy`); element counts and indices are `U32` or `U64`, whichever fits N (`U32` in the entity and particle code below); never `int`.

**Booleans** (Steenberg's Dependable C; the split below is the skill's choice). There is no boolean typedef. dependablec.org treats `bool`, `true` and `false` as reserved and says to use `int` or a `uint8` for a boolean; it also says never to compare with `TRUE`, and to write `if (x)` or `!!x` instead. The skill uses both of the types it names:
- `int` for boolean function results, locals and parameters (`internal int str8_match(...)`), because that is the type C's comparison and logical operators already produce, so nothing converts.
- `U8` for a boolean stored in a struct or an array (`U8 mouse_down;`), where size matters and the unsigned default applies.
- A bit-flag word is not a boolean: it is an unsigned integer, `U32` (or `U64` past 32 flags), as in `Entity.flags` (section 4) and `UIBox.flags` (section 7).
- Test with `if (flag)` and `if (!flag)`, never `flag == 1` or `flag == TRUE`. Store only 0 or 1: when the value comes from something else, such as a bit test, normalize it with `!!` (`box_clickable = !!(flags & UBF_CLICKABLE);`).

## 2. Arena allocator, temporary scopes, explicit scratch arenas

One allocation up front, bump-pointer sub-allocation, free everything at once. This version uses a fixed block for clarity. A production arena usually reserves a large virtual range and commits pages on demand, or chains blocks, so pointers never move (RAD Debugger's `Arena` does this).

Pushes are **not** zeroed. The caller initializes what it pushes, field by field (section 4). A forgotten field then stays a bug that tools can find: Valgrind and MemorySanitizer report reads of it, and slow builds fill new memory with `0xCD` so it is obvious in a debugger (turn the fill off when running under those tools, because it counts as initialization).

Allocation sizes come from the pointer, not the type: `node = (Node *)arena_push(arena, sizeof *node);` (Steenberg's `sizeof *p`). If the pointer's type changes, the size follows it. The cast is there only so the code also compiles as C++, and it can't go stale silently: if it stops matching the pointer, the compiler reports the mismatched assignment.

```c
typedef struct Arena {
    U8 *base;
    U64 capacity;
    U64 position;
} Arena;

#define ARENA_ALIGNMENT    16
#define ARENA_GARBAGE_BYTE 0xCD   /* debug fill, after Steenberg's memory debugger */

/* C89 printf has no 64-bit format, and %lu is 32 bits on Win64 and 32-bit targets. */
internal void u64_print(FILE *file, U64 value) {
    char digits[21];
    U32 at = 20;   /* an index, so unsigned; at most 20 digits, so at stops at 0 and never wraps */
    digits[20] = '\0';
    do { at -= 1; digits[at] = (char)('0' + (U32)(value % 10)); value /= 10; } while (value != 0);
    fputs(digits + at, file);
}

internal Arena arena_create(U64 capacity) {
    Arena arena;
    arena.base = NULL;
    if ((U64)(size_t)capacity == capacity) {   /* on 32-bit targets 4 GiB or more doesn't fit size_t */
        arena.base = (U8 *)malloc((size_t)capacity);   /* the one allocation; fail early, at startup */
    }
    if (arena.base == NULL) {
        fputs("arena_create: cannot reserve ", stderr);
        u64_print(stderr, capacity);
        fputs(" bytes\n", stderr);
        abort();
    }
    arena.capacity = capacity;
    arena.position = 0;
    return arena;
}

/* A destroyed arena must not be pushed to again (arena->base is NULL). */
internal void arena_destroy(Arena *arena) {
    free(arena->base);
    arena->base = NULL;
    arena->capacity = 0;
    arena->position = 0;
}

internal void *arena_push(Arena *arena, U64 size) {
    UPTR base, aligned;
    U64 start;
    void *result;
    /* Align the address, not the offset: malloc may return less than 16-byte alignment. */
    base    = (UPTR)arena->base;
    aligned = (base + (UPTR)arena->position + (ARENA_ALIGNMENT - 1)) & ~(UPTR)(ARENA_ALIGNMENT - 1);
    start   = (U64)(aligned - base);
    if (start > arena->capacity || size > arena->capacity - start) {   /* written so it can't wrap */
        fputs("arena out of memory (", stderr);
        u64_print(stderr, start);
        fputs(" + ", stderr);
        u64_print(stderr, size);
        fputs(" > ", stderr);
        u64_print(stderr, arena->capacity);
        fputs(")\n", stderr);
        abort();                   /* loud, early, in one place */
    }
    result = arena->base + start;
    arena->position = start + size;
#if defined(APP_SLOW) && APP_SLOW
    memset(result, ARENA_GARBAGE_BYTE, (size_t)size);   /* garbage, not zero */
#endif
    return result;
}

/* Zeroed push: only for bulk numeric buffers whose real starting value is 0
   (histograms, counters, accumulators, pixels). Never use it in place of
   initializing a struct: NULL need not be all-bits-zero, and zero-fill hides
   forgotten fields from the tools. */
internal void *arena_push_zero(Arena *arena, U64 size) {
    void *result = arena_push(arena, size);
    memset(result, 0, (size_t)size);
    return result;
}

internal U64 arena_array_size_compute(U64 element_size, U64 count) {
    if (element_size != 0 && count > U64_MAX / element_size) {
        fputs("arena_array_size_compute: element count overflows the size\n", stderr);
        abort();
    }
    return element_size * count;
}

/* values = (S32 *)arena_push_array(arena, sizeof *values, count); */
internal void *arena_push_array(Arena *arena, U64 element_size, U64 count) {
    return arena_push(arena, arena_array_size_compute(element_size, count));
}

internal void *arena_push_array_zero(Arena *arena, U64 element_size, U64 count) {
    return arena_push_zero(arena, arena_array_size_compute(element_size, count));
}

internal void arena_clear(Arena *arena) { arena->position = 0; }

/* Temporary scope: remember the position, roll back to it later. */
typedef struct ArenaTemporary { Arena *arena; U64 position; } ArenaTemporary;

internal ArenaTemporary arena_temporary_begin(Arena *arena) {
    ArenaTemporary temporary;
    temporary.arena = arena;
    temporary.position = arena->position;
    return temporary;
}

internal void arena_temporary_end(ArenaTemporary temporary) { temporary.arena->position = temporary.position; }

/* Scratch arenas, passed explicitly. Create one Scratch per thread when the
   thread starts and pass it (or a context struct that holds it) to every
   function that needs temporary memory. Two arenas are enough for any call
   depth: a function never uses as scratch the arena its caller passed for
   output, so scratch_begin hands back the other one. */
typedef struct Scratch { Arena arenas[2]; } Scratch;

internal void scratch_create(Scratch *scratch, U64 capacity_each) {
    scratch->arenas[0] = arena_create(capacity_each);
    scratch->arenas[1] = arena_create(capacity_each);
}

internal void scratch_destroy(Scratch *scratch) {
    arena_destroy(&scratch->arenas[0]);
    arena_destroy(&scratch->arenas[1]);
}

/* output: the arena the caller passed for the result, or NULL if there is none. */
internal ArenaTemporary scratch_begin(Scratch *scratch, const Arena *output) {
    if (output == &scratch->arenas[0]) return arena_temporary_begin(&scratch->arenas[1]);
    return arena_temporary_begin(&scratch->arenas[0]);
}

internal void scratch_end(ArenaTemporary temporary) { arena_temporary_end(temporary); }

/* Usage, once per thread:
   Scratch scratch;
   scratch_create(&scratch, 1 << 20);
   ...
   path = path_normalize(&frame_arena, &scratch, path);   (SKILL.md, "Memory and lifetimes") */
```

Rules that go with it:
- Any function that returns allocated memory takes an `Arena *` and allocates the result there. The caller picks the lifetime. There is no matching `_free` function.
- Any function that needs temporary memory takes the `Scratch *` (or a context struct holding it) as a parameter, and gets its scratch arena with `scratch_begin(scratch, output_arena)`. The dependency is visible in the signature, and tests can pass their own.
- A function with two output arenas, both of which might be scratch arenas, needs a third scratch arena. That is rare: handle it when it happens.
- A codebase that prefers implicit per-thread scratch (Fleury's RAD Debugger style) can declare `static THREAD_LOCAL Scratch thread_scratch;` with the optional macro from section 1. That is an option, not the skill's default.
- Per-frame data goes in a frame arena cleared at the top of each frame. Keep two and swap them if you need last frame's data.
- Memory that lives until process exit is never freed. The OS reclaims it. Keep such arenas reachable from a global or `static` (`static Arena permanent_arena;`): LeakSanitizer, which ASan runs at exit, reports only unreachable blocks, and an arena whose only pointer was a local in `main` shows up as a leak and fails the run. An arena with a shorter lifetime (one request, one test) is destroyed when that lifetime ends. Followed this way, sanitizer runs need no special options.
- Memory reused after `arena_temporary_end` or `arena_clear` still holds old values, which tools count as initialized. Initialize every field you push, every time.

## 3. String8 slices and string lists

Strings are pointer plus length. Slicing allocates nothing. Allocation happens only in functions that take an arena. Output is built as a list and joined once.

```c
typedef struct String8 { U8 *str; U64 size; } String8;

/* String literals only: the "" s "" pasting makes a char * argument fail to compile
   (sizeof would otherwise give pointer size). The result is read-only memory: never write through it. */
#define STR8_LITERAL(s) str8_make((U8 *)("" s ""), sizeof("" s "") - 1)

internal String8 str8_make(U8 *str, U64 size) {
    String8 string;
    string.str = str;
    string.size = size;
    return string;
}

internal String8 str8_substring(String8 string, U64 first, U64 one_past_last) {
    if (one_past_last > string.size) one_past_last = string.size;
    if (first > one_past_last)       first = one_past_last;
    if (first == one_past_last) return str8_make(string.str, 0);   /* str may be NULL, and NULL + 0 is UB in C */
    return str8_make(string.str + first, one_past_last - first);
}

internal int str8_match(String8 a, String8 b) {
    return a.size == b.size && (a.size == 0 || memcmp(a.str, b.str, (size_t)a.size) == 0);
}

internal String8 str8_copy(Arena *arena, String8 string) {
    U8 *memory = (U8 *)arena_push(arena, string.size + 1);   /* +1: NUL for C APIs */
    if (string.size) memcpy(memory, string.str, (size_t)string.size);
    memory[string.size] = '\0';
    return str8_make(memory, string.size);
}

typedef struct String8Node { struct String8Node *next; String8 string; } String8Node;
typedef struct String8List { String8Node *first; String8Node *last; U64 node_count; U64 total_size; } String8List;

internal String8List str8_list_make(void) {
    String8List list;
    list.first = NULL;
    list.last = NULL;
    list.node_count = 0;
    list.total_size = 0;
    return list;
}

internal void str8_list_push(Arena *arena, String8List *list, String8 string) {
    String8Node *node = (String8Node *)arena_push(arena, sizeof *node);
    node->next = NULL;   /* arena memory is not zeroed: every field is set here */
    node->string = string;
    if (list->last) list->last->next = node; else list->first = node;
    list->last = node;
    list->node_count += 1;
    list->total_size += string.size;
}

/* Join with a separator between items (pass STR8_LITERAL("") for plain concatenation). */
internal String8 str8_list_join_separator(Arena *arena, String8List *list, String8 separator) {
    U64 total, at;
    U8 *memory;
    String8Node *node;
    total = list->total_size + (list->node_count ? (list->node_count - 1) * separator.size : 0);
    memory = (U8 *)arena_push_array(arena, sizeof *memory, total + 1);
    at = 0;
    for (node = list->first; node != NULL; node = node->next) {
        if (node != list->first && separator.size) {
            memcpy(memory + at, separator.str, (size_t)separator.size);
            at += separator.size;
        }
        if (node->string.size) memcpy(memory + at, node->string.str, (size_t)node->string.size);
        at += node->string.size;
    }
    memory[total] = '\0';
    return str8_make(memory, total);
}

internal String8 str8_list_join(Arena *arena, String8List *list) {
    return str8_list_join_separator(arena, list, str8_make(NULL, 0));
}

/* Split on one byte. Pieces are views into the string (no copies); empty pieces are skipped. */
internal String8List str8_split(Arena *arena, String8 string, U8 separator) {
    String8List list = str8_list_make();
    U64 start = 0;
    U64 i;
    for (i = 0; i <= string.size; i += 1) {
        if (i == string.size || string.str[i] == separator) {
            if (i > start) str8_list_push(arena, &list, str8_substring(string, start, i));
            start = i + 1;
        }
    }
    return list;
}
```

`str8_list_make()` is the one way to get an empty list. There's no `= {0}` and no reliance on zeroed memory. There's no `printf`-style formatter here either: C89 has no `vsnprintf`, and Steenberg writes his own text routines rather than use the standard library's. Build text from pieces with a list and a join, or write a small formatter for the few types you print.

## 4. Explicit initialization, fat structs and small sum types

Two skill defaults meet here. **Explicit initialization** (Steenberg, Dependable C): every type gets one init or make function that assigns every field, and nothing relies on `= {0}`, `memset` or `calloc`. NULL need not be all-bits-zero, and blanket zeroing turns a forgotten field into a silent, plausible zero that memory tools can no longer report. **Variants by how features combine**, the same rule in every language. When features cut across kinds and combine (entities, game objects, UI nodes), use one **fat struct** (Fleury): a `kind` for identity, flags for the features, and every field valid for every kind, so code reads the fields it needs without first asking what the thing is. When the variants form a small closed set whose members share little (tokens, AST nodes, messages, a result), use the language's **sum type**; in C that is a tag plus a union.

```c
typedef enum EntityKind {
    EK_NIL,
    EK_PLAYER,
    EK_MONSTER,
    EK_DOOR,
    EK_COUNT
} EntityKind;

/* Features are flags, not kinds: a door can be given health, a monster can stand still. */
typedef enum EntityFlag {
    EF_MOVES      = 1 << 0,
    EF_HAS_HEALTH = 1 << 1,
    EF_SOLID      = 1 << 2
} EntityFlag;

typedef struct Entity {
    EntityKind kind;
    U32        flags;                    /* EntityFlag bits */
    F32        x, y;                     /* every kind has a position */
    F32        velocity_x, velocity_y;   /* used when EF_MOVES; 0 and harmless otherwise */
    S32        health;                   /* used when EF_HAS_HEALTH */
} Entity;

/* The one place an Entity gets its values: every field, for every kind. Adding a
   field means adding one line here, and a missing line shows up under MSan or Valgrind. */
internal void entity_init(Entity *entity, EntityKind kind, F32 x, F32 y) {
    entity->kind       = kind;
    entity->flags      = 0;
    entity->x          = x;
    entity->y          = y;
    entity->velocity_x = 0.0f;
    entity->velocity_y = 0.0f;
    entity->health     = 0;
    switch (kind) {
    case EK_PLAYER:
        entity->flags  = EF_MOVES | EF_HAS_HEALTH | EF_SOLID;
        entity->health = 100;
        break;
    case EK_MONSTER:
        entity->flags  = EF_MOVES | EF_HAS_HEALTH;
        entity->health = 30;
        break;
    case EK_DOOR:
        entity->flags  = EF_SOLID;
        break;
    default:
        break;
    }
}

/* One loop for all kinds: it asks about the feature, not the kind. */
internal void entity_array_move(Entity *entities, U32 count, F32 delta_time) {
    U32 i;
    for (i = 0; i < count; i += 1) {
        if (entities[i].flags & EF_MOVES) {
            entities[i].x += entities[i].velocity_x * delta_time;
            entities[i].y += entities[i].velocity_y * delta_time;
        }
    }
}

/* A small closed set whose members share nothing: a sum type, in C a tag plus a union.
   Each make function sets the tag and the member that tag selects; code switches on
   the tag before it reads a member. */
typedef enum TokenKind {
    TK_NUMBER,
    TK_NAME,
    TK_END,
    TK_COUNT
} TokenKind;

typedef struct Token {
    TokenKind kind;
    union {
        S64     number;   /* TK_NUMBER */
        String8 name;     /* TK_NAME */
    } value;
} Token;

internal Token token_number_make(S64 number) {
    Token token;
    token.kind = TK_NUMBER;
    token.value.number = number;
    return token;
}

internal Token token_name_make(String8 name) {
    Token token;
    token.kind = TK_NAME;
    token.value.name = name;
    return token;
}

internal Token token_end_make(void) {
    Token token;
    token.kind = TK_END;
    token.value.number = 0;   /* no payload; a reader that ignores the tag sees 0, not garbage */
    return token;
}
```

When to use something else:
- **Membership arrays instead of flags** (section 10), when N is large and a measurement shows the per-item flag test matters.
- **A tagged union or per-kind arrays for a cross-cutting set**, when a measurement shows the fat struct's size matters (many items with large, disjoint payloads). This is layout surgery, like SoA.
- **Zero Is Initialization (ZII)** (Fleury, Handmade), when the codebase already uses it. ZII designs every type so that all-zero bytes is a valid empty value, then relies on `= {0}`, zeroing arena pushes and fresh OS pages. It's a coherent style (the RAD Debugger is written this way). In such a codebase keep zeroing arenas and zero-valid types, and don't mix in half of the explicit style.

## 5. Nil structs instead of NULL

Lookups that fail return a pointer to a shared nil instance whose links point back at itself. Callers can chain reads without checks and test once, where it matters. The nil object is the one exception to explicit initialization: it is a `static const` with a brace initializer, so it sits in read-only memory and a write to it faults at once instead of quietly corrupting every later "empty" read.

```c
typedef struct Node Node;
struct Node {
    Node   *parent;
    Node   *first;   /* first child */
    Node   *next;    /* next sibling */
    String8 name;
    S32     value;
};

/* Nil objects are the one kind of brace initializer the skill allows (one per
   type, always static const). -Wextra warns when an initializer leaves a
   field out, so keep this next to the struct and change the two together. The
   casts drop const only so the links can be followed with plain Node pointers;
   nothing may write through them. */
static const Node node_nil = {
    (Node *)&node_nil,   /* parent */
    (Node *)&node_nil,   /* first */
    (Node *)&node_nil,   /* next */
    { NULL, 0 },         /* name: empty */
    0                    /* value */
};

internal Node *node_nil_get(void) { return (Node *)&node_nil; }

internal int node_is_nil(const Node *node) { return node == NULL || node == &node_nil; }

internal Node *node_allocate(Arena *arena, Node *parent, String8 name, S32 value) {
    Node *node   = (Node *)arena_push(arena, sizeof *node);
    node->parent = node_is_nil(parent) ? node_nil_get() : parent;   /* NULL parent becomes nil: links never need checks */
    node->first  = node_nil_get();
    node->next   = node_nil_get();
    node->name   = name;
    node->value  = value;
    if (!node_is_nil(parent)) {   /* push front: keeps the sketch short */
        node->next    = parent->first;
        parent->first = node;
    }
    return node;
}

internal Node *node_child_find(Node *parent, String8 name) {
    Node *child;
    for (child = parent->first; !node_is_nil(child); child = child->next) {
        if (str8_match(child->name, name)) return child;
    }
    return node_nil_get();
}

/* Usage: no nested ifs; nil flows through and is checked once.
   Node *node = node_child_find(node_child_find(root, STR8_LITERAL("a")), STR8_LITERAL("b"));
   if (!node_is_nil(node)) use(node->value);
   Even without the check, reading node->value gives 0, the empty answer.
   Writing node->value = 5 after a failed lookup faults instead of corrupting nil. */
```

Caveats:
- Writing to a `const` object is undefined behaviour. On common platforms (ELF and PE toolchains) a `static const` like this lands in a read-only page, so a write through a nil pointer faults, which is the point. When the compiler can prove at compile time that a pointer is the nil, it may delete the write instead (Clang does): nil keeps its values, but nothing faults. The standard promises neither, so treat the fault as a debugging aid and still `ASSERT(!node_is_nil(node))` before writes where a failed lookup is possible.
- Critics say nil structs can hide a failed lookup behind default values. Check against nil explicitly wherever a missing item is a real error.

## 6. Generational handles in a packed pool

Store `{index, generation}` handles instead of pointers. A stale handle resolves to the read-only nil entity instead of aliasing whatever reused the slot. The handle's index names a **slot**, which never moves; the entity itself lives in a **dense array** that holds exactly the live entities in `[0, live_count)`, so batch work runs over it with no gaps and no liveness test (existential processing, section 10). Two maps join them: slot to dense position, for lookups, and dense position to slot, so a removal can fix up the entity that moves. Slot 0 is reserved and never handed out, so the handle `{0, 0}` is the nil handle. The bookkeeping sits in arrays beside the entities, so `Entity` stays the plain fat struct from section 4 and `entity_init` still owns all of its fields.

```c
#define ENTITY_POOL_CAPACITY 1024   /* slots; slot 0 is reserved, so at most 1023 live entities */

typedef struct EntityHandle { U32 index; U32 generation; } EntityHandle;

typedef struct EntityPool {
    /* Dense, indexed by position: live entities are packed in [0, live_count). */
    Entity entities[ENTITY_POOL_CAPACITY];
    U32    position_to_slot[ENTITY_POOL_CAPACITY];   /* which slot owns this position */
    /* Sparse, indexed by slot (the handle's index); slot 0 is never used. */
    U32    slot_to_position[ENTITY_POOL_CAPACITY];   /* only meaningful while the slot is live */
    U32    generation[ENTITY_POOL_CAPACITY];
    U32    next_free[ENTITY_POOL_CAPACITY];          /* free-list link, only meaningful while the slot is free */
    U32    first_free;                               /* 0: free list is empty */
    U32    high_water_mark;                          /* slots [1, high_water_mark) have been used at least once */
    U32    live_count;
    U32    retired_count;                            /* slots lost to generation wrap */
} EntityPool;

/* What nil and stale handles resolve to: read-only, like node_nil in section 5.
   Fields in Entity order: kind, flags, x, y, velocity_x, velocity_y, health. */
static const Entity entity_nil = { EK_NIL, 0, 0.0f, 0.0f, 0.0f, 0.0f, 0 };

/* The arrays are deliberately left uninitialized: positions at or above
   live_count and slots at or above high_water_mark are never read, and every
   other entry is written before it is read. */
internal void entity_pool_init(EntityPool *pool) {
    pool->generation[0]   = 0;
    pool->next_free[0]    = 0;
    pool->first_free      = 0;
    pool->high_water_mark = 1;
    pool->live_count      = 0;
    pool->retired_count   = 0;
}

internal EntityHandle entity_handle_make(U32 index, U32 generation) {
    EntityHandle handle;
    handle.index = index;
    handle.generation = generation;
    return handle;
}

/* The pointer is valid until the next entity_destroy, which may move any
   entity. Keep handles, not pointers, across destroys. The last two checks
   make any handle the pool did not hand out (garbage, a retired slot) resolve
   to nil too: every slot below high_water_mark has a written slot_to_position. */
internal Entity *entity_get(EntityPool *pool, EntityHandle handle) {
    U32 position;
    if (handle.index == 0 || handle.index >= pool->high_water_mark) return (Entity *)&entity_nil;
    if (pool->generation[handle.index] != handle.generation) return (Entity *)&entity_nil;
    position = pool->slot_to_position[handle.index];
    if (position >= pool->live_count || pool->position_to_slot[position] != handle.index) return (Entity *)&entity_nil;
    return &pool->entities[position];
}

/* The handle of the entity at a dense position, for code that walks the array. */
internal EntityHandle entity_handle_get(EntityPool *pool, U32 position) {
    U32 slot;
    ASSERT(position < pool->live_count);
    slot = pool->position_to_slot[position];
    return entity_handle_make(slot, pool->generation[slot]);
}

internal EntityHandle entity_create(EntityPool *pool, EntityKind kind, F32 x, F32 y) {
    U32 slot = 0;
    U32 position;
    if (pool->first_free != 0) {
        slot = pool->first_free;
        pool->first_free = pool->next_free[slot];
    } else if (pool->high_water_mark < ENTITY_POOL_CAPACITY) {
        slot = pool->high_water_mark;
        pool->high_water_mark += 1;
        pool->generation[slot] = 1;   /* first use of this slot; generation 0 is never handed out */
    }
    if (slot == 0) return entity_handle_make(0, 0);   /* full: the nil handle */
    position = pool->live_count;   /* below capacity: at most capacity - 1 slots are ever live */
    pool->live_count += 1;
    entity_init(&pool->entities[position], kind, x, y);
    pool->position_to_slot[position] = slot;
    pool->slot_to_position[slot] = position;
    return entity_handle_make(slot, pool->generation[slot]);
}

/* Swap-remove: the last live entity moves into the hole, and both maps follow it. */
internal void entity_destroy(EntityPool *pool, EntityHandle handle) {
    U32 position, last, last_slot;
    if (entity_get(pool, handle) == &entity_nil) return;   /* stale or nil: nothing to do */
    position = pool->slot_to_position[handle.index];
    last = pool->live_count - 1;   /* live_count >= 1: the handle is live */
    if (position != last) {
        last_slot = pool->position_to_slot[last];
        pool->entities[position]          = pool->entities[last];
        pool->position_to_slot[position]  = last_slot;
        pool->slot_to_position[last_slot] = position;
    }
    pool->live_count = last;
    pool->generation[handle.index] += 1;   /* every outstanding handle is now stale */
    /* After 2^32 uses the generation wraps to 0, which is never handed out: retire
       the slot for good rather than let an old handle match it again. */
    if (pool->generation[handle.index] == 0) {
        pool->retired_count += 1;
        ASSERT(pool->retired_count < ENTITY_POOL_CAPACITY / 4);   /* debug builds: make slow capacity loss loud */
        return;
    }
    pool->next_free[handle.index] = pool->first_free;
    pool->first_free = handle.index;
}

/* Batch work runs straight over the dense array and visits exactly the live entities:
   entity_array_move(pool->entities, pool->live_count, delta_time);      (section 4)
   To destroy during a pass, walk it backwards, so the entity that moves into
   the hole has already been visited:
   for (i = pool->live_count; i > 0; i -= 1) {
       if (pool->entities[i - 1].health <= 0) entity_destroy(pool, entity_handle_get(pool, i - 1));
   } */
```

The names follow `module_noun_verb` with the noun being what the function acts on: `entity_create`, `entity_get` and `entity_destroy` act on an entity and take the pool it lives in; `entity_handle_get` and `entity_handle_make` produce a handle; `entity_pool_init` acts on the pool.

What the packed layout costs: a lookup goes through one extra index (`slot_to_position`), a destroy copies one entity, dense order is not creation order, and an `Entity *` is good only until the next destroy. A slot whose generation wraps after 2^32 reuses is retired rather than reused, so the pool loses one slot per 2^32 destroys on it; `retired_count` tracks the loss and debug builds assert before it eats a quarter of the pool. A lookup costs two extra reads for the liveness check, which also turns forged or garbage handles into nil.

Why a separate `static const` nil instead of a reserved pool entry: pool memory has to be writable, so `entity_get(pool, stale)->health -= 10` would silently corrupt every later stale lookup. The read-only nil turns that into a fault. If a design really needs the nil inside the pool (for example, the pool is saved or copied as one block and handles must resolve without outside data), add an `Entity nil_entity` field to the pool, initialize it with `entity_init(&pool->nil_entity, EK_NIL, 0.0f, 0.0f)`, return it for stale handles, and `ASSERT(entity != &pool->nil_entity)` before every write.

In Rust this same pattern (a generational pool with typed indices) is the idiomatic way around long-lived cross references; section 12 has it.

## 7. Immediate-mode UI loop with one fat box type

Each frame the code says what exists. The library keeps only the minimum cross-frame state: which widget is hot (hovered) and which is active (being pressed). Every widget is the same fat `UIBox` with feature flags (Fleury). A "button" is just a helper that picks a common set of flags, so a new widget kind usually means a new combination of flags, not new code.

Widget identity here is a pointer to anything unique (Steenberg's Seduce uses the address of the edited value or a string literal; Fleury hashes a label string like `"Save##file_menu"`). If you use string-literal addresses, the strings must be unique: whether two identical literals share one address is up to the compiler, so two "save" buttons may or may not collide. When labels repeat, use the address of the edited value or a hashed "label##scope" string. An object whose address is a widget id must outlive the interaction: comparing a freed pointer, even with `==`, is undefined behaviour (Dependable C). If the object can be freed while the mouse is held, clear `ui->active` when deleting it, or use integer or hashed ids, which have no lifetime.

```c
typedef struct UIInput {
    F32 mouse_x;
    F32 mouse_y;
    U8  mouse_down;      /* held this frame */
    U8  mouse_pressed;   /* went down this frame */
} UIInput;

typedef struct UI {
    UIInput     input;
    const void *hot;      /* under the mouse this frame */
    const void *active;   /* pressed and not yet released */
} UI;

/* UIRectangle, not Rectangle: windows.h declares a GDI function named Rectangle,
   and section 11's unity build puts platform_win32.c in this translation unit. */
typedef struct UIRectangle { F32 x, y, width, height; } UIRectangle;

internal UIRectangle ui_rectangle_make(F32 x, F32 y, F32 width, F32 height) {
    UIRectangle rectangle;
    rectangle.x = x;
    rectangle.y = y;
    rectangle.width = width;
    rectangle.height = height;
    return rectangle;
}

/* Supplied by the platform/render layer. */
void platform_rectangle_draw(UIRectangle rectangle, U32 rgba);
void platform_rectangle_outline_draw(UIRectangle rectangle, U32 rgba);
void platform_text_draw(F32 x, F32 y, const char *text);

typedef enum UIBoxFlag {
    UBF_CLICKABLE       = 1 << 0,
    UBF_DRAW_BACKGROUND = 1 << 1,
    UBF_DRAW_BORDER     = 1 << 2,
    UBF_DRAW_TEXT       = 1 << 3
} UIBoxFlag;

/* One node type for every widget. Every field is valid for every box. */
typedef struct UIBox {
    U32         flags;            /* UIBoxFlag bits */
    const void *id;               /* NULL for boxes nobody interacts with */
    UIRectangle rectangle;
    const char *text;             /* "" when there is no text, never NULL */
    U32         background_rgba;
    U32         border_rgba;
} UIBox;

/* Interaction comes back as a struct, not a bool (Fleury's UI_Signal). */
typedef struct UISignal {
    U8 hovering;
    U8 pressed;
    U8 clicked;
} UISignal;

internal void ui_init(UI *ui) {
    ui->input.mouse_x       = 0.0f;
    ui->input.mouse_y       = 0.0f;
    ui->input.mouse_down    = 0;
    ui->input.mouse_pressed = 0;
    ui->hot                 = NULL;
    ui->active              = NULL;
}

internal int ui_rectangle_contains(UIRectangle rectangle, F32 x, F32 y) {
    return x >= rectangle.x && x < rectangle.x + rectangle.width &&
           y >= rectangle.y && y < rectangle.y + rectangle.height;
}

internal UIBox ui_box_make(U32 flags, const void *id, UIRectangle rectangle, const char *text) {
    UIBox box;
    box.flags           = flags;
    box.id              = id;
    box.rectangle       = rectangle;
    box.text            = text ? text : "";
    box.background_rgba = 0x505050ffu;
    box.border_rgba     = 0x202020ffu;
    return box;
}

internal UISignal ui_box_signal_compute(UI *ui, const UIBox *box) {
    UISignal signal;
    int over;
    signal.hovering = 0;
    signal.pressed  = 0;
    signal.clicked  = 0;
    if (!(box->flags & UBF_CLICKABLE) || box->id == NULL) return signal;
    over = ui_rectangle_contains(box->rectangle, ui->input.mouse_x, ui->input.mouse_y);
    if (over && (ui->active == NULL || ui->active == box->id)) ui->hot = box->id;   /* no hover look while another widget is held */
    if (ui->active == box->id) {
        if (!ui->input.mouse_down) {         /* released */
            signal.clicked = (U8)over;       /* over is 0 or 1: the cast only narrows */
            ui->active = NULL;
        }
    } else if (over && ui->input.mouse_pressed && ui->active == NULL) {   /* press must start on it */
        ui->active = box->id;
        signal.pressed = 1;
        if (!ui->input.mouse_down) {         /* pressed and released between two frames: a tap */
            signal.clicked = 1;
            ui->active = NULL;
        }
    }
    signal.hovering = (U8)over;
    return signal;
}

internal void ui_box_draw(const UI *ui, const UIBox *box) {
    U32 background = box->background_rgba;
    if (box->id != NULL && ui->active == box->id)   background = 0x404040ffu;
    else if (box->id != NULL && ui->hot == box->id) background = 0x606060ffu;
    if (box->flags & UBF_DRAW_BACKGROUND) platform_rectangle_draw(box->rectangle, background);
    if (box->flags & UBF_DRAW_BORDER)     platform_rectangle_outline_draw(box->rectangle, box->border_rgba);
    if (box->flags & UBF_DRAW_TEXT)       platform_text_draw(box->rectangle.x + 4, box->rectangle.y + 4, box->text);
}

/* Widgets are helpers that choose flags. ui_button_draw draws a button and reports a click. */
internal int ui_button_draw(UI *ui, const void *id, UIRectangle rectangle, const char *label) {
    UIBox box = ui_box_make(UBF_CLICKABLE | UBF_DRAW_BACKGROUND | UBF_DRAW_BORDER | UBF_DRAW_TEXT,
                            id, rectangle, label);
    UISignal signal = ui_box_signal_compute(ui, &box);
    ui_box_draw(ui, &box);
    return signal.clicked;
}

internal void ui_label_draw(UI *ui, UIRectangle rectangle, const char *text) {
    UIBox box = ui_box_make(UBF_DRAW_TEXT, NULL, rectangle, text);
    ui_box_draw(ui, &box);
}

internal void ui_frame_begin(UI *ui, UIInput input) { ui->input = input; ui->hot = NULL; }

/* If the active widget stopped being emitted while the mouse was held, nobody
   clears `active`; do it here once the button is up, or every button stays dead. */
internal void ui_frame_end(UI *ui) { if (!ui->input.mouse_down) ui->active = NULL; }

/* Per frame, from application state. Showing or hiding is just an if:
   ui_frame_begin(&ui, input);
   if (ui_button_draw(&ui, &document.save_id, ui_rectangle_make(10, 10, 80, 24), "Save")) document_save(&document);
   if (document.dirty && ui_button_draw(&ui, &document.revert_id, ui_rectangle_make(100, 10, 80, 24), "Revert")) document_revert(&document);
   ui_frame_end(&ui);
*/
```

Extensions from Fleury's UI series, when the UI grows: boxes pushed into a per-frame arena as a tree, with more flags (Clip, DrawDropShadow, AnimateX...); a per-key hash table for cross-frame state (hot_t, active_t, scroll), pruned when a box isn't touched in a frame; semantic sizes (pixels, text content, percent of parent, sum of children) solved in a separate layout pass; hit-testing against last frame's layout; animation as per-box floats that move a fraction toward their target each frame (`t += (target - t) * rate`). Give each new field a line in `ui_box_make`.

## 8. Semantic compression, before and after

Casey Muratori's method: write the specific code, and compress at the second real instance once the shared part is clearly the same operation.

Before: one panel, everything inline. This is the correct first draft.

```c
typedef struct Movement { U8 walk_fast; F32 speed; } Movement;

internal void movement_panel_draw_inline(UI *ui, Movement *movement, F32 x, F32 y) {
    F32 row_height = 28, width = 160;
    if (ui_button_draw(ui, &movement->walk_fast, ui_rectangle_make(x, y, width, row_height - 4),
                       movement->walk_fast ? "Walk fast: on" : "Walk fast: off")) {
        movement->walk_fast = !movement->walk_fast;
    }
    y += row_height;
    if (ui_button_draw(ui, &movement->speed, ui_rectangle_make(x, y, width, row_height - 4), "Reset speed")) {
        movement->speed = 1.0f;
    }
}
```

A second panel (camera settings) needs the same row stepping. Now the shared "stack frame" (x, y, width, row height) has appeared twice and is clearly the same operation, so it earns a struct, and the repeated "button in the next row" earns a function:

```c
typedef struct PanelLayout { F32 x, y, width, row_height; } PanelLayout;

internal PanelLayout panel_layout_begin(F32 x, F32 y, F32 width) {
    PanelLayout layout;
    layout.x = x;
    layout.y = y;
    layout.width = width;
    layout.row_height = 28;
    return layout;
}

internal UIRectangle panel_layout_row_next(PanelLayout *layout) {
    UIRectangle row = ui_rectangle_make(layout->x, layout->y, layout->width, layout->row_height - 4);
    layout->y += layout->row_height;
    return row;
}

internal int panel_button_draw(UI *ui, PanelLayout *layout, const void *id, const char *label) {
    return ui_button_draw(ui, id, panel_layout_row_next(layout), label);
}

/* A new layer on top. panel_button_draw is left untouched (no holes in granularity). */
internal void panel_toggle_draw(UI *ui, PanelLayout *layout, U8 *value, const char *on, const char *off) {
    if (panel_button_draw(ui, layout, value, *value ? on : off)) *value = !*value;
}

typedef struct Camera { U8 invert_y; F32 field_of_view; } Camera;

internal void movement_panel_draw(UI *ui, Movement *movement, F32 x, F32 y) {
    PanelLayout layout = panel_layout_begin(x, y, 160);
    panel_toggle_draw(ui, &layout, &movement->walk_fast, "Walk fast: on", "Walk fast: off");
    if (panel_button_draw(ui, &layout, &movement->speed, "Reset speed")) movement->speed = 1.0f;
}

internal void camera_panel_draw(UI *ui, Camera *camera, F32 x, F32 y) {
    PanelLayout layout = panel_layout_begin(x, y, 160);
    panel_toggle_draw(ui, &layout, &camera->invert_y, "Invert Y: on", "Invert Y: off");
    if (panel_button_draw(ui, &layout, &camera->field_of_view, "Reset FOV")) camera->field_of_view = 90.0f;
}
```

What did not happen: no `IWidget`, no `WidgetFactory`, no layout strategy object, no panel base class. The struct came out of the code; it was not designed ahead of it. All three levels (`ui_button_draw`, `panel_button_draw`, `panel_toggle_draw`) stay public, so a caller with an unusual need drops one level down instead of hitting a wall. If the two panels had only looked alike (say the camera panel was about to grow sliders and tabs), leaving the copies alone would have been the right call.

## 9. Result AND errors

Return the (possibly empty) result together with the errors, so callers process the result in a straight line and look at errors when they choose to.

```c
typedef struct Message {
    struct Message *next;
    U64             line;
    const char     *reason;   /* static text */
    String8         input;    /* view into the parsed text: no copy, valid as long as the text */
} Message;
typedef struct MessageList { Message *first; Message *last; U64 count; } MessageList;

typedef struct IntegerParseResult {
    S32        *values;   /* never NULL-checked by callers: count may simply be 0 */
    U64         count;
    MessageList errors;
} IntegerParseResult;

internal MessageList message_list_make(void) {
    MessageList list;
    list.first = NULL;
    list.last  = NULL;
    list.count = 0;
    return list;
}

internal void message_list_push(Arena *arena, MessageList *list, U64 line, const char *reason, String8 input) {
    Message *message = (Message *)arena_push(arena, sizeof *message);
    message->next   = NULL;
    message->line   = line;
    message->reason = reason;
    message->input  = input;
    if (list->last) list->last->next = message; else list->first = message;
    list->last = message;
    list->count += 1;
}

/* One 32-bit integer per line. Bad lines become messages; good lines still come
   through. Blank lines are skipped on purpose; a trailing '\r' (CRLF) is ignored. */
internal IntegerParseResult integer_lines_parse(Arena *arena, String8 text) {
    IntegerParseResult result;
    U64 maximum_lines, line, start, i, j, magnitude;   /* counts, positions, digits: unsigned */
    String8 line_text;
    S64 value;   /* signed, because negative values are meaningful here; -2147483648 fits */
    int negative, valid;   /* booleans: int, as C's ! and comparisons produce */
    U8 character;

    maximum_lines = 1;
    for (i = 0; i < text.size; i += 1) maximum_lines += (text.str[i] == '\n');
    result.values = (S32 *)arena_push_array(arena, sizeof *result.values, maximum_lines);   /* one maximum-size allocation */
    result.count  = 0;
    result.errors = message_list_make();

    line = 1;
    i = 0;
    while (i < text.size) {
        start = i;
        while (i < text.size && text.str[i] != '\n') i += 1;
        line_text = str8_substring(text, start, i);
        i += 1;   /* skip newline */
        if (line_text.size && line_text.str[line_text.size - 1] == '\r') line_text.size -= 1;

        negative = 0;
        magnitude = 0;
        j = 0;
        if (line_text.size && line_text.str[0] == '-') { negative = 1; j = 1; }
        valid = j < line_text.size;
        for (; j < line_text.size; j += 1) {
            character = line_text.str[j];
            if (character < '0' || character > '9') { valid = 0; break; }
            magnitude = magnitude * 10 + (U64)(character - '0');
            if (magnitude > (U64)S32_MAX + 1) { valid = 0; break; }   /* stop long before U64 could wrap */
        }
        value = negative ? -(S64)magnitude : (S64)magnitude;   /* magnitude is small here: the casts are exact */
        if (valid && (value < S32_MIN || value > S32_MAX)) valid = 0;
        if (valid) {
            result.values[result.count] = (S32)value;
            result.count += 1;
        } else if (line_text.size) {
            message_list_push(arena, &result.errors, line, "not a 32-bit integer", line_text);
        }
        line += 1;
    }
    return result;
}

/* IntegerParseResult result = integer_lines_parse(arena, text);
   for (message = result.errors.first; message != NULL; message = message->next) report(message);
   total = sum(result.values, result.count);   works on partial input too */
```

A parser like this reads untrusted input, and the skill writes it by hand rather than pull in a library (SKILL.md, "Dependencies and builds"): every index is checked against a size before it is used, and the function belongs under a fuzzer (libFuzzer or AFL feeding random bytes, with ASan and UBSan on) before it faces real input.

## 10. AoS vs SoA, hot/cold splitting, existential processing

Ask first: how many are there, how often is each field touched, which fields are read together? The answers pick the layout. With small N, keep the plain array of fat structs from section 4. Reach for the layout below when N is large and a measurement shows the loop matters.

```c
/* AoS: right when every loop uses most fields of each record. */
typedef struct ParticleAoS {
    F32  x, y, velocity_x, velocity_y;   /* hot: read every frame */
    U32  color;                          /* read only by the renderer */
    char debug_name[32];                 /* cold: almost never read */
} ParticleAoS;

/* SoA: right when the hot loop reads a few fields of many records.
   The integrate loop now touches only bytes it uses. */
typedef struct ParticleCold { char debug_name[32]; } ParticleCold;   /* cold: parallel array, same index */

typedef struct ParticleSet {
    F32 *x, *y, *velocity_x, *velocity_y;   /* hot */
    U32 *color;                             /* renderer */
    ParticleCold *cold;                     /* must move with the others on every swap */
    U32  count;                             /* live particles are packed in [0, count) */
    U32  capacity;
} ParticleSet;

/* Arrays stay uninitialized: only [0, count) is ever read, and count starts at 0. */
internal ParticleSet particle_set_make(Arena *arena, U32 capacity) {
    ParticleSet set;
    set.x          = (F32 *)arena_push_array(arena, sizeof *set.x, capacity);
    set.y          = (F32 *)arena_push_array(arena, sizeof *set.y, capacity);
    set.velocity_x = (F32 *)arena_push_array(arena, sizeof *set.velocity_x, capacity);
    set.velocity_y = (F32 *)arena_push_array(arena, sizeof *set.velocity_y, capacity);
    set.color      = (U32 *)arena_push_array(arena, sizeof *set.color, capacity);
    set.cold       = (ParticleCold *)arena_push_array(arena, sizeof *set.cold, capacity);
    set.count      = 0;
    set.capacity   = capacity;
    return set;
}

/* Where there is one, there are many: the function takes the whole batch. */
internal void particle_set_integrate(ParticleSet *set, F32 delta_time) {
    const U32 count = set->count;              /* hoist reads out of the loop */
    F32 *x = set->x, *y = set->y;
    const F32 *velocity_x = set->velocity_x, *velocity_y = set->velocity_y;
    U32 i;
    for (i = 0; i < count; i += 1) {
        x[i] += velocity_x[i] * delta_time;
        y[i] += velocity_y[i] * delta_time;
    }
}

/* Existential processing: being in [0, count) IS being alive. No `alive` flag,
   no branch in the loop. Removal swaps the last live item into the hole. */
internal void particle_set_remove(ParticleSet *set, U32 index) {
    U32 last;
    ASSERT(index < set->count);   /* a caller bug, caught in APP_SLOW builds; it also rules out
                                     count == 0, where last would wrap. Add a real check if
                                     data, not code, chooses the index. */
    last = set->count - 1;
    set->x[index]          = set->x[last];
    set->y[index]          = set->y[last];
    set->velocity_x[index] = set->velocity_x[last];
    set->velocity_y[index] = set->velocity_y[last];
    set->color[index]      = set->color[last];
    set->cold[index]       = set->cold[last];
    set->count = last;
}
```

Notes from the DOD research:
- Keep AoS when fields are always used together; SoA only pays when access is partial.
- With small N, as in most application code, these layout tricks rarely matter. What carries over is "know your data", batching (one query for N rows instead of N queries), common case first, and plain data plus functions.
- Measure before and after. In the Zig AST rework, cache misses actually went up while instructions, cycles and wall time went down. "DOD always reduces cache misses" is not a safe claim.

## 11. Unity build and one build script

`main.c` includes every implementation file once, so there is one translation unit and no header-per-file busywork:

```c
/* src/main.c : the only file passed to the compiler */
#include "base.c"
#include "arena.c"
#include "strings.c"
#include "platform_linux.c"   /* or platform_win32.c, chosen by the build script */
#include "app.c"
```

```sh
#!/bin/sh
# build.sh : the whole build. Full rebuild every time; should take seconds.
set -e
cd "$(dirname "$0")"    # works from any directory
mkdir -p build
# -std=c89 -pedantic keeps new code inside the dependable subset; it must also build with -std=c99/c11/c2x.
cc -std=c89 -pedantic -g -O0 -Wall -Wextra -Werror=implicit-function-declaration \
   -DAPP_INTERNAL=1 -DAPP_SLOW=1 \
   src/main.c -o build/app -lm
```

Optional hot reload (Handmade Hero day 21): build `app.c` as a shared library exposing one entry point such as `app_update_and_render(AppMemory *memory, AppInput *input, AppOutput *output)`. The host owns all memory and passes it in every frame, and reloads the library when the file changes. Never keep state in `static` variables inside the reloadable module.

Trade-offs to keep in mind: a unity build makes one large translation unit (more memory per compile) and file-local `static` names can collide. Critics exist ("The Poison of Unity Builds", 2025). In a codebase that already has a working build system, don't replace it unasked.

## 12. Low-level translations: C++, Zig, Odin, Rust

The ideas in sections 1-11 carry over; the C spelling doesn't have to. In each language, follow its idioms and the codebase, and keep the same decisions: the caller picks lifetimes, cross-references are typed indices with generations, variants follow how their features combine, structs are filled in by one function that names every field, and unsigned types hold counts, sizes and indices.

**C++.** Write C-style C++: the C above compiles as C++98, C++11 and C++17 unchanged, which is why allocations carry a cast. Structs, free functions, enum plus `switch`, arenas, pointer-plus-count views (`std::span` in C++20 code that has it). For a closed set use a tag plus a union, or `std::variant` where the codebase already does. Avoid deep inheritance, virtual calls in hot loops, and an RAII wrapper or `new` per small object; one arena with one release replaces them. Standard containers are fine away from hot paths. Integers follow the C rule; container `size()` is unsigned, so index with `size_t`. Handmade code overloads operators for vector math and Steenberg bans it: follow the codebase.

**Zig.** The language already leans this way. Functions that allocate take a `std.mem.Allocator` parameter; the caller passes an arena (`std.heap.ArenaAllocator`) for the result and, when the function needs temporary memory, a second allocator for scratch, the same explicit pair as `path_normalize`. Struct literals must name every field that has no default, so leave defaults off and get explicit initialization from the compiler; `undefined` marks memory you deliberately leave unset (Debug builds fill it with 0xAA). Use a tagged `union(enum)` with `switch` for a closed set, and a struct with a `kind` enum and a `flags` field for a fat struct (a `packed struct(u32)` of `bool`s is the idiomatic flag word). Handles are a struct of two `u32`s, or a non-exhaustive `enum(u32) { _ }` for a distinct index type. `std.MultiArrayList` gives SoA behind an AoS-like API. Errors are error unions; for result AND errors, return a struct holding the result and an error list. Unsigned overflow traps in Debug and ReleaseSafe builds, which catches mistakes but doesn't replace comparing before subtracting.

**Odin.** Also native territory, with two differences from the skill's C. First, allocators: follow Odin's idiom and rely on the implicit `context.allocator` and `context.temp_allocator`. Temporary memory comes from `context.temp_allocator`, released once per frame or request with `free_all(context.temp_allocator)`; for a batch with its own lifetime, set `context.allocator` to an arena (`mem.Arena` or `virtual.Arena`) for that scope and release the arena once. Give a procedure an explicit `allocator := context.allocator` parameter only when it must allocate into a lifetime the caller chooses that differs from the context's. This is the owner's choice for Odin and differs on purpose from the C rule, where scratch arenas are passed explicitly. Second, Odin zero-initializes every variable, so ZII is the language's grain there: keep it, still write one `entity_make` procedure that sets every field, and use `---` only for memory you deliberately leave uninitialized. Use `union` for closed sets (it carries its own tag), `bit_set[Entity_Flag; u32]` for flag words, `distinct u32` for typed indices, `#soa` arrays for SoA, and multiple return values for result AND errors. Odin's naming idiom is `Ada_Case` types and `snake_case` procedures; follow it.

**Rust.** Indices and generations instead of `Rc<RefCell<T>>` graphs, a fat struct with a flag word instead of a trait object per kind, an enum with `match` for a closed set, and `Option` and `Result` where C would use a nil object, because they are the language's idiom. Lifetimes are grouped with a `Vec` per lifetime, cleared and reused (`clear()` keeps the capacity), or a bump arena the project already uses. No `Default` derive on the fat struct: a struct literal must name every field, which is explicit initialization checked by the compiler.

```rust
#[derive(Clone, Copy, PartialEq, Eq, Debug)]
pub enum EntityKind { Player, Monster, Door }

// Features are bits in one unsigned word, not kinds (no bitflags crate needed).
pub const ENTITY_MOVES: u32 = 1 << 0;
pub const ENTITY_HAS_HEALTH: u32 = 1 << 1;
pub const ENTITY_SOLID: u32 = 1 << 2;

#[derive(Clone, Copy, Debug)]
pub struct Entity { pub kind: EntityKind, pub flags: u32, pub x: f32, pub y: f32, pub velocity_x: f32, pub velocity_y: f32, pub health: i32 }

pub fn entity_make(kind: EntityKind, x: f32, y: f32) -> Entity {
    let (flags, health) = match kind {
        EntityKind::Player => (ENTITY_MOVES | ENTITY_HAS_HEALTH | ENTITY_SOLID, 100),
        EntityKind::Monster => (ENTITY_MOVES | ENTITY_HAS_HEALTH, 30),
        EntityKind::Door => (ENTITY_SOLID, 0),
    };
    Entity { kind, flags, x, y, velocity_x: 0.0, velocity_y: 0.0, health }   // every field, by name
}

// Batches, not single items: one loop asks about the feature, not the kind.
pub fn entities_move(entities: &mut [Entity], delta_time: f32) {
    for entity in entities.iter_mut().filter(|entity| entity.flags & ENTITY_MOVES != 0) {
        entity.x += entity.velocity_x * delta_time;
        entity.y += entity.velocity_y * delta_time;
    }
}

#[derive(Clone, Copy, PartialEq, Eq, Debug)]
pub struct EntityHandle { index: u32, generation: u32 }

pub struct EntityPool { entities: Vec<Entity>, generations: Vec<u32>, free: Vec<u32> }

impl EntityPool {
    pub fn with_capacity(capacity: usize) -> EntityPool {
        EntityPool { entities: Vec::with_capacity(capacity), generations: Vec::with_capacity(capacity), free: Vec::new() }
    }

    pub fn create(&mut self, kind: EntityKind, x: f32, y: f32) -> EntityHandle {
        let entity = entity_make(kind, x, y);
        if let Some(index) = self.free.pop() {
            self.entities[index as usize] = entity;
            return EntityHandle { index, generation: self.generations[index as usize] };
        }
        let index = u32::try_from(self.entities.len()).expect("pool: more than u32::MAX entities");
        self.entities.push(entity);
        self.generations.push(1);   // generation 0 is never handed out
        EntityHandle { index, generation: 1 }
    }

    // A stale handle gets None instead of whatever reused the slot.
    pub fn get_mut(&mut self, handle: EntityHandle) -> Option<&mut Entity> {
        let index = handle.index as usize;
        if self.generations.get(index) != Some(&handle.generation) { return None; }
        self.entities.get_mut(index)
    }

    pub fn destroy(&mut self, handle: EntityHandle) {
        if self.get_mut(handle).is_none() { return; }
        let generation = &mut self.generations[handle.index as usize];
        *generation = generation.wrapping_add(1);   // every outstanding handle is now stale
        // Wrapped to 0 after 2^32 uses: retire the slot so no old handle matches it again.
        if *generation != 0 { self.free.push(handle.index); }
    }
}
```

Unsigned habits in Rust: `usize` for lengths and indices, `u32` for ids and counts, and compare before subtracting or use `checked_sub` and `saturating_sub`. Debug builds panic on overflow, release builds wrap.

The Zig and Odin notes are prose; no Zig or Odin compiler was available to test snippets. The Rust block builds with `rustc --edition 2021 -D warnings` (2021 or later: `u32::try_from` needs the 2021 prelude) and was run with a small test `main`. Unlike the C pool in section 6, this Rust pool stores each entity at its slot, so `entities` holds free slots and is private; for batch work over many live entities, use the C pool's packed layout (a dense `Vec<Entity>` plus slot-to-position and position-to-slot maps, swap-remove on destroy).
