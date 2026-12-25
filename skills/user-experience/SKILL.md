---
name: user-experience
description: Design, build, and review anything a person uses, whether an app, a command-line tool, a form, a settings screen, or a game, so odd input has an answer, nobody gets stuck, and work isn't lost. Covers edge cases in user behavior, empty states, double clicks and interrupted actions, dead ends, undo versus confirmation, autosave, error messages, defaults, bulk actions, forgiving input, basic accessibility, and frustration in games such as softlocks, long runbacks, and tedious inventories. Use this when building or changing a user-facing flow, screen, command, or prompt; when asked "what could go wrong here", "is this confusing", "why do people get stuck", or "review the UX"; or when users lose work, repeat tedious steps, can't get out of a state, or quit a game because it's exhausting, even if nobody says "UX". Don't use it for purely visual styling, code with no user-facing behavior, or making a game harder or rebalancing its numbers.
---

# User Experience

This skill is about how a program behaves when a person uses it. It comes from two ideas in
game design that apply just as well to apps and command-line tools:

- **Foresight**: someone will try the odd thing, and the program should already have an
  answer for it.
- **Anti-frustration**: when something is tedious, confusing, or punishing by accident, fix
  the program rather than expect people to put up with it.

They meet at the dead end: a state someone can get into and can't get out of. Foresight
finds it, and anti-frustration gives a way out.

These are defaults. A project's own rules on voice, crashes, and interface come first where
they differ, and so do the platform's interface guidelines.

## Workflow

1. **Name the task.** Say in one sentence what the person is trying to get done, and for a
   game, what the challenge is. Everything else is judged against that.
2. **Walk the real flow.** Run the program if you can. Otherwise trace the code from the
   input to what the person sees, and say that you didn't run it.
3. **Try the odd things.** Go through the list in the next section and note what happens now.
4. **Choose an answer for each** that can actually be reached: let it work, notice it, or
   refuse it.
5. **Check the rest**: dead ends, lost work, wasted time, and who's shut out.
6. **Fix what's in scope.** Report friction you find outside the task instead of quietly
   fixing it. Suggest changes to a game's rules or balance, with what they cost, and leave
   the decision to its designer.
7. **Try to break it again** in the running program.

For a small change, such as one new button or flag, do this in your head and mention only
what you found. Don't turn it into a report.

## Foresee what people will do

Before calling a feature done, go through what someone could do with it besides what it's
for:

| They might do | Such as |
| --- | --- |
| Nothing, or too much | An empty list, a blank name, no money, every option at once, a thousand items |
| Things out of order | Doing step three first, already having what they're about to be asked for, coming back a year later |
| It twice, or halfway | Double-clicking, cancelling, quitting, or losing the connection in the middle |
| It against the grain | Removing what something else depends on, pointing a thing at itself, setting the clock back, editing the file by hand |
| It together with something else | Using it alongside every other feature it can meet |

Then choose an answer for each:

- **Let it work** when it does no harm. An unplanned use that makes sense is a feature.
- **Notice it** when the program knows better than to carry on as usual. If someone already
  has the item a quest asks for, the quest moves on. If an email says "attached" and nothing
  is, the mail program asks.
- **Refuse it** when it can't work, before anything is lost, and say why where they tried
  it. *The Sims 3* greys out kissing a relative and gives the reason.

Handle what can be reached today, not every combination imaginable. One general rule that
covers ten odd cases beats ten special cases. A joke is a fine answer to a harmless oddity,
but the person still has to know what happened, and the joke is the project owner's to
choose.

**Example.** A command-line tool has `rename <old> <new>`:

| Someone tries | Answer |
| --- | --- |
| `rename notes notes` | Let it work: nothing to do, so say so and succeed |
| `rename Notes ideas`, when only `notes` exists | Notice it: "No 'Notes'. Did you mean 'notes'?" |
| `rename notes ideas`, when `ideas` exists | Refuse it: "'ideas' already exists. Pass --replace to overwrite it." Neither file changes |

## Leave no dead ends

- Nobody should get stuck by using the program as it allows. Prevent the state, or give a
  way out of it. *Star Birds* stops you from spending the points your first launch pad needs.
- Watch for loops where getting a thing requires having it: a heater that has to be warm to
  start, or a settings window that's needed to fix the setting that hides it.
- If they can no longer succeed, say so when it happens, not at the end.
- Losing by the rules isn't a dead end. A bankrupt city is a result; a city that can't be
  played or closed is a bug.
- An error message is a dead end too if it only says that something failed. Say what
  happened, what became of their work, and what to do next.

## Protect what they've made

- Save work without being asked where the program can, and keep more than one copy, so a bad
  moment to save isn't permanent.
- Prefer undo to a confirmation. People click through a question they see every day; keep it
  for what can't be undone, and say what would be lost.
- Make rare or irreplaceable things harder to throw away than common ones.
- After a failure, keep what they typed, chose, or built, and let them carry on from there.

## Respect their time

- Anything done often should be quick. Offer it in bulk, remember the last choice, and start
  from a sensible default.
- Let people skip, speed up, or pause what they've already seen or can't act on.
- Don't make them fetch, retype, or remember what the program already knows.
- Accept input that's clearly right in a different form, such as other capitals, extra
  spaces, or a missing hyphen. If there's real doubt about what was meant, ask or refuse
  rather than guess.
- When something stops and needs them, tell them, and take them to it. Don't make them keep
  checking.
- In a command-line tool, never make a prompt the only way through. Take the same answer as
  a flag, so it works in a script.

## Let everyone in

- Never rely on color, sound, or motion alone to say something.
- Support readable text sizes and contrast, and keyboard use, from the start.
- Avoid needing fast, precise, or repeated input unless that is the challenge, and offer
  another way when it is, such as holding a button instead of mashing it.
- Treat these as ordinary options, with no penalty or remark for using them.

## Keep the challenge

Remove friction, not difficulty. Ask whether the hard part is what people came for:

- **Yes**: leave it alone. Choosing between a school and a power plant is the game.
- **No**: smooth it out. Clicking forty times to build either one isn't. Neither is walking
  back to a boss for two minutes after every loss, when the fight is the challenge.

Realism can give way when it only adds chores, and so can consistency, though the exception
has to be easy to learn. In *Factorio*, one kind of pipe carries everything from water to
molten iron.

Help should be plain to see and easy to turn down. Don't quietly change results in someone's
favor, take over, or override what they chose.

In a tool, there's rarely a challenge to keep, so nearly all friction can go. What's left
should be there to protect someone's work.

## Check it

- Try to break it on purpose, in the running program: the wrong order, the empty case,
  quitting halfway. Tests can hold a fix in place, but they won't show that something is
  annoying.
- Do the common task ten times in a row. What grates by the tenth is worth fixing.
- When someone gets stuck or complains, look for the cause in the design first, and check for
  the same trap elsewhere.

## Reporting a review

When asked for a review, list the findings worst first: lost work and dead ends, then
confusion, then tedium. For each, give:

- **What someone does**, as steps that reproduce it
- **What happens now**, with the file and line if you have the code
- **What should happen**, and the smallest change that gets there

Say what you ran and what you only read. Leave out anything you can't describe as something
a person would really do.
