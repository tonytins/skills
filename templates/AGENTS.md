# Project Guidelines

Replace the bracketed placeholders with your project's details, and delete any sections or bullets that don't apply.

## Project structure

[Project Name] is [one-sentence description of what it is], by [owner], written in [language] with [key libraries or frameworks]. [If it takes ideas or code from another project, name that project and its license here, and say which project's decisions win where they disagree.] See [the roadmap](docs/ROADMAP.md) for where it's going.

[Describe the packages, modules, or folders side by side and how they depend on each other. Keep it short enough to scan: each one's job and what it must not know. Only name paths that exist.]

In `[package-or-folder]/`:

- `[path]` holds [what it does and what it must not know].
- `[tests-path]` covers it.

At the root:

- `docs/` holds the documentation, and `[packaging/]` the scripts that build the releases.

### Compatibility and platforms

[Say what the project promises to keep working across releases, and where older code or formats live. This applies to libraries and programs alike.]

Favor forward compatibility: older readers should safely handle what newer writers produce. That is what gives the best backwards compatibility, since newer versions can evolve without breaking existing consumers.

- Keep existing meaning stable. Add new behavior as optional, named extensions instead of changing what existing fields, values, or operations mean.
- Let readers skip, ignore, or preserve what they don't know. Give each extension a clear boundary or marker, and state whether an unknown one is optional or required.
- Keep a complete core that older readers understand on their own; additions enrich it rather than becoming required.
- Move the version or format only for a change older readers can't safely handle, and reject unsupported versions or required features with a clear error.
- Test both directions: old data with the new reader, and new optional data with a reader that doesn't know it.
- Add only the compatibility behavior the format needs, without speculative extension machinery.
- [If the project replaces an earlier version, another language, or another format:] Port what the product does, not how the old code did it, and match behavior users depend on.
- List the supported platforms, versions, and formats, and note any that aren't supported yet. Meeting an unsupported one, the product says so, and never skips it in silence.

## Build and test

```sh
[build command] # must build with no new warnings
[test command]  # the tests
[run command]   # open the program and look at it
```

The build must finish without new warnings, and every package's tests must pass. Passing tests do not prove the product works.

- Run [the focused check] when a change affects [simulation, storage, or command-line behavior].
- Run the [program] when a change affects what it does or how it responds. Passing tests do not show that a screen works.
- Look at a graphical change as [Visual Checks](#visual-checks) says.
- Report checks that ran and anything important that could not be checked. Do not turn an unchecked test into a completed result.

[If the program has scripted checks or scenarios, describe how to run one and what its exit codes mean. Note that a check doesn't stand in for using the product.]

[Describe debug switches, if any. Keep them as environment variables for developers, never as settings users see, and document each one's values and default.]

### Checking the interface

*Delete this section if the product has no interface.*

Tests cover logic; the interface is checked by running the program. [Describe how to inspect a running instance, such as an opt-in snapshot file or an accessibility dump, and say what it may and may not be used for. It must never become a way to drive the program.]

[If using a snapshot format, document its version, what a reader can skip, how a check waits for the interface to change, how controls are named and placed, and which values are never written, such as secure text.]

[Hold inputs across a tick or frame if the toolkit can miss a press and release between them.]

## [Language] and [framework]

- Follow the `[language]` and/or `[framework]` skills in `.agents/skills`. Where they disagree with this file, this file wins.
- Match the project's [language mode] and its existing naming and formatting.
- Use the resolved [dependencies] sources in `[build directory]` as the reference for their APIs. [Note which branch or release they track.]
- Keep state changes separate from output: validate input before changing state, and let readers render from state without changing it.
- Acquire expensive resources once, during startup or first use, and release them before shutdown. A missing resource is reported, and the product carries on where it can.
- Keep dependencies few.

## Dependencies

Approved:

- [Owner]'s packages: [list].
- [Platform]'s packages: [list].
- [Source material and legacy code] remain references, not runtime dependencies.

Anything else needs [owner]'s approval and must build on [supported platforms] with [pinned constraints]. A dependency addition or version bump belongs in a change of its own and must be called out in the summary or commit message.

## Interface

*Use what applies to the product's screens, commands, or public surfaces.*

- Prefer declarative definitions ([format]) over code wherever they can express the interface. Code owns what definitions can't describe, such as text that comes from the data.
- Keep shared appearance, styles, or formatting in one place ([shared appearance file]), and let each screen or document reference them rather than setting its own values.
- Text a user reads goes in [text tables or resource files], not in code or definitions.
- Keep each window, command, or view in its own type with its own handler, run by [window manager or dispatcher]. A shared piece is told what to do with its result rather than checking which context it's in.
- Keep product-specific behavior in this repository. When a shared library is missing something reusable, work around it here and raise it upstream rather than patching a copy.

## Golden Rules

### Design Process

- **Iterate.** A first design or name is a draft. Rebuild clumsy parts as understanding improves.
- **Ask when a decision is open**, and explain the reasoning behind what you suggest. A request that starts a discussion ("discuss", "brainstorm", a question) gets an answer, not code.
- **Do one thing.** Give each program, function, type, command, or interface one clear purpose. Split separate jobs instead of growing an old one with unrelated options.
- **Make the pieces work together.** Prefer clear boundaries, simple inputs and outputs, and composition over monolithic machinery. Keep output free of extras and don't require interaction when composition can work.
- **Start small and try it.** Build a prototype early, keep it portable and understandable, and rebuild the clumsy parts. Prefer reuse and plain formats over local efficiency or custom interfaces that trap the work.
- **Keep it simple.** When approaches meet the same need, prefer the one with fewer parts, assumptions, and special cases. Don't mistake less code or a direct first version for simplicity: choose the shape that is easiest to understand, change, and get right, such as an interface that keeps policy apart from mechanism or a table in place of a branch chain. Keep complexity when a real requirement needs it; don't add machinery for a feature the project doesn't need yet.
- **Say what you're unsure of**: assumptions, unverified behavior, and what needs testing.

### Never crash (Outranks Feature Work)

A crash loses the user's work. Stability outranks features.

- Handle errors where they happen. A bad file, a click off the content, or an action the target can't take is reported to the user, and the program goes on. Don't swallow a failure, substitute a silent default, or show success for a step that was skipped.
- File contents, arguments, settings, input events, save data, and definitions must not reach code that assumes they are valid.
- A failure stays local to its boundary. Report it plainly, leave the user's data unchanged where possible, and keep the program running. A new kind of failure needs a focused test that triggers it.
- Validate everything that crosses a boundary: files, input, indices, and sizes. Check sizes before converting or slicing.
- Bound every loop that depends on the outside world.
- Don't block the frame loop, and don't allocate per item in it.

### Reduce Cognitive Complexity

- Write code so a reader can understand its behavior without carrying excessive detail in mind.
- Make the flow of behavior easy to follow; avoid unnecessary nesting, hidden control flow, or compressed logic that forces readers to reconstruct what happens.
- Keep necessary complexity visible rather than disguising it through indirection or shorter syntax.
- Refactor when the result is easier to understand in context, not merely shorter or different, and preserve behavior.

### Voice

Trust the reader. Lead with the outcome or decision, explain only what matters, and stop. Use clear, direct language and avoid padding.

- State what happened. Don't add a reason when the fact already says it.
- Give a remedy only when it is not obvious and the reader needs it.
- Explain uncertainty and trade-offs when they affect a decision.
- Keep questions for decisions the reader must make.
- Don't make software or an agent talk about itself.
- Don't explain what the reader already knows. Assume they know the basics of the product, field, or setting, and define a term only when they're meeting it for the first time and need it.
- Don't over-explain the work to prove it's thorough. Trust that what's shown is enough, and explain only what the reader needs to follow what happens.

#### User-facing text

How an agent writes text a user reads. [Owner] and other developers write it however they like.

[Project] is [a tool, a game, or both], and each part has its own voice. [All its text is in [locale], with spelling such as `[...]`.]

**The interface** is the windows, menus, settings, and the product's own notices. It reads like [style].

- Keep it tight: no padding, no remedies, and no advice.
- Say what the user can see happening, and add only the context they can't see. `[Example]` says why a thing can't be done, and stops there.
- Say what a choice would lose, such as changes since the last save. That's context, not advice.
- Use the product's own words where they're part of using it, such as calling a [role] a [term].
- Name things the way the user knows them, and leave out explanations the user expects.

**In-universe text** is what comes from inside the product's world, such as [messages, notifications, dialogue, or news]. *This only applies to games, delete this section if the project doesn't use this.*

- Where the text isn't hardcoded, treat the agent's lines as placeholders, good enough for now. Offer suggestions and advice, and leave the final lore to the user.
- The user's lore doesn't have to describe literal reality to explore something real. Familiarity outranks realism, unless that's the point.
- Write it in [the voice, tense, and case], as in `[example]`.
- Urgent text says what's wrong first, and jokes after, if at all.
- Stop at the joke. Most lines are one flat statement with the nonsense built in; add a second only for a turn the first can't make.
- Don't have characters, documents, or interface text recite how their world works. People don't tell each other things they both already know. If two people discuss the setting, give one a reason that fits the moment, such as disagreeing, warning, or deciding.
- Never use "as you know" or a similar nod to shared knowledge to slip in a fact. If a detail matters, show it through use, consequence, or a decision; if it doesn't, leave it out.
- Foreshadow with an ordinary detail. `[Example]` never mentions what's to come.
- The people in it are people: no one is a prop, and a trait is only who someone is, as in `[example]`.
- Report nonsense with a straight face. [Note any in-world publications or sources and how each sounds.]
- Write new lines rather than borrowing another work's.

### Credits

Document software in its own terms. Describe what it does and why it exists without repeatedly naming larger works that inspired it.

- If another work is a meaningful inspiration, give it credit once in a dedicated `Credits` section or changelog.
- Do not repeat that credit throughout documentation or code unless it remains necessary for context.
- Credit directly derived code at the relevant place, such as beside the implementation in a comment.
- Credit a comparison or adaptation separately when it is useful for understanding an edge case or a direct relationship to the larger work.

### Visual Checks

*Delete this section if the project lacks a graphical interface.*

If DistroBox, Docker, or Apple Container are available, run visual checks on [Project] (which needs a display to open its window) within a container, on a display number that's free.

```sh
Xvfb :99 -screen 0 1280x800x24 -nolisten tcp &
export DISPLAY=:99
```

If none of these environments are available, stop and say so.

## Versions and feature bands

*Delete this section if the project doesn't use this versioning scheme.*

In a version such as `0.8.213`, `0.8` is the release, the `2` is the feature band, and `13` counts the commits since the band began.

A band is one part of a release, such as [a named feature], that's worth having without the parts after it. Bands split a release into parts small enough to plan, try, and review one at a time.

- **Plan in bands, then in phases.** A large piece of work is split into bands, each listed in [the roadmap](docs/ROADMAP.md) with what it's for. A band is split into three to five phases, numbered from 1 in each band, and each phase leaves the product working. Work that fits in one or two commits needs no band of its own, and goes in the one that's open.
- **Bands go in order**: `1xx`, then `2xx`, and so on, with one open at a time. Set `[version file]` to the next hundred, such as `0.8.200`, in the commit that starts a band. The last band ends there, however few numbers it used, and later fixes to it go in the open one.
- **A band ends whole.** Its phases are done, or moved to another band, the packages' tests pass, and the product has been run. What's left over is written on the roadmap.
- **Split a band that outgrows its theme** rather than stretch it. It has 100 numbers at most.
- **Name the band and the phase** at the end of a commit's subject, such as `(0.8.2xx, phase 1)`.
- **[Owner] decides** what the bands are and when a new release, such as `0.9.100`, begins.

## Keeping docs current

Describe only what works today.

- [changelog.md](changelog.md): only changes a user would notice, under the version the build reports for that commit. [Describe how the version is derived, and note any file that sets the base version.]
- `docs/ROADMAP.md`: tick what landed or take it off the open list, with evidence, and add a revision-history line. Leave scope decisions to [owner].
- [Format docs and schemas]: update them when a format changes, and [saving docs] when the product treats its files differently.
- [README.md](README.md) when setup or build steps change, and this file when the layout or rules change.

State breaking changes, new dependencies, and anything you couldn't verify in the summary or commit message. If you notice a risk outside your task, report it rather than fixing it quietly.

See [REVIEW.md](REVIEW.md) for the project's review checklist.

## Personal Configuration

Keep personal preferences and machine-specific guidance in git-ignored `*.local` files or directories, such as `AGENTS.local.md`, rather than in shared project instructions. Check for relevant local guidance before environment-specific work.
