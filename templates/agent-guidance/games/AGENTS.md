# Project Guidelines for Coding Agents

Replace the bracketed placeholders with your game's details, and delete any sections or bullets that don't apply.

## Project structure

[Game Name] is [one-sentence description of what it is], by the owner, written in [language] with [key libraries or frameworks]. [If it takes ideas or code from another game or simulation, name that project and its license here, and say which project's decisions win where they disagree.] [If the game has a roadmap, link it here and say where it's going.]

This file holds the rules every change follows. Read the guide for the work at hand rather than all project documentation. Replace bracketed guide names with links to the project's files, and delete any entries the project doesn't have.

| Working on | Read |
| --- | --- |
| Finding where something lives or understanding a subsystem | [the architecture docs], [Project structure](#project-structure), then [the review guide] |
| Building or verifying a change | [Build and test](#build-and-test) |
| Saves, scenarios, definitions, or formats | [the relevant guides], and [the review guide] |
| Interface, layout, input, or drawing | [Interface](#interface), [the language and engine section](#language-and-engine), and [the review guide] |
| Simulation, game rules, or state | [Game rules](#game-rules) and [the review guide] |
| Headlines, advice, or anyone in the game | [the lore document] and [Game text](#game-text) |
| Roadmap, release, or documentation status | [the roadmap], and [Keeping docs current](#keeping-docs-current) |

[Describe the packages, modules, or folders side by side and how they depend on each other. Keep it short enough to scan: each one's job and what it must not know. Only name paths that exist.]

In `[package-or-folder]/`:

- `[path]` holds [what it does and what it must not know].
- `[tests-path]` covers it.

At the root:

- `docs/` holds the documentation, and `[packaging/]` the scripts that build the releases.

### Compatibility and platforms

[Say what the game promises to keep working across releases, such as saves, scenarios, definitions, and command-line behavior, and where older code or formats live.]

Favor forward compatibility: older readers should safely handle what newer writers produce. That is what gives the best backwards compatibility, since newer versions can evolve without breaking existing players.

- Keep existing meaning stable. Add new behavior as optional, named extensions instead of changing what existing fields, values, or operations mean.
- Let readers skip, ignore, or preserve what they don't know. Give each extension a clear boundary or marker, and state whether an unknown one is optional or required.
- Keep a complete core that older readers understand on their own; additions enrich it rather than becoming required.
- Move the version or format only for a change older readers can't safely handle, and reject unsupported versions or required features with a clear error.
- Test both directions: old data with the new reader, and new optional data with a reader that doesn't know it.
- Add only the compatibility behavior the format needs, without speculative extension machinery.
- [If the game replaces an earlier version, another language, or another format:] Port what the game does, not how the old code did it. It should play like the old one, but doesn't have to match it tick for tick; where a match comes cheap, keep it. Match behavior players depend on.
- List the supported platforms, versions, and formats, and note any that aren't supported yet. Meeting an unsupported one, the game says so, and never skips it in silence.
- CI may build and test on only some supported platforms. Say when a change was tried on one platform and not another.

## Build and test

```sh
[build command] # must build with no new warnings
[test command]  # the tests
[run command]   # open the game and look at it
```

The build must finish without new warnings, and every package's tests must pass. Passing tests do not prove the game works.

A test fails because something is broken, not because a number was changed on purpose. Don't write one that holds two things equal when they're meant to change apart, such as [base content files] and [fallback values in code]: check that each works.

Keep dependencies that several packages share at the same version in all of them.

- Run [the headless run or a focused scenario] when a change affects [the simulation, saves, scenarios, or command-line behavior].
- Run the [game] when a change affects what it does or how it responds. Passing tests do not show that a screen works.
- Look at a graphical change as [Visual Checks](#visual-checks) says.
- Report checks that ran and anything important that could not be checked. Do not turn an unchecked test into a completed result.

[If the game has scripted checks or scenarios, describe how to run one and what its exit codes mean. Keep the command line testable as a script runs it, with stable exit codes and its own output separate from the application log. Note that a scenario doesn't stand in for playing: it can't show how a screen looks or whether the game is fun.]

[Describe debug switches, if any. Keep them as environment variables for developers, never as settings players see, and document each one's values and default. Players' own choices belong in [settings file].]

[If the game has a developer console, cheats, or test commands, say how to open them and what each does. A check that uses them says what it ran and reads the result where a person would.]

### Checking the interface

*Delete this section if the game has no interface.*

A scenario covers the simulation; the interface is checked by running the game. [Describe how to inspect a running instance, such as an opt-in snapshot file or an accessibility dump, and say what it may and may not be used for. It must never become a way to drive the game.]

[If using a snapshot format, document its version, what a reader can skip, how a check waits for the interface to change, how controls are named and placed, and which values are never written, such as secure text.]

[Hold inputs across a tick or frame if the toolkit can miss a press and release between them.]

## [Language] and [engine]

- Follow the `[language]` and/or `[engine]` skills in `.agents/skills`. Where they disagree with this file, this file wins.
- Match the project's [language mode] and its existing naming and formatting.
- Use the resolved [dependencies] sources in `[build directory]` as the reference for their APIs. [Note which branch or release they track.]
- Read input and update state before drawing, and keep drawing free of game changes.
- Find a target's resources with [resource helper], never [direct bundle lookup], which stops the game when their folder is missing. A test looks for it.
- Load textures and fonts once, after [window init], and unload them before [window close]. A missing asset is reported, and the game carries on.
- Keep state changes separate from output: validate input before changing state, and let readers render from state without changing it.
- Keep dependencies few.

## Game rules

*Delete what doesn't apply to the game.*

- **Keep the core free of the engine.** No [rendering library], window state, frame timing, or input in [core module]. Rendering reads the simulation and never writes it. If a rule can't be tested without a window, it's in the wrong place.
- **The simulation is deterministic.** The same seed and the same actions make the same world. Pass the simulation's [seeded generator] to anything random, and never use the system generator or the clock in the simulation. [The date] may name a save file; it may not steer the game.
- **Players change the game through commands.** Whatever a player does is a [command], carried out by [apply command], so a game replayed from its log is the one that was played. A new thing to do is a new command, and checks what it's given. [Mode-specific rules, such as an editor's free placement,] are a session's rule, not a command.
- **Ticks are fixed size.** Game speed changes how many ticks run per frame, not how long a tick is.
- **What waits on the player goes by the player's time.** [A timed choice] stands for minutes of play, not months of the game, so there's time to answer at any speed. [Player time] counts it, kept by whatever runs the clock, never by the game state. What time has run out on is a command, so a replay agrees. What the world does by itself, such as growth or disasters, goes by its calendar.
- **The world is the state.** [A tile's kind, zone, and development] live in the [map], and the renderer reads them from there. Don't keep a second list of [buildings] beside it.
- **New state goes in the save.** A field that lasts from one tick to the next is saved and restored, as a field with a default or a box of its own, described in [save format doc] and its schema; a test fails until both have it. The format's version only moves for a change older readers can't safely read.
- **Keep data in plain text.** Definitions, scenarios, and tuning live in [data files] where a mod can change them, not hard-coded. A change to what those files hold changes the schemas in [schema folder] too.

## Dependencies

Approved:

- The owner's packages: [list].
- [Platform]'s packages: [list].
- [Source material and legacy code] remain references, not runtime dependencies.

Anything else needs the owner's approval and must build on [supported platforms] with [pinned constraints]. A dependency addition or version bump belongs in a change of its own and must be called out in the summary or commit message.

## Interface

- Prefer declarative definitions ([format]) over code wherever they can express the interface. Code owns what definitions can't describe, such as text that comes from the game's data.
- Keep shared appearance, styles, or formatting in one place ([shared appearance file]), and let each window or document reference them rather than setting its own values.
- Text a player reads goes in [text tables or resource files], not in code or definitions.
- Keep each window, command, or view in its own type with its own handler, run by [window manager or dispatcher]. A shared piece is told what to do with its result rather than checking which context it's in.
- A window or prompt that asks for an answer says which buttons Enter and Escape press. Escape keeps things as they are, and Enter never deletes, spends, or agrees to something. List controls in the order Tab should reach them.
- Keep game-specific behavior in this repository. When a shared library is missing something reusable, work around it here and raise it upstream rather than patching a copy.

## Art and assets

[Game]'s own sprites and assets, such as [icons, portraits, and an example mod's art], are under [asset license], so anyone can use them for anything. The code stays under [code license].

- New art made for [game] goes under [asset license], and says so in the README beside it.
- Art from elsewhere keeps its own license, and so does anything made from it: [example] stays under [its license], however it's been recolored or painted over. It has to be compatible with [code license].
- Say where art came from in the README beside it, and list the game's own in [its assets README].

## Sessions, not modes

*Delete this section if the game has no separate modes.*

[Play], [the editor], and [other session] are separate sessions over the same core. Each one chooses its own windows, tools, and rules ([example]). Don't add a flag that a shared loop checks to tell them apart. If two sessions need the same behavior, share the piece, not the loop.

## Golden Rules

### Design Process

- **Iterate.** A first design or name is a draft. Rebuild clumsy parts as understanding improves.
- **Ask when a decision is open**, and explain the reasoning behind what you suggest. A request that starts a discussion ("discuss", "brainstorm", a question) gets an answer, not code.
- **Do one thing.** Give each program, function, type, command, or interface one clear purpose. Split separate jobs instead of growing an old one with unrelated options.
- **Make the pieces work together.** Prefer clear boundaries, simple inputs and outputs, and composition over monolithic machinery. Keep output free of extras and don't require interaction when composition can work.
- **Start small and try it.** Build a prototype early, keep it portable and understandable, and rebuild the clumsy parts. Prefer reuse and plain formats over local efficiency or custom interfaces that trap the work.
- **Keep it simple.** When approaches meet the same need, prefer the one with fewer parts, assumptions, and special cases. Don't mistake less code or a direct first version for simplicity: choose the shape that is easiest to understand, change, and get right, such as an interface that keeps policy apart from mechanism or a table in place of a branch chain. Keep complexity when a real requirement needs it; don't add machinery for a feature the game doesn't need yet.
- **Say what you're unsure of**: assumptions, unverified behavior, and what needs testing.

### Separate Concerns

When a design gets complicated, look for two jobs being done as one. Pull them apart into pieces that each decide one thing, and build the whole by putting them together. [Example].

- **Give each decision one owner**, and have everything else ask it. Two places that both decide will disagree.
- **Split by what changes for different reasons.** What the game does, when the player has to answer, how it looks, what it's called, and how it's kept on disk each change on their own.
- **Keep what's for show apart from what counts.** [Headlines, advice, portraits, and hover text] read the game and never steer it, so they can differ between players, and a mod can change them without a save knowing.
- **Keep the rule apart from what carries it out**, so the rule can be tested with no window open. Whoever carries something out is told what to do, not which case it's in: [a confirmation] is handed what to do with the answer.
- **Pass plain values across the line.** If one side has to know how the other works, the line is in the wrong place.
- **Add a piece before another case.** When a third kind joins a rule written for two, take the rule out first, and the new kind becomes one more value handed to it.
- **Reach for a plain value first**, and a protocol, such as [example], once several kinds answer the same question.
- **Split when there are two concerns, not to be tidy.** Something only ever changed, read, and tested with its neighbor belongs with it, and a layer that only passes things along separates nothing.

### Never crash (Outranks Feature Work)

A crash loses the player's world. Stability outranks features.

- Handle errors where they happen. A bad save, a click off the map, or a tool on something it can't use is reported to the player, and the game goes on. Don't swallow a failure, substitute a silent default, or show success for a step that was skipped.
- File contents, arguments, settings, input events, save data, scenario data, and definitions must not reach code that assumes they are valid.
- A failure stays local to its boundary. Report it plainly, leave the player's world unchanged where possible, and keep the game running. A new kind of failure needs a focused test that triggers it.
- Validate everything that crosses a boundary: files, input, indices, and sizes. Check sizes before converting or slicing.
- Bound every loop that depends on the outside world.
- Don't block the frame loop, and don't allocate per item or tile in it.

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
- Don't explain what the reader already knows. Assume they know the basics of the game or setting, and define a term only when they're meeting it for the first time and need it.
- Don't over-explain the work to prove it's thorough. Trust that what's shown is enough, and explain only what the reader needs to follow what happens.

#### Game text

How an agent writes text a player reads. The owner and other developers write it however they like.

[Game] is a game, and each part has its own voice. [All its text is in [locale], with spelling such as `[...]`.]

**The interface** is the windows, menus, settings, and the game's own notices. It reads like [style].

- Keep it tight: no padding, no remedies, and no advice.
- Say what the player can see happening, and add only the context they can't see. `[Example]` says why a thing can't be done, and stops there.
- Buttons, menu items, tabs, and window titles are in title case, as Apple and Gnome have it: `Start Over`, `Load a City`. Labels, descriptions, and questions are in sentence case.
- Say what a choice would lose, such as changes since the last save. That's context, not advice.
- Use the game's own words where they're part of playing, such as calling [role] a [term].
- Name things the way the player knows them, and leave out explanations the player expects.

**In-universe text** is what comes from inside the game's world, such as [messages, notifications, dialogue, or news]. *Delete this section if the game has no in-universe text.*

- Write what belongs to the game's world in [the lore document]. Read it before writing a line. **If it's on that page, it's settled. If it's only in the game's text, it's provisional**, and nothing has to agree with it. When a line needs a fact the page doesn't have, keep it vague or ask. Don't add to the page unless the owner asks.
- Where the text isn't hardcoded, treat the agent's lines as placeholders, good enough for now. Offer suggestions and advice, and leave the final lore to the user.
- The user's lore doesn't have to describe literal reality to explore something real. Familiarity outranks realism, unless that's the point.
- The [player] and [their world] are the user's. Never decide the [player]'s character or past, or [the world]'s history.
- Write it in [the voice, tense, and case], as in `[example]`.
- Urgent text says what's wrong first, and jokes after, if at all.
- Stop at the joke. Most lines are one flat statement with the nonsense built in; add a second only for a turn the first can't make.
- Don't have characters, documents, or interface text recite how their world works. People don't tell each other things they both already know. If two people discuss the setting, give one a reason that fits the moment, such as disagreeing, warning, or deciding.
- Never use "as you know" or a similar nod to shared knowledge to slip in a fact. If a detail matters, show it through use, consequence, or a decision; if it doesn't, leave it out.
- Foreshadow with an ordinary detail. `[Example]` never mentions what's to come.
- The people in it are people: no one is a prop, and a trait is only who someone is, as in `[example]`.
- Report nonsense with a straight face, in the manner of whoever is reporting it. [Note any in-world publications or sources and how each sounds.]
- Write new lines rather than borrowing another game's. A nod is fine.

### Credits

Document software in its own terms. Describe what it does and why it exists without repeatedly naming larger works that inspired it.

- If another work is a meaningful inspiration, give it credit once in a dedicated `Credits` section or changelog.
- Do not repeat that credit throughout documentation or code unless it remains necessary for context.
- Credit directly derived code at the relevant place, such as beside the implementation in a comment.
- Credit a comparison or adaptation separately when it is useful for understanding an edge case or a direct relationship to the larger work.

### Visual Checks

*Delete this section if the game lacks a graphical interface.*

If DistroBox, Docker, or Apple Container are available, run visual checks on [Game] (which needs a display to open its window) within a container, on a display number that's free.

```sh
Xvfb :99 -screen 0 1280x800x24 -nolisten tcp &
export DISPLAY=:99
```

If none of these environments are available, stop and say so.

## Versions and feature bands

*Delete this section if the game doesn't use this versioning scheme.*

In a version such as `1.0.213`, `1.0` is the release, the `2` is the feature band, and `13` counts the commits since the band began.

A band is one part of a release, such as [a named feature], that's worth having without the parts after it. Bands split a release into parts small enough to plan, try, and review one at a time. They're a guide to that, and bend when the work does: .NET, which they're after, defines a band by the quarter, but gives each release as many as it needs, and has the next release under way before the last band is out.

- **Plan in bands, then in phases.** A large piece of work is split into bands, each listed in [the roadmap] with what it's for. A band is split into phases, usually three to five, numbered from 1 in each band, and each phase leaves the game working. Work that fits in one or two commits needs no band of its own, and goes in the one that's open.
- **Bands go in order**: `1xx`, then `2xx`, and so on, with one open at a time. Set `[version file]` to the next hundred, such as `1.0.200`, in the commit that starts a band. The last band ends there, however few numbers it used, and later fixes to it go in the open one. A release has as many bands as it needs, up to nine.
- **A band ends working.** The packages' tests pass, and the game has been run. Its phases are done, or moved to another band or the next release, and the roadmap says which.
- **A band can lead into the next release.** Its final phase can be what opens that release, such as a band of `1.0` opening `1.1`. `[version file]` then goes to the release's first band, such as `1.1.100`, in that phase's first commit.
- **End a band on the next one's scaffold.** Once the owner has agreed the next band's plan, the last phase of the open band lays its groundwork: types, formats, and checks that change nothing a player would notice. The next band then opens on its first working piece, as its phase 1. Skip it when there's nothing to lay, and take it out if the plan changes.
- **Split a band that outgrows its theme** rather than stretch it. It has 100 numbers at most.
- **Name the band and the phase** at the end of a commit's subject, such as `(1.0.2xx, phase 1)`.
- **The owner decides** what the bands are and when a new release, such as `1.1.100`, begins.

## Keeping docs current

Describe only what works today.

- If the game has a changelog, record only changes a player would notice, under the version the build reports for that commit. [Describe how the version is derived, and note any file that sets the base version.]
- If the game has a roadmap or scorecard, keep both short. The roadmap lists the phases of the open band, and when a band ends, it becomes a line under Done. The scorecard has [release]'s rows, with evidence, and whatever isn't finished; one from before is in the archive, and comes back when a change affects it. No percentages or estimates. Leave scope decisions to the owner.
- If the game has a lore document, update it only when the owner asks.
- Update [save, scenario, definition, and command docs], and the schemas, when a format or a command changes, and [saving docs] when the game treats its files differently. [Archive folder] holds the formats and changelogs from before [version], and stays as it is.
- If the game has architecture docs, update them when a package, a session, or the way the game runs changes.
- If the game has a README, update it when setup or build steps change; update this file when the layout or rules change.

State breaking changes, new dependencies, and anything you couldn't verify in the summary or commit message. If you notice a risk outside your task, report it rather than fixing it quietly.

If the game has a review guide, follow its review checklist.

## Personal Configuration

Keep personal preferences and machine-specific guidance in git-ignored `*.local` files or directories, such as `AGENTS.local.md`, rather than in shared project instructions. Check for relevant local guidance before environment-specific work.
