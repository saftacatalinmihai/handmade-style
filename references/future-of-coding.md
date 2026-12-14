# Future of Coding / Feeling of Computing

## What it is

A research, art and podcast community started by Steve Krouse, its name partly an homage to Bret Victor's talk "The Future of Programming". It was renamed **Feeling of Computing** in April 2025; futureofcoding.org redirects to feelingof.com. The site lists Ivan Reese and Jimmy Miller as hosts. Lu Wilson appears on recent episodes (whether Lu is an official co-host isn't confirmed on the home page). Steve Krouse founded it and hosted early episodes but is not a current host. Mission: "the computer is tragically less humane than it could be."

The community has no codified coding style. The principles below are synthesized from the texts it reads and discusses (Naur, Out of the Tar Pit, Gabriel, Victor, Ink & Switch, Horowitz, Moldable Development) and from members' essays. HyperCard, Engelbart and Kay are historical inspirations, not coding rules.

## Thesis

Programs are invisible by default. Write code whose state and intermediate steps can be seen, inspected and reshaped. Keep the edit-to-feedback loop short. Avoid accidental state. Treat software as a theory that people (and agents) hold, which stays malleable, not as a sealed product.

## Principles

*Skill default differs (code style):* the C snippets here are illustrations written for this file. Like the skill's own C, they use Steenberg's naming without abbreviations, unsigned integers for counts, sizes and indices (`../SKILL.md`, Section 5), and explicit initialization (patterns.md). The `fprintf` dumps are fine as illustrations; patterns §3 suggests building text from string lists rather than with a formatter, since C89 has no `vsnprintf`, but that is a suggestion, not a SKILL.md rule.

### No hidden state
Remove each piece of long-lived state or make it visible: one struct or module per state, each with a dump, repr or debug endpoint. "People understand what they can see." "The system must have no hidden state." (Victor, Learnable Programming)
```c
typedef struct { U32 connection_count; U32 queue_length; State mode; } Server;
void server_dump(const Server *server, FILE *file) {
    fprintf(file, "connections=%lu queue=%lu mode=%s\n", (unsigned long)server->connection_count,
            (unsigned long)server->queue_length, state_name(server->mode));
}
/* DON'T: static U32 connections; in net.c and static U32 queue_length; in queue.c */
```

### Fast feedback loop
A change should be visible within seconds: watch mode, hot reload, a REPL, a harness that runs one slice of the system. Horowitz: feedback velocity "stands out ... in that more velocity is seemingly always better."
- Do: `make run-scene SCENE=x`, `npm run dev`, a `main_test_harness.c` that loads one data file and prints the result.
- Don't: require a deploy or container rebuild to see a one-line change.

### Named intermediates (feedback granularity)
Write pipelines as named steps whose intermediate values can be printed or asserted. Granularity is "how deeply into the internals of the program does the system provide visibility". Too much feedback dilutes, so treat it as information design.
```js
const rows    = parseCsv(text);
const valid   = rows.filter(isValid);
const grouped = groupBy(valid, r => r.region);
const totals  = sumEach(grouped, r => r.amount);
```

### Pure core, effects at the edges
Keep I/O and shared mutation at the edges so the core can be re-run freely in tests, a REPL or a live preview. Running half-edited programs on every change can "trigger damaging side effects" (Horowitz). Out of the Tar Pit separates logic from state and control.
- Do: `plan = compute_plan(input); apply_plan(plan, db);`
- Don't: mix `db.write` calls into the loop that decides what to write.

### Explicit dataflow for incremental recompute
When outputs depend on many inputs, make dependencies explicit (cells, a DAG, memoized selectors) so only what's downstream of a change recomputes. "Data-flow computation is most easily implemented when a program is already structured as a flat network of cells, as is the case in spreadsheets."

*Skill default differs:* the skill first recomputes derived state from essential state on every update, which is often simpler than tracking dependencies (Fabian, Steenberg). Add an explicit dependency graph when a measurement shows full recomputation is too slow (see `../SKILL.md`, Sections 3 and 5).

### Store essential state, derive the rest
"the single biggest remaining cause of complexity in most contemporary large systems is state" (Moseley & Marks). A system "should still function completely correctly if the 'accidental but useful' bits are removed ... albeit possibly unacceptably slowly." A cache must be removable without changing behavior.
```c
U64 cart_total_compute(const Cart *cart) {   /* prices in cents, never negative */
    U64 total = 0;
    U32 i;
    for (i = 0; i < cart->item_count; i += 1) total += cart->items[i].price;
    return total;
}
/* DON'T: keep c->total in sync by hand in add/remove/update */
```

### Moldable, domain-specific views
Give important domain types printers, inspectors or debug renderers that show them as the domain thinks of them: a vector as an arrow, a schedule as a timeline, a tree as an outline. "Software is shapeless. We, humans, need a shape to reason about anything." (Girba)
- Do: a C `node_debug_print(FILE *file, const Node *node)` that prints a tree as an outline, `debug_draw_bvh()`, Rust `Debug`, a `--dump` flag that writes the state as text.

### A micro-tool per question
When a question can't be answered quickly by reading, write a small throwaway script or visualizer. Moldable Development is "a way of programming through contextual micro tools built for each problem". Jimmy Miller: "a good visualization is about provoking questions, not only answering them." "you don't have to understand a codebase in its entirety to be effective in it."
- For agents: a 20-line script that prints the real runtime values or the call graph beats guessing from static reading.

### Edits flow back to the source of truth
When a view shows derived data and allows edits, map each edit back onto the canonical model or file and re-render from it (Sketch-n-Sketch-style bidirectionality).
- Do: an inline table cell dispatches `updateRecord(id, field, value)` and re-renders.
- Don't: edit DOM text and scrape it back later.

### Consider materiality
Where it fits, make what the user sees the same data the program runs on (a spreadsheet grid, a document, hypermedia that carries its own state). "the thing on the screen is supposed to be the actual thing" (Self team, quoted by Horowitz). Strict model/view separation gives "a low level of materiality". It's a trade-off, not a rule. It agrees with htmx's hypermedia-as-state and conflicts with MVC orthodoxy and DOD's layout separation.

### Code is a theory: capture the why
Naur: programming is "the programmers' building up knowledge", "any documentation being an auxiliary, secondary product"; "program revival, that is reestablishing the theory of a program merely from the documentation, is strictly impossible." Before changing unfamiliar code, rebuild its theory: run it, trace it, ask. Record why it's shaped as it is and which real-world constraint each odd branch handles. If the theory is truly lost, propose a rewrite to the user rather than patching blind.

### Gentle slope of customization
"each incremental increase in tailoring power should only require a small incremental investment of learning and skill" (Ink & Switch, Malleable Software). Rungs: config as plain data, then templates or formulas, then a scripting hook, then source.

### Tools over apps; open, shared data
Store user data in documented, inspectable formats (files, SQLite, JSON) other tools can read and write. "Many applications are avocado slicers." "Bringing AI coding tools into today's software ecosystem is like bringing a talented sous chef to a food court."

### Local-first user data
For apps handling a user's own work, keep the primary copy on the device and sync in the background. "No spinners: your work at your fingertips." "The network is optional." It's more complex than client-server (CRDTs); apply it where user ownership matters.

*Skill default differs:* a CRDT or sync library isn't on the skill's short dependency list, so it comes in only when the user asks for it or the project already uses one (see `../SKILL.md`, Section 5).

### Every action has a visible effect
Commands and mutating functions report what changed. "Every action must have a visible effect." (Victor)
```sh
$ migrate up
applied 0042_add_index (users.email)  1.2s; schema now at 0042
```

### Start concrete, then abstract
Get one concrete case working and visible. A constant becomes a parameter, then a function, only after it works. (Matches Casey Muratori's semantic compression.)

### Discovery coding
"Discovery coding is a practice of understanding a problem by writing code first." "It is only as I begin writing code that I begin to understand my problem." (Miller) Treat the first version as a probe and restructure once the shape is known. Don't front-load big design documents for unknown territory, and don't ban them either.

### Match robustness to audience
"Code that I am happy isn't robust; it doesn't try to handle every edgecase." (Miller) Personal tools can be small and non-robust; harden shared, long-lived code. Say which kind you're writing.

### Running systems are inspectable from within
Long-running programs get an in-process console, REPL, dev panel or hot-reload path (TDoPS "self-sustainability"). Jack Rusher's "Stop Writing Dead Programs" argues against batch edit-compile-run (known only from search snippets; no transcript was read).
- Do: a game console `set gravity 4.0`, an nREPL into a dev server, Handmade Hero-style DLL reload.

### Name the trade-off
"The extreme points do not represent 'good' and 'bad' designs, merely different trade-offs." (Technical Dimensions of Programming Systems) State where an option sits on feedback, composability, integrity versus openness, automation, and what it gives up. Don't call anything simply "best practice".

### Ship the simple, basically-good half
"it is better to get half of the right thing available so that it spreads like a virus", but "the initial virus has to be basically good" (Gabriel, Worse is Better). The podcast treats this as debated, not dogma.

## Quotes

- "By invoking _the_ future, the name implies that we have all the answers, or that we have a singular vision." (feelingof.com/the-name)
- "effective liveness may in fact be more a challenge of information design than one of programming-language design" (Horowitz)
- "Code reading is the bottleneck" (gtoolkit.com)
- "Despite the GUI going mainstream in the 80s, programming seems to have stalled in the era of the terminal." (Visual Programming Codex README)

## Tensions

- Materiality versus MVC and DOD layout separation.
- Naur's critique of rule-based methods versus Clean Code; agrees with Handmade and grug distrust of methodology.
- Live, late-bound runtimes (Smalltalk, Lisp, Boxer) versus batch-compiled C toolchains; Handmade still agrees on fast iteration via hot reload, but Casey and Eskil distrust runtime overhead.
- Local-first versus htmx's server-as-source-of-truth, and its complexity versus grug.
- Microservices and distributed caches multiply accidental state and reduce observability.
- Disposable personal software versus "production quality everywhere".

## Sources

- https://feelingof.com/ ; https://feelingof.com/the-name ; https://feelingof.com/episodes/080
- Horowitz, Technical Dimensions of Live Feedback in Programming Systems (PLATEAU '26): https://joshuahhh.com/dims-of-feedback/
- Jakubovic, Edwards, Petricek, Technical Dimensions of Programming Systems: https://tomasp.net/techdims/
- Ink & Switch, Malleable Software: https://www.inkandswitch.com/essay/malleable-software/ ; Local-first software: https://www.inkandswitch.com/essay/local-first/
- Naur, Programming as Theory Building: https://gwern.net/doc/cs/algorithm/1985-naur.pdf
- Moseley & Marks, Out of the Tar Pit: https://curtclifton.net/papers/MoseleyMarks06a.pdf
- Gabriel, The Rise of Worse is Better: https://www.dreamsongs.com/RiseOfWorseIsBetter.html
- Moldable Development: https://moldabledevelopment.com/ , https://gtoolkit.com/
- Jimmy Miller: https://jimmyhmiller.com/discovery-coding , https://jimmyhmiller.com/learn-codebase-visualizer
- Visual Programming Codex: https://github.com/ivanreese/visual-programming-codex (now redirects to ivyreese)

Gaps: no Rusher transcript; "The Computer is a Feeling" (Hwang & Rizwan) was not verified beyond search summaries.
