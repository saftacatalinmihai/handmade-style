# Web (optional)

The skill is C- and low-level-first. This file is for the times the task is a web app. Read it only then. Gross's ideas behind it (hypermedia, HATEOAS, locality of behaviour, template fragments, islands) are in `carson-gross-grug-htmx.md`.

Contents:
1. Picking the architecture and the stack
2. A server-rendered feature, standard library only (Python)
3. swap.js: the partial-update script, core and optional additions
4. An escape helper where the standard library has no HTML templating (JavaScript)
5. If the user or project uses htmx
6. Client-side immediate-mode UI, when server rendering doesn't fit

What was tested: the server runs under `python3 -I` with only the standard library and was checked with curl, including forged CSRF tokens and XSS payloads. The swap script, alone and with every subset of its additions, ran against that server in a fake DOM under Node and in headless Chromium, with and without JavaScript. The escape helper was run against XSS payloads under Node and in Chromium. This is teaching code: adapt it to the project, and don't put it next to a web stack that already exists.

## 1. Picking the architecture and the stack

**Pick by use case.** When the app is online and shaped like documents, CRUD or navigation, with no offline requirement and no high-frequency interaction, render HTML on the server and use hypermedia (Gross). Otherwise (offline apps, editors, visualizations, rich or real-time interaction) build a client-side app in immediate-mode style (section 6). An existing app keeps its architecture, its JSON layer and its build; apply only the transferable parts there (derive state instead of syncing it, keep a feature's code together, avoid N+1 fetches).

**The stack is hand-written** (skill default). Plain HTML from the server: links, forms, full-page responses. Templates come from the standard library, with escaping as the default: a template package that escapes on its own, or one helper every value goes through (section 2 in Python, section 4 in JavaScript). Routing is the standard library's router or an `if` chain on method and path, in one place. Partial updates come from a script of about 25 lines (section 3). htmx, template engines and third-party routers come in only when the user asks or the project already uses them, and then fully, not next to a hand-written copy.

**Gross's architecture, whatever the library:** exchange HTML, not JSON, with your own UI; let responses carry the actions that are currently allowed; keep behaviour on the element (the form's `action`, `method` and `data-swap` target); shape endpoints to each screen; keep a feature's markup in one file as named fragments; one deployable, not microservices.

**Non-negotiables for anything that faces users:**
- Parameterized queries only.
- Escaping by default.
- An authorization check on every endpoint that takes an id. Put it in the query (`WHERE id = ? AND owner = ?`).
- CSRF protection on every state-changing request, checked in one place after routing, so an unknown path gets 404 and a wrong method 405 before any 403. The token must be one the server issued for this session: sign the random part together with the session id (or user id) with a server secret (HMAC), verify the signature in constant time, and compare the token with the submitted copy. A plain double-submit that only checks cookie equals field lets an attacker who can set a cookie pick both. Signing without the session id proves only that the server issued the token, so an attacker can fetch a valid token of their own and plant it (cookie tossing); the session binding is what stops that. The sketch in section 2 has no sessions and signs only the random part; it notes where the session id goes.
- Session cookies and CSRF tokens are hand-written on the standard library's primitives (a random source, HMAC, constant-time compare). Password hashing uses the standard library's KDF (scrypt, PBKDF2) or a vetted library; OAuth/OIDC and TLS use vetted libraries.
- Simple formats from untrusted input (form fields, CSV, your own formats) are parsed by hand with bounds checks, and fuzzed.

**Greenfield CRUD default:** the server language the user or environment already has, its standard library for HTTP and templating, SQLite and plain SQL, one file per feature with its handlers and named templates, the swap script as a static file, one run command. When production needs a server the standard library lacks (Python's `wsgiref` is for development only), use whatever the deployment provides, for example gunicorn for a WSGI app.

## 2. A server-rendered feature, standard library only (Python)

Python, because its standard library covers the whole feature. The shape carries to any language: one escaping render function, named fragments, a routing table read top to bottom, the CSRF check in one place.

```python
# contacts.py : one feature, standard library only.
# Development: python3 contacts.py [database] [port]. Production: a WSGI server (section 1).
import hmac, html, logging, os, secrets, sqlite3, sys
from string import Template
from urllib.parse import parse_qs
from wsgiref.simple_server import make_server

log = logging.getLogger("contacts")
DATABASE_PATH = os.environ.get("CONTACTS_DATABASE", "contacts.db")
# Signs CSRF tokens. Production sets it, the same for every worker; the random fallback is for development.
SECRET = os.environ.get("CONTACTS_SECRET", "").encode() or secrets.token_bytes(32)

class Html(str):
    """Text that is already HTML. render() inserts it as is and escapes everything else."""

def render(template, **values):
    escaped = {name: value if isinstance(value, Html) else html.escape(str(value), quote=True)
               for name, value in values.items()}
    return Html(template.substitute(escaped))   # a missing value raises KeyError: no silent blanks

# The feature's markup, in one place. Each fragment is a named template that a
# handler can render alone for a partial update.
PAGE = Template("""<!doctype html>
<title>Contacts</title>
<div id="errors" role="alert"></div>
<form method="get" action="/contacts" data-swap="#contacts" data-swap-on-input>
  <input type="search" name="q" value="$query" placeholder="Search">
</form>
<table><tbody id="contacts">$rows</tbody></table>
<script src="/swap.js" defer></script>
""")

CONTACT_ROW = Template("""<tr id="contact-$id">
  <td>$name</td>
  <td>$email</td>
  <td><form method="post" action="/contacts/$id/$action" data-swap="#contact-$id" data-swap-mode="outer">
    <input type="hidden" name="csrf" value="$csrf">
    <button>$label</button>
  </form></td>
</tr>
""")

MESSAGE = Template("<p>$text</p>")

def contact_row_render(contact, csrf):
    contact_id, name, email, archived = contact
    action = "unarchive" if archived else "archive"   # the server decides which action exists
    return render(CONTACT_ROW, id=contact_id, name=name, email=email, action=action,
                  label=action.capitalize(), csrf=csrf)

def html_response(status, body):
    # Vary: the same URL returns a full page or a fragment depending on X-Fragment, and a
    # cache (the browser's included, on Back) must not hand one out for the other.
    return status, [("Content-Type", "text/html; charset=utf-8"), ("Vary", "X-Fragment")], body

# Handlers: one data-store access or two, parameterized SQL only.
def contacts_list(database, request):
    query = request["query"].get("q", "")
    literal = query.replace("\\", "\\\\").replace("%", "\\%").replace("_", "\\_")   # LIKE wildcards match only themselves
    contacts = database.execute(
        "SELECT id, name, email, archived FROM contacts WHERE owner = ? AND name LIKE ? ESCAPE '\\' ORDER BY name",
        (request["user"], "%" + literal + "%")).fetchall()
    rows = Html("".join(contact_row_render(contact, request["csrf"]) for contact in contacts))
    if request["fragment"]:                     # the swap script asked for the rows only
        return html_response("200 OK", rows)
    return html_response("200 OK", render(PAGE, query=query, rows=rows))

def contact_archived_set(database, request, contact_id, archived):
    updated = database.execute(                 # authorization is part of the WHERE clause
        "UPDATE contacts SET archived = ? WHERE id = ? AND owner = ?",
        (archived, contact_id, request["user"])).rowcount
    database.commit()
    if updated == 0:                            # missing and not-yours look the same
        return html_response("404 Not Found", render(MESSAGE, text=f"No contact {contact_id}."))
    log.info("contact.archived_set id=%d archived=%s user=%s", contact_id, archived, request["user"])
    if not request["fragment"]:                 # plain form post: redirect, then a full page
        return "303 See Other", [("Location", "/contacts")], ""
    contact = database.execute("SELECT id, name, email, archived FROM contacts WHERE id = ?",
                               (contact_id,)).fetchone()
    return html_response("200 OK", contact_row_render(contact, request["csrf"]))

# CSRF: a signed double-submit token. The server issues "random.signature" (HMAC-SHA256 under
# SECRET); a POST passes only when the cookie holds a token this server signed and the form
# field equals it. Compares are constant-time, on bytes (compare_digest rejects non-ASCII str).
# Real code signs random + session id and checks both, so a token works only in its own session.
def csrf_sign(random):
    return random + "." + hmac.new(SECRET, random.encode(), "sha256").hexdigest()

def csrf_issued(token):
    random = token.partition(".")[0]
    return random != "" and hmac.compare_digest(token.encode(), csrf_sign(random).encode())

def csrf_valid(request):
    cookie = request["cookies"].get("csrf", "")
    return csrf_issued(cookie) and hmac.compare_digest(request["form"].get("csrf", "").encode(), cookie.encode())

# Hand-written parsing of untrusted input: bounds-checked, never raises. Bad input
# becomes data (None, a flag) that route() answers with a 4xx.
def number_parse(text, maximum_digits):
    if 0 < len(text) <= maximum_digits and text.isascii() and text.isdigit():
        return int(text)
    return None

def fields_parse(text):
    try:   # the first value of each field; None past 50 fields (parse_qs raises)
        return {name: values[0] for name, values in parse_qs(text, max_num_fields=50).items()}
    except ValueError:
        return None

def request_parse(environ):
    cookies = {}
    for piece in environ.get("HTTP_COOKIE", "").split(";"):
        name, _, value = piece.strip().partition("=")
        cookies[name] = value
    length = number_parse(environ.get("CONTENT_LENGTH") or "0", 18)   # None: not a number
    body = ""
    if length is not None and length <= 65536:
        body = environ["wsgi.input"].read(length).decode("utf-8", "replace")
    query, form = fields_parse(environ.get("QUERY_STRING", "")), fields_parse(body)
    cookie = cookies.get("csrf", "")
    csrf = cookie if csrf_issued(cookie) else csrf_sign(secrets.token_urlsafe(32))
    return {
        "method":    environ["REQUEST_METHOD"],
        "parts":     [part for part in environ.get("PATH_INFO", "/").split("/") if part],
        "query":     query or {},
        "form":      form or {},
        "malformed": length is None or length > 65536 or query is None or form is None,
        "fragment":  environ.get("HTTP_X_FRAGMENT") == "1",
        "cookies":   cookies,
        "csrf":      csrf,
        "csrf_new":  csrf != cookie,   # no token this server signed: application() sets one
        "user":      "demo",           # the sketch has one user; real code takes it from the session
    }

SWAP_JS = open(os.path.join(os.path.dirname(os.path.abspath(__file__)), "swap.js"), encoding="utf-8").read()

# Routing: a table you can read top to bottom. Each path names the one method it
# allows and the handler that serves it.
def route_find(parts):
    if parts in ([], ["contacts"]):
        return "GET", contacts_list
    if parts == ["swap.js"]:
        return "GET", lambda database, request: (
            "200 OK", [("Content-Type", "text/javascript; charset=utf-8")], SWAP_JS)
    if len(parts) == 3 and parts[0] == "contacts" and parts[2] in ("archive", "unarchive"):
        contact_id = number_parse(parts[1], 18)
        if contact_id is not None:
            return "POST", lambda database, request: contact_archived_set(
                database, request, contact_id, parts[2] == "archive")
    return None, None

# Order: route first, so an unknown path is 404 and a wrong method is 405; then the
# CSRF check, once, for every POST route; then the handler.
def route(database, request):
    if request["malformed"]:
        return html_response("400 Bad Request", render(MESSAGE, text="Malformed request."))
    allowed, handler = route_find(request["parts"])
    if handler is None:
        return html_response("404 Not Found", render(MESSAGE, text="Not found."))
    if request["method"] != allowed:
        status, headers, body = html_response("405 Method Not Allowed", render(MESSAGE, text="Method not allowed."))
        return status, headers + [("Allow", allowed)], body
    if allowed == "POST" and not csrf_valid(request):   # every POST route, checked in one place
        return html_response("403 Forbidden", render(MESSAGE, text="Bad or missing CSRF token. Reload the page."))
    return handler(database, request)

def app(environ, start_response):
    """The WSGI entry point."""
    database = sqlite3.connect(DATABASE_PATH)   # one per request: no sharing across threads or workers
    try:
        request = request_parse(environ)
        status, headers, body = route(database, request)
    finally:
        database.close()
    if request["csrf_new"]:                     # add "; Secure" when served over HTTPS
        headers.append(("Set-Cookie", f"csrf={request['csrf']}; Path=/; HttpOnly; SameSite=Strict"))
    encoded = body.encode("utf-8")
    headers.append(("Content-Length", str(len(encoded))))
    start_response(status, headers)
    return [encoded]

if __name__ == "__main__":   # development only: wsgiref is single-threaded and not hardened
    logging.basicConfig(level=logging.INFO)
    DATABASE_PATH = sys.argv[1] if len(sys.argv) > 1 else DATABASE_PATH
    port = int(sys.argv[2]) if len(sys.argv) > 2 else 8000
    database = sqlite3.connect(DATABASE_PATH)   # production has a migration step instead
    database.execute("CREATE TABLE IF NOT EXISTS contacts (id INTEGER PRIMARY KEY, owner TEXT NOT NULL,"
                     " name TEXT NOT NULL, email TEXT NOT NULL, archived INTEGER NOT NULL DEFAULT 0)")
    database.close()
    with make_server("127.0.0.1", port, app) as server:
        server.serve_forever()
```

What this buys you: reading a form tells you what it does; the server decides which buttons exist, so the client never re-implements "archived contacts can't be archived again"; every value in the HTML goes through `render`, every SQL value is a parameter, every state-changing form carries a server-signed CSRF token and the archive query checks the owner; with the script missing, the forms post, the server redirects and the full page shows the new state. No build step, no client state store, no JSON API to version.

Notes:
- Every response whose body depends on `X-Fragment` carries `Vary: X-Fragment`. Without it the browser's HTTP cache can serve the rows-only fragment as the whole page on Back.
- A session is a random id in an `HttpOnly`, `Secure`, `SameSite` cookie looked up in a sessions table, or a value signed with HMAC and checked in constant time before it is trusted.
- In a language without HTML templating in its standard library, build strings and pass every value through one escape helper (section 4). A standard-library template package that escapes by context handles more contexts than a helper does.

## 3. swap.js: the partial-update script, core and optional additions

Any link or form with `data-swap="<selector>"` fetches its URL with an `X-Fragment: 1` header and puts the returned HTML into the selected element; `data-swap-mode="outer"` replaces the element itself. When the server answers with an error, its message goes into the page's `#errors` box and the target is left alone. Without the script, the same links and forms do full page loads.

The core is about 25 lines and is the whole layer for most pages. Every page that loads it needs an `#errors` box. On a page without one, or with a `data-swap` selector that matches nothing, the script throws before it cancels the click or submit: the error shows in the console and the browser does an ordinary page load. `#errors` is shared by the page and shows the outcome of the latest swap, so a success clears an earlier error. Give a form its own error element and point the script at it if a page needs errors to stay.

A control whose name matches another form property (`dataset`, `getAttribute`, `requestSubmit`) shadows that too. The script then throws or skips the swap, and the form falls back to an ordinary submit. Don't give controls those names.

```js
// swap.js core: the partial-update layer. No library, no build step.
"use strict";

async function swap(source, target, errors, url, init) {
  init.headers = { "X-Fragment": "1" };            // ask the server for the fragment only
  let ok = false, text = "Network error. Try again.";
  try { const response = await fetch(url, init); text = await response.text(); ok = response.ok; }
  catch (error) { /* network failure: ok stays false and text says so */ }
  errors.innerHTML = ok ? "" : text;               // the latest swap's outcome; errors are never swallowed
  if (!ok) return;
  if (source.dataset.swapMode === "outer") target.outerHTML = text; else target.innerHTML = text;
}

// Checks the page before preventDefault, so a misconfigured page throws (in the console)
// and the browser falls back to an ordinary page load instead of going dead.
function swapStart(event, source, url, init) {
  const target = document.querySelector(source.dataset.swap), errors = document.getElementById("errors");
  if (target === null || errors === null) throw new Error("swap: no #errors box, or nothing matches " + source.dataset.swap);
  event.preventDefault();
  swap(source, target, errors, url, init);
}

document.addEventListener("submit", (event) => {
  const form = event.target;
  if (!form.dataset.swap) return;                  // ordinary forms stay ordinary
  // Attributes, because a control named "action" or "method" shadows form.action and form.method.
  const url = new URL(form.getAttribute("action") || "", location.href);
  const post = (form.getAttribute("method") || "get").toLowerCase() === "post";
  const data = new URLSearchParams(new FormData(form));
  if (!post) url.search = data.toString();         // a GET form sends its fields in the URL
  swapStart(event, form, url, post ? { method: "POST", body: data } : { method: "GET" });
});

document.addEventListener("click", (event) => {
  const link = event.target.closest("a[data-swap]");
  if (link !== null) swapStart(event, link, link.href, { method: "GET" });
});
```

**Optional additions.** Add one when a page needs it, not before. Any subset, in any order, works with the core.

*Debounce for typing.* A form marked `data-swap-on-input` re-submits itself after a pause in typing (search as you type). With it, add stale-response protection too.

```js
// Addition: debounce. Append to swap.js.
let inputTimer = 0;
document.addEventListener("input", (event) => {
  const form = event.target.form;
  if (!form || !("swapOnInput" in form.dataset)) return;
  clearTimeout(inputTimer);
  inputTimer = setTimeout(() => form.requestSubmit(), 300);   // fires "submit", so the core handles it
});
```

*Stale-response protection.* With several requests in flight for one target, a slow older response can land after a newer one. A ticket per target keeps only the latest:

```js
// Addition: stale-response protection. In swap(), right after the `init.headers` line:
  const ticket = (target.swapTicket || 0) + 1;     // only the latest request for a target may land
  target.swapTicket = ticket;
// In swap(), right before the `errors.innerHTML` line:
  if (target.swapTicket !== ticket) return;        // a newer request replaced this one, error or not
```

*Modifier clicks.* Let Ctrl-, Cmd-, Shift- and Alt-click open a tab, a window or a download, as they do on ordinary links:

```js
// Addition: modifier clicks. In the click listener, replace `if (link !== null)` with:
  if (link !== null && event.button === 0 && !event.ctrlKey && !event.metaKey && !event.shiftKey && !event.altKey)
```

*The submit button's value.* For a form with several named submit buttons (`<button name="intent" value="archive">`). `FormData`'s second argument needs a 2023 or later browser:

```js
// Addition: submitter. In the submit listener, replace `new FormData(form)` with:
new FormData(form, event.submitter)
```

Grow the script only when a real need appears (a confirmation, a loading class), a few lines at a time. If the URL should follow a search, add `history.replaceState(null, "", url)` before the GET `swap` call.

## 4. An escape helper where the standard library has no HTML templating (JavaScript)

Build the HTML with template literals and pass every interpolated value through one helper. A tagged template applies it to every `${...}` automatically. The helper escapes `&`, `<`, `>`, `"` and `'`, which makes a value safe as element text and in a quoted attribute. It accepts strings, numbers, bigints, booleans, `Html` and arrays of those, and throws on anything else (a missing value, an array hole, an object), so nothing renders as a silent blank or as `[object Object]`.

```js
// html.js : HTML from template literals. Every ${value} goes through escapeHtml.
"use strict";
const ESCAPES = { "&": "&amp;", "<": "&lt;", ">": "&gt;", '"': "&quot;", "'": "&#39;" };

class Html {                                       // text that is already HTML: inserted as is
  constructor(text) { if (typeof text !== "string") throw new Error("Html: text must be a string"); this.text = text; }
  toString() { return this.text; }
}

function escapeHtml(value) {
  if (value instanceof Html) return value.text;
  if (Array.isArray(value)) return Array.from(value, escapeHtml).join("");  // a list of rows; holes throw
  const type = typeof value;
  if (type !== "string" && type !== "number" && type !== "boolean" && type !== "bigint") {
    throw new Error("html: cannot insert " + (value === null ? "null" : type));   // no blanks, no [object Object]
  }
  return String(value).replace(/[&<>"']/g, (character) => ESCAPES[character]);
}

function html(strings, ...values) {                // the tag: html`<td>${name}</td>`
  let text = strings[0];
  for (let i = 0; i < values.length; i += 1) text += escapeHtml(values[i]) + strings[i + 1];
  return new Html(text);
}

/* Usage. Rows come back as Html, so the page inserts them without escaping them twice:
   const contactRow = (contact) => html`<tr id="contact-${contact.id}"><td>${contact.name}</td></tr>`;
   const page = html`<table><tbody>${contacts.map(contactRow)}</tbody></table>`; */
```

What a helper does not cover: always quote attribute values; never interpolate into `<script>`, `<style>`, an unquoted attribute or an event-handler attribute; and check that a URL placed in `href` or `src` starts with `https:`, `http:` or `/`, because escaping leaves `javascript:alert(1)` intact. The same helper in C, Rust or anything else is the same five replacements over the value's text.

## 5. If the user or project uses htmx

Keep the same templates and fragments. The fragment test reads `HX-Request: true` instead of `X-Fragment: 1` (and `Vary: HX-Request`). Elements outside a form send the CSRF token in a header set once with `<body hx-headers='{"X-CSRF-Token": "..."}'>`; the server compares that header (or the form field) with the signed cookie exactly as above. Vendor and pin `htmx.min.js`, and use it instead of swap.js, not next to it.

## 6. Client-side immediate-mode UI, when server rendering doesn't fit

For offline apps, editors, visualizations and anything with high-frequency interaction. State is plain data. One `render(state)` redraws the whole UI from it on every update. Input is handled where each widget is drawn, by checking hot and active ids, as in patterns §7. The only cross-frame UI state is `hot` and `active`.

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
- Ids come from the data (`"item:" + item`), not the position, so they stay stable when the list changes. Use a real key when labels can repeat.
- This redraws on input only. For animation or live data, call `update` from `requestAnimationFrame` and pass time in as a parameter, so runs can be replayed (Victor).
- A canvas has no text input, accessibility tree, selection or find. For form-heavy screens, render DOM from state instead (one `render(state)` that rebuilds a container with `replaceChildren`); for document-like screens, render on the server (section 2).
- Keep the liveness principles: every input shows its effect at once, and state is visible (a debug panel printing `JSON.stringify(state)` is one line).
