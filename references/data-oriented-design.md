# Data-oriented design (DOD)

A design discipline from game-engine programming: Mike Acton (Insomniac Games), Richard Fabian, Noel Llopis, Christer Ericson, and later Andrew Kelley (Zig).

## Thesis

A program transforms data from one form to another. So design the data first (how many items, how often each is touched, which fields are read together, which values are likely) and write simple batch transforms over dense arrays that suit the real hardware.

DOD is not only an optimization technique. Acton, Fabian and Teodorescu (ACCU Overload 167) all argue that transforms with explicit inputs and outputs over plain data are also easier to maintain, debug, test and parallelize.

Acton's three "big lies" (as reported by Teodorescu; they are not in the slide text): "Software is a platform", "Code designed around model of the world", "Code is more important than data".

### Not the same as Sharvit's Data-Oriented Programming
Yehonathan Sharvit's *Data-Oriented Programming* (DOP, Manning 2022) is a different, Clojure-style idea for information systems: separate code from data, represent data with generic maps and arrays, keep data immutable, keep the schema separate from the data. It shares "plain data plus functions" with DOD, but directly contradicts it on genericity (generic maps versus concrete packed structs) and on immutability versus in-place mutation. Don't merge them, and don't use generic maps on hot paths. (The distinction is the research's own analysis; Sharvit doesn't discuss DOD in the material read.)

## Principles

### Start from the transformation
Write down the input data, the output data and the transform between them before writing code. Structure follows from the transforms, not from domain nouns. "The purpose of all programs, and all parts of those programs, is to transform data from one form to another." (Acton) "Data is not the problem domain." (Fabian)
- Do: `void update_positions(const Vec3 *vel, Vec3 *pos, size_t n, float dt);`
- Don't: `class Player : public Character : public GameObject { virtual void Update(); }`.

### Know your data
For each kind of data: how many, how often read or written, which fields together, random or burst access, likely values. "Data is the type, frequency, quantity, shape, and probability." (Fabian) "If you don't understand the data you don't understand the problem." (Acton)
- Do: `// ~10k particles, all updated every frame, 95% active, pos+vel read together, color read only by renderer`
- Don't: design a type without knowing whether there will be 1 or 1,000,000.

### Where there is one, there are many
Default to functions over batches (pointer + count, slice, table). Look along the time axis too: the same per-frame decision over many frames is also "many". (Acton; also in Llopis 2009.)
- Do: `void damage_apply(Health *hp, const Damage *d, size_t n);`
- Don't: `for (e of entities) e->takeDamage(d);` with virtual dispatch per element.

### Reason in cache lines
A miss to RAM costs roughly hundreds of cycles; arithmetic roughly 1 to 10. Count cache lines touched and useful bytes per line. "If you don't understand the hardware, you can't reason about the cost of solving the problem." "Software does not run in a magic fairy aether powered by the fevered dreams of CS PhDs."
- Do: "Each iteration reads 4 bytes of a 64-byte struct, so about 94% of each line is wasted. Split it."
- Note: Acton's "~10x" and "~10:1" figures come from one worked example on specific (AMD Piledriver-era) hardware. They are not constants.

*Skill default differs (code style):* the C snippets in this file are short illustrations in the sources' C99/C++ style (`//` comments, `uint32_t`, declarations in `for`). The skill's own C uses Dependable C and Steenberg's naming (`module_noun_verb`, no abbreviations; patterns.md §10).

### Struct-of-arrays where access warrants it
When a loop reads only some fields of many records, store those fields contiguously. Keep array-of-structs when fields are always used together; Fabian warns SoA helps "only true when the data is not always accessed as a unit". SoA also removes padding (Zig's `MultiArrayList` keeps an AoS-like API over SoA storage).
```c
typedef struct { float *x, *y, *z; float *radius; uint32_t count; } Spheres;   // cull loop reads only these
```

### Hot/cold splitting
Split a record into the part touched every frame or request and the part touched rarely; keep the cold part in a parallel array or behind an index. Best described in Nystrom's Game Programming Patterns, "Data Locality" (the term isn't Acton's or Fabian's). The boundary is often fuzzy: profile first.

*Skill default:* consistent with this, the skill does hot/cold and SoA layout surgery only when N is large and measurements justify it (see `../SKILL.md`, Section 5).
- Do: an `AIHot { Vec2 target; uint16_t state; }` array plus an `AICold { LootTable loot; char debug_name[32]; }` array, same index.

### Indices instead of pointers
32-bit or smaller indices into arrays instead of 64-bit pointers. "Use Indexes instead of pointers." (Kelley) Halves reference size and survives relocation and serialization. Cost: type and lifetime safety (the Roc compiler case study called its result "a bit of a mess of arrays and indices"). Mitigate with distinct index types and generation counters.
```c
typedef struct { uint32_t index; } NodeIndex;
```

### Shrink the most numerous types
"Identify where you have many objects in memory, and make the size of each object smaller." "CPUs are fast, but memory is slow." (Kelley) In the Zig AST rework each node became tag (1 byte) + main_token (4) + lhs/rhs (4+4), "a total of 13 bytes per AST node"; tokens store only tag and start offset, and the end is recomputed. Result: about 19% less peak memory, about 11% faster `zig fmt`, parsing about 22% faster (PR #7920). In that benchmark cache misses went up 34.5% even as instructions, cycles and wall time fell, so measure rather than assume.

### Existential processing instead of flags
Instead of `bool is_active` or a state enum checked in a loop, keep one array per state. Membership is the state; changing state is moving between tables. "an entity has an implicit boolean hidden in the row existing in the table." "Any enum can be emulated with a variety of tables." (Fabian) "Store booleans out-of-band." (Kelley) Seven bools are 2^7 states; tables remove impossible combinations and make "how many in state X" free.
```c
update_alive(alive_monsters, alive_count);   // no `if (m->alive)` inside
// on death: swap-remove from alive[], append to dead[]
```

### Keep active items packed
Keep processed items dense at the front with a count; remove with `items[i] = items[--count];`. (Nystrom)

*Skill default differs:* the skill keeps flags in a fat struct by default and switches to membership arrays only when N is large and a measurement shows the per-item test matters (see `../SKILL.md`, Sections 3 and 5; patterns §10).

### Encodings and per-type arrays instead of virtual polymorphism
A small tag plus data, or better one homogeneous array per variant. Dispatch with a switch or by processing each array separately. Kelley: "Use 'encodings' instead of OOP/polymorphism", for example folding alive/dead into the tag (`bee_alive`, `bee_dead`) instead of a separate bool.
- Don't: `std::vector<std::unique_ptr<Shape>>` with `virtual area()`.

*Skill default differs:* the skill's variant rule is a fat struct with a kind and flags when features cut across kinds and combine, and the language's sum type (a tag plus union in C) for small closed sets. One array per variant is layout surgery: use it when N is large and a measurement shows it matters (see `../SKILL.md`, Section 5).

### Out-of-line sparse and variable data
Keep the fixed-size record small; rare or variable extras go in a side array referenced by index, or a hash map when sparse. Give common small cases their own tags (the Zig AST's `extra_data` array and one-parameter call tag).

### Common case first, not generic
"Solve for the most common case first, Not the most generic." "Solving problems you probably don't have creates more problems you definitely do." (Acton) "it's not reusable unless there are at least three things using it." (Fabian)

*Skill default differs:* the skill compresses at the second instance when it's clearly the same operation (see `../SKILL.md`, Section 5); Fabian's threshold is a reason to tolerate copies that may diverge.

### Do it offline, do it once
"The best code is code that doesn't need to exist. Do it offline. Do it once." Precompute string hashes, premultiply matrices, bake tables. Skip work whose result isn't needed.
- Don't: `find_sound("explosion")` doing string compares every frame.

### Hoist reads and decisions
Read fields and globals into locals once; hoist loop-invariant reads and branches; decide once per batch, not per item.
```c
const float dt = world->dt; const uint32_t n = world->count;
for (uint32_t i = 0; i < n; ++i) { ... }
```

### Normalize into flat tables
Flat tables with small keys; optional or repeated attributes go in separate tables, not nullable fields or nested arrays. "Unlocking a door becomes a delete from a locked-doors table." "There is no entity": an entity is a key shared by component rows (Fabian). ECS is related, but an ECS that heap-allocates entities and uses virtual components is not data-oriented.

*Skill default differs:* no blanket ECS or full normalization. With small N the skill keeps a plain array of fat structs, and splits into tables only when N is large and measurements justify it (see `../SKILL.md`, Section 5).

### Explicit inputs and outputs
Each transform declares what it reads and writes; no hidden or global writes. Accumulate locally and write shared state once. Keep inputs and make transforms idempotent so they can be rerun. "Whenever you assign a value to a variable, you are destroying history." (Fabian)
```c
void integrate(const Vel *in_vel, const Pos *in_pos, Pos *out_pos, size_t n);
```

### Tables in, tables out testing
"Create some input data, call the transform function, and check that the output data is what we expect." (Llopis) No mocks.
```c
float in[3] = {1, 2, 3}; float out[3];
scale(in, out, 3, 2.0f);
assert(out[1] == 4.0f);
```

### Keep context, constrain data
Pass down what the caller already knows (count, which case applies) instead of re-checking per item. Constrain data (fixed-size ids, known name sets) instead of pretending any value is possible.
- Do: `render_opaque(meshes, n)` and `render_transparent(meshes, n)`.
- Don't: `render(mesh)` branching on `mesh->is_transparent` for every mesh.

### Measure with budgets
State the problem, measure reproducibly, predict, implement, confirm, record. Track time and memory budgets; look at per-frame or per-request distributions, not averages. "Premature optimisation is when you optimise something without knowing whether it will make a difference." (Fabian) "Ignoring inconvenient facts is not engineering; It's dogma." (Acton)

### Recompute instead of dirty flags
Branch-free recomputation over a dense array is often faster and simpler than dirty flags and lazy caches. "It's often cheaper to do every scene matrix concatenation every frame." (Fabian)

### Layout before algorithm
"two different data layouts for an algorithm could have more impact than the algorithm used." Pull search keys into a dense array, sort for predictable branches, use wide nodes (B-trees) to cut dependent pointer hops.

## In web and business code

With small N, SoA and hot/cold tricks rarely matter. What carries over: know your data, batch (one query instead of N, the N+1 problem), common case first, plain data plus functions, explicit inputs and outputs, tables-in/tables-out tests.

## Quotes

- "Everything is a data problem. Including usability, maintenance, debug-ability, etc. Everything." (Acton)
- "Different problems require different solutions." (Acton)
- "Programmer's job is NOT to write code; Programmer's job is to solve (data transformation) problems" (Acton)
- "Good programming is hard. Bad programming is easy." (Acton)
- "Meaning is not inherent in data." (Fabian)
- "Encapsulation only seems to provide a way to hide bugs and cause assumptions in programmers." (Fabian)
- "It requires turning our mental model of the program ninety degrees" (Llopis)

## Tensions

- OOP and Clean Code: inverts "replace conditional with polymorphism"; rejects modelling code on real-world objects and hiding data behind methods.
- Standard generic containers: Acton's team used no STL and many custom allocators.
- "Premature optimization": layout is an up-front design decision because it's costly to change later, but measurement is still required.
- Maintainability is disputed: Hisham Muhammad and Teodorescu note layout changes ripple into client code and breakpoint debugging gets harder.
- Carson Gross's Locality of Behaviour conflicts with ECS-style designs where an entity's behaviour is spread across systems.
- Bret Victor optimizes representations for people; DOD for the machine. Both put the data at the center and make it visible.

## Sources

- Mike Acton, Data-Oriented Design and C++ (CppCon 2014): https://www.youtube.com/watch?v=rX0ItVEVjHc ; slides https://github.com/CppCon/CppCon2014/tree/master/Presentations/Data-Oriented%20Design%20and%20C%2B%2B
- Richard Fabian, Data-Oriented Design (book, free): https://www.dataorienteddesign.com/dodbook/
- Noel Llopis, Data-Oriented Design (2009): https://gamesfromwithin.com/data-oriented-design
- Andrew Kelley, A Practical Guide to Applying Data-Oriented Design (Handmade Seattle 2021): https://www.youtube.com/watch?v=IroPQ150F6c ; slide notes https://community.tmpdir.org/t/a-practical-guide-to-applying-data-oriented-design/560 ; Zig PR https://github.com/ziglang/zig/pull/7920
- Robert Nystrom, Data Locality: https://gameprogrammingpatterns.com/data-locality.html
- Teodorescu, Revisiting Data-Oriented Design: https://accu.org/journals/overload/30/167/teodorescu
- Roc case study: https://tweedegolf.nl/en/blog/88/data-oriented-design/ ; Hisham critique: https://hisham.hm/2022/02/
- Sharvit DOP principles: https://blog.klipse.tech/dop/2022/06/22/principles-of-dop.html

Gap: no transcript of Kelley's talk was obtained; specific byte counts from the talk weren't checked.
