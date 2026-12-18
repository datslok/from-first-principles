# Two safeguards on trial

How do you know that a safeguard is worth having? You do what you would with any other claim: look at the evidence.

Here are two that had to defend themselves, both on 18 December 2026. One is an automatic check in Mewton. The other is Caracal's record of mistakes. Read this before you add either kind to a project of your own.

## Mewton: the check that couldn't tell talking from doing

Mewton's tests rely on two things: assertions, and exact floating-point results. The compiler flag `-DNDEBUG` removes the first, and `-ffast-math` ruins the second. Neither says a word about it. The tests can go on passing, they just no longer mean what they did.

So both flags are forbidden, and since November a script has looked at every command before the agent may run it. Claude Code calls such a script a *hook*. This one refused any command that contained a forbidden flag and the name of a build tool.

That also covers a commit message that mentions both. The check couldn't tell using a flag from talking about one.

**What I decided.** A flag is refused only where a program that builds would receive it. The check now splits a command line into the programs it runs, and looks inside shells started by other shells, such as `bash -c "..."`. It also refuses `-Ofast`, which switches on `-ffast-math` as well.

**The change** is [one commit](https://github.com/datslok/GameEngine/commit/863d09c): the check, its tests, the roadmap line, the architecture section and the build log entry.

**The evidence:**

| Question | Result | Where it's from |
|---|---|---|
| Are there fewer false alarms? | Of 58,584 logged commands, the old check refused 9 and the new one 1 | [Build log](https://github.com/datslok/GameEngine/blob/main/docs/buildlog/tools-2.md) |
| Does that hold when repeated? | Of 43,932 logged commands, without duplicates, the old check refused 9 and the new one 2 | Replayed for this guide |
| Do the tests notice a broken check? | 20 of 20 planted bugs caught | Build log |
| —"— | Two more, one making the check too lax and one too strict, both caught | Repeated for this guide |

The two samples differ in size, and I can't fully say why, because the build log doesn't say how its commands were counted. That is a small lesson of its own.

**What still gets through.** A command can write a script that builds with a forbidden flag, and then run the script. The old check sometimes caught this, by accident. The build log says that it's no longer caught.

**What it has actually stopped.** This is the interesting part. The two commands refused in the replay were both `g++ -ffast-math --version`, which builds nothing. The agent had run them to see if the hook worked. Apart from false alarms, the only thing the check has caught in those logs is someone testing the check.

Does that make it useless? Not necessarily. The agent has also been told the rule, the damage would be silent, and the check costs next to nothing. A smoke alarm that has never gone off isn't a bad smoke alarm. But the evidence says only that it raises fewer false alarms, not that it has prevented anything.

## Caracal: when writing down mistakes became the work

From 3 December, every mistake the agent made went into a table with a count. When one reached three, the agent had to suggest a way to prevent it. The idea was that patterns would show.

What showed was mostly noise. Nearly every change added a row, even for slips that the agent's own tests had already caught.

**The evidence.** This time the numbers came before the decision:

- 33 of the 52 rows had a count of one.
- 190 of 849 commits in that period touched the mistake files. That is 22%, not counting merges.

**What I decided.** It was too strict. A mistake counts only if it got past its step, which means that it was:

- committed, merged, or told to me as fact;
- found by me; or
- the reason something had to be redone from scratch.

A test that fails and is fixed before the commit isn't a mistake on the record. It's a test doing its job.

**The change** is [one commit](https://github.com/datslok/caracal/commit/dc3d962). It rewrote the rule and applied it to the rows already there, which took the table from 52 to 31. The build log lists what was dropped, and Git remembers the rest.

**Did it work?** It's too early to say. The rule was less than a day old when Mewton took it over. I'd call it a failure if rows still arrive with almost every change, or if a mistake keeps coming back unnoticed because the first times were never written down.

The clean-up did make a mistake of its own. Comments elsewhere in the code still pointed to rows that had moved, and the first attempt at fixing them missed eight. That got past its step, so it went into the table.

## What I took from it

- **Try a check on the past before trusting it.** Run it over commands or changes you already have, and read what it refuses. The numbers alone would never have shown that both refusals were only tests.
- **Break a check in both directions.** Plant one bug that lets too much through, and one that stops too much.
- **False alarms and real catches are two different numbers.** A check can get better at the first and still have none of the second.
- **Measure what a safeguard costs, too.** If a fifth of your commits go to maintaining it, it needs a very good reason.
- **Write down the gap you accept.** Otherwise the next reader will assume there isn't one.

Hooks belong to Claude Code. With another agent, checks on files can run as ordinary Git hooks, which is how both projects already check their documentation. Checks on commands depend on what your agent lets you approve or stop.
