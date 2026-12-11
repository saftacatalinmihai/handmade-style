# handmade-style

A portable agent skill for writing simple, direct, data-oriented, performance-aware code. Works with Claude Code, Codex, opencode and any harness that reads markdown.

## Quick install

```sh
# Claude Code (all projects)
git clone --depth 1 https://github.com/saftacatalinmihai/handmade-style ~/.claude/skills/handmade-style

# opencode (also reads ~/.claude/skills)
git clone --depth 1 https://github.com/saftacatalinmihai/handmade-style ~/.config/opencode/skills/handmade-style

# Codex / other harnesses that use the shared agents skills folder
git clone --depth 1 https://github.com/saftacatalinmihai/handmade-style ~/.agents/skills/handmade-style
```

Update later with `git -C <that path> pull`. Details and per-project installs are under [Installing](#installing).

## What it is

A portable agent skill for writing, reviewing and refactoring code in the tradition of:

- the Handmade community (Handmade Hero, Handmade Network)
- Future of Coding (now Feeling of Computing)
- data-oriented design (Mike Acton, Richard Fabian, Noel Llopis, Andrew Kelley)
- Casey Muratori: semantic compression, non-pessimization, API granularity, IMGUI
- Ryan Fleury: arenas, nil structs, fat structs, immediate-mode UI (and ZII, as an alternative style)
- Eskil Steenberg: dependable C, explicit naming, debug allocators, Marshal and format design
- Bret Victor: immediate connection, show the data, direct manipulation
- Carson Gross: grug brain, htmx essays, locality of behaviour, hypermedia

The skill is plain markdown with no harness-specific tool names, so it should work with any agent that can read files.

```
handmade-style/
  SKILL.md                 main instructions (frontmatter: name, description)
  references/
    patterns.md            working code: portability header, arenas, String8, explicit init, fat structs, nil structs, handles, IMGUI, SoA, htmx, client-side IMGUI...
    handmade.md
    casey-muratori.md
    ryan-fleury.md
    eskil-steenberg.md
    data-oriented-design.md
    bret-victor.md
    future-of-coding.md
    carson-gross-grug-htmx.md
```

The references are condensed from research notes. Each one gives sources and URLs and flags anything that couldn't be verified. Attributions follow the corrections found during research. For example, Handmade Hero is retired, Future of Coding was renamed, and two htmx essays are by Alexander Petros rather than Carson Gross.

## Installing

Harnesses change their paths and conventions often. The locations below are the usual ones at the time of writing, so check your harness's documentation if one doesn't work.

### Claude Code

Clone into your personal skills directory, or into a project's skills directory:

```sh
git clone --depth 1 https://github.com/saftacatalinmihai/handmade-style ~/.claude/skills/handmade-style   # personal, all projects
# or, inside a project: git clone --depth 1 https://github.com/saftacatalinmihai/handmade-style .claude/skills/handmade-style
```

Claude Code reads the `description` in the frontmatter and loads the skill when a task matches it. You can also ask for it by name.

### Codex (OpenAI Codex CLI)

Recent Codex versions support skills in a user-level skills directory (commonly `~/.codex/skills/`). If yours does:

```sh
git clone --depth 1 https://github.com/saftacatalinmihai/handmade-style ~/.codex/skills/handmade-style
```

Otherwise, reference the skill from `AGENTS.md` (see "Any other harness" below).

### opencode

opencode discovers skills in `.opencode/skills/`, `.claude/skills/` and `.agents/skills/` in the project (searched upward from the current directory), and in `~/.config/opencode/skills/`, `~/.claude/skills/` and `~/.agents/skills/` globally (per opencode.ai/docs/skills, December 2026).

```sh
git clone --depth 1 https://github.com/saftacatalinmihai/handmade-style .opencode/skills/handmade-style            # one project
# or: git clone --depth 1 https://github.com/saftacatalinmihai/handmade-style ~/.config/opencode/skills/handmade-style
```

To check that it loaded, ask the agent which skills it has.

### Any other harness (AGENTS.md or a system prompt)

Put the folder somewhere in the repository (for example `docs/skills/handmade-style/`) and add a pointer to your `AGENTS.md`, `CLAUDE.md`, `.cursorrules` or equivalent:

```markdown
## Coding style
When writing, reviewing or refactoring code, follow docs/skills/handmade-style/SKILL.md.
Read the files in docs/skills/handmade-style/references/ when you need examples or sources.
The user's explicit instructions and this project's existing conventions take precedence.
```

If the harness can't read files on demand, paste the body of `SKILL.md` into the system prompt. It is written to stand alone, and the references are optional depth.

## Notes

- The sources disagree in places. The skill owner has settled those disagreements, and the resulting defaults are listed in `SKILL.md`, Section 5: Muratori-style performance awareness with measurement, compression at the second instance, writing code yourself with a short list of justified, vendored dependencies, variants by how features combine (fat structs when features cut across kinds, the language's sum type for small closed sets), Dependable C with Steenberg's naming, explicit initialization rather than zero-fill (with a read-only nil object as the one exception), scratch arenas passed explicitly, immediate-mode UI (native, and client-side web where server-rendered hypermedia doesn't fit), and data-oriented code organization. They are the owner's choices, not claims that every source agrees.
- `references/patterns.md` is written in those defaults (its C is Dependable C and is compile-tested). The per-source reference files describe each source in its own style, so Fleury's snippets, for example, use ZII, C99 and his own names. Each file notes where a skill default differs.
- The skill puts the user's instructions and the existing codebase's conventions above its own preferences. It is meant to make agents write simpler, more direct code, not to rewrite projects into C-style code.
- The Handmade Network's Essentials Jam (2026) bans AI-generated code. This skill doesn't claim the community endorses AI coding. It uses their principles to push agents toward small, readable code that a person can fully understand and own.
