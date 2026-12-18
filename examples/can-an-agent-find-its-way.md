# Can a fresh agent find its way?

Branching documentation rests on one claim: someone who knows nothing about a project can find what they need by following the documents. It sounds reasonable. Many wrong things do, so on 18 December 2026 I had it tested, first in [Caracal](https://github.com/datslok/caracal) and then in [Mewton](https://github.com/datslok/GameEngine).

The agents got the right answers, but mostly by searching for words, not by following the documents. Read this before you rely on an index, or if you want to run a test like it.

## How it was done

Each agent got a frozen copy of the project and one question. It had no earlier conversation to lean on, and could read and search, but not change, build or run anything. What it read was counted from the recording of its session, not from what it said it had read.

The questions in Caracal were about a real problem. A *window* is a view of part of a list. If the list grows while the window is in use, the list may have to move to somewhere with more room, and the window is left pointing at an empty house. Earlier that day, Caracal's compiler had begun refusing one form of this, which used to crash.

## The first test, where the question gave away the answer

The agent was asked to change what happens on this line:

```
outerWriteGrid(grid[0 .. 1], oneChangeGrid(grid))
```

It answered well. The line was already refused, the refusal was deliberate, and changing it was my decision to make. It even noticed that the rule was missing from the design documents.

A second agent was then given only the first one's report. It could tell what had been confirmed, what was a guess and what was waiting for me. It also pointed out unexplained words, and a summary that was surer of itself than the evidence allowed.

So what went wrong? The question did. Those two function names also appear in Caracal's build log, so the agent's first search took it straight to the fix. The test had measured whether the documents were any good, and whether a report could be handed over. It hadn't measured whether anyone could find their way.

It did show something else. Caracal's root instructions never mentioned the index. Agents had been told to add every new document to it, and never to look anything up in it.

## The second test: does it help to point at the index?

I had one line added, telling agents to start at the index when they don't know which file to read. Then two agents got the same question, one with the line and one without. This time it was in plain words:

> Someone hands part of a list to a function, and in the same line calls something that makes that list longer. What happens today, is that on purpose, and what would we have to touch to change it?

What to compare was written down before any results came in. Otherwise it's far too easy to find that you were right.

| | Without the line | With the line |
|---|---|---|
| Opened the index | 3rd lookup | 3rd lookup |
| Lookups in total | 26 | 24 |
| Text read in total | 322,000 characters | 308,000 characters |
| First proper read of the design rule | 8th lookup | 13th lookup |
| First proper read of the architecture page | 14th lookup | 13th lookup |
| Main answer | Correct | Correct |

**The line made no difference that I can see.** With one run each, the small gaps mean nothing.

Why not? The recordings give a hint. All three agents so far had opened the index, but together with other files. That was too much text at once, so it was cut to about 2,000 characters. One agent saw none of the index's entries, and the other two saw 16 each. Nobody went back for the rest.

So I had an explanation: at 24 KB, the index was too long to be read beside anything else. A map that doesn't fit on the table is hard to navigate by. It was a good explanation. It lasted until the next test.

## The bug nobody was looking for

While answering, one agent suspected a hole. Perhaps the compiler missed the problem when a function was passed in as a value? It marked this as a guess that needed a run.

So it was run, and it was right. This program should have been refused. Instead it compiled, and printed `0.0`:

```
grow(mut xs: List[f64]) -> i64 :=
    for i in 0 .. 1000 do
        xs.append(1.0)
    return 1
first(xs: List[f64], n: i64) -> f64 := xs[0]
call(f: (List[f64], i64) -> f64, mut xs: List[f64]) -> f64 := f(xs, grow(xs))
u := [5.0, 2.0]
print(call(first, u))
```

There is no `0.0` anywhere in that program. The list moved when it grew, and `first` read the memory it had left behind. A crash would have been kinder, because a crash tells you that something is wrong.

It was [fixed](https://github.com/datslok/caracal/commit/1508612) the same evening, [tests first](https://github.com/datslok/caracal/commit/07a2c09). The compiler now refuses the program and says why, as it already did when the function was called directly.

Both agents in the second test also found the same outdated sentence in the design documents. That is corrected as well.

## The third test, where a shorter index wasn't read either

Mewton's index is 8 KB, a third of the length, and its root instructions already pointed to it. If length was the problem, an agent should read this one.

The question was about shadows. Mewton is getting a new kind of detailed shadow from the sun, and sometimes a piece of it isn't ready in time:

> Sometimes the engine doesn't have the sun's detailed shadow ready for a spot on the screen. What do we see there today, is that part finished or still being built, and if I want it to show something else instead, what would we have to touch and how would I check the result by eye?

I had an answer key written before the agent started, and its answer agreed with all of it. It also told me which game to start, where to stand, what to switch on and what to look for. It even warned me about thin shadows under the trees that have nothing to do with the matter.

It was quick, too:

| | Caracal, second test | Mewton |
|---|---|---|
| First proper read of the architecture page | 13th and 14th lookup | 4th lookup |
| Text read before that | about 150,000 characters | about 32,000 characters |
| Lookups in total | 24 and 26 | 20 |

And the index? It never read it. It only searched it for the word "shadow".

What it did was list the folders and search for that word, and there was a file called `virtual-shadows.md`. **The name of the file was the signpost.** In Caracal, the page it needed was called `windows.md`, and nobody had told the agent that a part of a list is called a window.

The comparison isn't fair. The projects are different, and my question happened to share a word with the file name. But it did take my explanation apart. A long index may still be a problem. Making it shorter just isn't enough to get it read.

A second agent was again given only the report. It could tell what was confirmed and what needed my eyes. It also noticed that the recommended change might look worse than what is there today, and that "leave it alone for now" was missing from the list of choices.

## What I took from it

- **Ask in plain words.** A name from the code turns a test of navigation into a test of search.
- **Change one thing at a time,** and decide what counts as success before you see the results.
- **Count from the recording.** The answers looked fine. Only the recordings showed that the index had been cut off.
- **Name a file with the word someone would search for.** If people would call it something else, put that word in the text as well.
- **Don't count on the index being read.** Keep it short and point to it, but an index that is kept up to date and never read is a very well-organised waste of time.
- **Follow up on what an agent marks as a guess.** That's where the bug was.
- **Be most careful with an explanation you like.** Mine fitted everything I had seen, right up to the next thing I saw.

## What this doesn't show

It was four runs, in two projects, with one kind of agent. It shows what can go wrong, not how often. It also doesn't show that branching documentation beats plain search. Here, search did most of the work. What the branches gave it was something worth finding: one page per system, saying how it works now.
