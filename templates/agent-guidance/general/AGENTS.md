# Project Guidelines for Coding Agents

Replace the bracketed placeholders with your project's details, and delete any sections or bullets that don't apply.

## Project structure

[Project Name] is [one-sentence description of what it is], by the owner, written in [language] with [key libraries or frameworks]. [If it takes ideas or code from another project, name that project and its license here, and say which project's decisions win where they disagree.] [If the project has a roadmap, link it here and say where it's going.]

This file holds the rules every change follows. Read the guide for the work at hand rather than all project documentation. Replace bracketed guide names with links to the project's files, and delete any entries the project doesn't have.

| Working on | Read |
| --- | --- |
| Finding where something lives or understanding a subsystem | [the architecture docs], [Project structure](#project-structure), then [the review guide] |
| Building or verifying a change | [Build and test](#build-and-test) |
| [Area such as storage, formats, or saves] | [the relevant guides], and [the review guide] |
| Interface, layout, input, or drawing | [Interface](#interface), [the language and framework section](#language-and-framework), and [the review guide] |
| [Area such as content, text, or the public API] | [the relevant guide] and [User-facing text](#user-facing-text) |
| Roadmap, release, or documentation status | [the roadmap], and [Keeping docs current](#keeping-docs-current) |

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
- [If the project replaces an earlier version, another language, or another format:] Port what the product does, not how the old code did it. It should behave like the old one, but doesn't have to match it tick for tick; where a match comes cheap, keep it. Match behavior users depend on.
- List the supported platforms, versions, and formats, and note any that aren't supported yet. Meeting an unsupported one, the product says so, and never skips it in silence.
- CI may build and test on only some supported platforms. Say when a change was tried on one platform and not another.

## Build and test

```sh
[build command] # must build with no new warnings
[test command]  # the tests
[run command]   # open the program and look at it
```

The build must finish without new warnings, and every package's tests must pass. Passing tests do not prove the product works.

A test fails because something is broken, not because a number was changed on purpose. Don't write one that holds two things equal when they're meant to change apart, such as [generated content] and [its fallback]: check that each works.

Keep dependencies that several packages share at the same version in all of them.

- Run [the focused check] when a change affects [the affected subsystem, such as storage or command-line behavior].
- Run the [program] when a change affects what it does or how it responds. Passing tests do not show that a screen works.
- Look at a graphical change as [Visual Checks](#visual-checks) says.
- Report checks that ran and anything important that could not be checked. Do not turn an unchecked test into a completed result.

[If the program has scripted checks or scenarios, describe how to run one and what its exit codes mean. Keep the command line testable as a script runs it, with stable exit codes and its own output separate from the application log. Note that a check doesn't stand in for using the product.]

[Describe debug switches, if any. Keep them as environment variables for developers, never as settings users see, and document each one's values and default. Users' own choices belong in [settings file].]

[If the product has a developer console or test commands, say how to open it and what its test commands do.]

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

- The owner's packages: [list].
- [Platform]'s packages: [list].
- [Source material and legacy code] remain references, not runtime dependencies.

Anything else needs the owner's approval and must build on [supported platforms] with [pinned constraints]. A dependency addition or version bump belongs in a change of its own and must be called out in the summary or commit message.

## Interface

*Use what applies to the product's screens, commands, or public surfaces.*

- Prefer declarative definitions ([format]) over code wherever they can express the interface. Code owns what definitions can't describe, such as text that comes from the data.
- Keep shared appearance, styles, or formatting in one place ([shared appearance file]), and let each screen or document reference them rather than setting its own values.
- Text a user reads goes in [text tables or resource files], not in code or definitions.
- Keep each window, command, or view in its own type with its own handler, run by [window manager or dispatcher]. A shared piece is told what to do with its result rather than checking which context it's in.
- A window or prompt that asks for an answer says which buttons Enter and Escape press. Escape keeps things as they are, and Enter never deletes, spends, or agrees to something. List controls in the order Tab should reach them.
- Keep product-specific behavior in this repository. When a shared library is missing something reusable, work around it here and raise it upstream rather than patching a copy.

## Art and assets

*Delete this section if the project has no art or other assets of its own.*

[Project]'s own art and assets, such as [icons, sounds, or sample content], are under [asset license], so anyone can use them for anything. The code stays under [code license].

- New assets made for [project] go under [asset license], and say so in the README beside them.
- Assets from elsewhere keep their own license, and so does anything made from them: [example] stays under [its license], however it's changed. It has to be compatible with [code license].
- Say where assets came from in the README beside them, and list the project's own in [its assets README].

## Sessions, not modes

*Delete this section if the product has no separate modes.*

[Feature A], [feature B], and [other mode] are separate sessions over the same core. Each one chooses its own interface, commands, and rules ([example]). Don't add a flag that a shared loop checks to tell them apart. If two sessions need the same behavior, share the piece, not the loop.

## Golden Rules

### Design Process

- **Iterate.** A first design or name is a draft. Rebuild clumsy parts as understanding improves.
- **Ask when a decision is open**, and explain the reasoning behind what you suggest. A request that starts a discussion ("discuss", "brainstorm", a question) gets an answer, not code.
- **Do one thing.** Give each program, function, type, command, or interface one clear purpose. Split separate jobs instead of growing an old one with unrelated options.
- **Make the pieces work together.** Prefer clear boundaries, simple inputs and outputs, and composition over monolithic machinery. Keep output free of extras and don't require interaction when composition can work.
- **Start small and try it.** Build a prototype early, keep it portable and understandable, and rebuild the clumsy parts. Prefer reuse and plain formats over local efficiency or custom interfaces that trap the work.
- **Keep it simple.** When approaches meet the same need, prefer the one with fewer parts, assumptions, and special cases. Don't mistake less code or a direct first version for simplicity: choose the shape that is easiest to understand, change, and get right, such as an interface that keeps policy apart from mechanism or a table in place of a branch chain. Keep complexity when a real requirement needs it; don't add machinery for a feature the project doesn't need yet.
- **Say what you're unsure of**: assumptions, unverified behavior, and what needs testing.

### Separate Concerns

When a design gets complicated, look for two jobs being done as one. Pull them apart into pieces that each decide one thing, and build the whole by putting them together. [Example].

- **Give each decision one owner**, and have everything else ask it. Two places that both decide will disagree.
- **Split by what changes for different reasons.** What the system does, how it looks, what it's called, and how it's kept on disk each change on their own.
- **Keep what's for show apart from what counts.** [Labels, icons, and color] read the state and never steer it.
- **Keep the rule apart from what carries it out**, so the rule can be tested with no screen open. Whoever carries something out is told what to do, not which case it's in: a confirmation is handed what to do with the answer.
- **Pass plain values across the line.** If one side has to know how the other works, the line is in the wrong place.
- **Add a piece before another case.** When a third kind joins a rule written for two, take the rule out first, and the new kind becomes one more value handed to it.
- **Reach for a plain value first**, and a protocol, such as [example], once several kinds answer the same question.
- **Split when there are two concerns, not to be tidy.** Something only ever changed, read, and tested with its neighbor belongs with it, and a layer that only passes things along separates nothing.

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

How an agent writes text a user reads. The owner and other developers write it however they like.

[Project] is [a tool, a service, or both], and each part has its own voice. [All its text is in [locale], with spelling such as `[...]`.]

**The interface** is the windows, menus, settings, and the product's own notices. It reads like [style].

- Keep it tight: no padding, no remedies, and no advice.
- Say what the user can see happening, and add only the context they can't see. `[Example]` says why a thing can't be done, and stops there.
- Buttons, menu items, tabs, and window titles are in title case, as Apple and Gnome have it: `Start Over`, `Load a City`. Labels, descriptions, and questions are in sentence case.
- Say what a choice would lose, such as changes since the last save. That's context, not advice.
- Use the product's own words where they're part of using it, such as calling a [role] a [term].
- Name things the way the user knows them, and leave out explanations the user expects.

[Content the product writes itself, such as messages or notifications, goes here with its own voice rules. Delete this note if the product has none.]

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

In a version such as `1.0.213`, `1.0` is the release, the `2` is the feature band, and `13` counts the commits since the band began.

A band is one part of a release, such as [a named feature], that's worth having without the parts after it. Bands split a release into parts small enough to plan, try, and review one at a time. They're a guide to that, and bend when the work does: .NET, which they're after, defines a band by the quarter, but gives each release as many as it needs, and has the next release under way before the last band is out.

- **Plan in bands, then in phases.** A large piece of work is split into bands, each listed in [the roadmap] with what it's for. A band is split into phases, usually three to five, numbered from 1 in each band, and each phase leaves [the product] working. Work that fits in one or two commits needs no band of its own, and goes in the one that's open.
- **Bands go in order**: `1xx`, then `2xx`, and so on, with one open at a time. Set `[version file]` to the next hundred, such as `1.0.200`, in the commit that starts a band. The last band ends there, however few numbers it used, and later fixes to it go in the open one. A release has as many bands as it needs, up to nine.
- **A band ends working.** The packages' tests pass, and [the product] has been run. Its phases are done, or moved to another band or the next release, and the roadmap says which.
- **A band can lead into the next release.** Its final phase can be what opens that release, such as a band of `1.0` opening `1.1`. `[version file]` then goes to the release's first band, such as `1.1.100`, in that phase's first commit.
- **End a band on the next one's scaffold.** Once the owner has agreed the next band's plan, the last phase of the open band lays its groundwork: types, formats, and checks that change nothing a user would notice. The next band then opens on its first working piece, as its phase 1. Skip it when there's nothing to lay, and take it out if the plan changes.
- **Split a band that outgrows its theme** rather than stretch it. It has 100 numbers at most.
- **Name the band and the phase** at the end of a commit's subject, such as `(1.0.2xx, phase 1)`.
- **The owner decides** what the bands are and when a new release, such as `1.1.100`, begins.

## Keeping docs current

Describe only what works today.

- If the project has a changelog, record only changes a user would notice, under the version the build reports for that commit. [Describe how the version is derived, and note any file that sets the base version.]
- If the project has a roadmap or scorecard, keep both short. The roadmap lists the phases of the open band, and when a band ends, it becomes a line under Done. The scorecard has [release]'s rows, with evidence, and whatever isn't finished; one from before is in the archive, and comes back when a change affects it. No percentages or estimates. Leave scope decisions to the owner.
- If the project has a lore or style guide, update it only when the owner asks.
- Update [format docs and schemas] when a format or a command changes, and [saving docs] when the product treats its files differently. [Archive folder] holds the formats and changelogs from before [version], and stays as it is.
- If the project has architecture docs, update them when a package, a session, or the way the product runs changes.
- If the project has a README, update it when setup or build steps change; update this file when the layout or rules change.

State breaking changes, new dependencies, and anything you couldn't verify in the summary or commit message. If you notice a risk outside your task, report it rather than fixing it quietly.

If the project has a review guide, follow its review checklist.

## Personal Configuration

Keep personal preferences and machine-specific guidance in git-ignored `*.local` files or directories, such as `AGENTS.local.md`, rather than in shared project instructions. Check for relevant local guidance before environment-specific work.
