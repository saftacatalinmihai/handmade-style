# Casey Muratori

Molly Rocket, Handmade Hero (retired), Computer Enhance (computerenhance.com). Author of the Granny 3D animation SDK, coiner of the term "immediate-mode GUI".

## Thesis

Write the specific procedural code first. Compress shared parts only once real duplication appears ("semantic compression"). Non-pessimize by default: no needless layers, dispatch or indirection. Design APIs as layers of granularity with no holes, which hand control, data and memory to the caller.

He separates three things in performance work (from the Refterm lecture "Philosophies of Optimization", verified only via secondary citations):
- **Optimization**: hard tuning for a particular machine. Do it on measured hot paths.
- **Non-pessimization**: not doing work the problem doesn't need. Do it everywhere, in the first draft.
- **Fake optimization**: context-free folk advice. Reject it.

*Skill default differs (code style):* the C snippets in this file are in Casey's own style (C99 and C++: `//` comments, `bool`, declarations in `for`, signed `int` counts and indices, names like `Panel_Layout` and `Shape_Square`). The skill's own C is Dependable C with Steenberg's naming (`module_noun_verb` functions, enum values prefixed with the type's initials such as `ST_SQUARE`, no abbreviations) and unsigned counts and indices (`../SKILL.md`, Section 5; patterns §1); patterns.md §8 has the panel example written that way.

## Principles

### Specific first, compress later
Write exactly what this case needs, inline. Extract a function or struct when a second real instance appears. "I don't reuse anything until I have at least two instances of it occurring."
- Do: write `draw_movement_panel()` with the layout math inline. When a second panel repeats it, pull out `Panel_Layout`, `row()`, `push_button()`.
- Don't: start with `IWidget`, `WidgetFactory`, `LayoutStrategy` before one panel exists.
Worked example: `patterns.md`, section 8.

### Usable before reusable
"make your code usable before you try to make it reusable." A reusable piece is designed against at least two concrete call sites, never imagined ones.

### Procedures first; objects emerge
"Code is procedurally oriented." A struct with functions shows up when shared local state (a "shared stack frame") is pulled out of repeated procedures. Don't start from a class taxonomy of the domain.
```c
// emerged after seeing duplication:
typedef struct { float x, y, width, row_h; } Panel_Layout;
Panel_Layout panel_begin(float x, float y, float w);
void panel_row(Panel_Layout *p);
bool panel_button(Panel_Layout *p, const char *label);
```

### Optimize lifetime human effort
Judge code by the total effort to write, debug, change and adapt it over its life, not by how tidy it looks. Compressed code routes repeated operations through one path, so a fix lands everywhere.

### Layered granularity without holes
Offer low-, mid- and high-level calls, each built from the one below, all public. "never supply a higher-level function that can't be trivially replaced by a few lower-level functions." When a helper doesn't fit a new case, add a layer on top; don't change the helper in a way that breaks existing uses.
```c
bool push_button(Panel_Layout *p, const char *t, bool highlighted);
void bool_button(Panel_Layout *p, const char *t, bool *toggle) {
    if (push_button(p, t, *toggle)) *toggle = !*toggle;   // layer on top; push_button untouched
}
```
Don't change `push_button` to take `bool *`, which would force every highlighted button to own a stored bool.

### Write the calling code first
"always, always, ALWAYS start by writing some code as if you were a user." When evaluating a third-party API, write the calling code you wish you could write before reading its docs (from The Worst API Ever Made, about ETW).

### Minimize coupling, retention and inverted flow control
The 2004 reusable-components talk names five API characteristics: granularity (A or BC), redundancy (A or B), coupling (A implies B), retention (A mirrors B), flow control (A invokes B). Less coupling is always better; more caller control of flow is always better. Every retained-mode construct should have an immediate-mode equivalent; every callback- or inheritance-based API should have one that uses neither. (The five names come from secondary notes on the talk, consistent across sources.)
- Do: `results = physics_step(world, dt); for each contact in results ...` (the caller pulls).
- Don't: `class MyListener : ContactListener { void OnContact(...) override; }` as the only way in.

### Caller-owned data, memory and I/O
Accept the caller's existing types. Keep struct layouts visible unless there's a clear reason to hide them. Let the caller supply allocation, file I/O and resource management. Separate "read bytes" from "parse into objects". (Secondary notes; medium confidence.)
```c
Model *model_parse(const void *bytes, size_t n, Arena *arena);   // caller owns I/O and memory
// not: Model *model_load(const char *path);                      // hidden fopen + malloc
```

### Named constants
Define a named constant for every flag or magic value an API exposes. Undefined numeric constants hurt readability, searchability and compatibility (the ETW critique).

### Non-pessimize by default
In every first draft, avoid work the problem doesn't require: needless allocation, copying, indirection, layers, interpretation, virtual dispatch in loops. Save real optimization (machine-specific tuning, SIMD) for measured hot paths.
- Do: a flat array of structs, one pass, a plain loop.
- Don't: `List<IShape*>` of heap objects with a virtual call each in the inner loop.

### Reject fake optimization
Don't apply context-free aphorisms ("quicksort is always fastest", "X is slow"). Reason from the actual data sizes and hardware, then measure.

### Switch or table over polymorphism for bulk work
In the shape benchmark the virtual version took about 35 cycles per shape, the switch about 24, the table about 3 to 3.5: roughly 10x, about 15x once the problem got more complex, 20 to 25x with AVX. Seeing all cases together reveals shared structure such as `area = coeff[type] * w * h`.
```c
typedef enum { Shape_Square, Shape_Rect, Shape_Tri, Shape_Circle, Shape_Count } Shape_Type;
typedef struct { Shape_Type type; float w, h; } Shape;
static const float area_coeff[Shape_Count] = {1.f, 1.f, 0.5f, 3.14159265f};
float total_area(const Shape *s, int n) {
    float acc = 0;
    for (int i = 0; i < n; ++i) acc += area_coeff[s[i].type] * s[i].w * s[i].h;
    return acc;
}
```

### Expose layout to bulk-processing code
"Code should not know the internals of the objects it works with" is one of the rules he argues against. Code that processes many items should see and exploit the layout.

### No dogmatic tiny functions
He recommends generally avoiding "functions should be small" and "do one thing" as rules. Long, linear top-to-bottom functions are fine. Extraction must be earned by compression. Plain DRY (don't write the same code twice) is the one Clean Code rule he keeps.

### Performance is architectural
The "only the hotspots matter" excuse is wrong; companies rewrite whole systems because slowness is spread everywhere (Performance Excuses Debunked). Pick data layouts, layer counts and dependencies with performance in mind from the start.

### Aim for "not horribly inefficient"
Software "just needs to not be horribly inefficient." Performance-aware programming means "learning how performance works and then making smart, reasonable decisions based on that." Know rough costs: cache misses, allocations, syscalls, interpreter overhead.

### Immediate-mode UI
Describe the UI every frame from application state. The library keeps only minimal interaction state (hot and active IDs). This removes "retention mismatch" bugs between a widget tree and the app's data.
```c
if (ui_button(&ui, ID("delete"), "Delete")) delete_selected(&doc);
ui_slider(&ui, ID("zoom"), &view.zoom, 0.1f, 8.f);
```
Don't: `btn = new Button(); btn.onClick(cb); panel.add(btn);` with state copied back and forth.

### Encapsulate systems, not domain objects
From secondary summaries of The Big OOPs (BSC 2025): a "compile-time hierarchy of encapsulation that matches the domain model was a mistake." Keep related code together until it's too big. When splitting, draw the boundary where the information a system needs ends. Inside a system, data is open. Use virtual functions or tagged unions each where they fit. He also warns against ECS applied as a blanket generic pattern.

*Skill default differs:* the skill fixes one rule for variants in every language: a fat struct with a kind and flags when features cut across kinds and combine (entities, UI nodes, game objects), and the language's sum type (in C a tag plus union) for a small closed set such as tokens, AST nodes or messages. The shapes are a small closed set, so a union is acceptable; seeing the cases side by side shows their shared structure, and the table above is that rule's other form: one struct with a kind and shared fields, which is also the bulk-speed form (see `../SKILL.md`, Section 5; patterns §4 and §7 show both in C, and patterns §12 the fat struct in Rust).

### Fewer lines, layers, dependencies
The Thirty-Million-Line Problem: modern stacks are unreliable partly because of enormous layered codebases. Prefer small direct code over deep stacks you can't reason about.

### Prove it with a simple reference implementation
Refterm was a small, explicitly unoptimized reference terminal renderer (a tile shader and a glyph cache) that its README describes as orders of magnitude faster than Windows Terminal (README claims from search snippets). When someone says a thing can't be fast, a simple direct implementation settles it. Critics called the comparison proof-of-concept only (nibblestew.blogspot.com, 2021).

## Quotes

- "I don't reuse anything until I have at least two instances of it occurring." (blog_0015)
- "make your code usable before you try to make it reusable." (blog_0015)
- "Code is procedurally oriented" (blog_0015)
- "never supply a higher-level function that can't be trivially replaced by a few lower-level functions." (blog_0016)
- "always, always, ALWAYS start by writing some code as if you were a user." (blog_0025)
- "Our job is to write programs that run well on the hardware that we are given." (Clean Code, Horrible Performance)
- "just needs to not be horribly inefficient." (Performance-Aware series welcome)
- "Modern software is more like 1000 times slower than it should be." (same; passed through a summarizer, treat as near-verbatim)
- "There's really not a lot there to argue about." (on IMGUI, blog_0001)

## Tensions

- Clean Code: rejects polymorphism-over-switch, hiding internals from hot code, small functions and "do one thing" as defaults.
- "Premature optimization is the root of all evil": non-pessimization belongs in the first draft.
- Grug/Carson Gross: agree on late factoring and long functions; grug accepts slow simple tech and says optimize only with a profile. Combine them: don't pessimize, don't micro-optimize without measuring.
- Eskil Steenberg designs the public API header first; Casey compresses after the fact. Reconcile: design module boundaries early, grow internals sequentially.
- Bret Victor targets new media and visual tools; Casey works within today's languages and is skeptical of high-level visual hype.
- Critics say his views are skewed by game-engine work.

## Sources

- Semantic Compression: https://caseymuratori.com/blog_0015
- Complexity and Granularity: https://caseymuratori.com/blog_0016
- Designing and Evaluating Reusable Components (2004): https://caseymuratori.com/blog_0024 (secondary notes: https://gist.github.com/vsapsai/6f524c5095a7ae647f1746c762954f9f)
- The Worst API Ever Made: https://caseymuratori.com/blog_0025
- Immediate-Mode Graphical User Interfaces: https://caseymuratori.com/blog_0001
- The Thirty-Million-Line Problem: https://caseymuratori.com/blog_0031
- "Clean" Code, Horrible Performance: https://www.computerenhance.com/p/clean-code-horrible-performance
- Performance-Aware series: https://www.computerenhance.com/p/welcome-to-the-performance-aware
- Performance Excuses Debunked: https://www.computerenhance.com/p/performance-excuses-debunked
- The Big OOPs: https://www.youtube.com/watch?v=wo84LFzx5nI (content via secondary summary)
- Refterm lecture: https://www.youtube.com/watch?v=pgoetgxecw8 ; repo https://github.com/cmuratori/refterm

Gaps: no transcript of "Simple Code, High Performance" (2021) was found. The Big OOPs content and the five API characteristics come from secondary sources.
