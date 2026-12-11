# Concrete patterns

Working sketches of the techniques the skill refers to. The C follows the skill's default dialect, Dependable C (see `eskil-steenberg.md`): C89 that keeps the same meaning under every later standard. Declarations go at the top of a block, and the code uses no VLAs, designated initializers, compound literals, `inline`, `bool`, or `long long` outside the portability header. Comments are `/* */` because C89 has no `//` (that follows from C89 itself, not from anything Steenberg wrote). Fixed-width integers and the debug break come from the small portability header in section 1. Every struct is filled in field by field, with no `= {0}`, `memset` or `calloc` zero-fill. The one exception is the read-only nil object (sections 5 and 6), which is a `static const` with a brace initializer.

Names in the C follow Steenberg's conventions, the skill's default: functions are `module_noun_verb` (`str8_list_push`, `entity_pool_init`), where the noun is the thing the function makes, changes or returns, types are `CamelCase`, macros and constants are `UPPER_CASE`, enum values carry the initials of their type, kind enums end in a `_COUNT` entry and bit-flag enums don't (`EntityKind` gives `EK_PLAYER` ... `EK_COUNT`, `EntityFlag` gives `EF_MOVES`), allocations use `sizeof *p` rather than `sizeof(Type)`, and words are not abbreviated. The short forms the skill allows are module prefixes (`str8_`, `ui_`), Fleury's `String8.str` field, the base types (`U32`, `F32`, after Fleury and Handmade; Steenberg writes `uint32`) and the loop counters `i`, `j`, `k`. Scratch arenas are passed explicitly, as a parameter. The TypeScript, Python, Go and Rust in section 14 follow their languages' own naming idioms.

Concatenated in order, with the `path_normalize` block from `../SKILL.md` and a test `main` that stubs `platform_rectangle_draw`, `platform_rectangle_outline_draw` and `platform_text_draw`, the C blocks in sections 1-10 build and run cleanly with GCC and Clang under `-std=c89 -pedantic`, `-std=c99`, `-std=c11`, `-std=c17` and `-std=c2x`, all with `-Wall -Wextra -Wno-unused-function -Wdeclaration-after-statement -Wvla -fsanitize=address,undefined`, and under Clang's MemorySanitizer. They also compile as C++98, C++11 and C++17 (`g++ -x c++ -fsyntax-only`). You need `-Wno-unused-function` because nothing in the patterns calls every `static` function. Section 11's first block is an include list for a real project, not code to concatenate. This is teaching code. Adapt it to the project's existing base layer, naming, dialect and allocator, and don't paste it in next to a base layer that already exists.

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
12. htmx: locality of behaviour, template fragments, HATEOAS (Gross)
13. Client-side immediate-mode web UI, when server rendering doesn't fit (Muratori, Fleury, Victor)
14. Same ideas outside C (TypeScript, Python, Go, Rust)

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

typedef S32   B32;   /* bool, true and false are treated as reserved words */
typedef float F32;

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
    int at = 20;
    digits[20] = '\0';
    do { at -= 1; digits[at] = (char)('0' + (int)(value % 10)); value /= 10; } while (value != 0);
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
- Memory that lives until process exit is never freed. The OS reclaims it.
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

internal B32 str8_match(String8 a, String8 b) {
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

internal B32 node_is_nil(const Node *node) { return node == NULL || node == &node_nil; }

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

Store `{index, generation}` handles instead of pointers. A stale handle resolves to the read-only nil entity instead of aliasing whatever reused the slot. Slot 0 is reserved and never handed out, so the handle `{0, 0}` is the nil handle. The pool's bookkeeping (generations, free list) sits in arrays beside the entities, so `Entity` stays the plain fat struct from section 4 and `entity_init` still owns all of its fields.

```c
#define ENTITY_POOL_CAPACITY 1024

typedef struct EntityHandle { U32 index; U32 generation; } EntityHandle;

typedef struct EntityPool {
    Entity entities[ENTITY_POOL_CAPACITY];     /* entities[0] is reserved and never used */
    U32    generation[ENTITY_POOL_CAPACITY];
    U32    next_free[ENTITY_POOL_CAPACITY];    /* free-list link, only meaningful when the slot is free */
    U32    first_free;                         /* 0: free list is empty */
    U32    high_water_mark;                    /* slots [1, high_water_mark) have been used at least once */
} EntityPool;

/* What nil and stale handles resolve to: read-only, like node_nil in section 5.
   Fields in Entity order: kind, flags, x, y, velocity_x, velocity_y, health. */
static const Entity entity_nil = { EK_NIL, 0, 0.0f, 0.0f, 0.0f, 0.0f, 0 };

/* Slot 0 and the slots at or above high_water_mark are deliberately left
   uninitialized: nothing reads them. */
internal void entity_pool_init(EntityPool *pool) {
    pool->generation[0]   = 0;
    pool->next_free[0]    = 0;
    pool->first_free      = 0;
    pool->high_water_mark = 1;
}

internal EntityHandle entity_handle_make(U32 index, U32 generation) {
    EntityHandle handle;
    handle.index = index;
    handle.generation = generation;
    return handle;
}

internal Entity *entity_get(EntityPool *pool, EntityHandle handle) {
    B32 in_range  = handle.index > 0 && handle.index < pool->high_water_mark;
    B32 same_life = in_range && pool->generation[handle.index] == handle.generation;
    return same_life ? &pool->entities[handle.index] : (Entity *)&entity_nil;
}

internal EntityHandle entity_create(EntityPool *pool, EntityKind kind, F32 x, F32 y) {
    U32 index = 0;
    if (pool->first_free != 0) {
        index = pool->first_free;
        pool->first_free = pool->next_free[index];
    } else if (pool->high_water_mark < ENTITY_POOL_CAPACITY) {
        index = pool->high_water_mark;
        pool->high_water_mark += 1;
        pool->generation[index] = 1;   /* first use of this slot */
    }
    if (index == 0) return entity_handle_make(0, 0);   /* full: the nil handle */
    entity_init(&pool->entities[index], kind, x, y);
    return entity_handle_make(index, pool->generation[index]);
}

internal void entity_destroy(EntityPool *pool, EntityHandle handle) {
    Entity *entity = entity_get(pool, handle);
    if (entity == &entity_nil) return;
    pool->generation[handle.index] += 1;   /* every outstanding handle is now stale (unsigned: wraps safely) */
    pool->next_free[handle.index] = pool->first_free;
    pool->first_free = handle.index;
}
```

The names follow `module_noun_verb` with the noun being what the function acts on: `entity_create`, `entity_get` and `entity_destroy` act on an entity and take the pool it lives in; `entity_pool_init` acts on the pool.

Why a separate `static const` nil instead of using slot 0 as the nil entity: slot 0 is pool memory, so it has to be writable, and `entity_get(pool, stale)->health -= 10` would silently corrupt every later stale lookup. The read-only nil turns that into a fault. If a design really needs the nil inside the pool (for example, the pool is saved or copied as one block and handles must resolve without outside data), initialize slot 0 with `entity_init(&pool->entities[0], EK_NIL, 0.0f, 0.0f)`, return it for stale handles, and `ASSERT(entity != &pool->entities[0])` before every write.

In Rust or other ownership-typed languages, this same pattern (a generational arena with typed indices) is the idiomatic way around long-lived cross references.

## 7. Immediate-mode UI loop with one fat box type

Each frame the code says what exists. The library keeps only the minimum cross-frame state: which widget is hot (hovered) and which is active (being pressed). Every widget is the same fat `UIBox` with feature flags (Fleury). A "button" is just a helper that picks a common set of flags, so a new widget kind usually means a new combination of flags, not new code.

Widget identity here is a pointer to anything unique (Steenberg's Seduce uses the address of the edited value or a string literal; Fleury hashes a label string like `"Save##file_menu"`). If you use string-literal addresses, the strings must be unique: whether two identical literals share one address is up to the compiler, so two "save" buttons may or may not collide. When labels repeat, use the address of the edited value or a hashed "label##scope" string. An object whose address is a widget id must outlive the interaction: comparing a freed pointer, even with `==`, is undefined behaviour (Dependable C). If the object can be freed while the mouse is held, clear `ui->active` when deleting it, or use integer or hashed ids, which have no lifetime.

```c
typedef struct UIInput {
    F32 mouse_x;
    F32 mouse_y;
    B32 mouse_down;      /* held this frame */
    B32 mouse_pressed;   /* went down this frame */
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
    B32 hovering;
    B32 pressed;
    B32 clicked;
} UISignal;

internal void ui_init(UI *ui) {
    ui->input.mouse_x       = 0.0f;
    ui->input.mouse_y       = 0.0f;
    ui->input.mouse_down    = 0;
    ui->input.mouse_pressed = 0;
    ui->hot                 = NULL;
    ui->active              = NULL;
}

internal B32 ui_rectangle_contains(UIRectangle rectangle, F32 x, F32 y) {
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
    B32 over;
    signal.hovering = 0;
    signal.pressed  = 0;
    signal.clicked  = 0;
    if (!(box->flags & UBF_CLICKABLE) || box->id == NULL) return signal;
    over = ui_rectangle_contains(box->rectangle, ui->input.mouse_x, ui->input.mouse_y);
    if (over && (ui->active == NULL || ui->active == box->id)) ui->hot = box->id;   /* no hover look while another widget is held */
    if (ui->active == box->id) {
        if (!ui->input.mouse_down) {         /* released */
            signal.clicked = over;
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
    signal.hovering = over;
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
internal B32 ui_button_draw(UI *ui, const void *id, UIRectangle rectangle, const char *label) {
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
typedef struct Movement { B32 walk_fast; F32 speed; } Movement;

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

internal B32 panel_button_draw(UI *ui, PanelLayout *layout, const void *id, const char *label) {
    return ui_button_draw(ui, id, panel_layout_row_next(layout), label);
}

/* A new layer on top. panel_button_draw is left untouched (no holes in granularity). */
internal void panel_toggle_draw(UI *ui, PanelLayout *layout, B32 *value, const char *on, const char *off) {
    if (panel_button_draw(ui, layout, value, *value ? on : off)) *value = !*value;
}

typedef struct Camera { B32 invert_y; F32 field_of_view; } Camera;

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
    U64 maximum_lines, line, start, i, j;
    String8 line_text;
    S64 sign, magnitude, value;   /* S64: no signed-overflow UB, and -2147483648 fits */
    B32 valid;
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

        sign = 1;
        magnitude = 0;
        j = 0;
        if (line_text.size && line_text.str[0] == '-') { sign = -1; j = 1; }
        valid = j < line_text.size;
        for (; j < line_text.size; j += 1) {
            character = line_text.str[j];
            if (character < '0' || character > '9') { valid = 0; break; }
            magnitude = magnitude * 10 + (S64)(character - '0');
            if (magnitude > (S64)S32_MAX + 1) { valid = 0; break; }   /* stop before S64 can overflow */
        }
        value = sign * magnitude;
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
    ASSERT(index < set->count);   /* also rules out count == 0, where last would wrap */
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
- In a typical web app with small N, these layout tricks rarely matter. What carries over is "know your data", batching (one query for N rows instead of N queries), common case first, and plain data plus functions.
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

## 12. htmx: locality of behaviour, template fragments, HATEOAS

The skill's web default when the use case fits (online, shaped like documents, CRUD or navigation, no offline need, no high-frequency interaction). The behaviour is on the element that has it. The server returns HTML, and the HTML carries the actions that are currently allowed.

```html
<!-- contacts.html : the feature's markup in one file.
     CSRF: state-changing hx-post requests need a token, e.g. on <body>:
     hx-headers='{"X-CSRFToken": "{{ csrf_token }}"}' (use your framework's name). -->
<table>
  <tbody id="contacts">
    {% block rows %}{% for c in contacts %}
      {% block contact_row scoped %}  {# scoped: lets the block see the loop variable c #}
      <tr id="contact-{{ c.id }}">
        <td>{{ c.name }}</td>
        <td>{{ c.email }}</td>
        <td>
          {% if c.archived %}
            <button hx-post="/contacts/{{ c.id }}/unarchive"
                    hx-target="#contact-{{ c.id }}" hx-swap="outerHTML">Unarchive</button>
          {% else %}
            <button hx-post="/contacts/{{ c.id }}/archive"
                    hx-target="#contact-{{ c.id }}" hx-swap="outerHTML">Archive</button>
          {% endif %}
        </td>
      </tr>
      {% endblock %}
    {% endfor %}{% endblock %}
  </tbody>
</table>

<input type="search" name="q" placeholder="Search"
       hx-get="/contacts" hx-trigger="input changed delay:300ms, search"
       hx-target="#contacts">
```

The `{% block ... scoped %}` form is Jinja2 (and jinja2-fragments for Flask/FastAPI). Django needs a package such as django-render-block, whose semantics differ.

The archive endpoint renders just the `contact_row` fragment from the same template file (template fragments), not a separate partial file and not JSON. The search reuses `/contacts` and returns only the rows when htmx asks (htmx sends an `HX-Request` header), so no full page is fetched and thrown away per keystroke:

```python
# Pseudo-handlers: the shape matters, not the framework. Fragments: "rows" and "contact_row".
def archive_contact(request, contact_id):
    if not can_edit(request.user, contact_id):          # authorization on every id-taking endpoint
        return forbidden()
    contact = db.contacts.archive(contact_id)          # one data-store access, parameterized SQL inside
    log.info("contact.archived", req_id=request.id, contact_id=contact_id)
    return render_fragment("contacts.html", "contact_row", c=contact)

def list_contacts(request):
    contacts = db.contacts.search(request.args.get("q", ""))
    if request.headers.get("HX-Request"):
        return render_fragment("contacts.html", "rows", contacts=contacts)   # a block around the for loop
    return render("contacts.html", contacts=contacts)
```

What this buys you:
- Reading the button tells you what it does (locality of behaviour). There is no `app.js` that binds a click handler by id from somewhere else.
- Which buttons exist is decided by the server (HATEOAS). The client never re-implements "archived contacts can't be archived again".
- No build step, no client state store, no JSON API to version. The endpoint serves this one screen and can change freely.

Where htmx fits poorly (per the essays): spreadsheet-like interdependencies, offline use, and per-mouse-move updates. When the whole app is like that, build it client-side in immediate-mode style (section 13). When it's one widget on a server-rendered page, use an island of client-side script. Keep its state in the DOM where possible (for example a hidden input) and talk to the rest of the page through events:

```html
<form hx-post="/items/reorder" hx-trigger="end">
  <ul class="sortable">  <!-- a small sortable library fires 'end' on drop -->
    <li><input type="hidden" name="item" value="3">Milk</li>
    <li><input type="hidden" name="item" value="7">Eggs</li>
  </ul>
</form>
```

## 13. Client-side immediate-mode web UI, when server rendering doesn't fit

For offline apps, editors, visualizations and anything with high-frequency interaction, build a client-side app in immediate-mode style rather than reaching for a framework. State is plain data. One `render(state)` function redraws the whole UI from it on every update. Input is handled where each widget is drawn, by checking hot and active ids, as in section 7. The only cross-frame UI state is `hot` and `active`.

```html
<!doctype html>
<canvas id="app" width="480" height="240"></canvas>
<script>
"use strict";
// Application state: plain data, the single source of truth. Easy to log, save or diff.
const state = { count: 0, items: ["Milk", "Eggs", "Bread"], selected: -1 };

// UI state: this frame's input plus hot/active ids. Nothing else is kept between frames.
const ui = { mouseX: -1, mouseY: -1, down: false, pressed: false, hot: null, active: null, changed: false };

const canvas = document.getElementById("app");
const context = canvas.getContext("2d");

function inside(rectangle, x, y) {
  return x >= rectangle.x && x < rectangle.x + rectangle.width &&
         y >= rectangle.y && y < rectangle.y + rectangle.height;
}

// Draws a button and reports a click (press and release both on it).
function button(id, rectangle, label) {
  const over = inside(rectangle, ui.mouseX, ui.mouseY);
  let clicked = false;
  if (over && (ui.active === null || ui.active === id)) ui.hot = id;
  if (ui.active === id) {
    if (!ui.down) { clicked = over; ui.active = null; }
  } else if (over && ui.pressed && ui.active === null) {
    ui.active = id;
  }
  context.fillStyle = ui.active === id ? "#404040" : ui.hot === id ? "#606060" : "#505050";
  context.fillRect(rectangle.x, rectangle.y, rectangle.width, rectangle.height);
  context.fillStyle = "#ffffff";
  context.fillText(label, rectangle.x + 8, rectangle.y + rectangle.height / 2);
  if (clicked) ui.changed = true;
  return clicked;
}

// The whole UI, from state, every update. Showing or hiding is an if.
function render(appState) {
  ui.hot = null;
  context.clearRect(0, 0, canvas.width, canvas.height);
  context.textBaseline = "middle";
  context.font = "14px sans-serif";
  if (button("add", { x: 10, y: 10, width: 120, height: 28 }, `Clicked ${appState.count}`)) appState.count += 1;
  appState.items.forEach((item, i) => {
    const label = (i === appState.selected ? "> " : "") + item;
    if (button("item:" + item, { x: 10, y: 50 + i * 32, width: 160, height: 28 }, label)) appState.selected = i;
  });
  if (appState.selected >= 0 && button("clear", { x: 180, y: 10, width: 120, height: 28 }, "Clear selection")) {
    appState.selected = -1;
  }
  if (!ui.down) ui.active = null;   // the active widget may have disappeared
}

function update() {
  ui.changed = false;
  render(state);
  ui.pressed = false;
  if (ui.changed) render(state);   // show the effect of this input immediately
}

// Pointer capture keeps move and up events coming to the canvas after a drag leaves it,
// so a release outside the canvas is tested at its real position and doesn't click.
canvas.addEventListener("pointermove", (event) => { ui.mouseX = event.offsetX; ui.mouseY = event.offsetY; update(); });
canvas.addEventListener("pointerdown", (event) => {
  canvas.setPointerCapture(event.pointerId);
  ui.mouseX = event.offsetX; ui.mouseY = event.offsetY; ui.down = true; ui.pressed = true; update();
});
canvas.addEventListener("pointerup", (event) => { ui.mouseX = event.offsetX; ui.mouseY = event.offsetY; ui.down = false; update(); });
canvas.addEventListener("pointercancel", () => { ui.down = false; ui.active = null; update(); });
update();
</script>
```

Notes:
- Ids come from the data (`"item:" + item`), not from the position, so they stay stable when the list changes. Use a real key (a database id) when item labels can repeat.
- This redraws on input only. For animation or live data, call `update` from `requestAnimationFrame` instead, and pass time in as a parameter so runs can be replayed (Victor).
- A canvas has no built-in text input, accessibility tree, selection or browser find. For document-like or form-heavy screens, render DOM from state instead: one `render(state)` that rebuilds a container with `replaceChildren` (or patches a few nodes), with event handlers that change `state` and call `update`. Use a server-rendered page (section 12) when the screen is really a document.
- Keep the liveness principles: every input shows its effect at once, state is visible (a debug panel that prints `JSON.stringify(state)` costs one line), and editing works by direct manipulation where it can.

## 14. The same ideas outside C

TypeScript: plain data plus functions, a switch over a closed union, named intermediates, render as a function of state. The variant rule is the same as in C (section 4): a discriminated union for a small closed set, and one object type with a `kind` and flags when features cut across kinds and combine (UI nodes, entities, game objects).

```ts
type Shape =
  | { kind: "square"; side: number }
  | { kind: "rectangle"; width: number; height: number }
  | { kind: "circle"; radius: number };

// A small closed set, so a union is fine here. If shapes grow cross-cutting
// features (fill, outline, selection), switch to one type with a kind and flags.
function area(shape: Shape): number {
  switch (shape.kind) {
    case "square":    return shape.side * shape.side;
    case "rectangle": return shape.width * shape.height;
    case "circle":    return Math.PI * shape.radius * shape.radius;
  }
}

// Batch, not one at a time; intermediates are named so they can be printed.
function totalArea(shapes: readonly Shape[]): number {
  const areas = shapes.map(area);
  const total = areas.reduce((sum, value) => sum + value, 0);
  return total;
}
```

Seeing the cases side by side shows what they share: a width and a height times a per-kind coefficient. That gives Muratori's form (`casey-muratori.md`), one type with a kind and shared fields, which is also the faster one for bulk work:

```ts
type ShapeKind = "square" | "rectangle" | "circle";
type ShapeRecord = { kind: ShapeKind; width: number; height: number };   // a circle stores its radius in both

const areaCoefficient: Record<ShapeKind, number> = { square: 1, rectangle: 1, circle: Math.PI };

function recordArea(shape: ShapeRecord): number {
  return areaCoefficient[shape.kind] * shape.width * shape.height;
}
```

Python: batch lifetimes and batch queries instead of per-object work.

```python
# Don't: N+1 queries, one object per row, each loading its own relations.
# for order in Order.objects.all(): total += order.customer.discount * order.amount

# Do, in a Django codebase: one query, with the ORM the team already uses.
from django.db.models import F, Sum
total = (Order.objects.filter(created_at__gte=since)
         .aggregate(total=Sum(F("amount") * F("customer__discount")))["total"] or 0)

# Do, without an ORM (or when a profile shows the ORM path matters):
# know the data, fetch it once, transform it as columns.
rows = db.execute("""
    SELECT o.amount, c.discount
    FROM orders o JOIN customers c ON c.id = o.customer_id
    WHERE o.created_at >= ?""", (since,)).fetchall()
amounts   = [r[0] for r in rows]
discounts = [r[1] for r in rows]
total     = sum(a * d for a, d in zip(amounts, discounts))
print(f"orders={len(rows)} total={total:.2f}")   # every action has a visible effect
```

Go: a per-request arena-like lifetime is a reusable buffer plus slices into it.

```go
// One growable buffer reused across requests; results are slices into it.
type Scratch struct{ buf []byte }

func (s *Scratch) Reset()               { s.buf = s.buf[:0] }
func (s *Scratch) Append(b []byte) []byte {
	start := len(s.buf)
	s.buf = append(s.buf, b...)
	return s.buf[start:len(s.buf):len(s.buf)]
}
```

Note: if `append` reallocates, earlier slices keep pointing at the old backing array. That's safe in Go (the GC keeps it alive) but means "pointers stay stable" only holds if you size the buffer up front. Size it from known limits at startup, the Handmade way.

Rust: indices and generations instead of `Rc<RefCell<T>>` graphs.

```rust
#[derive(Clone, Copy, PartialEq, Eq, Debug, Default)]
pub struct Handle { index: u32, generation: u32 }

pub struct Pool<T> { items: Vec<(u32, Option<T>)>, free: Vec<u32> }

impl<T> Pool<T> {
    pub fn get(&self, h: Handle) -> Option<&T> {
        match self.items.get(h.index as usize) {
            Some((g, Some(item))) if *g == h.generation => Some(item),   // `gen` is reserved in edition 2024
            _ => None,
        }
    }
}
```

In Rust, returning `Option` here is the idiomatic choice. That's fine: the point is the handle-not-pointer design, not copying C's nil struct into a language that has a better local idiom.
