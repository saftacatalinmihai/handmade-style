# Bret Victor

Designer and researcher (worrydream.com). Current work: Dynamicland, a nonprofit building "a computer that is a place" on its own system, Realtalk.

## Thesis

"Creators need an immediate connection to what they create." (Inventing on Principle, 2012) For a coding agent: build the feedback loop first, show the data and comparisons, remove state or show it, render as a pure function of state, start concrete and move up and down the ladder of abstraction, and treat interaction as the last resort after inference and good graphic design.

Caveat: Victor writes about tools and media for people, not code style. He says almost nothing about naming, modules, error handling or performance. Pure rendering, tweakables, named arguments and declarative layout as everyday coding rules are extrapolations from his design principles, marked below.

## Principles

*Skill default differs (code style):* the C and JavaScript snippets here are illustrations written for this file, not Victor's code. In real C the skill's defaults apply: Dependable C, Steenberg's naming (`debug_grid_draw` rather than `debug_draw_grid`) and explicit initialization. Patterns §3 also suggests building text from string lists rather than with a formatter, since C89 has no `vsnprintf`; that is a suggestion, not a SKILL.md rule.

### Build the feedback loop first
Before features, make any change visible within about a second: hot reload, live preview, watch mode, a fixture demo page. Working blind means you "have to imagine ... in your head, and you essentially have to play computer." (Coding translation is an extrapolation.) Hot reload alone is not the principle: he criticizes live-coding environments that don't visualize data and flow.
- Do: `npm run dev` with hot module reload; `make watch` that rebuilds and reloads the game library while it runs; a `demo.html` rendering the component with fixture data.
- Don't: checking a UI change by deploying, logging in and clicking through five screens.

### Show the data
"The entire purpose of code is to manipulate data, and we never see the data." Add inspectors, debug overlays, `--dump` flags; draw intermediate structures as tables, heatmaps, small charts. ("Show the data" and "show comparisons" are Tufte's rules, which Victor cites.)
```c
#ifdef DEBUG_VIEW
debug_draw_grid(&nav_grid);       /* costs as a heatmap every frame */
debug_text("open=%d closed=%d", open.count, closed.count);
#endif
```

### Show comparisons
"Data needs context. It is rarely enough to see a single data point in isolation." Before and after, expected and actual, every iteration, many parameter values as small multiples.
- Do: a test reporter printing expected and actual tables side by side with differences highlighted; a page rendering a widget at 12 parameter values in a grid.

### Eliminate or show all state
"All state must be eliminated or shown." Learnable Programming criticizes Processing's `fill`, which "modifies hidden state". No implicit global "current" state; pass it explicitly or keep one inspectable state object.
- Do: `draw_rect(ctx, rect, color)`.
- Don't: `setFill(red); ... drawRect(r);`.

### Render as a pure function of state
"A graphic is stateless; its appearance is only a function of the input data." (Magic Ink) Recompute the view each update (immediate mode or declarative render). Don't hand-sync widget trees. (Coding translation is an extrapolation.)

### Make flow visible and tangible
Make flow "tangible, by enabling the programmer to explore forward and backward at her own pace" and "visible, by visualizing the pattern of execution." "You need to be able to see across time, otherwise you're designing blind."
```js
const trace = [];
function step(s) { trace.push(structuredClone(s)); /* ... */ }
// later: a slider over trace[i] renders state i
```

### Time is a parameter
"We must not be slaves to real time." Simulation and animation take time explicitly (`update(state, input, dt)` or `stateAt(t)`) and are deterministic, so runs can be paused, rewound, replayed, or drawn over all t. Record inputs for replay.
- Don't: logic reading `Date.now()` deep inside.

### Expose parameters as live controls
Tunable constants are named, in one place, and adjustable while running: tweak panel, sliders, hot-reloaded config, scrubbable numbers. From the live-code demo: "I just point my mouse to it, hold down the control key, and I can dial it up and down." (Extrapolation.)
- Do: `const P = tweakable({gravity: 9.8, jump: 4.2});` drawn as sliders in a dev overlay.

### Up and down the ladder of abstraction
(1) Get one concrete case working and visible. (2) Abstract over time. (3) Abstract over a parameter. (4) Abstract over the algorithm. Then step back down to a concrete case to explain any pattern. Insight comes "not at any one level of abstraction, but in the transitions between them." "The purpose of abstraction is to bring out high-level patterns."
- Do: a parameter sweep drawn as a grid, where clicking a cell opens that run.

### Create by reacting
"Working in the head doesn't scale." Get crude visible output immediately and refine by reacting. "dump the parts bucket onto the floor": keep the available parts (API, assets, sample data) visible near where they're used.
- Do: scaffold the screen with hard-coded sample data first.

### Create by abstracting
"Start concrete, start grounded." "start constant, then vary"; "start with one, then make many." Write the hard-coded version; pull out a variable when something must vary, a function or loop when there's more than one.
- Do: one card with literal values, then `card(data)`, then `cards.map(card)`.

### Meaning readable at the point of use
"A learner must be able to look at a line of code and know what it means." He criticizes guessing "the third argument of the 'ellipse' function". (Coding translation is an extrapolation.)
- Do: `ellipse({x: 50, y: 50, width: 80, height: 40})`.
- Don't: `render(true, false, true)`.

### Information software is graphic design
"the design of information software should be approached initially and primarily as a graphic design project." For dashboards, reports and lookup tools, design the static picture that answers the question at a glance, comparisons built in, before adding interaction.
- Do: a train-times view showing the next several departures on a time bar.
- Don't: a form, a submit button, then a paginated table of identical rows.

### Interaction is the last resort; infer context
"For information software, all interaction is essentially navigation around a data space." Interaction "should be the last resort." Infer from the environment (time, location, current document, URL) and history (last value used) before asking. ("The user should not have to tell the software what it already knows" is a common paraphrase, not a quote.)
- Do: open the report on the most recent period and the last-viewed project.

### Direct manipulation, relative navigation, tight feedback
Let users manipulate the representation itself and adjust from a reasonable guess. "Each interaction can and should result in a discernible change to a context-sensitive information graphic."
- Do: `<input type="range" oninput="render()">` re-rendering the chart live.
- Don't: change a setting, press Apply, wait for a spinner, reload.

### No modes
Victor holds up Larry Tesler's principle: "No person should be trapped in a mode." If a mode is unavoidable, show it and make it easy to leave. Prefer inline editing and non-blocking panels.

### Reactive, explorable documents
"The reactive document integrates spreadsheet-like models into authored text." Readers adjust assumptions and conclusions recompute; "The author must guide the reader, and provide a structure for the learning experience."
```html
When you eat <span data-var="cookies" class="TKAdjustableNumber"></span> cookies,
you consume <span data-var="calories"></span> calories.
<script>
new Tangle(document, {
  initialize() { this.cookies = 3; },
  update()     { this.calories = this.cookies * 50; }
});
</script>
```

### Multiple linked representations
Symbol, picture and control at once, linked, so editing or hovering one updates the others (Media for Thinking the Unthinkable). Kill Math: "a person should not have to imagine the interpretation of abstract symbols." (Extrapolation for code.)

### Goals and constraints over procedures, where it fits
The Future of Programming lists "procedures → goals and constraints" as a lost idea. Where the domain allows: CSS grid, SQL, constraint layout. (Application is an extrapolation; it is in tension with Handmade's preference for explicit procedural code.)
```css
display: grid; grid-template-columns: repeat(auto-fill, minmax(12rem, 1fr));
```

### Build the tool that shows you
"Why doesn't the computer just do it… and show us?" When a problem is opaque, build a small visualizer or inspector instead of reasoning blind. Quoting Hamming: "The most dangerous thought you can have as a creative person is to think you know what you're doing."
- Do: a 50-line HTML page that loads the JSON log and draws the event timeline.

### Make ideas visible early
"Ideas start out tiny, weak and fragile. In order to develop and mature, ideas need an environment where the creator can nurture them." Prototype in a form that can be seen and touched.

## Quotes

- "Programming is a way of thinking, not a rote skill." (Learnable Programming)
- "Modularity is the human mind's lever against complexity." (Learnable Programming)
- "The future will not be interactive." (Magic Ink)
- "The purpose of computing is insight, not numbers." (Ladder of Abstraction, quoting Hamming)
- "Programming languages are written languages — they were designed for writing." (Media for Thinking the Unthinkable)
- "Mathematics, as currently practiced, is a command line." (Kill Math)
- "Pictures Under Glass is an interaction paradigm of permanent numbness." (A Brief Rant on the Future of Interaction Design)

## Tensions

- Encapsulation hides state; Victor wants it eliminated or shown. Middle path: encapsulated APIs whose state can be serialized and inspected.
- Enterprise and SPA UIs treat interaction (filters, modals, Apply buttons) as the product; Magic Ink treats it as a cost.
- Pass/fail assertion culture hides the data; snapshot tests and expected-versus-actual output bridge the gap.
- Spec-first processes conflict with "create by reacting".
- Handmade agrees on immediate feedback, debug visualization, immediate-mode UI and concrete-first code, but distrusts opaque declarative solvers, and treats performance (which Victor rarely discusses) as essential: slow tools break the immediate connection.
- htmx: Victor's direct manipulation needs per-input client-side feedback, exactly where server round trips are weakest. Gross concedes islands of scripting there.

## Sources

- Learnable Programming: https://worrydream.com/LearnableProgramming/
- Magic Ink: https://worrydream.com/MagicInk/
- Up and Down the Ladder of Abstraction: https://worrydream.com/LadderOfAbstraction/
- Explorable Explanations: https://worrydream.com/ExplorableExplanations/ ; Tangle: https://worrydream.com/Tangle/
- Inventing on Principle: https://vimeo.com/906418692 ; transcript https://jamesclear.com/great-speeches/inventing-on-principle-by-bret-victor
- The Future of Programming: https://worrydream.com/dbx/
- Media for Thinking the Unthinkable: https://worrydream.com/MediaForThinkingTheUnthinkable/
- Kill Math: https://worrydream.com/KillMath/
- A Brief Rant on the Future of Interaction Design: https://worrydream.com/ABriefRantOnTheFutureOfInteractionDesign/
- Dynamicland: https://dynamicland.org/

Gaps: Stop Drawing Dead Fish and Drawing Dynamic Visualizations are video only and were not verified. Dynamicland's physical-paper details are from memory, not the fetched homepage.
