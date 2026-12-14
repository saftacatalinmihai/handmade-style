# Carson Gross: grug brain, htmx essays, hypermedia

Creator of intercooler.js, htmx and _hyperscript; co-author of *Hypermedia Systems* (hypermedia.systems). Two voices: **The Grug Brained Developer** (grugbrain.dev), a humorous caveman essay on general programming, and the **htmx essays** (htmx.org/essays), which apply the same ideas to the web.

## Thesis

"apex predator of grug is complexity." Say no or ship the 80/20 version. Write concrete code with behaviour kept where you can see it. Factor only once cut points emerge. Test through stable interfaces. Avoid dependencies and layers. On the web, prefer hypermedia over JSON plus a SPA. With AI agents, be the subtractive engineer who keeps changes small and understandable.

## Attribution notes

- "Why htmx Does Not Have a Build Step" and "Is htmx Just Another JavaScript Framework?" are by **Alexander Petros**, not Gross.
- "Prefer If Statements To Polymorphism..." (2024-12-07) is **satire**. Don't cite its list as literal rules; the sincere versions are in grug and Codin' Dirty.
- The HATEOAS essay has no byline (reworked from Wikipedia). Attribute it to the htmx essays.
- Locality of Behaviour is one essay (2020).
- The split data/app API idea originates with Max Chernyak; Gross coined "Data/App API Impedance Mismatch".
- Markdown in /src is self-described as an untested idea.

*Skill default differs (code style):* the JavaScript snippets here are short illustrations in grug's spirit and keep their abbreviated names (`bizFee`, `reqId`). The skill's own examples use whole words (`businessFee`, `requestId`) and, in C, Steenberg's naming (see `../SKILL.md`, Section 3 "APIs and naming").

## General programming (grug, Codin' Dirty, Complexity Budget)

### Complexity budget
Every abstraction, dependency, layer and concept spends from a finite budget. Spend it where the product adds value. "complexity very, very bad." Complexity grows "at least geometrically and often exponentially" with size. "Too many components and your complexity explodes. Too few… same."
- Don't: add a plugin system, DI container or event bus "for flexibility" with one current use.

### Say no; ship the 80/20
"best weapon against complexity spirit demon is magic word: 'no'". When you must say yes, deliver "80 want with 20 code".
- Don't: build a generic rules engine because one customer asked for two configurable thresholds.

### Wait for cut points
Early on, the shape is unknown. Prototype concretely; factor when a "good cut point" appears: "good cut point has narrow interface with rest of system", trapping complexity "in crystal".
- Don't: start with `AbstractRepository<T>`, `IService` and `Factory` before any feature works.

### Big crux functions, few concepts
"important things should be big, whereas unimportant things should be little." Crux functions can run to hundreds of lines when the steps are linear; htmx's `issueAjaxRequest()` is nearly 400 lines. His personal heuristics: crux functions up to roughly 200-300 lines, support functions 10-20, utilities 5-10. Minimize classes, interfaces and concepts.

### Concrete conditionals over patterns
Prefer if/switch and inlined single-use code to polymorphism, factories, visitors and strategies until there's real pressure. Grug calls the visitor pattern a "trap!".
```js
// do
if (account.type === "business") fee = bizFee(amount); else fee = amount * 0.01;
// don't, for two cases with one call site
class FeeStrategyFactory { create(type) { return new (registry[type])(); } }
```

### Locality of Behaviour
"The behaviour of a unit of code should be as obvious as possible by looking only at that unit of code." "grug much prefer put code on the thing that do the thing." DRY and Separation of Concerns are legitimate but are traded away judiciously. Splitting HTML/CSS/JS by file type is "spooky action at a distance".
```html
<!-- do -->
<button hx-get="/clicked" hx-target="#out">Click Me</button>
<!-- don't: <button id="d1"> plus $("#d1").on("click", ...) in app.js -->
```
In general code: keep a feature's config, validation and handler next to each other, not in `config/`, `validators/` and `handlers/` directories.

*Skill default differs:* the skill organizes code by data and transform first (DOD) and applies locality of behaviour inside each transform or feature, not as the primary axis (see `../SKILL.md`, Section 5). For the web, hypermedia is the default when the use case fits: online, shaped like documents, CRUD or navigation, no offline need, no high-frequency interaction. Behaviour stays on the element there too, through a `data-swap` attribute read by a small hand-written script rather than `hx-*` attributes (see the web note below).

### Tolerate simple repetition
"over time past ten years program grug not as concerned repeat code." Duplicate simple, obvious code rather than build a premature shared abstraction.

*Skill default differs:* the skill compresses at the second instance when the shared part is clearly the same operation, and tolerates copies that may diverge or read better where they are (see `../SKILL.md`, Section 5).

### Chesterton's fence, small refactors
Understand why code exists before removing it. Assume the existing budget "was well (or at least reasonably) managed". "grug try to keep refactors relatively small", with the system working throughout. No big-bang rewrites of working code.

### Integration tests, few mocks
"integration test sweet spot according to grug." Unit tests "break as implementation change". Write most tests "after prototype phase, when code has begun firm up". Mock "only when absolute necessary to (rare/never)". Keep a small curated end-to-end suite. "Prefer integration tests to unit tests." (Codin' Dirty)
- Do: `POST /orders` against a real test DB, assert on the response and the stored row.

### Regression test first for bugs
"grug always try first reproduce bug with regression test _then_ fix bug". The one place grug favours test-first.

### Log branches, controllable levels
"log all major logical branches within code (if/for)". Dynamic, per-user log levels if possible. A request ID across services.
```js
if (!user.verified) { log.info("checkout.blocked.unverified", {reqId, userId: user.id}); return deny(); }
```

### Name intermediate expressions
```js
const isInactive       = contact && !contact.isActive();
const isFamilyOrFriend = contact && (contact.inGroup(FAMILY) || contact.inGroup(FRIENDS));
if (isInactive && isFamilyOrFriend) { ... }
```
"easier debug! see result of each expression more clearly and good name!"

### Minimize and vendor dependencies
Copy dependency source into the repo so every line is visible and debuggable. "You get more of what you make easy, and if you make dependencies easy, you get more of them." Design your own code to be vendorable: few or no dependencies, ideally one file.

*Skill default differs:* grug minimizes dependencies but happily reaches for mainstream, boring libraries. The skill writes code itself by default and takes a new library only for crypto, password hashing, authentication protocols (OAuth/OIDC), TLS, complex security-sensitive formats, media codecs, compression, font rasterization and database drivers, when the user asks, or when the project already uses it. It agrees on vendoring what it does take (see `../SKILL.md`, Section 5).

### No build step where feasible (Petros)
"Your browser loads a single file, which in every environment is the exact same file you wrote." A single-file constraint "enforces a degree of intention". Trade-off: no TypeScript or transpiled syntax.

### No network call in factoring
"grug wonder why big brain take hardest problem, factoring system correctly, and introduce network call too". Jokingly prefers "macroservices". Simple concurrency: stateless request handlers, job queues.

### Profile before optimizing
A "concrete, real world perf profile showing specific perf issue" first. Network latency usually dominates CPU work. (Tension with Muratori's non-pessimization.)

*Skill default differs:* Muratori's approach (performance-aware design up front, measure, machine-specific tuning only where measured). Grug's caution survives as "don't add complexity for speed you haven't shown you need" (see `../SKILL.md`, Section 5).

### Types for tooling; generics and closures sparingly
The big win is "hit dot see what grug can do". "closures like salt, type systems and generics: small amount go long way". Generics mostly for containers.

### Legibility; no fear of looking dumb
Prefer artifacts people can read and learn from (#ViewSource). "FOLD [fear of looking dumb] major source of complexity demon power." "nobody imposter if everybody imposter".

## Web (htmx essays)

*Skill default differs (library):* the skill keeps the architecture below (hypermedia, HATEOAS, HTML over the wire, locality of behaviour, template fragments, islands) but not the library. A new server-rendered app uses the standard library's templating with escaping by default (or string building plus one escape helper where the standard library has no templating), the standard library's router or hand-written routing, and a small hand-written fetch-and-swap script for partial updates; htmx, template engines and third-party router libraries come in only when the user asks or the project already uses them (see `../SKILL.md`, Section 3 "Web", and `web.md`, which has the hand-written version and a short htmx note). The htmx snippets here show Gross's own approach.

### Hypermedia first
Hypermedia-driven application constraints: declarative HTML-embedded syntax instead of imperative scripting, and server exchanges in HTML, not JSON. With HATEOAS the response carries the available actions: an overdrawn account simply has no withdraw link. "JSON is not a natural hypermedia."
```html
<div id="acct">Balance: -$50 <a href="/accounts/12/deposits">Deposit</a></div>
<!-- not: {"balance": -50, "status": "overdrawn"} + client logic deciding which buttons to show -->
```

### Specialized app endpoints; separate data API
Hypermedia endpoints serve your UI, so shape them per screen and refactor freely without versioning. Aim for under 100ms and three or fewer data-store accesses per request, using joins directly. If mobile or third parties need a general JSON API, build it separately.

### Template fragments
Keep a feature's markup in one template and render named fragments of it for partial updates. "By keeping all the HTML in a single file, it is also easier to reason about how a feature works." See `web.md`, section 2, where the fragments are named standard-library templates in one file.

### Hypermedia-friendly scripting
No JSON exchanges from scripts. Client-only state is fine if the server doesn't care. Communicate via events. Isolate rich widgets as islands. Avoid "complicated state stored in JavaScript (rather than in the DOM)": a rich text editor writes into a hidden input.
```html
<form class="sortable" hx-post="/items" hx-trigger="end"> ... </form>  <!-- Sortable.js fires 'end' -->
```

### Good-enough UX, pragmatic fit
"Do not let the perfect be the enemy of the good." Avoid modals; prefer inline editing. Hypermedia fits text- and image-heavy, CRUD and nested UIs. It fits badly with spreadsheet-like interdependencies, offline use, and very frequent updates: "Putting a hypermedia network request in-between a mouse move and a UI update will not work well." Don't be dogmatic.

### Architectural sympathy
Build with the grain of the platform and the existing codebase. htmx "attempts to fold in to the existing conceptual architecture of The Web". For agents: use the mechanisms the codebase already has before inventing new ones.

## Working with AI (2026 essays)

### Code is cheap, understanding is expensive
"the LLM can produce code far faster than you, or anyone else, can understand it." LLMs "are incapable of fear of complexity, and are prolific coders." Large generated changes are fine for mechanical refactors and "extremely dangerous when new semantics are being introduced". Be "more sculptor and less builder", "subtractive, constraining", and take pride in deleted code.

From Working With AI: don't accept the first proposed fix; reject hacks; check whether the codebase already has a mechanism (the agent in his example missed one); keep fixes narrow; don't add new persistent state (for example parser state) that compounds debt; review every change; use agents to write small focused regression tests.
- Do: a minimal diff reusing the existing mechanism, plus a focused test reproducing the bug.
- Don't: a 1,500-line PR adding an abstraction layer to fix one command.

### Intent next to code
Human-curated markdown specs in `/src/md` with a README index for agents. "Markdown is now source code, not documentation." Avoids "specification at a distance" in wikis and tickets. Untested idea, by his own description.

## Tensions

- Clean Code: Codin' Dirty rejects "functions should be small", "classes should be small" and TDD's first law by name.
- DRY and Separation of Concerns: deliberately traded for locality.
- Test pyramid, TDD, mocking: inverted.
- Microservices, SPA, JSON API, GraphQL: rejected for most apps.
- npm culture and TypeScript: vendoring and no build step give up static types.
- Casey Muratori: agrees on late factoring and long functions; conflicts on non-pessimization versus profile-first.
- Data-oriented design: Active Record god objects and CRUD focus are foreign to it; LoB conflicts with ECS.
- Handmade: agrees on vendoring and single files; grug's Chesterton's fence pulls against "reinvent the wheel".
- Bret Victor: direct manipulation needs per-input feedback; islands of interactivity bridge the gap.

## Sources

- The Grug Brained Developer: https://grugbrain.dev/
- Codin' Dirty: https://htmx.org/essays/codin-dirty/
- Locality of Behaviour: https://htmx.org/essays/locality-of-behaviour/
- Complexity Budget: https://htmx.org/essays/complexity-budget/
- Vendoring: https://htmx.org/essays/vendoring/
- Hypermedia-Friendly Scripting: https://htmx.org/essays/hypermedia-friendly-scripting/
- When Should You Use Hypermedia?: https://htmx.org/essays/when-to-use-hypermedia/
- Template Fragments: https://htmx.org/essays/template-fragments/
- 10 Tips For Building SSR/HDA applications: https://htmx.org/essays/10-tips-for-ssr-hda-apps/
- Hypermedia-Driven Applications: https://htmx.org/essays/hypermedia-driven-applications/
- Splitting Your Data & Application APIs: https://htmx.org/essays/splitting-your-apis/
- Architectural Sympathy: https://htmx.org/essays/architectural-sympathy/
- The #ViewSource Affordance: https://htmx.org/essays/right-click-view-source/
- HATEOAS: https://htmx.org/essays/hateoas/
- Why htmx Does Not Have a Build Step (Petros): https://htmx.org/essays/no-build-step/
- Code is Cheap(er): https://htmx.org/essays/code-is-cheap/
- Working With AI: https://htmx.org/essays/working-with-ai/
- Markdown in /src: https://htmx.org/essays/markdown-in-src/
- Essay index: https://htmx.org/essays/

Not read in full: SPA Alternative, Hypermedia APIs vs. Data APIs, MVC, the content-negotiation essay, "You Can't...", "Next.js to htmx" (author not verified).
